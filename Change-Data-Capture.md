# Change Data Capture

Since release 0.5.0 (2026-12-15; phase 25, REST contract 0.56.0, system database migrations 0061 and 0062) KingresDB can keep a table or a database of **another** database server mirrored into the cluster, and later turn that mirror into a finished migration (a cutover). The sources are PostgreSQL 15 to 19, MySQL 8.0 and 8.4, MariaDB 10.6 to 11.8, SQL Server 2017 to 2022 (not Express), Oracle 19c to 23ai (LogMiner) and Db2 for Linux, Unix and Windows 11.5. Mirrors run only when an administrator creates and starts one; the feature is off until `cdc enable`. This page follows [docs/guide/change-data-capture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/change-data-capture.md) of the tag and the design [cdc-phase25.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/cdc-phase25.md); the decisions are [ADR 0063](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0063-change-data-capture-is-one-release-for-six-sources-with-a-bundled-java-runtime-and-a-cutover-for-every-source.md). For the one-time copy of a PostgreSQL database with a cutover see also the incoming direction of [[Live Transfer]].

All trials ran on a developer machine against one container per engine, not in production. Everything on this page was seen in a trial unless it carries the words "not tried".

## What a mirror is

A mirror copies the selected tables of a source database, first as one consistent snapshot, then by following the source's change log **one source transaction at a time**: a transaction is applied whole or not at all, in the source's commit order. The mirrored tables are **read-only** for every role but the applier (the write guard). A mirror can run for months, or end as a cutover after which the tables are ordinary tables.

A mirror is not a backup, not a global snapshot across tables and not a way to write back to the source. **The product writes nothing to the source**, with two exceptions that the administrator acknowledges: Oracle's flush table (`connector_writes:oracle`) and the Db2 heartbeat row (`connector_writes:db2`). It never changes the source's settings, logging or capture jobs: the preflight prints the statements and the administrator runs them.

## What you install

- **PostgreSQL sources** need nothing more: the mirror reads the source through logical replication, with no Java.
- **MySQL, MariaDB, SQL Server, Oracle and Db2** need the optional package **`kingres-cdc`** on **every server** of the cluster (the leader of a mirror can move to any of them), or the image `kingres/kingres:<version>-pg<N>-cdc`. On the RPM platforms the package is `kingres-pg<N>-cdc`. It carries the runner (Debezium) and **its own Java 21 runtime**; no Java of your own is needed. It needs the main package of the same major and the exact same version, and the main Debian package refuses to stay beside a `kingres-cdc` of another version. Nothing starts by itself: a runner starts when a mirror needs it, under its own system user and a sandbox. See [[Optional Packages and Images]].
- **Since 0.5.3 the server sees the package.** Before 0.5.3 the package shipped no package record, so a Debezium mirror was refused with `package_missing` even where the package was installed. The package now ships `/opt/kingres-cdc/share/packages/kingres-cdc.json`; `GET /cdc/servers` lists per server the package version, the runtime, the drivers, the socket, the runners and the free memory; the test of a source checks the address rule, the package, the driver and the runner socket on every server, then opens a read-only session of the local runner against the source (it needs a live runner and was not exercised against a real source by the unit and handler tests); and a mirror start or a source test inside a container is refused with 422 `not_available_in_container`. Upgrade the package with the main package ([[Upgrades]]).
- **JDBC drivers.** The SQL Server and MariaDB drivers are in the package (MariaDB Connector/J is LGPL-2.1-or-later, shipped as an unmodified, replaceable jar; its licence text is in the package). **The MySQL, Oracle and Db2 drivers are not shipped**; as root on every server run `kingres-cdc-driver add --kind oracle /path/ojdbc11.jar --sha256 <the checksum the vendor published>` (`--kind` is `oracle`, `db2` or `mysql`) and `kingres-cdc-driver list`. The script checks that the file is a ZIP archive, never runs it, copies it into a root-owned directory and records its SHA-256. There is no upload through the console. A mirror that finds a different digest on a server refuses to start there until an administrator confirms (`kingres-cli cdc driver confirm`). Trials used `ojdbc11` 23.5.0 and `jcc` 11.5.9.0; `ojdbc8` against Oracle 19c was not tried.
- **TLS to the source** is verified (`verify-full` or `verify-ca`) with the root certificate stored with the source; with none stored, MariaDB, Oracle and Db2 use the runtime's own trust store, never "trust anything". Oracle uses `tcps`, Db2 `sslConnection`; with `verify-full` the host name you gave must be in the server certificate.
- **Self-managed servers only are tested.** Amazon RDS and Aurora, Azure SQL, Google Cloud SQL and Oracle on RDS are not tested.

## What every source needs

Before a mirror starts the preflight connects with the source user, reads (never writes) the version, settings, privileges, the selected tables with keys and types, and the log retention, and says what the first snapshot will do. A missing prerequisite is a **blocker** with the exact statement to run; a degrading thing is a **warning**.

| Source | Needs (summary) |
|---|---|
| PostgreSQL 15 to 19 | `wal_level = logical`, a role with `REPLICATION` and `SELECT`, free slots. A mirror keeps its slot for months, so the cap `liveTransfer.maxRetainedWalBytes` is the only protection of the source disk. A failover of the source loses the slot and ends the mirror as `position_lost`. |
| MySQL 8.0 and 8.4, MariaDB 10.6 to 11.8 | `log_bin`, `binlog_format = ROW`, `binlog_row_image = FULL`; MySQL also `gtid_mode = ON` (otherwise the acknowledgement `no_gtid`). `SELECT`, `RELOAD`, `SHOW DATABASES`, `REPLICATION SLAVE` and `REPLICATION CLIENT` (MariaDB `BINLOG MONITOR`); add `PROCESS` for the cutover reads. The MySQL driver is supplied by you. |
| SQL Server 2017 to 2022 (2025 not tried; not Express) | SQL Server Agent running, `sys.sp_cdc_enable_db` and `sys.sp_cdc_enable_table` run by you; `db_datareader`, `VIEW DATABASE STATE`; add `VIEW DEFINITION` and `VIEW SERVER STATE` for the cutover reads. The capture job must be running. |
| Oracle 19c to 23ai (LogMiner) | `ARCHIVELOG`, minimal and all-column supplemental logging, the connector's list of privileges. The connector writes one flush table in its own schema (acknowledgement `connector_writes:oracle`). The `ojdbc` jar is supplied by you. Trials ran on 23ai Free (a CDB with a PDB); 19c, 21c, RAC and a non-CDB database were not tried. |
| Db2 LUW 11.5 | The ASN capture program running and each table registered while it runs; archive logging; the `jcc` jar supplied by you; a heartbeat table (below). |

General rules: **every table needs a primary key**, or is mirrored append-only if you say so. A structure change of a mirrored table (a column added, dropped, renamed, retyped, a key changed) **blocks that table** until a re-snapshot (rule C8, `structure_changed`, alert `cdcStructureChanged`); a re-snapshot empties the table first. A log that is gone before the mirror read it ends the mirror loudly as `position_lost` and the alert `cdcRetentionLost`; nothing resumes from a later position by itself. A truncate of a source table pauses the mirror by default (`onTruncate = block`, or `apply`).

Value limits seen in trials: MySQL `FLOAT` is read with six digits by the snapshot (use `DOUBLE`), a zero date is `NULL` silently in MySQL and stops MariaDB's snapshot, a `YEAR` of `0000` differs or stops the snapshot, a NUL character in a string is refused; SQL Server `datetime2(7)` outside the years 1677 to 2262 arrives as `NULL` in the snapshot; Oracle LOB columns are not carried (a table with one is a blocker unless the column is excluded); Db2 refuses a table with a `BOOLEAN` column and does not carry `CLOB`, `BLOB` or `DBCLOB` changes. The guide has the full list per source.

## The Db2 heartbeat table

The Db2 connector ends a transaction only when the next one starts, so on a quiet source the newest transaction (and a first copy of a quiet source) would wait for another change. The administrator of the Db2 source therefore makes a small table with capture on (columns `ID INTEGER` and `TS TIMESTAMP`, one row), registers it with the capture, grants `SELECT, UPDATE` to the runner's user, and names it in the options of the mirror: `heartbeatTable` as `SCHEMA.TABLE` in upper case and `heartbeatTableSeconds` (1 to 300, default 5); `kingres-cli cdc mirror create|update --heartbeat-table ... --heartbeat-seconds ...`, or the field in the console set-up of a Db2 source. The runner then updates the row every few seconds, which needs the acknowledgement `connector_writes:db2`. The preflight refuses a missing table, wrong columns, no capture, no row, a table the runner cannot update, or one of the mirror's own tables, each with the statements to run. The heartbeat table is never mirrored, never counted as a writer by the cutover and never compared. It is **not a proof of the level** (see the cutover). A Db2 mirror without one is allowed and gets the note `heartbeat_not_set`.

## The target tables

- A mirrored table is a **distributed** table or a **reference table**. A reference table is read-only by **privileges only** (no trigger can be made on it): a superuser, a role granted `ALL` and a member of `pg_write_all_data` are not stopped. The keeper raises `cdcReferenceWritable` when such a grant exists. A distributed table has a guard trigger that fires for any other writer.
- Column names of an Oracle or Db2 source are folded like table names: an all upper case source name is lower case on the target, a mixed case name stays, a collision after folding is refused by the preflight (decision P25-18). Under `nameCase = exact` no name is changed.
- A database superuser can still write a mirrored table deliberately: that is detected (the guard audit raises `mirrorGuardBroken` and, with `guardRepair` on, repairs it), not prevented, because KingresDB patches no PostgreSQL core.
- While a mirror is active (every state but draft, preflight, ready, stopped, finished and failed) the control plane refuses the drop, update, clone, snapshots and reopen of its database, the restore of its database or tables, a table operation on a mirrored table (409 `mirror_active`), and a whole-cluster or instance restore unless it names `endMirrors`. A failover is never refused or held up by a mirror.

## Cutover: a mirror becomes a migration

A cutover is offered for every source. You stop the writers at the source; the mirror catches up and **proves** that it has seen the last committed change; a quiet window follows; the target is **compared** with the source (`counts`, `keys` or `checksums`); sequences and identity values are set (with the margin `cdc.cutover.sequenceMargin`); the foreign keys among the mirrored tables are made; and on a second request the guard is removed and the tables become ordinary tables of the role you name. It creates no index, and it cannot finish over a failed comparison. A foreign key violation (a writer that was not stopped) records `writers_active`; cancel and begin again once the writers are stopped.

**Db2 cannot prove a level.** The capture's position moves only with data, so the cutover of a Db2 mirror needs the acknowledgement `level_by_quiet_window` and a comparison of at least `checksums`, after a quiet window of `max(cdc.cutover.quietSeconds, 2 x the capture's commit interval + polling)` (60 seconds or more with the default 30-second commit interval).

Counters that the cutover finds: MySQL and MariaDB `AUTO_INCREMENT` and `SEQUENCE` defaults, SQL Server `IDENTITY` and sequence defaults, Oracle identity columns and `NEXTVAL` defaults, Db2 identity columns and the `BEFORE INSERT` trigger form. A sequence that only application code uses is not found; set it yourself.

## Retention, stops and large transactions

- The product cannot change a source's retention, so for the four non-PostgreSQL kinds it measures, warns (`cdcRetentionRisk` when the headroom is under half of the retention) and stops loudly.
- A source transaction is delivered whole, in frames of at most `cdc.frameMaxBytes` (8 MiB). Above a few megabytes the receiver writes it to a **spool file** in the state directory of `kingresd` (mode 0600, **not encrypted**), counted against `liveTransfer.spoolQuotaBytes` and removed on acknowledgement. A transaction larger than the quota ends the mirror loudly. A row larger than a frame stops it as `row_too_large`.
- A failure that a restart cannot cure ends in a state with a code (`position_lost`, `txn_incomplete`, `unrepresentable_value`, `conversion_failed`, `row_too_large`, `target_data_error`, `target_structure_error`, `plan_error`, `anonymous_transaction`); more than `cdc.runnerMaxRestarts` (default 10) restarts in an hour pauses the mirror as `runner_failing`. Alerts: `cdcRetentionLost`, `cdcRunnerFailing`, `cdcBehind`, `cdcCutoverBlocked`, `cdcPackageMissing`, `cdcStructureChanged`, `cdcReferenceWritable`, `cdcRetentionRisk`, `mirrorGuardBroken`.
- **A restart before the first heartbeat reads the snapshot again.** A mirror that is stopped, or whose server restarts, between the end of the snapshot and the first applied item empties its target tables and copies them again; on a large source do not restart until one heartbeat interval (`heartbeatSeconds`, default 60) has passed after the mirror is streaming.

## Measured figures

From trials with one runner (512 MiB heap) on one developer machine; they are not a guarantee and not a benchmark against any other product: Oracle 12 to 15 thousand changes a second with a lag floor of about 4 to 5.5 seconds; Db2 about 6,000 a second with a lag under 5 seconds only if the capture's commit interval is lowered to 1 second (with the default 30 seconds the tail of a burst arrives up to 38 seconds late); MySQL 31,500 and MariaDB 21,000 a second with a lag of about a second; SQL Server about 8,000 a second with 1.4 seconds at the 99th percentile.

## What is not done

Tables without a key (except append-only); Oracle LOBs; adopting a structure change without a re-snapshot (the poll of the live structure of the design is built for a PostgreSQL source only); managed cloud services (untested); **Kubernetes** (the `-cdc` image is not described for Kubernetes); Oracle 19c, 21c, RAC and a non-CDB database (not tried); a mirror as a backup. A `TRUNCATE` of a Db2 source table is invisible (acknowledge `truncate_not_visible:db2` or switch the comparison on). On SQL Server the snapshot and the stream can overlap (a limit of the connector; the cutover compares with checksums). Two low review findings stay open: the cursors of a first copy are dropped from memory on the first attempt of a group (work repeated after a crash, no row lost), and the unique index of the mirror tables has no database column (only the prepare step stops a second mirror recording the same target table). See [[Limitations and Known Issues]].

## Using it

- Console: the Mirrors pages and the set-up assistant ([[Web Console]]).
- Command line: `kingres-cli cdc settings|enable|disable|set`, `cdc source ...`, `cdc mirror list|show|create|update|delete|preflight|start|pause|resume|stop|resnapshot|repair-guard|resume-after-restore|release|settings get|set`, `cdc table list|retry|exclude|apply-truncate`, `cdc events`, `cdc servers`, `cdc driver confirm`, `cdc cutover plan|run|cancel|show` and `cdc finish` ([[Command Line Client]]). The commands that end or change a mirror ask for a confirmation text, or take `--yes`. A source's password is read from a file, never from an argument.
- REST: the tag `Cdc` of contract 0.56.0, 33 operations ([[REST API Reference]]).
- Operating it: [[Operations]] and [[Runbooks]].

## Sources

- [kingres/docs/guide/change-data-capture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/change-data-capture.md)
- [kingres/docs/guide/mirrors.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/mirrors.md)
- [kingres/docs/design/cdc-phase25.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/cdc-phase25.md)
- [kingres/CHANGELOG.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/CHANGELOG.md)
