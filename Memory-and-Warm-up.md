# Memory and Warm-up

How KingresDB uses the memory of a server, how a table can be kept in memory, and what phase 20 of the roadmap built.

> **Released in 0.3.0 (2026-12-05); REST contract 0.41.0.** Phase 20 is in no 0.2.x release: releases up to 0.2.3 have no Warm-up page, no `kingres-cli warmup` command and no WAL directory. It is **off by default and every part of it is a setting**, in a new cluster and in a cluster upgraded from 0.2.x, so a cluster that does not switch it on behaves as before.

The authorities are the chapter 17 of the [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md), the section "Phase 20" of [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md), the design [memory-warmup-phase20.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/memory-warmup-phase20.md) and the ADRs [0047](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0047-tables-are-kept-in-memory-by-warming-them-and-the-feature-is-off-until-an-administrator-switches-it-on.md), [0048](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0048-the-mark-of-a-warm-table-is-a-policy-in-the-system-database-of-the-control-plane.md), [0049](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0049-a-memory-calculator-bounds-the-shared-buffers-of-a-server-by-a-ceiling-of-its-physical-memory.md) , [0050](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0050-kingresd-prepares-the-wal-directory-itself-with-cap-chown-below-a-fixed-list-of-mount-roots.md) (superseded) and [0051](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0051-the-wal-of-a-server-lives-below-one-fixed-root-and-the-service-gets-no-new-access.md).



## What "a table in memory" can mean

PostgreSQL has no in-memory table, and it cannot pin a table in memory: any page in the shared buffers can be evicted when another page needs the buffer. Four things are possible without changing PostgreSQL:

| What | How | Effect |
|---|---|---|
| Warm a table | The function `pg_prewarm` reads its pages into the shared buffers | Reads are answered from memory |
| Keep it warm | Warm it again when pages fell out | The table stays in memory as long as there is room |
| Give it room | The size of the shared buffers | A warm set that does not fit is evicted again |
| Restore after a restart | The automatic prewarm of the library `pg_prewarm` | A restarted server gets its buffers back by itself |

**Writes still reach the disk.** Every commit writes WAL. How long a commit waits for it is the durability level of the database (`async`, `sync`, `syncApply`; see [[Servers Databases and Roles]]). Warming a table changes nothing about that.

KingresDB says "warm", never "pinned" or "in-memory table". It does not use unlogged tables for this (they are refused as distributed and reference tables, are not replicated to a standby and cannot move with a bucket), nor a tablespace on a memory file system (the PostgreSQL documentation warns that losing a tablespace risks the whole cluster), nor an in-memory table access method.

## Before 0.3.0 (release 0.2.3 and earlier; phase 20 changes each of these in 0.3.0)

- **The memory quota** sets `shared_buffers` to a quarter of the quota, `effective_cache_size` to half and `maintenance_work_mem` to a sixteenth (at most 2 GiB). The ratios are fixed. The quota is in effect **per instance**: a server that runs several instances (its own primary and standbys of other groups) has that many pools. The quota is changed on the page This server and applies when the instance is restarted.
- **`pg_prewarm` and `pg_buffercache`** are supported entries of the extension registry ([[Extensions]]). They act on the node they run on, so warming a table today is manual work on every node:
  - A distributed table is, on each node, one partition `<table>_bNNNN` per bucket that the node owns. The partitioned parent has no storage, so the bucket partitions and their indexes are warmed, each with `SELECT pg_prewarm('<relation>')`. A reference table is warmed as a whole on every node.
  - `pg_buffercache` shows what is in the shared buffers of that node.
  - The warmth is lost at a restart, and a standby that is promoted starts cold. After a bucket move the new owner has not warmed the bucket.
- **The automatic prewarm cannot be switched on**: the library `pg_prewarm` is not an allowed preload library.
- **`huge_pages`** cannot be set on the Configuration page (a value the host cannot honour stops the server from starting; see [[Configuration]]). PostgreSQL's default is `try`, so huge pages are used when an operator has reserved them in the operating system.
- **A separate WAL directory** is refused at the setup. The packaged service may write only below `/var/lib/kingres` and holds no capability.

## What is built (release 0.3.0)

The REST contract is 0.41.0 (31 operations under the tag `Warm-up`, four task kinds `memory.run`, `memory.apply`, `warmup.install` and `wal.move`, five alert kinds, twenty audit actions and thirty problem codes, all additive). The console has a **Warm-up** page (next to Configuration) and `kingres-cli` has `warmup ...` commands and `server wal-move`. The operator guide, chapter 17, is the full text; this is a summary.

### Off by default, a master switch and a switch for each part

- **Warm-up is off in a new cluster and in a cluster upgraded from 0.2.x, and while it is off KingresDB does nothing for it**: no job, task, session or statement and no changed setting. An administrator switches it on on the Warm-up page (Overview) or with `kingres-cli warmup enable`; `warmup disable` switches it off.
- Under the **master switch** each part has its own switch, also off: Manual warm-up, Automatic prewarm, Warm tables, Memory advice, Memory profiles and Moving the WAL. The master switch never switches a part on by itself (the WAL move in particular needs its own switch). The switches are read at every request. An operation of a part that is off answers 409 `warmup_disabled`; what lets you get out of something already started (the status, reverting a staged memory change, cancelling or resuming a move) stays reachable.
- **Pause all warming** stops every read for the number of minutes you give; it is not the master switch and ends by itself.
- Nothing restarts by itself. Changed memory values are staged and taken up only by a restart that an administrator starts.

### What the warm-up does

PostgreSQL cannot pin a table, so "warm" means read into the shared buffers with `pg_prewarm` and kept there as far as PostgreSQL allows.

- **Warm tables.** A table is marked in the console as a policy (its indexes and TOAST tables, the newest N partitions of a range-partitioned table, a priority and a target, 95 percent by default). A preview shows its size and the room it leaves in the budget of each instance (half of the shared buffers by default) and a table that does not fit is refused with the figures. The page shows, per instance, how much of the table is in the buffers, read from `pg_buffercache` (a figure not read is shown as not read, never as zero).
- **Manual runs** (`kingres-cli warmup run`) read the tables at a limit of megabytes per second, in slices that give way to user traffic, an unfinished rebalance, bucket move or online table operation, and a lagging standby.
- **The keeper** warms a table again after a start, a promotion or a bucket move and when its share falls below the target; it raises the alerts `warmTableBelowTarget`, `warmBudgetExceeded` and `warmupFailing`.
- **The automatic prewarm** is the library `pg_prewarm` in the preload list. It loads its list at every start, with **no budget, no rate limit and no chunk**, and it holds a lock on a relation while it loads it. It cannot be switched off without a restart; a load that runs can be ended from the page or with `kingres-cli warmup autoprewarm-stop`, and it starts again at the next start.
- **Memory advice and profiles.** The advice computes the quota, the profile and the share of each instance with which the warm tables fit, or says why they cannot. Applying it **stages** the values and changes nothing in a running instance. The profiles are `balanced` (the values of 0.2.0, the default), `cache`, `analytic` and `custom`; the last three are **provisional until measured**. A memory calculator keeps the shared buffers of a server below a ceiling (50 percent of its physical memory by default).
- Switching Warm-up on for a database installs `pg_prewarm` (schema `kingres_warmup`) and `pg_buffercache`; switching off removes nothing.

### The WAL directory and its move

The WAL of the instances of a server can live on a device of its own below one fixed root, `/var/lib/kingres/wal`. The operator mounts the device there; the package puts the ownership right at every start and the service gets no new access. At the setup and at the join a check on the machine names every reason at once (not a mount point, same device as the data, file system not supported, not owned, not empty, too small and others). Every start checks a marker and a token in the directory of the instance.

**The move of an existing server** (the task `wal.move`; the Servers tab of the Warm-up page or `kingres-cli server wal-move`) needs the master switch and the part "WAL move":

- **One instance at a time**, standbys first and the server's own instance last. An instance is stopped, its `pg_wal` is copied with every file synced and then compared, the old directory is renamed, a link is made and the instance is started on the new directory. The old directory is removed when it runs.
- **Guards.** A standby that the primary names as synchronous is taken out of the list just before its stop, and the move waits after the start until it is named again and streams. Before any stop the move measures the WAL rate and the copy rate and is refused with `wal_move_slot_risk` if the slot of a standby could hold more than half of its limit; a slot above three quarters of the limit rolls the move back before the point of no return. Two things are refused: the instance that holds the system database, and the primary of a group with a ready standby (switch over first). A primary of a group without a ready standby is moved only with an explicit acknowledgement of the outage.
- **The point of no return** is the start of the instance on the new directory. Once the stop of an instance has been requested the move is not abandoned: switching Warm-up off does not stop it. **There is no way back into the data directory in this release.**
- **Recovery after a crash.** `kingresd` brings an interrupted move to a safe state at its start, with no leader and no system database: before the point of no return it puts the old directory back and removes the copy, after it it keeps the new directory. A move that was rolled back ends as a failed task with the code `wal_move_rolled_back`.
- **The device not mounted.** An instance whose directory is not what its settings say is **not started**. `kingresd` ends at once with "the WAL directory is not recognised (the device may not be mounted)" and the unit tries again; the alert `walDirectoryUnrecognised` says why, and it clears by itself when the device is mounted. Nothing starts on an empty root.
- **Resume and cancel.** A move paused with `startedWithWarning` (the check after the start failed; the instance keeps running on the new directory) or `stopWaitExceeded` (a shutdown took too long) can be resumed from the console, with `kingres-cli task resume` or `resumeTask`. **Resuming a `startedWithWarning` pause accepts the warning and removes the old directory.** **Cancelling does not keep the old directory either:** past the point of no return nothing is rolled back, and the server finishes the cleanup by itself, after `walMove.orphanMinutes` (10 by default) without a call of the leader or at the next start of `kingresd`. The console and `kingres-cli task resume` say this before the click, so check the cause while the instance runs. A resume is refused with 503 while the server of the move does not answer; the pauses `serverUnreachable` and `claimedByLoop` are resumed by the leader by itself.
- **The guard beside failover (KX005).** While a move is not finished, operations on its instances (start, stop, restart, rebuild, rewind, removal) answer `wal_move_in_progress`, and the exclusion KX005 of the control plane refuses a failover of a group that has a standby on the moving server (409 `operation_in_progress`). KX005 was narrowed during the tests: it looks only at the groups that the failover names, so a failover or switchover of another group runs beside the move.

Other limits of the part: the move goes in one direction only (from the data directory into the root); replacing the device of the root is a manual copy with the service stopped, a procedure no test of this release runs on a real device; every instance of a server shares the one device, so a lagging standby can fill the device of the primary beside it; in a container there is no WAL root in this release.

### What was tested

- The move ran on a **real mount in Docker, on PostgreSQL 18 and 19**, in cluster tests with writers on several entry points: the happy path with a `syncApply` group, a crash of `kingresd` after the point of no return, after the start and during the recovery, and the move switched off during its run. Each passed on both majors (one formation of the test cluster failed once on PostgreSQL 19 before any move and passed on the second run).
- **W-G1:** a move held at the copy of its second instance. A failover of a group with a standby on that server is refused by KX005, a switchover of another group runs to its end beside the move, and when the hold is released every instance is below the root, the standbys stream and no acknowledged row is lost.
- **W-S1:** `kingresd` of the server ended mid-move, so the task pauses. The move does not refuse a failover for its own sake, a switchover of another group runs, and when the server is back the local recovery rolls the move back and a new move ends.
- **W-R1:** a primary moved with the outage acknowledged, `kingresd` ended at the point of no return and started again with the device **not** mounted: nothing starts on the empty root; mounted and started again, the primary runs from the new directory and every acknowledged row is read back through every entry point.
- Also, on a real mount: a device that fails to mount keeps the service down, a file system mounted while the service runs is not seen until the service or its manager is started again, and the capability sets of the unit stay empty. Unit tests with mutants cover the move, the exclusion and the resume on both majors; a cluster run covers the resume of a paused move.
- The design and the code went through three rounds of review.

### What was not measured

- **The downtime of the copy for a WAL of 1, 4 and 16 GiB was not measured** (the test container has 2 GB). The runs were on a nearly empty WAL: the longest pause between two acknowledged rows was 0.6 to 1.3 seconds for a move and 8 to 16 seconds for a switchover under writers. Do not take these as figures for a full WAL.
- The profiles `cache`, `analytic` and `custom` and the default values of the settings are not fixed by measurements; the first measurements were made on a busy machine and are still to be repeated (they are provisional in 0.3.0).
- Not tested: moving a device of the WAL root on real hardware, the operations by request on a held standby of a move (no route names one; the guard is covered by the instance and unit tests), and the container variant (none is built).

## What phase 20 decided

Decided by the project owner on 2026-11-29 and 2026-11-30 (all built, except as stated above):

| Id | Decision |
|---|---|
| M1 | A **Warm-up** section of the console. The cluster itself, server by server, compares the size of the chosen tables with the memory of each server, sets the memory so that they fit, warms the tables and their indexes on every server (standby instances too), and shows the result |
| M2 | **Automatic prewarm**: `pg_prewarm` becomes an allowed preload library |
| M3 | **Warm tables**: a table is marked in the console; a keeper warms it on every server after a start, after a promotion and after the arrival of a bucket, and warms again what fell out; a budget refuses a selection that does not fit; the console shows the share in memory per table and per server |
| M4 | **The memory architecture**: memory profiles instead of the one fixed ratio, huge pages as a checked step, the WAL on a separate device |
| M5 | The feature must not disturb the use of the system: it is managed in the console, it is **off until an administrator switches it on**, and every part of it is a setting |
| M6 | The whole phase ships with release 0.3.0, all four parts, not in stages |
| M7 | The mark of a warm table is stored in the control plane (its system database), not in a catalog of the sharding extension. A table renamed or dropped by SQL is noticed at the next pass of the keeper, not at once |
| M8 | Moving the WAL of an existing server is part of the phase, as the last thing built |
| M9 | The design of the whole phase is written in one document before any code |
| M10 | The move of an existing WAL ships with 0.3.0 without a condition: a fault test of it that fails holds the release back |
| M11 | All four profiles are offered (`balanced`, `cache`, `analytic`, `custom`); the three that are not `balanced` are labelled "provisional until measured". `balanced` is today's values and stays the default |
| M12 | The extensions are installed automatically when an administrator switches Warm-up on for a database: `pg_prewarm` in its own schema with `EXECUTE` revoked from PUBLIC, `pg_buffercache` in one database per instance. The result is shown and audited; switching off does not remove them |
| M13 | A manual warm-up run that loses its manager leader stays paused and is continued with one click; the task engine is not changed |
| M14 | The WAL of the instances of a server lives below one fixed root, `/var/lib/kingres/wal`, and the service gets no new access: no capability, no helper, the sandbox of the unit unchanged. The operator only mounts the device there; the package puts its ownership right at boot and at each start of the service; `kingresd` does everything else. This replaces a first form of the same day (the capability `CAP_CHOWN` below a list of mount roots, ADR 0050), after a review showed the capability reaches further than first thought (ADR 0051) |
| M15 | **A memory calculator with a ceiling per server**: the shared buffers of all instances of a server together take at most a set share of its physical memory, 50 percent by default and never above 60; every memory-changing path of the phase must pass it; a server that is already above the ceiling is shown, not refused and not changed (ADR 0049) |
| M16 | The task engine stays unchanged; a resume that the engine takes too early is retried automatically (an occasional delay of some seconds) |
| M17 | The WAL of the instance that holds the system database of the control plane is never moved in place: a cluster of one server, or one whose map group has no standby, gets a separate WAL for it only at the setup |
| M18 | A switchover is required before the WAL of a primary that has a ready standby is moved |
| M19 to M29 | Decided on 2026-11-30: a preload change is refused for lack of worker slots only for `pg_prewarm`; a recreated table is adopted by one click; unlogged tables are refused; the quota of a server is divided among its instances when an advice is applied; a simple WAL move in 0.3.0; whole tables only; a console button that stops the automatic prewarm; the warm-up runs as the service user with safeguards; an allowlist of file system types for a WAL device; the standbys of groups that wait for apply are not warmed by default; a WAL move is refused when it risks a standby rebuild |

### The rules that follow from M5

The first wordings of some rules promised more than PostgreSQL can deliver. After the reviews of the design they were reworded to what is true:

1. **Off means nothing.** No job, task, session or statement of the feature, and no changed setting; the control plane only reads its own switch. An upgraded cluster behaves as before. The switch is read at the moment of each decision, so a server that becomes the manager leader later cannot act on a stale value.
2. **Every part has its own switch.** Switching off stops starting and reading within about a second; it restarts nothing and removes nothing. It never stops *finishing*: a started apply of memory values or a started move of the WAL is brought to its end. It cannot stop the automatic prewarm, which is PostgreSQL's own worker: only taking the library out of the preload list, with a restart, stops it.
3. **Nothing restarts by itself.** Changed memory values are staged and change nothing on a running instance; they are taken up only at a restart that an administrator starts, and can be reverted before it.
4. **Warming only reads.** No row, plan or result changes. It does cause I/O: its backend may write out dirty pages of other relations when it takes their buffers.
5. **A bounded wait, not none.** Warming takes the lock `ACCESS SHARE` on one relation for one short chunk. A statement that needs an exclusive lock on a table that is being warmed waits, on each node, for at most one chunk (one second at most by default, typically a tenth of that), and the statements queued behind it wait with it. A table whose lock is not free is set aside and tried later.
6. **It gives way.** A limit on the megabytes read per second, and a stop within about a second while a bucket move, a rebalance, a table change, an export, an import or a failover works on the table, or while the standbys lag.
7. **A budget.** Warm tables take at most a set share of the shared buffers of an instance. No call of the feature evicts a page; but reading into a full pool displaces other pages by PostgreSQL's ordinary replacement. The automatic prewarm is not bounded by the budget.
8. **A failure stays inside the feature**: an alert, and no failed statement of a user.
9. **Honest figures.** The console shows the share in memory as read from the buffers, with the age of the reading; a warm table below its target is an alert.
10. **Roles and audit**: every change and every run is recorded.

### What stays true after phase 20

- "Warm" is a strong tendency, not a guarantee: under memory pressure PostgreSQL evicts pages and the keeper brings them back.
- Memory given to warm tables is taken from everything else; the calculator and the ceiling bound it.
- The automatic prewarm, once switched on, loads at every start of an instance without the limits of the keeper, holds a lock on each relation while it loads it, behaves differently on PostgreSQL 18 and 19 when the buffers are full, and cannot be switched off without a restart.
- Switching on the automatic prewarm, a changed quota or profile, and a WAL directory each need a restart of the servers.
- Moving the WAL of an existing server stops that instance for the time of the copy and has no way back after its point of no return. It has its own switch, off by default.
- Every instance of a server shares the one WAL device below `/var/lib/kingres/wal`; if a configured WAL device fails to mount after a reboot, the service of that server does not start until the mount is fixed.
- The profiles other than `balanced` and the default values of the settings are provisional until they are measured on a quiet machine (cold against warm reads, the cost of a warm-up on a write load, the profiles). Phase 17 measures the cluster as a whole.

Open: the ratios of the profiles, after the measurements. The owner has answered every other choice of behaviour (M19 to M29).

## Fixed in 0.5.0: the preload plan and worker slots (issue 77)

In 0.4.1 adding `pg_prewarm` to the preload list was `allowed` in the plan and then refused by the task with `preload_worker_slots`, and after `config apply --set cluster:max_worker_processes=16` the check still read the running value of 8. From 0.5.0 the preload plan has the blocker `preloadWorkerSlots` for every server that would run too few worker slots, and the plan and the check read the value of the next start (the last entry of the configuration files), so one restart applies the staged `max_worker_processes` and the list together.

## Related pages

- [[Status and Roadmap]]
- [[Operations]]
- [[High Availability]]
- [[Command Line Client]]
- [[Configuration]]
- [[Extensions]]
- [[Limitations and Known Issues]]
- [[Architecture Risks and Technical Debt]]

## Sources

- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md), "Phase 20: memory warm-up of tables from the console"
- [kingres/docs/design/memory-warmup-phase20.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/memory-warmup-phase20.md)
- [kingres/docs/guide/operator-guide.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md), chapter 17
- ADRs 0047 to 0051 (linked at the top)
- [kingres/docs/guide/limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/limitations.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md)
- [kingres/extensions/extensions.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/extensions/extensions.yaml)
