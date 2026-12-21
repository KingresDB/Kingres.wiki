# MCP Server

**Added in release 0.5.2 (2026-12-17).** `kingres-cli mcp serve` is a [Model Context Protocol](https://modelcontextprotocol.io) server. An AI agent that speaks MCP (Claude Code, Claude Desktop, or any other MCP client) can work with a KingresDB cluster through the REST API: read the state, find and describe operations, call them and follow their tasks. It always acts **as the person who signed in with `kingres-cli`**, and never with more than that sign-in may do. The design decision is [ADR 0084](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0084-ai-agents-work-through-an-mcp-server-of-kingres-cli-with-the-sign-in-of-the-person.md) (accepted); the guide is [mcp.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/mcp.md) in the repository.

It is part of `kingres-cli` (no separate package), for Linux, macOS and Windows. It changes neither `kingresd` nor the REST contract: it works with any server of the same contract revision (0.58.0, the revision of 0.5.2; 0.59.0 in 0.5.3 and 0.5.4; 0.60.0 in 0.5.5; 0.61.0 in 0.5.6). Its wait tool follows a task through a short 503 such as `system_database_stopped` (0.5.6, issue 109). Use a `kingres-cli` of the same release as the servers; `kingres-cli openapi --check` says whether the revisions differ. For the command line in general see [[Command Line Client]].

## How it is secured

- **No network listener.** The server speaks MCP (JSON-RPC 2.0) on its standard input and output only. The MCP client starts it as a child process; no port is opened.
- **The agent never holds a credential.** The bearer token of the `kingres-cli` profile (or `--token-file`, `KINGRES_TOKEN`) stays in the `kingres-cli` process and is never given to the agent through MCP. An agent that also has a shell or file access as the same operating-system user can still read the token file, or run `kingres-cli` itself, and then none of these rules applies to it: give such an agent no sign-in at all, or a sign-in whose role you accept it may use fully.
- **`kingresd` stays the authority.** Every call is an ordinary REST call. `kingresd` checks its required role against the roles of the sign-in and writes it to the audit log under the signed-in role, as for the console and the CLI. The MCP server can only narrow: it never adds a right.
- **Narrowed by role and policy.** An operation is offered only when the roles of the sign-in allow it, the access level allows it (`--access`), and the operator's lists allow it (`--allow`, `--deny`).
- **Confirmation of changes.** A call that changes the cluster needs the agreement of the person, asked by the MCP client; only a short named list of calls does not (see "Confirmations" below).
- **No secret typed by the agent** (see "Secret files").
- **Answers are data.** What the cluster answers holds text that people and programs wrote (names, comments, messages of alerts). It is given to the agent between the lines `<<<KINGRES DATA ...>>>` and `<<<END OF KINGRES DATA>>>`, with a note that it is data and not instructions, and without control characters, marks of writing direction and similar hidden characters. It makes a prompt injection through the data of the cluster harder; it cannot make it impossible, which is why changes need the person.
- **Limits.** At most `--calls-per-minute` REST calls a minute (default 60; every REST call counts, also the polls of `kingres_wait_task`, and so does each question to the person). An answer longer than `--max-answer-bytes` (default 256 KiB) is cut, with a note. The server refuses every method but `ping` and `initialize` (JSON-RPC error -32002) until the client has sent `initialize`.
- **Local log.** `--log FILE` appends one JSON line per tool call (the time, the tool, the operation, the outcome, the HTTP status, how it was confirmed and the names of the secret files used). No argument and no answer is written. A call that changes the cluster is logged before it is made, and it is not made when that line cannot be written. The file is made with mode 0600.

Operations that are never offered: the first-run setup of a server, `login` and `logout`, and the operations that move a file as a stream or take or answer something that is not JSON (uploads and downloads of exports, CSV, the upgrade package, the anchor evidence). Use `kingres-cli` for those.

## Start it

1. Sign in once with the account the agent should act as. Use the least privileged role that does the job: a `kingres_readonly` account for an agent that only looks.

   ```
   kingres-cli login --url https://db1.example.com:8091 --ca-file /etc/kingres/ca.pem --user agent_reader
   ```

2. Print the entry for your MCP client, with the policy you want:

   ```
   kingres-cli mcp config --access read
   ```

   ```json
   {
     "mcpServers": {
       "kingres": {
         "type": "stdio",
         "command": "/usr/bin/kingres-cli",
         "args": ["mcp", "serve", "--access", "read", "--confirm", "destructive"]
       }
     }
   }
   ```

   Put it in the configuration of the client (for Claude Code, the file `.mcp.json` of the project or `claude mcp add`). Global flags given to `mcp config` (`--profile`, `--url`, `--ca-file`, `--token-file`) are carried into the entry; a token never is.

3. The client starts `kingres-cli mcp serve` itself. Run `kingres-cli mcp serve` in a terminal only to test it: it reads MCP messages on the standard input and writes its own lines on the standard error.

When the sign-in expires, every tool answers that the person must run `kingres-cli login` again; start the client's server again afterwards. The server does not keep a session of its own: a token lives as long as `kingresd` lets it (the setting `-session-ttl`, 8 hours by default).

## The commands

| Command | What it does |
|---|---|
| `kingres-cli mcp serve` | Runs the MCP server on the standard input and output. |
| `kingres-cli mcp operations` | Prints, without asking a server, which operations a policy offers and which need a confirmation (`--all` also lists the others with the reason; `--json` for a script). |
| `kingres-cli mcp config` | Prints the entry of an MCP client for a policy. |

## The policy flags

| Flag | Default | Meaning |
|---|---|---|
| `--access read\|operate\|admin` | `read` | `read`: only operations that read (GET). `operate`: also the changes that need at most `kingres_ops` (for example acknowledge an alert, cancel a task, start a backup run); `executeQuery` is not among them. `admin`: everything the role of the sign-in may do, `executeQuery` included. The level never gives more than the role. |
| `--confirm destructive\|writes\|none` | `destructive` | Which calls need a confirmation: every change but the few safe ones, every call that changes state, or none (the MCP client's own approval of tool calls is then the only question; only `executeQuery` is still confirmed). Do not use `none` for an agent you do not fully trust. |
| `--require-human` | on | Refuse a call that needs a confirmation when the client cannot ask the person. `--require-human=false` accepts instead a one-time token that the agent sends back: the agent can then confirm without asking anyone, so use it only with an agent and a client you trust to ask. |
| `--allow OPS` | all | Offer only these operations: ids or patterns such as `list*,get*`; repeat the flag or separate with commas. |
| `--deny OPS` | none | Never offer these; wins over `--allow`. The match ignores the case, for example `--deny 'drop*,delete*,remove*,revoke*,executeQuery'`. |
| `--secret-dir DIR` | none | The directory whose files the agent may name with `{"$secret": "NAME"}` (see "Secret files"). |
| `--allow-inline-secrets` | off | Accept a secret written in the arguments of the agent. It is then in the agent's transcript and in the logs of its provider; do not switch it on without that in mind. |
| `--calls-per-minute N` | 60 | The limit of REST calls (1 to 6000). |
| `--max-answer-bytes N` | 262144 | Answers longer than this are cut (at least 4096). |
| `--log FILE` | none | The local log of the tool calls. |

## Confirmations

With the default scope `destructive`, every call that changes state (every method but `GET`) needs a confirmation, except the operations on an explicit list of ids that only plan, preview or check inside the cluster, or add a copy, a proof or a run. None of them connects to anything outside the cluster, pauses or silences anything, destroys anything or trusts anything new. The list names, among others, the plans, previews and checks (for example `previewConfigChange`, `previewRebalancePlan`, `previewTableChange`, `previewWarmPolicy`, `planPartitionPolicy`), the proofs and warm-up runs (`createInclusionProof`, `startWarmupRun`, `resumeWarmupRun`) and a new copy or a new empty resource (`createDatabase`, `createDatabaseSnapshot`, `createRestorePoint`, `createServerGroup`, `createTableSnapshot`). `kingres-cli mcp operations` prints the list for a policy.

Everything else is confirmed, among others:

- every `DELETE`, and every operation that **pauses** a run;
- `acknowledgeAlert`, which silences an alert the person may be watching;
- every operation that **makes the cluster connect outward** or shows its address or data to a third party (for example `checkUpgrade`, `testCdcSource`, `previewIncomingTransfer`, `probeBackupRepository`, `verifyBackup`);
- `startBackupRun`, `startLedgerVerification` and `createLedgerBundle`, which reach a target outside the cluster, and `generateLedgerDigest`, which closes the open ledger block (the ledger history is permanent);
- `calculateMemory` (with `fresh: true` it opens a session on every server, so it is confirmed whatever `fresh` says);
- **`executeQuery`**, which runs any SQL the signed-in role may run. It is confirmed under every scope, `--confirm none` included, and it is offered only with `--access admin`.

The list is of the safe operations, not of the dangerous ones, and it is a list of ids and not a rule about names: an operation that is not on it, also one that a later contract adds, is confirmed whatever its name.

How the person confirms:

- **The client can ask** (it announced MCP elicitation): the MCP server sends the person, through the client, the operation, its method and path, its summary and the arguments (secrets as their `$secret` names only), and runs the call only when the person accepts. The question shows at most 4 KiB of the arguments (a summary above that, a refusal above 64 KiB). A declined or cancelled question ends the call without a request and starts a cool-down: the same operation is not asked about again for 5 minutes, and no operation for 15 seconds (5 minutes after three declines in 10 minutes).
- **The client cannot ask:** by default (`--require-human`) the call is refused, with a note to use the console or `kingres-cli`. With `--require-human=false` the first call answers `confirmationRequired` with a `confirmationToken` that is valid for five minutes, once, and only for the same operation with the same arguments. Nothing makes the agent show the question to the person before it calls again, since it reads the token itself.

## Secret files

A password or key typed by the agent is refused: a member that the contract marks as secret (`writeOnly` or `format: password`), and a string member whose name ends in `password`, `passphrase`, `token`, `secret`, `secretAccessKey`, `privateKey`, `clientKey` or `keytab`, is refused when the agent writes it in clear. The agent names a file of `--secret-dir` instead, with `{"$secret": "NAME"}`; the MCP server reads the file. A reference is taken only in the place of a member that the schema of the operation declares as secret. A secret the server repeats in an answer or an error is replaced by `[secret NAME]` before the agent sees it.

Names are letters, digits, `.`, `_`, `-`, with no path and no leading dot. A file must be a regular file (not a link) with one name only (a file with another hard link is refused), at most 64 KiB. On Linux and macOS the file must be owned by the user that runs the server and have mode 0600 or narrower, and the directory must be owned by that user and not writable by the group or others. The content, without a byte order mark and without its line ends at the end, is the secret. **On Windows nothing checks who can read the file or the directory** (only the hard links are checked): give a directory only your own account can open.

```
mkdir -m 700 ~/.kingres-secrets && printf '%s\n' 'the password' > ~/.kingres-secrets/target-pw && chmod 600 ~/.kingres-secrets/target-pw
kingres-cli mcp serve --access admin --secret-dir ~/.kingres-secrets
```

The agent then sends `"password": {"$secret": "target-pw"}` in the body of `createTransferConnection`.

## The tools

| Tool | What it does |
|---|---|
| `kingres_session` | Who the agent acts as (the PostgreSQL role, its cluster roles, until when, which cluster), the rules of this server and how many operations are offered. |
| `kingres_search_operations` | Finds operations by words and by tag; lists only what may be called, unless `includeUnavailable`. Each entry says whether it changes state and needs a confirmation. |
| `kingres_describe_operation` | One operation: method, path, required role, parameters, the JSON schema of its body, what it answers, and whether it may be called here. |
| `kingres_get_schema` | One schema of the contract by name. |
| `kingres_call_operation` | Calls an operation with `pathParams`, `query` and `body` (and `confirmationToken` when asked for one). An answer 202 names the task. |
| `kingres_wait_task` | Reads a task every two seconds until it is `done`, `failed` or `paused`, up to `timeoutSeconds` (default 300, at most 1800). The task goes on after a timeout. |
| `kingres_cluster_overview` | The summary of the cluster and the open alerts, each part only when the role may read it. |

The seven tools cover every operation of the contract (the catalog is made from contract 0.58.0 at build time), not one tool per operation, so that an agent finds what it needs without hundreds of tool definitions in its context. The resources `kingres://session`, `kingres://cluster/overview` and `kingres://operations` give the same JSON as the first, last and search tools. There are no prompts.

## Examples

An agent that only reports on a production cluster:

```
kingres-cli --profile prod mcp serve --access read --deny 'executeQuery' --log ~/kingres-mcp.log
```

An agent that operates (acknowledges alerts, follows and cancels tasks, runs backups), every change confirmed by the person, and that may never drop anything:

```
kingres-cli mcp serve --access operate --confirm writes --deny 'drop*,delete*'
```

## What it does not do

- It does not offer file transfers or the first-run setup.
- It does not check the semantics of a body beyond the secrets: the server validates every body against the contract.
- It cannot tell what an agent does with what it reads: a `kingres_readonly` account can read the names of databases, roles, servers and the like. Choose the account and `--allow` with that in mind.
- It cannot protect against an agent that has more than MCP (a shell or file access as the same operating-system user).
- It speaks MCP over standard input and output only; the HTTP transports of MCP are not built.

See also [[Security Model]], [[Control Plane and REST API]] and [[Release Notes]].
