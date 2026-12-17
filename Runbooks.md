# Runbooks

Procedures for the situations an operator meets. Every step comes from the operator guide, the README of the control plane or the REST contract, and uses operations that exist in the contract (`kingres/api/openapi.yaml`, 0.37.0 in releases 0.2.2 and 0.2.3, 0.41.0 in 0.3.0, 0.42.0 in 0.3.1, 0.53.0 in 0.4.0) and pages of the console. **Where the sources document no procedure, the runbook says so and does not fill the gap.** Failover is new in the first release, 0.1.0 (2026-11-28): test your recovery procedure on your own cluster before you rely on it ([[High Availability]]). Alerts named here are described in [[Monitoring and Alerts]]; error texts in [[Troubleshooting]].

All REST calls need a signed-in session with the role named in the contract; changing operations are audited ([[REST API Reference]]). The console pages named below are the ones of the console router: Dashboard, Servers, Server, Databases, Database, Table, Shards, Replication, Rebalance, Security, Ledger, Workbench, Tasks, Alerts, Logs, Settings, Configuration and This server ([[Web Console]]).

## A server is lost

State: built ([[High Availability]]); test it on your own cluster first. The console has it on the Servers page (fail a server over) and the Replication page.

1. The manager leader raises `serverSuspect` after `suspect-timeout` (default 5s) without heartbeats, then `serverDown` after `failure-timeout` (default 10s). The leader is the server that runs the primary of the map group; if that server is the lost one, see the map group case below.
2. Decide whether the server is lost or only unreachable. Nothing in the sources says how long to wait; automatic failover (off by default) waits for `max(timeoutSeconds, 3 x failure-timeout)`, a strict majority of servers reporting it not live, and no failover in the last 5 minutes.
3. Look at the plan without changing anything: `POST /api/v1/servers/{serverId}/failover` with `mode: hard` and `dryRun: true` answers 200 with the plan.
4. Fail over for real with `mode: hard`. A request that could lose asynchronously replicated writes is refused with 409 `failover_needs_decision` (and the alert of that name) until the request says `allowDataLoss`. That is a decision of the operator, not a retry. One group at a time, the map group last; one failover at a time in the whole cluster. Servers that run different versions of `kingresd` (alert `versionMismatch`) refuse it with `version_mismatch`; finish the upgrade first ([[Upgrades]]).
5. Follow the task (`GET /api/v1/tasks/{taskId}`, `GET /api/v1/failover`) and read the report (`GET /api/v1/failover/reports`). Check the alerts `failoverDataLoss`, `splitPromotion`, `oldPrimaryRunning`.
6. When the server returns, its old primary is made a standby of the new primary by itself: `pg_rewind`, or a new base backup when the WAL it needs is gone; only a directory proved to be a former primary is touched. Watch `oldPrimaryNotRebuilt` (after ten minutes or half of `standby-replace-after`, default 30m).
7. If the server never returns, after `standby-replace-after` its standby records are marked for removal and replacements are made on other servers (a dead server gets no new standby). Removing the server itself (`removeServer`) is refused for a `dead` server (422 `node_state_invalid`: fail it over first), for the last server, for a server that holds an instance of the map group and for a server that still owns buckets (409 `server_owns_buckets`). The sources do not describe removing a lost server that still appears in the bucket map; check `GET /api/v1/replication/topology` after the failover. A server that owns buckets cannot be removed (rebalance first, or drain it: `POST /api/v1/servers/{serverId}/drain`). Right after a rebalance emptied the server, `removeServer` forces the cleanup of the moves of its groups that are still in the cleaning phase and waits for about two minutes while one of them is still cleaning (the task says what it waits for); it no longer fails with SQLSTATE 55006 when another cleanup holds a move at that moment. If it still fails, repeat the request.
8. To give groups back to their home servers once the failed server returned: `POST /api/v1/replication/restore-preferred-primaries` (also with `dryRun`).

**The map group.** A failover of the server that runs the primary of the map group is started in mode `hard` and run by a standby of group 0 from a journal that survives a restart of `kingresd`. If the escrow of the certificate authority key was switched on beforehand (the Certificate authority tab of the Security page; it is off until an administrator switches it on), the new leader opens its own copy and goes on. Without it the new leader holds no key of the certificate authority and raises `certificateAuthorityUnavailable` until the operator restores `pki/ca.key` and `pki/revoked.json` of the old leader from its backup into the `pki` directory of the new leader and restarts `kingresd`, so a backup of the key must exist. Until then no certificate can be issued, renewed or revoked, `addServer`, `joinCluster`, `removeServer` and `leaveCluster` answer 503 `certificate_authority_unavailable`, and the cluster keeps running on its certificates until they expire.

**The map group while its server is alive.** `mode: hard` for the server that runs the primary of the map group also works while that server answers (a failing disk, a postmaster that hangs): the leader judges the loss, fences its own primary and hands the lease to a standby's server. Ask for `dryRun` first. Accepting a loss of data (`allowDataLoss`) in this request needs `kingres_admin`.

**The candidate of the map group dies.** If the standby that was handed the map group dies, the bootstrap cannot finish and the old leader stays held back. Declare it lost: `POST /api/v1/failover/map/abandon` (`kingres_admin`) with `reason` and `lostServerId` (the failover dialog of the map group in the console has a field for it). The lost server must have been silent for the failure timeout, and the old leader must hold a current cache of the administrators' keys (younger than `admin-keys-max-age`, 72 hours by default). With only one standby of the map group every REST call answers 503 and the declaration cannot work; the way out is the local command on the server of the old leader, with `kingresd` stopped: `kingresd -release-map-hold -lost <serverId> -accept-data-loss` (plus the settings of the server, at least `-data-dir` and `-server-host`). It is your word that what the lost server may have promoted is given up and that it never starts again with its old data directory; remove it from the cluster afterwards. The operator guide (section 6) has the details. If the abandon answers 503 with `Retry-After`, a promotion, a create, a remove or a rebuild of a standby is running on the server that holds the bootstrap (the abandon waits at most 25 seconds for it); wait for the time in `Retry-After` and repeat the call. The same 503 comes back when you call another server and it forwarded the call. When the bootstrap that you gave up was asking for the fence or holder lease, it lets the lease go, so the old leader wins it again and a drain that waited for it goes on.

## A planned switchover

State: built ([[High Availability]]).

1. `POST /api/v1/servers/{serverId}/failover` with `mode: graceful`, first with `dryRun: true`. For the server that runs the primary of the map group it is a planned switchover too, with the map group last; read the task from the new leader. Do not run a planned switchover, and do not restore preferred primaries, while servers of two versions run ([[Upgrades]]).
2. For each group the task pauses the writes, lets distributed transactions end, stops the old primary cleanly, proves that the standby replayed everything, then promotes it. The pause of writes is not kept across a restart of `kingresd`. **From 0.5.2** the plan quotes the measured time (about 18 s in all and 15 s of stopped writes for one sharded database, two seconds more for every further database), and the old primary comes back as a standby by a plain start, without `pg_rewind`, when the proof of its shutdown checkpoint holds; `oldPrimary.method` in the report is then `clean`.
3. A failure before the promotion rolls back (the old primary takes the writes again) and the task ends `failed` with `standby_behind`, `switchover_unproven`, `cannot_quiesce` or `prepared_transactions_pending`. Read the code, fix the cause (a lagging standby, open prepared transactions), start again. The task can be cancelled (`POST /api/v1/tasks/{taskId}/cancel`) until the promotion begins.
4. If a switchover task fails, check the old primary (is it writable, did the writes resume) before you continue. A stop that takes longer than the call allows (90 seconds) is rolled back and the task ends `switchover_unproven`; this is more likely under heavy machine load, so repeat the request when the load is lower. A task that is paused after the promotion with the critical alert `failoverBlocked` and a message that a step "cannot read" a catalog is waiting for an instance that was starting or stopping: check that the instance named runs, then repeat the request to run the step again. If the map group is stuck, `POST /api/v1/failover/map/abandon` gives up the bootstrap (for a planned switchover the old leader rolls back).

## A disk is full or filling

The monitor raises `diskSpaceLow` at 90% (warning) and 95% (critical) of the data disk. **The sources document no procedure for a full disk**; the contract reserves a problem code `insufficient_disk` for a later increment, and the README of the control plane says the free-disk check of a rebalance is not verified on real servers. What the sources do say:

- A standby whose replication slot holds more WAL than the warning limit raises `replicationLagHigh`; the slot is dropped at the retention limit and the standby is then rebuilt.
- The instance log is under `/var/lib/kingres/instances/1/pgdata/log/` in a package install and is rotated by weekday.
- The audit log rotates at 64 MiB and its segments are never deleted.
- A rebalance can plan by disk size (`byDiskSize`) and a server can be emptied with a drain (`POST /api/v1/servers/{serverId}/drain`, preview with `.../drain-preview`), then removed ([[Rebalancing]]). The contract names the code `insufficient_disk` for a bucket move or split and for an export or import that does not find room.
- A drain handing over the map group, an import and an export need free space on every server; the import compares the expanded archive with the free space of every server before it starts.

Anything beyond that (adding a disk, moving data) is ordinary PostgreSQL administration that this documentation does not cover.

## A rebalance stops or fails

State: built ([[Rebalancing]]). A run makes one move at a time. The Rebalance page of the console shows it.

1. `POST /api/v1/rebalance/stop` stops it: the move in flight is cancelled (undone before the switch; a move that is switching is waited for), the run is recorded `stopped` and the task is `paused`. `POST /api/v1/rebalance` (`startRebalance`) goes on with the same task. A stopped rebalance does not block `updateServer` and `removeServer`.
2. A failed move is retried after 30 s times its failures, up to three tries; a bucket given up ends the run `failed`, the report is written first and the alert `taskFailed` carries the task. Read the report (`GET /api/v1/rebalance/reports/{reportId}`).
3. Moves skipped because a lease was lost, a required synchronous standby was not in sync or the target disk was low are in the report and are not failures.
4. A rebalance cannot run while a `server.add`, `server.remove`, `server.leave` or `server.failover` task is unfinished, and the reverse; a start is then refused with 409. It is also refused while a database import is unfinished, while servers run different versions (`version_mismatch`), and (without `force: true`) while a standby lags by more than `maxStandbyLagBytes` (`group_degraded`). A failed automatic run raises `rebalanceFailed` and suspends the automatic mode until an operator starts a rebalance.
5. After a restart of `kingresd` or a change of leader the new leader takes the task over and settles a move left `running` through the extension (`resume_bucket_moves()`). The cancel of a task (`cancelTask`) stops a rebalance like a stop and records the run `cancelled` without a `taskFailed` alert.
6. An instance created before `wal_level = logical` was written needs a restart; the check says so.

## A certificate expires or a renewal fails

State: built; the CA itself is not rotated.

1. The renewal job of each server renews its certificate when less than `certificate-renew-fraction` (default 0.3333) of its lifetime is left. After three failures in a row `certificateRenewalFailed` is raised.
2. To renew by hand: `renewServerCertificates` (`POST /api/v1/servers/{serverId}/certificates/renewals`, role `kingres_admin`, task `certificate.renew`). It is the way for a server whose own job cannot (an expired certificate cannot call the leader; the leader can still call it). It is 409 `certificate_revoked` for a revoked server.
3. If the alert is `certificateAuthorityUnavailable` or the renewals answer 503 `certificate_authority_unavailable`, the leader does not hold `pki/ca.key`: restore it as in the map group case above.
4. The certificate of the cluster CA itself is not rotated. `certificateExpiring` with the aspect `ca` warns one year before the end and is critical 30 days before. **The sources document no procedure for replacing the CA.**
5. The public certificate of the panel (`tls-cert-file`) is the operator's own and is not touched by the renewal job.

To lock a server out: `revokeServerCertificates` (`.../certificates/revocations`, task `certificate.revoke`). The internal API of every server and the PostgreSQL instances then refuse it; open connections run until they end. It never gets a new certificate. A server that owns no bucket is removed with `removeServer` and added again with a new setup token. Revoking a server that owns data is a one-way door in that version. The certificates of the leader cannot be revoked.

## Restore of the system database

The system database `kingres_system` (schema `kingres_cp`) is on the map group ([[Data Model System Database]]). **The system database is not backed up for you unless you switched on the managed backup (0.4.0, off by default)**: take the backup yourself ([[Backup Restore and PITR]]). What the sources state about a restore:

- After restoring it, restart every `kingresd` of the cluster. The manager leader raises the term of the ledger when it takes over; writes of the ledger key set from the old term fail until it has.
- The tiles, checkpoints and anchor records for the chains are public data derived from the chains and from keys the host still has. The aggregate log and the events cannot be derived again.
- Each holder of the key files keeps `published.json`, the highest size and root of every log. A database that is behind it signs nothing and raises the critical alert `ledgerSignerUnavailable` with the subject `published-state`, which says what was published, what the database holds, and a confirmation of sixteen hexadecimal digits. **An operator accepts the loss** (ADR 0025): check that the database really was restored and that no newer backup exists; on the host of the manager leader write the confirmation, and on a second line a reason of up to 200 printable ASCII characters, into `<ledger-keys-dir>/accept-restore`. The leader keeps the old record as `published.json.before-restore-<generation>`, replaces it by what the database holds, and publishes the signed event `restore-acknowledged` before it signs anything else. There is no REST operation for this. The logs fork against a mirror that holds the old checkpoints; the event is the public statement of that.
- Put the key directory (`ledger/keys`, default `<data-dir>/ledger/keys`) and the passphrase file back from backup before `kingresd` starts. A started `kingresd` that finds no key for an active key row raises `ledgerSignerUnavailable` and signs nothing.
- The CA key and `pki/revoked.json` are files in the data directory, not in the database; they need their own backup.
- A restore to an earlier state of a chain is a fork of the ledger: see the next runbook.

## A ledger chain has diverged

State: built ([[Ledger Signing and Publication]]); the Ledger page of the console has the acknowledgement.

The alert `ledgerChainDiverged` (critical) means the head of a chain is lower than what was published, or a published block changed: a restore of an older state, a point-in-time recovery, blocks lost in an asynchronous failover, or tampering. The ledger cannot tell which. Nothing is signed over that chain, nothing repairs it, and the database keeps working; other chains keep being published.

1. Establish what happened (a restore you made, a failover with `allowDataLoss`, or something you cannot explain). If you cannot explain it, treat it as an incident: the published tiles and any anchors hold the old history.
2. If the cut was intended or unavoidable, acknowledge it: `acknowledgeLedgerDivergence` (`POST /api/v1/databases/{databaseName}/ledger/chains/{shardGroupId}/acknowledge`, role `kingres_admin`). The body gives a `kind` (`restore`, `failoverLoss` or `other`), a reason and the database name as confirmation. It answers 409 `chain_not_diverged` when there is nothing to acknowledge.
3. The task `ledger.epoch.start` publishes a signed `epoch-closed` event (with the final size and root, the common height, the kind, the reason and who acknowledged it), freezes the old log for ever, starts a new epoch log built from block 0 of the current chain, and clears the alert. Anchors continue with the next aggregate checkpoint.
4. A verifier compares the two epochs and reports that the history was cut, when and by whom; `--accept-epoch-closed` prints the finding and does not hide it ([[The Verifier]]).
5. A `pg_dump` and restore is not a restore of the chain: it gives an empty ledger with a new chain identity.

## Key rotation, retirement and revocation of the ledger signing key

State: built ([[Ledger Signing and Publication]]); the signing tab of the Ledger page of the console has these actions.

- **Back up first.** Back up `<ledger-keys-dir>` and the passphrase file separately and off the cluster whenever a key is created or rotated. The console shows a reminder (`backupAdvised`) until the operator ticks that a backup was made; the tick proves nothing.
- **Create or rotate:** `createLedgerSigningKey` (`POST /api/v1/ledger/signing/keys`). With an active key the call is a rotation; the new key is given to the servers that may become the leader (the leader and the servers that run shard group 0), a signed `key-added` event is published, and the latest checkpoint of every log is signed again. A holder that cannot be reached gets the key later (job `ledger.key.sync`). One key task runs at a time in the cluster.
- **Retire** (the key is no longer used and its past signatures stay valid): `retireLedgerSigningKey` (`.../keys/{fingerprint}/retire`). The key is bound to a maximum tree size, so what it signed stays valid and anything it signs later is refused. Refused with 409 `last_signing_key` when no other key is active and in force.
- **Revoke** (the key is compromised): `revokeLedgerSigningKey` (`.../keys/{fingerprint}/revoke`) with the date it is compromised since. It needs another active key (the control plane never makes one inside a revocation), publishes a signed `key-revoked` event, signs again and deletes key files no server needs.
- **After a change, give auditors a new trust file** from `getLedgerTrustFile` through a channel outside the cluster; verifiers pin the trust file, not the database.
- **All copies of the key lost** with no other active key: the chain and the published history are not harmed but nothing more can be signed. The design offers "Replace lost key" in the console: a new key signs a `key-added` event alone, the key ring is marked `discontinuity: true`, and every auditor must replace their trust file out of band.
- A key task fails with a code such as `key_set_damaged`, `clock` (retryable; the clocks of the server and of the database differ by more than two minutes), `term_over`, `not_leader`, `key_files_remain` or `key_file_missing`. The alert `ledgerSignerUnavailable` shows a damaged set or a missing file.
- Client signing keys of a database (`registerLedgerClientKey`, `revokeLedgerClientKey`) are separate and are described in [[Ledger]].

## A lease was lost

`leaseLost` (critical): no majority of servers renewed the lease of a group in time. With a standby the primary was stopped so that no second primary exists; the instance does not start again without a lease. Without a standby the primary keeps running and writes are not protected by a lease. The sources document no manual step beyond looking at the cluster (`check_cluster()` in the extension, the failover status) and, if a server is gone, the first runbook.

## An old primary is still running

`oldPrimaryRunning`, `oldPrimaryNotStopped`: `kingresd` stops an instance whose role file says primary on a port that the catalog calls a standby (checked every 2 seconds) and the lease keeps the old primary from acting. If the alert stays, the sources document no manual command.

## Restore a table or a database (0.4.0)

For a table or a database that was dropped or damaged, with managed backup on ([[Backup Restore and PITR]]).

1. Find a backup: `kingres-cli backup list`. Prefer a verified one; if none is, `kingres-cli backup verify BACKUP --level restore` first.
2. Plan: `kingres-cli backup restore plan ...` for the table or database. Read the room needed, the time, what is lost and the digest. A refusal names its reason (`engine_major_mismatch`, `archive_gap`, `topology_changed`, `scratch_no_room`, `new_name_exists`, `target_not_allowed`, `backup_disabled`).
3. Restore under a new name with the digest: `kingres-cli backup restore table|database ... --plan-digest DIGEST`. Nothing that exists is overwritten. A ledger table comes back as an ordinary table without a chain.
4. Compare the rows with what you expected, then rename or copy the object where it belongs.

## Restore a whole cluster or one group (0.4.0)

Since 0.4.1: a cluster of one server is restored to a restore point as well, so keep a schedule of kind `restorePoint` next to the backup schedules (the run of a backup takes one before and one after it); a backup run whose restore point could not be taken ends with a warning that it cannot be the base of a cluster restore; give a target time of a table or database restore as RFC 3339 with a zone, and not later than the newest archived WAL (`SELECT pg_switch_wal()` on the primary of the group brings the archive forward) ([[Backup Restore and PITR]]).

A restore of a cluster goes to a **restore point**, the whole cluster is down for the time the plan gives, and everything written after the point is lost; a restore of an instance is for a group that lost every copy and loses what was written after the last archived segment. Do it on a copy first if you can.

1. `kingres-cli backup restore plan` for the cluster (or the instance); keep the digest. Check the room: the old directories are kept beside the new ones (`pgdata.before-restore-<id>`).
2. Start with the typed confirmation and the acknowledgements; follow the task (`kingres-cli task wait`). While it runs, failovers and server changes answer 409 `restore_in_progress`.
3. **If a step fails before the point of no return**, everything is put back. **After it, the restore pauses:** fix the cause and `backup restore resume ID`; or `backup restore rollback ID` (only while no restored instance was promoted, 409 `restore_promoted` otherwise); or `backup restore takeover ID` when the server that ran it is lost for good.
4. **If the system database is down** (the map group is stopped or not yet promoted) the rollback is a task and cannot run. On each server, with `kingresd` stopped and as the service user, run `kingres-cli backup restore rollback-local --restore ID --reason "why"`, first on the server that ran the restore. It refuses once any group was promoted.
5. After it ends: check the ledger chains (`kingres-cli ledger verify DB`), accept the restore for the publisher (the publisher refuses to sign until you do), re-enter the secrets that a restored cluster does not have ([[Credential Store]]), and clean up the old directories (`backup restore cleanup ID`) after you have checked the result.

## A backup fails, the repository is full, the archive is behind (0.4.0)

- **A backup run that fails, or an archive that fails** (`archiveFailing`): read the step in the task and the probe of the repository (`kingres-cli backup repository probe ID`). A repository that does not answer, a wrong key (set it again with `backup repository credentials`; a server that was down shows `missing`) or a full bucket are the usual causes.
- **`repositoryFull`:** no new backup starts until the repository has room (expire what retention allows: `backup expire ID --dry-run`, then `backup expire ID`; or give it more space). The archive is not refused.
- **`archiveBehind`, `archiveBehindCritical`, `archiveWalDiskLow`:** WAL waits for the repository and fills `pg_wal`. Repair the repository and the backlog drains by itself. If you cannot before the disk fills, `kingres-cli backup archive abandon --local` on the server drops what could not be pushed and breaks the chain of that instance's lineage (the next backup is a full one); `backup summaries off --local` switches the WAL summaries off when the summarizer holds WAL back.
- **`noVerifiedBackup`, `backupOverdue`, `keySheetUnchecked`:** verify a backup, check the schedule and the repository, and check the printed recovery sheet with `backup repository check-key`.

## A stored secret is missing, unreadable or stale (0.4.0)

- `secretMissing` after a restore or a clone: enter the secret again where its owner is (the repository credentials, the connection of a transfer); there is no export.
- `secretUnreadable` or `secretSurroundingsUnsafe`: the key file of the server is missing or wrong (a `secrets-key-file` that does not exist makes every secret on that server unreadable; nothing is regenerated), or an instance still runs an older `kingres_ldap_password` library (finding `ldapLibraryStale`): restart the instances, standbys first. See [[Credential Store]].
- `secretRotationDue` after a server was removed: change the secret at the external system, then `kingres-cli secret confirm-rotated <id> --server <id>`.

## A clone or snapshot left a database closed (0.4.0)

`databaseClosedStale` or `cloneOverDeadline`: `kingres-cli database reopen DB` puts the database back and is always allowed. Delete snapshots that are no longer needed when `snapshotSpaceHigh` or `diskSpaceLow` is raised ([[Clone and Snapshots]]).

## Atomic visibility fails statements (0.4.0)

If covered statements fail or wait longer than you can accept, lower the stage (`kingres-cli atomic-visibility set DB --mode observe`) or press the kill switch (`atomic-visibility kill`); recording goes on, so taking the switch off again is safe. After a failover a promoted group is not ready for a few seconds ([[Atomic Visibility]]).

## A failover is paused while the manager leader is gone (0.5.1)

Alert `failoverNeedsDecision` (critical): the failover of the map group paused and waits for a decision while the manager leader is gone. A server that has not heard the leader for `leader-loss-bound` answers 503 `leader_unavailable` for most calls. **Since 0.5.1** the failover status, the repeated request with `allowDataLoss` and the abandon of a paused bootstrap of the map group are answered by any server from its own copy of the roles (task 0 only); the status lists the decision that is needed. Read the failover status, decide, then repeat the request with `allowDataLoss` or abandon the failover. These calls work fully when every server runs 0.5.1: a 0.5.0 candidate does not know the new internal status call and the server answers as before. The alert ends when no failover waits for a decision any more ([[High Availability]]).

## The alert systemMigrationPending is open (0.5.1)

Critical, subject `server:<id>`: the system database of that server could not be migrated for three minutes, so the tables of the new migrations are missing there. `kingresd` tries again every five seconds and checks again every minute, so look first at its log for the reason (the system database is not writable on that server, for example because its group lease is not held yet or the instance is down). The alert clears when the migration works; a cluster that is on 0.5.0 without the migrations 0060 to 0062 is repaired when its servers run 0.5.1 ([[Upgrades]], [[Monitoring and Alerts]]).

## A planned switch-over takes much longer than its plan says (known issue of 0.5.1, fixed in 0.5.2)

 In one test the plan estimated about 10 seconds and the switch-over took 136 seconds; the old primary was then brought back as a standby with `pg_rewind`, and no acknowledged write was lost. On 0.5.1 plan for a longer pause of writes than the plan shows, and check the old primary after the task as in "A planned switchover" above. **0.5.2 fixes it:** the other standbys of the group no longer lose their slot mark after the promotion and the server that was not promoted is no longer rebuilt; if a switchover on 0.5.2 still takes much longer than its plan, keep the report of the task ([[High Availability]], [[Limitations and Known Issues]]).

## A primary was killed and the group is unavailable (0.5.0)

Alert `unavailableBuckets` (critical): the primary of a group does not accept connections. **Since 0.5.0** `kingresd` starts a crashed primary again by itself, within a few seconds and while it holds the lease of the group; a primary that dies again is started after 5, 10, 20, 40 and 60 seconds, and the alert stays open for as long as the loop lasts and for 70 seconds after the primary answers. Look at the log of `kingresd` on that server for the reason the instance dies (memory, disk, a bad setting). If `kingresd` itself cannot start the instance, the group has no failover while its server answers: that case is not built ([[High Availability]]). On 0.4.1 and earlier nothing starts the instance: restart `kingresd` on that server, which starts the primaries of its server at its start.

## A mirror stopped (0.5.0)

Read the state text of the mirror (`kingres-cli cdc mirror show ID`, the Mirrors page): it starts with a code. `position_lost` (the source purged its log, or a PostgreSQL slot was lost) cannot be resumed; copy the tables again (`cdc mirror resnapshot`, which asks for a confirmation and empties the tables first). `structure_changed` blocks one table: make the target table fit by hand, then `cdc table retry` or a re-snapshot of the table. `runner_failing`, `target_data_error`, `target_structure_error`, `unrepresentable_value`, `conversion_failed`, `row_too_large` and `plan_error` pause the mirror with the code and the last error; mend the cause (a value, a missing primary key, a frame bound `cdc.frameMaxBytes`) and `cdc mirror resume`. A truncate of a source table pauses the mirror by default; apply it (`cdc table apply-truncate`) or exclude the table (`cdc table exclude`). An alert `cdcRetentionRisk` means the source will purge a log that the mirror has not read: resume or speed up the mirror, or lengthen the retention at the source (the product never changes it). `cdcPackageMissing` means a server lacks `kingres-cdc`. After a restore of the system database use `cdc mirror resume-after-restore`. See [[Change Data Capture]].

## A Db2 mirror misses its newest transaction (0.5.0)

On a quiet Db2 source the newest transaction is not delivered until another one starts. Make the heartbeat table on the source (the statements are in [[Change Data Capture]]), name it with `kingres-cli cdc mirror update ID --heartbeat-table SCHEMA.TABLE --heartbeat-seconds 5`, and give the acknowledgement `connector_writes:db2`; the preflight says what is missing. A `TRUNCATE` of a Db2 source table is invisible: acknowledge `truncate_not_visible:db2` or switch the comparison on.

## A cutover refuses (0.5.0)

For a mirror: `writers_active` (a foreign key violation or a transaction of a selected table arrived in the quiet window) means a writer of the source is not stopped; stop every writer, cancel the cutover (`cdc cutover cancel`) and begin again. A failed comparison cannot be finished over: read the differing tables, repair, and run the cutover again. A Db2 mirror needs the acknowledgement `level_by_quiet_window` and at least `checksums`. For an incoming live transfer: `cutover_not_level` with the reason `writers_active` (a writer of the source committed above the proven level or is still open: stop it and ask again; changes already committed send the transfer back to the cutover), `transfer_not_ready` (the stream has not reached the state the cutover needs), `acknowledgement_missing` (send the acknowledgement the answer names), and `verification_failed` (the transfer stays in `cutover`; the stream goes on; abandon or ask again).

## An incoming transfer is behind, paused or abandoned (0.5.0)

`liveTransferBehind`: the stream lags; read `kingres-cli live-transfer report ID` for the path of each table (a table written one row at a time is slower). `liveTransferSlotBehind`: the slot holds WAL at the source; at `liveTransfer.maxRetainedWalBytes` the slot is dropped and the transfer is `broken` with `retention_cap`. A pause for `structure_changed` or `change_not_carried` is not resumable: abandon and start again. `pause` and `resume` stop and restart the copy or the stream. `abandon` drops the slot, the publication the transfer made, the private database and the rule; whatever cannot be removed is kept as `left` and repeated by the janitor (`liveTransferCleanupLeft`). See [[Live Transfer]].


## Sources

- [kingres/docs/guide/operator-guide.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md)
- [kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/openapi.yaml)
- [kingres/docs/design/ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/ledger-phase7.md)
- [kingres/docs/design/ha-phase5-part2.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/ha-phase5-part2.md)
- [kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md)
- [kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/contrib/kingres_shard/README.md)
