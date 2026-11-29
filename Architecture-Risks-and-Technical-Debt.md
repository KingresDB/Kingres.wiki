# Architecture Risks and Technical Debt

This page is arc42 chapter 11. It collects the limits and risks that the repository states for the first release: [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md), the "Known limitations" of the [changelog](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/CHANGELOG.md) (section 0.1.0, published on 2026-11-28), and the risk table of [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md). Those documents are the authority; when they change, they win. For the user-visible view see [[Limitations and Known Issues]]; for the phases see [[Status and Roadmap]]. The reviews of each part and what they found are in [kingres/docs/reviews](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/reviews) and the [work log](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md). Section 4 answers the objection that a fork of PostgreSQL has to maintain a database engine of its own, with what was measured in the tree.

## 1. Limits and risks of the first release

| # | Area | Limit or risk | Source |
|---|---|---|---|
| R1 | Consistency | No global snapshot: a statement that spans shard groups reads each group at its own snapshot, so a reader can see a transaction's effects on one group before another; `SERIALIZABLE` is per node only. Atomic visibility of distributed transactions is phase 8, in design and not built (it is not a global snapshot) | [ADR 0009](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0009-two-phase-commit-no-global-snapshot.md), limitations.md |
| R2 | Ledger | One ledger chain per shard group with the aggregate digest of phase 7; no multi-node ledger with consensus (phase 8, in design, not built) | limitations.md |
| R3 | High availability | Failover is new in this release: test your recovery procedure on your own cluster. Automatic failover is off by default. Two failures at once, and a failure during a rebalance, are not tested on a cluster. A cluster of one server has no failover. A failover cannot restore data that no standby had; a real request must accept that explicitly | limitations.md, changelog |
| R4 | Map group failover | A hard failover or a planned switchover of the map group whose candidate then dies cannot be released through REST when the map group has only one standby (every REST call answers 503). The way out is the local command `kingresd -release-map-hold -lost <serverId> -accept-data-loss` on the server of the old leader. The declaration `lostServerId` needs a second standby, a session with a SCRAM password and a current cache of the administrators' keys (`admin-keys-max-age`, 72 hours by default) | limitations.md, [ADR 0026](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0026-the-candidate-of-the-map-group-receives-the-proof-of-the-operators-session.md) |
| R5 | Certificate authority key | The escrow of the CA key is off until an administrator switches it on; a server that holds a copy can become the authority. Without it the new leader after a map group failover raises `certificateAuthorityUnavailable` until the operator restores `pki/ca.key` and `pki/revoked.json` from a backup. There is no automated backup of the key | limitations.md, operator guide |
| R6 | Transfers | Table CSV transfer is off by default, needs TLS and is limited to 2 GiB of decompressed CSV (256 MiB for a reference table). A database export and import carry no roles, grants, functions, triggers, policies or large objects; a ledger table restarts its chain ([ADR 0028](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0028-ledger-tables-are-carried-as-data-and-restart-their-chain.md)). A change of the manager leader at every step of a table transfer or of a database import is not tested on a cluster. An import that cannot go on is paused and needs an operator; the rules are in limitations.md | limitations.md, changelog |
| R7 | Anchoring and publication | Anchoring to RFC 3161 authorities and OpenTimestamps was tested against local fakes only. The check `anchors` of a verification and a scheduled audit of the publication are not built. Not in the first release: an external signer command, publication mirrors and the anchor probe from another server | limitations.md, changelog |
| R8 | Ledger | A check inside the database is relative to a digest kept elsewhere. A database can be dropped with its ledger by every role that has the privileges of its owner or can `SET ROLE` to it. After a restore of the system database the operator accepts the loss and the logs fork against what was published ([ADR 0025](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md)). The signing key's passphrase and the private keys must be backed up by the operator, apart from each other | limitations.md |
| R9 | Sharding | The row-moving distributed scan is slow for large tables by design; it is the fallback that answers every statement. Pushdown makes some differences visible (a cursor without `SCROLL` cannot scan backward; a pushed statement can fail with `KS001`; floating point aggregates can differ in the last digits). A number of shapes are not pushed or are refused (`UPDATE ... FROM` and `DELETE ... USING` across tables, some `MERGE` shapes). The number of buckets is fixed at creation; a bucket split cannot be undone | [ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md), limitations.md |
| R10 | Columnar storage | `kingres_columnar` is append-only (no `UPDATE` or `DELETE`), has B-tree indexes only, no TOAST and no vectorised execution; `CREATE INDEX CONCURRENTLY` and `REINDEX CONCURRENTLY` are refused. It must be preloaded by every instance for as long as its WAL exists; restart the standbys of a group before its primary | limitations.md, [packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md) |
| R11 | Time partitioning | A `REPEATABLE READ` or `SERIALIZABLE` transaction whose snapshot is older than a conversion and has not read the table yet sees the converted partition empty. Retention and conversion of columnar partitions need `kingres_columnar` 0.2 on every server | limitations.md |
| R12 | Upgrade | A cluster runs one PostgreSQL major; there is no move between majors. A planned switchover must not run while servers of two versions run | limitations.md, [[Upgrades]] |
| R13 | Packaging | Debian package and container image for amd64 on Ubuntu 24.04 in 0.1.0 and 0.1.1 (no RPM there); from the release after 0.1.1 also an RPM for the RHEL 9 family, tested on AlmaLinux 9 only and not with SELinux enforcing; no arm64. Packages and images are not signed (the checksums are signed since 0.1.1), there is no apt or dnf repository, no SBOM, and the images of the releases are on Docker Hub (`kingres/kingres`), not in a registry of the project. No automated backup and no point-in-time recovery configuration | limitations.md, changelog |
| R14 | Console and control plane | `kingres-cli` is built on the main branch and ships with 0.2.0 ([[Command Line Client]]); 0.1.0 and 0.1.1 have none. The Extensions tab shows whether an extension is preloaded but not its install state in a database. Some table operations started on another server's instance are not shown, and a server that went back to the last good configuration file is not shown as such (both marked Open in limitations.md) | limitations.md |
| R15 | Legal | The name deliberately avoids the PostgreSQL marks; a legal review of the name is still open | limitations.md |

## 2. Resolved since the first version of this page

- The WAL resource manager id of `kingres_columnar` is no longer experimental: it uses the registered id 255 (`KingresColumnar` on the PostgreSQL wiki list of custom resource managers). WAL that a development build wrote under the experimental id 128 is not replayed by this version.
- Failover of the map group, the planned switchover of the map group, the hard failover while its server is alive, and the escrow of the CA key are built.
- Phases 9 to 13 and 14 (table lifecycle, elasticity, distributed schemas, analytics, configuration, export and import) are built.

## 3. Architectural risks

| Risk | Source | Mitigation named in the sources |
|---|---|---|
| No global snapshot: a cross-group read can see a partially committed distributed transaction | [ADR 0009](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0009-two-phase-commit-no-global-snapshot.md) | Documented; single-group transactions are fully correct; a test documents the anomaly; phase 8 (in design, not built) |
| Map group as single point of failure and DDL bottleneck | architecture.md risks | Synchronous standby, map copied to every node, failover and switchover of the map group |
| A server that takes over a failed neighbour runs two primaries and carries the load of both | architecture.md risks | Capacity headroom; "restore preferred primaries"; alerts |
| The ledger detects but does not prevent | `kingres_ledger` README, architecture.md | External anchoring, publication; `ledger_status` lists roles that can drop a database |
| Rebase cost on each new PostgreSQL major | architecture.md risks, [ADR 0001](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0001-thin-fork-with-extensions.md), [ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md) | Thin fork, a small register of core patches, one source with a compat header; the most exposed parts are the planner integration of `kingres_shard` and `kingres_columnar`. Measured in section 4 |
| Maintenance burden of features on sharding | architecture.md risks | Tests of each feature on a cluster; one line of work at a time on `contrib/kingres_shard` because parallel changes have conflicted before |
| Setup wizard of an uninitialised node claimed by someone on the network | architecture.md risks | One-time setup token, loopback only until used; the container image accepts remote setup, guarded by the token only, so publish its ports on `127.0.0.1` |
| A compromised member of the cluster | control plane README | Stated trust model: every server of a cluster is fully trusted by every other |
| A user database that plants objects in the schema of an extension | [[Security Model]] | The extensions and `extguard` check the schema before a superuser reads or calls anything in it |
| Trademark | architecture.md | The name KingresDB; "derived from PostgreSQL" notice; legal review open |
| Licence | [ADR 0004](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0004-postgresql-license-no-citus-code.md), [ADR 0024](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md) | No Citus code; own code AGPL-3.0-only |
| Time between a committed ledger transaction and a published digest | `kingres_ledger` README | Block interval plus digest interval; anchoring shortens it |

## 4. The fork risk: how far KingresDB is from PostgreSQL

**The objection.** A database that forks PostgreSQL has to carry upstream's work itself for as long as it lives: security patches, bug fixes, changes to the planner and the executor, to the WAL and to replication, compatibility with extensions, and every major upgrade. It then maintains a database engine besides its product, and that cost grows every year.

**The answer in short.** The objection is true of a deep fork, and the history in [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) shows it (Postgres-XL, Greenplum). It does not describe KingresDB as built: no file of PostgreSQL's engine is changed. A cost of following upstream remains, and it is of another kind: keeping the extensions working on every new major, and publishing a release after every upstream release. This section measures the first and lists the second, so that both can be checked again later.

The numbers below were measured on 2026-11-29 on `kingres-18` at `783247e113` and `kingres-19` at `6c79fa27f5`.

### 4.1 What is changed in PostgreSQL

| | `kingres-18` against `REL_18_7` | `kingres-19` against `REL_19_0` |
|---|---|---|
| Upstream files changed, outside `kingres/` and `contrib/kingres_*` | 7 | 4 |
| Of these, the core-patch register (KP-0001 to KP-0004) | `meson.build`, `contrib/meson.build`, `README.md`, `LICENSE` (a new file) | the same four |
| Of these, other files | `.github/CODE_OF_CONDUCT.md`, `.github/CONTRIBUTING.md`, `.github/SECURITY.md` | none |
| Files changed under `src/` (the server, the planner, the executor, the WAL, replication) | 0 | 0 |

KingresDB's own code is in its own directories: about 74,000 lines of C in the five extensions under `contrib/kingres_*`, and the control plane, the console and the verifier under `kingres/`. The four registered patches are the product version string, the line that adds the extensions to the build, a section of the top-level README and the licence text ([[Branching and Synchronisation]]).

The measurement can be repeated in a clone that has the PostgreSQL repository as the remote `upstream` with its tags (upstream tags are not pushed to the project repository):

```
git diff --stat REL_18_7 kingres-18 -- . ':(exclude)kingres' ':(exclude)contrib/kingres_*'
git diff --stat REL_19_0 kingres-19 -- . ':(exclude)kingres' ':(exclude)contrib/kingres_*'
```

### 4.2 The objection, item by item

| Item of the objection | Does it apply? | Why |
|---|---|---|
| Security patches and bug fixes | Not as merge work | They arrive with the rebase onto the next upstream minor tag. Only the four registered files can conflict. What remains is the duty to publish (4.3, point 5) |
| Planner and executor changes | Not in the core; yes as extension compatibility | No planner or executor file is changed. The extensions attach through PostgreSQL's hooks (`planner_hook`, `set_rel_pathlist_hook`, `set_join_pathlist_hook`, `create_upper_paths_hook`, `ExecutorStart_hook`, `ExecutorCheckPerms_hook`, `ProcessUtility_hook`) and custom scans. A new major that changes a hook or a planner structure breaks the build or a test of the extension, not a merge |
| WAL changes | Not in the core; yes for `kingres_columnar` | `kingres_columnar` is a table access method with its own WAL resource manager (the registered id 255). It depends on those two interfaces staying as they are |
| Replication changes | Not in the core; yes as behaviour | Bucket moves use logical replication and standbys use physical replication, both unmodified. A change of upstream behaviour shows in the extension: PostgreSQL 19 renamed a column of `pg_stat_subscription_stats` that a `kingres_shard` script read, and the script had to follow |
| Extension and driver compatibility | No | Every PostgreSQL version symbol is unchanged (`PG_VERSION`, `PG_VERSION_NUM`, `PG_MAJORVERSION`, `server_version`, `pg_config --version`); KP-0001 only appends `(KingresDB <version>)` to the long version string |
| PostgreSQL version upgrades | Yes, bounded | Done once, from 18 to 19: the core patches applied unchanged to `REL_19_RC2` and to `REL_19_0`. The differences between the majors are in one header per extension, `src/pg_compat.h`: 351 lines with 16 version checks in `kingres_shard`, 110 with 2 in `kingres_columnar`, 102 with 3 in `kingres_ledger`, 28 with 1 in `kingres_sketch`. One source file outside these headers still has a version check |

### 4.3 The cost that remains

1. **Dependence on PostgreSQL internals.** The hooks, the custom scan interface, the table access method interface, custom WAL resource managers, transaction callbacks and background workers are public extension interfaces, but they are not frozen between majors. For phase 8 (in design, not built) [upstream-sync.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/upstream-sync.md) already lists fifteen internals to check first on every minor and every major upgrade, each with the test that fails if it changed. This cost comes from the size of the extensions, not from the fork: the same extensions on an unmodified PostgreSQL would carry it too.
2. **A new major every year.** Each one costs a new section in each `pg_compat.h` and a full test run on every supported major. architecture.md names this the main risk of the project. How long KingresDB maintains each major is not decided.
3. **The minor rebase has not been run yet.** `REL_18_7` and `REL_19_0` are the newest upstream tags of their majors on 2026-11-29, so the routine "rebasing onto a new minor release" of upstream-sync.md has never been needed. It is a recommendation until its first run; that run records its conflicts in the work log, and the count of conflicts is the measure of whether the thin fork holds.
4. **No automated watch of upstream.** There is no build service, by decision ([[Branching and Synchronisation]]). Somebody has to notice an upstream release and run the routine by hand.
5. **The duty to publish.** This is the one cost that comes from being a fork. `kingres_shard` does not compile against stock PostgreSQL, by design (it needs `KINGRES_VERSION`), so a user of KingresDB runs KingresDB's builds and cannot take a fixed server from the PostgreSQL project or a distribution. After every upstream security release the project owes a rebase, the test runs, and a new package and image for both majors. The documents state no target for how soon after an upstream release that happens.
6. **A gap in the register.** The three files under `.github/` in the table of 4.1 exist upstream, are changed on `kingres-18` only, and have no row in [core-patches.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/core-patches.md), whose rule 4 asks for one. They are documentation and cannot break a build, but they can conflict in a rebase and they make the two product branches differ.

### 4.4 When the objection would become true

The objection becomes true on the day a patch changes a file under `src/`. Each such patch is carried through every minor rebase and every major, on two branches. The defences are the rules of the register (an extension first, one small commit per patch, a test that fails without it, a row in the same commit) and decisions that keep new work out of the core: phase 8 makes no core patch ([ADR 0032](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0032-phase-8-makes-no-core-patch.md)), and [ADR 0001](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0001-thin-fork-with-extensions.md) is the decision for a thin fork with extensions.

Three numbers show whether the risk is growing, and they should be read again at every rebase and every new major: the count of upstream files changed (4.1), the count of conflicts of a rebase (the work log), and the size of the `pg_compat.h` headers (4.2).

## 5. Compatibility with the PostgreSQL ecosystem

**The objection.** An enterprise customer asks whether every extension and every tool it runs on PostgreSQL works unchanged on KingresDB. The more of the core a fork changes, the larger the compatibility risk. Compared with PostgreSQL and Patroni, that is a serious disadvantage.

**The answer in short.** The conclusion is partly true and the reasoning is not. The core is unchanged (section 4: no file under `src/`), so the compatibility gaps do not come from a changed engine. They come from four other places: the build options of the packages, third-party extensions that are not packaged, the rules of distributed tables, and tooling. The first two are packaging decisions and are planned as phase 16 and phase 15. The third is a property of sharding. The fourth is partly documented and partly not tested. For a customer who needs neither sharding nor the ledger, PostgreSQL with Patroni is the more compatible choice today.

### 5.1 What works unchanged

| Area | State | Source |
|---|---|---|
| Wire protocol and drivers | Unchanged. Every PostgreSQL version symbol (`PG_VERSION`, `PG_VERSION_NUM`, `PG_MAJORVERSION`, `server_version`, `pg_config --version`) is unchanged; core patch KP-0001 only appends `(KingresDB <version>)` to the long version string | [core-patches.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/core-patches.md) |
| Contrib modules | The package is built with meson, which builds the contrib modules whose dependencies are on. `pg_stat_statements` is preloaded and created in every database made by `kingresd`. `sepgsql` is not built (SELinux support is off) and `xml2` is built without XSLT; this was read from the build files, not from a package listing | [packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md), [build.sh](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/build/build.sh) |
| Tables that are not distributed | Ordinary PostgreSQL tables on one server; nothing of sharding applies | [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md) |
| Metrics | `/metrics` in Prometheus format, for an external Prometheus ([[Monitoring and Alerts]]) | [ADR 0020](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0020-no-bundled-metrics-store.md) |
| Replication | Physical replication for standbys and logical replication for bucket moves, both unmodified | section 4.2 |

### 5.2 Where KingresDB is behind PostgreSQL with Patroni

| Gap | What is true | Planned | Source |
|---|---|---|---|
| JIT, LDAP, GSSAPI, PAM, NLS | Built off in every package, for the reason "a run-time dependency and an attack surface that is not needed yet" (JIT: "a large LLVM runtime dependency") | Phase 16 | [build.sh](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/build/build.sh), [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md) |
| PL/Python, PL/Perl, PL/Tcl | Not built; only PL/pgSQL | Phase 16 | the same |
| pgvector, pg_cron, pgaudit and other third-party extensions | Not packaged for any target. Phase 15 is written and built in local branches; none of it is merged to `kingres-18` and it is not part of 0.1.1. Extensions that duplicate a KingresDB function (Citus, TimescaleDB, postgres_fdw, dblink, pg_repack, pg_ivm) are refused by decision | Phase 15, then phase 16 for the RPM targets | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md), [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md) |
| Building an extension against KingresDB | The packages carry no headers and no PGXS kit, and there is no `kingres-dev` package; building means building KingresDB from source | Phase 16 | [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md), [packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md) |
| Client program names | The client programs carry the prefix `kingres-` (`kingres-pg_dump`, `kingres-pg_basebackup`), so a script that calls `pg_dump` by name needs a change or a link | Not planned | [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/operator-guide.md) |
| Automated backup and point-in-time recovery | No automated backup and no archive configuration. Per-node `pg_dump`, `pg_basebackup` and coordinated restore points exist | Not planned in a phase | [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/operator-guide.md), section 7 |
| pgBackRest, Barman, change data capture out of a cluster | Not tested and not documented. This page does not say that they fail | Not planned | none: the repository documents none of them |
| Patroni | Not used and not bundled, by decision: `kingresd` does the failover. A tool that expects the REST interface of Patroni does not apply | Not planned | [ADR 0021](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0021-failover-in-kingresd.md), [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md) |
| Platforms | Debian package and image for Ubuntu 24.04, amd64; RPMs for the RHEL 9 and 10 families and Fedora 44 and 45 from the release after 0.1.1; no arm64 | Not planned | [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md) |
| Following upstream | The duty to publish a build after each upstream release | Not planned | section 4.3 |

### 5.3 What is different on distributed tables

These rules apply to tables that a user makes distributed or reference tables, not to ordinary tables. They are properties of sharding and not of the fork: any system that spreads one table over several servers needs rules of this kind. The sources are the README of `kingres_shard` and limitations.md ([kingres_shard README](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md), [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md)).

- Row-level security, triggers, rules, inheritance and exclusion constraints are refused on a table that is made distributed or a reference table.
- Every unique constraint and every unique index must include the distribution column.
- A statement is shipped to the shard groups only when its functions, operators and aggregates are built in or belong to an extension on a list compiled into `kingres_shard` (today `kingres_sketch`). A function of a user is never shipped, and so are not the functions of a third-party extension. The statement is then answered by the distributed scan, which is correct and slower.
- `UPDATE ... FROM` and `DELETE ... USING` that read a distributed table and write another table are refused, and `MERGE` runs only in the shapes the README lists.
- There is no global snapshot: a statement that spans groups reads each group at its own snapshot. Phase 8 (in design) removes the fractured-read part of it when switched on.

### 5.4 What is planned

- **Phase 16, build options of the released packages and extension packages** ([architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md), "Phase 16"). Planned on 2026-11-29; not designed in detail, not built, and it decides nothing yet. It covers JIT, LDAP, GSSAPI, PAM, NLS and the procedural languages, each with the reason it is off, the cost, the package it would live in and the test that verifies it. Of what phase 15 leaves open, it covers extension packages for the RPM targets and a `kingres-dev` package. It lists six open decisions for the owner.
- **Phase 15, management of third-party extensions.** Designed; the first approved list is pgvector, pg_cron and pgaudit, and PostGIS ships in a package of its own. A new candidate needs the owner's approval. It comes after the first release.
- Not planned: the rules of distributed tables (they stay as long as the data is sharded) and backup tooling.

### 5.5 What a customer should be told

1. For a customer who needs neither sharding nor the ledger, PostgreSQL with Patroni is the more compatible choice today: more build options, any extension, any backup tool, no prefix on program names.
2. For a customer who needs sharding or the ledger, the engine is unchanged PostgreSQL code. Drivers, SQL and the wire protocol work as before, and ordinary tables behave as before.
3. Before a purchase the customer should list the extensions and tools it depends on and check each against 5.2. An extension that is not packaged cannot be installed from a package today, and a tool that is untested is untested, not known to fail.
4. Authentication with LDAP, Kerberos or PAM, JIT, and Python or Perl functions are not available in the released packages. Phase 16 plans them; no date is promised.

## 6. Open questions

- **Phase 15** (management of third-party extensions) is designed and comes after the first release; extensions that duplicate a function of KingresDB are refused.
- **Moving a cluster between PostgreSQL majors** is not designed ([ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)).
- **Phase 8** (atomic visibility of distributed transactions, and a multi-node ledger with witnesses and a BFT notary of checkpoints) is in design since 2026-11-28 and not built; no core patch of PostgreSQL is made (ADR 0032), it is off by default once built, and the limits above hold until it is released.
- The "Open questions" sections of the design documents ([kingres/docs/design](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/design)) list the rest per phase.

## 7. Technical debt

- **Long documents**: the extension and control plane READMEs are very long; some sections of the control plane README keep the wording of the increment in which they were written (the README says so, and its table "What is implemented" is current). A reader needs the wiki pages to navigate them.
- **No automated build service by decision**: checks depend on discipline and local runs.

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/CHANGELOG.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/core-patches.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/upstream-sync.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/build/build.sh
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/operator-guide.md
