# Memory and Warm-up

How KingresDB uses the memory of a server today, how a table can be kept in memory, and what phase 20 of the roadmap plans. **Phase 20 is planned for release 0.3.0 and not built**: the Warm-up section of the console described below does not exist in release 0.2.0. The authorities are the section "Phase 20" of [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) , [ADR 0047](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0047-tables-are-kept-in-memory-by-warming-them-and-the-feature-is-off-until-an-administrator-switches-it-on.md) and [ADR 0048](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0048-the-mark-of-a-warm-table-is-a-policy-in-the-system-database-of-the-control-plane.md).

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

## Today (release 0.2.0)

- **The memory quota of a server** sets `shared_buffers` to a quarter of the quota, `effective_cache_size` to half and `maintenance_work_mem` to a sixteenth (at most 2 GiB). The ratios are fixed. The quota is changed per server on the page This server and applies when the instance is restarted. The rest of the memory is the file cache of the operating system, which also keeps reads away from the disk.
- **`pg_prewarm` and `pg_buffercache`** are supported entries of the extension registry ([[Extensions]]). They act on the node they run on, so warming a table today is manual work on every node:
  - A distributed table is, on each node, one partition `<table>_bNNNN` per bucket that the node owns. The partitioned parent has no storage, so the bucket partitions and their indexes are warmed, each with `SELECT pg_prewarm('<relation>')`. A reference table is warmed as a whole on every node.
  - `pg_buffercache` shows what is in the shared buffers of that node.
  - The warmth is lost at a restart, and a standby that is promoted starts cold. After a bucket move the new owner has not warmed the bucket.
- **The automatic prewarm cannot be switched on**: the library `pg_prewarm` is not an allowed preload library.
- **`huge_pages`** cannot be set on the Configuration page (a value the host cannot honour stops the server from starting; see [[Configuration]]). PostgreSQL's default is `try`, so huge pages are used when an operator has reserved them in the operating system.
- **A separate WAL directory** is refused at the setup.

## What phase 20 plans

Decided by the project owner on 2026-11-29 (ADRs 0047 and 0048):

| Id | Decision |
|---|---|
| M1 | A **Warm-up** section of the console. The cluster itself, server by server, compares the size of the chosen tables with the memory of each server, sets the memory quota so that they fit, warms the tables and their indexes on every server (standby instances too), and shows the result |
| M2 | **Automatic prewarm**: `pg_prewarm` becomes an allowed preload library |
| M3 | **Warm tables**: a table is marked in the console; a keeper warms it on every server after a start, after a promotion and after the arrival of a bucket, and warms again what fell out; a budget refuses a selection that does not fit; the console shows the share in memory per table and per server |
| M4 | **The memory architecture**: a memory profile instead of the one fixed ratio (`balanced`, which is today's values and the default, `cache`, `analytic`, `custom`), huge pages as a checked step, the WAL on a separate device |
| M5 | The feature must not disturb the use of the system: it is managed in the console, it is **off until an administrator switches it on**, and every part of it is a setting |
| M6 | The whole phase ships with release 0.3.0, all four parts, not in stages |
| M7 | The mark of a warm table is stored in the control plane (its system database), not in a catalog of the sharding extension. A table renamed or dropped by SQL is noticed at the next pass of the keeper, not at once |
| M8 | Moving the WAL of an existing server is part of the phase, as its last task |
| M9 | The design of the whole phase is written in one document before any code |

### The rules that follow from M5

1. Off means nothing: no job, task, session or statement of the feature, and no changed setting. An upgraded cluster behaves as before.
2. Every part has its own switch. Switching off stops the work at the next chunk; it restarts nothing and removes nothing.
3. Nothing restarts by itself. A changed quota, profile, preload list or WAL directory is written, and an administrator starts the restart through the tasks that exist.
4. Warming only reads: no row, no plan and no result changes.
5. It never waits in front of another statement: a relation is warmed in short chunks under a lock timeout, and a relation whose lock is not free is skipped and tried later.
6. It gives way: a limit on the megabytes read per second, and a stop while a bucket move, a rebalance, a table change, an export, an import or a failover works on the table, or while the standbys lag.
7. A budget: warm tables take at most a set share of the shared buffers of an instance; nothing is evicted on purpose.
8. A failure of the feature is an alert and nothing else.
9. The console shows the measured share in memory, not the intention; a warm table below its target is an alert.
10. Roles and audit: every change and every run is recorded.

### What stays true after phase 20

- "Warm" is a strong tendency, not a guarantee: under memory pressure PostgreSQL evicts pages and the keeper brings them back.
- Memory given to warm tables is taken from everything else.
- Switching on the automatic prewarm, a changed quota or profile, and a WAL directory each need a restart of the servers.
- No figure exists yet. The phase measures first (cold against warm reads, the cost of a warm-up on a write load, the profiles), and the default values of its settings are fixed after that. Phase 17 measures the cluster as a whole.

Open: the ratios of the memory profiles, which are fixed after the measurements.

## Related pages

- [[Status and Roadmap]]
- [[Configuration]]
- [[Extensions]]
- [[Limitations and Known Issues]]
- [[Architecture Risks and Technical Debt]]

## Sources

- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md), "Phase 20: memory warm-up of tables from the console"
- [ADR 0047](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0047-tables-are-kept-in-memory-by-warming-them-and-the-feature-is-off-until-an-administrator-switches-it-on.md)
- [kingres/docs/guide/limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/extensions/extensions.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/extensions/extensions.yaml)
