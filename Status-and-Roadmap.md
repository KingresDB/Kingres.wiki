# Status and Roadmap

This page is a reader's summary of the phase table in [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md), which is the authority, and of the roadmap in [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md). When this page and the README differ, the README is right. See [[Product Overview and Features]] for a capability view and [[Limitations and Known Issues]] for the stated limits.

**The first release, 0.1.0, was published on 2026-11-28** (tags `kingres-0.1.0-pg18` and `kingres-0.1.0-pg19`); its notes are on [[Release Notes]]. The project owner decided on 2026-11-15 that the first release contains every phase except phase 8 (phases 0 to 7, 2b and 9 to 13), and later added phases 14a, 14b and 14c. Every one of those phases is built. Phase 8 is in design since 2026-11-28 and not built. Phase 15 is designed and comes after the first release.

"Done" in the README means written, tested and reviewed where the work log says so. The reviews are reports under [kingres/docs/reviews](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/reviews); the dated record of the work is the [work log](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md).

## The phases

| Phase | What | State | Design |
|---|---|---|---|
| 0 | Foundation: fork, branches, rebrand, licence | Done | [ADR 0024](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md) |
| 1 | Sharding MVP | Done | [shard-mvp.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-mvp.md) |
| 2 | Distributed DML and DDL, two-phase commit, reference tables | Done | [shard-phase2a.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase2a.md) |
| 2b | Pushdown, row router, colocated joins | Done | [shard-phase2b.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase2b.md) |
| 3 | Control plane, REST API, console, package | Done | [control-plane-2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/control-plane-2.md), [control-plane-3.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/control-plane-3.md) |
| 4 | Bucket movement and rebalance | Done | [shard-phase4.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase4.md) |
| 5 | High availability | Done: standbys, failover, automatic failover, planned switchover, restore of preferred primaries, switchover and hard failover of the map group (`lostServerId`), local release of a held map group, and escrow of the CA key (off until switched on) | [ha-phase5.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5.md), [ha-phase5-part2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5-part2.md) |
| 6 | Ledger | Done (`kingres_ledger` 0.3, the verifier, the Ledger page) | [ledger-mvp.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-mvp.md), [ledger-0.2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-0.2.md) |
| 7 | Signing, anchoring, publication, aggregate digest | Done, except step 24 (an external signer command, publication mirrors, the anchor probe from another server), which is not in the first release | [ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-phase7.md) |
| 8 | Atomic visibility of distributed transactions, multi-node ledger (witnesses and a BFT notary of checkpoints) | In design since 2026-11-28; not built, not part of 0.1.0 | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) |
| 9 | Table lifecycle | Done, including distribute with related tables and the operation indicator of a table | [shard-phase9.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase9.md) |
| 10 | Elasticity | Done: strategies, weights, automatic mode, drain (with the hand-over of the map group), bucket split, the standby lag rule | [shard-phase10.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase10.md) |
| 11 | Distributed schemas | Done, including schema items in rebalance plans and the drain | [shard-phase11.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase11.md) |
| 12 | Real-time analytics | Done: `kingres_sketch` 1.0, `kingres_columnar` 0.2, `kingres_timepart` 0.3; repartitioned joins, `MERGE`, columnar tables and approximate `count(DISTINCT)` in `kingres_shard` 0.9; time partitioning of distributed tables; control plane and console | [analytics-phase12-queries.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-queries.md), [analytics-phase12-storage.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-storage.md) |
| 13 | Configuration from the console | Done | [config-phase13.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/config-phase13.md) |
| 14a | Table CSV export and import | Done | [data-export-import.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/data-export-import.md) |
| 14b, 14c | Database export and import | Done; the archive is checked as hostile input | [data-export-import.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/data-export-import.md) |
| - | Security hardening of the extensions, `pg_stat_statements` and PL/pgSQL | Done: the extensions do not trust a schema that another role can write to; `pg_stat_statements` is preloaded and created in every database made by `kingresd`; `plpgsql` is in every such database | [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/operator-guide.md#14-query-statistics-pg_stat_statements-and-plpgsql) |
| 15 | Management of third-party extensions | Built and merged after 0.1.1, **unreleased** (ships with 0.2.0): the registry, cluster-wide install, the preload allowlist, the console and the packaging of pgvector, pg_cron and pgaudit in the Debian package and the image (the RPM packages do not carry them yet); the pushdown for pgvector and PostGIS and PostGIS itself are not merged; not part of 0.1.x | [[Extensions]] |
| 16 | Build options of the released packages (GSSAPI, LDAP, PAM, PL/Python, PL/Perl and JIT on; PL/Tcl and NLS only on request) and extension packages (RPM targets, a `kingres-dev` package) | **Designed, not built.** The owner decided D1 to D3 on 2026-11-29: those options on; authentication in the main package, each language and JIT as an optional package of the same version, `kingres-dev` separate; the authentication libraries become hard dependencies of the main package after their size and dependencies are measured. Nothing of it is built or released. Comes after phase 15 | [design](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/build-options-phase16.md), [[Architecture Decisions]] (ADRs 0041 to 0046) |
| 17 | Benchmarking, chaos testing and performance (cluster benchmarks against PostgreSQL with Patroni, including moves and analytics, a chaos harness, performance work driven by them) | Planned after release 0.3.0 (the content of 0.2.0 and 0.3.0 is not defined in the repository); not designed in detail, not built, no decision taken | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) |
| 18 | Ledger: trust anchors completed (the `anchors` check and the scheduled publication audit; runs against real authorities) | Planned; not scheduled; not built | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) |
| 19 | Upgrade of a cluster from the console (the package from the GitHub releases or an upload, verification on every server, a root-owned helper, preflight, one task that upgrades the servers and then the extensions) | Planned to ship with release 0.3.0 and built in parallel; not designed in detail, not built. Decided by the owner on 2026-11-29 (ADRs 0035 to 0037), no open decision of the owner | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) |

The research and the design of phases 9 to 12 and 13 are in the roadmap section of the architecture document. A comparison with the documentation of Citus 13.0 led to phases 9 to 12.

## Phases 15 to 19 and 8

- **Phase 15, third-party extensions.** The aim is to install and manage extensions that are not part of KingresDB from the console, on every server. The machinery (the registry, the refusals, the cluster-wide statements, the feature locks in sharding and in `kingres_timepart`, `kingres_columnar`, `kingres_ledger` and `kingres_sketch`, the table rules and the schema rule (`KE005`), the standby check at registration, the new `check_cluster` findings, the preload list, the control plane, the console and the command line; `kingres_shard` 0.10, `kingres_timepart` 0.4, contract 0.35.0) is merged on the main branch and **unreleased**: it ships with 0.2.0, and 0.1.0 and 0.1.1 have none of it. pgvector 0.8.7, pg_cron 1.6.8 and pgaudit are bundled in the Debian package and the image (the RPM packages do not carry them yet). The pushdown for pgvector and PostGIS is not built. An extension that duplicates a function of KingresDB (Citus, TimescaleDB) is refused for good. See [[Extensions]].
- **Phase 16, build options and extension packages.** Planned on 2026-11-29 after an objection about compatibility with the PostgreSQL ecosystem, and **designed, not built** (the design is `build-options-phase16.md`). The owner decided D1 to D3 on 2026-11-29: GSSAPI, LDAP, PAM, PL/Python, PL/Perl and JIT are switched on in the released packages, PL/Tcl and NLS only on request; authentication is in the main package, each language and JIT are optional packages of the same version, and `kingres-dev` is separate; the authentication libraries become hard dependencies after measuring. ADRs 0041 to 0043 are Accepted, 0044 to 0046 are Proposed. No release has any of it: until it is built, the packages have no `gss`, `ldap` or `pam` method, no PL/Python or PL/Perl and no JIT. See [[Architecture Risks and Technical Debt]], section 5.
- **Phase 17, benchmarking, chaos testing and performance.** Planned for after release 0.3.0: cluster benchmarks of one PostgreSQL server, PostgreSQL with Patroni, one KingresDB server and a KingresDB cluster (including the cost of a bucket move and a hybrid analytic workload), a chaos harness for failover, and performance work driven by the results. Nothing of it is built. See [[Architecture Risks and Technical Debt]], sections 6 and 8 to 11.
- **Phase 18, ledger trust anchors completed.** The check `anchors` of a ledger verification and the scheduled audit of the publication, and recorded runs against real time-stamp authorities. Planned; not scheduled; not built. See [[Architecture Risks and Technical Debt]], section 7.
- **Phase 19, upgrade of a cluster from the console.** Planned to ship with release 0.3.0 and built in parallel with other work. Decided by the owner on 2026-11-29: the package comes from the GitHub releases (an upload for a cluster without outbound access), an upgrade starts only when an administrator starts it, a small root-owned helper installs only packages signed by a trusted release key, the pause of writes is measured first, no rollback is promised, and the release key is rotated in the standard way with keys added by an administrator. Nothing of it is built. See [[Architecture Risks and Technical Debt]], section 12 and [[Upgrades]].
- **Phase 8, atomic visibility of distributed transactions and a multi-node ledger.** The project owner decided on 2026-11-28 to build phase 8; it is in design and **nothing of it is built or shipped**. Part 1, [atomic visibility](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/phase8-atomic-visibility.md), is designed so that a covered read-only statement over several shard groups never sees a two-phase-commit transaction on one group and not on another. It is not a global snapshot: there is no causal order across groups, no snapshot isolation, and write skew remains. It is off by default (modes off, record, observe, enforce, with a kill switch), makes no change to the PostgreSQL core ([ADR 0032](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0032-phase-8-makes-no-core-patch.md); a timestamp design was [rejected](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/phase8-timestamp-snapshot-rejected.md) for that reason), and does not cover REPEATABLE READ or repartitioned joins in its first release. Part 2, the [multi-node ledger](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/phase8-multinode-ledger.md), is independent witnesses (k-of-n cosignatures) and a CometBFT notary of checkpoints, in the same release as part 1, with test witnesses and validators run by the project (one trust domain: they prove the mechanism, not independence). Until phase 8 is built and released, a statement that spans shard groups reads each group at its own snapshot, and the ledger has one chain per shard group.

## Details by area

### Sharding (phases 1, 2, 2b, 4, 9, 10, 11)

- Phases 1 and 2: see [[Sharding]].
- Phase 2b: reads and writes that earlier needed the row-moving scan have faster paths (closed queries, partial aggregation, sorted streams with limit, joins of colocated tables, a row router for bulk writes). The complete scan stays as the fallback for every query ([ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md)). See [[Sharding Query Pushdown]].
- Phase 4: `kingres_shard` moves buckets and the control plane drives a rebalance as a task, with stop, resume and reports. A rebalance runs one move at a time by default. See [[Rebalancing]].
- Phase 9: distribute a table that already holds rows (blocking and online), make it ordinary again, change the distribution column, the bucket count or the colocation group, distribute user-partitioned tables, carry dependent views, and distribute related tables together. See [[Sharding Table Lifecycle]].
- Phases 10 and 11: splitting a bucket, weights per server, plans by disk size, an automatic mode (off by default), draining a server with the hand-over of the map group, and distributed schemas placed and moved as units.

### High availability (phase 5)

Failover is part of `kingresd` and is fenced by leases. Built: standbys, manual and automatic failover (off by default), planned switchover of an ordinary group and of the map group, hard failover of the map group while its server is alive, restore of preferred primaries, local release of a map group that is held back for good, and escrow of the certificate authority key. Failover is new in the first release, and the limitations page says what is not tested on a cluster. See [[High Availability]].

### Ledger (phases 6 and 7)

`kingres_ledger` 0.3 with blocks, digests, inclusion proofs, client signatures and a write guard; signing keys, a transparency log per chain, an aggregate log per database, a publication listener, anchoring to a WORM object store, an RFC 3161 authority and OpenTimestamps (the last two tested against local fakes only), bundles, and the verifier `kingres-verify`. Not in the first release: an external signer command, publication mirrors, the anchor probe from another server, the scheduled audit of the publication and the check `anchors` of a verification. See [[Ledger]], [[Ledger Signing and Publication]], [[Ledger Anchoring]] and [[The Verifier]].

### Analytics (phase 12)

`kingres_sketch` 1.0, `kingres_timepart` 0.3 and `kingres_columnar` 0.2, and in `kingres_shard` 0.9 the repartitioned join, `MERGE` on distributed tables, distributed columnar tables and approximate `count(DISTINCT)`. The control plane has approximate aggregates, conversion between row and columnar storage and time-partitioning policies with a scheduler. See [[Analytics Extensions]]. **Unreleased, for 0.2.0 (`kingres_shard` 0.10):** the repartitioned join ships up to three tables and a table that an outer join preserves, a join of tables of two colocation groups is a repartitioned join, and `UPDATE ... FROM` and `DELETE ... USING` run on the groups ([[Sharding Query Pushdown]], [[Limitations and Known Issues]]).

### Configuration and transfers (phases 13 and 14)

PostgreSQL parameters and time can be changed from the console with preview warnings ([[Configuration]]). A table is exported and imported as CSV, and a database is exported as one archive and imported from it; both are off until the cluster setting `dataTransfer.enabled` is on ([[Administrator Guide]]).

## Versions

The first release carries `kingres_shard` 0.9, `kingres_ledger` 0.3, `kingres_sketch` 1.0, `kingres_timepart` 0.3 and `kingres_columnar` 0.2 ([packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)). The REST contract is 0.34.0 (178 operations on 142 paths; [api README](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)). The bases are PostgreSQL 18.7 and PostgreSQL 19.0.

## Related pages

- [[Product Overview and Features]]: what exists, by component and by phase.
- [[Limitations and Known Issues]]: the stated limits, grouped by area.
- [[Release Notes]]: the first release, 0.1.0 (2026-11-28).
- [[Architecture]] and [[Enterprise Architecture]]: the design and the roadmap as a capability map.

## Where the history is

- The dated record of work, how it was verified and what is open: [worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md).
- Every review report: [kingres/docs/reviews](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/reviews). The file names carry the date and the subject.
- Decisions: [ADR index](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/README.md).

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)
- [kingres/CHANGELOG.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/CHANGELOG.md)
- [kingres/docs/worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)
