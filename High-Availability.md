# High Availability

> **Warning: do not rely on failover yet.** High availability (phase 5) is "in progress" in the [project README](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md). Failover started by hand and planned switchover are built, and automatic failover is built but off by default. None of them is fully reviewed: the last review (2026-11-20) found three high defects, which are being fixed, and the README says plainly that a failover must not be relied on before these are built and reviewed. Treat every item below as a description of what is built, not as a promise.

See [[Status and Roadmap]] for the state of every phase and [[Control Plane and REST API]] for the services that run these functions. Settings and timings are in [[Configuration]]; the steps for an incident are in [[Runbooks]]; the alerts raised are in [[Monitoring and Alerts]]; the console parts are in [[Web Console]].

## Model

- Every shard group has one primary and `defaultReplicaCount` standbys (0 to 3; stored as `replica.default` in the system database, [ADR 0011](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0011-replica-count-per-cluster.md)).
- Failover is part of `kingresd`, with leases. Patroni and etcd are not bundled ([ADR 0021](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0021-failover-in-kingresd.md), which supersedes [ADR 0012](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0012-patroni-bundled-failover.md)).
- The manager leader is the server that runs the primary of the map group (group 0) ([ADR 0018](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md)).

## Building blocks (control plane)

**Heartbeats.** Every server sends every other server a heartbeat each `heartbeat-interval` (default 1s). Each server keeps, on its own monotonic clock, when it last heard from each other server. Silence for `suspect-timeout` (5s) shows a server as `suspect`, silence for `failure-timeout` (10s) as `dead`. No time of day travels between servers.

**Leases and fencing.** Every server runs a grantor that keeps one holder per shard group. The `kingresd` that runs a group's primary renews its lease every `lease-renew`; with a majority of the catalog's distinct hosts the lease is valid for `lease-duration` from the start of the round. A holder that cannot renew writes a fence marker and stops its instance with an immediate stop (`pg_ctl stop -m immediate`); the instance does not start again without a lease. A grantor writes a change of holder to disk before it answers, and after a restart refuses other holders for `lease-duration` plus `lease-margin`. A `kingres-watchdog` command exists next to `kingresd`. Every promotion needs the group's lease, which is why the review of increments 4 to 7 found no way to two writable primaries for one group.

**Standbys.** Standbys are placed on the next servers in the ring, skipping servers of the primary's server group where possible; a server never runs two instances of one group, so a small cluster can be under-replicated.

**Client entry point.** Off unless `client-listen` (primary) or `client-standby-listen` (lag-tolerant reads on a local standby) is set. It forwards TCP bytes to the chosen destination without reading them, so TLS and SCRAM stay end to end. Because the instance sees the proxy's address, address rules in `pg_hba.conf` cannot tell proxied clients apart; limit access through the bind address, firewall, roles and passwords. Settings: `client-max-connections` (1000), `client-connect-timeout` (5s), `client-idle-timeout` (1h).

## In the extension: `kingres_shard` 0.5 and later

`kingres_shard` has standby nodes, `promote_node`, prepared transactions across a failover, distributed deadlock detection and coordinated restore points. `kingres.promote_node(node_id int) returns jsonb` (superuser) makes a promoted standby the primary of its group and the former primary a standby in one two-phase transaction. It raises the map version and the catalog term, can be resumed, lists the nodes it could not reach, and refuses, changing nothing, when the committing node cannot get its synchronous standbys to confirm. It answers `{"status": "promoted"|"completed"|"already", "term", "unreached"}`. The README of the extension writes out the call sequences a control plane must follow and names the test behind every answer. Its reviews are listed in [[Status and Roadmap]]; the last one found a high defect that is still open (the server restarts when the connection to a node breaks while a transaction is inside two nested subtransactions), and its fix is being written.

## Failover by hand

`POST /api/v1/servers/{serverId}/failover` (operation `failoverServer`) promotes, for every shard group whose primary runs on that server (or the groups named in `shardGroupIds`), one standby, one group at a time, the map group first.

- `mode` is required: `hard` is for a dead or unresponsive server and can lose asynchronously replicated writes; `graceful` is the planned switchover (below).
- A request that could lose data is refused with 409 `failover_needs_decision` until it says `allowDataLoss`.
- `dryRun` answers 200 with the plan (`FailoverPlan`) and changes nothing.
- The body can also name the standby per group (`targets`) and carry a `comment` for the audit event.
- Other refusals: `no_replica_available`, `cluster_inconsistent`, `quorum_unavailable` (503), `lease_settings_differ`, `version_mismatch`, `failover_in_progress` (one at a time, cluster wide), `rebalance_in_progress`.

`GET /api/v1/failover` returns the status, `GET /api/v1/failover/reports` and `/failover/reports/{reportId}` the reports. After a failover the old primary comes back as a standby of the new one, by `pg_rewind` or, when the WAL it needs is gone, by a new copy; only a directory proved to be a former primary is touched (increment 5 of the design; built, not reviewed).

For the map group (the leader's server) the failover is started in mode `hard` and run by a standby of group 0 from a journal that survives a restart of `kingresd`. The key of the certificate authority is not escrowed: the new leader raises the critical alert `certificateAuthorityUnavailable` until the operator restores `pki/ca.key` and `pki/revoked.json` of the old leader from its backup.

## Automatic failover

Built, off by default, not reviewed. A server is failed over when its tracker has not heard it for at least `max(timeoutSeconds, 3 x failure-timeout)`, a strict majority of the servers report it not live, the deciding server hears a majority, no failover task is unfinished and none of its groups was failed over in the last 5 minutes. A failed start backs off 60 s doubling to 10 minutes. The setting `autoFailover` (`enabled`, `timeoutSeconds`, `maxCount`, `eventsSinceReset`) lives in the cluster settings; at `maxCount` the loop raises `autoFailoverLimitReached`, and `POST /api/v1/settings/cluster/auto-failover/reset` sets the counter to 0 (a completed rebalance does too). Two failures at once and a rebalance running at the start are not tested on a cluster.

## Switchover (planned)

`failoverServer` with `mode: graceful` moves the primaries of a live server to standbys that stream from them. For each group it pauses the writes, lets distributed transactions end, stops the old primary cleanly, proves that the standby replayed everything (the shutdown checkpoint), then promotes it. Any failure before the promotion rolls back: the old primary takes the writes again, and the task ends `failed` with `standby_behind`, `switchover_unproven`, `cannot_quiesce` or `prepared_transactions_pending`. The task can be cancelled until the promotion begins. Limits: the map group cannot be switched over yet, and the pause of writes is not kept across a restart of `kingresd`.

`POST /api/v1/replication/restore-preferred-primaries` (operation `restorePreferredPrimaries`) switches groups back to their home servers after a failed server returned, one group at a time, also with `dryRun`.

## Operating notes

- **Settings.** The timings (`heartbeat-interval` 1s, `suspect-timeout` 5s, `failure-timeout` 10s, `lease-duration` 10s, `lease-renew` 2s, `lease-margin` 3s) and the client entry point are listed in [[Configuration]]. The lease settings must be equal on every server (`lease_settings_differ`).
- **Replica count.** `PATCH /settings/cluster` with `defaultReplicaCount` (0 to 3) starts the task `standby.reconcile`, which adds, removes and rebuilds standby instances until every group has that many. A group without a standby has no failover target; the alert `groupUnderReplicated` (warning) shows fewer standbys than the count, and `groupWithoutSynchronousStandby` (critical) shows that the primary no longer waits for an unreachable standby, so acknowledged commits exist on one server only.
- **Lost lease.** The alert `leaseLost` (critical): the `kingresd` that runs a group's primary could not renew the lease in time; for a group with a standby the instance was stopped (fenced), for a group without one it keeps running and the alert is the only effect.
- **Rebalance and failover exclude each other.** A failover first stops a running rebalance and nothing resumes it afterwards ([[Rebalancing]]).
- **Map group.** The failover of the server that holds the primary of the map group (the leader) is started in mode `hard` only; a dry run and a graceful switchover of the map group answer `unsupported_operation`. The certificate authority key is not escrowed (see [[Cluster Setup]]).
- **Console.** The Replication page shows the groups, the last failover, the lease and whether a commit waits for a standby; the dialogs plan, run and report a failover, switch a group over and restore preferred primaries.

## Design and review status (ha-phase5-part2)

The implementation is designed in ten increments ([design](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5-part2.md)).

| Increments | State |
|---|---|
| 0 to 2: standbys in the catalog, leases and instances per group, lease transfer, read calls | Built; reviewed twice ([first](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-17-kingresd-failover-increments-0-2.md), [fixes](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingresd-failover-fixes.md)); five lower findings open |
| 3: failover of an ordinary group by hand | Built; [reviewed](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingresd-failover-increment-3.md); its fixes are not reviewed |
| 4: the old primary after a failover | Built, covered by the review of 4 to 7 |
| 5: map group failover by hand | Built, covered by the review of 4 to 7 |
| 6: automatic failover | Built, covered by the review of 4 to 7 |
| 7: switchover, first part (`graceful`) | Built, covered by the review of 4 to 7 |
| Console parts | Built (dialog, progress, report, settings, banner, switchover, restore) |

The review of increments 4 to 7 ([report](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md)) found three high defects, being fixed: after a promotion that began and timed out, a switchover could still hand the writes back to the old primary, so what the promoted standby had acknowledged could be lost; a repeated request for a map group failover could not accept a loss of data; and a switchover whose rollback failed left nothing to repair the paused writes. It also found seven medium defects. A test of the next round found that after a switchover the old primary keeps access rules that shut `kingresd` out, so it is not watched as a standby; this is also being fixed.

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/control-plane/internal-api.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/internal-api.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml)
- [kingres/docs/design/ha-phase5.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5.md)
- [kingres/docs/design/ha-phase5-part2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5-part2.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md)
- [kingres/docs/adr/0011-replica-count-per-cluster.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0011-replica-count-per-cluster.md)
- [kingres/docs/adr/0012-patroni-bundled-failover.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0012-patroni-bundled-failover.md)
- [kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md)
- [kingres/docs/adr/0021-failover-in-kingresd.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0021-failover-in-kingresd.md)
