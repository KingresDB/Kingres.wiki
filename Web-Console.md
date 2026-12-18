# Web Console

The web console (the "panel") is a single-page application written with Vue 3, TypeScript and Vite. It is a client of the REST API in `kingres/api/openapi.yaml` ([[REST API Reference]]) and of nothing else ([ADR 0017](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0017-vue-for-the-web-panel.md) chose Vue; the Go backend and the OpenAPI-first contract are unchanged from ADR 0016). `kingresd` embeds the production build and serves it on every node, so every server has a console ([ADR 0014](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0014-one-package-panel-on-every-node.md)). See [[Control Plane and REST API]].

A tour with a screenshot of every area of the console of release 0.5.0 is on [[Console Tour]].

Status: the console is part of the first release, 0.1.0, published on 2026-11-28, and of every release since (the current one is 0.5.3, 2026-12-19). It follows the REST contract of its release, 0.59.0 (398 operations) in 0.5.3, 0.58.0 (398 operations) in 0.5.2, 0.57.0 (397 operations) in 0.5.1, 0.56.0 (397 operations) in 0.5.0, 0.54.0 (358 operations) in 0.4.1, 0.53.0 in 0.4.0, 0.42.0 (257 operations) in 0.3.1, 0.41.0 in 0.3.0, 0.37.0 (199 operations) in 0.2.2 and 0.2.3 and 0.34.0 (178 operations) in 0.1.0: the generated types and the operation table are checked against the contract by `npm run api:check`. Phase 3 (panel) was independently reviewed twice; the pages added later (failover, ledger, configuration, analytics, transfers) were checked against the server code by their authors. The end-to-end script that drives a real `kingresd` has not been run against a current cluster; the README says so.

## Signing in and roles

The first run of a node (state `uninitialized`) shows the setup wizard; after that every server shows the sign-in page. You sign in with a PostgreSQL role that has `LOGIN` and belongs to a cluster role. **A session belongs to the server that created it**: a client signs in once per server, and a restart of that server ends the session. The sign-in page says so. If the system database is stopped, the console explains how to start the instance (for example with `pg_ctl start`) or to restart `kingresd`.

Navigation and buttons follow the cluster role (`kingres_admin`, `kingres_ops`, `kingres_readonly`, `kingres_stats`; admin includes ops, ops includes readonly, readonly includes stats). A page whose operation the role may not call is not offered; a button the role may not use is disabled with its reason. The dashboard needs only the stats role, so a metrics-only account has a landing page. Values the server does not know are shown as "n/a", never as 0.

## Changed in 0.5.3

The console of 0.5.3 is the result of a review of every page and action ([[Release Notes]]). The screenshots of [[Console Tour]] are still those of 0.5.0.

- **An action that waits for a step offers it.** The page says why the action waits (it was often only the tooltip of a disabled button) and offers the step to a role that may take it; a lower role is told which role takes it. The offer is a link to the exact tab or section, or the step in place: adding the first backup repository from "Switch backup on", creating a mirror's missing target database from its guide, turning a Warm-up part on, draining or failing over a server from "Remove server", restarting the instances a configuration change waits for, turning sharding or the ledger of a database on. A refusal of the server that names such a step shows the same link.
- **The way back.** The page of the step shows "Back to <page>" until the person returns, also across its tabs. A link out of a dialog of creation or edit (a database, a drain, the replica count, a backup schedule, a backup repository) reopens the dialog with what was typed (the Databases, Database, Servers, Server, Replication and Backup pages do). It is kept in memory only, for 30 minutes at most, dropped at sign-out, and never with a password, a key or an acknowledgement: every field named like one is asked again, and the dialog says so.
- **Available at once.** After a step is taken, the page that waited for it shows the action as available (six steps left a stale answer for up to a minute, such as the replica count in "Create database").
- **Asks first.** Deleting or activating an LDAP bind password, discarding a staged secret, cancelling a failover or a task of a table, and leaving a table out of a mirror ask for confirmation; buttons cannot send twice; refused pauses and resumes of an incoming transfer are shown. Resume, roll back and take over of a restore are offered only for a restore whose task is paused.
- **Other fixes.** Alert links that led to the wrong page, fix links shown to a role that could not open them, the Servers and Replication pages that jumped back at every poll, links to Settings offered to `kingres_ops`, a sign-out on the Security page that read the stored secrets once more, and swallowed errors. The side menu marks the list of a detail page, the browser tab names the database or table, a link to a section moves the keyboard focus there, Enter sends a dialog, and the "not allowed" page names the page and the role it needs. New calls: the upgrade check and fetch settings, retiring a release key, changing the secrets of a CDC source, taking over a restore, reading the backup catalogue again.

## Changed in 0.5.2

The console of 0.5.2 calls the reads and operations it did not call before ([[Release Notes]]). The screenshots of [[Console Tour]] are still those of 0.5.0.

- **Replication** shows the history of failovers (each opens its report). The banner and the title of the failover card say "Switchover of server X" for a planned switchover, and a shard group is "Shard group N" in the failover dialogs, plan tables and restore plans.
- **Upgrade.** The page uploads the files of a release for a cluster that cannot reach GitHub (the sums and their notes first, each file in resumable chunks; Pause, a broken connection and the end of the session go on from the offset the server holds; a name that is not a release file name or a file above 1 GiB is refused before a byte is sent), restores the preferred primaries while the cluster is mixed, and does not offer the release already running.
- **Databases and extensions.** A database lists its installed extensions and plans the removal of one; database snapshots, table snapshots, anchor targets and entries of the extension registry open their details; an LDAP bind secret is checked on the servers.
- **Mirrors and connections.** The page of a mirror of a source that is not PostgreSQL acknowledges a changed driver ("Acknowledge driver") and goes on from the restored position after a restore of the target; "Edit settings" of a mirror that is a draft, ready or paused and "Edit" of a connection to another server are new (the password is asked again when the host, the port or the user changes). An outgoing live transfer sets the sequences on the target and rotates its replication password.
- **Ledger and backup.** "Start a new epoch" of the aggregate log of a database (a box where the name is typed to confirm); the Backups tab lists the lineages and loads further pages.
- **Other.** Alerts filter by severity; focus goes to the field to fix after a refused sign-in or setup; the Security page opens for `kingres_ops`; the servers, snapshots and schemas no longer poll at a fixed rate through an outage; the read rate of a restore estimate is rounded by the server.

## Changed in 0.5.1

Two walkthroughs of the console of 0.5.0 with a real browser found the defects below; each is fixed with a test. The screenshots of [[Console Tour]] are still those of 0.5.0.

- **Backup.** The Repositories tab showed no table and logged "object is not iterable" because `GET /backup/repositories` answered `lastProbe` as the whole probe document instead of the list of servers that the contract promises (the answer is now the list, and the tab ignores a shape it does not know). With backup off, "Latest runs" no longer shows a loading skeleton for ever and no "Switch backup off" card is offered; **Take a backup** offers a full backup while no full backup exists; a repository with a missing directory says "The directory ... does not exist" in words; the warning `repository_on_data_disk` and the state detail of a repository are sentences, not codes; the estimate of a restore plan shows its rates rounded; the restore form of a table or a database offers the groups as a choice when the cluster has several; the refusal of a restore plan names the field plainly and marks it.
- **Upgrade.** The notes of a release are shown by a small safe reader in a box that scrolls (they were raw, unwrapped Markdown); the page of a cluster of containers with no operator offers no fetch and no checks and shows the manual steps and the version each server runs; a banner on every page says not to start a rebalance, a move or an operation on the extensions while the servers run different versions (state `mixed`).
- **Extensions.** The Extensions tab of a database whose extensions cannot be switched for the same reason (sharding off) says that reason once above the table; the extensions of KingresDB itself can be updated from the tab (issue 90).
- **Mirrors.** The wizard refuses a target database that does not exist and accepts a database that SQL made when the person may list those databases; the Servers card says calmly that the package `kingres-cdc` is needed for MySQL, MariaDB, SQL Server, Oracle and DB2 (PostgreSQL mirrors do not need it); the step list no longer numbers each step twice; deleting a mirror from its own page goes back to the list; the pages no longer ask for `/cdc/sources` and `/cdc/servers` while mirroring is off.
- **Servers and failover.** Add server and Join no longer offer a server group that the server refuses (the group is chosen on the page of the server); the dialog of the planned switch-over says "Group to switch over" and names the group like the other pages; the standby select of the fail-over dialog shows its recommended choice at once; "Restore preferred primaries" is blocked with "Every group is already on its preferred server." when no group is away; the Rebalance and Workbench lists leave out the private database of an incoming transfer.
- **Appearance and accessibility.** Every table of the Warm-up page, the extension table of Configuration and the recipient table of the CA escrow are styled; inputs without a class look like the others; missing spaces in banners, task steps and lease text are restored; the rules table of Network access fits the page at 1440 pixels; the search button is named by its visible text (`Search`) and keeps the longer words as its `title` (axe reported `label-content-name-mismatch` on every page); a rebalance that moved buckets without knowing their size says "size not known".
- **Configuration.** The edit dialog of a setting shows the number only in the value field with the unit select on `MB`.

## New in 0.5.0

The console of 0.5.0 (contract 0.56.0) has a new design and shorter workflows. Nothing is fetched from outside: icons and type are part of the bundle. The screenshots of [[Console Tour]] are taken from the 0.5.0 image; this page lists what changed.

- **Design.** New colour tokens for the light and the dark theme (a contrast of at least 4.5 to 1, kept and tested), larger radii, calmer shadows, drawn line icons instead of text glyphs in the status badges and the menu, skeleton placeholders and empty states with an icon and the next action, softer dialogs, tabs and page headers, and a **drawer menu** on narrow screens.
- **The top bar** shows the health of the cluster and the number of running tasks on every page.
- **Search and shortcuts.** A search for pages, databases and servers (Ctrl+K, Cmd+K or `/`); `g` plus a letter goes to a page; `?` lists the shortcuts; `Esc` closes a dialog or the search. The one-character shortcuts (`g`, `/` and `?`) can be turned off in the shortcut list (the choice is kept in that browser only).
- **Toasts** when a task that was started in a closed dialog ends; **copy buttons** for the server address, the database name and fingerprints; a **link from an alert** to the page that deals with it; **remembered filters** of the Alerts and Tasks pages; and a **list of next steps** on the dashboard of a new cluster.
- **Mirrors** (change data capture, [[Change Data Capture]]): the page Mirrors (route `mirrors`, in the Cluster scope), the detail page of a mirror (`mirrors/:id`: actions, tables, journal, truncate panel and the note about a reference table) and the cutover page (`mirrors/:id/cutover`), the sources and the settings, the list of servers with their package and drivers, and the set-up assistant of a mirror. For a Db2 source step 3 of the set-up has the field of the **heartbeat table**. The console reads the report of the preflight as the server writes it (a list of items).
- **Live transfer**: the live-transfer page lists incoming transfers and has the assistant for them ([[Live Transfer]]): read the source, choose the tables, start, watch the report, cut over and finish; pause and resume.
- **Roles**: the role dialog accepts a ready SCRAM-SHA-256 verifier ([[Migrating from PostgreSQL]]).
- **Replication**: the lease says "Enforced by server X", "Watched only (decided by server X)" or "Enforcement not known" ([[High Availability]]). The Workbench starts on the first managed database and the Dashboard clock line has its space (issue 82).
- **Extensions**: "Make it on the other servers" for an extension that exists on some servers only (issue 79); the untrusted-language confirmation ([[Optional Packages and Images]]).


## Changed in 0.4.1

The console of 0.4.1 (contract 0.54.0) fixes the defects of the console check of 0.4.0; the list by page is in "What 0.4.1 changed on the pages" of [[Console Tour]]. New in it: the field for the target addresses in the start dialog of a live transfer ([[Live Transfer]]), the sentence for `no_cluster_role` at sign-in, the failover readiness of every group on the Replication page, the resources of every server, the percent of the task of a rebalance on both pages, and "Applied revision per server" for every server. A read of a dead server that answers 409 `server_unreachable` is not polled again, and a read that keeps failing is asked for at growing intervals up to one minute.

## New in 0.4.0

The console of 0.4.0 (contract 0.53.0) adds:

- **Backup** (`/backup`): tabs Overview (with the card "Archiving needs a restart of N instances"), Repositories (add a directory or an S3 bucket, set the keys, check the key sheet, probe), Archive, Backups (the chain, verify now), Restore (a table, a database, an instance, the cluster, with the plan and the typed confirmation), Schedules and restore points, and Settings. While the feature is off only the overview and the settings answer ([[Backup Restore and PITR]]).
- **Clone and snapshots**: the Clone and Snapshots tabs of a database, the Snapshots panel of a table page, the orphan snapshots on the Databases page, and the settings group "Clone and snapshots" ([[Clone and Snapshots]]).
- **Databases not managed by the control plane**: a band on the Databases page with an **Adopt** button and the adoption dialog with its checks ([[Adopting a Database]]).
- **Atomic visibility** (`/databases/:name/atomic-visibility`): the stages, the reasons a stage is refused and the kill switch ([[Atomic Visibility]]).
- **Stored secrets**: a tab of the Security page with the state of every secret on every server ([[Credential Store]]). **Trusted table owners**: a card with the roles, whether each still exists and can log in, and the audit.
- **Live transfer**: Settings, "Outgoing transfers", with the connections and "Start a push" ([[Live Transfer]]). **Ledger**: witnesses, the notary and epochs.
- **Upgrade** page: text for a cluster of images, where the upgrade is the operator's ([[Kubernetes]]). The footer links to the OpenAPI document of the server.

## Pages

The navigation has a **Cluster** scope and a **This server** scope. The routes and page files are in `kingres/web/src/router` and `kingres/web/src/pages`.

| Page | Route | What it does |
|---|---|---|
| Setup wizard | `/setup` | Create a new cluster or join an existing one. Shows the fingerprint of this server, lets you pin the fingerprint of the other server, and follows the setup task through `GET /setup/state`. See [[Cluster Setup]] |
| Sign in | `/login` | Role name and password |
| Dashboard | `/dashboard` | Counts of servers and databases, servers that need attention or whose data is unreachable, charts of the last hour, open alerts and recent tasks |
| Servers, Server | `/servers`, `/servers/:id` | List with status; add a server; server groups; the weight of a server; drain a server with a preview (and return it to service); per server: group, placement, certificate and first contact, leases of the primaries on it, instances, buckets by database; failover and other actions |
| Databases, Database | `/databases`, `/databases/:name` | Tabs of a database: Overview, Extensions, Clone and Snapshots (0.4.0). A band lists the databases that the control plane does not manage, with an **Adopt** button (0.4.0). Create a database (sharding mode for rows, schemas or both, bucket count, ledger, durability), edit mutable settings, drop with type-the-name confirmation; per database the tables, the distributed schemas (distribute, move, make local), distributing a table, turning on the ledger, approximate aggregates, and the export and import of a database. A transfers panel lists the staged exports and uploads and has the dialogs for the CSV export and import of a table. Transfers are off until the cluster setting `dataTransfer.enabled` is on |
| Atomic visibility | `/databases/:name/atomic-visibility` | **New in 0.4.0.** The stage of atomic visibility of one database (`off`, `record`, `observe`, `enforce`; one stage up at a time), the readiness of every node, what blocks the next stage and the cluster-wide kill switch. Off by default. See [[Atomic Visibility]] |
| Table | `/databases/:name/tables/:schema/:table` | The table lifecycle: distribute (also with the related tables that foreign keys link, in one task), change the distribution, make the table ordinary again, partitions (create, attach, detach, drop), the storage (row or columnar) with a preview, the time-partitioning policy with its plan and runs, a badge for the long operation that runs on the table, and (0.4.0) the Snapshots panel of the table ([[Clone and Snapshots]]) |
| Shards | `/shards` | Bucket map of a sharded database, moving and orphan buckets, splitting a bucket (with a preview), and the distributed schemas per shard group |
| Replication | `/replication` | Last failover; per shard group the primary, standbys, whether a commit waits for a standby, the lease of the primary; failover dialog with plan, progress and report (the dialog of the map group can declare the candidate server lost, `lostServerId`); switchover of a group and of the map group; restore of preferred primaries; the replica count; the settings of automatic failover with its counter and banner. See [[High Availability]] |
| Rebalance | `/rebalance` | Status, options (strategy by bucket count or disk size, threshold, moves per server), preview of the plan with the reason for each move, start, stop, end a stopped run, the automatic mode (off by default) and past reports. Adding a server and rebalancing are two steps. See [[Rebalancing]] |
| Security | `/security` | Tabs: Roles, Access (grants), Network access (the ordered rules, with a dry-run check before saving), Certificate authority (the escrow of the CA key: show, switch on or off, rotate), Stored secrets (0.4.0: the state of every secret on every server, never a value; with the trusted table owners card; see [[Credential Store]]) and Audit log (merged across the servers). See [[Servers Databases and Roles]] |
| Ledger | `/ledger` | Tabs: Overview (status per database, one hash chain per shard group, what is published), Digests, Anchoring, Witnesses and Notary (0.4.0: the witnesses that cosign the aggregate checkpoints, the notary submitter and the epochs of the aggregate log), Client keys, Signing, Publication (since 0.2.1: "Scheduled audit" with its settings, state, "Audit now" and the acknowledgement of an altered finding, and the reports of the ledger checks); dialogs for a bundle and for acknowledging a diverged chain. See [[Ledger]], [[Ledger Signing and Publication]], [[Ledger Anchoring]] |
| Backup | `/backup` | **New in 0.4.0.** Tabs: Overview, Repositories, Archive, Backups, Schedules and restore points, Restore and Settings. Off until an administrator switches it on; while it is off only the overview and the settings answer. See [[Backup Restore and PITR]] |
| Query workbench | `/workbench` | Runs one SQL statement as the signed-in role in a chosen database, with a row limit and a time limit; cancel while running; shows the plan summary of a distributed statement |
| Tasks | `/tasks` | Long-running operations with steps, details and cancel. They continue if you close the page |
| Alerts | `/alerts` | Conditions that need attention, with acknowledge; says when only some servers answered. See [[Monitoring and Alerts]] |
| Logs | `/logs` | Log lines of all servers, newest first; `/this-server/logs` shows the local ones only |
| Settings | `/settings` | Cluster settings: default replica count, default durability, automatic failover (timeout, maximum count), concurrent moves, turning on sharding or the ledger for the whole cluster (permanent, confirmed), the analytics setting that lets owners who are not superusers convert tables, the data transfer settings (on or off, retention, largest file, staging quota) and, from 0.4.0, the clone and snapshot settings (three parts, each off until turned on) and the outgoing live transfers (connections and "Start a push"; [[Live Transfer]]) |
| Extensions | `/settings/extensions` | The registry of extensions (what is bundled, listed or refused), the preload libraries and their history; installs and removals are made per database on the Extensions tab of a database. See [[Extensions]] |
| Upgrade | `/settings/upgrade` | **In release 0.3.0; not in 0.2.x.** The rolling upgrade of the cluster (phase 19, contract 0.39.0): the cluster state and the version of every server, the newest release, the settings of the check, fetching or uploading a release, the preflight, starting, following, pausing, resuming and cancelling a run, the release keys, and the actions after a stop. A banner shows while the cluster is mixed (servers on two versions). In 0.4.0, for a cluster whose servers run from container images (Kubernetes), the page says that the operator manages the upgrade and does not start it; the run is started by changing the resource ([[Kubernetes]]). See [[Upgrades]] |
| Warm-up | `/warmup` | **In release 0.3.0; not in 0.2.x.** Phase 20, contract 0.41.0, **off until an administrator switches it on** (the master switch and one switch per part). Tabs: Overview, Tables (warm tables with the share in memory per instance and a budget preview), Servers (the memory advice, which only stages, and the move of the WAL), Runs, Next pass, Automatic prewarm (with the stop), Databases and Settings. See [[Memory and Warm-up]] |
| Configuration | `/configuration` | PostgreSQL parameters from the console (phase 13): tabs Parameters, Changes (history and revert), Time (clocks and time zones) and Extensions (whether `kingres_columnar` and `pg_stat_statements` are preloaded on every server; the install state of an extension in a database is not shown). Changing is for administrators. See [[Configuration]] |
| This server, Local logs | `/this-server`, `/this-server/logs` | Fingerprint of this server, services, instances (start, stop, restart), resources (CPU, memory, disks), leave cluster; the log lines of this server only |
| Not allowed, Not found | `/forbidden`, any other path | Shown when the role may not open a page, or the address is unknown |

A configuration change is previewed, then applied as a task with a step per server; a parameter that needs a restart is shown as pending. A failover dialog first shows the plan (a dry run), the blockers and what could be lost, and asks for an explicit decision before data could be lost.

## Try it without a server

```
cd kingres/web
npm ci
npm run dev        # http://localhost:5173 with an in-memory mock API
```

Sign in with `admin`, `ops`, `viewer` or `metrics` and the password `demo-password`. The mock cluster has three servers, a map group, three shard groups and two databases. `npm run dev:backend` uses a proxy to a real `kingresd` at `127.0.0.1:8091`. URL switches such as `?mock=uninitialized`, `?mock=hostile` and `?unsupported=listAlerts` show the first-run wizard, hostile names and the "not available on this server version" state. Further switches (`?rebalance=...`, `?failover=...`) exercise refusals, failed runs and blockers.

## Tests

- `npm test` (Vitest and Testing Library against the mock, about 15 seconds): problem messages, task polling, roles, wizard, pages, accessibility with axe, hostile names, session reset, a contract check that the mock covers every operation, and the contrast of the colour tokens.
- `npm run test:browser`: a real Chrome or Edge for layout at 1366, 683 and 320 px, keyboard use, axe, and the production build under the content security policy.
- `npm run typecheck`, `npm run lint`, `npm run api:check` (generated types match the contract), `npm run brand:check`.
- An end-to-end run against a real `kingresd` is described in the README.

The panel has been independently reviewed ([web panel](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-14-web-panel.md), [0.5](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-15-web-panel-0.5.md)). See [[Testing Strategy]].

## Known limits

From the README: the SQL editor is a plain textarea, the replication page is a table, not a graph, and charts are simple SVG lines without zoom or tooltips. The workbench has no read-only mode because the API has none; it says "Mode: read-write". A statement cannot be cancelled after a reload because its id is not kept, and a cancel goes to the server that started the statement. Database or table names `.` and `..` cannot be opened by address. The ledger summary of a database says "Last check passed", never "verified". A lease is shown as the answering server knows it; the console never says a primary is safe because a lease is held. `GET /databases`, `/servers`, `/server-groups` and the instance list are not paginated. The ledger check `anchors` is not built, so the console cannot start it (see [[Ledger Anchoring]] and [[Limitations and Known Issues]]).

## What the server must send

The server must serve `index.html` for every path that is not a file and does not start with `/api/`, send the security headers and a content security policy (no inline script or style), and set the session cookie with the attributes in [[Security Model]]. These rules are tested on the server side.

## Sources

- [kingres/web/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/web/README.md)
- [kingres/web/src/router/index.ts](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/web/src/router/index.ts)
- [kingres/web/DEPENDENCIES.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/web/DEPENDENCIES.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/openapi.yaml)
- [kingres/docs/adr/0014-one-package-panel-on-every-node.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0014-one-package-panel-on-every-node.md)
- [kingres/docs/adr/0016-go-backend-react-frontend-openapi-first.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0016-go-backend-react-frontend-openapi-first.md)
- [kingres/docs/adr/0017-vue-for-the-web-panel.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0017-vue-for-the-web-panel.md)
- [kingres/docs/reviews/2026-11-14-web-panel.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-14-web-panel.md)
- [kingres/docs/reviews/2026-11-15-web-panel-0.5.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-15-web-panel-0.5.md)
