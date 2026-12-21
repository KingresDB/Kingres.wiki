# REST API Reference

A summary of the management REST API of `kingresd`. **Release 0.5.6 (2026-12-21) has contract revision 0.61.0, with 399 operations on 313 paths**, release 0.5.5 (2026-12-20) has 0.60.0 with 398 operations on 312 paths, and releases 0.5.3 and 0.5.4 (2026-12-19) have 0.59.0 with the same operations (0.5.4 only corrected descriptions: twelve places said 422 `validation_failed` where the server answers 400, and `ProblemCode` listed `cutover_not_level` twice; 0.5.2 had 0.58.0 with the same operations, 0.5.1 had 0.57.0 and 0.5.0 had 0.56.0, both with 397 operations, 0.4.1 had 0.54.0 and 358 operations, 0.4.0 had 0.53.0; see "Revisions 0.43.0 to 0.61.0" below). 0.61.0, 0.60.0 and 0.59.0 are additive; **0.58.0 was not only additive**: see its row below and the Breaking list on [[Upgrades]]. The contract is [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/openapi.yaml) (OpenAPI 3.1), **revision 0.34.0** in 0.1.0 and 0.1.1 (0.2.0 has 0.35.0, with 14 operations for [[Extensions]]; 0.2.1 has **0.37.0** with 199 operations, six of them new for the ledger checks at 0.36.0 and one, `resumeTask`, at 0.37.0), with 178 operations on 142 paths and 330 schemas at 0.34.0; **0.41.0 in release 0.3.0 (2026-12-05), not in 0.2.x** (including 0.2.3, which keeps 0.37.0), has 257 operations on 205 paths: 20 new at 0.39.0 for the upgrade of a cluster (phase 19), 7 new at 0.40.0 for external authentication and package state (phase 16) and 31 new at 0.41.0 for Warm-up (phase 20); its conventions are written in [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/README.md). This page does not repeat the spec: it names the groups, the rules that hold for all operations, and the errors. The service itself is described in [[Control Plane and REST API]]; the console is a client of this API only ([[Web Console]]).

## Rules for every operation

- **Base path** `/api/v1`. Plural nouns, kebab-case path segments, camelCase JSON properties.
- **Identifiers.** Instance and shard group ids are integers (the map group is group 0). A server id is an opaque string (its host as stored). Databases, roles, schemas, tables and server groups are addressed by name. Tables are `/databases/{databaseName}/schemas/{schemaName}/tables/{tableName}`.
- **Lists** are objects with `items`. Large lists take `limit` (1 to 500, default 50) and an opaque `cursor` and return `nextCursor`. Small lists (servers, databases, server groups, colocation groups, instances) return everything.
- **Types.** Timestamps are RFC 3339 UTC, sizes are bytes, hashes are 64 lower-case hex characters. A value the server does not know is `null`, never an invented zero.
- **Updates.** `PATCH` is a partial update; `PUT` on a sub-resource replaces it.
- **Request id.** Every response carries `X-Request-Id`, copied into error bodies and audit events.
- **Long-running operations** answer 202 with a `Task` and `Location: /api/v1/tasks/{taskId}`; poll `GET /tasks/{taskId}` (`state` is `pending`, `running`, `paused`, `failed` or `done`, with `progress`). Tasks are durable and idempotent; a conflicting second request is 409 `operation_in_progress`. The setup operations are followed through `GET /setup/state` instead.
- **Forwarding.** A mutating cluster operation received by a server that is not the manager leader is forwarded to it and the client sees the leader's answer; if the leader cannot be reached the answer is 503 `leader_unavailable`.
- **Request pipeline** (in this order): node-state gating, cross-site check, rate limit, authentication, CSRF check, role check, query-parameter validation, handler. Unknown query parameters are 400.

## Authentication

| Mechanism | How |
|---|---|
| Session cookie | `POST /auth/login` with a PostgreSQL role and password sets `kingres_session` (HttpOnly, Secure, SameSite=Strict). The response holds a `csrfToken` that browsers send as `X-CSRF-Token` on POST, PUT, PATCH and DELETE. The token is fixed for the session |
| Bearer token | `login` with `issueToken: true` also returns a `token` for scripts; bearer requests need no CSRF header |
| Setup token | `X-Setup-Token` for `/setup/*` operations, one-time, loopback callers unless `allow-remote-setup` is true |
| Metrics scrape | `/metrics` (outside the contract) takes a stats-role session token or the configured `metrics-token` |

The role needs `LOGIN` and membership in at least one cluster role. A session belongs to the server that issued it; another server answers 401, and a restart ends it. The four cluster roles form a hierarchy `kingres_admin` > `kingres_ops` > `kingres_readonly` > `kingres_stats`; every operation names its minimum in `x-required-role`. The contract has 76 operations for admin, 23 for ops, 68 for readonly, 4 for stats and 7 without a role. An account with only `kingres_stats` reaches `/metrics/query`, `/cluster/summary` and `/auth/*`. Audited operations (those that change something, plus `executeQuery`) are written to an append-only audit log; read it with `GET /audit` (admin). Entries never hold a key, passphrase or credential. See [[Security Model]].

## Errors

Every error is RFC 9457 `application/problem+json` with `type`, `title`, `status`, `detail`, `instance`, the machine-readable `code` and, where useful, `errors[]` (field-level, for `validation_failed`), `sqlState` and `sqlPosition` (for `sql_error`) and `requestId`. **Clients must branch on `code`.** Unexpected failures are 500 `internal_error`.

| Status | Meaning | Codes |
|---|---|---|
| 400 | Malformed request | `bad_request`, `validation_failed` |
| 401 | Not signed in | `unauthenticated`, `invalid_credentials`, `session_expired`, `setup_token_invalid` |
| 403 | Role, CSRF or address | `forbidden`, `csrf_token_invalid` |
| 404 | Unknown resource | `not_found` |
| 405 | Wrong method, `Allow` header, answered before authentication | `method_not_allowed` |
| 409 | State conflict | `conflict`, `already_exists`, `immutable_field`, `rebalance_in_progress`, `operation_in_progress`, `task_not_cancellable`, `last_admin`, `role_in_use`, `optimistic_lock_failed`, `no_replica_available`, `instance_already_running`, `instance_already_stopped`, `server_owns_buckets`, `server_hosts_map_group`, `last_server`, `server_group_not_empty`, `ledger_entry_pending`; the codes added by later revisions (for example `failover_in_progress`, `group_degraded`, `failover_needs_decision`, `version_mismatch`, `cluster_inconsistent`, `nothing_to_rebalance`, `no_receiving_server`, `lease_settings_differ`, `bucket_busy`, `schema_pinned`, `schema_move_in_progress`, `sharding_mode_in_use`, `partition_policy_conflict`, `upload_offset_mismatch`) are listed with the status of the operation that answers them |
| 422 | Well-formed, cannot be done | `unprocessable`, `sql_error`, `unsupported_operation`, `node_state_invalid` |
| 429 | Rate limit on unauthenticated operations | `rate_limited` |
| 503 | Cannot serve now | `node_uninitialized`, `map_group_unavailable`, `leader_unavailable`, `quorum_unavailable`, `service_unavailable`, `system_database_stopped` |

The full closed list is the enum `ProblemCode` (99 values at 0.34.0). Others in it: `certificate_revoked`, `certificate_authority_unavailable`, `internal_api_disabled`, `workbench_busy`, `insufficient_disk`, `nothing_pending`, `rebalance_not_running`, `ledger_not_published`, `origin_prefix_locked`, `signing_key_missing`, `last_signing_key`, `chain_not_diverged`, the configuration codes `config_parameter_unknown`, `config_parameter_managed`, `config_parameter_refused`, `config_level_not_allowed`, `config_value_below_floor`, `config_change_superseded`, `config_restart_order_conflict`, the analytics codes `table_not_eligible`, `extension_unavailable`, `extension_version_mismatch`, `sketch_hash_mismatch`, `extension_missing` and `conversion_refused`, the codes of table and database transfers (`data_transfer_disabled`, `insecure_transport`, `transfer_quota_exceeded`, `upload_incomplete`, `chunk_too_large`, `upload_checksum_mismatch`, `import_header_mismatch`, `import_ledger_policy`, `import_too_large`, `import_end_marker`, `export_untrusted_code`, `export_not_readable`, `large_objects_present`, `schema_unrecognised`, `archive_invalid`, `archive_incompatible`, `archive_statement_refused`, `ledger_restart_not_acknowledged`) and `replicas_cannot_be_kept`, `schema_not_distributable`, `split_unsupported`.

**`unsupported_operation`** (422) means this server version does not implement the operation yet. It is answered after authentication, CSRF and role checks. Clients treat it as "not available in this version", not as a user error. At 0.34.0 every operation of the contract is built; the only place it is still answered is the check `anchors` of `startLedgerVerification`, which is not built, and a call that needs a newer version of an extension than the server has ([[Limitations and Known Issues]]).

## Versioning of the contract

The contract has a revision number, **0.34.0** in 0.1.0 and 0.1.1, **0.35.0** in release 0.2.0 and **0.37.0** in releases 0.2.1 and 0.2.2 (0.36.0 added the ledger checks of phase 18, 0.37.0 adds `resumeTask` and the instances of a preload change; release 0.2.3 keeps 0.37.0). In release 0.3.0 (not in 0.2.x), 0.38.0 adds the descriptions of the extensions (no operation) and **0.39.0** adds the 20 operations of the upgrade of a cluster (phase 19; 219 operations on 175 paths), two task kinds (`cluster.upgrade`, `upgrade.fetch`), ten problem codes, five alert kinds and fourteen audit actions in the README of the contract, all additive; **0.40.0** adds the 7 operations of phase 16 (the stored LDAP bind password and the package state of the servers; 226 operations on 180 paths), also additive; **0.41.0** adds the 31 operations of Warm-up and the WAL move (phase 20, the tag `Warm-up`; 257 operations on 205 paths), four task kinds (`memory.run`, `memory.apply`, `warmup.install`, `wal.move`), five alert kinds, twenty audit actions and thirty problem codes, and lets `resumeTask` take a paused `wal.move` (no new operation), all additive (see [[Memory and Warm-up]]); and a changelog in the README of `kingres/api` from 0.2.0 on. Each entry says whether the revision is breaking or additive. The revision is part of the first release (0.1.0, published on 2026-11-28). 0.34.0 added no operation and one audit action (`releaseMapGroupHold`, written by the local command `kingresd -release-map-hold`, which is not a REST operation). Rules that clients should follow: tolerate unknown enum values (for example alert kinds and audit actions), branch on `code`, and treat a missing optional property as "absent from a server of an older revision". `kingresd -version` prints the contract revision it was built from. The contract is the source of the operation table generated into `kingresd` and of the console's types; both are checked against it.

### Revisions 0.43.0 to 0.61.0 (releases 0.4.0, 0.4.1, 0.5.0, 0.5.1, 0.5.2, 0.5.3, 0.5.5 and 0.5.6)

0.3.1 has 0.42.0 (257 operations on 205 paths). Every revision to 0.53.0 is additive (nothing is removed, nothing that was required becomes stricter); the one permission that is stricter is that `expireBackups` needs `kingres_admin`. Revision 0.54.0 (release 0.4.1) is additive in its schema too, with one behaviour that is not: a start of an outgoing live transfer without `targetAddresses` has to acknowledge `transfer_role_any_address`, otherwise it is refused with 422 `preflight_failed`. The README of `kingres/api` has the full text of each revision; the summary:

| Revision | What it adds |
|---|---|
| 0.43.0 | The credential store (ADR 0067): the tag `Secrets` with `listSecrets`, `getSecret`, `discardStagedSecret`, `confirmSecretRotated`, `rekeyServerStore` ([[Credential Store]]) |
| 0.44.0 | Trusted table owners (issue 57): the cluster setting `analytics.trustedOwners`; fields only |
| 0.45.0 | A table with a DEFAULT partition can have a policy (issue 58): `PartitionPolicy.defaultPartition` and the health problems `defaultPartitionHasRows`, `defaultPartitionNotEmpty`, `gapAhead` |
| 0.46.0 | Adoption (issue 59): `listUnmanagedDatabases`, `getDatabaseAdoption`, `adoptDatabase`; `Database.managed` and `Database.adoption` ([[Adopting a Database]]) |
| 0.47.0 | The OpenAPI document served by the server (issue 61): the tag `Reference` with `getOpenApiYaml` (`GET /api/v1/openapi.yaml`) and `getOpenApiJson` (`GET /api/v1/openapi.json`) |
| 0.48.0 | The upgrade of a cluster by the operator: the Upgrade tag gets the variant of a cluster whose servers all run from the container image |
| 0.49.0 | Backup and restore (phase 22): the tag `Backup`, 41 operations (308 operations) ([[Backup Restore and PITR]]) |
| 0.50.0 | Clone and snapshot (phase 23): 22 operations (330), among them `getCloneSnapshotSettings`, `getDatabaseClonePlan`, `cloneDatabase`, the snapshot operations of a database and of a table, `reopenDatabase` ([[Clone and Snapshots]]) |
| 0.51.0 | Phase 8: 16 operations (346), 12 for the ledger witnesses and notary and 4 for atomic visibility ([[Atomic Visibility]]) |
| 0.52.0 | Phase 24: 12 operations (358) in the tag `LiveTransfer`: the transfers, `rotateLiveTransferSecret`, `setLiveTransferSequences` and the connections ([[Live Transfer]]) |
| 0.53.0 | Issue 66: `getCluster` and `getClusterSummary` answer real open-alert counts, with `openAlerts.partial` and `missingServers` |
| 0.54.0 | Release 0.4.1: the optional members `buckets.unknown` and `underReplicatedGroups`, `targetAddresses` of `startLiveTransfer`, the problem code `no_cluster_role`, the 409 of the WAL directory, `ShardGroup.failover` answered for every group, and corrected texts (phase 8 "released in 0.4.0") |
| 0.55.0 | Release 0.5.0, phase 24 incoming: 6 operations (364): `previewIncomingTransfer` (`POST /live-transfers/incoming/preview`), `startIncomingTransfer` (`POST /live-transfers/incoming`), `getIncomingTransferReport` (`GET /live-transfers/{transferId}/report`), `cutoverIncomingTransfer` (`POST /live-transfers/{transferId}/cutover`), `pauseLiveTransfer` and `resumeLiveTransfer`; the table choice has `ledger`, the cutover body has `acknowledge`; the problem codes `transfer_not_ready` (409), `cutover_not_level` (409) and `acknowledgement_missing` (422) ([[Live Transfer]]) |
| 0.56.0 | Release 0.5.0, phase 25 and issues 76 and 81: 33 operations (397 on 312 paths) in the tag `Cdc` ([[Change Data Capture]]); the Db2 options `heartbeatTable` and `heartbeatTableSeconds` of a mirror; `passwordVerifier` in `POST /roles` and `PATCH /roles/{roleName}`; `lease.enforcedBy` in `GET /replication/topology` (additive, nullable). Nothing is removed and nothing that was required becomes stricter |
| 0.57.0 | Release 0.5.1 (patch release, issues 87, 91 and the removed option `--group`): 0 operations (397 on 312 paths). Additive: `AlertKind` has the value `systemMigrationPending` (the system database of a server could not be migrated for three minutes); the `state` of the upgrade status is `mixed` also whenever the servers run different builds, not only during an install run. Documentation: the example of `addServer` has no `serverGroup`, and the descriptions of `serverGroup` of `AddServerRequest` and `JoinClusterRequest` say that it must be null or left out and that `updateServer` sets the group afterwards. No operation, member, enum of another kind or problem code is added or removed; a 0.56.0 client keeps working. The two new calls of the failover of the map group (`POST /failover/map/attempt`, `GET /failover/map/status`) are internal peer calls, not operations of this contract |
| 0.58.0 | Release 0.5.2 (patch release, the review of the REST server against its contract): 1 operation added (398 on 312 paths), `deleteBackupRepository` (tag `Backup`, `kingres_admin`; 409 `repository_in_use` while something still needs the repository). Also new: the alert kind `archiveAwaitingGroup`, the problem code `copy_speed_not_measured` and the `notices` of the `POST /query` answer; the contract declares the 400 of every authenticated operation and the limits the server enforces. **Not only additive (Breaking):** `DELETE /databases/{databaseName}` enforces `confirm` equal to the database name; `GET /setup/state` of an initialized server without a session no longer returns `address`, `hostname` or `postgresVersion` (`NodeStateInfo.required` shrank); a request that breaks the contract is refused (an unknown `status` of `GET /servers` is a 400, a body key in the wrong case is refused, `alertId` has a minimum of 1, an empty `serverId` or `shardGroupIds`, an automatic failover time under 30 seconds, a `sharding.bucketCount` or `ledger.digestIntervalSeconds` of 0); an S3 endpoint in shared address space (`100.64.0.0/10`) or another refused range is refused. A client built for 0.57.0 keeps working for every request the contract allowed. `startRebalance` answers 503 `map_group_unavailable` while the map group fails over; `/metrics` counts refused scrape tokens per client address and answers 429 after ten in a minute |
| 0.59.0 | Release 0.5.3 (patch release): 0 operations added (398 on 312 paths), no Breaking change. Additive: `InstalledPackage.name` (the optional packages in `ServerPackageState.packages`) has the value `kingres-cdc`, the optional package of change data capture, which the server never reported before 0.5.3; the description says it is listed from 0.5.3. A 0.58.0 client keeps working (clients must tolerate enum values they do not know). `GET /cdc/servers` and the test of a source, which answered 503 `runner_unavailable` before, now work, and a mirror start or a source test inside a container is refused with 422 `not_available_in_container`. Release 0.5.4 keeps 0.59.0: only descriptions were corrected (the field errors of `adoptDatabase` and `createCdcMirror` and ten other places said 422 `validation_failed` where the server answers 400, and `ProblemCode` listed `cutover_not_level` twice); no operation and no schema changed. In 0.5.4 a stored backup settings document that no longer validates answers 422 `backup_setting_conflict` on `GET` and `PATCH /backup/settings`, a NUL byte or text that is not UTF-8 in a path or query value is 400 `validation_failed`, and `POST /cdc/release` checks its limits with 400 before it starts a task |
| 0.60.0 | Release 0.5.5 (patch release, console and control-plane fixes found with the screenshots of 0.5.4): 0 operations added (398 on 312 paths), no Breaking change. Additive: `StoredSecretKind` lists `cdc-source` (the login of the source of a mirror; servers of 0.5.0 and later already sent it, but the enum did not name it, so a generated client could reject the answer), and `LiveTransferIncomingTable.keyColumns` (optional) gives the key columns of the source table. Behaviour: the preview and the start of an incoming live transfer refuse a distribution column that is not part of the key (blocker `choice_invalid`, 422 `preflight_failed`); `GET /cdc/servers` answers `[]` and not `null` for `runners` and `drivers`; `listDatabases` and the database counts leave out the private databases of the service; the download rate of a restore plan of a directory repository is not measured. A 0.59.0 client keeps working |
| 0.61.0 | Release 0.5.6 (patch release, the fixes of the issues 101 to 114 and 116): 1 operation added (399 on 313 paths), no Breaking change. Additive: `repairRestoredTableLedger` (`POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/ledger/repair-restored`, `kingres_admin`; issue 105; the schema `RepairRestoredTableLedgerRequest` with `mode`, `history` `rename` or `drop` and `acknowledgeLedgerRestart`; the new `AuditAction` value `repairRestoredTableLedger`; 409 `conflict` for a table that is registered or has no orphaned ledger triggers); `FailoverPlan.warnings` (optional list of strings; a cluster of two servers says so; issue 111); `BackupOverview.runReadiness` (optional; `ready`, `reason` `archiveWaitingForRestart`, `detail` and the `instances` that still wait for the restart; issue 114); the problem codes `backup_archive_waiting` (409, `startBackupRun` while an instance waits for the archive restart; `Problem.instances` names them) and `mirror_targets_database` (409, `dropDatabase` while any mirror targets the database). Behaviour: `startRebalance`, `previewRebalancePlan` and the automatic rebalance plan each sharded database on its own, and `movesTotal` is done + failed + skipped (issue 110); `listDatabases` and `getDatabase` fill `Database.ledgerSummary` (issue 106); `failoverServer` in mode `hard` on the map group is accepted by a server that can authorize the session and reach a majority, not by the lone survivor of a cluster of two servers, and the 503 it answers says why (issue 111). A 0.60.0 client keeps working |

**The document of the server.** Every server serves the contract of its own version at `GET /api/v1/openapi.yaml` and `/api/v1/openapi.json`, and each release page carries the same file as `openapi-<version>.yaml`. `kingres-cli openapi --check` compares the revision a server serves with the one the program was built against; the console shows a link to the document in its footer.

### Checking and regenerating

```
npx --yes @redocly/cli@latest lint kingres/api/openapi.yaml        # from the repository root
cd kingres/api && npm install && node scripts/check-contract.mjs     # mechanical rules; exit 0 when they hold
cd kingres/control-plane && go generate ./internal/contract         # operation table of kingresd; a test fails while it is stale
cd kingres/web && npm run api:check                                 # generated types match the contract
```

`check-contract.mjs` enforces, among others: every operation has an id, summary, description, tags and a valid role; authenticated operations list 401, 403, 422 and 503; operations with a body or query parameters list 400; unauthenticated ones list 429; every error is `application/problem+json`; every 202 has a `Location` header and a `Task` body; every operation lists 405.

## Operation groups

The roles below are the minimum role (`none` means no authentication). The tables are generated from the contract at 0.34.0 (178 operations on 142 paths in 26 groups); the contract is the reference. Notes on some groups follow the tables.

### Health

| Operation | Role | Purpose |
|---|---|---|
| `GET /healthz` | none | Liveness probe |
| `GET /readyz` | none | Readiness probe |

### Auth

| Operation | Role | Purpose |
|---|---|---|
| `POST /auth/login` | none | Sign in |
| `POST /auth/logout` | stats | Sign out |
| `GET /auth/session` | stats | Get the current session |

### Setup

| Operation | Role | Purpose |
|---|---|---|
| `GET /setup/state` | none | Get the setup state of this server |
| `POST /setup/init-cluster` | none | Create a new cluster on this server |
| `POST /setup/join-cluster` | none | Join an existing cluster |
| `POST /setup/token-check` | none | Check the setup token |

### This server

| Operation | Role | Purpose |
|---|---|---|
| `GET /this-server` | readonly | Get this server |
| `GET /this-server/resources` | readonly | Get disk, memory and CPU of this server |
| `GET /this-server/instances` | readonly | List local PostgreSQL instances |
| `GET /this-server/instances/{instanceId}` | readonly | Get a local instance |
| `POST /this-server/instances/{instanceId}/restart` | ops | Restart a local instance |
| `POST /this-server/instances/{instanceId}/stop` | ops | Stop a local instance |
| `POST /this-server/instances/{instanceId}/start` | ops | Start a local instance |
| `GET /this-server/settings` | readonly | Get local settings |
| `PATCH /this-server/settings` | admin | Update local settings |
| `POST /this-server/leave-cluster` | admin | Leave the cluster |
| `GET /this-server/logs` | ops | List local logs |

### Cluster

| Operation | Role | Purpose |
|---|---|---|
| `GET /cluster` | readonly | Get the cluster overview |
| `GET /cluster/summary` | stats | Get the short cluster summary |

### Servers

| Operation | Role | Purpose |
|---|---|---|
| `GET /servers` | readonly | List servers |
| `POST /servers` | admin | Add a server |
| `GET /servers/{serverId}` | readonly | Get a server |
| `PATCH /servers/{serverId}` | ops | Update a server |
| `DELETE /servers/{serverId}` | ops | Remove a server (drain) |
| `POST /servers/{serverId}/failover` | ops | Fail over a server |
| `POST /servers/{serverId}/drain` | ops | Drain a server |
| `GET /servers/{serverId}/drain-preview` | readonly | Preview the drain of a server |
| `POST /servers/{serverId}/certificates/renewals` | admin | Renew the certificates of a server now |
| `POST /servers/{serverId}/certificates/revocations` | admin | Revoke the certificates of a server |
| `GET /certificate-authority/escrow` | admin | Get the escrow of the certificate authority key |
| `PUT /certificate-authority/escrow` | admin | Switch the escrow of the certificate authority key on or off |
| `POST /certificate-authority/escrow/rotations` | admin | Rotate the escrow keys and reseal the copies |

### Server groups

| Operation | Role | Purpose |
|---|---|---|
| `GET /server-groups` | readonly | List server groups |
| `POST /server-groups` | ops | Create a server group |
| `DELETE /server-groups/{serverGroupName}` | ops | Delete a server group |

### Databases

| Operation | Role | Purpose |
|---|---|---|
| `GET /database-create-options` | readonly | Get the options of the create-database dialog |
| `GET /databases` | readonly | List databases |
| `POST /databases` | admin | Create a database |
| `GET /databases/{databaseName}` | readonly | Get a database |
| `PATCH /databases/{databaseName}` | admin | Update a database |
| `DELETE /databases/{databaseName}` | admin | Drop a database |
| `GET /databases/{databaseName}/approximate-aggregates` | readonly | Get the approximate-aggregates setting of a database |
| `PUT /databases/{databaseName}/approximate-aggregates` | admin | Turn approximate aggregates on or off for a database |

### Tables

| Operation | Role | Purpose |
|---|---|---|
| `GET /databases/{databaseName}/tables` | readonly | List tables of a database |
| `GET /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}` | readonly | Get a table |
| `PUT /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/distribution` | admin | Distribute a table |
| `PATCH /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/distribution` | admin | Change the distribution of a distributed table |
| `DELETE /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/distribution` | admin | Turn a distributed table back into a plain table |
| `POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/distribution/preview` | admin | Preview a change of a table |
| `GET /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/related-tables` | readonly | List the tables linked to a table by foreign keys |
| `GET /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partitions` | readonly | List the user partitions of a distributed table |
| `POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partitions` | admin | Create a user partition |
| `POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partitions/attach` | admin | Attach a distributed table as a user partition |
| `DELETE /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partitions/{partitionName}` | admin | Drop a user partition |
| `POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partitions/{partitionName}/detach` | admin | Detach a user partition as a table of its own |
| `PUT /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/storage` | admin | Change the storage format of a table |
| `PUT /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partitions/{partitionName}/storage` | admin | Change the storage format of one partition |
| `GET /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partition-policy` | readonly | Get the time-partitioning policy of a table |
| `PUT /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partition-policy` | admin | Set the time-partitioning policy of a table |
| `DELETE /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partition-policy` | admin | Remove the time-partitioning policy of a table |
| `GET /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partition-policy/runs` | readonly | List the runs of a time-partitioning policy |
| `POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partition-policy/runs` | admin | Run a time-partitioning policy now |
| `GET /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partition-policy/runs/{runId}` | readonly | Get one run of a time-partitioning policy |
| `POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/partition-policy/plan` | readonly | Preview the actions of a time-partitioning policy |
| `PUT /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/ledger` | admin | Put a table under ledger control |

### Shards

| Operation | Role | Purpose |
|---|---|---|
| `GET /databases/{databaseName}/colocation-groups` | readonly | List colocation groups |
| `POST /databases/{databaseName}/colocation-groups/{colocationId}/buckets/{bucket}/split-preview` | readonly | Preview the split of a bucket |
| `POST /databases/{databaseName}/colocation-groups/{colocationId}/buckets/{bucket}/split` | admin | Split a bucket |
| `GET /databases/{databaseName}/colocation-groups/{colocationId}/buckets` | readonly | List buckets of a colocation group |
| `GET /databases/{databaseName}/bucket-distribution` | readonly | Get bucket counts per server |

### Schemas

| Operation | Role | Purpose |
|---|---|---|
| `GET /databases/{databaseName}/schemas` | readonly | List the schemas of a database |
| `GET /databases/{databaseName}/schemas/{schemaName}` | readonly | Get a schema |
| `PUT /databases/{databaseName}/schemas/{schemaName}/distribution` | admin | Distribute a schema |
| `DELETE /databases/{databaseName}/schemas/{schemaName}/distribution` | admin | Make a distributed schema local |
| `POST /databases/{databaseName}/schemas/{schemaName}/moves` | ops | Move a distributed schema to another shard group |

### Replication

| Operation | Role | Purpose |
|---|---|---|
| `GET /replication/topology` | readonly | Get the replication topology |
| `POST /replication/restore-preferred-primaries` | ops | Restore preferred primaries |
| `GET /failover` | readonly | Get the current failover status |
| `POST /failover/map/abandon` | admin | Give up a stuck bootstrap of the map group |
| `GET /failover/reports` | readonly | List failover reports |
| `GET /failover/reports/{reportId}` | readonly | Get a failover report |

### Rebalance

| Operation | Role | Purpose |
|---|---|---|
| `GET /rebalance` | readonly | Get the current rebalance status |
| `POST /rebalance` | ops | Start (or resume) a rebalance |
| `POST /rebalance/plan` | readonly | Preview a rebalance plan |
| `POST /rebalance/stop` | ops | Stop the running rebalance |
| `GET /rebalance/reports` | readonly | List rebalance reports |
| `GET /rebalance/reports/{reportId}` | readonly | Get a rebalance report |

### Tasks

| Operation | Role | Purpose |
|---|---|---|
| `GET /tasks` | readonly | List tasks |
| `GET /tasks/{taskId}` | readonly | Get a task |
| `POST /tasks/{taskId}/cancel` | ops | Cancel a task |
| `POST /tasks/{taskId}/resume` | ops | Resume a paused task of kind `preload.update` (0.37.0, in 0.2.1) |

### Roles

| Operation | Role | Purpose |
|---|---|---|
| `GET /cluster-roles` | readonly | List built-in cluster roles |
| `GET /roles` | admin | List roles |
| `POST /roles` | admin | Create a role (since 0.5.0 with `password` or `passwordVerifier`) |
| `GET /roles/{roleName}` | admin | Get a role |
| `PATCH /roles/{roleName}` | admin | Update a role (since 0.5.0 also `passwordVerifier`, a ready `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>` value; md5 and other formats are refused and the value is never returned, logged or audited) |
| `DELETE /roles/{roleName}` | admin | Drop a role |
| `PUT /roles/{roleName}/memberships` | admin | Replace the role membership |
| `PUT /roles/{roleName}/cluster-roles` | admin | Replace the cluster roles of a role |

### Grants

| Operation | Role | Purpose |
|---|---|---|
| `GET /grants` | admin | List grants |
| `POST /grants` | admin | Grant privileges |
| `POST /grants/revocations` | admin | Revoke privileges |
| `POST /grants/template-applications` | admin | Apply a grant template |

### Network access

| Operation | Role | Purpose |
|---|---|---|
| `GET /settings/network-access` | admin | Get network access rules |
| `PUT /settings/network-access` | admin | Replace network access rules |

### Audit

| Operation | Role | Purpose |
|---|---|---|
| `GET /audit` | admin | List audit events |

### Settings

| Operation | Role | Purpose |
|---|---|---|
| `POST /settings/cluster/auto-failover/reset` | admin | Reset the counter of automatic failovers |
| `GET /settings/cluster` | readonly | Get cluster settings |
| `PATCH /settings/cluster` | admin | Update cluster settings |

### Ledger

| Operation | Role | Purpose |
|---|---|---|
| `GET /ledger/status` | readonly | List ledger status of all databases |
| `GET /databases/{databaseName}/ledger` | readonly | Get ledger status of a database |
| `GET /databases/{databaseName}/ledger/blocks` | readonly | List ledger blocks |
| `GET /databases/{databaseName}/ledger/digests` | readonly | List digests |
| `POST /databases/{databaseName}/ledger/digests` | ops | Generate a digest |
| `GET /databases/{databaseName}/ledger/verifications` | readonly | List verification runs |
| `POST /databases/{databaseName}/ledger/verifications` | ops | Start a ledger verification |
| `GET /databases/{databaseName}/ledger/verifications/{verificationId}` | readonly | Get a verification run |
| `POST /databases/{databaseName}/ledger/inclusion-proofs` | readonly | Create an inclusion proof for a row |
| `GET /ledger/settings` | readonly | Get the cluster settings of ledger publication and anchoring |
| `PUT /ledger/settings` | admin | Change the cluster settings of ledger publication and anchoring |
| `GET /ledger/signing` | readonly | Get the signing keys of the ledger |
| `POST /ledger/signing/keys` | admin | Create the first signing key, or rotate to a new one |
| `POST /ledger/signing/keys/{fingerprint}/retire` | admin | Retire a signing key now |
| `POST /ledger/signing/keys/{fingerprint}/revoke` | admin | Revoke a signing key (compromise) |
| `GET /ledger/signing/trust-file` | readonly | Download the trust file for kingres-verify |
| `GET /ledger/publication` | readonly | Get the state of the ledger publication |
| `GET /ledger/publication/audit` | readonly | Get the settings and state of the scheduled audit of the publication (0.36.0, in 0.2.1) |
| `PATCH /ledger/publication/audit` | admin | Change the settings of the scheduled audit (0.36.0, in 0.2.1) |
| `POST /ledger/publication/audit/runs` | ops | Audit the publication now (0.36.0, in 0.2.1) |
| `POST /databases/{databaseName}/ledger/publication/audit/acknowledge` | admin | Acknowledge an altered finding of the audit (0.36.0, in 0.2.1) |
| `GET /databases/{databaseName}/ledger/check-reports` | readonly | List the reports of the ledger checks (0.36.0, in 0.2.1) |
| `GET /databases/{databaseName}/ledger/check-reports/{reportId}` | readonly | Get a report of a ledger check (0.36.0, in 0.2.1) |
| `GET /ledger/anchor-targets` | readonly | List anchor targets |
| `POST /ledger/anchor-targets` | admin | Add an anchor target |
| `GET /ledger/anchor-targets/{targetId}` | readonly | Get an anchor target |
| `PATCH /ledger/anchor-targets/{targetId}` | admin | Change an anchor target |
| `DELETE /ledger/anchor-targets/{targetId}` | admin | Delete an anchor target |
| `POST /ledger/anchor-targets/{targetId}/test` | admin | Test an anchor target |
| `GET /databases/{databaseName}/ledger/aggregate` | readonly | Get an aggregate checkpoint of a database |
| `GET /databases/{databaseName}/ledger/aggregates` | readonly | List the aggregate checkpoints of a database |
| `GET /databases/{databaseName}/ledger/anchors` | readonly | List the anchor records of a database |
| `POST /databases/{databaseName}/ledger/anchors` | ops | Anchor the newest aggregate now |
| `POST /databases/{databaseName}/ledger/anchors/{anchorId}/retry` | ops | Retry a failed anchor record |
| `GET /databases/{databaseName}/ledger/anchors/{anchorId}/evidence` | readonly | Download the evidence of an anchor |
| `POST /databases/{databaseName}/ledger/bundles` | ops | Create a bundle for offline verification |
| `GET /databases/{databaseName}/ledger/bundles/{bundleId}` | ops | Download a bundle |
| `GET /databases/{databaseName}/ledger/client-keys` | readonly | List the registered client keys of a database |
| `POST /databases/{databaseName}/ledger/client-keys` | admin | Register a client key |
| `POST /databases/{databaseName}/ledger/client-keys/{keyId}/revoke` | admin | Revoke a client key |
| `PUT /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/ledger/signature-policy` | admin | Require client signatures for a ledger table |
| `POST /databases/{databaseName}/ledger/upgrade` | admin | Upgrade the kingres_ledger extension of a database |
| `POST /databases/{databaseName}/ledger/chains/{shardGroupId}/acknowledge` | admin | Acknowledge a diverged chain and start a new epoch |

### Upgrade (contract 0.39.0, release 0.3.0; not in 0.2.x)

The rolling upgrade of a cluster from the console and `kingres-cli` (phase 19; [[Upgrades]]). Tag `Upgrade` in the contract; every path is under `/api/v1/upgrade`. The roles are those of the contract (`x-required-role`).

| Operation | Role | Purpose |
|---|---|---|
| `GET /upgrade` | readonly | The state of the cluster (`none` or `mixed`; from 0.5.1 `mixed` also when the servers run different builds and no run was recorded, then without `targetVersion`), the version of every server, the newest release and the run (`getUpgradeStatus`) |
| `GET /upgrade/settings` | readonly | Settings of the check for a newer release |
| `PUT /upgrade/settings` | admin | Change them (`updateUpgradeSettings`) |
| `POST /upgrade/check` | admin | Ask GitHub for a newer release now (`checkUpgrade`) |
| `GET /upgrade/releases` | readonly | Releases that are fetched or uploaded |
| `POST /upgrade/releases/{version}/fetch` | admin | Fetch a release and have every server verify its files; installs nothing (task `upgrade.fetch`) |
| `POST /upgrade/preflight` | admin | The checks P1 to P14 for a target version (`getUpgradePreflight`) |
| `POST /upgrade/runs` | admin | Start the upgrade (task `cluster.upgrade`; `startUpgrade`) |
| `POST /upgrade/runs/{taskId}/pause` | admin | Pause a run |
| `POST /upgrade/runs/{taskId}/resume` | admin | Resume a paused run |
| `POST /upgrade/runs/{taskId}/cancel` | admin | End a run before its first install (`cancelUpgrade`; `cancelTask` refuses this kind with 422 `use_cancel_upgrade`) |
| `POST /upgrade/state/clear` | admin | Declare the cluster consistent after a stop (`declareUpgradeConsistent`; a forced form names servers) |
| `POST /upgrade/state/restore-primaries` | admin | Restore the preferred primaries after a stop |
| `GET /upgrade/keys` | readonly | The release keys the cluster trusts |
| `POST /upgrade/keys` | admin | Add a release key, with an endorsement or without |
| `POST /upgrade/keys/{fingerprint}/retire` | admin | Retire a key with a signed statement |
| `POST /upgrade/uploads` | admin | Start an upload of release files (for a cluster that cannot reach GitHub) |
| `GET /upgrade/uploads/{uploadId}` | admin | Show an upload |
| `PATCH /upgrade/uploads/{uploadId}` | admin | Send a chunk (`x-streams: upload`; the sums and the note go first, else 409 `upgrade_upload_order`) |
| `DELETE /upgrade/uploads/{uploadId}` | admin | Delete an upload |

While the cluster state is `mixed`, rebalance, table operations, bucket moves, export and import, `config.restart`, `preload.*` and `extension.*` answer 409 `cluster_upgrade_in_progress`; a start while a run is unfinished answers 409 `upgrade_in_progress`. New alert kinds: `upgradeAvailable`, `upgradeStopped`, `releaseKeyPending`, `upgradeHelperMissing` and `clusterMixed`.

### Query

| Operation | Role | Purpose |
|---|---|---|
| `POST /query` | readonly | Execute a SQL statement |
| `POST /query/statements/{statementId}/cancel` | readonly | Cancel a running statement |

### Alerts

| Operation | Role | Purpose |
|---|---|---|
| `GET /alerts` | readonly | List alerts |
| `PUT /alerts/{alertId}/acknowledgement` | ops | Acknowledge an alert |

### Logs

| Operation | Role | Purpose |
|---|---|---|
| `GET /logs` | ops | Search cluster logs |

### Metrics

| Operation | Role | Purpose |
|---|---|---|
| `GET /metrics/query` | stats | Query a metric time series |

### Configuration

| Operation | Role | Purpose |
|---|---|---|
| `GET /config/parameters` | readonly | List PostgreSQL parameters with their values on every server |
| `GET /config/parameters/{name}` | readonly | Get one PostgreSQL parameter |
| `POST /config/changes/preview` | admin | Check a configuration change and show what it would do |
| `GET /config/changes` | readonly | List configuration changes |
| `POST /config/changes` | admin | Change PostgreSQL parameters |
| `POST /config/changes/{changeId}/revert` | admin | Revert a configuration change |
| `GET /config/servers` | readonly | Configuration state of every server |
| `GET /config/summary` | readonly | Configuration numbers for the dashboard |
| `GET /config/time` | readonly | Clocks and time zones of the servers |
| `GET /config/time-zones` | readonly | List the time zones PostgreSQL knows |
| `POST /config/restarts` | admin | Restart the instances that wait for a restart |

### Data transfer

| Operation | Role | Purpose |
|---|---|---|
| `POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/export` | admin | Export a table to a CSV file |
| `POST /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/import` | admin | Import an uploaded CSV file into a table |
| `POST /databases/{databaseName}/export` | admin | Export a database to one archive |
| `POST /data-uploads` | admin | Start a resumable upload |
| `GET /data-uploads/{uploadId}` | admin | Read an upload |
| `PATCH /data-uploads/{uploadId}` | admin | Send one chunk of an upload |
| `DELETE /data-uploads/{uploadId}` | admin | Delete an upload |
| `POST /data-uploads/{uploadId}/validation` | admin | Validate an uploaded database archive |
| `POST /database-imports` | admin | Import a database archive as a new database |
| `GET /data-exports` | admin | List the exports of the signed-in role |
| `GET /data-exports/{exportId}` | admin | Read an export |
| `DELETE /data-exports/{exportId}` | admin | Delete an export |
| `GET /data-exports/{exportId}/content` | admin | Download an export file |

### Live transfer (since 0.4.0; the incoming operations since 0.5.0)

The tag `LiveTransfer`: the transfers (`listLiveTransfers`, `getLiveTransfer`, `startLiveTransfer`, `abandonLiveTransfer`, which serve both directions), `rotateLiveTransferSecret`, `setLiveTransferSequences`, the connections, and from 0.5.0 `previewIncomingTransfer`, `startIncomingTransfer`, `getIncomingTransferReport`, `cutoverIncomingTransfer`, `pauseLiveTransfer` and `resumeLiveTransfer` ([[Live Transfer]]).

### Change data capture (contract 0.56.0, release 0.5.0)

The tag `Cdc` has 33 operations ([[Change Data Capture]]). Reading needs `kingres_ops`; every change needs `kingres_admin`.

| Operation | Purpose |
|---|---|
| `GET` and `POST /cdc/sources`; `GET`, `PUT` and `DELETE /cdc/sources/{sourceId}`; `POST /cdc/sources/{sourceId}/test` | The sources (`listCdcSources`, `createCdcSource`, `getCdcSource`, `updateCdcSource`, `deleteCdcSource`, `testCdcSource`) |
| `GET` and `POST /cdc/mirrors`; `GET`, `PUT` and `DELETE /cdc/mirrors/{mirrorId}`; `PATCH /cdc/mirrors/{mirrorId}/settings` | The mirrors and their settings |
| `POST /cdc/mirrors/{mirrorId}/preflight`, `start`, `pause`, `resume`, `stop`, `resnapshot` | Run a mirror |
| `GET /cdc/mirrors/{mirrorId}/tables`; `POST .../tables/{schemaName}/{tableName}/retry`, `exclude` and `apply-truncate` | The tables of a mirror |
| `GET /cdc/mirrors/{mirrorId}/events`; `POST .../guard/repair`; `POST .../resume-after-restore`; `POST /cdc/release`; `GET /cdc/servers`; `POST .../drivers/confirm` | Events, guard repair, resume after a restore, release of the tables, the servers with their package and drivers, confirmation of a driver digest |
| `POST /cdc/mirrors/{mirrorId}/cutover/plan`; `POST` and `GET .../cutover`; `POST .../cutover/cancel`; `POST .../finish` | The cutover and the finish |


## Notes on some groups

- **Setup.** `GET /setup/state` (no authentication) shows `uninitialized`, `standalone` or `clustered`; `setupTask` follows an accepted init or join. `POST /setup/token-check` validates a token without consuming it. See [[Cluster Setup]].
- **Servers and server groups.** `POST /servers` adds a server (task `server.add`); `DELETE /servers/{serverId}` removes a server that holds no data and does not move data; `POST /servers/{serverId}/drain` moves the data off a server (with the hand-over of the map group when the server holds its primary) and `GET /servers/{serverId}/drain-preview` shows the plan first; `POST /servers/{serverId}/failover` takes `mode` (`hard` or `graceful`), `dryRun`, `allowDataLoss`, `targets` and `comment`; `POST /failover/map/abandon` gives up a stuck bootstrap of the map group and takes `lostServerId` to declare a lost candidate. A hard failover that accepts a loss of data needs `kingres_admin`. See [[Servers Databases and Roles]] and [[High Availability]].
- **Certificate authority.** `GET`/`PUT /certificate-authority/escrow` and `POST /certificate-authority/escrow/rotations` show, switch on or off and rotate the escrow of the key of the certificate authority (off until switched on).
- **Rebalance.** One cluster-wide task, a preview with `/rebalance/plan`, stop and resume. Strategies by bucket count or disk size, weights, an automatic mode, one move at a time by default; schemas are items of the plan. See [[Rebalancing]].
- **Tables and schemas.** Distribute (`PUT .../distribution`, with `relatedTables` for a table that foreign keys link), change the distribution (`PATCH`), make a table ordinary again (`DELETE`), preview a change, list the related tables, create, attach, detach and drop partitions, change the storage of a table or a partition (row or columnar), and the time-partitioning policy with its plan and runs. Distributed schemas have their own operations (`/schemas`, distribution, moves). `Table.operation` says which long operation runs on a table. A bucket is split with `.../buckets/{bucket}/split` after a preview. See [[Sharding Table Lifecycle]] and [[Analytics Extensions]].
- **Data transfer.** Export of a table or a database, resumable uploads, validation of a database archive, import of a table (`/tables/.../import`) and of a database (`POST /database-imports`), and the staged exports. Off until the cluster setting `dataTransfer.enabled` is on; every operation needs `kingres_admin` and TLS. See [[Administrator Guide]].
- **Configuration.** Parameters at cluster, server group, server and database level, a preview, an apply task `config.apply`, a restart task `config.restart`, history and revert. See [[Configuration]].
- **Ledger.** 37 operations in 0.2.0 (43 in 0.2.1): status, blocks, digests, verification runs and inclusion proofs per database; the signing keys, the trust file for `kingres-verify`, the publication state, anchor targets and anchor records with their evidence, bundles for offline verification, client keys and signature policy, the upgrade of the extension and the acknowledgement of a diverged chain. An inclusion proof is the document of the extension, unchanged, in snake_case (the only exception to camelCase), so that it can be handed to `kingres-verify`. See [[Ledger]], [[Ledger Signing and Publication]], [[Ledger Anchoring]] and [[The Verifier]]. The check `anchors` of a verification answers 422 `unsupported_operation` in release 0.2.0 and earlier. In release 0.2.1 (contract 0.36.0 for the ledger checks, 0.37.0 and 199 operations in all) it is built, with six new operations: `getLedgerPublicationAudit`, `updateLedgerPublicationAudit`, `runLedgerPublicationAudit`, `acknowledgeLedgerPublicationAlteration`, `listLedgerCheckReports` and `getLedgerCheckReport` ([[Ledger Anchoring]]).
- **Query.** `POST /query` runs one SQL statement as the signed-in role, so PostgreSQL privileges apply; the contract has no read-only mode. It has a row limit and a time limit, and a running statement is cancelled with `/query/statements/{statementId}/cancel`, on the server that started it.
- **Audit.** `GET /audit` merges the audit logs of the servers. `AuditAction` is the closed list of operation ids plus a few events that are not operations (for example `loginFailed`, `autoFailover` and `releaseMapGroupHold`).
- **Alerts, Logs, Metrics.** Alert kinds are an open set (the contract lists them in `AlertKind`); logs are searched cluster-wide; `GET /metrics/query` returns a time series from the short in-memory history ([[Monitoring and Alerts]]). A Prometheus endpoint, `GET /metrics`, is outside the contract.

## Task kinds

Each task kind has one subject type. The kinds in the contract: `cluster.init`, `cluster.join`, `server.add`, `server.remove`, `server.failover`, `server.leave`, `instance.start`, `instance.stop`, `instance.restart`, `database.create`, `database.update`, `database.drop`, `database.approximateAggregates`, `database.export`, `database.import`, `archive.validate`, `table.distribute`, `table.undistribute`, `table.alter`, `table.partition`, `table.setStorage`, `table.export`, `table.import`, `partition.maintain`, `schema.distribute`, `schema.move`, `schema.undistribute`, `bucket.split`, `rebalance`, `replication.restorePreferredPrimaries`, `ledger.verify`, the `ledger.key.*` tasks, `ledger.bundle.create`, `ledger.epoch.start`, `ledger.upgrade`, `certificate.renew`, `certificate.revoke`, `replicate.apply`, `networkAccess.apply`, `config.apply`, `config.restart` and `standby.reconcile`. System tasks such as automatic failover use `server.failover` with `createdBy: system`; a scheduled run of a time-partitioning policy is a `partition.maintain` task with `createdBy: system`. `Task.id` 0 stands for the bootstrap of a map-group failover and never names a stored task. In release 0.3.0 (not in 0.2.x), the contract also has `cluster.upgrade` and `upgrade.fetch` (subject type `cluster`).

## Example calls

```
POST /api/v1/auth/login        {"username":"alice","password":"s3cret","issueToken":true}
GET  /api/v1/rebalance
POST /api/v1/servers/{serverId}/failover   {"mode":"hard","dryRun":true}
POST /api/v1/databases/shop/ledger/inclusion-proofs   {"schema":"app","table":"accounts","primaryKey":{"id":1}}
```

## Sources

- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/openapi.yaml)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/README.md)
- [kingres/api/scripts/check-contract.mjs](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/scripts/check-contract.mjs)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md)
- [kingres/docs/design/control-plane-2.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/control-plane-2.md)
- [kingres/docs/design/data-export-import.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/data-export-import.md)
