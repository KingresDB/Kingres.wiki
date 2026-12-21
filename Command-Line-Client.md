# Command Line Client

`kingres-cli` is the command-line client of the KingresDB REST API. **It is part of release 0.2.0 (2026-11-30); it is not in 0.1.0 or 0.1.1.** From 0.2.0 it is in the Debian package as `/usr/bin/kingres-cli` (with the man page `kingres-cli(1)`), in the container image, and in the RPM, and it builds for Windows and macOS with `go build ./cmd/kingres-cli` in `kingres/control-plane` (no package is made for them). Until then, use the REST API ([[REST API Reference]]) or the console ([[Web Console]]).

It calls only the REST API that the console uses. Everything it does is subject to the cluster roles of the signed-in PostgreSQL role and is written to the audit log ([[Security Model]], [[Control Plane and REST API]]). It is one static binary with the standard library only (plus `golang.org/x/term` for the password prompt). The reference is the [README of `kingres-cli`](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/cmd/kingres-cli/README.md); the operator guide, section 2a, shows it in use.

## First steps

```
kingres-cli login --url https://db1.example.com:8091 --ca-file /etc/kingres/ca.pem --user root_admin
kingres-cli cluster status
kingres-cli server list
kingres-cli database create sales --sharded --buckets 64 --wait
kingres-cli table distribute sales/public.orders --column customer_id --wait
```

`kingres-cli help` lists the groups of commands (session, cluster, servers, databases, schemas and tables, rebalance and buckets, failover, tasks, alerts and audit, configuration, ledger, transfers, roles, this server, `query`), and `kingres-cli help COMMAND` gives the arguments and flags of one. A table is written `DATABASE/SCHEMA.TABLE`.

## What it does

- **Login with profiles and TLS trust.** `login` asks for the password on the terminal, or reads it from `--password-file` (`-` is standard input) or `KINGRES_PASSWORD`. The answer is a bearer token kept in a per-user config file (`kingres/cli.json` in the user config directory), never the password. The file is written atomically and is private to the user (mode 0600 on Linux and macOS, an access list for the current user on Windows). `--profile NAME` keeps several clusters side by side. A session belongs to the server that issued it; if that server is down, sign in again with `--url` of another server.
- **TLS.** (Since 0.5.4 `login` stores a relative `--ca-file` as an absolute path, so a command run in another directory still finds the file.) `--ca-file` adds the CA of the cluster to the system roots, `--server-name` names the certificate to check. There is no flag that turns the check off. Plain `http://` works only for a loopback address; for any other address every command refuses before it sends anything.
- **No secrets on the command line.** A password, a setup token or any other secret is never taken from an argument, so it is not in the process list or the shell history: use a prompt, a file, an environment variable or `@file` and `@-` for a request body.
- **Tables or `--json`.** The default is a table (a list) or a list of fields (one object); a value the server does not know is shown as `-`, never as 0. `--json` prints the answer as it came and nothing else on standard output, so `kingres-cli server list --json | jq` works. Progress and warnings go to standard error. Lists with pages take `--limit`, `--cursor` and `--all`.
- **`--wait` and `--retry`.** An operation that cannot finish within a request answers with a task. `--wait` follows the task until it is done, failed or paused (`--wait-timeout`, default 30 minutes; it never cancels the task); `task wait ID` does the same later. `--retry N` repeats a call that got 503 or 429 with `Retry-After`, for example while a map group fails over. Commands that destroy data (`database drop`, `server remove`, `table undistribute`, `failover abandon`) ask `[y/N]` on a terminal and refuse without one; `--yes` answers for you.
- **Transfers with resume and SHA-256 checks.** `table export --out FILE` starts the export, waits, downloads the file and compares its SHA-256 with the one the server recorded; the file appears under its name only after the check and never replaces an existing file. A download that breaks continues when you run the command again. An upload (`table import`, `database import`, `database validate-archive`) hashes the file, sends it in chunks of 64 MiB, repeats a broken chunk from the offset the server reports, and continues with `--resume-upload ID`. Transfers need HTTPS and the cluster setting `dataTransfer.enabled` ([[Backup Restore and PITR]]).
- **Extensions and the preload list** (since 0.2.0): `extension catalog`, `extension show` (since 0.3.0 with the description of the extension and its conflicts with other extensions), `extension packages`; `database extension list`, `install`, `update`, `remove` and `plan-switch`; `database extension-catalogue` and `database feature-set`; `preload show`, `plan`, `check` and `set`. See [[Extensions]].
- **Paused preload tasks and the instances of a preload change** (since 0.2.1; not in 0.2.0): `task resume` resumes a paused task of the preload change (`POST /tasks/{taskId}/resume`), and `preload servers` shows the instances of each server and whether each runs the cluster list. See [[Extensions]].
- **Ledger checks and the audit of the publication** (since 0.2.1; not in 0.2.0): `ledger check-reports` and `ledger check-report` list and show the stored reports of the ledger checks; `ledger verify --checks anchors` starts a verification with the check `anchors`; `ledger audit` shows the settings and state of the scheduled audit of the publication, `ledger audit-set` changes them, `ledger audit-now` runs an audit at once, and `ledger audit-ack` acknowledges an altered finding (per log with `--shard-group`). See [[Ledger Anchoring]].
- **The rolling upgrade of a cluster** (phase 19; in release 0.3.0, **not in 0.2.x**, contract 0.39.0): `upgrade status`, `upgrade check`, `upgrade settings show` and `set`, `upgrade release list` and `fetch VERSION`, `upgrade upload add`, `show` and `delete` (the chunked upload of release files for a cluster with no way to GitHub), `upgrade preflight VERSION`, `upgrade start VERSION --confirm VERSION --confirm-backup [--accept-outage GROUPS]`, `upgrade show`, `pause`, `resume` and `cancel` for a run, `upgrade state clear` and `restore-primaries`, and `upgrade key list`, `add` and `retire`. The local commands of the helper, which root runs on a server, are not part of this tool. See [[Upgrades]].
- **`api call` for the rest.** `kingres-cli api list [FILTER]` lists every operation of the contract the binary was built from, with the command that calls it. `kingres-cli api call OPERATION --path NAME=VALUE --query NAME=VALUE --data JSON|@file` calls any of them, including the first-run setup of a node and the operations that have no command of their own.

## New commands in 0.4.0

The commands follow the REST contract 0.56.0 in 0.5.0, 0.57.0 in 0.5.1 0.58.0 in 0.5.2 and 0.59.0 in 0.5.3 and 0.5.4; 0.60.0 in 0.5.5; 0.61.0 in 0.5.6 (0.54.0 in 0.4.1). From 0.5.6 `kingres-cli table ledger repair-restored` puts a table of a database restored from a dump under a new ledger chain, and `backup run` is refused with 409 `backup_archive_waiting` until the instances have restarted for archiving. `kingres-cli live-transfer start` has `--target-address` (addresses or networks in CIDR notation, comma separated, at most 16) and `--acknowledge` takes `transfer_role_any_address` for a start without addresses and `wide_target_network` for a wide network ([[Live Transfer]]); a `kingres-cli` built for 0.53.0 has neither, so a script that started a transfer by the plain call is refused by a 0.4.1 server until it adds one of them. The commands of 0.4.0 are: `kingres-cli help GROUP` lists them. A secret is never an argument: it is read from a file (`-` is the standard input) or the environment.

- **Backup and restore** ([[Backup Restore and PITR]]): `backup enable`, `disable`, `status [--local]`, `settings show|set`, `server-settings show|set`; `backup repository list|show|create|create-s3|credentials|check-key|probe`; `backup retention show|set`; `backup lineage list`, `backup list|show|run|expire|verify`, `backup run list|show`; `backup schedule list|show|create|update|delete`; `backup restore-point list|show|create`; `backup catalog rebuild`; `backup restore plan|table|database|instance|cluster|resume|rollback|takeover|cleanup|list|show`. Four commands work on the server with no sign-in, as the service user: `backup archive abandon --local`, `backup summaries off --local`, `backup status --local` and `backup restore rollback-local`.
- **Stored secrets** ([[Credential Store]]): `secret list`, `show`, `discard`, `confirm-rotated` and `rekey`.
- **Trusted table owners** ([[Analytics Extensions]]): `settings trusted-owners list`, `add`, `remove`.
- **Adoption** ([[Adopting a Database]]): `database unmanaged`, `database adopt-check DB` (exit status 7 when the database cannot be adopted) and `database adopt DB` (`--confirm` the name, `--ack CODE` for each warning, `--ledger-mode optIn`, `--durability`, `--owner`).
- **Clone and snapshots** ([[Clone and Snapshots]]): `settings clone-snapshot show|set`; `database clone plan|DB NEW`, `database reopen`, `database snapshot list|show|create|update|delete|orphans|clone|go-back [plan]`; `table snapshot list|plan|create|update|delete|go-back [plan]`.
- **Live transfer** ([[Live Transfer]]): `live-transfer settings`, `enable`, `disable`, `set`, `connection list|show|create|update|delete|test`, `list`, `show`, `start`, `abandon`, `rotate-secret`, `set-sequences`.
- **Atomic visibility** ([[Atomic Visibility]]): `atomic-visibility status DB`, `set DB --mode MODE [--scope autocommit|statements]`, `kill`, `unkill`.
- **The ledger witnesses and notary** ([[Ledger]]): `ledger witness list|add|update|remove|settings|policy`, `ledger notary status|on|off`, `ledger epoch show|start|resend|abandon`, and `ledger trust-file --with-witness-policy --with-notary-policy`.
- **The OpenAPI document:** `kingres-cli openapi [--format yaml|json] [--out FILE] [--check]` fetches the document that the server serves for its own version; `--check` compares its revision with the one the program was built against.
- **Upgrade of a cluster of images:** `upgrade start` refuses a cluster that runs from the container image and says to change the resource ([[Kubernetes]]); `upgrade status` shows the image run and the server it waits for.
- **`cluster status`** counts the open alerts of all servers and says `(partial: no count from SERVER)` when a server did not answer (issue 66).

## New commands in 0.5.0

The commands follow the REST contract 0.56.0. The authority is `kingres-cli --help` of the tag and the [README of kingres-cli](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/cmd/kingres-cli/README.md); I did not run the help for this page.

- **`kingres-cli cdc`** (change data capture, [[Change Data Capture]]; off until `cdc enable`): `cdc settings`, `enable`, `disable`, `set`; `cdc source list|show|create|update|delete|test` (a password is read from `--password-file`, keys and certificates from files, never from an argument); `cdc mirror list|show|create|update|delete|preflight|start|pause|resume|stop|resnapshot|repair-guard|resume-after-restore|release` and `cdc mirror settings get|set`; `cdc table list|retry|exclude|apply-truncate`; `cdc events`; `cdc servers`; `cdc driver confirm`; `cdc cutover plan|run|cancel|show`; `cdc finish`. `cdc mirror create` and `update` take `--heartbeat-table SCHEMA.TABLE` and `--heartbeat-seconds` for a Db2 source. The commands that end or change a mirror ask for a typed confirmation ("stop the mirror", "copy the tables again", "repair the guard", "release the tables", "the writers of the source are stopped", "finish the mirror: this cannot be undone"), or take `--yes`.
- **`kingres-cli live-transfer`** gains the incoming commands `preview-incoming`, `start-incoming`, `report`, `cutover`, `pause` and `resume` ([[Live Transfer]]).
- **`kingres-cli role create --password-verifier-file`** and the new **`kingres-cli role update`** (a ready SCRAM-SHA-256 verifier, so that a migrated role keeps its password; [[Migrating from PostgreSQL]]).
- **`kingres-cli cluster topology`** has the columns `lease enforced` and `enforced by`.
- **`kingres-cli upgrade upload add`** sends the signed checksum parts first ([[Upgrades]]).
- **`kingres-cli config set jit on`** switches JIT on after the `kingres-jit` package is installed, and `kingres-cli database extension install ... --acknowledge-untrusted-language ID --reason TEXT` switches an untrusted language on ([[Optional Packages and Images]]).


## Changed in 0.5.2

**Read the Breaking list before you upgrade scripts** ([[Upgrades]]). The command line follows contract 0.58.0.

**Confirmations: the nine older commands (scripts keep working in 0.5.2).** Nine commands that destroy or hand over something now ask `[y/N]` on a terminal: `backup expire`, `schema undistribute`, `export delete`, `upload delete`, `upgrade upload delete`, `server failover`, `server drain`, `failover restore-primaries` and `upgrade state restore-primaries`; so does `api call` for an operation that may change the cluster (not a GET, not a dry run). Without a terminal and without `--yes` they do not refuse: they run and print one warning line to standard error that **from release 0.6.0 they will need `--yes`** when not run in a terminal. `--yes` answers the question and silences the warning; `--dry-run` asks nothing. Add `--yes` to such scripts now. `task cancel` and `atomic-visibility kill` (the emergency switch) ask nothing.

**The new commands that destroy something** (for example `ledger signing-key create`, `retire` and `revoke`, `ca-escrow set` and `rotate`) refuse without a terminal and without `--yes` from the start.

**Commands for the administration that had none.** 41 new commands cover operations that were reachable only with `api call`:

- **Grants:** `grant create`, `grant revoke` (asks first), `grant apply-template` (`readOnly`, `readWrite` or `owner`).
- **Databases and tables:** `database update` and `database approximate-aggregates show` and `set`; `table partition create`, `attach`, `detach`, `drop`, `storage`; `table storage`; `table preview-change`; the time-partitioning policy (`table partition-policy show`, `set`, `remove`, `plan`, `run`, `runs`, `run-show`); `table ledger enable` (asks first: a table cannot leave the ledger) and `table signature-policy`.
- **Ledger:** `ledger signing-key create`, `retire`, `revoke`; `ledger client-key register`, `revoke`; `ledger anchor-target show`, `create`, `update`, `delete` (credentials are read only from `--credentials-file`, a new kind of flag that refuses an inline value); `ledger bundle create [--include-anchors]`; `ledger aggregate`; `ledger settings-set`; `ledger upgrade-extension`; `ledger acknowledge-divergence`.
- **Certificates:** `server certificates renew` and `revoke` (asks first); `ca-escrow show`, `set` and `rotate`.
- **AI agents:** `mcp serve`, `mcp operations` and `mcp config` ([[MCP Server]]).

The flags follow the contract (a partition bound is the text after `FOR VALUES`, durations of a policy are ISO 8601, the confirmations the server requires are sent for you). The operations still without a command are the first-run setup, the node-local pages, the log search and charts, and two downloads; `kingres-cli api list` and `api call` reach every operation.

**Changes a script can see.** The column headers of `query` keep the case of the SQL column names (use `--json`). In `table list` the storage column shows the access method (`partitioned` with a count for a partitioned table) instead of JSON, and in `cluster status` the servers row reads `live 1, draining 1`. A required `--acknowledge-*` flag given as `=false` (also in `--data`) is refused with a usage error and exit code 2. The query flags that the contract types as booleans or integers check their value (`--changed true` still works) and a number flag refuses NaN and infinities. `logout` ends only the token in use (`KINGRES_TOKEN` or `--token-file` when one is given), leaves the session stored in the profile and says so. `ledger proof --out` refuses to overwrite a file unless `--force` is given. A config file owned by a user other than the current one and not by root (or a symlink to one) is refused on Unix, with the way out named (`--config`, `KINGRES_CONFIG`, chown).

**Fixes.** `--data null` no longer stops the program with a Go panic; `database update` and `ledger settings-set` say that nothing was given when neither a flag nor `--data` is; `network set` keeps the TLS requirement unless `--tls-required` is given; `config restart`, `table distribute`, `bucket split`, `rebalance plan`, `server failover` and six listing commands can send the options the contract has; a 401, a timeout or a refusal that needs HTTPS says the remedy; `api call` says when an answer is larger than it reads instead of cutting it; a password or token file written by a Windows tool (byte order mark, or UTF-16) is read as its text; `--token-file` is read up to 64 KiB; `warmup policy set` sends only the options given, so `--priority 200` no longer un-pauses a table.

## Changed in 0.5.1

- **`kingres-cli server add` has no `--group` flag any more.** The server has always refused a group on add and join (422 `unsupported`), and the example and the field description of `AddServerRequest` in the contract now say that `serverGroup` must be null. Add the server, then set its group with `kingres-cli server update <server> --group <name>` (`updateServer`). A script that passed `--group` fails with an unknown-flag error from this `kingres-cli` on ([[Upgrades]]).
- The command line follows contract 0.57.0; `upgrade status` also says `mixed` when the servers run different versions and no run was recorded.

## Authentication and packages (0.3.0)

`network set` replaces the complete rule list (with the new methods and options); `server packages` shows the build options and optional packages of every server; `role create --external-auth` makes a role without a password verifier; `ldap-secret` stores, activates, shows, lists and deletes the bind password of LDAP search and bind (the password is read from a file of mode 0600, from `-` or from the environment, never from an argument); `extension install` has flags for an untrusted language (`--acknowledge-untrusted-language`, `--reason`).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | other failure |
| 2 | usage error |
| 3 | cannot connect, or the TLS certificate is not trusted |
| 4 | not signed in, bad credentials, expired session (401) |
| 5 | not allowed for the role (403) |
| 6 | not found (404, 410) |
| 7 | conflict with the current state (409) |
| 8 | request rejected as wrong or impossible (400, 413, 416, 422) |
| 9 | server unavailable or rate limited (429, 503, 5xx) |
| 10 | the task ended failed, or is paused and waits for an operator (`--wait`) |
| 11 | `--wait-timeout` ran out; the task goes on |
| 12 | interrupted (Ctrl-C), or "continue?" was answered no |

The codes are stable: a value is never reused for another meaning.

## Keeping it in step with the REST API (for whoever changes the API)

The rule of the project is that every change of the REST API goes through the contract and also gets its command in the CLI. The code is `kingres/control-plane/internal/cli` and `cmd/kingres-cli`, in the module of the control plane. The CLI names an operation by its `operationId` and builds the request from the generated operation table `internal/contract`, so it never copies a method or a path. When an operation is added, renamed or changed in `kingres/api/openapi.yaml`:

1. Bump the contract version and run `go generate ./internal/contract`.
2. Run `go test ./internal/cli`. The coverage test `TestEveryOperationIsCoveredOrListed` fails for every new operation until it has a command (a `Spec` in `internal/cli/commands.go`) or is listed in `notCovered` in `internal/cli/coverage.go` with a reason (it is then reached with `api call`).
3. `TestSpecsMatchTheContract` checks every command against the contract: that its arguments fill exactly the path parameters, and that the query parameters, request members and table columns exist in the schemas.
4. Add the case to `TestBodiesAndQueries` and, for a new table, a golden file. A secret member is a `Secret` and is read from a file, the environment or a prompt, never from a flag.
5. A change of an exit code is a change of the interface: it needs a new value.

The tests run against a fake server; `TestCLIEndToEnd` in `internal/clustertest` runs the main commands against a real three-server cluster over HTTPS.

## Limits

A session belongs to the server that issued it, no package is made for Windows or macOS (the binary builds there), and there is no shell completion yet ([[Limitations and Known Issues]]).
