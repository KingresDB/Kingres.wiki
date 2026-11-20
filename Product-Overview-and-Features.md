# Product Overview and Features

KingresDB (short name `kingres`) is a thin fork of PostgreSQL. It adds sharding, a tamper-evident ledger, analytics extensions, a cluster control plane with a REST API, a web console and a standalone verifier. It is built for PostgreSQL 18 (branch `kingres-18`) and PostgreSQL 19 (branch `kingres-19`) from one source of each extension. KingresDB is derived from PostgreSQL; it is not PostgreSQL and is not endorsed by the PostgreSQL project.

**There is no release and no beta yet.** The first release will contain every phase of the roadmap except phase 8. This page says what exists and what is only designed. The exact review state of every part is on [[Status and Roadmap]]; the open findings are on [[Limitations and Known Issues]]; what was built, by date, is on [[Release Notes]].

## How to read the state words

These are the words used in `kingres/README.md`:

| Word | Meaning |
|---|---|
| Done | Built, reviewed, findings fixed |
| Built | The code and its tests exist |
| Not reviewed | No independent review has looked at it yet; "fixes not reviewed" means a review found defects, they were fixed with tests, and no later review confirmed the fixes |
| In progress | Some increments are built, others are not |
| Designed, not implemented | A design document exists; no code. This wiki also calls it "planned" |

## What exists, by component

| Component | What it offers | State |
|---|---|---|
| `kingres_shard` 0.7 | Hash-distributed tables (fixed number of buckets), reference tables, distributed DML and DDL, two-phase commit, bucket moves, standby nodes and `promote_node`, the row router for bulk writes, query pushdown, the table lifecycle functions | Phases 1 and 2 done; phase 4 (moves) built, reviewed in three rounds; phase 2b all thirteen steps built, fixes of the last review not reviewed; phase 9 four of ten increments built |
| `kingres_ledger` 0.3 | Ledger tables with a hash chain and Merkle blocks, digests, `ledger_verify`, a write guard, client signatures | Phase 6 done; the phase 7 functions and the guard reviewed several times; client signatures reviewed twice, the second review judged the policy reliable |
| `kingres_sketch` 1.0 | Approximate distinct count (`hll`), top-n (`topn`), percentiles (`tdigest`) with partial aggregation | Built; five reviews, one low finding open |
| `kingres_timepart` 0.2 | Time partitions created ahead and retention by policy; conversion of old partitions to columnar storage and back | Built; the review of 0.2 found one high defect, fixed, fixes not reviewed |
| `kingres_columnar` 0.2 | A table access method that stores a table column by column with compression; insert-only; parallel scan, B-tree indexes, logical decoding of inserts, reuse of free space | 0.1 reviewed in twelve rounds and a closing check; the 0.2 additions reviewed once, two high findings being fixed |
| `kingresd` | The control plane: agent, manager, client router, REST API; servers, databases, roles, grants, rebalance, certificates, configuration, ledger signing, publication and anchoring, failover | Phase 3 done; see the lines for phases 4, 5 and 7 below |
| REST contract | `kingres/api/openapi.yaml`, revision 0.13.0, 132 operations | 123 operations work; 9 answer 422 `unsupported_operation` (see [[Limitations and Known Issues]]) |
| Web console | A Vue 3 single-page application served by `kingresd` | Generated from contract 0.12.0; one round brings it to 0.13.0 after the switchover work |
| `kingres-verify` | Standalone verifier for ledger digests, proofs, publications, signatures and anchors; does not trust the database | Reviewed eight times, then reviews were ended on the reviewer's advice; the latest fixes and the anchor checks are not reviewed |
| Packaging | Debian package, container image, development cluster, systemd unit; one package per PostgreSQL major | Built; the package recipe version is 0.1.0 (the product itself is unreleased) |

## Capabilities by phase

| Phase | Capability | State on 2026-11-20 |
|---|---|---|
| 0 | Foundation: fork, two branches, rebrand, licence | Done |
| 1 | Sharding MVP: fixed hash buckets, catalog, routing | Done |
| 2 | Distributed DML and DDL, two-phase commit, reference tables | Done |
| 3 | Control plane, REST API, web console, package | Done; the integration suite passes on 18 and 19 |
| 4 | Bucket movement and rebalancing (plan by bucket count, one move at a time) | Built; fixes of the third review not reviewed |
| 5 | High availability: heartbeats, leases, standbys, client entry point; failover by hand, switchover, automatic failover (off by default) | In progress; **failover must not be relied on yet** |
| 6 | Ledger tables, verify, verifier | Done |
| 7 | Signing, publication, anchoring, aggregate digest, client signatures | In progress; **until the anchoring findings are fixed, treat nothing as anchored** |
| 2b | Query pushdown, bulk routing, colocated `INSERT ... SELECT` | All thirteen steps built; fixes for the review of step 13 not reviewed |
| 9 | Table lifecycle: distribute a table that holds rows, undistribute, alter | In progress: four of ten increments built; partitioned tables follow |
| 10 | Elasticity: split a bucket, rebalance by disk size, drain a server | Planned (designed, not implemented) |
| 11 | Distributed schemas (schema-based sharding) | Planned (designed, not implemented) |
| 12 | Real-time analytics | In progress: three extensions built; control plane, console and sharding parts (repartitioned joins, `MERGE` on distributed tables) are planned |
| 13 | Configuration from the console | Built; a check against the design found two warnings of the preview and five integration tests missing |
| 8 | Global snapshot and a multi-node ledger with consensus | Future roadmap, not in the first release |

## Features in more detail

**Sharding** ([[Sharding]], [[Sharding Query Pushdown]], [[Sharding Table Lifecycle]])

- A distributed table is split into a fixed number of hash buckets assigned to shard groups; a reference table is held in full by every node.
- Writes can be sent to any node, which routes them. A distributed transaction uses two-phase commit with Read Committed in each shard and no global snapshot.
- The row-moving scan answers every query; pushdown paths (closed queries, partial aggregation, sort and limit, colocated joins) only add faster paths.
- Buckets can be moved between groups, and the control plane can drive a rebalance.

**Ledger** ([[Ledger]], [[Ledger Signing and Publication]], [[Ledger Anchoring]], [[The Verifier]])

- Tamper evidence for tables: entries are chained and gathered in Merkle blocks; `ledger_verify` checks the database against itself.
- The control plane keeps a transparency log per chain, signs checkpoints, serves a publication, and can anchor checkpoints in WORM object stores, RFC 3161 time-stamp authorities and OpenTimestamps. The verifier checks all of it without trusting the database.

**Control plane and console** ([[Control Plane and REST API]], [[Web Console]], [[Configuration]], [[High Availability]])

- Create or join a cluster; manage servers, server groups, databases, roles, grants, certificates, network access, PostgreSQL settings and the time zone; run a rebalance; fail over or switch over a group; see logs, alerts, metrics and the audit trail.

**Analytics** ([[Analytics Extensions]])

- Approximate aggregates, time partitions with retention, columnar storage. The aggregates of `kingres_sketch` are computed in part by the shard groups since phase 2b.

## What is planned and not built

- Phase 10 (splitting a bucket, rebalance by disk size, draining a server; several moves at once) and phase 11 (distributed schemas): designed only.
- Phase 12 parts in `kingres_shard` (repartitioned joins, `MERGE`), in the control plane and in the console.
- Partitioned tables in phase 9 (increments after the fourth).
- Switchover of the map group, and a pause of the writes that survives a restart of `kingresd`.
- Phase 8 (global snapshot, consensus between ledger nodes): future roadmap.

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)
- [kingres/docs/worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml)
- [kingres/docs/design/shard-phase10.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase10.md)
- [kingres/docs/design/shard-phase11.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase11.md)
- [kingres/docs/design/analytics-phase12-queries.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-queries.md)
