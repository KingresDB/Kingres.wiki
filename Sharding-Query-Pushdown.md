# Sharding Query Pushdown

Phase 2b of `kingres_shard` makes common statements fast by letting the shard groups do the work, while keeping one rule: the original row-moving scan answers every query that no faster path accepts. See [[Sharding]] for the concepts.

## The complete scan is permanent

A `SELECT` that spans groups is planned by PostgreSQL as if all the data were on the originating node. Each distributed table is read by a "Kingres Distributed Scan": the local buckets plus one cursor per other group, read in batches of `kingres_shard.scan_fetch_size` rows (default 1000). Only restrictions are sent; every restriction is applied again to the rows that come back. Joins, aggregates, sorts and subqueries run on the originating node.

[ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md) makes this permanent:

1. A statement that no faster path accepts is answered by the scan.
2. A faster path that cannot prove its conditions does not raise an error; it leaves the statement to the scan.
3. Every faster path has a switch, and with all of them off the extension behaves as in phase 2a. Tests compare the answers of a faster path with the scan.
4. A new table kind is readable through the scan before any pushdown exists for it.

The scan prunes groups: `dist_col = <constant or parameter>`, `IN (...)`, `= ANY (...)` and an `OR` of such clauses leave out groups that cannot own the key. `EXPLAIN` shows `Remote groups: 1 of 2 (pruned by id)`. It also checks the bucket placement before and after the cursors are opened and raises `KS001` when a bucket moved meanwhile. Not supported on a statement that spans groups: row locking (`FOR UPDATE`) and system columns of a distributed table.

## The faster paths

All are on by default and can be switched per session (`USERSET`). They choose among plans that give the same answer and grant nothing. The planner takes a path only when its cost is lower than the scan's.

| Path | Switch | What the groups do |
|---|---|---|
| Closed query | `kingres_shard.enable_pushdown` (master), `enable_pushdown_closed` | Run the whole statement when every output row depends on one group only (a `GROUP BY` or `DISTINCT` that contains the distribution key, a join of colocated tables on their keys, with or without a reference table). The node concatenates and applies `OFFSET` and `LIMIT`. |
| Partial aggregation | `enable_partial_aggregation` | An aggregate or grouping that is not closed (`SELECT count(*) FROM t`): each group returns transition states and the node combines them (`Finalize ...` in `EXPLAIN`). Built-in aggregates that have a combine function (such as `count`, `sum`, `avg`, `min`, `max`, `stddev`, `array_agg`, `string_agg`) and the aggregates of `kingres_sketch`. |
| Sort and limit | `enable_pushdown_sort` | The groups sort and limit a closed query; the node merges the sorted streams. Only for built-in btree operators and the default or `C` collation. |
| Join rows | `enable_pushdown_join` | When the statement is not closed but its distributed tables are joined on their keys, the groups return the rows of the join and the node does the rest (window, aggregate, sort). |
| Objects of extensions | `shippable_extensions` (`all`, `none` or a list of names) | Functions, operators, types and aggregates of an extension on a list compiled into the library (today `kingres_sketch`, version `1.0`) may be shipped. A function of a user is never shipped. |

Example of narrowing: `SET kingres_shard.shippable_extensions = 'none';` makes the node read the rows and run a sketch aggregate itself.

`EXPLAIN` shows `Pushed:`, `Groups: 3 of 3 (local + 2 remote)` and `Remote SQL:`. `EXPLAIN (VERBOSE)` of a scan says why a statement was not pushed (`Pushdown: not used: ...`).

Not shipped as a closed query (the scan, or partial aggregation, answers): a grouping or `DISTINCT` without the key, grouping sets, `DISTINCT ON`, a function that is not built in and immutable (`now()`), a sub-select, a CTE, a view, a local table, a table of another colocation group, row-level security, and statements that lock rows. `FROM ONLY` a distributed table and `TABLESAMPLE` of one are refused with an error on every path.

## Using it

Nothing needs to be called: the planner picks a path by cost. What a user does is look and, when needed, switch. With the table `users` of [[Sharding]] distributed on `id`:

```sql
EXPLAIN SELECT count(*) FROM users;                  -- partial aggregation: a Finalize Aggregate over a Kingres Fragment Scan
EXPLAIN (VERBOSE) SELECT count(*) FROM users;        -- says why a statement was not pushed (Pushdown: not used: ...)
SET kingres_shard.enable_partial_aggregation = off;  -- back to the row-moving scan for this session
SET kingres_shard.enable_pushdown = off;             -- master switch: every faster path off
SET kingres_shard.shippable_extensions = 'none';     -- do not ship kingres_sketch functions
```

The README of the extension has a section for each path, with the statement shapes it accepts and the reasons it leaves a statement to the scan.

## How a group trusts a fragment

A fragment is a text with a marker (`kingres:query-fragment`, `kingres:partial-fragment`). The group parses it and checks it against its own rules again. A forged text or a marker the statement does not fit is refused with `0A000`; a stale placement or a different extension version is `KS001`. A fragment runs with the rights of the session role (never the node's), and a table with row-level security is not shipped.

## Bulk writes and colocated INSERT ... SELECT

- **Row router** (steps 3 and 4). An `INSERT` whose rows belong to several groups (a multi-row `VALUES`, an `INSERT ... SELECT` that is not colocated, a single row with a computed key) and `COPY ... FROM` are run by the "Kingres Row Router". Each row goes to the group that owns its bucket, in batches, in bounded memory (about two batches per group), in one distributed transaction. Switches: `enable_bulk_routing` and `enable_copy_routing`; batch size: `insert_batch_rows` (default 1000) and `insert_batch_bytes` (default 1MB). With a switch off the statement is refused.
- **Colocated `INSERT ... SELECT`** (step 5). When the target and the sources are placed together and joined on the key, the statement is shipped whole to every group, which reads and writes its own buckets. Switch: `enable_colocated_insert_select`. `ON CONFLICT DO UPDATE` is allowed there.

Still refused: an `UPDATE` that changes the distribution column, and a statement that writes a reference table and reads a distributed table.

## Limitations

The README lists these differences from a single node that pushdown makes visible:

- A cursor declared without `SCROLL` over a pushed ordered statement cannot scan backward. Declare it `SCROLL`.
- A pushed statement can fail with `KS001` where the scan would have answered; the client repeats it.
- A floating point aggregate can differ in the last digits and between runs; `array_agg` and `string_agg` without `ORDER BY` give an order SQL leaves open.
- After `SET ROLE` to a role that cannot log in, a read that spans groups fails (the scan has the same limit).
- No global snapshot: the groups of a pushed statement read their own snapshots.

## Status

All thirteen steps of phase 2b are built and shipped in version 0.7 (no SQL object was added by steps 6 to 12). The reviews compared generated statements with a single node on both PostgreSQL majors (about 22 000, 2900, 3600 and 13 000 statements for steps 1-2, 3-4, 5 and 6-12, and 5120 per major for step 13). They found no wrong, lost or doubled row, with one exception: the review of steps 6 to 12 found a critical defect (a `HAVING` condition with no aggregate was applied by nobody on the partial aggregation and join paths, so every group was returned). Those two paths now refuse such a statement. All findings were fixed with tests. The fixes of the review of step 13 (a missing extension is decided by the catalog of the node; the ledger test on the pushdown paths) are not reviewed yet. See [[Status and Roadmap]]. Repartitioned joins and `MERGE` are not built (phase 12).

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase2b.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingres-shard-phase2b-steps-1-2.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-19-kingres-shard-phase2b-steps-3-4.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-19-kingres-shard-phase2b-step-5.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-shard-phase2b-steps-6-12.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-shard-phase2b-step-13.md
