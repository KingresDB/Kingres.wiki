# Control Plane and REST API

`kingresd` is the control-plane server of KingresDB. It runs on every server of a cluster and serves, on one port (default `127.0.0.1:8091`), the management REST API and the embedded [[Web Console]]. The REST contract is `kingres/api/openapi.yaml`, **revision 0.34.0** in 0.1.0 and 0.1.1 (178 operations on 142 paths and 330 schemas); 0.2.0 has **0.35.0** (14 operations added for extension management, 192 in all, additive only; released in 0.2.0, see [[Extensions]]); 0.2.1 has **0.37.0** (199 operations, additive only: six added for the ledger checks and the audit of the publication at 0.36.0, and `resumeTask` at 0.37.0; 0.2.2 and 0.2.3 keep it); 0.3.0 has **0.41.0** (257 operations on 205 paths, additive only), 0.3.1 has 0.42.0, 0.4.0 has 0.53.0 and 0.4.1 has **0.54.0** (358 operations on 280 paths, additive in every revision; one behaviour changed in 0.4.1: a start of an outgoing live transfer without `targetAddresses` has to acknowledge `transfer_role_any_address`), OpenAPI 3.1, base path `/api/v1`.

## Roles of kingresd

- **Agent.** On each server it creates, configures, starts and stops the PostgreSQL instances (`initdb`, `postgresql.conf`, `pg_hba.conf`, `pg_ctl`), holds the server's certificates, and sends heartbeats.
- **Manager (leader).** One server is the manager leader: the server that runs the primary of the map group ([ADR 0018](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md)). It runs tasks and the recurring jobs. A mutating cluster operation that reaches another server is forwarded to the leader, and the response is the leader's.
- **Client router.** An optional TCP entry point that forwards client connections to the current primary, or to a local standby for lag-tolerant reads (see [[High Availability]]).

`kingres-cli`, the command-line client of the API, is part of release 0.2.0 (2026-11-30) (`kingres/control-plane/cmd/kingres-cli`); 0.1.0 and 0.1.1 have only `kingresd` and `kingres-watchdog`, so with them use the REST API or the console. See [[Command Line Client]].

State that belongs to the control plane (tasks, cluster settings, server groups, alerts, managed network rules) lives in a system database, `kingres_system`, schema `kingres_cp`, with embedded migrations ([ADR 0019](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0019-cluster-state-in-a-system-database.md)). There is no bundled metrics store: `kingresd` samples and exports metrics itself ([ADR 0020](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0020-no-bundled-metrics-store.md)). Panel accounts are PostgreSQL roles ([ADR 0015](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md)).

## Status

The control plane is part of the first release, 0.1.0, published on 2026-11-28, and of every release since; the current one is 0.5.6 (2026-12-21, [[Release Notes]]). It covers setup, servers, databases and tables, roles and grants, network access, rebalance and drain, high availability (standbys, failover, switchover of the map group, escrow of the CA key), the ledger operations, configuration from the console, distributed schemas, the table lifecycle and the export and import of tables and databases. It passes its integration suite on PostgreSQL 18 and 19. For the state of each phase see [[Status and Roadmap]].

## Running it

```
cd kingres/control-plane
go build -o kingresd ./cmd/kingresd
./kingresd -pg-dsn "host=127.0.0.1 port=5432 dbname=postgres user=kingresd password=..." -data-dir ./data
```

While a node is `uninitialized`, `kingresd` writes a one-time setup token to `<data-dir>/setup-token` and logs only the file name. `GET /api/v1/setup/state` and `/healthz` work at once.

Start a one-server cluster by hand (from the README):

```
kingresd -data-dir /var/lib/kingres -pg-bin-dir /opt/kingres/bin -listen 127.0.0.1:8091
curl -s -X POST http://127.0.0.1:8091/api/v1/setup/init-cluster \
  -H "X-Setup-Token: $(cat /var/lib/kingres/setup-token)" -H 'Content-Type: application/json' \
  -d '{"clusterName":"prod","admin":{"username":"root_admin","password":"a-long-password"},
       "dataPaths":{"dataDirectory":"/var/lib/kingres"},"memoryQuota":{"totalMegabytes":4096}}'
curl -s http://127.0.0.1:8091/api/v1/setup/state
```

See [[Cluster Setup]] for the whole procedure, ports and certificates. A second server joins with `POST /api/v1/setup/join-cluster` (it registers with the leader at `existingNodeAddress`, receives the certificates, and creates a primary of a new shard group and the standby of a neighbouring group; it appears as `pendingRebalance` and no data moves until a rebalance is started). Joining, adding and removing servers need `internal-listen`, the mutual-TLS listener of the internal server-to-server API (by convention the REST port plus one). See [[Configuration]] for the settings and [[Installing and Packaging]] for the package.

## Rebalance

A rebalance is one task of kind `rebalance` on the leader: check the cluster, compute the plan, move buckets (and distributed schemas) one at a time, write the report. It can be stopped and started again, is taken over after a restart or a leader change, and has a page in the console. The plan can be by bucket count or by disk size, servers have weights, an automatic mode exists (off by default), and a drain empties a server for removal and hands the map group over. See [[Rebalancing]] for the procedure and [[Sharding]] for bucket moves in the extension.

## Authentication model

- `POST /auth/login` signs in a PostgreSQL role by user name and password. The role needs `LOGIN` and membership in at least one cluster role. The response sets the `kingres_session` cookie (HttpOnly, Secure, SameSite=Strict) and a CSRF token that browsers send as `X-CSRF-Token` on every mutating request. With `issueToken: true` the response also holds a bearer token for scripts.
- A session belongs to the server that created it: the same value on another server is 401, and a restart ends the session. A client signs in once per server.
- The four cluster roles are memberships in `kingres_admin`, `kingres_ops`, `kingres_readonly` and `kingres_stats`, with the hierarchy admin > ops > readonly > stats. Every operation names its minimum role in `x-required-role` (the contract has 76 operations for admin, 23 for ops, 68 for readonly, 4 for stats and 7 without a role).
- The setup operations use the one-time `X-Setup-Token` header, and only from loopback addresses unless `allow-remote-setup` is true.
- Every request passes one guard in this order: node-state gating, cross-site check, rate limit, authentication, CSRF check, role check, query-parameter validation, then the handler. Audited operations are written to an append-only audit log.
- Errors are RFC 9457 `application/problem+json`; long-running operations answer 202 with a `Task` and a `Location` header.

See [[Security Model]].

## Operation groups

All paths are below `/api/v1`. The list is taken from `openapi.yaml`; the full list of 178 operations with their roles, the error codes and the versioning rules are on [[REST API Reference]].

| Tag | Paths (examples) |
|---|---|
| Health | `/healthz`, `/readyz` |
| Auth | `/auth/login`, `/auth/logout`, `/auth/session` |
| Setup | `/setup/state`, `/setup/init-cluster`, `/setup/join-cluster`, `/setup/token-check` |
| This server | `/this-server`, `/this-server/resources`, `/this-server/instances`, `/this-server/instances/{instanceId}/start`, `/stop`, `/restart`, `/this-server/settings`, `/this-server/leave-cluster`, `/this-server/logs` |
| Cluster, Servers | `/cluster`, `/cluster/summary`, `/servers`, `/servers/{serverId}`, `/servers/{serverId}/failover`, `/servers/{serverId}/drain`, `/servers/{serverId}/drain-preview`, `/servers/{serverId}/certificates/renewals`, `/servers/{serverId}/certificates/revocations`, `/certificate-authority/escrow`, `/server-groups` |
| Databases, Tables, Shards | `/databases`, `/databases/{databaseName}`, `/databases/{databaseName}/tables`, `.../tables/{tableName}/distribution`, `.../tables/{tableName}/partitions`, `.../tables/{tableName}/storage`, `.../tables/{tableName}/partition-policy`, `/databases/{databaseName}/schemas`, `/databases/{databaseName}/colocation-groups`, `.../buckets/{bucket}/split`, `/databases/{databaseName}/bucket-distribution` |
| Data transfer | `.../tables/{tableName}/export`, `.../tables/{tableName}/import`, `/databases/{databaseName}/export`, `/database-imports`, `/data-uploads`, `/data-exports` |
| Replication, failover | `/replication/topology`, `/replication/restore-preferred-primaries`, `/failover`, `/failover/map/abandon`, `/failover/reports`, `/settings/cluster/auto-failover/reset` |
| Rebalance | `/rebalance` (status and start), `/rebalance/plan`, `/rebalance/stop`, `/rebalance/reports`, `/rebalance/reports/{reportId}` |
| Tasks | `/tasks`, `/tasks/{taskId}`, `/tasks/{taskId}/cancel` |
| Roles, Grants, Network access, Audit, Settings | `/roles`, `/roles/{roleName}`, `/cluster-roles`, `/grants`, `/settings/network-access`, `/audit`, `/settings/cluster` |
| Configuration | `/config/parameters`, `/config/changes/preview`, `/config/changes`, `/config/servers`, `/config/summary`, `/config/time`, `/config/time-zones`, `/config/restarts` |
| Ledger | `/ledger/status`, `/databases/{databaseName}/ledger/blocks`, `.../digests`, `.../verifications`, `.../inclusion-proofs`, `/ledger/signing/keys`, `/ledger/publication`, `/ledger/anchor-targets`, `.../ledger/anchors`, `.../ledger/bundles`, `.../ledger/client-keys`; `/ledger/publication/audit`, `.../ledger/check-reports` and `.../ledger/publication/audit/acknowledge` (0.36.0, in 0.2.1) |
| Query | `/query`, `/query/statements/{statementId}/cancel` |
| Alerts, Logs, Metrics | `/alerts`, `/logs`, `/metrics/query` |

Every operation is built (178 of 178 at 0.34.0, 192 of 192 in 0.2.0, 199 of 199 in 0.2.1, 0.2.2 and 0.2.3; 257 of 257 in 0.3.0 and 0.3.1 (contract 0.42.0, additive), with the 20 operations of the upgrade of a cluster, the 7 of phase 16 and the 31 of Warm-up; the contract of 0.4.0 has 358 operations, and a 0.4.0 server serves its own document at `GET /api/v1/openapi.yaml`); `unsupported_operation` (422) is left for a request that a server cannot run, and, in release 0.2.0 and earlier, for the anchors check of `startLedgerVerification` (built in release 0.2.1). The reference is `openapi.yaml` itself; conventions are in `kingres/api/README.md`. Example calls:

```
POST /api/v1/auth/login        {"username":"alice","password":"s3cret","issueToken":true}
GET  /api/v1/rebalance
POST /api/v1/servers/{serverId}/failover   (body: {"mode":"hard","dryRun":true})
```

## New in 0.5.6

- **Contract 0.61.0, additive** (399 operations on 313 paths): the operation `repairRestoredTableLedger` (`POST /databases/{db}/schemas/{schema}/tables/{table}/ledger/repair-restored`, `kingres_admin`; issue 105), `FailoverPlan.warnings` (a two-server cluster says so; issue 111), `BackupOverview.runReadiness` (issue 114), and the problem codes `backup_archive_waiting` and `mirror_targets_database` ([[REST API Reference]]).
- **Rebalance.** The plan, the preview, the `needed` check, the automatic mode and the drain balance each sharded database on its own over the servers (issue 110); `movesTotal` of a report is done + failed + skipped ([[Rebalancing]]).
- **Backup.** `POST /backup/runs` answers 409 `backup_archive_waiting` between `backup enable` and the restart of the instances, a scheduled time is skipped with that reason, and the overview shows `runReadiness` (issue 114). `backup enable` also works on a single server without the internal API (issue 108).
- **Other.** `dropDatabase` is refused with 409 `mirror_targets_database` while a mirror of change data capture targets the database, in any state of the mirror; `listDatabases` and `getDatabase` fill `ledgerSummary` (issue 106); a session takes a new atomic visibility mode at its next transaction (issue 101); the survivor of a two-server cluster says why it refuses a failover (issue 111); a standby member that the primary rejects is reported as rejected (issue 113); `--wait` follows a task through a short 503 (issue 109).

## New in 0.5.5

- **Contract 0.60.0, additive** (398 operations on 312 paths): `StoredSecretKind` lists `cdc-source` and `LiveTransferIncomingTable.keyColumns` is new and optional ([[REST API Reference]]). `GET /cdc/servers` answers `[]` for a server without runners or drivers; `listDatabases` leaves out the private databases of the service; an incoming live transfer is refused before the start when the distribution column is not part of the key (422 `preflight_failed`); `kingres_shard.serializable_across_groups` is a cluster-only parameter in the configuration API (the server and server group levels are refused with `config_level_not_allowed`).

## New in 0.5.4

- **Contract 0.59.0, unchanged** (398 operations on 312 paths): only descriptions were corrected ([[REST API Reference]]).
- **Backup settings.** A stored settings document that no longer validates answers 422 `backup_setting_conflict` on `GET` and `PATCH /backup/settings`; the `PATCH` of an operator is laid over the whole document and the result is validated, so it can repair a value that is out of range or two values that disagree (a document with an unknown name or a wrong type stays refused and is not written).
- **Addresses.** The address of a Debezium source is checked whenever a runner gets its login; live transfers and S3 endpoints read an IPv4 address inside `64:ff9b:1::/48` or Teredo as the address it carries; the rule of GitHub release downloads also refuses `64:ff9b:1::/48`; guesses of the setup token through the state of a new node count per IPv6 /64.
- **Requests.** A NUL byte or text that is not UTF-8 in a path or query value is 400 `validation_failed`; `POST /cdc/release` checks its limits before it starts a task.
- **Scheduler and upgrade store.** A gated job that is started again waits for its pass still running; the store reserves the space of a package of unknown size.

## New in 0.5.3

- **Contract 0.59.0** (398 operations on 312 paths, additive): `InstalledPackage.name` has the value `kingres-cdc`; no operation is added ([[REST API Reference]]).
- **Change data capture.** `kingresd` lists the package `kingres-cdc` from its package record; `GET /cdc/servers` reports per server the package, the runtime, the drivers, the socket, the runners and the free memory (new internal call `POST /host/cdc`); the test of a Debezium source works; a mirror start or a source test inside a container is refused with 422 `not_available_in_container` ([[Change Data Capture]]).
- **`add_node`** confirms the prepared transaction of a node it adds when that node can answer (the node needs plpgsql).
- **Failover and rewind.** `pg_rewind` and `pg_controldata` run with `LC_ALL=C`; the refusal of a mirror step while a group has no primary says what to do; a planned switchover that finds no row to mark logs a warning ([[Release Notes]]).

## New in 0.5.2

- **Contract 0.58.0** (398 operations on 312 paths; **not only additive**, see the Breaking list on [[Upgrades]]): the REST server refuses what the contract refuses, and the contract says what the server answers. One operation is added, `deleteBackupRepository`.
- **An MCP server** for AI agents is part of `kingres-cli`; it calls this REST API with the sign-in of the person and changes neither `kingresd` nor the contract ([[MCP Server]]).
- **Planned switchover** without the long pause and without a needless rebuild of the other standby ([[High Availability]]).
- **Sign-in and metrics.** Failed sign-ins fill the bucket of the role and address; `GET /setup/state` of an initialized server tells a caller without a session nothing about its address or host name; `/metrics` counts refused scrape tokens per client address (429 after ten in a minute; `-trusted-proxies` makes the client named by `X-Forwarded-For` the key; `kingresd` warns at start when `-metrics-token` is shorter than 32 characters).
- **Extensions after an image-only roll** are brought to the package version in the system database by the leader's job `extension.update` ([[Upgrades]]).
- **Fixes** of the review of the server: backup, restore, change data capture (a changed driver waits for an administrator, 409 `driver_changed`), warm policy (partial `options`), cluster and failover ([[Release Notes]]).

## New in 0.5.1

- **Contract 0.57.0** (397 operations on 312 paths, as in 0.5.0): one new alert kind, `systemMigrationPending`, and the upgrade state `mixed` also when the servers run different builds and no run was recorded; `serverGroup` of `addServer` and `joinCluster` must be null or left out (the server always refused a group; `updateServer` sets it afterwards). A client built for 0.56.0 keeps working ([[REST API Reference]]).
- **A migration loop.** `kingresd` applies every pending migration of the system database as soon as the system database of the server is writable, tries again every five seconds until it works and checks again every minute (a system database that moves to the server in a failover is migrated too). When the migration fails for three minutes it raises the critical alert `systemMigrationPending` and clears it when the migration works (issue 87; [[Monitoring and Alerts]]).
- **Failover while the leader is gone.** A server that has not heard the manager leader for `leader-loss-bound` answers the failover status, the repeated request with `allowDataLoss` and the abandon from its own copy of the roles (task 0 only, the map group); other tasks are still read from the leader. Two new internal peer calls, `POST /failover/map/attempt` and `GET /failover/map/status`, are not part of the public contract; a 0.5.0 server answers them 404 and a 0.5.1 server handles that (issues 83 and 86; [[High Availability]]).
- **Reads of the upgrade are answered by the leader** (`GET /upgrade` and the releases, the keys and the settings of the upgrade), the preflight and the start count the open critical alerts of the whole cluster, and a key that every server lists from its image files is recorded as trusted (issues 88, 89 and 91; [[Upgrades]]).
- **Databases and extensions.** A database create or drop is made on the primaries a server runs and skips a server that runs none; the extensions of KingresDB itself are updated on every server by `updateDatabaseExtension`; a failed step of the sharding or ledger setting on another server answers 409 with the server and the reason (issue 90; [[Extensions]]).
- **Registration of primaries.** Enabling sharding registers every primary of the cluster in the catalog of the database, and the leader's reconcile repairs a catalog that lacks some (issue 84).
- **Fixes.** The issues 83 to 91 ([[Release Notes]]).

## New in 0.5.0

- **Contract 0.56.0** with 397 operations on 312 paths (0.54.0 and 358 in 0.4.1): 0.55.0 added the six operations of the incoming live transfer, 0.56.0 the 33 operations of the tag `Cdc`, the Db2 options of a mirror, `passwordVerifier` of roles and `lease.enforcedBy` ([[REST API Reference]]).
- **Task kinds.** `transfer.in.prepare`, `transfer.in.postcopy` and the finish steps (`in.fin.quiet` and others) for the incoming transfer, and for a mirror `cdc.preflight`, `cdc.prepare`, `cdc.snapshot.table`, `cdc.stop`, `cdc.guard.repair`, `cdc.resumeAfterRestore`, `cdc.release`, `cdc.abandon`, `cdc.cutover.plan`, `cdc.cutover`, `cdc.cutover.cancel` and `cdc.finish`: one unfinished task per mirror (the mirror is a record with a state and a keeper; a task is a short list of steps around it). None of them is in a row against a failover.
- **Settings added.** The `cdc` block of the cluster settings (`cdc.maxMirrors`, `cdc.runnerMaxRestarts`, `cdc.guardRepair`, `cdc.guardAuditSeconds`, `cdc.heartbeatSeconds`, `cdc.applyGroupTx`, `cdc.applyBatchRows`, `cdc.applyMaxTps`, `cdc.structurePollSeconds`, `cdc.frameMaxBytes`, `cdc.inflightBytes`, `cdc.snapshot.chunkRows`, `cdc.cutover.quietSeconds`, `cdc.cutover.sequenceMargin`; off until `cdc enable`), and for the live transfer `liveTransfer.enabled`, `liveTransfer.paused`, `liveTransfer.copyWorkers`, `liveTransfer.cutoverWaitMinutes`, `liveTransfer.maxRetainedWalBytes`, `liveTransfer.spoolQuotaBytes` and `liveTransfer.retentionDays`. Per mirror: `onTruncate`, `nameCase` and the Db2 `heartbeatTable` options. The settings that the design named and the guide lists as not in 0.5.0 are not accepted ([[Change Data Capture]]).
- **The supervisor.** `kingresd` looks at the primary instances of its server every two seconds and starts a crashed one again through the lease manager ([[High Availability]]).
- **Exclusion rules.** `KX031` to `KX033` for mirrors (migration 0062, [[Data Model System Database]]): an active mirror refuses the tasks that close or copy its database or load into it, and a table operation on a table it mirrors (409 `mirror_active`); no rule refuses a failover.
- **Role verifier.** `passwordVerifier` makes or changes a role with a ready SCRAM-SHA-256 verifier; md5 and other formats are refused and the value is never returned, logged or audited.
- **Fixes.** The issues 73 to 82 ([[Release Notes]]).


## New in 0.4.1

Contract 0.54.0 (additive in its schema): the optional members `buckets.unknown` and `underReplicatedGroups` of the cluster summary (a server that does not report is never counted as 0 buckets, and a cluster with groups below `replicaCount` is `degraded`); `ShardGroup.failover` is now answered for every group of `getReplicationTopology`; the optional member `targetAddresses` of `startLiveTransfer`; the problem code `no_cluster_role` (403 at the login of a PostgreSQL role that is in no cluster role, given only after the password was proved); the 409 `server_unreachable` of `GET /servers/{id}/wal-directory` of a dead server; `resources` of `GET /servers` and `GET /servers/{id}` and `estimatedRows` and `sizeBytes` of a distributed table filled in; `progress.percent` of a rebalance task carries the progress of its run; `applyStatus` of the network access lists every server; the ledger status carries `publication` and `anchoring`; the failover and restore plans carry the state of each candidate standby; every target time of a restore is read as RFC 3339; and the OpenAPI texts of phase 8 say "released in 0.4.0". **Not additive in one behaviour:** a start of an outgoing live transfer without `targetAddresses` is refused (422 `preflight_failed`) until it acknowledges `transfer_role_any_address`. A role holds at most 20 live sessions per server, so a script that signs in at every run loses its older tokens before `expiresAt`; a token also ends at a restart of the server that issued it.

## New in 0.4.0

- **Operation groups.** The contract is 0.53.0 with 358 operations on 280 paths. New tags: `Secrets` ([[Credential Store]]), `Backup` ([[Backup Restore and PITR]]), the clone and snapshot operations ([[Clone and Snapshots]]), `LiveTransfer` ([[Live Transfer]]), the atomic visibility operations ([[Atomic Visibility]]), the ledger witness and notary operations ([[Ledger]]), adoption (`listUnmanagedDatabases`, `getDatabaseAdoption`, `adoptDatabase`; [[Adopting a Database]]) and `Reference` (the served OpenAPI document). The list is on [[REST API Reference]].
- **Task kinds** include `backup.enable`, `backup.verify`, `backup.repokey`, the restore tasks (and `backup.restore.rollback`), `database.clone`, `database.reopen`, `database.snapshot.create|delete|revert`, `table.snapshot.create|delete|revert`, `database.adopt`, `secret.rekey`, `atomicVisibility.setMode`, `cluster.upgrade.image` (the image run of the upgrade by the operator) and the live transfer tasks. 93 task kinds and 131 alert kinds exist in the contract of 0.4.0.
- **Exclusion rules.** Tasks that must not run together are kept apart by exclusion rules in the system database, each with a code (`KX...`). 0.4.0 adds `KX013` to `KX023` for backup and restore, clone and snapshot, adoption (`KX022` and `KX023`) and the other new tasks, and the image run of the upgrade takes part in `KX011` and `KX012` (migration 0052). In short: a restore, a clone, an adoption, a rebalance and an upgrade refuse to run beside each other, and a failover is never refused for them. While the marker of a restore holds, server-changing operations answer 409 `restore_in_progress`.
- **Settings added.** `backup.*` and the groups `archive`, `summarizer`, `retention`, `verification`, `restore`, `restorePoints`, `alerts` and `barrier` of backup ([[Backup Restore and PITR]]); `clone.*`, `databaseSnapshots.*` and `tableSnapshots.*` (the settings group "Clone and snapshots"); `liveTransfer.*`; `analytics.trustedOwners` (and the deprecated `analytics.allowNonSuperuserOwners`); the config file entry `secrets-key-file` (the setting `secrets.keyFile`) and the flag `certificate-dns-names`; `kingres_shard.dtx_window` and the other settings of atomic visibility.
- **Audit.** New audit events include `adoptDatabase` (also when the request is refused) and the audit of the trusted owners.

## Process model

- **One unit.** The package has one systemd unit, `kingres.service`: `kingresd` starts and adopts the PostgreSQL instances, which are independent processes. A crash or a restart of `kingresd` leaves the database running (to restart only the manager send it `SIGTERM`); `systemctl stop` stops the database too (`ExecStop` runs `kingresd -stop-instances`; `KillMode=process`, `TimeoutStopSec=120`). `kingresd` sends `READY=1` and `STOPPING=1` to systemd. The unit is sandboxed (no capabilities, `ProtectSystem=strict`, writes only under `/var/lib/kingres`).
- **Watchdog.** `kingres-watchdog` is a small standard-library program next to `kingresd`; it covers a dead or hung `kingresd` by reading a lease file that `kingresd` replaces after every renewal (it holds no time of day) and stopping the instance with an immediate shutdown when the lease would have lapsed. See [[High Availability]].
- **Scheduler.** The manager leader runs the recurring jobs. On becoming leader it waits one `lease-margin`, increments the term and starts its jobs; every write made under a term is guarded by it.
- **Task engine.** Tasks are durable, resumable step by step, and fenced by leases and an epoch: a holder that lost a lease writes nothing. A task is claimed by one server at a time.

## Internal API

Servers talk to each other over a separate TLS 1.3 listener (`internal-listen`, mutual TLS under the cluster certificate authority; the public listener never accepts a client certificate and the internal listener never accepts a session or token). It is not part of the public contract, carries the header `X-Kingres-Internal-Version` and a server answers 409 `version_mismatch` to a peer of another version. The certificate is checked at every request, and a revoked or expired certificate is refused. The calls are authorised by a fixed table: leader-only calls (instances, trust, certificates, globals, apply) cannot be made by a server that is not the leader. See [[Cluster Setup]] and [[Security Model]]. Reference: [internal-api.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/internal-api.md).

## Headers and cookies

Every response of the listener, including errors, the console files and `/metrics`, carries a strict content security policy (`default-src 'self'`, no inline script or style, no external origin, `frame-ancestors 'none'`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Cross-Origin-Opener-Policy` and `Cross-Origin-Resource-Policy: same-origin`, and a `Permissions-Policy` that disables camera, microphone and geolocation. `Strict-Transport-Security` is sent only when TLS is on (`tls-cert-file` set), never over plain HTTP, and `X-Forwarded-Proto` is not trusted. API responses, errors and `/metrics` are `no-store`; `index.html` is `no-cache`; hashed assets are `public, max-age=31536000, immutable`. A TLS-terminating proxy in front of a plain `kingresd` must add HSTS itself. The session cookie is `kingres_session`, `HttpOnly; Secure; SameSite=Strict`, with no `Domain`; `Secure` is set even without TLS, as the contract states.

## Observability

Structured logs (text or JSON, no query strings, headers or bodies), the audit log `audit.jsonl`, alerts (`GET /alerts`), cluster-wide log search, and metrics: a short in-memory history for the console charts and a Prometheus-format `/metrics` endpoint for an external store (no bundled metrics store, [ADR 0020](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0020-no-bundled-metrics-store.md)). The alert kinds and their meaning are on [[Monitoring and Alerts]].

## The settings of kingresd

Flags, environment variables and defaults are on [[Configuration]]; they are defined in `kingres/control-plane/internal/config`.

## Related pages

[[Administrator Guide]], [[REST API Reference]], [[Cluster Setup]], [[Servers Databases and Roles]], [[Rebalancing]], [[High Availability]], [[Configuration]], [[Web Console]], [[Upgrades]].

## Tests

`go vet ./...`, `gofmt -l .`, `golangci-lint run ./...` and `go test ./...` need no database. Integration tests run against real PostgreSQL instances when `KINGRES_PG_BIN` is set; `scripts/run-integration.ps1` runs them in WSL2 and takes `-Install` to test another major. See [[Development and Testing]].

## Sources

- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md)
- [kingres/control-plane/internal-api.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/internal-api.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/openapi.yaml)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/README.md)
- [kingres/docs/design/control-plane-2.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/control-plane-2.md)
- [kingres/docs/design/control-plane-3.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/control-plane-3.md)
- [kingres/docs/design/shard-phase4.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/shard-phase4.md)
- [kingres/docs/design/shard-phase10.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/shard-phase10.md)
- [kingres/docs/adr/0014-one-package-panel-on-every-node.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0014-one-package-panel-on-every-node.md)
- [kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md)
- [kingres/docs/adr/0016-go-backend-react-frontend-openapi-first.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0016-go-backend-react-frontend-openapi-first.md)
- [kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md)
- [kingres/docs/adr/0019-cluster-state-in-a-system-database.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0019-cluster-state-in-a-system-database.md)
- [kingres/docs/adr/0020-no-bundled-metrics-store.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0020-no-bundled-metrics-store.md)
