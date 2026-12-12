# Upgrades

How to upgrade a KingresDB installation: the package (or image), and the extensions in each database. The first release, 0.1.0, was published on 2026-11-28; the releases since are 0.1.1 (2026-11-28), 0.2.0 (2026-11-30), 0.2.1 (2026-12-02), 0.2.2 (2026-12-02), 0.2.3 (2026-12-04), 0.3.0 (2026-12-05), 0.3.1 (2026-12-07) and 0.4.0 (2026-12-12). What follows is what the packaging, the extensions and the control plane support in release 0.4.0, and the section "From 0.3.x to 0.4.0" below gives the notes of the latest step. Upgrades are tested for a revision bump of the package and for the extension update scripts named below. There is no rollback and no path between PostgreSQL majors. The guide is [upgrade.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/upgrade.md). Before you begin, back up ([[Backup Restore and PITR]]) and read the release notes.

Phase 19, an upgrade of the whole cluster from the console and `kingres-cli`, is **in release 0.3.0 (2026-12-05); it is not in 0.2.x** (including 0.2.3). It is described in the section "The rolling upgrade from the console and kingres-cli (0.3.0)" below. For the step from 0.2.x to 0.3.0 itself, and for a cluster of pods on Kubernetes, this page describes the manual procedure. See also [[Architecture Risks and Technical Debt]], section 12.

## What cannot be done

- **Between PostgreSQL majors.** There is no procedure to move a cluster from 18 to 19 or back. The package refuses it: its `preinst` script stops before anything is unpacked when the package of the other major is installed (or removed without purge), or when a data directory of the other major exists. The sharding extension refuses a node of another major (a connection between nodes of different majors is refused, and `add_node`, `move_bucket` and `check_cluster` report it). To go from 18 to 19, build a new cluster of 19 servers and move the data. A rolling in-place upgrade and a standby of another major (impossible with physical replication) are not supported ([release rules](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/dev/releases.md)).
- **Downgrade and rollback.** There is no rollback of a package upgrade or of an `ALTER EXTENSION ... UPDATE`. Restore from a backup.

## The package and the image

- `apt install ./kingres_<new>.deb` upgrades the package (the same major, the new version or revision). Configuration you changed is kept (conffiles). `postinst` restarts the service, and **a package upgrade restarts the database too**, because new server binaries must not run under old processes. Data in `/var/lib/kingres` is untouched (tested with data present). Since 0.1.1 the upgrade does not start a service that was stopped on purpose. The RPM of that release (RHEL 9 family) upgrades with `dnf install ./kingres-pg18-<new>.rpm` and keeps the settings you changed (a changed default goes to `*.rpmnew`).
- One package name, `kingres`; the major is in the version (`+pg18`, `+pg19`). The package **refuses** to install the other major over an installed (or removed but not purged) one, or over a data directory of the other major.
- `apt remove` stops the service and keeps data, settings and the `kingres` user; `apt purge` also deletes `/var/lib/kingres` and `/etc/kingres`.
- A container image is replaced the same way; use a volume that has only ever held one major. A cluster of pods on Kubernetes (phase 21, released in 0.3.0) has no console or operator upgrade in 0.3.0; see [[Kubernetes]] for the manual procedure.
- The package does not update the extensions of existing databases for you (below).
- A package upgrade was tested for a revision bump of the same version (`+pg18-1` to `+pg18-2`). Upgrades between different KingresDB versions are exercised by the extension tests and the cluster tests, not by the package tests.

### Upgrading the servers of a cluster

Upgrade one server at a time and wait for it to come back (Servers page) before the next. A suggested order, which is a recommendation and not a tested procedure: servers that hold only standbys first, the manager leader last. For the case of `kingres_columnar`, upgrade standbys before primaries: a primary that has begun to write columnar WAL under a new preload list would be ahead of a standby that cannot replay it.

A server of the new version next to servers of the old one raises the alert `versionMismatch` until the last one is upgraded. Treat that as the progress of an upgrade and finish it before you do anything else: no rebalance (it is refused with `version_mismatch`), no failover drill, no change of tables. In particular, **do not run a planned switchover and do not restore preferred primaries while servers of two versions run.** A server of the older version does not honour the request to read the proof of a stop alone, and a repeated read can then release a lease that the switchover just took; the leader logs the warning "failover: the server of the old primary did not honour the request for the proof alone" when it happens, so search the log for it.

## The preload list

`kingresd` writes `shared_preload_libraries = 'kingres_shard,kingres_ledger,kingres_columnar,pg_stat_statements'` for every instance; a library whose file the installation does not have is left out. An instance made by an earlier package gets the new list when `kingresd` starts (`kingres-managed.conf` is rewritten and a running instance is reloaded), but the list takes effect only at a restart of each instance, standbys of a group before its primary. Until then the instance runs without `kingres_columnar`: a columnar table is read, but creating one, a write and every conversion are refused with a message that names `shared_preload_libraries`, and the control plane refuses a conversion with `extension_missing` until every instance of every server has loaded the library ([[Limitations and Known Issues]]). Once an instance has written columnar WAL, the library must stay preloaded on it and on every standby for as long as that WAL exists. See [[Analytics Extensions]].

## Extensions

Install the new files on every node, restart the nodes, then run `ALTER EXTENSION <name> UPDATE` in every database that uses the extension, on **every server**, with a superuser. The versions of this release and their update scripts:

| Extension | Version | Update paths | Notes |
|---|---|---|---|
| `kingres_shard` | 0.12 | 0.1 to 0.2 to ... to 0.9 to 0.10 to 0.11 to 0.12; one `ALTER EXTENSION kingres_shard UPDATE` takes any of them to 0.12 | See the order below |
| `kingres_ledger` | 0.3 | 0.1 to 0.2, 0.2 to 0.3, and 0.1 to 0.3 in one step | The 0.3 SQL needs the 0.3 library, and the ledger is not written until the update has run. Client keys and signature policies need 0.3 in every group |
| `kingres_columnar` | 0.2 | 0.1 to 0.2 | One `ADD COLUMN` on the stripe catalog. Tables of 0.1 stay readable and writable before and after; **there is no way back** (0.1 refuses the format of 0.2). `pg_upgrade` is not supported for columnar tables. Update it before `kingres_timepart` converts an indexed partition |
| `kingres_timepart` | 0.5 | 0.1 to 0.2, 0.2 to 0.3, 0.3 to 0.4, 0.4 to 0.5; one `UPDATE` takes any of them to 0.5 | 0.5 accepts a table with a DEFAULT partition (issue 58); 0.4 honours the feature locks of extension management (`KE007`); 0.2 adds the conversion of old partitions to columnar storage; 0.3 adds policies on user-partitioned distributed tables, which need `kingres_shard` 0.9 |
| `kingres_sketch` | 1.0 | none (one version) | |

`kingres_shard` 0.11 adds `kingres.lock_table_everywhere` (clone and snapshot, phase 23) and 0.12 the objects of atomic visibility (phase 8). `kingres_shard` 0.8 added splitting a bucket, weights, plans by disk size and distributed schemas; 0.9 adds columnar tables, the refusal of ledger tables by `create_distributed_table`, approximate `count(DISTINCT)`, and schemas in the rebalance plan and in `check_cluster`. The version check of a bucket move asks for 0.9 on every active primary.

### Order for `kingres_shard`

A node whose library is new but whose SQL objects are not yet updated cannot answer the helper functions that the other nodes call. Distributed scans and fan-out writes of the whole cluster fail from the moment a node restarts with the new library until every node has run `ALTER EXTENSION kingres_shard UPDATE`; single-key reads and writes keep working. So:

1. Install the new package on every server, one after the other (each restarts).
2. Run `ALTER EXTENSION kingres_shard UPDATE` on every node, at once and soon after.
3. Do not start a bucket move before that is done: a move refuses unless every active primary reports the current extension version, and names the node that does not. `check_cluster()` names a node that does not match.

Until a node has been updated, `create_distributed_table` and `create_reference_table` refuse with "the kingres_shard objects of this database are older than the library". A statement that was pushed down can fail with `KS001` while versions differ; the client repeats it after the upgrade has reached every node. Nodes of the previous protocol and of the new one do not cooperate on the fragments that pushdown sends: while the cluster is mixed, set `kingres_shard.enable_pushdown`, `kingres_shard.enable_bulk_routing` and `kingres_shard.enable_copy_routing` to `off`, and set them back to `on` when the last node is upgraded. The extension README ("Requirements and installation") has the full text.

### Builds changed in place

Versions that were not released have had their scripts changed as reviews went on. A database that installed an earlier build of the same version has **no update path** to the later build, because `ALTER EXTENSION UPDATE` does nothing for the same version. The READMEs of the extensions say what to do in the known cases; a development database of that kind is recreated.

### Ledger databases

A ledger database cannot simply be dropped and recreated: `DROP EXTENSION kingres_ledger` is refused while the registry is not empty, by design. The console can run the update for you: the Ledger page, or `POST /api/v1/databases/{db}/ledger/upgrade` (task `ledger.upgrade`, every server). `pg_upgrade` of a cluster with a ledger is tested in the extension suite (binary upgrade mode), but the major-version path of a KingresDB cluster is not designed.

## Control plane and the console

- The system database `kingres_system` is migrated by `kingresd` itself: its migrations (embedded in the binary, `internal/sysdb/migrations`) run at every start and after a join, and a migration that was skipped is applied late. You do nothing; see [[Data Model System Database]].
- The console is embedded in the same binary, so it is upgraded with it. The contract (REST API) is additive between revisions: a client written for an older revision keeps working.
- A server refuses a peer on another internal API version, and `versionMismatch` alerts when servers differ in version. Upgrade all servers to the same package.
- A new version may add settings; unknown keys in `kingresd.json` stop the server at start, so remove a key that a newer or older version does not know ([[Configuration]]).
- The failover journal and the tasks survive the restart of an upgrade; a task that was running is resumed by the leader after it restarts.

## From 0.3.x to 0.4.0

0.4.0 (2026-12-12) is a large release: the shared credential store, backup and restore, clone and snapshot, live transfer of a database, atomic visibility and the multi-node ledger, the upgrade of a Kubernetes cluster by the operator, adoption of an existing database, and Debian 12 and 13 packages. What it changes is on [[Release Notes]]; the guide is [From 0.3.1 to 0.4.0](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/upgrade.md). The step was run on the release candidate: a Debian-family package, an RPM and an image each upgraded from a 0.3.1 server that held data (all ten migrations applied; `kingres_shard` 0.10 to 0.12 by one `ALTER EXTENSION ... UPDATE`; `kingres_timepart` 0.5 by the `extension.update` job of `kingresd`; the data was intact), and a three-server cluster on Kubernetes (kind) went from 0.3.1 to 0.4.0 by the manual procedure. The signed rolling upgrade of package servers from the console was not run end to end, because that needs a second signed release as its target.

**What you do, in order**

1. **Back up first, and test that the backup restores** ([[Backup Restore and PITR]]). There is no rollback of a package, of a system database migration or of an `ALTER EXTENSION ... UPDATE`. The managed backup of 0.4.0 is off until an administrator switches it on, so the first backup of the upgrade is one you make by other means.
2. **Read [[Limitations and Known Issues]] and the release notes of 0.4.0.**
3. **Upgrade the package or the image, one server at a time, the manager leader last** (see "An order for a whole cluster" below). The package upgrade restarts the service and with it the instances of the server; a group without a synchronous standby is unavailable while its server restarts. Servers of 0.3.1 and of 0.4.0 work together while it lasts and the alert `versionMismatch` shows the progress; finish without delay. The preload list and the version of the internal API are the same as in 0.3.1, so the preflight of the console upgrade has no cause to refuse the release for those reasons; this was not run against a signed 0.4.0 release. **Debian:** the `.deb` files of 0.3.1 and earlier were built for Ubuntu 24.04 and do not install on Debian at all, and the signed manifest of 0.4.0 does not list the Debian files (a node of 0.3.x refuses a manifest with a platform key it does not know). A Debian host therefore installs 0.4.0 as a new package; the console upgrade of a Debian node is supported from 0.4.0 to later releases.
4. **The system database is migrated by `kingresd` itself**, by ten new migrations, **0050** to **0059** (0.3.1 ends at 0049): the credential store, adoption, the image run of the upgrade, backup and restore (two), clone and snapshot, the ledger witnesses and notary, atomic visibility and live transfer. Every server migrates its own system database at its own start, unless that database is a standby (it gets the migrations by replication); you do nothing. They are not reversible.
5. **Update the extensions** in every database that uses them, on every server, after every server runs the new package. Two have a new version: **`kingres_shard` 0.10 to 0.12** (one `ALTER EXTENSION kingres_shard UPDATE` takes 0.10 through 0.11, which adds `kingres.lock_table_everywhere` for clone and snapshot, to 0.12, which adds the objects of atomic visibility) and **`kingres_timepart` 0.4 to 0.5** (a table with a DEFAULT partition can have a policy; until the update the console says "not read"). `kingres_ledger` stays 0.3, `kingres_columnar` 0.2 and `kingres_sketch` 1.0. The order rule of `kingres_shard` holds: update every node soon after the last restart, and start no bucket move before. The operation `extension.update` (console and REST) does the update and takes a restore point first.
6. **Check at the end:** the alert list has no `versionMismatch`; `SELECT * FROM kingres.check_cluster()` on the map group primary is clean; the Servers page shows every server at 0.4.0.

**Restart every instance before `secret rekey` or `secrets-key-file`.** The library `kingres_ldap_password` is loaded once, when an instance starts. After the package is replaced, an instance that has not been restarted still runs the library of the release before, which reads only the raw `store.key`. So: upgrade the package on the server, restart every instance of the server (standbys first, then primaries), whether or not a stored LDAP bind password is in use, and only then run `kingres-cli secret rekey <server>` or set `secrets-key-file` in the config file. `kingresd` checks this itself: a rekey is refused, before any file is touched, with "instance N still runs an older kingres_ldap_password library: restart the instance first"; with a `secrets-key-file` in the same case only the stored LDAP bind password is held on that server (the alert `secretSurroundingsUnsafe`, finding `ldapLibraryStale`) and every other kind of secret works. See [[Credential Store]].

**Contract and clients.** The REST contract goes from 0.42.0 to **0.53.0**, additive in each revision; a client written for 0.42.0 keeps working. `GET /api/v1/openapi.yaml` of a server returns the document of its own version. Two answers are more correct than before: `GET /api/v1/cluster` and `GET /api/v1/cluster/summary` now count the open alerts of all servers (they answered 0 in every release until 0.3.1) and say when the count may be incomplete (`openAlerts.partial`, `missingServers`; issue 66). `expireBackups` needs `kingres_admin`.

**Off by default.** Nothing below does anything until an administrator switches it on; the upgrade changes no behaviour of a running cluster by itself: backup and restore; clone and snapshot (three parts); live transfer (`liveTransfer.enabled` is false); atomic visibility (the mode of every database is `off`, with a cluster-wide kill switch); the ledger witnesses and the notary; `analytics.trustedOwners` (empty, so the analytics operations behave as in 0.3.x; the global `analytics.allowNonSuperuserOwners` stays, deprecated); `kingres_timepart.default_scan_max_mb` (0: only an empty DEFAULT partition is accepted); the check for a new release and the fetch of one stay as you left them.

**Kubernetes.** The step from 0.3.x into 0.4.0 is the manual procedure of [[Kubernetes]]: the image run is a task of the running `kingresd`, and a cluster that runs 0.3.x has none. Upgrade the operator chart first (the Role gains `delete` on `pods`, and the CRD gains `status.update.runId`, `releasedRevision` and `imageDigest`; `helm upgrade` carries the CRD because it is a chart template guarded by `crds.install`), then change the image of the StatefulSet, delete the pods one at a time with the manager leader's server last, and update the extensions. From 0.4.0 to the release after it the operator does the upgrade. The PostgreSQL server certificate on port 5432 now also names the client Service, so `sslmode=verify-full` works through the Service.

**What cannot be undone or needs care.** There is no rollback of the package, of the migrations 0050 to 0059 or of the extension updates; restore from the backup. A failed image upgrade on Kubernetes is rolled forward, not back. A snapshot of a database is a copy on the same servers and not a backup. Atomic visibility is not a global snapshot; write skew across groups remains.

## From 0.3.0 to 0.3.1

0.3.1 (2026-12-07) is the first patch release of the 0.3 line. It makes the stored LDAP bind password available and adds the setting `kingres_shard.serializable_across_groups`; the full list is on [[Release Notes]], and the procedure is in the guide, [From 0.3.0 to 0.3.1](https://github.com/KingresDB/Kingres/blob/kingres-0.3.1-pg18/kingres/docs/guide/upgrade.md).

**This step is by hand and needs a restart of the instances.** The release adds a library (`kingres_ldap_password`) to the fixed preload list of every instance, and the preflight of the upgrade helper refuses a release that changes the preload list, so the rolling upgrade of the console is not used for it.

1. **Back up first** ([[Backup Restore and PITR]]). There is no rollback.
2. **Replace the package (or the image) of the same major on every server, one at a time, the manager leader last,** and wait for each server to come back. `kingresd` of 0.3.1 renders the new preload list and the new setting `kingres_ldap_password.store_dir` into the managed file of each instance when it starts.
3. **Restart the instances of each server, standbys of a group before its primary** (the restart of an instance on the Servers page of the console, or send the preload list again with the restart switched on). An instance takes the new list up only at its restart; until then the Preload page shows it as `differs`.
4. **Until every instance is restarted the library is not loaded there.** Nothing uses it before you store a password. Restart first, then store the password and write the rule: a rule that names a stored password fails the login on an instance that has not restarted. Storing a password needs every server on 0.3.1.
5. **Nothing else changes:** no migration, no `ALTER EXTENSION` (no extension has a new version), no change of the format of the store. The REST contract goes from 0.41.0 to 0.42.0, additively. A clear `ldapbindpasswd` written by hand in a `pg_hba.conf` is turned into a `reject` line at the start of the instance, as in 0.3.0.
6. **Kubernetes:** the upgrade stays manual. Change the image, delete the pods one at a time with the manager leader's last, and upgrade the operator chart (the operator image is `kingres/operator:0.3.1`); see [[Kubernetes]].

## From 0.2.x to 0.3.0

0.3.0 (2026-12-05) is a large release: the upgrade of a cluster from the console, Warm-up and the WAL on its own device, Kubernetes, and the authentication methods GSSAPI, LDAP and PAM. What it changes is in the `[0.3.0]` section of the changelog and on [[Release Notes]]. This section is for a cluster that runs 0.2.0, 0.2.1, 0.2.2 or 0.2.3 on the same PostgreSQL major. There is no path from 0.1.x that skips 0.2, and none between PostgreSQL majors.

**The step to 0.3.0 is the manual procedure.** No 0.2.x package carries the upgrade helper (`kingres-upgrade-helper`) of phase 19: the Debian package and the RPMs of 0.2.x do not ship it, `kingresd` of 0.2.x has no Upgrade page or `kingres-cli upgrade`, and the release keys of the helper arrive with the 0.3.0 packages. So a cluster of 0.2.x cannot be upgraded from the console to 0.3.0. From 0.3.0 on, a later release can be installed from the console, except one that changes the preload list of the instances (0.3.1 does; see "From 0.3.0 to 0.3.1" above) (see "The rolling upgrade from the console and kingres-cli (0.3.0)" below).

1. **Back up first, and test that the backup restores** ([[Backup Restore and PITR]]). There is no rollback of a package, of a migration or of an `ALTER EXTENSION ... UPDATE`. 0.3.0 has no managed backup.
2. **Read [[Limitations and Known Issues]] and the Known issues of the `[0.3.0]` section of the changelog.**
3. **Upgrade the package or the image, one server at a time, the manager leader last.** Replace the package (or the image) of the same major, and wait for the server to come back (Servers page: instances running, standbys in sync) before the next. Servers of 0.2.x and of 0.3.0 work together while it lasts, and the alert `versionMismatch` shows the progress. Finish without delay, and while the versions are mixed do not rebalance, drill a failover, change tables, add or remove servers, or send a change of the preload list or of a configuration that needs a restart.
4. **A group without a synchronous standby is unavailable while its server restarts.** Plan the window for it. The package upgrade restarts the service and with it the instances of the server.
5. **The system database is migrated by `kingresd` itself**, by the two new migrations, 0048 (the state of the upgrade) and 0049 (Warm-up and the WAL move). Every server migrates its own system database at its own start, unless that database is a standby (a standby gets the migrations by replication). You do nothing. They only add tables and one trigger on the task table each, and they are not reversible.
6. **The extensions need no update.** No SQL install or update script of any extension changed since 0.2.3, so `kingres_shard` stays 0.10, `kingres_ledger` 0.3, `kingres_columnar` 0.2, `kingres_timepart` 0.4 and `kingres_sketch` 1.0, and no `ALTER EXTENSION ... UPDATE` is needed. The shared library of `kingres_shard` is replaced with the package, and a running server loads the new one at its restart, which the package upgrade does.
7. **The contract is additive,** 0.37.0 to 0.41.0 (257 operations on 205 paths, from 199). Use the console and `kingres-cli` of the same package as `kingresd`.
8. **The package has new libraries and files.** The package, the RPMs and the image are built with GSSAPI, LDAP and PAM; the Debian package depends on `libldap2`, `libgssapi-krb5-2` and `libpam0g`, and the RPMs on `libldap`, `libgssapi_krb5` and `libpam` (`apt` and `dnf` install them). New files include `/etc/pam.d/kingres` (it denies everything until you replace it), `/usr/lib/tmpfiles.d/kingres-wal.conf`, the upgrade helper `/opt/kingres/bin/kingres-upgrade-helper` with its units `kingres-upgrade.socket` and `kingres-upgrade@.service` (not in the image). Nothing is turned on by the upgrade: no rule uses `gss`, `ldap` or `pam` until you write one, and the stored LDAP bind password is held out of 0.3.0 (planned for 0.3.1).
9. **Warm-up and its parts, the WAL on its own device, and the check and fetch of releases for the upgrade are off** after the upgrade, and the memory of an instance is not changed by it.
10. **Set the password again of an administrator that has an MD5 password** (imported, restored or made before `password_encryption` was `scram-sha-256`): such a role has never been able to sign in to the console, and the new check of the console sign-in only warns about it ([[Security Model]]).
11. **Check at the end:** the alert list has no `versionMismatch`; `SELECT * FROM kingres.check_cluster()` on the map group primary is clean; the Servers page shows every server at 0.3.0 and the package table of every server without a difference. On Kubernetes the upgrade is manual in 0.3.0 ([[Kubernetes]]).

## From 0.2.2 to 0.2.3

0.2.3 is a patch release: no extension has a new version (`kingres_shard` stays at 0.10; the fix is in its C library only), the REST contract is the same as in 0.2.2 (0.37.0), there is no new migration, and nothing has to be done by hand in a database. The notes of the release are in the section `[0.2.3]` of the changelog and on [[Release Notes]].

- **Upgrade by package or by image, one server at a time** (the steps above): replace the package or the image of the same major on each server and wait for it to come back before the next one. A rolling upgrade is allowed; servers of 0.2.2 and of 0.2.3 work together while it lasts, and the alert `versionMismatch` shows the progress.
- **Add a server, and rely on the failover fix, only after the leader runs 0.2.3.** The fix of the failure of adding a server after a failover (`KS001`) is in the session that the leader opens to the new server, and the shared library of `kingres_shard` is loaded by a server when it is restarted, which the package upgrade does. The separate polling loop for failover tasks (an orphaned failover no longer waits behind a long task) also runs on the leader of the manager. Both take effect when the leader runs 0.2.3.
- **There is no rollback.** Back up first ([[Backup Restore and PITR]]). When the last server runs 0.2.3, check that the alert `versionMismatch` is gone. The known issues that remain are on [[Limitations and Known Issues]].

## From 0.2.1 to 0.2.2

0.2.2 is a patch release: no extension has a new version, the REST contract is the same as in 0.2.1 (0.37.0), there is no new migration, and nothing has to be done by hand in a database. The notes of the release are in the section `[0.2.2]` of the changelog and on [[Release Notes]].

- **Upgrade by package or by image, one server at a time** (the steps above): replace the package or the image of the same major on each server and wait for it to come back before the next one. A rolling upgrade is allowed; servers of 0.2.1 and of 0.2.2 work together while it lasts, and the alert `versionMismatch` shows the progress.
- **The failover of a vanished server is fixed on the leader.** The tasks of a failover run on the leader of the cluster, so the fix is in force once the leader runs 0.2.2; during the upgrade a server that is still on 0.2.1 gives up a connection that is not made only after the connect timeout of the system, so upgrade the servers one at a time without delay. Nothing is to be configured. In a cluster of two servers a vanished server still pauses the failover for an operator.
- **There is no rollback.** Back up first ([[Backup Restore and PITR]]). When the last server runs 0.2.2, check that the alert `versionMismatch` is gone. The known issues that remain are on [[Limitations and Known Issues]].

## From 0.2.0 to 0.2.1

The upgrade is a rolling package or image upgrade of the same major on every server, one at a time (the steps above). The notes of the release are in the section `[0.2.1]` of the changelog and on [[Release Notes]].

- **No extension has a new version** (`kingres_shard` 0.10, `kingres_timepart` 0.4, `kingres_ledger` 0.3, `kingres_columnar` 0.2, `kingres_sketch` 1.0), so there is no `ALTER EXTENSION ... UPDATE` for this release. The system database migration 0047 (the checks of a ledger verification and the audit of the publication) is applied by the control plane, not by hand.
- **Send no change of the preload list until every server runs 0.2.1.** The leader of the cluster decides a change of the list (a request sent to another server is forwarded to it). While the leader runs 0.2.1 and another server still runs 0.2.0, the change is refused with 409 `server_requirement_missing` ("finish the upgrade of every server first"), and a task that was already started fails at its first step with that code, before anything is written or restarted. While the leader itself still runs 0.2.0 there is no such check: the change is accepted and runs as in 0.2.0, with the known issue of 0.2.0 (a standby copied meanwhile can keep the old list). So send preload changes only after every server is upgraded.
- **pg_cron is bundled again, and it is off.** An upgrade changes no setting, starts no job and adds nothing to the preload list. It is used only after the steps of the operator guide, chapter 15: its library is added to the preload list with a restart, its three cluster-level settings are set with a second restart, and it is then switched on in the one user database that `cron.database_name` names (see [[Extensions]]). A server that still runs 0.2.0 refuses the settings and `CREATE EXTENSION pg_cron`, so upgrade every server first.
- **The REST contract goes from 0.35.0 to 0.37.0 and is additive**: the ledger checks and the audit of the publication (0.36.0), and `resumeTask` and the instances of a preload change (0.37.0). A client written for 0.35.0 keeps working; the console and `kingresd` of one package belong together.
- **Roles that 0.2.0 broke are not healed automatically.** A role that was made an administrator under 0.2.0 and later lost `kingres_admin` has no administration grant; `kingresd` gives the grant back only for what it takes away itself. The SQL that gives it back, for a role that you checked, is in the [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/operator-guide.md), chapter 1 ("Giving the administration grant back to a role").
- There is no rollback of a package upgrade; restore from a backup. The two known issues of 0.2.1 are on [[Limitations and Known Issues]].

## An order for a whole cluster

1. Back up.
2. Upgrade one server at a time and wait for each to be healthy (standby-only servers first, the manager leader last).
3. When every server runs the new package, update the extensions in every database on every server (the order above), and check the alert list: `versionMismatch` must be gone.
4. Run `SELECT * FROM kingres.check_cluster()` on the map group primary and look at the Dashboard.
5. Only then resume rebalance, planned switchovers and table changes.

## The rolling upgrade from the console and kingres-cli (0.3.0)

**This is in release 0.3.0 (2026-12-05; REST contract 0.39.0); it is not in 0.2.x.** It is phase 19 of the roadmap ([[Status and Roadmap]]). The steps above are what it does for you, one server at a time, with the checks that the list asks you to remember. It needs a helper on every server (`kingres-upgrade-helper`, a root service that the package installs) and a release that the cluster trusts. It does **not** replace a backup: the run asks you to confirm that one exists and can be restored, and does not check it. A release that changes the internal API, the preload list or a key of `kingresd.json` that a server has is refused by the preflight; use the manual procedure for it. Every command below is also a REST operation under `/api/v1/upgrade` ([[REST API Reference]]) and a page of the console, Upgrade at `/settings/upgrade` ([[Web Console]]).

| Step | Command of [[Command Line Client]] |
|---|---|
| See the state, the version of every server and the newest release | `kingres-cli upgrade status` |
| Ask GitHub for a newer release now (shows the address of the cluster to GitHub) | `kingres-cli upgrade check` |
| Settings of the check | `kingres-cli upgrade settings show`, `upgrade settings set --check-enabled --check-interval 24h --fetch-enabled=false` |
| Fetch a release and have every server verify its files (installs nothing) | `kingres-cli upgrade release fetch VERSION`; `upgrade release list` |
| Or upload the files (a cluster with no way to GitHub) | `upgrade upload add FILE...` (also `upgrade upload show`, `upgrade upload delete`) |
| The checks, P1 to P14, with the expected pause of every group | `kingres-cli upgrade preflight VERSION` |
| Start | `kingres-cli upgrade start VERSION --confirm VERSION --confirm-backup [--accept-outage GROUPS]` |
| Follow, pause, resume, cancel | `upgrade show TASK`, `upgrade pause TASK`, `upgrade resume TASK`, `upgrade cancel TASK --confirm VERSION` |
| Keys | `upgrade key list`, `upgrade key add --key-string KEY [--endorsement-file FILE]`, `upgrade key retire FINGERPRINT --statement-file FILE` |
| After a stop | `upgrade state clear [--force ...]`, `upgrade state restore-primaries` |

**What the run does, in order.** The preflight again; every server receives and verifies its files; a restore point (a WAL marker, not a backup); the routing settings that refuse bulk writes are switched off; then, one server at a time with the manager leader last, the install and a wait until the server is back (instances running, standbys in sync, leases held, its kingresd at the new version); the migration of the system database; the extensions in every database; the routing settings back; the preferred primaries; the final check; the clean-up. The state of the cluster is `mixed` from the first install until the final check clears it. While it is `mixed`, rebalance, table operations, export and import, adding or removing servers, preload and extension changes and a configuration change that needs a restart are refused with `cluster_upgrade_in_progress`; an automatic or manual failover is not.

**The groups that restart.** A group with no synchronous standby is unavailable while its server restarts. The preflight lists them; `--accept-outage` names the groups whose outage you accept. Bulk `INSERT ... SELECT`, `COPY` and rows whose key is not a constant into distributed tables are refused for the length of the run.

**Pauses.** A run never goes on silently. It pauses, with the reason in the detail of its task, when a server is stopped on purpose or does not answer before its install; a helper is busy, refuses the files (`E_HASH`, `E_DEPENDENCIES`, `E_SPACE`, `E_NOT_NEWER`) or an install was interrupted (run `kingres-upgrade-helper recover` as root on that server, then resume); a server does not come back within the wait timeout; the server of the leader is next while another server leads; the final check finds a problem (a version below the target, an instance that does not run, a `check_cluster()` line, an extension at the wrong version); or an extension update fails in a database. A final check that finds only standbys that the leader is still rebuilding waits for them first. After the migration the run is past the point of no return: a failure there pauses the task and never ends or undoes it, and a cancel only records a note. Before the first install a cancel ends the run and puts the routing settings back. A run that stopped with some servers installed is finished by starting a new run to the same target: the servers that already run it are left out. A server that never returns is removed with `server remove` (allowed while the state is `mixed`), and the forced form of `upgrade state clear` then clears the state when every other server is at the target.

**Keys.** The run installs only files whose signed sums a trusted key signed. The project key is shipped in the package. A new key is added with an endorsement signed by a trusted key, or without one, and then it stays pending until root adds it on each server. A key is not retired while a run goes on. The design is in [ADR 0035](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/adr/0035-a-cluster-upgrade-takes-its-package-from-github-releases-or-an-upload-and-starts-only-at-an-administrators-request.md) to [ADR 0039](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/adr/0039-the-key-set-is-files-owned-by-root-and-a-key-is-endorsed-by-a-signed-statement.md); see [[Architecture Decisions]].

**What is and is not proven.** The step list, the backend and the console page are built and have passed the cluster tests of the run on PostgreSQL 18 and 19; the guide still lists a manual run against the real GitHub releases (on a cluster of two or more servers) as the owner's own test. There is no atomic visibility mode in the code, so that step has nothing to restore. The container variant of the upgrade is not built in 0.3.0.

## Sources

- [kingres/docs/guide/upgrade.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/upgrade.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/packaging/README.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/dev/releases.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_shard/README.md)
- [contrib/kingres_shard/kingres_shard.control](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_shard/kingres_shard.control)
- [contrib/kingres_shard/kingres_shard--0.8--0.9.sql](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_shard/kingres_shard--0.8--0.9.sql)
- [contrib/kingres_ledger/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_ledger/README.md)
- [contrib/kingres_ledger/kingres_ledger--0.1--0.3.sql](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_ledger/kingres_ledger--0.1--0.3.sql)
- [contrib/kingres_columnar/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_columnar/README.md)
- [contrib/kingres_columnar/kingres_columnar--0.1--0.2.sql](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_columnar/kingres_columnar--0.1--0.2.sql)
- [contrib/kingres_timepart/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_timepart/README.md)
- [contrib/kingres_timepart/kingres_timepart--0.2--0.3.sql](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_timepart/kingres_timepart--0.2--0.3.sql)
- [contrib/kingres_sketch/kingres_sketch.control](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/contrib/kingres_sketch/kingres_sketch.control)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/control-plane/README.md)
