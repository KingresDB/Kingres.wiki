# Analytics Extensions

Phase 12 adds three standalone extensions: `kingres_sketch` (approximate aggregates), `kingres_timepart` (time partitioning) and `kingres_columnar` (columnar storage). Phase 12 is "in progress": the three extensions are built, but nothing of them exists yet in the control plane or the console, and the parts in `kingres_shard` that need phase 2b (repartitioned joins, `MERGE`) are not built. The aggregates of `kingres_sketch` are already computed in part by the shard groups (see [[Sharding]]). Designs: [queries](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-queries.md) and [storage](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-storage.md). All three build for PostgreSQL 18 and 19 from one source ([[Building from Source]]).

## kingres_sketch

Approximate aggregates in the schema `kingres_sketch` (a fixed schema, not relocatable; no `shared_preload_libraries` entry, no restart). Three types: `hll` (HyperLogLog, distinct count), `topn` (Space-Saving, most frequent items) and `tdigest` (merging t-digest, percentiles). A sketch is a small value that can be built with an aggregate, stored in a column such as a rollup table, united and read. The aggregates support partial aggregation, so parallel and partitionwise aggregates use them.

```sql
CREATE EXTENSION kingres_sketch;
SET search_path = public, kingres_sketch;

SELECT approx_count_distinct(user_id) FROM events;
SELECT approx_percentile(0.95, latency_ms) FROM requests;
SELECT hll_cardinality(hll_union_agg(s)) FROM daily_rollup;   -- s is an hll column
SELECT * FROM topn_list(topn_add_agg(url, 100), 10);
```

Main functions: `hll_add_agg`, `hll_union_agg`, `hll_cardinality`, `hll_fold`; `topn_add_agg`, `topn_union_agg`, `topn_list`, `topn_total`; `tdigest_agg`, `tdigest_weighted_agg`, `tdigest_union_agg`, `tdigest_quantile`, `tdigest_rank`. Sketches of different precision, capacity or compression cannot be united directly (only an `hll` can be folded to a lower precision). `topn` accepts only types whose text does not depend on a setting (integers, `numeric`, `text`, `uuid`, `bool` and similar). `approx_percentile` is a plain aggregate, not `percentile_cont ... WITHIN GROUP`, which stays exact.

The memory of aggregate states in a backend is bounded by `kingres_sketch.state_memory_ceiling` (set only by a superuser) and `kingres_sketch.state_memory_limit` (a role's own). Review state: five reviews; the last had one low finding, which is open ([report](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-16-phase12-extensions-fourth-fixes.md)).

## kingres_timepart

Time partitioning of ordinary (non-distributed) tables, written in SQL and PL/pgSQL (no C code, no background process, no preload). For a table partitioned by `RANGE` on one `date`, `timestamp` or `timestamptz` column it creates partitions ahead, converts old partitions to columnar storage, drops or detaches partitions past a retention, keeps a policy per table and a history of runs. A run happens when something calls it (`psql`, `pg_cron`); the scheduler in the control plane is not built.

```sql
CREATE EXTENSION kingres_timepart;     -- superuser; objects live in schema kingres
SELECT kingres.timepart_set_policy('tpv.cpol', '1 day', create_ahead => '1 day',
                                   retention => '30 days', columnar_after => '2 days');
SELECT * FROM kingres.timepart_plan('tpv.cpol');          -- what a run would do
CALL kingres.timepart_run('tpv.cpol');                    -- superuser; cannot run in a transaction block
CALL kingres.convert_partition('tpv.cpol', 'tpv.cpol_p20260101', 'columnar');
```

Other functions: `create_time_partitions`, `drop_old_time_partitions`, `timepart_unset_policy`, `timepart_partitions`, `timepart_check`, `convert_old_partitions`. Execution is revoked from `PUBLIC` and granted by an administrator. Bounds follow a grid (hours, days, weeks, months, years) in a time zone that defaults to `UTC`. A policy acts only after the interface sealed it, so a row restored from a dump does nothing until a superuser runs `timepart_adopt`. A superuser's session does not maintain a table of another role unless a setting says owners are trusted.

Conversion (0.2) needs `kingres_columnar` and refuses partitions with hash, GiST, GIN, BRIN or SP-GiST indexes, foreign keys, row triggers and some other objects (see its README). Review state: five reviews, the last not covering the seal and owner-driven path in depth; version 0.2 was reviewed once ([report](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-timepart-0.2.md)), which found no lost, doubled or changed row and one high defect (a column or unique index added while the conversion waited for its lock was lost). All findings are fixed, and the fixes are not reviewed yet. One behaviour stays and is stated: a `REPEATABLE READ` or `SERIALIZABLE` transaction whose snapshot is older than the swap and that has not read the table yet sees the partition empty, as with `TRUNCATE`.

## kingres_columnar

A table access method, `columnar`, that stores each column separately and compressed in stripes of rows (150000 by default), with minimum and maximum values to skip stripes. It is meant for append-only analytic data: time series, events, logs and old partitions. The library must be preloaded on every node that writes, replays or restores columnar data, standbys included:

```
shared_preload_libraries = 'kingres_columnar'
```

```sql
CREATE EXTENSION kingres_columnar;      -- superuser
CREATE TABLE events (ts timestamptz, device int, value float8) USING columnar;
ALTER TABLE t SET ACCESS METHOD columnar;   -- rewrites; "heap" converts back
SELECT * FROM kingres.columnar_info('events');
SELECT kingres.columnar_compact('events', NULL);
```

Codecs: `none`, `pglz`, `lz4`, `zstd` (setting `kingres_columnar.compression`, default `auto`). Version 0.2 adds B-tree indexes (unique ones and primary keys included), a parallel scan, logical decoding of inserts and reuse of freed file space.

**Refused (SQLSTATE 0A000):** `UPDATE`, `DELETE` and `MERGE` that match a row (the table is append-only; convert to `heap`, change, convert back, or drop whole partitions), row locks, `TABLESAMPLE`, `CLUSTER`, indexes other than B-tree, `CREATE INDEX CONCURRENTLY`, foreign keys on or to a columnar table, row-level `AFTER` triggers, temporary and unlogged tables. Many tiny transactions make tiny stripes: load in big transactions and use `columnar_compact`.

Review state: twelve review rounds and a closing check judged the 0.1 feature set fit for insert-only analytic data within what it claims. The parallel scan, indexes, logical decoding and space reuse were added later; their review ([report](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-columnar-c5-c8.md)) found no crash and no WAL defect, and two high defects that are being fixed (a `REPEATABLE READ` transaction whose snapshot is older than a compaction finds no rows through an index built after it; a role that may insert into an indexed table can use up its row numbers with rolled-back transactions) and three medium ones. The WAL resource manager id (128) must be replaced by a registered id before a release, because it is part of the WAL format. No release has been made.

## Sources

- [contrib/kingres_sketch/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_sketch/README.md)
- [contrib/kingres_timepart/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_timepart/README.md)
- [contrib/kingres_columnar/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_columnar/README.md)
- [kingres/docs/design/analytics-phase12-queries.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-queries.md)
- [kingres/docs/design/analytics-phase12-storage.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-storage.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
