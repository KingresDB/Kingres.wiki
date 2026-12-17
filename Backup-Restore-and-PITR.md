# Backup Restore and PITR

Since release 0.4.0 (2026-12-12) KingresDB has **managed backup and restore** (phase 22): incremental physical backups with a WAL archive, repositories, schedules, retention, verification, restore points and the restore of a table, a database, an instance or a whole cluster. **It is off in every cluster until an administrator switches it on.** The first release, 0.1.0, shipped none of it; the manual tools of that time (the PostgreSQL tools under a `kingres-` prefix that you run by hand, the restore-point function of `kingres_shard`, the export and import of a database and of a table) stay and are described in the sections below the managed part. The operator steps are in [[Runbooks]] and [[Operations]]; the guide text is section 7 and section 7a of the [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md). A **snapshot** ([[Clone and Snapshots]]) is not a backup, and the credentials of a repository are in the [[Credential Store]].

## Managed backup and restore (0.4.0)

**What it is.** Every instance of every shard group archives its WAL to a repository, and a backup is PostgreSQL's own backup (a full one, then incremental ones that use the WAL summaries) written to the same repository by the helper `kingres-backup`. A **restore point** is a name written into the WAL of every primary at one moment when no distributed transaction is half committed; the backup runs take one before and one after each run. With a repository and a restore point the product can restore a table, a database, the instance of one group, or the whole cluster. There is no third-party backup tool to install. The page Backup of the console and the group `backup` of `kingres-cli` do everything below; the operations are in the tag `Backup` of the contract ([[REST API Reference]]).

**Who may do what.** `kingres_readonly` reads everything. `kingres_ops` runs and verifies backups, takes restore points, probes a repository, checks the key sheet, plans a restore and restores a table or a database (a person who is not `kingres_admin` restores a table only when the role can read it now, and a database only when the role owns the live database). `kingres_admin` expires old backups (it deletes for good), switches the feature on and off, changes settings, repositories, keys and schedules, abandons an archive, restores an instance or a cluster, and resumes, rolls back, takes over and cleans up a restore.

### Switching it on

1. **Make a repository first.** It can be made while the feature is off.
2. **Switch on** (the Backup page, or `kingres-cli backup enable --repository ID --restore-points aroundBackupsOnly --acknowledge-reload`). You must choose the restore points the site wants: only around backup runs, or also one every N minutes (5 at the least). There is no default, because the choice sets the recovery point of the cluster and the number of short pauses a day that a restore point costs. On a server whose WAL is on the shared WAL device the dialog also asks for an exit level or a typed acknowledgement of the risk, and the device must have room for the archive backlog (`archive.walAllowanceSegments` segments for each instance; otherwise 409 `wal_device_too_small`).
3. The task asks every server whether it can take part, probes the repository from every server, writes the archive parameters into the managed settings of every instance and reloads every instance. It restarts nothing.
4. **Restart.** `archive_mode` is read only at a restart, so archiving does not work until each instance has been restarted once. The Overview shows the card "Archiving needs a restart of N instances" and a button (`kingres-cli config restart`); until then the alert `backupRestartPending` is open.

Up to 0.5.1 a repository could not be deleted: the contract had no operation that removed one (`DELETE /backup/repositories/{repositoryId}` answered 405 `method_not_allowed`) and the console offered none. **0.5.2 adds `deleteBackupRepository`** (`kingres_admin`; 409 `repository_in_use` while something still needs the repository): a repository that nothing needs can be deleted. A repository directory inside `<data-dir>/backup` is refused, also through a symbolic link. What it holds is removed by expiring its backups, and the directory or the bucket is removed by the administrator outside the product.

Switching off (`kingres-cli backup disable --confirm disable --acknowledge-chain-break`) stops the archive, cancels the running backup tasks and breaks the chain of every lineage: switching on again needs a new full backup. Nothing in a repository is deleted.

### Repositories, keys and the recovery sheet

A repository is a directory that the administrator mounted on every server (NFS and an attached disk are directories) or an S3-compatible bucket (https only). A repository on the same disk as the instances is no protection against the loss of the disk, and the dialog warns. A repository belongs to one cluster.

- `kingres-cli backup repository create NAME --directory /mnt/backups --encryption shared-key`, and `backup repository create-s3 NAME --endpoint ... --region ... --bucket ... [--prefix p] [--path-style]`. The keys of a bucket are set with `backup repository credentials ID` (a key is read from a file or the environment, never from an argument; the call is write-only and the keys are in the [[Credential Store]], never in a row, a log or an audit entry).
- **Encryption** is chosen when the repository is made. `none` has checksums against accidents but nothing proves the files against anyone who can write to the bucket. `shared-key` (the default) is AES-256-GCM with a key that every server holds, sealed on each server. `public-key` is for an administrator who keeps the private key: no server can read its own repository, so an incremental backup, the listing, the retention and every verification need the private key (see the limits below).
- **The recovery sheet.** For a `shared-key` repository the answer to the creation shows the key once. Print it and keep it outside the cluster: after the loss of the whole cluster it is the only copy. `backup repository check-key ID --key-file FILE` checks the printed sheet; the first check is required before a switch-on, and the alert `keySheetUnchecked` is open until it is made (and again after 90 days by default).
- `backup repository probe ID` proves that every server can use the repository; a repository is `ready` only after a probe from every server passed.
- **Retention.** The default policy is two full backups and fourteen days, six incrementals for each full backup, and WAL as far back as the oldest backup that is kept. `backup expire ID --dry-run` says what would go; retention is chain-aware.

### Schedules, verification

Backups do not run by themselves until a schedule says so (kinds `full`, `incremental`, `restorePoint`, `expire`; a cron expression and a time zone; a missed time runs once; the shortest interval is 15 minutes for a backup and 5 minutes for a restore point). `backup run --kind full|incremental` runs one by hand. By default a run reads from a standby when there is one. A backup is **unverified until someone verifies it**; the product never starts a verification by itself. `backup verify BACKUP --level repository|restore|full` checks the files and checksums, then also restores into a scratch instance and replays the WAL, then also runs `pg_verifybackup`. A restore that was never tried is a hope.

### The four restores

Every restore starts from a **plan** (`backup restore plan ...`), which changes nothing and answers what would happen, how long it takes, the room needed, what is lost and a digest; the restore starts only with that digest, and a stale plan is 409 `plan_stale`. One restore runs at a time.

| Restore | Who | What it does |
|---|---|---|
| A table or a database | `kingres_ops` | Restores into a scratch instance, reads from there and loads into the live cluster under a new name you give; nothing that exists is overwritten. A ledger table comes back as an ordinary table without a chain. |
| An instance | `kingres_admin` | For a group that lost every copy: the newest backup and all WAL are restored beside the old directory and replayed to the end of the archive, the instance is promoted, the standbys are rebuilt and a full backup follows. What was written after the last archived segment is lost. The map group is restored only with the cluster. |
| The whole cluster | `kingres_admin` | Every group goes back to a coordinated restore point together; the cluster is down for the duration the plan gives; everything written after the point is lost; sequences are raised above what was issued; the ledger chains go back to the point and the publisher refuses to sign until the operator accepts the restore. |

The old data directories are always kept beside the new ones until `backup restore cleanup ID`. While a restore holds its marker on every server, failovers and server changes answer 409 `restore_in_progress`. A failed step after the point of no return pauses the restore; then `resume`, `rollback` (only while no restored instance was promoted) or `takeover` (when the executing server is lost). If the system database is down, `kingres-cli backup restore rollback-local` works on each server with no sign-in. See [[Runbooks]].

### Exits that need no control plane, alerts and metrics

An archive that cannot be drained fills `pg_wal` and then stops the instance. Repair the repository; if you cannot, `kingres-cli backup archive abandon --local` drops what the archive could not push and breaks the chain of that instance's lineage, and `kingres-cli backup summaries off --local` switches the WAL summaries off; both run on the server, as the service user, with no sign-in. The alerts are listed in [[Monitoring and Alerts]] (`archiveBehind`, `archiveFailing`, `backupOverdue`, `repositoryFull`, `noVerifiedBackup`, `restoreNeedsAttention`, `restoreRunning` and others); the metrics start with `kingres_backup_`: alert on the age of the newest complete backup and of the newest verified one.

### What 0.5.0 fixed (issues 73 and 74)

- **Issue 73: the configuration restart left out a promoted standby, and a backup could not plan a restore after it.** After a graceful switchover the promoted instance has no standby record and is not instance 1, and the restart that `archive_mode` needs skipped it: only part of the instances restarted, a second restart said "Nothing to restart" while the backup status still said a restart was needed. The restart order is now built from every instance that the servers report (standbys of a group before its primary), and both the restart and the backup status read the same state. PostgreSQL archives the history file of a timeline at the promotion only when archiving is on then, so an instance that was promoted before backup was switched on never sent `00000002.history` and a cluster restore could not be planned (`409 archive_gap`); every backup now puts the history files of the timelines in `pg_wal` that the archive lacks into the archive (the same content is left alone) before it is published. Tested on PG18 with a unit test, an instance test of the backup engine and a cluster test.
- **Issue 74: the archive status of an S3 repository was refused** (500 "an S3 repository needs its endpoint, region and bucket"); `GET /api/v1/backup/archive` (`kingres-cli backup archive status`) now builds the repository as every other call does. No change of the contract.


### What 0.4.1 fixed (issues 68 to 72)

Release 0.4.1 (2026-12-13) changes these parts of backup and restore; the settings and the four restores above are as in 0.4.0.

- **A single server reaches its own node (issue 68).** Restore points, the deadlock detector and the recovery of prepared transactions failed every two seconds on a cluster of one server (`no pg_hba.conf entry` / `no password supplied`) because only adding a second server wrote the rule for the server's own certificate and the cluster certificate settings. The setup of the cluster and the start of a server that 0.4.0 set up now write them, so restore points work on a single server. The rule is limited to the service role `kingresd`.
- **A backup run without a restore point says so (issue 69).** The restore-point step of a run that took no restore point ends as skipped, with the error, and the task of the run ends with a warning that the run cannot be the base of a cluster restore. The run is still usable for a group restore.
- **The plan refuses what the start refuses (issue 70).** An instance restore of the map group, a new name that is taken and a restore that is already under way are refused when the plan is asked for, with the same code as the start.
- **The target time is read as RFC 3339 (issue 71).** Give a target time with a zone: `2026-12-12T14:08:27Z`, `...+00:00` and an offset such as `+03:30` are all read, fractions of a second too (and, since 0.4.1, the forms `+03` and `+0330`). The time is converted once, before the plan digest, to UTC in the form `YYYY-MM-DD HH:MM:SS[.ffffff]+00:00`, which is also what is written to `recovery_target_time`, so two spellings of one instant give one plan and one digest. A time that cannot be read, or has no zone, is refused when the plan is asked for (400 `validation_failed` on `target.time`). A plan made on 0.4.0 with a time that is not in that form has to be asked for again after the upgrade (`plan_stale`; [[Upgrades]]).
- **`archive.timeoutSeconds` reaches every instance, and the plan knows the end of the archive (issue 72).** A change of `archive.timeoutSeconds` (`archive_timeout`, 300 s by default) is applied to every instance on every server by a reload. The plan of a restore to a time refuses a target later than the newest archived WAL of a group (422 `target_not_allowed`) and, for an earlier time, notes the end of the archive; a target up to 5 seconds after the newest archived segment is still planned (clock skew, a segment not listed yet). The answer says that the WAL after the newest segment is not archived yet, that a segment is archived when it is full or after `archive.timeoutSeconds`, and that `SELECT pg_switch_wal()` on the primary of the group brings it forward.

**What is still limited.** The full restore of a cluster of one server is a restore to a restore point: a cluster restore to `latest` or to a time stays refused (`target_not_allowed`), because the groups must come back at one coordinated point. Keep a schedule of kind `restorePoint` (the shortest interval is 5 minutes; 15 minutes is a reasonable choice) next to the backup schedules; the run of a backup takes one before and one after it. On a quiet server the newest commits may still be in WAL that was not archived yet; a target time inside that window can end with "the scratch instance ended before it reached its target": take it earlier, or lower `archive.timeoutSeconds`. Compression is `gzip` by default; `zstd` and `lz4` are refused in this release. After a restore of the system database, restart `kingresd` on every server so that the access rules of the outgoing live transfers are applied again ([[Live Transfer]]).

### Limits and what was tested

The state is that of [[Limitations and Known Issues]]: off until switched on and one restart needed; PostgreSQL's own incremental engine, so a backup is restored by the major that made it; a directory or an S3-compatible bucket only; the S3 client tested against a fake store, not AWS, MinIO, Ceph, Wasabi or Backblaze; the multi-server behaviour tested on one server with fakes for the others, and no cluster, Docker or kind run of the phase for this release; a public-key repository cannot be expired, verified or restored; the report of a cluster or instance restore has no ledger part (check with `kingres-cli ledger verify DB`); a restore of a cluster is not available in a container; the upgrade by an image run excludes backup and restore tasks (exclusion rules). **A logical dump does not carry the ledger chain** (issue 67), and a base backup with an archive command of your own is not the backup of a cluster; use the managed backup. Settings: `kingres-cli backup settings show|set`.

## Manual backup (as in 0.1.0; still valid)

The sections below describe what can be done by hand, with or without the managed backup. They were written for 0.1.0 and still hold.

**Planned:** phase 22 of the roadmap plans backups made by the product with PostgreSQL native incremental backup, decided on 2026-11-30 (incremental physical backups, a WAL archive, repositories on S3-compatible storage and directories, a cluster restored to a coordinated restore point, one database or one table restored through a scratch restore), and phase 23 plans clones and snapshots. Neither is built; this page describes what can be done today. See [[Status and Roadmap]].

## What must be backed up

| Item | Where | Notes |
|---|---|---|
| Every shard group's data | each primary's instance directory under `/var/lib/kingres` | A group is the unit of a physical backup; there is no cluster-wide backup command. |
| The system database | `kingres_system` (schema `kingres_cp`) on the map group | Cluster state. It is also inside the map group's physical backup. |
| The whole node state | `/var/lib/kingres` | Stop the service for a cold copy. It includes the CA key and the service credentials, so treat the copy as a secret. |
| Ledger key files and the passphrase | `<ledger-keys-dir>` (default `<data-dir>/ledger/keys`) | Back up the directory and the passphrase file **separately and off the cluster**, whenever a key is created or rotated or an anchor credential changes. `getLedgerSigning` reports `backupAdvised` until the operator says a backup was made. |
| The record of what was published | `<ledger-keys-dir>/published.json` | Mode 0600, no secrets. See "Restoring the system database" below. |
| The CA key and revocation list | `<data-dir>/pki/ca.key` and `revoked.json` on the server that holds the CA | Back them up off the cluster. The escrow of the key to the servers that host standbys of the map group is off until an administrator switches it on. Without a current copy, after a failover of the map group the new leader raises `certificateAuthorityUnavailable` until you restore `pki/ca.key` and `pki/revoked.json` from the old leader's backup. |
| The key of the data transfer | `<data-dir>/transfer.key` (`transfer-key-file`) | It seals the staged files of the CSV transfer and of database export; it is part of file-level backups of the data directory. |
| The ledger digests held by auditors | outside the cluster | These are the root of trust; a backup of the database does not replace them. |

## Logical backup

- `kingres-pg_dump`, `kingres-pg_dumpall` and `kingres-pg_restore` are installed with the package. A dump of a node holds that node's bucket partitions and the reference tables in full, and `CREATE EXTENSION IF NOT EXISTS kingres_shard`; it holds nothing of the cluster catalog and nothing of `kingres.cluster_secret`. It also holds the tables `kingres.orphan_*` that finished moves left (leave them out with `-T 'kingres.orphan_*'`).
- Restoring a dump of one node. `t/059_restore_node.pl` runs these cases: (1) a dump restored into an empty database elsewhere gives plain tables, nothing belongs to a cluster; (2) a node that lost its database is put back by creating an empty database with the same name on the server at the node's old address, restoring the dump, then running `SELECT kingres.sync_catalog()` on the map group primary, which gives the node the catalog, the secret and its node id; the restored data is as old as the dump; (3) partitions of a node still in the cluster can be repaired from a dump with `kingres_shard.enable_routing = off` in the restoring session, dumping only the partitions (`pg_dump --data-only --disable-triggers -t 'public.d_b*'`) and emptying the damaged ones first; (4) **not supported:** `add_node()` of a node that already holds the tables of the cluster. A dump of a node that took part in a bucket move after the dump was made no longer fits the cluster.
- `kingres_timepart` policies and history are carried by `pg_dump` (the tables are extension configuration). The restore needs a superuser, and the policies come back with stale OIDs; the next run re-identifies tables by name (`timepart_adopt`).
- `kingres_columnar`: `pg_dump` writes `CREATE TABLE ... USING columnar` and the rows as `COPY`; the options of a table live in its metapage, so a restored table takes the settings of the restoring session.
- `kingres_ledger`: **`pg_dump` does not dump the ledger tables.** A restored database has a new, empty ledger with a **new chain identity**, does not verify as the old one, and inserts into a restored ledger table fail (the entry refers to a table id that is not registered). Use physical backups, standbys or `pg_upgrade`.

## Export and import of a database (and of a table)

The product has its own export and import, built in phases 14a to 14c ([operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md), sections 12 and 13). They are off by default (cluster setting `dataTransfer.enabled`), need TLS and `kingres_admin`, and are a way to copy a database, not a scheduled backup:

- `POST /api/v1/databases/{db}/export` writes one zip archive (structure, a catalog of what KingresDB adds, one CSV entry per table, a manifest with SHA-256 sums), staged and sealed on the manager leader (`transfer-dir`) for a limited time. The archive is checked (`validateDatabaseArchive`) and imported (`POST /api/v1/database-imports`) as a **new** database, in this cluster or another.
- It carries no roles, grants, functions, triggers, policies or large objects. Plan to make them again by hand.
- A ledger table is carried as data and **restarts its chain**: the import needs `acknowledgeLedgerRestart: true`, and the old blocks, digests, proofs and anchors do not verify against the new database. Keep the exported database and its digests if you must prove the earlier history.
- Time-partition policies come back switched off.
- The import needs free space for the expanded archive on every server, fails at its last step when a primary changed during it (do not switch over or drain during an import), and is read as hostile input (only what `pg_dump` writes is accepted).
- Export and import of one table as CSV have no global snapshot (the file of a table spread over several groups is per group), take at most 2 GiB of decompressed CSV in one import and have no batches.

There is no global snapshot in these exports either; see [[Limitations and Known Issues]].

## Physical backup and standbys

`kingres-pg_basebackup -h 127.0.0.1 -U <role with REPLICATION> -D DIR -X stream` takes a physical copy (a replication rule in the network access page is needed). `kingresd` itself uses `pg_basebackup -X stream` over a certificate-authenticated connection to create and rebuild standbys. `pg_basebackup`, incremental backup, archive recovery and `pg_rewind` work with the columnar library preloaded. A base backup taken while writers hold reservations of row numbers restores to a clean state.

## Coordinated restore points

`kingres.create_restore_point(name)` (map group primary, superuser) raises a barrier on every primary, waits until no distributed transaction is between its first `PREPARE TRANSACTION` and the end of its second phase, calls `pg_create_restore_point(name)` on every primary, and lowers the barrier. Restoring **every server to that name** (`recovery_target_name = name`) gives a state in which no distributed transaction is half committed (tested with three servers restored under a multi-node write load).

What it does not give:

- **Standbys.** Only primaries get a restore point; a standby is rebuilt from the restored primary.
- **A bucket move in progress.** A restore brings the move back as it was; `resume_bucket_moves()` (the recovery worker does) undoes or finishes it.
- **Sequences.** Values handed out after that point are handed out again.
- **Time.** The restore points of the nodes are made at slightly different moments; single-node statements that commit between the first and the last are in one node's restored state and not another's.
- A node with `wal_level = minimal` refuses.
- Transactions whose second phase failed or was deferred are in the restored state and are resolved by `kingres.recover_prepared_transactions()` after the restore.

**After the restore:** a restored map primary ends on a new timeline, which the catalog reads as "promoted without it". Run `SELECT kingres.promote_node(<the map primary's node id>)` on the map primary (it needs the majority of the other groups, which are restored too; repeat until the answer is `already`).

With the manual tools, PITR itself is PostgreSQL's: KingresDB gives the coordinated name, not the WAL archive. Since 0.4.0 the managed backup keeps the WAL archive and restores to a restore point, the end of the archive or (for a table or database in a cluster of one shard group) a time; see [Managed backup and restore (0.4.0)](#managed-backup-and-restore-040) above. Archive settings (`archive_command` and `restore_command`) are refused by name in the configuration page of the console because PostgreSQL 18 shows them to every database user.

## What a restore means for the ledger

The ledger cannot prevent a restore and does not try. Restoring a database to an earlier state, or losing the last blocks at an asynchronous failover, gives a chain **shorter than what was already published and anchored** and, once it accepts new transactions, a different history from that height on: **a fork** of the same `chain_id`.

```mermaid
flowchart TD
  r["Restore or loss at failover"] --> s["Chain is shorter than published"]
  s --> d["Publisher stops the log: diverged, alert ledgerChainDiverged"]
  d --> a["Operator acknowledges with a reason"]
  a --> e["Task ledger.epoch.start: epoch-closed event, old log closed, new log epoch+1 from block 0"]
  e --> v["Verifier: new epoch verifies alone; comparing with old epoch fails and says why"]
```

- Detection: the publisher finds the head below the published size or a different hash at a published height, stops the log, flags its aggregate member `diverged` and raises the critical alert `ledgerChainDiverged`. The database keeps working; nothing is published for that chain until it is acknowledged.
- Procedure (console "Acknowledge divergence", REST `acknowledgeLedgerDivergence`): the operator states a reason and types the database name; the task `ledger.epoch.start` publishes the signed event `epoch-closed`, freezes the old log (its tiles stay served for ever), starts epoch e+1 from block 0 of the current chain and clears the alert. Transactions above the common height exist only in the published tiles, anchors and mirrors.
- An auditor who holds an anchored head of the old history learns that the history was cut. `kingres-verify` has `--accept-epoch-closed <seq>` to turn that failure into a printed finding for the new epoch alone; it never hides the finding.
- A physical clone shares the `chain_id` until the two diverge; publishing under another `originPrefix` makes the logs distinguishable.

### Restoring the system database

- The tiles, checkpoints and anchor records are derived from the chains and from keys the host still has. A restore of `kingres_cp` from an older backup once made the publisher sign a second root for a published size; since the fix, every holder of the key files keeps `published.json` with the highest size and root of every log, and a round compares the database with it. A database that holds less than was published signs nothing and raises the critical alert `ledgerSignerUnavailable` with subject `published-state`; it clears itself when the database holds what was published.
- Not covered: a restore when every copy of the record is lost or older than the publication, and a restore of both the database and the record to the same older point. Only a mirror or an auditor holding a later checkpoint shows the fork.
- **After a restore of the system database, an operator accepts the loss** (ADR 0025, status Accepted). First restart every `kingresd` of the cluster: the manager leader raises the term of the ledger when it takes over, and writes of the ledger key set from the old term fail until it has. The critical alert `ledgerSignerUnavailable` (subject `published-state`) then says what was published, what the database holds, and a confirmation of sixteen hexadecimal digits. Check that the database really was restored and that no newer backup exists. On the host of the manager leader write the confirmation, and on a second line a reason of up to 200 printable ASCII characters, into `<ledger-keys-dir>/accept-restore`. The leader makes its record what the database holds, one generation higher, keeps the old record as `published.json.before-restore-<generation>`, removes the file and publishes the signed event `restore-acknowledged` before it signs anything else. The logs fork against a mirror that holds the old checkpoints, and the event is the public statement of that. There is no REST operation for this; it needs access to the host of the leader. See [[Ledger Signing and Publication]].
- Loss of every signing key file: the chain and published history are not harmed; no further checkpoint can be signed. The console offers "Replace lost key", which marks the key ring `discontinuity: true`, and every auditor must replace the trust file with one obtained out of band.
- A restored host puts the key directory back from backup before `kingresd` starts; a `kingresd` that finds no key for an `active` key row raises `ledgerSignerUnavailable` and signs nothing.

## Not designed or not built

- Backup scheduling, a backup catalog and WAL archiving through the console are built in 0.4.0 (above); they did not exist in 0.1.0 to 0.3.1. The parameters `archive_mode` and `archive_command` are still refused by the configuration page: the managed backup sets them itself.
- A time-of-day point-in-time recovery of the whole cluster: a cluster is restored to a restore point only (there is no global snapshot, so a time of day is not a consistent target across shard groups). Azure, Google Cloud and SFTP repositories, and a key manager.
- A backup of the certificate authority key by the product (the escrow to standbys of the map group is optional and is not a backup; keep your own copy).
- Restoring a ledger from a logical dump (there is no supported way to load a ledger with `COPY`).

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/limitations.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md (sections 7 and 7a)
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/backup-restore-phase22.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/contrib/kingres_shard/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/contrib/kingres_ledger/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/contrib/kingres_timepart/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/contrib/kingres_columnar/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/ledger-phase7.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/verifier/README.md
