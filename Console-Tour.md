# Console Tour

A tour of the KingresDB web console in release **0.4.0**, one screenshot per area; release 0.4.1 changed the texts and data of some pages (see "What 0.4.1 changed on the pages" below) and the screenshots were not retaken. For the reference of every page, route and role see [[Web Console]]; for installing and creating the first cluster see [[Cluster Setup]].

The screenshots were made with the published image `kingres/kingres:0.4.0-pg18`, started as the three-node development cluster of the project (`kingres/packaging/docker/compose.yaml`): three servers, `kingres-1` to `kingres-3`, joined into one cluster named `demo` (each in a server group of its own, `rack-a` to `rack-c`). The sample data is invented: a database `shop` with sharding on (128 buckets, synchronous durability, ledger mode opt-in per table), the distributed tables `customers`, `orders` and `order_items` (colocated on one hash column), the reference table `products`, the table `audit_events` under the ledger, and a few roles (`maria_hosseini`, `tom_baker`, `li_wei`, `app_shop`). Beside it are a second sharded database `inventory` with its clone `inventory_staging`, and `legacy_crm`, a database that was made with SQL and that the control plane does not manage yet. The pages were captured in a browser window of 1440 x 900 pixels with the light theme; the console follows the theme of the system, and the dark theme is shown once. A value the server does not know is shown as "n/a" (for example the sizes and the resources of a server in this small demo), never as 0. Where a page is longer than the window, the screenshot is scrolled to the part that is meant.

Backup and restore, warm-up, clone and snapshot and the other features that are new since release 0.2.2 are switched on in the demo so that their pages show something; they are off by default in a new cluster. Contents: [Sign in](#sign-in), [Dashboard](#dashboard), [Servers](#servers), [Databases](#databases), [Adopting a database](#adopting-a-database), [Clone and snapshots](#clone-and-snapshots), [Shards](#shards), [Replication](#replication), [Rebalance](#rebalance), [Security](#security), [Ledger](#ledger), [Backup and restore](#backup-and-restore), [Warm-up](#warm-up), [Atomic visibility](#atomic-visibility), [Query workbench](#query-workbench), [Tasks and alerts](#tasks-and-alerts), [Logs](#logs), [Settings](#settings), [Upgrade](#upgrade), [Extensions](#extensions), [Configuration](#configuration), [This server](#this-server).

## What 0.4.1 changed on the pages

The screenshots below are those of 0.4.0 and were not retaken for 0.4.1. Where 0.4.1 changed what a page shows (the notes are on [[Release Notes]]):

- **Sign-in:** a PostgreSQL role that is in no cluster role is told so (403 `no_cluster_role`, with a sentence that names the four cluster roles) instead of "user name or password is not correct".
- **Dashboard:** an alert of a kind that has no title of its own is shown as the kind written as a sentence, not the raw kind; the warning about the place of the secrets key is raised only when a sealed file exists, so a new cluster no longer opens with three warnings and a banner; the Dashboard is first in the menu. With a server dead, the cluster overview counts the buckets of its groups as unavailable and the health is `degraded` (not `healthy`) when groups have fewer standbys than the replica count.
- **Servers:** the list and the page of a server show its resources (CPU, memory, data file system) for every server that answers within 5 seconds; `sizeBytes` of a server stays empty. The table pages of a cluster with a dead server are no longer slow.
- **Replication:** the failover readiness of every group is shown (the text "This server does not report failover readiness (it is an older revision)" is gone), the failover dialog lists the standbys, the plans show the state of each candidate standby, and the lease text no longer says "the group has no standby" for a group that lists one.
- **Rebalance and Tasks:** one percentage for a run on both pages; a drain says how many moved buckets wait for the removal of their old copy and when the last one is due; Cancel and Stop rebalance work during the waits.
- **Security, network access:** "Applied revision per server" lists every server with its revision, and a server that the status does not name is shown as "Not reported".
- **Ledger:** the status shows the publication and anchoring state (off, ok or diverged; none, ok, behind or failed); the Ledger page of a database without a ledger no longer has an accessibility fault.
- **Backup:** a partial run is shown as partial, a repository code is a sentence that points to the checkbox, a backup run without a restore point ends with a warning that it cannot be the base of a cluster restore, and the restart notes say what happens in 0.4.0 and later instead of "Failover is not available yet".
- **Live transfer:** the start dialog has a field for the target addresses (`targetAddresses`; [[Live Transfer]]).
- **Upgrade page:** "Managed by the Kubernetes operator" is shown only for servers that report it, and "Container image" replaces a package platform for an image.
- **Warm-up:** the "Next pass" tab shows the warm tables after the first reading of every instance (it said "No warm table" before).
- **Cosmetics and over http:** one form "Fail over" for the action, a scroll shadow on a table that scrolls, and Export CSV, Import CSV, Export database and Validate an archive are disabled with the reason on a console opened over http.

## Sign in

![The sign-in page](images/console/login.png)

Every server of a cluster serves its own console, and you sign in with a PostgreSQL role that has `LOGIN` and a cluster role. A sign-in belongs to the server that issued it: another server of the cluster needs its own sign-in. A node that is not yet part of a cluster shows the setup wizard instead, where you create a cluster or join an existing one with the one-time setup token of the node ([[Cluster Setup]]). The footer of every page names the version of the server and links to the licence, the source code and, since 0.4.0, to **API description (OpenAPI)**: a server serves the OpenAPI document of its own version (`GET /api/v1/openapi.yaml`), so the contract you read is the one the server keeps. See [[REST API Reference]].

## Dashboard

![The dashboard with the health of the cluster and the charts of the last hour](images/console/dashboard.png)

The landing page. The cards show the health of the cluster and the version of its bucket map, how many servers are live, suspect or dead, the buckets that are under-replicated, unavailable, moving or orphan, the open alerts by severity (counted over all servers; before 0.4.0 the count was always 0), the manager leader and the state of automatic failover. The bar above the page says how many alerts are open. Below the cards are charts of the last hour (CPU, transactions per second, replication lag, memory). Only the stats role is needed to see it; the cards that need a higher role are hidden for lower roles.

![The dashboard in the dark theme](images/console/dashboard-dark.png)

The theme switch in the top bar cycles between the system theme, light and dark. The top bar also shows the cluster name, the signed-in user with the cluster role, and the sign-out button.

## Servers

![The list of servers](images/console/servers.png)

Every server of the cluster with its status (live, suspect, dead), server group, the instances it runs (primary or standby of which shard group), the number of buckets as primary and as replica, its weight, version, uptime and the expiry of its certificate. Here an administrator adds a server (the address and the setup token of the new machine), drains or removes one, changes its weight, restores the preferred primaries, and creates server groups (racks or zones; the primary and the standbys of one shard group never share a group).

![The failover dialog of a server](images/console/failover-dialog.png)

The Failover button of a server opens the dialog of a failover: graceful (hand over without loss; the server must be live) or hard (the server is down; commits that reached no standby can be lost), the groups to fail over and the standby to promote in each. The dialog then shows a plan (a dry run) with its blockers and what could be lost, and nothing changes until you confirm. See [[High Availability]].

![The detail page of one server](images/console/server-detail.png)

One server in detail: status, buckets, data size and uptime, its server group, whether it should hold buckets (the first step to empty a server before it is removed), its certificate and the fingerprint recorded at first contact, the leases of the primaries on it, its instances and the buckets by database.

## Databases

![The list of databases](images/console/databases.png)

The databases of the cluster with their status, owner, sharding (off, or on with the number of buckets), replication and durability, ledger mode, size and number of tables. An administrator creates a database here (sharding, bucket count, durability, ledger mode) or imports one. The blue panel at the top lists the databases that SQL made and that the control plane does not manage (here `legacy_crm`): see the next section. The panel at the bottom is the place for the export and import of tables; transfers are off until the cluster setting is switched on, and the page says so.

![One database with its schemas and tables](images/console/database-detail.png)

One database: general data (owner, encoding, collation, size), sharding and replication (sharding can be turned on later but never off; the bucket count is fixed at creation), the ledger mode and a link to the ledger. Below are the approximate aggregates of the analytics extensions, the schemas (a schema can be distributed as a whole) and the tables with their class (distributed, reference, ledger, local), storage format and distribution column. Each table has the actions that apply to it: distribute, enable the ledger, convert the storage, time partitioning, and the CSV export and import. The buttons at the top are the export and the validation of an archive, **Atomic visibility** (see [below](#atomic-visibility)), editing the settings and dropping the database; the tabs are Overview, Extensions, Clone and Snapshots.

![A distributed table](images/console/table-distributed.png)

A table of the database: its class, storage and distribution (here a hash of `customer_id` in 128 buckets, colocation group 1), the last change, its snapshots, its columns and its partitions. From here the table is distributed, its distribution changed, or it is made an ordinary table again.

![A table under the ledger](images/console/table-ledger.png)

A table under the ledger shows its ledger mode (here append only) and its home shard group. The ledger of a table cannot be removed later.

## Adopting a database

![The dialog that adopts a database](images/console/adopt-dialog.png)

New in 0.4.0. A database that was made with SQL (here `legacy_crm`, made with `CREATE DATABASE`) is listed on the Databases page as not managed, and its settings, the approximate aggregates and the table ledger do not work until it is adopted. **Adopt** opens a dialog that first says what was found: which checks refuse the adoption (none here), what is only for your information (the locale, the servers on which the database does not exist, what choosing the ledger would install) and then the choices: the ledger mode, the durability and the owner. Adopting moves no data and creates no database on any server; the registration is removed only by dropping the database through the control plane. See [[Adopting a Database]].

## Clone and snapshots

![The Clone tab of a database](images/console/database-clone.png)

New in 0.4.0, and off until an administrator switches each part on under Settings (see [below](#settings)). The Clone tab of a database makes a copy of it under a new name, with its data or as a structure. The source is closed to every connection while the files are copied, so **Make the plan** first shows what the copy would do on each server and how long the source would stay closed; nothing is done until you confirm. A database that has the ledger extension cannot be cloned. **Reopen the database** puts a database back into service if a failed copy left it closed.

![The Snapshots tab of a database](images/console/database-snapshots.png)

The Snapshots tab keeps named copies of the database on the same servers: take one (after a plan, because the database is closed while its files are copied), go back to one, make a clone from one, change its label or note, or delete it. A snapshot is **not a backup**: a lost disk takes it too. The page shows how many snapshots exist of the allowed number and how much of the disk they may hold.

![The snapshots of a table](images/console/table-snapshots.png)

A table has snapshots of its own, on its detail page: a copy of the rows in the same database, taken without making the writers wait, with **Go back** to restore the rows of a snapshot. Here the reference table `products` has one, taken before a price list import. See [[Clone and Snapshots]].

## Shards

![The bucket map of a sharded database](images/console/shards.png)

Which shard group owns each bucket of a sharded database: one cell is one bucket, coloured by group, with a mark for buckets that are moving or orphan. You choose the database and the colocation group, can highlight one server or find a bucket by number, and see the buckets and the primary and replica sizes per server. Buckets can be split from this page, with a preview.

## Replication

![Standbys, leases and commit rules of every shard group](images/console/replication.png)

For the map group and every shard group: the preferred primary and its health, whether a commit waits for a standby, the lease of the primary, whether the group can fail over, and its instances with state, sync state and lag. Here you change the replica count (the standbys of every group), run a switchover of a group or of the map group, restore the preferred primaries, and follow the last standby task. The settings of automatic failover are on the [Settings](#settings) page.

## Rebalance

![The rebalance page](images/console/rebalance.png)

Adding a server and rebalancing are two steps: a new server holds no buckets until you rebalance. The page shows the status, the options (the strategy by bucket count or by disk size, the threshold, moves per server, the databases to include), a preview of the plan with the reason for each move, the start and stop of a run, the automatic mode (off by default) and the reports of past runs. See [[Rebalancing]].

## Security

![Roles](images/console/security-roles.png)

The Security page has six tabs. Roles lists the PostgreSQL roles with their sign-in state, cluster roles (`kingres_admin`, `kingres_ops`, `kingres_readonly`, `kingres_stats`), memberships and attributes; an administrator creates, edits, disables and drops roles, and the change is made on every shard group. The Access tab holds the grants of tables and schemas.

![Network access](images/console/security-network-access.png)

Network access is the ordered list of rules that decide which clients may connect to the database (the first match wins), with an option to require TLS. Nothing is applied until you review the change and confirm it, and the table below the rules shows the revision applied on every server. Further down are the stored LDAP bind passwords that a search-and-bind rule refers to. The Certificate authority tab manages the escrow of the CA key.

![Stored secrets](images/console/security-stored-secrets.png)

New in 0.4.0: the **Stored secrets** tab is the page of the shared credential store, the one place where KingresDB keeps the secrets it holds for other systems: the access keys and the repository key of backup, the logins of data transfers and the LDAP bind password. The page shows the state of each secret, never the secret, and warns that each server seals its secrets under a key of its own, which lies on the same disk unless a key file outside the data directory is set. Here no secret is stored, because the demo console runs over plain HTTP and the login of a transfer is refused without TLS. See [[Credential Store]].

![The audit log](images/console/security-audit-log.png)

The audit log is merged across the servers and says who did what, when, from where and with what outcome: sign-ins, workbench statements, role and table changes, failovers. It can be filtered by actor, action and outcome. See [[Servers Databases and Roles]] and [[Security Model]].

## Ledger

![The ledger overview of a database](images/console/ledger-overview.png)

The ledger is the tamper-evident history of the tables put under it. The Overview tab shows, per database, the ledger mode, the hash chain of each shard group with its latest block, and the state of the last verification, and starts a verification of the chain (and, optionally, of the publication and of the anchors). The other tabs are Digests, Anchoring, Witnesses, Notary, Client keys, Signing and Publication. See [[Ledger]], [[Ledger Signing and Publication]] and [[Ledger Anchoring]].

![Witnesses of the ledger](images/console/ledger-witnesses.png)

New in 0.4.0 (the multi-node ledger): a witness is a separate service that follows the aggregate checkpoints of the ledger, accepts a new one only when it extends the one it saw before, and cosigns it. The Witnesses tab lists them, shows the policy (the threshold, the maximum age and skew of a cosignature) and the epoch of the aggregate log, and warns when no witness is independent of the operator of the cluster.

![The notary of the ledger](images/console/ledger-notary.png)

The Notary tab is the other new part: a network of validators that agrees on one ordered record of the signed checkpoints. It is off by default; **Turn on** starts the submission. A cluster that does not run a notary needs nothing here and uses only the witnesses.

## Backup and restore

![Archiving waits for a restart](images/console/backup-restart.png)

New in 0.4.0. Backup and restore is switched on in two acts. The first, **Switch backup on**, writes the archive parameters of every instance and reloads them; because PostgreSQL reads `archive_mode` only at a restart, the Overview then shows what must restart and in which order (standbys first, then the primaries, whose groups are down while they restart) and offers **Restart these instances now**; nothing restarts by itself.

![The overview of backup](images/console/backup-overview.png)

Once archiving is active the Overview shows its state, the repositories and the latest runs with their state. A repository is a directory that every server can reach (here a shared volume mounted at the same path on the three servers) or an S3-compatible bucket, optionally encrypted. The list of runs in the screenshot also holds the first attempts of the demo, which failed or were partial until the repository was shared by all three servers; they stay in the history, as every run does.

![The backups](images/console/backup-backups.png)

The Backups tab lists the backups of every group, full and incremental, with their parent, size and state, and **Verify now** for each: a backup counts as good only after a verification (here at the level of the repository; deeper levels also restore into a scratch place and run `pg_verifybackup`). The backup marked `verify_failed` belongs to the first, partial run.

![Schedules and restore points](images/console/backup-schedules.png)

Schedules start full and incremental backups, restore points and the expiry of old backups by a cron expression and a time zone; the restore points of the switch-on are taken every hour here, and a restore point is also taken before and after every run. Below the schedules is the list of restore points, to which a restore can go back.

![The plan of a table restore](images/console/backup-restore-plan.png)

The Restore tab restores a table, a database, an instance or the cluster, back to a restore point or to a time. A table or a database comes back from a scratch instance under a **new name** and nothing that exists is overwritten. **Make the plan** shows, before anything starts, the backups and the WAL segments that are needed (and whether there is a gap), the download, the estimate, the disk space of the scratch restore and what is not restored (owners and grants, functions, sequences, foreign keys, views and more). See [[Backup Restore and PITR]].

## Warm-up

![The overview of Warm-up](images/console/warmup-overview.png)

New in 0.3.0. Warm-up keeps chosen tables in memory. The Overview holds the switches: the master switch (while it is off KingresDB does nothing for Warm-up), the manual warm-up, the automatic prewarm (it shows `pg_prewarm` and lets you end a load that runs), the keeper that warms the chosen tables after a start, a promotion or a move within a budget, the memory advice, and the two switches that are off by default, memory profiles and moving the WAL to its own volume. **Pause all warming** stops every read for a time. Everything is off in a new cluster; the demo has the first five on.

![The warm tables](images/console/warmup-tables.png)

The Tables tab lists the tables marked warm with their priority, their target (the share of the table that should be in memory) and their state, and has **Warm now**, **Pause**, **Edit** and **Remove** for each. A table is marked warm here with **Add a table**. The other tabs are Servers (the memory of each server, the huge pages and the host, a calculator and the advice, and the WAL directory), Runs, Next pass, Automatic prewarm, Databases (Warm-up is switched on per database, which installs `pg_prewarm` and `pg_buffercache`) and Settings.

![The settings of Warm-up](images/console/warmup-settings.png)

The Settings tab holds the limits of reading (the read limit in MB per second, the size and time of a chunk, the lock and statement time-outs and the hours in which warming may run) and the memory budget. See [[Memory and Warm-up]].

## Atomic visibility

![The dialog that changes the stage of atomic visibility](images/console/atomic-visibility-dialog.png)

New in 0.4.0 and off by default. A page of its own, reached from the **Atomic visibility** button of a database, shows the stage of the database, whether the cluster is ready, the kill switch and the node of every shard group. **Change the stage** opens the dialog in the screenshot: the stages are Off, Record (every distributed transaction writes a small evidence row at each group), Observe (statements that read several groups also run the protocol as a shadow and count what it would have done) and Enforce (they read from validated snapshots or fail with a clear error); the dialog says what each step does, and the kill switch takes the database back to Off at once. It is not a global snapshot: write skew across shard groups remains (see [[Atomic Visibility]]). In 0.4.0 and 0.4.1 the sub-title of the page still reads "Phase 8, not released"; the feature is released, and the text is corrected in the next release.

## Query workbench

![The query workbench with a result](images/console/workbench.png)

Runs one SQL statement as the signed-in role in a chosen database, with a row limit and a time limit. It is read-write: statements run for real and are written to the audit log, and a result cut at the row limit does not stop a statement that changes data. The result shows the columns with their types and the time the statement took. Here a join of two colocated distributed tables.

## Tasks and alerts

![The list of tasks](images/console/tasks.png)

Tasks are the long-running operations of the cluster (adding a server, creating a database, distributing a table, standby changes, rebalancing and, since 0.4.0, backups, restores, clones and snapshots). Each has its steps, state and progress, and the Details button shows them; a task continues even if you close the page, and a task that stopped can be cancelled or resumed. A task that failed keeps its reason: here the clone of the ledger database `shop` was refused.

![The list of alerts](images/console/alerts.png)

Alerts are conditions that need attention, with a severity, the subject and a link to the place where it is solved. In this demo the cluster tells that the ledger of the database `shop` is not anchored, because no anchor target is set up, and, once on each server, that the key of the secrets lies beside the files that a backup carries (set `secrets.keyFile` to a file outside the data directory). An alert can be acknowledged. See [[Monitoring and Alerts]].

## Logs

![The logs of all servers filtered by text](images/console/logs.png)

The log lines of all servers, newest first, filtered by minimum level, component, server and text (here the lines that contain "checkpoint"). The page says when only some servers answered. The menu entry Local logs shows the lines of the server you are connected to.

## Settings

![The cluster settings](images/console/settings.png)

Cluster-wide settings: the default replica count and the default durability of new databases, and automatic failover (off by default) with its timeout, the maximum number of automatic failovers and the counter, and what automatic failover needs: at least three servers, a standby for every shard group and a synchronous standby. Further down are the settings for sharding and the ledger of the whole cluster and for the transfer of data.

![Trusted table owners](images/console/settings-trusted-owners.png)

New in 0.4.0: **Trusted table owners**. A conversion of a table between rows and columns, and the runs of a time-partitioning policy, run code of the owner of the table (an index expression, a check, a default) as the service role, which is a superuser, so by default only the tables of superusers are allowed. The list names the roles whose tables are allowed as well; a listed role is trusted together with everyone who can become it. The older global switch below it is deprecated and trusts every role. Below it are the settings of the data transfer (CSV export and import).

![Clone and snapshots](images/console/settings-clone-snapshots.png)

The settings of clone and snapshot, in three parts that are each off by default: the clone of a database (the strategy and the file copy method, the longest time the source may stay closed, the free space to keep and the longest standby replay), the snapshots of a database and the snapshots of a table, with their limits.

![Live transfer](images/console/settings-live-transfer.png)

New in 0.4.0: the settings of the live transfer of a database to another PostgreSQL server (an outgoing push, off by default): how many transfers run at once, how many tables are copied at once, the speed limits, the WAL a slot may hold back, the lag that raises an alert and the life of a finished transfer. The connections to the other servers are kept under Databases, and their logins in the credential store; both need a TLS connection to the console. See [[Live Transfer]].

## Upgrade

![The upgrade page](images/console/upgrade.png)

The servers with their version, platform, whether the upgrade helper is installed and whether their files are verified, the check for a newer release, the release keys and, when every server runs from the container image as in this demo, the card **Managed by the Kubernetes operator**: the upgrade is not started from the console but by changing the version and the image digest in the `KingresCluster` resource, and the operator replaces the pods one at a time, the manager leader's server last. On a cluster of packages the page lists the releases, preflights and starts the upgrade, and can pause, resume and cancel it. See [[Upgrades]] and [[Kubernetes]].

## Extensions

![The extension catalogue](images/console/extensions.png)

The registry of extensions that are bundled with the release and tested with it, with their status, classes and placement, versions for PostgreSQL 18 and 19, whether their files on the servers are verified, and what is known about their compatibility with sharding. The tabs Preload (the libraries every server loads at start) and History belong to the same page; an extension is switched on or off per database on the Extensions tab of that database. See [[Extensions]].

## Configuration

![The PostgreSQL parameters of the servers](images/console/configuration.png)

The PostgreSQL parameters of every server with their value on each of them, the default, the range and where the value comes from. An administrator edits a parameter: the change is previewed, applied as a task with a step per server, kept in the history (tab Changes) and can be reverted; a parameter that needs a restart is shown as pending, and the instances are restarted from here. The tabs Time and Extensions show the clocks and time zones and the preloaded libraries. See [[Configuration]].

## This server

![The page of the server you are connected to](images/console/this-server.png)

The server that answers this console: its state, version, uptime, whether it is the manager leader, the SHA-256 fingerprint of its certificate (which you give to an administrator who joins a new server through this one), its services and its instances with start, stop and restart. The red button leaves the cluster.
