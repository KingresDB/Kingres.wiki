# Limitations and Known Issues

This page collects what KingresDB does not do and what it does differently from a single PostgreSQL server. It follows [kingres/docs/guide/limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md) (the authority) and the "Known limitations" of the 0.1.0 section of the [CHANGELOG](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/CHANGELOG.md), with detail from the READMEs of the extensions. Each item is a boundary that the design or a review stated, not an accident. Items marked **Open** are left open by the design. The state is that of the first release, 0.1.0 (being prepared; REST contract 0.34.0).

**These are the limits of the first release, 0.1.0, and of its patch release 0.1.1, the current one (both published on 2026-11-28).** Read this page before you decide what to run on KingresDB. One fault of 0.1.0 is fixed in 0.1.1 and is not a limit of it: a wrong answer of the pushdown of an outer join that has two distributed tables in one arm, not joined on their distribution keys inside the arm. 0.1.0 is affected; the workaround for it is `SET kingres_shard.enable_pushdown = off` (switching off only `enable_pushdown_join` is not enough), and the fix is to replace the package or the image with 0.1.1 on every server and restart. See [[Release Notes]].

## Read first

- Distributed transactions have **no global snapshot** (phase 8, in design and not built). See [[Sharding]].
- **Failover is new in this release.** Test your recovery procedure on your own cluster before you rely on it. See [[High Availability]].
- Anchoring to RFC 3161 authorities and to OpenTimestamps was **tested against local fakes only**. See [[Ledger Anchoring]].
- There is **no automated backup and no point-in-time recovery** set-up. See [[Backup Restore and PITR]].

## Consistency

- **No global snapshot.** A statement that spans shard groups reads each group at its own snapshot. Two-phase commit makes a transaction commit on all nodes or on none, but each node commits at its own moment, so a reader can see a transaction's effects on one group before it sees them on another. In `READ COMMITTED` every scan node of one statement has its own snapshot, so one statement that scans two distributed tables can see the same node in two states. A read that must see one state of several tables should join them on the distribution key (a join of colocated tables is routed to one group). `SERIALIZABLE` is serializable per node only. Atomic visibility of distributed transactions for covered read-only statements is phase 8, in design and not built; it would not be a global snapshot.
- **One ledger chain per shard group**, with the aggregate digest of phase 7 over the chains. There is no multi-node ledger with consensus (also phase 8, in design: witnesses and a BFT notary of checkpoints; not built).
- **The distributed scan is slow for large tables by design: it moves rows.** It is the fallback that answers every statement correctly ([ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md)). Pushdown, partial aggregation, sorted streams and colocated joins are faster paths used when their conditions hold; `EXPLAIN (VERBOSE)` says why a statement was not pushed. See [[Sharding Query Pushdown]].

## Cluster-wide limits

| Limit | Detail | Pointer |
|---|---|---|
| One PostgreSQL major per cluster | A cluster runs one major, and there is no move between majors. The package of one major refuses to install over the data of the other | [[Upgrades]], [[Installing and Packaging]] |
| Two bases | PostgreSQL 18.7 (`kingres-18`) and PostgreSQL 19.0 (`kingres-19`); the same KingresDB code on each | [[Branching and Synchronisation]] |
| Bucket count fixed | The number of buckets is chosen per colocation group when a table is distributed (1 to 4096) and is changed only by `kingres.alter_distributed_table`, which rebuilds the table in one transaction while writers wait. A bucket can be split, and a split cannot be undone | [[Sharding]] |
| Nodes must agree | The same collation settings and the same version of the extension; a node of another PostgreSQL major is refused | [[Cluster Setup]] |
| A session belongs to its server | A client signs in once per server, and a restart ends the session | [[Web Console]] |
| `kingres-cli` | Built on the main branch and shipped with 0.2.0; 0.1.0 and 0.1.1 have none, so use the console and the REST API there. A session belongs to the server that issued it, there is no package for Windows or macOS, and no shell completion yet | [[Command Line Client]], [[REST API Reference]] |

## Sharding

- **Differences from a single node that pushdown makes visible.** A cursor without `SCROLL` over a pushed ordered statement cannot scan backward (`FETCH BACKWARD` fails; declare it `SCROLL`). A pushed statement can fail with the retryable `KS001` while versions or placement change, and the client repeats it. A floating point aggregate can differ in the last digits, and `array_agg` or `string_agg` without `ORDER BY` come in an open order. `SET ROLE` to a role that cannot log in breaks reads that span groups.
- **Not pushed, answered by the scan:** grouping sets, a `FULL JOIN` with a reference table or without the key equality, aggregates without a combine function in a query that is not closed (`json_agg`, `jsonb_agg`, `range_agg`, `xmlagg` and others), `DISTINCT` or `ORDER BY` inside an aggregate, sub-selects, CTEs, views, local tables, tables of two colocation groups, row-level security, row locks.
- **Writes.** `UPDATE ... FROM` and `DELETE ... USING` that read a distributed table and write another table are refused. A write that uses a function that is not built in cannot be shipped. `MERGE` on distributed tables runs in the shapes the extension README lists; every other shape is refused with the condition named (among others a `WITH` clause, a sub-select in an expression, a target with a trigger, a rule or row-level security, a `MERGE` through a view, a volatile value, and a source that is a join).
- **Repartitioned join.** It moves one table. Not built, and answered by the complete scan with the reason in `EXPLAIN (VERBOSE)`: a preserved side of a `LEFT JOIN` that would move, two moved tables, a closed whole-statement fragment above the repartitioned join, and extension objects in its text. `repartition_max_bytes` is capped at 512 MB.
- **Splitting a bucket** is refused for a table without a primary key and for a colocation group with a columnar table, and cannot be undone. A distributed schema that holds a ledger table is pinned and cannot move. A rebalance and a drain plan and move distributed schemas as items of the plan; a pinned schema, or one with a table that a move cannot copy, refuses the drain before a task exists.
- **Bucket moves.** A move waits for long transactions at its switch, and writers of that group's tables wait for a short moment. A move or split does not drop an old copy that objects of its owner depend on (a view, a materialized view, a foreign key, a function on its row type); `check_cluster()` reports `orphan_blocked` until the dependents are dropped and a cleanup pass finishes the move.
- **Settings and nodes.** `search_path` of a remote session is `pg_catalog` for data statements; `session_replication_role` is not carried, and a write while it is `replica` or `local` is refused; `money` values are never shipped to another node. Roles, schemas and user-defined types are not synchronised between nodes. A distributed scan, a fragment for another group and a fanned-out write never run in a parallel worker. Generic plans cannot route a statement restricted by a parameter. A write to a reference table needs every node and fails if a group is down; reads are unaffected.
- **Table lifecycle.** Distribute with related tables copies in the blocking mode only, takes the keys between the tables out for the whole task, and has no retry of a failed task (distribute the tables that are still ordinary, colocated with the first one). The closure goes through ordinary tables only.
- **Sequences** are per node; rows loaded without an identity or serial column from different servers can repeat values.

## High availability

- Failover, planned switchover (also of the map group), a hard failover of the map group while its server is alive, restore of preferred primaries and automatic failover are built into `kingresd`. Failover is new in this release: test your recovery procedure on your own cluster before you rely on it.
- The escrow of the certificate authority key is **off until an administrator switches it on** (the Certificate authority tab of the Security page, or REST). A server that holds a copy can become the authority, so switch it on only when the servers that host standbys of the map group are as trusted as the leader. Without it, after a failover of the map group the new leader raises a critical alert until the operator restores `pki/ca.key` and `pki/revoked.json` from a backup of the old leader.
- A hard failover or a planned switchover of the map group whose candidate then dies cannot be released through REST when the map group has **only one** standby (every REST call answers 503). The way out is the local command `kingresd -release-map-hold -lost <serverId> -accept-data-loss` on the server of the old leader, with `kingresd` stopped; it needs your word that the loss of data is accepted, and the lost server must never be started again with its old data directory. The failover dialog of the map group in the console has a field to declare the candidate lost (`lostServerId`).
- The REST declaration `lostServerId` works only with a second standby of the map group, a session that has a SCRAM password (not one mapped from another login), and an old leader whose cache of the administrators' keys is current, of this cluster and younger than `admin-keys-max-age` (72 hours by default). In every other case use the local command.
- A drain hands the map group over and a rebalance is held back while a standby lags by more than `maxStandbyLagBytes`.
- An old leader of a map group switchover that cannot resolve its hold because every other server is gone does not resume by itself; an operator ends the hold with the abandon call once a standby answers. A planned switchover must not run while servers of two versions run.
- Automatic failover is off by default. Two failures at once, and a failure during a rebalance, are not tested on a cluster. A cluster of one server has no failover. Under heavy machine load a planned switchover of the map group can be given up and rolled back (a lease that lapses, or a clean stop that outlasts its bound of 90 seconds): the old leader is started again and the task ends `switchover_unproven`; repeat the request. In repeated runs of the cluster tests of switchover, PostgreSQL 19 passed 95 of 95 and PostgreSQL 18 passed 93 of 95 on an overloaded test machine. One of the two failures was a task that failed after the promotion while the promoted instance restarted; the steps after the promotion now wait for the catalog and then pause instead of failing. The other was such a give-up, which is not changed. See [[High Availability]].
- A failover cannot restore data that no standby had. The dry run says whether writes may be lost, and a real request must accept that explicitly.
- A server that runs the lease protocol does not start without the program `kingres-watchdog`.

## The control plane and the console

- **Time partitioning and storage conversion.** Time-partition policies work on ordinary tables and on user-partitioned distributed tables. Storage conversion by hand and approximate aggregates are for ordinary tables; any other table that lives on another shard group's instance is answered 404, and a distributed table is refused by a storage conversion. Conversion and policies are open only for tables of superusers unless the cluster setting `analytics.allowNonSuperuserOwners` is on, and a conversion needs `kingres_columnar` loaded by every instance of the cluster.
- **Export and import of a table (CSV)** are off by default (`dataTransfer.enabled`), need TLS and `kingres_admin`, take at most 2 GiB of decompressed CSV in one import (256 MiB for a reference table), and have no batches, no skipping of rows and no `onError`.
- **Export and import of a database** carry no roles, grants, functions, triggers, policies or large objects; a ledger table restarts its chain; the import is refused for a role with a login member that can act as it, and it needs free space for the expanded archive on every server.
- **A database import is limited while it runs.** It fails at its last step, and must be run again, when a primary changed during it (a failover or a planned switchover), and at its start when the primaries are not on their preferred servers. A drain, a rebalance, the addition or the removal of a server and a change of a weight or of `shouldHaveShards` are refused (409 `operation_in_progress`) while an import is unfinished. The last step has one commit point, a mark in the task; before it the import can fail cleanly, after it the import only goes forward and is never undone by the system. A committed import that the task engine gives up is paused with a detail that says what to do; repeating the same import request resumes it, and its cancel ends the task as failed and undoes nothing. A server that is dead for good but still a member ends an uncommitted import after 10 minutes. See the section on database import in the [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/operator-guide.md#13-export-and-import-of-a-database).
- **A failover of the manager leader at every step of a table transfer or of a database import is not tested on a cluster.**
- **Distribute with related tables:** `Table.operation` shows the operations of the extension of the map group's instance on the server that answers; a table operation of another server's instance is not shown (**Open**).
- A server whose start went back to the last good configuration file at a reboot is not shown as such on its page, and `max_parallel_workers` and `max_locks_per_transaction` have no floor in the Configuration page (**Open**).
- The Extensions tab of the Configuration page shows whether each extension is preloaded; the install state of an extension in a database is not shown in the console.
- The SQL editor of the workbench is a plain textarea, the workbench has no read-only mode, and a statement cannot be cancelled after a reload because its id is not kept. See [[Web Console]].
- A session belongs to the server that issued it.

## The ledger

- A check inside the database is relative to a digest that you keep elsewhere. The verifier proves what is in the files you give it and nothing else; it does not prove that a row was not changed later in the table or that no other rows exist. See [[The Verifier]].
- A ledger table cannot be distributed or made a reference table (`create_distributed_table` and `create_reference_table` refuse it with SQLSTATE `KS016`); it cannot be columnar. `TRUNCATE` is rejected on ledger tables; ledger tables must be ordinary permanent tables (no partitioned, inheriting, temporary or unlogged tables), and there is no conversion between append-only and updatable for an existing table.
- A database can be dropped with its ledger by every role that has the privileges of its owner or can `SET ROLE` to it; nothing inside the database prevents that. Publication and anchoring are what makes it visible.
- Anchoring to RFC 3161 authorities and to OpenTimestamps was tested against local fakes only. The scheduled audit of the publication and the check `anchors` of `startLedgerVerification` are not built (the check answers 422 `unsupported_operation`).
- Not in the first release: an external signer command for the ledger, publication mirrors, and the anchor probe from another server.
- After a restore of the system database the aggregate log and the events cannot be re-derived: the operator accepts the loss, and the logs fork against what was published ([[Backup Restore and PITR]]).
- The signing key's passphrase and the private keys must be backed up by you, apart from each other.

## Columnar storage, sketches and time partitioning

- `kingres_columnar`: append-only (no update or delete of rows), B-tree indexes only, no TOAST, serial and parallel scans only, no vectorised execution, logical decoding covers inserts only. `CREATE INDEX CONCURRENTLY` and `REINDEX CONCURRENTLY` on columnar tables are refused. Up to about 8.8 x 10^12 rows per table.
- **`kingres_columnar` WAL id:** resolved. It logs under the resource manager id 255, registered for `KingresColumnar` on the [PostgreSQL wiki list of custom WAL resource managers](https://wiki.postgresql.org/wiki/CustomWALResourceManagers). WAL that a development build wrote under the experimental id 128 is not replayed by the release.
- **The library is preloaded by `kingresd`** (`shared_preload_libraries = 'kingres_shard,kingres_ledger,kingres_columnar,pg_stat_statements'`), but the list takes effect only at a restart of each instance. A library whose file the installation does not have is left out of the list (`kingres_columnar` and `pg_stat_statements` are the optional ones). An instance of a package that was made before this change gets the new list when `kingresd` starts, and runs without the library until it is restarted: a columnar table is then read, but creating one, a write, and every conversion are refused with a message that names `shared_preload_libraries`. Restart standbys of a group before its primary. See [[Installing and Packaging]].
- Columnar tables in `kingres_shard` 0.9: a hash-distributed table can be columnar and bucket moves carry the access method (run `kingres.columnar_compact` afterwards, the move does not compact). The online variants of the table operations and a bucket split are refused for a columnar table, a reference table is always row storage, and columnar tables in a distributed schema are not tested.
- `kingres_sketch` aggregates (distinct count, top-n, percentiles) are approximate by design and can be computed in part by the shard groups. With `kingres_shard.count_distinct_mode = 'approximate'` a `count(DISTINCT x)` over a hash-distributed table is rewritten to an approximate one.
- `kingres_timepart` 0.3 works on ordinary tables and on user-partitioned distributed tables. A `REPEATABLE READ` or `SERIALIZABLE` transaction whose snapshot is older than a conversion and has not read the table yet sees the converted partition empty. Retention and conversion of columnar partitions need `kingres_columnar` 0.2 on every server; a mixed cluster is not checked by `partition.maintain`. See [[Analytics Extensions]].

## Packaging and distribution

- Debian package and container image, amd64, Ubuntu 24.04 only in 0.1.0 and 0.1.1: **neither has an RPM**. From 0.2.0 there is also an RPM per major for the RHEL 9 family, the RHEL 10 family and Fedora 44 and 45, amd64, one file per system. They were built and tested in containers of AlmaLinux 9, AlmaLinux 10.3, Fedora 44 and Fedora 45, not on Rocky Linux or RHEL themselves, not on Fedora 43 or earlier, not RHEL 8, not CentOS Stream, and not with SELinux enforcing: the test kernel has no SELinux, so "no policy module is needed" comes from an analysis of the policy of each system with `sesearch`, not from a run. The extension packages (pgvector, pg_cron, pgaudit) are not built for any RPM target yet. No arm64, no Windows server. No `-dbgsym` package, no `kingres-dev` package, no source RPM.
- The packages and images are not signed, there is no apt or dnf repository, no RPM signature or source RPM, no SBOM, and the images of the releases are on Docker Hub (`kingres/kingres`), not in a registry of the project. The `SHA256SUMS` of 0.1.0 is not signed; since 0.1.1 the checksums (`kingres-SHA256SUMS`) are signed with the release key.
- No Patroni, no etcd and no bundled metrics store (by design: [ADR 0021](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0021-failover-in-kingresd.md), [ADR 0020](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0020-no-bundled-metrics-store.md)).
- No automated backup, no point-in-time recovery archive configuration, and no backup of the certificate authority key.
- The compose cluster is for development; its test does not exercise removing a server, failover, switchover or rebalance.
- No NLS, GSSAPI, LDAP, PAM, JIT or procedural languages other than PL/pgSQL are built in.
- The container image listens on `0.0.0.0:8091` over plain HTTP and accepts setup from other machines, guarded only by the setup token: publish it on `127.0.0.1` or put TLS in front. The database port 5432 also listens on `0.0.0.0` inside the container.

## Outside the code

- KingresDB is derived from PostgreSQL. It is not PostgreSQL and is not endorsed by the PostgreSQL project. The name deliberately avoids the PostgreSQL marks, and a legal review of the name is still open.
- The licence of KingresDB's own code is the GNU Affero General Public License, version 3 only; PostgreSQL's code keeps the PostgreSQL License ([ADR 0024](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md)).
- The custody of the verifier's release signing key is the project owner's decision and is not made yet.

## Sources

- [kingres/docs/guide/limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md)
- [kingres/CHANGELOG.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/CHANGELOG.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md)
- [contrib/kingres_ledger/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_ledger/README.md)
- [contrib/kingres_columnar/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_columnar/README.md)
- [contrib/kingres_timepart/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_timepart/README.md)
- [contrib/kingres_sketch/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_sketch/README.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/web/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/web/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
