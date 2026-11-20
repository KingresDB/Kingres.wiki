# Architecture Decisions

Chapter 9 of the arc42 structure ([[Architecture]]). An architecture decision record (ADR) records one decision: the context, the decision, its consequences and the rejected alternatives. An accepted ADR is not rewritten; a changed decision gets a new ADR and only the status line of the old one changes. The rules and the template are in the [ADR index](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/README.md). All dates are 2026-11-14 unless shown.

## Index

| ADR | Decision in one line | Status |
|---|---|---|
| [0001](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0001-thin-fork-with-extensions.md) | Thin fork of a stable PostgreSQL branch; sharding and ledger logic in extensions; an upstream file changes only when an extension cannot do the job, each change registered as a core patch | Accepted |
| [0002](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0002-base-on-postgresql-18.md) | Base on PostgreSQL 18 at `REL_18_7` (branch `kingres-18`); move to 19 later with a `kingres-19` branch | Accepted |
| [0003](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0003-single-repository-layout.md) | One repository: the PostgreSQL tree at the root, the extensions in `contrib/`, everything else of KingresDB under `kingres/` | Accepted |
| [0004](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0004-postgresql-license-no-citus-code.md) | PostgreSQL License for own code and no Citus code copied | Superseded by ADR 0024 in its choice of licence (2026-11-15); the rule that no Citus code is copied stays |
| [0005](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0005-wsl2-build-environment.md) | C code is built and tested in WSL2 with Ubuntu 24.04; Go and Node.js build natively on Windows | Accepted |
| [0006](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0006-sharding-mvp-first.md) | Sharding MVP is the first deliverable after phase 0; the ledger and the panel follow the roadmap order | Accepted |
| [0007](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0007-fixed-hash-buckets.md) | A fixed number of hash buckets per colocation group, 1024 by default; rebalance moves whole buckets | Accepted |
| [0008](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0008-map-group-source-of-truth.md) | The map group in PostgreSQL is the source of truth for cluster state; etcd only for leader election | Accepted (the etcd and Patroni parts are not what was built; see ADR 0018 and 0021) |
| [0009](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0009-two-phase-commit-no-global-snapshot.md) | Two-phase commit with Read Committed in each shard and no global snapshot; a global snapshot only in phase 8 | Accepted |
| [0010](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0010-writes-on-any-node.md) | Writes on any node: a primary per server and a router in the agent; no conflict-resolving multi-master | Accepted |
| [0011](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0011-replica-count-per-cluster.md) | The replica count is a cluster setting; each database chooses its durability level | Accepted |
| [0012](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0012-patroni-bundled-failover.md) | Patroni bundled as the failover engine | Superseded by ADR 0021 |
| [0013](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0013-ledger-tables-and-anchoring-first.md) | Ledger tables, signing, external anchoring and a standalone verifier first; consensus only with a consortium use case | Accepted |
| [0014](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0014-one-package-panel-on-every-node.md) | One installable package; every node serves the same panel and REST API; Ubuntu 24.04 LTS and Debian first | Accepted |
| [0015](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md) | A panel account is a PostgreSQL role; permissions are membership in the four built-in `kingres_*` roles | Accepted |
| [0016](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0016-go-backend-react-frontend-openapi-first.md) | Go control plane; the REST API is defined first in `openapi.yaml`; the CLI uses only the REST API | Accepted; the frontend framework part is superseded by ADR 0017 |
| [0017](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0017-vue-for-the-web-panel.md) | Vue 3 with TypeScript for the panel | Accepted (supersedes the frontend part of ADR 0016) |
| [0018](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md) | The manager leader is the `kingresd` on the server of the map group primary; no second agreement protocol | Accepted |
| [0019](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0019-cluster-state-in-a-system-database.md) | Control-plane state lives in the database `kingres_system`, schema `kingres_cp`, with versioned migrations embedded in the binary | Accepted |
| [0020](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0020-no-bundled-metrics-store.md) | No bundled metrics store: an in-memory ring buffer sampled by `kingresd` and `/metrics` in the Prometheus format | Accepted |
| [0021](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0021-failover-in-kingresd.md) | Standby management and failover inside `kingresd`, with majority leases; Patroni and etcd are not bundled | Accepted (supersedes ADR 0012) |
| [0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md) | The row-moving distributed scan stays as the path that answers every query; a faster path never replaces it and falls back silently | Accepted, 2026-11-15 |
| [0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md) | One source of every extension builds against PostgreSQL 18 and 19; differences only in a compatibility header; the same SQL scripts | Accepted, 2026-11-15 |
| [0024](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md) | KingresDB's own code is AGPL-3.0-only; PostgreSQL's code keeps its licence; mixed files carry `AGPL-3.0-only AND PostgreSQL` | Accepted, 2026-11-15 (supersedes the licence part of ADR 0004) |

ADR 0000 is the template. Each ADR cites an "open decision" number of the table in [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md); the index lists them.

## How the decisions fit together

- Thin fork (0001, 0003) and one source for two majors (0023) keep the cost of following upstream small.
- Sharding (0006 to 0011, 0022) chose fixed buckets, a catalog on the map group, two-phase commit without a global snapshot, and a complete scan that is never removed.
- Control plane (0014 to 0021) is one program per server with a leader that follows the map group primary; failover and metrics were built in `kingresd` instead of bundling Patroni, etcd or a metrics store.
- Ledger (0013) puts detection first and consensus last.
- Licence (0004, 0024) moved from the PostgreSQL License to AGPL-3.0-only for own code on 2026-11-15.

## Notes on consistency

- ADR 0008 still names Patroni and etcd, and ADR 0012 was superseded; the built design departs from 0008 as ADR 0018, 0019 and 0021 describe. The table of departures in [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) is the reference.
- ADR 0005 refers to CI images and a CI job; the project owner decided that no CI workflow is used (see [[Architecture Constraints]]).

## Sources

- [kingres/docs/adr/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)
- ADR files 0001 to 0024 in [kingres/docs/adr](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/adr), each linked in the table
