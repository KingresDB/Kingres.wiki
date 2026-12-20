# Console Tour

A tour of the KingresDB web console in release **0.5.4**, one screenshot per area. Release 0.5.0 redesigned the console (two passes) and added the pages for mirrors of other databases, incoming live transfer, step-by-step wizards, search and keyboard shortcuts. Release 0.5.4 gave it a fresher look, a Help button in the head of every page that opens a guide to that page beside it, and "fix in place": when an action waits for a step (for example because data transfer or mirroring is switched off), the console offers that step right where the action waits. Both are shown below in their own sections. For the reference of every page, route and role see [[Web Console]]; for installing and creating the first cluster see [[Cluster Setup]].

The screenshots were made with the release image `kingres/kingres:0.5.4-pg18-cdc` (the same console is in `kingres/kingres:0.5.4-pg18`; the `-cdc` image adds the runner for MySQL, MariaDB and SQL Server mirrors), started as a three-node cluster on Docker: three servers, `kgs-1` to `kgs-3`, joined into one cluster named `demo`, with the panel on HTTPS (a self-signed certificate; the mirror and transfer operations are refused over plain HTTP). The sample data is invented: a database `shop` with sharding on (128 buckets, synchronous durability, ledger mode opt-in per table), the distributed tables `customers`, `orders` and `order_items` (colocated on one hash column), the reference table `products`, the table `audit_events` under the ledger and the plain table `legacy_notes`; a second sharded database `inventory` (ledger off) with its clone `inventory_staging`; `legacy_crm`, a database that was made with SQL and that the control plane does not manage yet; and a few roles (`maria_hosseini`, `tom_baker`, `li_wei`, `app_shop`). A second container with PostgreSQL 17 plays "another server" with the databases `erp` and `warehouse`; it is the source of the mirror `erp-live` (into the database `erp_live`) and of the incoming transfer `warehouse_in`. The pages were captured in a browser window of 1440 pixels width with the light theme (the console follows the theme of the system; the dark theme is shown once). Pages longer than the window were captured with a taller window. A value the server does not know is shown as "n/a", never as 0 (for example the row estimate of a table that was not analysed yet).

Features that are off by default in a new cluster (backup, warm-up, clone and snapshots, live transfer, mirrors, automatic failover) were switched on in the demo so that their pages show something; four of them were switched on in the console itself, with the steps shown in [A blocked action offers its step](#a-blocked-action-offers-its-step). What the demo cannot show is listed at the end.

Contents: [Sign in and first run](#sign-in-and-first-run), [Top bar, search and shortcuts](#top-bar-search-and-shortcuts), [Help beside every page](#help-beside-every-page), [A blocked action offers its step](#a-blocked-action-offers-its-step), [Dashboard](#dashboard), [Servers](#servers), [Databases](#databases), [Tables](#tables), [Mirrors](#mirrors), [Incoming live transfer](#incoming-live-transfer), [Clone and snapshots](#clone-and-snapshots), [Shards](#shards), [Replication](#replication), [Rebalance](#rebalance), [Security](#security), [Ledger](#ledger), [Backup and restore](#backup-and-restore), [Warm-up](#warm-up), [Atomic visibility](#atomic-visibility), [Query workbench](#query-workbench), [Tasks and alerts](#tasks-and-alerts), [Logs](#logs), [Settings](#settings), [Upgrade](#upgrade), [Extensions](#extensions), [Configuration](#configuration), [This server](#this-server), [What the demo does not show](#what-the-demo-does-not-show).

## Sign in and first run

The sign-in page asks for a PostgreSQL role of the cluster. On a server that is not in a cluster yet, the console opens a setup wizard that creates the first cluster (or joins the server to an existing one). The second screenshot below is the dashboard of the new cluster before the first database exists. See [[Cluster Setup]].

![Sign in](images/console/login.png)

![Setup wizard of a new server](images/console/setup-wizard.png)

![Dashboard of a new cluster, before the first database](images/console/dashboard-first-run.png)

## Top bar, search and shortcuts

The top bar of every page shows the name of the cluster, a health pill (healthy, or how many servers are missing), a running-tasks pill that appears while a long operation runs (it links to Tasks), the search, the theme and the signed-in role. A banner under it counts the open alerts (it goes away when every alert is acknowledged or resolved), and a second banner follows a running task with its progress.

Search (Ctrl+K or `/`) finds pages, databases and servers. The key `?` shows the list of keyboard shortcuts: `g` followed by a letter goes to a page (`g d` dashboard, `g s` servers, `g m` mirrors, `g k` backup and so on). The shortcuts of one key can be switched off for a browser.

![Search](images/console/search-palette.png)

![Keyboard shortcuts](images/console/keyboard-shortcuts.png)

![The running-tasks pill and the task banner while a backup runs](images/console/topbar-running-task.png)

## Help beside every page

New in 0.5.4: the head of every page has a **Help** button (the key `h` does the same). It opens a guide to the page beside it: what the page is for, what must be in place first and which role each step needs, the common tasks as numbered steps that name the buttons and tabs of that very page, the terms the page uses, and links to the operator guide. On a page with tabs (Backup, Ledger, Warm-up and others) the section of the open tab comes first. On a wide screen the guide is a side panel that keeps the page usable and stays open from page to page; on a narrow screen it is a sheet.

![Help on the dashboard](images/console/help-dashboard.png)

![Help on Servers](images/console/help-servers.png)

![Help on Databases](images/console/help-databases.png)

![Help on Mirrors](images/console/help-mirrors.png)

![Help on Backup, with the steps of the open tab first](images/console/help-backup.png)

![Help on Security](images/console/help-security.png)

![Help on Ledger](images/console/help-ledger.png)

![Help on Warm-up](images/console/help-warmup.png)

## A blocked action offers its step

New in 0.5.4: when an action is refused or waits because something else is switched off, the page says why and offers the step right there, to a role that may take it (a lower role is told which role takes it). The step is a button that opens a small confirmation: it says what changes and what else happens, and nothing is changed before you confirm. It makes the same request as the Settings page does; a refusal stays in the dialog. The link to the page where the same step is done stays as a second way. These screenshots were taken on the new cluster, before the features were on.

**Data transfer.** "Import database" on the Databases page waits because data transfer is off. The page offers "Turn on data transfer now"; after the confirmation the button of the action is usable.

![Databases: import waits, the step is offered](images/console/fix-databases-offer.png)

![The confirmation: what changes and what else happens](images/console/fix-databases-confirm.png)

![Done: the page reloads what was waiting](images/console/fix-databases-done.png)

**Mirroring.** The Mirrors page lists what a mirror needs, with a check mark for each step that is done and a button for the next one.

![Mirrors: the guide "What a mirror needs"](images/console/fix-mirrors-offer.png)

![Mirrors: mirroring is on, the page opens its tools](images/console/fix-mirrors-done.png)

**Clone and snapshots.** The Clone tab of a database offers to turn on the clone of a database (the same for snapshots of a database and of a table).

![Clone tab: clone is off, the step is offered](images/console/fix-clone-offer.png)

![The confirmation](images/console/fix-clone-confirm.png)

![Done: "Make the plan" can be used](images/console/fix-clone-done.png)

**Warm-up.** The master switch is taken from the page of Warm-up. The part of a database that is still off is reached by a link from the dialog that chooses a table.

![Warm-up is off: the switch is offered](images/console/fix-warmup-offer.png)

![The confirmation](images/console/fix-warmup-confirm.png)

![Done](images/console/fix-warmup-done.png)

![A table cannot be chosen while Warm-up is off for its database: the step is a link](images/console/fix-warmup-database-offer.png)

**Backup.** "Switch backup on" needs a repository. The dialog offers "Add a repository" over itself and returns to the switch-on dialog with the new repository chosen (see [Backup and restore](#backup-and-restore)).

![Switch backup on, with no repository yet](images/console/fix-backup-offer.png)

## Dashboard

The redesigned dashboard opens with four summary cards (cluster health with the replicated buckets, servers live, open alerts, running tasks), four figures (under-replicated and unavailable buckets, the manager leader, automatic failover) and the charts of the last hour. Each card links to the page behind it. The dark theme uses the same layout.

![Dashboard](images/console/dashboard.png)

![Dashboard in the dark theme](images/console/dashboard-dark.png)

## Servers

The servers table is compact: one row per server with its role, state, load and certificate date. The "..." button of a row opens the actions of the server (fail over, drain, renew the certificate, and so on). Below the table are the server groups and the packages and authentication of each server. "Add server" is a three-step dialog: where the new server is, how to check that it is the right one (its setup token and the fingerprint of its certificate), and where it belongs.

![Servers](images/console/servers.png)

![Row menu of a server](images/console/servers-row-menu.png)

![Add server](images/console/servers-add-dialog.png)

![Failover dialog](images/console/failover-dialog.png)

![Server detail](images/console/server-detail.png)

## Databases

The list shows every database with its sharding, ledger mode and size. "Create database" is a form with sections (name, owner, sharding, replication, ledger) that creates the database as a task. A database that was made with SQL outside the control plane is listed as not managed and can be adopted ([[Adopting a Database]]). The detail page has the tabs Overview, Extensions, Clone and Snapshots, and buttons for export, validation of an archive, atomic visibility and the settings.

![Databases](images/console/databases.png)

![Create database](images/console/create-database-dialog.png)

![Adopt a database](images/console/adopt-dialog.png)

![Database detail](images/console/database-detail.png)

## Tables

A table page shows its class (plain, distributed, reference, ledger), size, storage and distribution column, its snapshots, its columns and whether it is kept in memory by Warm-up. A plain table can be distributed with a dialog that explains how the rows are copied (online or blocking), checks the views and keys that stand in the way and shows the plan before it starts.

![A distributed table](images/console/table-distributed.png)

![A ledger table](images/console/table-ledger.png)

![A plain table](images/console/table-plain.png)

![Distribute a table](images/console/distribute-table-dialog.png)

## Mirrors

A mirror is a permanent read-only copy of a database of another server, kept current by change data capture until you cut over. The Mirrors page lists the mirrors with their state and lag. A source is a saved connection to the other server; "Set up a mirror" is a five-step wizard: the source, the tables, the choices (what to do when the source truncates a table, how each table is treated), a check of the source and a review. The target database must exist (the wizard says so and offers to create it). The detail page shows the state, the lag and position, the actions (pause, resume, stop, copy the tables again, repair the guard, release the tables, cut over, and delete a mirror that never started, failed or was stopped) and one row per table with the rows copied and applied. The cutover page plans and carries out the switch of the writers to the cluster.

![Mirrors](images/console/mirrors.png)

![Source of a mirror](images/console/mirror-source-dialog.png)

![Wizard, step 1: the source](images/console/mirror-wizard-1-source.png)

![Wizard, step 2: the tables](images/console/mirror-wizard-2-tables.png)

![Wizard, step 3: the choices](images/console/mirror-wizard-3-choices.png)

![Wizard, step 4: the check](images/console/mirror-wizard-4-check.png)

![Wizard, step 4: the check, acknowledged](images/console/mirror-wizard-4-check-acknowledged.png)

![Wizard, step 5: the review](images/console/mirror-wizard-5-review.png)

![Wizard, step 5: the review, acknowledged](images/console/mirror-wizard-5-review-acknowledged.png)

![A streaming mirror](images/console/mirror-detail.png)

The next screenshot is a mirror that failed in its first step (a table named in the wizard did not exist on the source); a failed mirror can be deleted and set up again.

![A failed mirror](images/console/mirror-detail-failed.png)

![Cutover](images/console/mirror-cutover.png)

See [[Change Data Capture]].

## Incoming live transfer

A database of another PostgreSQL server (15 to 19) is copied into the cluster and follows its changes until the cutover, while the source keeps working. The connection to the other server is saved once (Settings, "Connections to other servers"); "Start an incoming transfer" asks for the connection, the database and the tables (and, for a distributed table, its distribution column, which must be part of the primary key). A transfer in the list has Progress, Cut over, Pause and Abandon. The list in the Settings screenshots below holds two transfers of the same database: the first failed in its prepare step because the column chosen for distribution was not part of the primary key, the second is streaming.

![Connection to another server](images/console/settings-connection-dialog.png)

![Start an incoming transfer](images/console/incoming-transfer-dialog.png)

![Progress of a transfer](images/console/incoming-transfer-progress.png)

See [[Live Transfer]].

## Clone and snapshots

A database can be cloned and snapshotted from the tabs of its page; a table can be snapshotted from its page. Each action shows a plan first (strategy, closed time, disk needed). A snapshot is not a backup. See [[Clone and Snapshots]].

![Clone a database](images/console/database-clone.png)

![Snapshots of a database](images/console/database-snapshots.png)

![Snapshots of a table](images/console/table-snapshots.png)

## Shards

The bucket map shows which shard group owns each bucket of a database and colocation group, with moving and orphan buckets marked, and the buckets per server.

![Shards](images/console/shards.png)

## Replication

The topology of every shard group: its primary, its standbys, their lag and whether they are synchronous. "Restore preferred primaries" is on the Servers page.

![Replication](images/console/replication.png)

## Rebalance

Plans and runs the move of buckets between servers and keeps the reports of earlier runs. See [[Rebalancing]].

![Rebalance](images/console/rebalance.png)

## Security

Tabs: Roles (with the cluster roles and the memberships), Access, Network access (the host-based rules), Certificate authority, Stored secrets and the Audit log. Stored secrets lists the sealed secrets of the credential store, among them the connections of mirrors and transfers (never their values). A secret of a mirror or a transfer is listed on the servers of the map group only, because only they keep it (they can become the manager leader, which runs mirrors and transfers); the page says so under the list. A backup secret is on every server. See [[Credential Store]] and [[Security Model]].

![Roles](images/console/security-roles.png)

![Network access](images/console/security-network-access.png)

![Stored secrets](images/console/security-stored-secrets.png)

![Audit log](images/console/security-audit-log.png)

## Ledger

Tamper-evident history per database: the overview with the state of each hash chain and the verification, then Digests, Anchoring (copies of a digest at an outside place), Witnesses, Notary, Client keys, Signing and Publication. In the demo nothing is anchored, so the page says so. See [[Ledger]], [[Ledger Anchoring]] and [[Ledger Signing and Publication]].

![Ledger overview](images/console/ledger-overview.png)

![Digests](images/console/ledger-digests.png)

![Anchoring](images/console/ledger-anchoring.png)

![Witnesses](images/console/ledger-witnesses.png)

![Notary](images/console/ledger-notary.png)

![Client keys](images/console/ledger-client-keys.png)

![Signing](images/console/ledger-signing.png)

![Publication](images/console/ledger-publication.png)

## Backup and restore

Backup starts with a guide: "Set up backup" walks through switch backup on, repository, schedule, first backup and restore check. The tabs are Overview, Repositories, Archive, Backups, Schedules and restore points, Restore and Settings. Switching backup on needs a repository: the dialog offers "Add a repository" over itself (a directory below the data directory or an S3-compatible bucket, with a recovery sheet for the key that is shown once and checked by typing it back; the sheet is not shown here). It also needs a restart of every instance, which the page shows as a waiting state with the list of instances. Restore plans the work first (restore point, backups, WAL, download size, time) and then restores under a new name; nothing that exists is overwritten. See [[Backup Restore and PITR]].

![Set up backup](images/console/backup-setup-step1.png)

![Add a repository](images/console/backup-repository-dialog.png)

![Switch backup on](images/console/backup-switch-on-dialog.png)

![Waiting for a restart](images/console/backup-restart.png)

![Restart instances](images/console/backup-restart-dialog.png)

![Overview](images/console/backup-overview.png)

![Repositories](images/console/backup-repositories.png)

![Archive](images/console/backup-archive.png)

![Backups](images/console/backup-backups.png)

![Take a backup](images/console/backup-take-dialog.png)

![Schedules and restore points](images/console/backup-schedules.png)

![Add a schedule](images/console/backup-schedule-dialog.png)

![Restore](images/console/backup-restore.png)

![Plan of a restore](images/console/backup-restore-plan.png)

![Backup settings](images/console/backup-settings.png)

## Warm-up

Keeps chosen tables in memory: the switches, the chosen tables, the servers with their memory advice, the runs, the next pass, automatic prewarm, the databases that take part and the settings. Off by default. See [[Memory and Warm-up]].

![Overview](images/console/warmup-overview.png)

![Tables](images/console/warmup-tables.png)

![Servers](images/console/warmup-servers.png)

![Runs](images/console/warmup-runs.png)

![Next pass](images/console/warmup-next-pass.png)

![Automatic prewarm](images/console/warmup-automatic-prewarm.png)

![Databases](images/console/warmup-databases.png)

![Settings](images/console/warmup-settings.png)

## Atomic visibility

Keeps a statement from seeing a distributed transaction on one shard group and not on another. The page shows the stage, the next stage allowed and the state of every node; "Change the stage" explains what each stage costs and what the change does. See [[Atomic Visibility]].

![Atomic visibility](images/console/atomic-visibility.png)

![Change the stage](images/console/atomic-visibility-dialog.png)

## Query workbench

Runs one statement as your own role in a database of the cluster, with a row limit and a timeout. It is read-write and says so; statements are written to the audit log.

![Query workbench](images/console/workbench.png)

## Tasks and alerts

Tasks lists the long operations with their state and progress; they go on if the page is closed. Alerts lists the open alerts with their severity (the page keeps the resolved ones too). See [[Monitoring and Alerts]].

![Tasks](images/console/tasks.png)

![Alerts](images/console/alerts.png)

## Logs

The log of the cluster and, under "This server", of one server. The lines in the demo come from PostgreSQL.

![Logs](images/console/logs.png)

## Settings

Cluster-wide settings in sections: replication, automatic failover, rebalance, features and trusted table owners, data transfer, then ledger anchoring, clone and snapshots, live transfer, mirroring, connections to other servers, and the lists of outgoing and incoming transfers. Every part of a feature has its own switch and limits.

![Settings](images/console/settings.png)

![Trusted table owners](images/console/settings-trusted-owners.png)

![Ledger anchoring](images/console/settings-ledger-anchoring.png)

![Clone and snapshots](images/console/settings-clone-snapshots.png)

![Live transfer](images/console/settings-live-transfer.png)

![Mirroring](images/console/settings-mirroring.png)

![Connections to other servers](images/console/settings-connections.png)

![Outgoing transfers](images/console/settings-outgoing-transfers.png)

![Incoming transfers](images/console/settings-incoming-transfers.png)

## Upgrade

Upgrades the cluster one server at a time from the signed releases of the project: the servers with their version and trusted keys, the check for a newer release, the release keys and the runs. On a cluster that runs from the container image (the demo) the page says that the containers are replaced by hand, one server at a time and the manager leader last, and shows no run. See [[Upgrades]].

![Upgrade](images/console/upgrade.png)

## Extensions

The extensions that the cluster offers, with their versions. This includes the procedural languages `plpython3u` and `plperl`/`plperlu`, next to `pgvector` and the others; an untrusted language can only be created by a superuser. Per-database installation is on the Extensions tab of a database. See [[Extensions]].

![Extensions](images/console/extensions.png)

## Configuration

PostgreSQL parameters of every server, the pending restarts and the history of changes, with a preview before a change is applied. See [[Configuration]].

![Configuration](images/console/configuration.png)

## This server

The server that answered: its instances (start, stop, restart), its resources and its settings, and "Local logs".

![This server](images/console/this-server.png)

![Local logs](images/console/this-server-logs.png)

## What the demo does not show

- Approximate aggregates are not installed in the demo, so that card on the database page says "Off".
- Mirrors of MySQL, MariaDB or SQL Server need the runner (the `-cdc` image, which the demo used); the demo mirrors a PostgreSQL source, which needs no runner.
- Ledger anchoring, witnesses and the notary are not set up (they need outside services), so those pages show their empty or "not anchored" state.
- The upgrade page shows no upgrade run: the demo runs from the container image, which the console does not upgrade, and no newer release exists.
- No failover was carried out; the failover dialog is shown but not confirmed. No cutover of a mirror or transfer was carried out either.
- The steps that need the recovery sheet of a backup repository (adding a repository, checking its key) were taken, but the sheet itself is never shown in a screenshot.
