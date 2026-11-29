# Extensions

**Everything on this page is on the main branch (`kingres-18`) and is unreleased: it ships with 0.2.0. 0.1.0 and 0.1.1 have none of it.** It is phase 15, the management of third-party PostgreSQL extensions ([ADR 0029](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0029-third-party-extensions-come-from-a-registry-and-are-installed-cluster-wide.md), Accepted 2026-11-23; design [extension-management-phase15.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/extension-management-phase15.md)). It is built in `kingres_shard` 0.10, the REST contract 0.35.0 (14 operations added, 192 in all; additive only) and the system database migration 0046. **No real third-party extension is packaged yet**: the machinery is built and tested with pure SQL fixtures, and `pgvector`, `pg_cron` and `pgaudit` cannot be switched on yet (see "What is not built").

## The idea

The five extensions of KingresDB are always there. Any other extension is **not** installed by hand with `CREATE EXTENSION` on one server: in a cluster, an extension that exists on one server and not on another, or in a version that differs, breaks queries, moves and failover. So an extension must be in the **registry**, and it is created, updated and dropped **on every server in one transaction**, from `psql` and from the console alike.

- **The registry** is compiled into the library of `kingres_shard` and is also generated into `kingresd`, from one file (`kingres/extensions/extensions.yaml`); a test and `check_cluster` compare the two copies. Each entry has a status (supported or refused), a class that says what the extension may do, a version list, the digests of its files, and the features of KingresDB it conflicts with. `SELECT * FROM kingres.supported_extensions` and `kingres.extension_registry` show it.
- **Refusals at `CREATE EXTENSION`.** An extension that is not in the registry is refused with SQLSTATE **`KE001`**; a refused one is refused with **`KE002`** and the reason. This happens in a hook, before any script of the extension has run. Other codes: `KE003` (the servers do not agree on the version or files), `KE004` (a prerequisite is missing: library not preloaded, replication slots, `wal_level`), `KE005` (an object of the extension in a place its class does not allow, for example a distribution column type), `KE006` to `KE008` (feature locks, below), `KE009` (a file differs from the tested build). None is retryable.
- **Cluster-wide `CREATE`, `ALTER` and `DROP EXTENSION`.** Every server is asked first (version and files, the probe); then the change is made on all servers in one transaction. A new server added to the cluster gets the extensions of the cluster, or is refused. `check_cluster` reports differences.
- **Feature locks.** Some extensions conflict with a feature of KingresDB (a lock on sharding, moves, the ledger, time partitioning or columnar storage). Switching an extension on is refused (`KE006`) when the database uses a feature it conflicts with; while it is on, the locked feature is refused (`KE007`); switching it off is refused while objects depend on it (`KE008`, never cascaded). `database feature-set` and `database extension plan-switch` say what a change would do before it is made.
- **The files come from KingresDB's own packages.** The project's packages and images carry the tested extensions; `kingresd` installs no files and only verifies them against the digests of the registry (`KE009`). PostGIS is planned as a separate package pinned to the exact KingresDB version.

## The list

- **In the registry now.** `plpgsql` and `pg_stat_statements` (already part of 0.1.0 and 0.1.1), and a safe set of PostgreSQL contrib modules: `pgcrypto`, `uuid-ossp`, `citext`, `hstore`, `pg_trgm`, `btree_gin`, `btree_gist`, `fuzzystrmatch`, `unaccent`, `intarray`, `ltree`, `cube`, `earthdistance`, `isn`, `seg`, `tablefunc`, `bloom`, `lo`, `tsm_system_rows`, `tsm_system_time`, `dict_int`, `amcheck`, `pgstattuple`, `pg_buffercache`, `pg_visibility` and `pg_prewarm`.
- **Refused for good (`KE002`).** An extension that duplicates a function of KingresDB is never added (the no-overlap rule of ADR 0029): **Citus** and `citus_columnar` (sharding), **TimescaleDB** and `pg_partman` (time partitioning), `pg_mooncake` and other table access methods (columnar storage), `pglogical` (it takes the replication slots that moves and failover use). The owner also refused on 2026-11-28 `postgres_fdw` and `dblink` (they reach other servers around the router) and `pg_repack` and `pg_ivm` (they rewrite tables that the ledger and the moves track).
- **Planned first real extensions:** `pgvector`, `pg_cron` and `pgaudit`; others only where they do not conflict with sharding or the ledger. PostGIS is a separate package.

## The escape hatch

`kingres_shard.allow_unlisted_extensions` is off by default. It is set only in the configuration file of `kingresd` (a restart is needed), every use is audited, and the console shows a red "unsupported configuration" banner. It lets an untested extension that is not bundled past `KE001` (a warning), when an administrator has put its files on every server by hand. It never overrides a refusal (`KE002`) or a lock of the ledger.

## Preload management

An extension that needs a library in `shared_preload_libraries` is handled by the cluster-wide preload list: `kingresd` owns the setting, an extra library must be on an allowlist of the registry, the change is checked on every server, applied with a restart in the safe order (standbys before primaries) and rolled back on failure. The console and the command line show the plan before a restart.

## Where to use it

- **Console:** the Extensions page, the Extensions tab of a database, and a dashboard card; three tasks (install, update, remove), alerts and audit actions.
- **Command line** (also unreleased, [[Command Line Client]]): `extension catalog`, `extension show`, `extension packages`; `database extension list`, `install`, `update`, `remove`, `plan-switch`; `database extension-catalogue`, `database feature-set`; `preload show`, `plan`, `check`, `set`.
- **REST API:** the catalogue and database endpoints and the preload endpoints of contract 0.35.0 ([[Control Plane and REST API]]).

## What is not built (unreleased work in progress)

The table-level rules of the classes (increment 3) and the lock enforcement inside `kingres_timepart`, `kingres_columnar`, `kingres_ledger`, `kingres_sketch` and the pushdown are on branches that are **not merged yet**. Also not built: the standby package check at registration, the `check_cluster` kinds `extension_library_not_loaded` and `preload_differs`, **the packaging of real extensions** (recipes, build, digests, the folder in the packages and the image), the **pushdown of pgvector and PostGIS** queries (they are answered by the complete scan), and the operator guide section and the closing review. TimescaleDB under a lock is not planned. See [[Status and Roadmap]] and [[Limitations and Known Issues]].
