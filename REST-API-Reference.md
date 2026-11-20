# REST API Reference

A summary of the management REST API of `kingresd`. The contract is [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml) (OpenAPI 3.1), **revision 0.13.0**, with 132 operations on 108 paths; its conventions are written in [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md). This page does not repeat the spec: it names the groups, the rules that hold for all operations, and the errors. The service itself is described in [[Control Plane and REST API]]; the console is a client of this API only ([[Web Console]]).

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

The role needs `LOGIN` and membership in at least one cluster role. A session belongs to the server that issued it; another server answers 401, and a restart ends it. The four cluster roles form a hierarchy `kingres_admin` > `kingres_ops` > `kingres_readonly` > `kingres_stats`; every operation names its minimum in `x-required-role`. The contract has 43 operations for admin, 21 for ops, 57 for readonly, 4 for stats and 7 without a role. An account with only `kingres_stats` reaches `/metrics/query`, `/cluster/summary` and `/auth/*`. Audited operations (those that change something, plus `executeQuery`) are written to an append-only audit log; read it with `GET /audit` (admin). Entries never hold a key, passphrase or credential. See [[Security Model]].

## Errors

Every error is RFC 9457 `application/problem+json` with `type`, `title`, `status`, `detail`, `instance`, the machine-readable `code` and, where useful, `errors[]` (field-level, for `validation_failed`), `sqlState` and `sqlPosition` (for `sql_error`) and `requestId`. **Clients must branch on `code`.** Unexpected failures are 500 `internal_error`.

| Status | Meaning | Codes |
|---|---|---|
| 400 | Malformed request | `bad_request`, `validation_failed` |
| 401 | Not signed in | `unauthenticated`, `invalid_credentials`, `session_expired`, `setup_token_invalid` |
| 403 | Role, CSRF or address | `forbidden`, `csrf_token_invalid` |
| 404 | Unknown resource | `not_found` |
| 405 | Wrong method, `Allow` header, answered before authentication | `method_not_allowed` |
| 409 | State conflict | `conflict`, `already_exists`, `immutable_field`, `rebalance_in_progress`, `operation_in_progress`, `task_not_cancellable`, `last_admin`, `role_in_use`, `optimistic_lock_failed`, `no_replica_available`, `instance_already_running`, `instance_already_stopped`, `server_owns_buckets`, `server_hosts_map_group`, `last_server`, `server_group_not_empty`, `ledger_entry_pending`; the codes added by later revisions (for example `failover_in_progress`, `group_degraded`, `failover_needs_decision`, `version_mismatch`, `cluster_inconsistent`, `nothing_to_rebalance`, `no_receiving_server`, `lease_settings_differ`) are listed with the status of the operation that answers them |
| 422 | Well-formed, cannot be done | `unprocessable`, `sql_error`, `unsupported_operation`, `node_state_invalid` |
| 429 | Rate limit on unauthenticated operations | `rate_limited` |
| 503 | Cannot serve now | `node_uninitialized`, `map_group_unavailable`, `leader_unavailable`, `quorum_unavailable`, `service_unavailable`, `system_database_stopped` |

The full closed list is the enum `ProblemCode` (66 values at 0.13.0). Others in it: `certificate_revoked`, `certificate_authority_unavailable`, `internal_api_disabled`, `workbench_busy`, `insufficient_disk`, `nothing_pending`, `rebalance_not_running`, `ledger_not_published`, `origin_prefix_locked`, `signing_key_missing`, `last_signing_key`, `chain_not_diverged`, and the configuration codes `config_parameter_unknown`, `config_parameter_managed`, `config_parameter_refused`, `config_level_not_allowed`, `config_value_below_floor`, `config_change_superseded`, `config_restart_order_conflict`.

**`unsupported_operation`** (422) means this server version does not implement the operation yet. It is answered after authentication, CSRF and role checks. Clients treat it as "not available in this version", not as a user error. Some operations of ledger phase 7 and the planned parts of failover answer it today ([[Limitations and Known Issues]]).

## Versioning of the contract

The contract has a revision number, currently **0.13.0**, and a changelog in the README of `kingres/api` from 0.2.0 on. Each entry says whether the revision is breaking or additive. 0.13.0 added no operation and one alert kind (`certificateAuthorityUnavailable`), extended the answer of the failover of the map group, documented the planned switchover, and states that it has no change that is not additive. Rules that clients should follow: tolerate unknown enum values (for example alert kinds), branch on `code`, and treat a missing optional property as "absent from a server of an older revision". `kingresd -version` prints the contract revision it was built from (the control-plane README's table still says 0.8.0 for this; see [[Limitations and Known Issues]]). The contract is the source of the operation table generated into `kingresd` and of the console's types; both are checked against it.

### Checking and regenerating

```
npx --yes @redocly/cli@latest lint kingres/api/openapi.yaml        # from the repository root
cd kingres/api && npm install && node scripts/check-contract.mjs     # mechanical rules; exit 0 when they hold
cd kingres/control-plane && go generate ./internal/contract         # operation table of kingresd; a test fails while it is stale
cd kingres/web && npm run api:check                                 # generated types match the contract
```

`check-contract.mjs` enforces, among others: every operation has an id, summary, description, tags and a valid role; authenticated operations list 401, 403, 422 and 503; operations with a body or query parameters list 400; unauthenticated ones list 429; every error is `application/problem+json`; every 202 has a `Location` header and a `Task` body.

## Operation groups

The roles below are the minimum role (`none` means no authentication). The tables are taken from the contract at 0.13.0; the contract is the reference. Notes on some groups follow the tables.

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
| `POST /servers/{serverId}/certificates/renewals` | admin | Renew the certificates of a server now |
| `POST /servers/{serverId}/certificates/revocations` | admin | Revoke the certificates of a server |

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

### Tables

| Operation | Role | Purpose |
|---|---|---|
| `GET /databases/{databaseName}/tables` | readonly | List tables of a database |
| `GET /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}` | readonly | Get a table |
| `PUT /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/distribution` | admin | Distribute a table |
| `PUT /databases/{databaseName}/schemas/{schemaName}/tables/{tableName}/ledger` | admin | Put a table under ledger control |

### Shards

| Operation | Role | Purpose |
|---|---|---|
| `GET /databases/{databaseName}/colocation-groups` | readonly | List colocation groups |
| `GET /databases/{databaseName}/colocation-groups/{colocationId}/buckets` | readonly | List buckets of a colocation group |
| `GET /databases/{databaseName}/bucket-distribution` | readonly | Get bucket counts per server |

### Replication

| Operation | Role | Purpose |
|---|---|---|
| `GET /replication/topology` | readonly | Get the replication topology |
| `POST /replication/restore-preferred-primaries` | ops | Restore preferred primaries |
| `GET /failover` | readonly | Get the current failover status |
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

### Roles

| Operation | Role | Purpose |
|---|---|---|
| `GET /cluster-roles` | readonly | List built-in cluster roles |
| `GET /roles` | admin | List roles |
| `POST /roles` | admin | Create a role |
| `GET /roles/{roleName}` | admin | Get a role |
| `PATCH /roles/{roleName}` | admin | Update a role |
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

## Notes on some groups

- **Setup.** `GET /setup/state` (no authentication) shows `uninitialized`, `standalone` or `clustered`; `setupTask` follows an accepted init or join. `POST /setup/token-check` validates a token without consuming it. See [[Cluster Setup]].
- **Servers and server groups.** `POST /servers` adds a server (task `server.add`); `DELETE /servers/{serverId}` removes a server that holds no data and does not move data; `POST /servers/{serverId}/failover` takes `mode` (`hard` or `graceful`), `dryRun`, `allowDataLoss`, `targets` and `comment`. See [[Servers Databases and Roles]] and [[High Availability]].
- **Rebalance.** One cluster-wide task, a preview with `/rebalance/plan`, stop and resume. See [[Rebalancing]].
- **Configuration** (contract 0.8.0). Parameters at cluster, server group, server and database level, a preview, an apply task `config.apply`, a restart task `config.restart`, history and revert. See [[Configuration]].
- **Ledger.** Status, blocks, digests, verification runs and inclusion proofs per database; the signing keys, the trust file for `kingres-verify`, the publication state, anchor targets and anchor records with their evidence, bundles for offline verification, client keys and signature policy, and the acknowledgement of a diverged chain. An inclusion proof is the document of the extension, unchanged, in snake_case (the only exception to camelCase), so that it can be handed to `kingres-verify`. See [[Ledger]], [[Ledger Signing and Publication]], [[Ledger Anchoring]] and [[The Verifier]]. Operations of this group that are in the contract and not built answer `unsupported_operation`; the control-plane README names the bundle, epoch and upgrade tasks (`ledger.bundle.create`, `ledger.epoch.start`, `ledger.upgrade`) as answering it until built.
- **Query.** `POST /query` runs one SQL statement as the signed-in role, so PostgreSQL privileges apply; the contract has no read-only mode. A running statement is cancelled with `/query/statements/{statementId}/cancel`, on the server that started it.
- **Alerts, Logs, Metrics.** Alert kinds are an open set (the contract lists them in `AlertKind`); logs are searched cluster-wide; `GET /metrics/query` returns a time series from the short in-memory history ([[Monitoring and Alerts]]).

## Task kinds

Each task kind has one subject type. The kinds in the contract: `cluster.init`, `cluster.join`, `server.add`, `server.remove`, `server.failover`, `server.leave`, `certificate.renew`, `certificate.revoke`, `instance.start`, `instance.stop`, `instance.restart`, `database.create`, `database.update`, `database.drop`, `table.distribute`, `rebalance`, `replication.restorePreferredPrimaries`, `ledger.verify`, the `ledger.key.*` tasks, `ledger.bundle.create`, `ledger.epoch.start`, `ledger.upgrade`, `replicate.apply`, `networkAccess.apply`, `config.apply`, `config.restart` and `standby.reconcile`. System tasks such as automatic failover use `server.failover` with `createdBy: system`. `Task.id` 0 stands for the bootstrap of a map-group failover and never names a stored task.

## Example calls

```
POST /api/v1/auth/login        {"username":"alice","password":"s3cret","issueToken":true}
GET  /api/v1/rebalance
POST /api/v1/servers/{serverId}/failover   {"mode":"hard","dryRun":true}
POST /api/v1/databases/shop/ledger/inclusion-proofs   {"schema":"app","table":"accounts","primaryKey":{"id":1}}
```

## Sources

- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)
- [kingres/api/scripts/check-contract.mjs](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/scripts/check-contract.mjs)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/docs/design/control-plane-2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/control-plane-2.md)
