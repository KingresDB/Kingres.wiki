# Runbooks

Procedures for the situations an operator meets. Every step comes from the design documents, the README of the control plane or the REST contract. **Where the sources document no procedure, the runbook says so and does not fill the gap.** The state of the underlying code is stated for each: several of these parts are built and not independently reviewed, and failover must not be relied on yet ([[High Availability]]). No release exists; nothing here has been used on a production cluster. Alerts named here are described in [[Monitoring and Alerts]]; error texts in [[Troubleshooting]].

All REST calls need a signed-in session with the role named in the contract; changing operations are audited ([[REST API Reference]]).

## A server is lost

State: failover is built and **not to be relied on** ([[High Availability]]).

1. The manager leader raises `serverSuspect` after `suspect-timeout` (default 5s) without heartbeats, then `serverDown` after `failure-timeout` (default 10s). The leader is the server that runs the primary of the map group; if that server is the lost one, see the map group case below.
2. Decide whether the server is lost or only unreachable. Nothing in the sources says how long to wait; automatic failover (off by default, not reviewed) waits for `max(timeoutSeconds, 3 x failure-timeout)`, a strict majority of servers reporting it not live, and no failover in the last 5 minutes.
3. Look at the plan without changing anything: `POST /api/v1/servers/{serverId}/failover` with `mode: hard` and `dryRun: true` answers 200 with the plan.
4. Fail over for real with `mode: hard`. A request that could lose asynchronously replicated writes is refused with 409 `failover_needs_decision` (and the alert of that name) until the request says `allowDataLoss`. That is a decision of the operator, not a retry. One group at a time, the map group first; one failover at a time in the whole cluster.
5. Follow the task (`GET /api/v1/tasks/{taskId}`, `GET /api/v1/failover`) and read the report (`GET /api/v1/failover/reports`). Check the alerts `failoverDataLoss`, `splitPromotion`, `oldPrimaryRunning`.
6. When the server returns, its old primary is made a standby of the new primary by itself: `pg_rewind`, or a new base backup when the WAL it needs is gone; only a directory proved to be a former primary is touched. Watch `oldPrimaryNotRebuilt` (after ten minutes or half of `standby-replace-after`, default 30m).
7. If the server never returns, after `standby-replace-after` its standby records are marked for removal and replacements are made on other servers (a dead server gets no new standby). Removing the server itself (`removeServer`) is refused for a `dead` server (422 `node_state_invalid`: fail it over first), for the last server, for a server that holds an instance of the map group and for a server that still owns buckets (409 `server_owns_buckets`). The sources do not describe removing a lost server that still appears in the bucket map; check `GET /api/v1/replication/topology` after the failover.
8. To give groups back to their home servers once the failed server returned: `POST /api/v1/replication/restore-preferred-primaries` (also with `dryRun`).

**The map group.** A failover of the server that runs the primary of the map group is started in mode `hard` and run by a standby of group 0 from a journal that survives a restart of `kingresd`. The new leader holds no key of the certificate authority and raises `certificateAuthorityUnavailable` until the operator restores `pki/ca.key` and `pki/revoked.json` of the old leader from its backup into the `pki` directory of the new leader and restarts `kingresd`. The escrow of that key is not built, so a backup of it must exist. Until then no certificate can be issued, renewed or revoked, `addServer`, `joinCluster`, `removeServer` and `leaveCluster` answer 503 `certificate_authority_unavailable`, and the cluster keeps running on its certificates until they expire.

## A planned switchover

State: built, reviewed with the failover increments 4 to 7, three high defects of that review being fixed ([[High Availability]]).

1. `POST /api/v1/servers/{serverId}/failover` with `mode: graceful`, first with `dryRun: true`. Not possible for the map group.
2. For each group the task pauses the writes, lets distributed transactions end, stops the old primary cleanly, proves that the standby replayed everything, then promotes it. The pause of writes is not kept across a restart of `kingresd`.
3. A failure before the promotion rolls back (the old primary takes the writes again) and the task ends `failed` with `standby_behind`, `switchover_unproven`, `cannot_quiesce` or `prepared_transactions_pending`. Read the code, fix the cause (a lagging standby, open prepared transactions), start again. The task can be cancelled (`POST /api/v1/tasks/{taskId}/cancel`) until the promotion begins.
4. The review found that a promotion that timed out could still be followed by a hand back of the writes to the old primary, and that a failed rollback left the paused writes unrepaired. If a switchover task fails, check the writes of the old primary with your own eyes before continuing. The sources give no repair command.

## A disk is full or filling

The monitor raises `diskSpaceLow` at 90% (warning) and 95% (critical) of the data disk. **The sources document no procedure for a full disk**; the contract reserves a problem code `insufficient_disk` for a later increment, and the README of the control plane says the free-disk check of a rebalance is not verified on real servers. What the sources do say:

- A standby whose replication slot holds more WAL than the warning limit raises `replicationLagHigh`; the slot is dropped at the retention limit and the standby is then rebuilt.
- The instance log is under `/var/lib/kingres/instances/1/pgdata/log/` in a package install and is rotated by weekday.
- The audit log rotates at 64 MiB and its segments are never deleted.
- The strategy of a rebalance by disk size and the draining of a server are phase 10, designed and not built ([[Status and Roadmap]]).

Anything beyond that (adding a disk, moving data) is ordinary PostgreSQL administration that this documentation does not cover.

## A rebalance stops or fails

State: built, reviewed in three rounds; the fixes of the third round are not reviewed again ([[Rebalancing]]).

1. `POST /api/v1/rebalance/stop` stops it: the move in flight is cancelled (undone before the switch; a move that is switching is waited for), the run is recorded `stopped` and the task is `paused`. `POST /api/v1/rebalance` (`startRebalance`) goes on with the same task. A stopped rebalance does not block `updateServer` and `removeServer`.
2. A failed move is retried after 30 s times its failures, up to three tries; a bucket given up ends the run `failed`, the report is written first and the alert `taskFailed` carries the task. Read the report (`GET /api/v1/rebalance/reports/{reportId}`).
3. Moves skipped because a lease was lost, a required synchronous standby was not in sync or the target disk was low are in the report and are not failures.
4. A rebalance cannot run while a `server.add`, `server.remove`, `server.leave` or `server.failover` task is unfinished, and the reverse; a start is then refused with 409.
5. After a restart of `kingresd` or a change of leader the new leader takes the task over and settles a move left `running` through the extension (`resume_bucket_moves()`). The cancel of a task (`cancelTask`) stops a rebalance like a stop and records the run `cancelled` without a `taskFailed` alert.
6. An instance created before `wal_level = logical` was written needs a restart; the check says so.

## A certificate expires or a renewal fails

State: built and tested with certificates that live seconds; the CA itself is not rotated.

1. The renewal job of each server renews its certificate when less than `certificate-renew-fraction` (default 0.3333) of its lifetime is left. After three failures in a row `certificateRenewalFailed` is raised.
2. To renew by hand: `renewServerCertificates` (`POST /api/v1/servers/{serverId}/certificates/renewals`, role `kingres_admin`, task `certificate.renew`). It is the way for a server whose own job cannot (an expired certificate cannot call the leader; the leader can still call it). It is 409 `certificate_revoked` for a revoked server.
3. If the alert is `certificateAuthorityUnavailable` or the renewals answer 503 `certificate_authority_unavailable`, the leader does not hold `pki/ca.key`: restore it as in the map group case above.
4. The certificate of the cluster CA itself is not rotated by this version. `certificateExpiring` with the aspect `ca` warns one year before the end and is critical 30 days before. **The sources document no procedure for replacing the CA.**
5. The public certificate of the panel (`tls-cert-file`) is the operator's own and is not touched by the renewal job.

To lock a server out: `revokeServerCertificates` (`.../certificates/revocations`, task `certificate.revoke`). The internal API of every server and the PostgreSQL instances then refuse it; open connections run until they end. It never gets a new certificate. A server that owns no bucket is removed with `removeServer` and added again with a new setup token. Revoking a server that owns data is a one-way door in that version. The certificates of the leader cannot be revoked.

## Restore of the system database

The system database `kingres_system` (schema `kingres_cp`) is on the map group ([[Data Model System Database]]). **The sources give no complete restore procedure for it and no automated backup** ([[Backup Restore and PITR]]). What they state:

- After restoring it, restart every `kingresd`, because a restored `ledger_cluster.term` smaller than that of a deposed leader is the one case the design does not close (`ledger-phase7.md`, section 9.4).
- The tiles, checkpoints and anchor records are public data derived from the chains and from keys the host still has; the publisher derives the same tiles and signs the same checkpoints again (Ed25519 is deterministic), and lost anchor records are made again for the latest checkpoint.
- Each holder of the key files keeps `published.json`, the highest size and root of every log. A database that is behind it signs nothing and raises `ledgerSignerUnavailable` with the subject `published-state`. **A real restore has no automatic way back to signing yet** (a medium finding of the latest review of the publication, open). Where every copy of the record is lost or older than the publication, only a mirror or an auditor holding a later checkpoint shows the restore.
- Put the key directory (`ledger/keys`, default `<data-dir>/ledger/keys`) and the passphrase file back from backup before `kingresd` starts. A started `kingresd` that finds no key for an active key row raises `ledgerSignerUnavailable` and signs nothing.
- The CA key and `pki/revoked.json` are files in the data directory, not in the database; they need their own backup.
- A restore to an earlier state of a chain is a fork of the ledger: see the next runbook.

## A ledger chain has diverged

State: detection is complete for block headers on both majors; the publication is built and its fixes were found to hold, with open medium findings ([[Ledger Signing and Publication]]).

The alert `ledgerChainDiverged` (critical) means the head of a chain is lower than what was published, or a published block changed: a restore of an older state, a point-in-time recovery, blocks lost in an asynchronous failover, or tampering. The ledger cannot tell which. Nothing is signed over that chain, nothing repairs it, and the database keeps working; other chains keep being published.

1. Establish what happened (a restore you made, a failover with `allowDataLoss`, or something you cannot explain). If you cannot explain it, treat it as an incident: the published tiles and any anchors hold the old history.
2. If the cut was intended or unavoidable, acknowledge it: `acknowledgeLedgerDivergence` (`POST /api/v1/databases/{databaseName}/ledger/chains/{shardGroupId}/acknowledge`, role `kingres_admin`). The body gives a `kind` (`restore`, `failoverLoss` or `other`), a reason and the database name as confirmation. It answers 409 `chain_not_diverged` when there is nothing to acknowledge.
3. The task `ledger.epoch.start` publishes a signed `epoch-closed` event (with the final size and root, the common height, the kind, the reason and who acknowledged it), freezes the old log for ever, starts a new epoch log built from block 0 of the current chain, and clears the alert. Anchors continue with the next aggregate checkpoint.
4. A verifier compares the two epochs and reports that the history was cut, when and by whom; `--accept-epoch-closed` prints the finding and does not hide it ([[The Verifier]]).
5. A `pg_dump` and restore is not a restore of the chain: it gives an empty ledger with a new chain identity.

## Key rotation, retirement and revocation of the ledger signing key

State: built; reviewed (five medium defects, fixed or stated) ([[Ledger Signing and Publication]]).

- **Back up first.** Back up `<ledger-keys-dir>` and the passphrase file separately and off the cluster whenever a key is created or rotated. The console shows a reminder (`backupAdvised`) until the operator ticks that a backup was made; the tick proves nothing.
- **Create or rotate:** `createLedgerSigningKey` (`POST /api/v1/ledger/signing/keys`). With an active key the call is a rotation; the new key is given to the servers that may become the leader (the leader and the servers that run shard group 0), a signed `key-added` event is published, and the latest checkpoint of every log is signed again. A holder that cannot be reached gets the key later (job `ledger.key.sync`). One key task runs at a time in the cluster.
- **Retire** (the key is no longer used and its past signatures stay valid): `retireLedgerSigningKey` (`.../keys/{fingerprint}/retire`). The key is bound to a maximum tree size, so what it signed stays valid and anything it signs later is refused. Refused with 409 `last_signing_key` when no other key is active and in force.
- **Revoke** (the key is compromised): `revokeLedgerSigningKey` (`.../keys/{fingerprint}/revoke`) with the date it is compromised since. It needs another active key (the control plane never makes one inside a revocation), publishes a signed `key-revoked` event, signs again and deletes key files no server needs.
- **After a change, give auditors a new trust file** from `getLedgerTrustFile` through a channel outside the cluster; verifiers pin the trust file, not the database.
- **All copies of the key lost** with no other active key: the chain and the published history are not harmed but nothing more can be signed. The design offers "Replace lost key" in the console: a new key signs a `key-added` event alone, the key ring is marked `discontinuity: true`, and every auditor must replace their trust file out of band.
- A key task fails with a code such as `key_set_damaged`, `clock` (retryable; the clocks of the server and of the database differ by more than two minutes), `term_over`, `not_leader`, `key_files_remain` or `key_file_missing`. The alert `ledgerSignerUnavailable` shows a damaged set or a missing file.
- Client signing keys of a database (`registerLedgerClientKey`, `revokeLedgerClientKey`) are separate and are described in [[Ledger]].

## A lease was lost

`leaseLost` (critical): no majority of servers renewed the lease of a group in time. With a standby the primary was stopped so that no second primary exists; the instance does not start again without a lease. Without a standby the primary keeps running and writes are not protected by a lease. The sources document no manual step beyond looking at the cluster (`check_cluster()` in the extension, the failover status) and, if a server is gone, the first runbook.

## An old primary is still running

`oldPrimaryRunning`, `oldPrimaryNotStopped`: `kingresd` stops an instance whose role file says primary on a port that the catalog calls a standby (checked every 2 seconds) and the lease keeps the old primary from acting. If the alert stays, the sources document no manual command.

## Sources

- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml)
- [kingres/docs/design/ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-phase7.md)
- [kingres/docs/design/ha-phase5-part2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5-part2.md)
- [kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md)
- [kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md)
