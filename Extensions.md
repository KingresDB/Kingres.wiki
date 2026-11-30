# Extensions

**Everything on this page is part of release 0.2.0 (2026-11-30); 0.1.0 and 0.1.1 have none of it.** It is phase 15, the management of third-party PostgreSQL extensions ([ADR 0029](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0029-third-party-extensions-come-from-a-registry-and-are-installed-cluster-wide.md), Accepted 2026-11-23; design [extension-management-phase15.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/extension-management-phase15.md)). It is built in `kingres_shard` 0.10, the REST contract 0.35.0 (14 operations added, 192 in all; additive only) and the system database migration 0046. Two real extensions are bundled in the Debian package, the image and the RPM packages: **pgvector 0.8.7** and **pgaudit** (see "The bundled extensions"). **pg_cron is not part of 0.2.0**: it was built and tested and then withheld, because it cannot be switched on through the control plane yet; it is planned for a later release (0.2.1).

## The idea

The five extensions of KingresDB are always there. Any other extension is **not** installed by hand with `CREATE EXTENSION` on one server: in a cluster, an extension that exists on one server and not on another, or in a version that differs, breaks queries, moves and failover. So an extension must be in the **registry**, and it is created, updated and dropped **on every server in one transaction**, from `psql` and from the console alike.

- **The registry** is compiled into the library of `kingres_shard` and is also generated into `kingresd`, from one file (`kingres/extensions/extensions.yaml`); a test and `check_cluster` compare the two copies. Each entry has a status (supported or refused), a class that says what the extension may do, a version list, the digests of its files, and the features of KingresDB it conflicts with. `SELECT * FROM kingres.supported_extensions` and `kingres.extension_registry` show it.
- **Refusals at `CREATE EXTENSION`.** An extension that is not in the registry is refused with SQLSTATE **`KE001`**; a refused one with **`KE002`** and the reason. This happens in a hook, before any script of the extension has run. The other codes are in "The error codes" below; none is retryable.
- **Cluster-wide `CREATE`, `ALTER` and `DROP EXTENSION`.** Every server is asked first (version and files, the probe); then the change is made on all servers in one transaction. A new server added to the cluster gets the extensions of the cluster, or is refused. `check_cluster` reports differences.
- **Feature locks.** Some extensions conflict with a feature of KingresDB. Switching one on is refused (`KE006`) when the database uses a feature it conflicts with; while it is on, the locked feature is refused (`KE007`), at the entry points of sharding and moves and inside the other KingresDB extensions (below); switching it off is refused while objects depend on it (`KE008`, never cascaded). `database feature-set` and `database extension plan-switch` say what a change would do before it is made.
- **The files come from KingresDB's own packages.** The project's Debian package and image carry the tested extensions, built from pinned upstream releases; `kingresd` installs no files and only verifies them against the digests of the registry (`KE009`). PostGIS is planned as a separate package pinned to the exact KingresDB version.

## The error codes

A refusal carries a SQLSTATE of class `KE`. None of them goes away by repeating the statement; each message names what to change.

| SQLSTATE | Meaning |
|---|---|
| `KE001` | The extension, or that version, is not in the registry |
| `KE002` | The extension is refused (it overlaps a KingresDB component, or conflicts with failover and moves) |
| `KE003` | The servers do not agree on the version, or the library files of an extension differ between servers |
| `KE004` | A requirement of a server is missing: the preload library is not loaded (on the server that runs the statement, and on every other primary before a statement is sent to it), a standby does not preload what its primary does, or the **files of a managed extension are missing on a new node or a standby** (`add_node`, standby registration) |
| `KE005` | A use is refused: a table uses an extension in a way its class does not allow, or the schema of the extension is open to roles that are not superusers (below) |
| `KE006` | Switching on is refused: the database uses a feature the extension locks |
| `KE007` | A KingresDB action is refused because an extension locks its feature in this database |
| `KE008` | Switching off is refused: objects depend on the extension (no cascade) |
| `KE009` | A file of a bundled extension differs from the tested build |

So files that are **missing** on a new node or a standby are `KE004` (a requirement of the server), and files that are **another version or differ** are `KE003`.

## Feature locks in every KingresDB extension

An extension that cannot live next to a KingresDB feature on the same data is admitted under a lock: it can be switched on only when the features it needs free are not in use (`KE006`), and while it is on those features are refused (`KE007`) wherever they start. The locks are honoured **inside the other KingresDB extensions too**, not only at the entry points of sharding and moves: `kingres_timepart` 0.4 (`timepart_set_policy`, `create_time_partitions`, `drop_old_time_partitions`, `timepart_adopt`, `timepart_begin_run`; `ALTER EXTENSION kingres_timepart UPDATE`), `kingres_columnar` (every new columnar relation), `kingres_ledger` (`ledger_enable`), `kingres_sketch` (the functions that start a sketch and `SET kingres_shard.count_distinct_mode = approximate`) and the setting `shippable_extensions` for the pushdown. What exists keeps working (a columnar table, a ledger, a sketch that is read). A server without `kingres_shard` has no lock. The guards read the registry only when a superuser owns it, and take the shared feature lock of `kingres_shard`, so a switch-on cannot race a concurrent use; on a hot standby they take no lock. `kingres.feature_set` shows the state of each feature.

## What a table may use (`KE005`)

`create_distributed_table` and `create_reference_table` refuse with `KE005`, before anything is changed, a table that uses an extension against the rules of its class (the Distribute dialog of the console shows the same rows, and `kingres.table_change_report()` lists them):

- a distribution column of an extension type that the registry does not mark as a distribution key;
- a column type, a default or an index access method of an extension installed on one node only (for example `pg_cron`, `pgaudit`);
- an index through an access method the registry does not list for tables, and any unique index or exclusion constraint through the access method of an extension;
- a table access method other than `heap` and `columnar`;
- the parent of a pg_partman set.

Settings that change what an index scan answers (`hnsw.ef_search` and the like) are listed in the registry as forwarded settings: the value of your session is applied on the remote transaction of every shipped statement. Not looked at: expression indexes, partial-index predicates, CHECK constraints and triggers that call a function of a per-node extension, and the tables of a distributed schema.

**The schema rule.** `CREATE EXTENSION` and `ALTER EXTENSION ... UPDATE` of a listed extension are refused (`KE005`) when the schema the extension has is owned by a role that is not a superuser, the installer or `pg_database_owner`, or grants `CREATE` widely. A database upgraded from PostgreSQL 14 or older has `CREATE` for `PUBLIC` on `public`, and application schemas are often owned by the application role: before the first operation on an extension, a superuser revokes `CREATE` on the schema from `PUBLIC` and gives the schema to a superuser or `pg_database_owner` (the commands are in the operator guide, chapter 15).

## Standbys and new servers

`add_node` of a primary makes every managed extension on the new node first, at the cluster's version, and refuses before anything else changes (`KE004` for missing files, `KE003` for files that differ). Registering a standby checks that it has the control and script files of every managed extension, that the libraries are the same files as those of the server that registers it, and that it preloads the libraries of its primary that belong to KingresDB or that a managed extension needs; other libraries of the primary are the standby's own business, so standbys registered earlier keep working. A standby that cannot be reached is registered with a warning. `check_cluster` reports `extension_library_not_loaded`, `preload_differs`, `hook_order_differs` and `extension_package_differs`.

## The list

- **In the registry now.** `plpgsql` and `pg_stat_statements` (already part of 0.1.0 and 0.1.1), and a safe set of PostgreSQL contrib modules: `pgcrypto`, `uuid-ossp`, `citext`, `hstore`, `pg_trgm`, `btree_gin`, `btree_gist`, `fuzzystrmatch`, `unaccent`, `intarray`, `ltree`, `cube`, `earthdistance`, `isn`, `seg`, `tablefunc`, `bloom`, `lo`, `tsm_system_rows`, `tsm_system_time`, `dict_int`, `amcheck`, `pgstattuple`, `pg_buffercache`, `pg_visibility` and `pg_prewarm`.
- **Refused for good (`KE002`).** An extension that duplicates a function of KingresDB is never added (the no-overlap rule of ADR 0029): **Citus** and `citus_columnar` (sharding), **TimescaleDB** and `pg_partman` (time partitioning), `pg_mooncake` and other table access methods (columnar storage), `pglogical` (it takes the replication slots that moves and failover use). The owner also refused on 2026-11-28 `postgres_fdw` and `dblink` (they reach other servers around the router) and `pg_repack` and `pg_ivm` (they rewrite tables that the ledger and the moves track).
- **Bundled real extensions in 0.2.0:** `vector` (pgvector) and `pgaudit`, below. `pg_cron` is in the registry as **refused for this release only** (`KE002`, "Not part of 0.2.0: it cannot be switched on through the control plane yet; planned for a later release."): it is not a refusal of principle like Citus or TimescaleDB. Others only where they do not conflict with sharding or the ledger; PostGIS and the other candidates of the design are not bundled yet, and PostGIS is planned as a separate package.

## The bundled extensions (pgvector and pgaudit) and pg_cron

The first third-party extensions are **pgvector 0.8.7** (the extension is named `vector`) and **pgaudit** (18.1 on PostgreSQL 18, 19.0 on PostgreSQL 19). They are in the registry and ship in the main Debian package, in the container image and in the RPM packages of the four targets, not in a package of their own. The project builds each one from its pinned upstream release (URL, SHA-256 and git commit are recorded and checked before anything is extracted), against KingresDB, never taken from another distribution; the files are in `/opt/kingres/extensions/<project>/`, with an SBOM and the licence texts, and `kingresd` checks the SHA-256 of their files against the registry before it switches one on. There is no way to add a version at run time. How they are built is in `kingres/docs/dev/building-extensions.md`.

- **vector (pgvector).** A statement that orders by a distance operator on a distributed table is answered by the **complete scan**: the rows of every group are fetched and ordered on the node that was asked, so the answer is exact and the HNSW and IVFFlat indexes of the leaves are not used (the pushdown of pgvector is not built). A statement with a condition on the distribution column goes to one group and may use the index, whose answer can then be approximate. The registry lists the index access methods `hnsw` and `ivfflat` as allowed on distributed and reference tables, and forwards the seven pgvector settings (`hnsw.ef_search`, `hnsw.iterative_scan`, `hnsw.max_scan_tuples`, `hnsw.scan_mem_multiplier`, `ivfflat.probes`, `ivfflat.iterative_scan`, `ivfflat.max_probes`) from your session to the nodes with the statement. A write to a reference table that uses the `vector` type through a literal cast or a function of the extension is refused as not shippable. A bucket move builds the indexes of the leaf again at the destination, and the group that gave the bucket away keeps an orphan table, and so keeps the type in use (`KE008` on drop), until `kingres.cleanup_moved_buckets` has run.
- **pg_cron (withheld from 0.2.0).** pg_cron 1.6.8 was planned for this release and was built, tested and packaged, and was then taken out before the release by the owner's decision of 2026-11-29: the release gate showed on the release image that it cannot be switched on through any supported interface. Its required settings (`cron.use_background_workers`, `cron.max_running_jobs`, `cron.database_name`) are hidden parameters that the configuration API refuses, and the cron database and the grant on the schema `cron` have no supported route. Nothing of it is in the Debian package, the image or the RPM packages. The registry keeps an entry with the status `refused` so that a user finds the reason: `CREATE EXTENSION pg_cron` is refused with `KE002` and that text, also from `psql` and also when an administrator has installed it by hand; it is not in the preload allowlist, and the console shows it as refused. It is planned to return as a supported entry in a later release (0.2.1).
- **pgaudit.** **Per node**: each node writes the audit lines of the statements it runs into its own log. A statement sent to the groups is audited on each node that runs a part of it, but there it is the fragment that the sharding extension sent (application name `kingres_shard`); the user and the text of the client are in the log of the node that received the statement only. The logs together say what ran where, not who asked. `kingresd` refuses to switch it on while `pgaudit.log` is `none`, and the library must be preloaded on every server first (`KE004`).

A bundled extension has one version per major; `ALTER EXTENSION ... UPDATE` of pgvector and pgaudit has nothing to update to until a release raises the version. `bloom` is in the contrib set with its access method, so a table that already has a bloom index can be distributed.

**The build of the bundled extensions on the main branch, in the next release 0.2.1 (not yet released; 0.2.0 does not have it).** The source archives are fetched into a cache before the build and checked again inside it (`KINGRES_EXT_CACHE`, `KINGRES_EXT_FETCH=0`, `--offline`; see [[Building from Source]]), and the dnf packages of every RPM builder are pinned, so that a builder rebuilt on another day is meant to give the same bytes of the extension files as the digests in the registry (see [[Release Process]] for the pins, when they are renewed and what the AlmaLinux vault fallback does not cover). The registry itself changes in one way: a `withheld` entry is refused by the validator when it carries required settings, worker slots, a preload library, versions or files; no entry changes. The REST contract text of `refused` now says that a refused entry either duplicates a component of KingresDB or is withheld from the release (as pg_cron is in 0.2.0); this is description text only.

**The RPM packages carry both extensions.** The registry keeps one set of digests per platform and major (the Debian package and the image are `ubuntu2404-amd64`; each RPM target has its own set), because an extension compiled in the container of an RPM target is another binary.

## The escape hatch

`kingres_shard.allow_unlisted_extensions` is off by default. It is set only in the configuration file of `kingresd` (a restart is needed), every use is audited, and the console shows a red "unsupported configuration" banner. It lets an untested extension that is not bundled past `KE001` (a warning), when an administrator has put its files on every server by hand. It never overrides a refusal (`KE002`) or a lock of the ledger.

## Preload management

An extension that needs a library in `shared_preload_libraries` is handled by the cluster-wide preload list: `kingresd` owns the setting, an extra library must be on an allowlist of the registry, the change is checked on every server, applied with a restart in the safe order (standbys before primaries) and rolled back on failure. The console and the command line show the plan before a restart.

## Where to use it

- **Console:** the Extensions page, the Extensions tab of a database, and a dashboard card; three tasks (install, update, remove), alerts and audit actions.
- **Command line** ([[Command Line Client]]): `extension catalog`, `extension show`, `extension packages`; `database extension list`, `install`, `update`, `remove`, `plan-switch`; `database extension-catalogue`, `database feature-set`; `preload show`, `plan`, `check`, `set`.
- **REST API:** the catalogue and database endpoints and the preload endpoints of contract 0.35.0 ([[Control Plane and REST API]]).

## What is not built

Not built: the **pushdown of pgvector and PostGIS** queries (they are answered by the complete scan); PostGIS and the other candidates of the design as packaged extensions; pg_cron (withheld from 0.2.0, above); the table rules for the tables of a distributed schema; `KE004` for the other servers at `CREATE EXTENSION` of the standbys, which `check_cluster` reports instead; and the closing review of the phase. TimescaleDB under a lock is not planned. See [[Status and Roadmap]] and [[Limitations and Known Issues]].
