# Sharding Table Lifecycle

Phase 9 of `kingres_shard` (version 0.7) changes tables that already exist: distribute a table that holds rows, turn a distributed table back into an ordinary one, and change its distribution. See [[Sharding]] for the concepts. The phase is in progress: of ten increments the first four are built.

## Status

- Increments 1 to 3 (the report, `create_distributed_table` of a table with rows, and the online forms): built and reviewed twice ([first](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-19-kingres-shard-phase9-increments-1-2.md), [second](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-shard-phase9-rebuild.md)). The reviews found no lost, doubled or changed row in 309 generated tables and a matrix of 42 faults, and found critical and high defects (a change committed by a transaction that was already open when the call began was lost; a function of a non-superuser role ran as a superuser during the copy; a change to a row with a float key could be lost). All are fixed with tests. One thing stays and is named: the check after the switch cannot see a loss once the table has been written after the swap.
- Increment 4 (`undistribute_table` and `alter_distributed_table`, blocking and online): built and **not reviewed**.
- Partitioned tables (user partitions of a distributed table): **not built**. `table_change_report` reports `partitioned_table` as a blocker, and the partition kinds answer `not_available_yet`.
- The control plane and console parts of the phase and the remaining increments are not built.

## What prevents a change: table_change_report

```sql
SELECT * FROM kingres.table_change_report('distribute', 'public.orders'::regclass,
                                          '{"column": "id"}');
```

It returns `severity` (`blocker`, `warning` or `note`), `code`, `object` and `detail`, and changes nothing. It never stops at the first problem. `kind` is `distribute`, `distribute_reference`, `undistribute`, `alter`, `create_partition`, `attach_partition`, `detach_partition` or `drop_partition`. Superuser, on any node that has the catalog. The codes (for example `row_level_security`, `trigger`, `foreign_key_plain_table`, `group_busy`, `dependent_object`) are listed in the README of the extension.

## Distribute a table that has rows

```sql
SELECT kingres.create_distributed_table('orders', 'id');
SELECT kingres.create_reference_table('countries');
```

Map group primary only; superuser; `READ COMMITTED` only (`REPEATABLE READ` and `SERIALIZABLE` are refused). This is the blocking form: readers go on and writers wait from the lock until the commit, and readers wait too between the drop of the old table and the commit. The new table is built under a shadow name on every node, the rows are copied through the row router to the groups that own their buckets (the row counts must match or the call fails), and the swap and the commit are one two-phase transaction. A failure at any point before the decision leaves the old table as it was. Memory does not depend on the number of rows.

Carried: columns, defaults, identity and generated columns, constraints, indexes, owned sequences, owner, privileges, comments, and foreign keys to reference tables or to distributed tables of the same group on the distribution column. Refused: triggers, rules, row-level security, exclusion constraints, inheritance, partitioned tables, temporary and unlogged tables, storage parameters, tablespaces, ledger tables, views and other objects that depend on the table, and code of a non-superuser role that the copy would reach. Not carried (a warning): statistics objects, per-column storage options, `CLUSTER ON` and the replica identity. Every unique constraint must include the distribution column. Sequences stay per node.

## The online forms

```sql
SELECT kingres.create_distributed_table_concurrently('orders', 'id');   -- returns the operation id
SELECT kingres.create_reference_table_concurrently('countries');
SELECT * FROM kingres.table_operations;
```

Writers go on while the rows are copied and wait only for a short switch. These functions cannot run inside a transaction block, need a primary key or a unique index over `NOT NULL` columns (code `no_key_for_online`), and run on the map group primary, as a superuser, in `READ COMMITTED`. A capture trigger and a log record the key of every changed row; a replay reads the current row for every logged key; the switch is one transaction with bounded waits. A table that always has a transaction open for longer than the bounds cannot be rebuilt online with the call. The old copies stay for `kingres_shard.table_cleanup_delay` (10 minutes by default); `kingres.cleanup_table_operations()` drops them. DDL on a table under an operation is refused.

## Undistribute and alter

```sql
SELECT kingres.undistribute_table('orders');                      -- onto the map group
SELECT kingres.undistribute_table('orders', cascade_via_foreign_keys => true, target_group => 2);
SELECT kingres.alter_distributed_table('orders', distribution_column => 'customer_id');
SELECT kingres.alter_distributed_table('orders', bucket_count => 256);
SELECT kingres.alter_distributed_table('orders', colocate_with => 'none');
```

- `undistribute_table` turns a distributed or reference table into an ordinary table on the primary of `target_group` (default: the map group; the data must fit there).
- `alter_distributed_table` changes the distribution column, the bucket count or the colocation group (`'default'`, `'none'` or the name of a distributed table), and with `cascade_to_colocated` the tables of its group together. A change of colocation only is a catalog change; anything else is a rebuild.
- The blocking forms run in one transaction and writers wait. All rows of a rebuild pass through the session of the map group primary, so the cost is the size of the table.
- The online forms `undistribute_table_concurrently` and `alter_distributed_table_concurrently` let writers go on, need a primary key or a unique index over `NOT NULL` columns, and refuse foreign keys to or from another hash-distributed table; cascades are the work of the blocking forms.

These four functions are built and not reviewed yet.

## Function reference of the lifecycle

From `kingres_shard--0.7.sql`. All run on the map group primary as a superuser, except `table_change_report`, which runs on any node that has the catalog.

| Function | Arguments | Purpose |
|---|---|---|
| `table_change_report` | `kind text, relation regclass, options jsonb DEFAULT '{}'` | What prevents a change (blocker), what it would not carry (warning), what is good to know (note). |
| `create_distributed_table` | `relation regclass, dist_column name, colocate_with regclass DEFAULT NULL, bucket_count int DEFAULT NULL` | Blocking form. |
| `create_reference_table` | `relation regclass` | Blocking form. |
| `create_distributed_table_concurrently` | same as `create_distributed_table` | Online form; returns the operation id. |
| `create_reference_table_concurrently` | `relation regclass` | Online form; returns the operation id. |
| `undistribute_table` | `relation regclass, cascade_via_foreign_keys bool DEFAULT false, target_group int DEFAULT NULL` | Back to an ordinary table. |
| `undistribute_table_concurrently` | same | Online form. |
| `alter_distributed_table` | `relation regclass, distribution_column name DEFAULT NULL, bucket_count int DEFAULT NULL, colocate_with text DEFAULT NULL, cascade_to_colocated bool DEFAULT false` | Changes the distribution column, bucket count or colocation. |
| `alter_distributed_table_concurrently` | same | Online form for one table; returns the operation id (NULL when only the catalog changed). |
| `begin_table_operation`, `table_operation_advance` | `kind text, relation regclass, options jsonb` and `op_id bigint, to_phase text, timeout_ms int DEFAULT NULL` | The steps of an online operation: check, claim and record it; run it to the end of a phase. The `_concurrently` functions call them. |
| `cancel_table_operation` | `op_id bigint` | Undoes an online operation that has not switched. |
| `resume_table_operations` | none | Undoes operations whose session is gone and that did not switch, finishes those that switched; returns how many. |
| `cleanup_table_operations` | `force bool DEFAULT false` | Drops the old copies of replaced tables whose time has come; returns how many. |

Views: `kingres.table_operations` (progress of the operations; readable by `pg_monitor`) and `kingres.partitions`. `kingres.check_cluster()` also reports leftovers of table operations.

## Upgrade note

Load the new library on every node, then run `ALTER EXTENSION kingres_shard UPDATE` on every node. Until a node is updated, `create_distributed_table` and `create_reference_table` refuse to run, and the version handshake names the node that is behind.

## Settings

`kingres_shard.rebuild_batch_rows` (10000), `rebuild_drain_threshold` (1000), `rebuild_lock_timeout` (200ms), `rebuild_switch_timeout` (10s), `rebuild_switch_max_attempts` (30), `table_cleanup_delay` (10min) and `rebuild_verify` (on). Failures for tests are injected with `kingres_shard.fault_injection`. See also [[Configuration]].

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase9.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-19-kingres-shard-phase9-increments-1-2.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-shard-phase9-rebuild.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md
