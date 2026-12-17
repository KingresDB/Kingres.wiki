# Operations

The entry page for running KingresDB: installing a node, upgrading, backing up, watching, reacting and troubleshooting. The first release, 0.1.0, was published on 2026-11-28 ([[Installing and Packaging]] says where to download it); the current release is 0.5.2 (2026-12-17); everything here describes the packaging and the control plane of the current release, and the checks run on developer machines (there is no CI). The boundaries of the first release are collected in [[Limitations and Known Issues]].

## Map

| Task | Page |
|---|---|
| Install a node from a package or a container image, first run, files and ports | [[Installing and Packaging]] |
| Create a cluster, add servers | [[Cluster Setup]] |
| Run a cluster on Kubernetes (since 0.3.0) | [[Kubernetes]] |
| Warm tables in memory, advise memory, move the WAL of a server (since 0.3.0; off by default) | [[Memory and Warm-up]] |
| Databases, roles, servers | [[Servers Databases and Roles]] |
| Settings of the control plane and of PostgreSQL | [[Configuration]] |
| Move buckets between servers | [[Rebalancing]] |
| Standbys, failover and switchover (new in this release: test your recovery procedure first) | [[High Availability]] |
| Upgrade a package and the extensions | [[Upgrades]] |
| Backup by hand, database export and import, restore, and what they mean for the ledger (and the managed backup and restore of 0.4.0) | [[Backup Restore and PITR]] |
| Alerts, metrics, logs, audit | [[Monitoring and Alerts]] |
| What to do when something breaks | [[Runbooks]] |
| Errors and their causes | [[Troubleshooting]] |
| Ledger keys, anchoring and the publication | [[Ledger Signing and Publication]], [[Ledger Anchoring]] |
| Security design | [[Security Model]] |

## What runs on a node

One package, `kingres`, installs the server of the built major, the clients (prefixed `kingres-`), `kingresd` with the console embedded, `kingres-verify` and the unit `kingres.service`. `kingresd` creates and supervises the PostgreSQL instance, which is an independent process, so a restart of the manager can leave the database running. One unit controls both ([[Installing and Packaging]]).

## Day-to-day

- **Look first at alerts**: the console or `GET /api/v1/alerts`. A cluster that raises `critical` alerts of the kinds in [[Monitoring and Alerts]] needs a [[Runbooks]] step.
- **Restart only the manager**: `systemctl kill --kill-whom=main --signal=SIGTERM kingres`. **Restart everything** (database included): `systemctl restart kingres`.
- **Changing settings**: from the console or the REST API ([[Configuration]]); some PostgreSQL parameters need a restart, which the console marks as pending.
- **Connecting**: `kingres-psql -h 127.0.0.1 -p 5432 -U <administrator> postgres`.
- **Checking the cluster**: `SELECT kingres.check_cluster()` on the map group primary reports inconsistencies; the ledger is checked with `ledger_verify` and the standalone verifier ([[Data Quality and Integrity]]).

## New operations in 0.4.0

- **Backup and restore** ([[Backup Restore and PITR]]): make a repository, check the recovery sheet, switch on, restart every instance once, set schedules, verify a backup now and then, and try a restore on a copy. The archive needs WAL disk: watch `archiveBehind` and `archiveWalDiskLow`, and size the WAL device for `archive.walAllowanceSegments` per instance. The exits that need no control plane run as the service user (`kingres-cli backup archive abandon --local`, `backup summaries off --local`, `backup restore rollback-local`).
- **Clone and snapshots** ([[Clone and Snapshots]]): read the plan, decide the closed time, delete snapshots that are not needed (nothing expires by itself), and watch `snapshotSpaceHigh` and `diskSpaceLow`.
- **Adoption** ([[Adopting a Database]]): `database unmanaged`, `adopt-check`, `adopt`.
- **The credential store** ([[Credential Store]]): the key file (default or `secrets-key-file`), `secret rekey` (restart every instance first), and `secret confirm-rotated` after a server is removed. Keep the recovery sheet of an encrypted repository.
- **Live transfer and atomic visibility** ([[Live Transfer]], [[Atomic Visibility]]): both are off by default; size `pg_wal` before a push; raise an atomic visibility stage one step at a time and know where the kill switch is.
- **Upgrade of a Kubernetes cluster by the operator** ([[Kubernetes]]).

## New operations in 0.5.2

- **Read the Breaking list before you upgrade** ([[Upgrades]]): S3 endpoints in shared address space, `DELETE /databases/{databaseName}` with `confirm`, stricter requests, the headers of `kingres-cli query`, and `--yes` for scripts.
- **An MCP server for AI agents** (`kingres-cli mcp serve`; [[MCP Server]]).
- **A planned switchover** takes about the time its plan quotes, and the old primary can come back without `pg_rewind` ([[High Availability]], [[Runbooks]]).
- **New alert `archiveAwaitingGroup`**, and the false alert "write guard broken" while a server is down is gone ([[Monitoring and Alerts]]).
- **A backup repository that nothing needs can be deleted** (`deleteBackupRepository`; [[Backup Restore and PITR]]).

## New operations in 0.5.1

- **A cluster moved to a new image one server at a time is migrated by `kingresd` itself**; watch the alert `systemMigrationPending` (critical) ([[Monitoring and Alerts]], [[Runbooks]]).
- **While the manager leader is gone** a paused failover of the map group can be answered, repeated with `allowDataLoss` or abandoned on any server ([[Runbooks]], [[High Availability]]).
- **The upgrade of an image cluster** verifies releases by the project key of the image, and the extensions of KingresDB itself are updated from the console ([[Upgrades]]).
- **Known issues of 0.5.1, both fixed in 0.5.2:** a planned switch-over that took much longer than its plan, and a false alert "write guard broken" while a server is down ([[Limitations and Known Issues]]).

## New operations in 0.5.0

- **Change data capture** ([[Change Data Capture]]): off until `kingres-cli cdc enable`. Install `kingres-cdc` (or use the `-cdc` image) on **every** server for a MySQL, MariaDB, SQL Server, Oracle or Db2 source. Add the MySQL, Oracle and Db2 JDBC drivers on every server with `kingres-cdc-driver add --kind <oracle|db2|mysql> <jar> --sha256 <sum>` (as root; `kingres-cdc-driver list` shows them; a mirror refuses to start where the digest differs until `cdc driver confirm`). A mirror is made with `cdc source create` (a password from a file), `cdc mirror create`, `cdc mirror preflight` (it prints the statements you must run at the source) and `cdc mirror start`; `pause`, `resume`, `stop` and `resnapshot` follow, and `cdc cutover plan|run|cancel|show` and `cdc finish` end it. A Db2 mirror needs a heartbeat table (`--heartbeat-table`, `--heartbeat-seconds`).
- **The spool and the runner.** A large source transaction goes to a spool file in the state directory of `kingresd`, counted against `liveTransfer.spoolQuotaBytes`; size that directory and the quota for your largest transaction. The runner restarts by itself with a growing pause and pauses the mirror after `cdc.runnerMaxRestarts` (10) restarts in an hour. `HEAP_MB` in `/etc/kingres/cdc-runner.conf` is between 128 and 1024. Removing the package keeps the drivers you added. A server whose resolver is a loopback address other than `127.0.0.53` cannot resolve a source by name: give the IP address.
- **Incoming live transfer** ([[Live Transfer]]): the same switch as the outgoing push; size `pg_wal` of the source for `liveTransfer.maxRetainedWalBytes`.
- **Optional packages** ([[Optional Packages and Images]]): install them on every server at the exact version of the main package; JIT is off by default.
- **A crashed primary is started again by `kingresd`** ([[High Availability]]); watch `unavailableBuckets`.


## What is not provided

No Patroni, etcd or bundled metrics store (by decision); backup and restore are built in 0.4.0 but off until switched on, and a cluster is restored to a restore point, not to a time of day ([[Backup Restore and PITR]]); no major-version upgrade path and no rollback; no signature on the packages themselves and no apt or dnf repository (the checksums are signed since 0.1.1); `kingres-cli` is part of release 0.2.0 (2026-11-30; [[Command Line Client]]), not in 0.1.0 or 0.1.1. Rotation of the cluster certificate authority is not built. Packages in 0.1.0 and 0.1.1 are `.deb` and a container image (amd64, Ubuntu 24.04); 0.1.0 and 0.1.1 have no RPM, and since 0.2.0 there are RPM packages for the RHEL 9 and 10 families and Fedora ([[Installing and Packaging]]); there is no arm64.

## Sources

- [kingres/docs/guide/operator-guide.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md)
- [kingres/docs/guide/limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/limitations.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/README.md)
- [kingres/docs/adr/0020-no-bundled-metrics-store.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0020-no-bundled-metrics-store.md)
- [kingres/docs/adr/0021-failover-in-kingresd.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0021-failover-in-kingresd.md)
