# Product Overview and Features

KingresDB (short name `kingres`) is a thin fork of PostgreSQL. It adds sharding, a tamper-evident ledger, analytics extensions, a cluster control plane with a REST API, a web console, export and import of tables and databases, and a standalone verifier. It is built for PostgreSQL 18.7 (branch `kingres-18`) and PostgreSQL 19.0 (branch `kingres-19`) from one source of each extension. KingresDB is derived from PostgreSQL; it is not PostgreSQL and is not endorsed by the PostgreSQL project.

**The first release, 0.1.0, was published on 2026-11-28; the current release is 0.5.6 (2026-12-21).** It contains every phase of the roadmap that is built: phases 8, 22, 23 and 24 (the outgoing push) and the tooling of phase 17 arrived in 0.4.0 (see [[Release Notes]]); 0.5.0 finishes phase 16 ([[Optional Packages and Images]]), adds the incoming direction of phase 24 ([[Live Transfer]]) and phase 25, change data capture from PostgreSQL, MySQL, MariaDB, SQL Server, Oracle and Db2 ([[Change Data Capture]]), and builds the tooling of phase 17 for the comparison campaign, which was not run ([[Benchmark and Chaos Tooling]]); phase 15 (management of third-party extensions) was released in 0.2.0 (see [[Extensions]]), and 0.3.0 adds phases 16 (minimal scope), 19, 20 and 21; 0.3.1 completes phase 16 with the stored LDAP bind password, and 0.4.0 adds backup and restore, clone and snapshot, live transfer, atomic visibility with the multi-node ledger, the credential store, adoption and the upgrade of a Kubernetes cluster by the operator (see [[Release Notes]]). This page says what exists. The state of every phase is on [[Status and Roadmap]]; the stated limits are on [[Limitations and Known Issues]]; the first release is described on [[Release Notes]].

## What exists, by component

| Component | What it offers | Version |
|---|---|---|
| `kingres_shard` | Hash-distributed tables (fixed number of buckets), reference tables, distributed DML and DDL, two-phase commit, standbys and `promote_node`, bucket moves, the row router for bulk writes, query pushdown, the table lifecycle functions, distributed schemas, repartitioned joins, `MERGE`, distributed columnar tables, approximate `count(DISTINCT)` | 0.9 |
| `kingres_ledger` | Ledger tables with a hash chain and Merkle blocks, digests, `ledger_verify`, inclusion proofs, a write guard, client signatures | 0.3 |
| `kingres_sketch` | Approximate distinct count (`hll`), top-n (`topn`), percentiles (`tdigest`) with partial aggregation in the shard groups | 1.0 |
| `kingres_timepart` | Time partitions created ahead and retention by policy; conversion of old partitions to columnar storage and back; policies on user-partitioned distributed tables | 0.3 |
| `kingres_columnar` | A table access method that stores a table column by column with compression; append-only; parallel scan, B-tree indexes, logical decoding of inserts, reuse of free space | 0.2 |
| `kingresd` | The control plane: agent, manager, client router, REST API; servers, databases, roles, grants, rebalance, failover, certificates, configuration, ledger signing, publication and anchoring, export and import | REST contract 0.53.0 in release 0.4.0 (0.41.0 in 0.3.0) |
| REST contract | `kingres/api/openapi.yaml`: 199 operations in releases 0.2.2 and 0.2.3 (178 operations on 142 paths in 0.1.0; 257 operations on 205 paths in 0.41.0 in release 0.3.0; 358 operations on 280 paths in 0.53.0 in release 0.4.0; 0.54.0 in release 0.4.1, the same 358 operations; 0.56.0 with 397 operations on 312 paths in release 0.5.0; 0.57.0, the same operations, in release 0.5.1) | 0.57.0 |
| Web console | A Vue 3 single-page application served by `kingresd` on every node | follows the contract of its release (0.61.0 in 0.5.6, 0.60.0 in 0.5.5, 0.59.0 in 0.5.3 and 0.5.4, 0.58.0 in 0.5.2, 0.57.0 in 0.5.1, 0.56.0 in 0.5.0, 0.54.0 in 0.4.1, 0.53.0 in 0.4.0, 0.41.0 in 0.3.0, 0.37.0 in 0.2.2 and 0.2.3) |
| `kingres-verify` | Standalone verifier for ledger digests, proofs, publications, signatures and anchors; does not trust the database. Its release files are signed with the project's release key | built from the Go standard library only |
| Packaging | Debian package (`.deb`) and container image, one per PostgreSQL major, for amd64 (RPM packages since 0.2.0); a three-node development cluster in Docker Compose; systemd unit; release script | 0.1.0 |

`kingresd` starts each instance with `shared_preload_libraries = 'kingres_shard,kingres_ledger,kingres_columnar,pg_stat_statements'`; `kingres_columnar` and `pg_stat_statements` are left out when their library is absent. `pg_stat_statements` and `plpgsql` are installed in every database that `kingresd` creates.

## Capabilities by phase

| Phase | Capability | State |
|---|---|---|
| 0 | Foundation: fork, two branches, rebrand, licence | Done |
| 1 | Sharding MVP: fixed hash buckets, catalog, routing | Done |
| 2 | Distributed DML and DDL, two-phase commit, reference tables | Done |
| 2b | Pushdown, row router, colocated joins | Done |
| 3 | Control plane, REST API, web console, package | Done |
| 4 | Bucket movement and rebalance | Done |
| 5 | High availability: heartbeats, leases, standbys, client entry point; manual and automatic failover (off by default), planned switchover, switchover and hard failover of the map group, restore of preferred primaries, escrow of the CA key | Done |
| 6 | Ledger tables, verify, verifier | Done |
| 7 | Signing, publication, anchoring, aggregate digest, client signatures | Done, except step 24 (external signer command, publication mirrors, anchor probe from another server) |
| 9 | Table lifecycle: distribute a table that holds rows, make it ordinary again, change the distribution, related tables, user-partitioned tables | Done |
| 10 | Elasticity: split a bucket, weights, rebalance by disk size, automatic mode, drain a server | Done |
| 11 | Distributed schemas (schema-based sharding) | Done |
| 12 | Real-time analytics | Done |
| 13 | Configuration from the console | Done |
| 14a, 14b, 14c | Export and import of a table (CSV) and of a database (one archive) | Done |
| 8 | Atomic visibility of distributed transactions and a multi-node ledger | In design since 2026-11-28; not built, not in 0.1.0 |
| 15 | Management of third-party extensions | Released in 0.2.0 with pgvector and pgaudit bundled; pg_cron bundled in 0.2.1 ([[Extensions]]) |

## Features in more detail

**Sharding** ([[Sharding]], [[Sharding Query Pushdown]], [[Sharding Table Lifecycle]], [[Rebalancing]])

- A distributed table is split into a fixed number of hash buckets assigned to shard groups; a reference table is held in full by every node. A schema can be distributed as a unit.
- Writes can be sent to any node, which routes them. A distributed transaction uses two-phase commit with Read Committed in each shard and no global snapshot.
- The row-moving scan answers every query and stays as the fallback; pushdown paths (closed queries, partial aggregation, sort and limit, colocated joins, repartitioned joins) only add faster paths. From 0.2.0 the repartitioned join ships up to three tables, also the preserved side of an outer join, and `UPDATE ... FROM` and `DELETE ... USING` run on the groups.
- Buckets can be moved or split, and the control plane drives a rebalance (by bucket count or by disk size, with weights, an automatic mode and the draining of a server).

**High availability** ([[High Availability]])

- Standbys, failover and switchover are part of `kingresd`, fenced by leases from a majority of servers. Automatic failover is off by default.

**Ledger** ([[Ledger]], [[Ledger Signing and Publication]], [[Ledger Anchoring]], [[The Verifier]])

- Tamper evidence for tables: entries are chained and gathered in Merkle blocks; `ledger_verify` checks the database against itself.
- The control plane keeps a transparency log per chain, signs checkpoints, serves a publication, and can anchor checkpoints in WORM object stores, RFC 3161 time-stamp authorities and OpenTimestamps (the last two tested against local fakes only). The verifier checks all of it without trusting the database. Since 0.2.1 the server also checks its own anchors (the check `anchors` of a ledger verification, with a stored report that says `ok`, `failed` or `incomplete`) and audits its own publication on a schedule (every 24 hours by default; the alerts `ledgerPublicationAltered`, `ledgerPublicationBehind` and `ledgerPublicationUnreadable`); this is not the independent check, which `kingres-verify anchors` with an auditor's trust file remains.

**Control plane and console** ([[Control Plane and REST API]], [[Web Console]], [[Configuration]])

- Create or join a cluster; manage servers, server groups, databases, roles, grants, certificates, network access, PostgreSQL settings and the time zone; run a rebalance; fail over or switch over a group; see logs, alerts, metrics and the audit trail; run SQL in the workbench.

**Analytics** ([[Analytics Extensions]])

- Approximate aggregates, time partitions with retention and a scheduler, columnar storage, conversion of tables between row and columnar storage.

**Export and import** ([[Administrator Guide]])

- A table as CSV, and a whole database as one archive that creates a new database; both are off until the cluster setting `dataTransfer.enabled` is on. A database archive carries no roles, grants, functions, triggers, policies or large objects, and a ledger table restarts its chain.

**Release 0.5.6** ([[Release Notes]]): the fixes of the issues 101 to 114 and 116 (a rebalance that balances each sharded database on its own, a bucket move on PostgreSQL 18, a statement that waits for a server that cannot be reached, change data capture from PostgreSQL 15 and 16, the ledger of a database restored from a dump, backup before the restart that switches archiving on, the survivor of a two-server cluster) and a guide page on a value unique across shard groups; contract 0.61.0, no Breaking list. **Release 0.5.5** ([[Release Notes]]): the console and control-plane fixes found with the screenshots of 0.5.4, the end of the SSL "unexpected eof" lines in the logs of the other servers, and `kingres_shard.serializable_across_groups` as a cluster-only parameter; contract 0.60.0, no Breaking list. **Release 0.5.4** ([[Release Notes]]): help beside every page of the console, a blocking step taken where the action waits, a fresher look, Go 1.27.5, the fixes of a third and a fourth review of the whole system, and a short Breaking list (a refusal of an address that used to be accepted); contract 0.59.0. **Release 0.5.3** ([[Release Notes]]): the later console commits of pull request 94 (every action that waits for a step offers it and the way back), the repair of change data capture for the Debezium sources, `add_node` confirming the prepared transaction when it can, and contract 0.59.0, with no Breaking list. **Release 0.5.2** ([[Release Notes]]): an MCP server for AI agents (`kingres-cli mcp serve`, [[MCP Server]]), 41 new administration commands of `kingres-cli`, a planned switchover without the long pause, a stricter REST server (contract 0.58.0, with a Breaking list on [[Upgrades]]) and the fixes of two reviews.

**Release 0.5.1** ([[Release Notes]]): the fixes of the issues 83 to 91 (failover while the manager leader is gone, the catalogs of sharded databases, the migration of a cluster moved to a new image, the verification of releases on an image cluster, the update of the extensions of KingresDB itself) and of the console; no new feature.

**Release 0.5.0** ([[Release Notes]])

- **Change data capture** from PostgreSQL, MySQL, MariaDB, SQL Server, Oracle and Db2 into the cluster, read-only, with a cutover for every source ([[Change Data Capture]]).
- **Live transfer, incoming** from another PostgreSQL (15 to 19), with a verified cutover, pause and resume ([[Live Transfer]]).
- **Optional packages and images**: PL/Python, PL/Perl, JIT (off by default), the development kit and the capture runner ([[Optional Packages and Images]]).
- **A crashed primary is started again** by `kingresd`; the alert `unavailableBuckets` is raised ([[High Availability]]).
- **A new console design**, search and shortcuts ([[Web Console]]).
- **Not run:** the comparison campaign of phase 17; there is no performance figure ([[Benchmark and Chaos Tooling]]).


## What is not built

- Phase 8 (atomic visibility of distributed transactions, witnesses and a notary of checkpoints for the ledger): released in 0.4.0, off by default ([[Atomic Visibility]]). Not built: a global snapshot across shard groups. The incoming direction of live transfer and change data capture (phase 25) are built in 0.5.0 ([[Live Transfer]], [[Change Data Capture]]).
- Phase 15 (management of third-party extensions): released in 0.2.0; pgvector and pgaudit are bundled in the Debian package, the image and the RPM packages; pg_cron was withheld from 0.2.0 and is bundled in 0.2.1 (off until it is switched on); the pushdown for pgvector and PostGIS is not built. See [[Extensions]].
- An external signer command for the ledger, publication mirrors, the anchor probe from another server, and the runs of the anchors against real time-stamp authorities (phase 18, task 2). The check `anchors` of a ledger verification and the scheduled audit of the publication are built in release 0.2.1. `kingres-cli` is part of release 0.2.0 (2026-11-30) and later ([[Command Line Client]]).
- Automated backup and point-in-time recovery set-up; packages for arm64; an RPM in 0.1.0 (it comes with the release after it); signatures of the packages themselves and an apt or dnf repository. See [[Limitations and Known Issues]].

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/README.md)
- [kingres/CHANGELOG.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/CHANGELOG.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/openapi.yaml)
- [kingres/docs/guide/limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/limitations.md)
