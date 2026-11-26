# Limitations and Known Issues

This page collects what KingresDB does not do, what it does differently from a single PostgreSQL server, and the findings of independent reviews that are open or whose fixes nobody has reviewed again. It follows `kingres/README.md` (the authority, state of 2026-11-20 as extended), the READMEs of the extensions and the design documents. A "fixed" finding has a test that fails without the fix, but a fix is not trusted until a later review confirms it.

**There is no release and no beta.** Nothing here is a statement about a released product.

## Read first

- **Failover and switchover must not be relied on yet.** See [[High Availability]].
- **Treat nothing as anchored outside the database** until the open high finding in the anchoring code is fixed. See [[Ledger Anchoring]].
- **The publication of the ledger is not to be relied on yet** until the fixes for its second review are themselves reviewed. See [[Ledger Signing and Publication]].
- Distributed transactions have **no global snapshot** (phase 8, future roadmap).

## Cluster-wide limits

| Limit | Detail | Pointer |
|---|---|---|
| One PostgreSQL major per cluster | A cluster runs one major; moving a cluster between majors is not designed. The package of one major refuses to install over the data of the other | [[Architecture]], [[Installing and Packaging]] |
| Two products, one source | `kingres-19` is built on `REL_19_RC2`, a pre-release until PostgreSQL 19 is released | [[Branching and Synchronisation]] |
| No global snapshot | A statement that spans shard groups reads each group at its own snapshot, so a cross-shard read can see a partly committed distributed transaction. A transaction that touches one shard group is fully correct | [[Sharding]] |
| No consensus between ledger nodes | Phase 8, future roadmap | [[Status and Roadmap]] |
| Phases 10 and 11 not built | No splitting of a bucket, no rebalance by disk size, no draining of a server, no several moves at once, no distributed schemas (all designed only) | [[Product Overview and Features]] |
| Control plane and packaging on PostgreSQL 19 | The root README of the project says they have not been checked on 19 beyond what its status table names (the integration suite and the package tests); the worklog records the packages built on 19 | [[Status and Roadmap]] |
| CA key not escrowed | The key of the cluster's certificate authority is not escrowed. After a failover of the map group's server the new leader raises a critical alert until the operator restores the key from the old leader's backup. If the manager leader is not the server that holds the CA, operations that need the CA (adding or removing a server, certificate operations) cannot work (README of the control plane, section "Not done in this increment") | [[High Availability]], [[Security Model]] |
| REST operations that answer "not yet" | 9 of 132 operations answer 422 `unsupported_operation`: `restorePreferredPrimaries` and eight ledger operations (`createLedgerBundle`, `getLedgerBundle`, `listLedgerClientKeys`, `registerLedgerClientKey`, `revokeLedgerClientKey`, `setTableSignaturePolicy`, `upgradeLedgerExtension`, `acknowledgeLedgerDivergence`) | [[REST API Reference]] |
| Web console behind the contract | The console is generated from contract 0.12.0; the contract is 0.13.0 | [[Web Console]] |
| Web console | The SQL editor is a plain textarea; the replication page is a table; charts are simple lines without zoom; the workbench has no read-only mode | [[Web Console]] |

## Sharding (`kingres_shard`)

Differences from a single node that the extension states as reviewed boundaries (README of the extension, "Limitations in phase 2a"):

- **Cursors.** A cursor declared with neither `SCROLL` nor `NO SCROLL` over a query whose groups sort (the merge of sorted streams) cannot scan backward: `FETCH BACKWARD` fails. Declare it `SCROLL`.
- **Retryable errors.** A statement can fail with the retryable `KS001` (a placement or an extension version changed or differs between nodes; a bucket moved) where the scan would have waited; the client repeats it. A node that lacks an extension the statement uses is reported as lacking it (`KS001`).
- **Not pushed, answered by the scan:** grouping sets, `FULL JOIN` with a reference table or without the key equality, aggregates without a combine function when the query is not closed (`json_agg`, `jsonb_agg`, `*_object_agg`, `range_agg`, `xmlagg`), `DISTINCT` or `ORDER BY` inside an aggregate call, sub-selects, CTEs, views, local tables, tables of two colocation groups, tables with row-level security, statements that lock rows. `EXPLAIN (VERBOSE)` says why a statement was not pushed.
- **Floating point and order.** A floating point aggregate can differ in the last digits and between runs; `array_agg` and `string_agg` without `ORDER BY` come in an open order; `min` and `max` of values that compare equal and print differently return either.
- **`SET ROLE` to a role that cannot log in** fails for every read that spans groups.
- **Writes.** `MERGE` and an `UPDATE` or `DELETE` that cannot be shipped are refused; `UPDATE ... FROM`, `DELETE ... USING` and `MERGE` that read a distributed table and write another are refused; a write that uses a function that is not built in cannot be shipped; `FROM ONLY` a distributed table and `TABLESAMPLE` are refused; `ON CONFLICT` actions other than `DO NOTHING` and `DO UPDATE` are refused.
- **Settings.** `search_path` of a remote session is `pg_catalog` for data statements; `session_replication_role` is not carried and a write while it is `replica` or `local` is refused; `money` values are never shipped to another node.
- **Nodes must agree** on default collation, `LC_CTYPE`, collation provider, collation library version and extension version; roles, schemas and user-defined types are not synchronised.
- **Parallel workers.** A distributed scan, a fragment for another group and a fanned-out write never run in a parallel worker.
- **Generic plans** cannot route a statement restricted by a parameter; `force_generic_plan` fails with a clear error.
- **Planning side effect.** On a cluster with several shard groups, partitionwise join and aggregate are off while a statement that names no distributed table is planned.
- **Reference tables.** A write to a reference table needs every node; it fails if a group is down. Reads are unaffected.
- **Bucket moves.** One bucket per call; no splitting, no change of the bucket count, no move between colocation groups. Long transactions delay a move; the snapshot of `move_bucket()` holds back vacuum on the map group primary for the whole move; orphan tables are kept for `move_cleanup_delay` and take disk space.
- **Several moves at once, the strategy by disk size and draining a server** are phase 10 (planned).

Open or unreviewed findings:

- **Nested subtransactions after a control call (S14).** The sixth review of the call sequences ([report](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingres-shard-0.5-sixth-sequences.md)) found one high defect: when the connection to a node breaks while a transaction is inside two nested subtransactions, the rollback raises an error inside an abort callback and the server restarts; also that `kingres_shard.control_call_timeout` does not bound every wait of a call, and a leak of memory per failed `RELEASE`. The README of the project says the fix is being written; the worklog records fixes for S14-01 to S14-08 in the 2026-11-19 entry. Either way they are not reviewed.
- **The proof of a switchover** still relies on duties of its caller that the README of the extension lists; the bound on the time of a whole call is per node.
- **Phase 2b step 13:** the fixes of its review are not reviewed. Two tests from the review of steps 3 and 4 are still owed.
- **Phase 9:** the fourth increment (`undistribute_table`, `alter_distributed_table`) is built and not reviewed. The call is not for a table written by sessions in `REPEATABLE READ` or `SERIALIZABLE` (the call is refused there); a statement that touches a plain table and a distributed table together keeps a narrow window; the check after the switch cannot see a loss once the table has been written after the swap. Partitioned tables are not yet supported. See [[Sharding Table Lifecycle]].
- **Phase 4:** the fixes for the third review of rebalancing (a watchdog that stopped a healthy primary, a move cancelled when its watching session died, and eight other findings) are not reviewed again.

## High availability (phase 5)

- Failover by hand, switchover and automatic failover (off by default) are built; their last rounds are not reviewed.
- The review of increments 4 to 7 ([report](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md)) found no way to two writable primaries for one group (every promotion needs the group's lease) and three high defects, being fixed: after a promotion that began and timed out, a switchover could hand the writes back to the old primary, so if the promoted standby then died, what it had acknowledged was lost; a repeated request for a failover of the map group could not accept a loss of data; a switchover whose rollback failed left nothing to repair the paused writes. Seven medium defects were found too. A later test found one more: after a switchover the old primary keeps access rules that shut `kingresd` out, so it is not watched as a standby.
- The review of the first increments' fixes (FO findings) left five lower findings open.
- The fixes for the review of the manual failover (four high, eight medium) are not reviewed.
- Switchover of the map group is not built; the pause of the writes during a switchover is not kept across a restart of `kingresd`.
- Two failures at once and a rebalance running when an automatic failover starts are not tested on a cluster.
- Two cluster tests failed once each in twelve runs at their last step (resuming a paused failover); no defect was found.
- Heartbeat leases are enforced only in a group that has a standby.
- A hot standby routes like its primary but reads of its own group lag by the replication delay.

## Ledger

- **Anchoring (high, open):** a hundred OpenTimestamps records that wait for a block header stop every other record of every target from being anchored. Five medium defects: a real restore of the system database has no way back to signing; the credentials of a target reach the other holders only once; one hanging target holds up the whole pass; the last step does not check again that the evidence belongs to its own checkpoint; one wrong answer of a group retires a real chain for good. Source: [report](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md). The RFC 3161 and OpenTimestamps targets were tested against local fakes only.
- **Publication:** the fixes for the first review hold, and the fixes of the second round are not reviewed. After a restore of the system database from an older backup, every holder of the key files keeps a record of what was published, and a database behind that record signs nothing and raises a critical alert. When every copy of the record is lost too, only a mirror or an auditor sees the restore. A database counts as vanished after 30 minutes of every group saying so, with an alert first.
- **Guard:** a database can be dropped with its ledger by every role that has the privileges of its owner or can `SET ROLE` to it, and nothing inside the database prevents that (`ledger_status` lists such roles). The last fixes (a non-superuser may call a lock-taking function only as a statement of its own) are not reviewed.
- **Verifier, four medium findings of the review of its publication and client signatures (fixed with tests, fixes not reviewed):** a verified event that revokes the signing key changes nothing in the commands that check a checkpoint, aggregate, proof or bundle; `bundle verify` counts events that no authorised key signed as verified; `bundle fetch` without a trust file writes without bound; a diverged and retired member ends with "not verified", not failure. The anchor checks of the verifier are not reviewed either.
- **Extension (README, "Limitations of this version"):** no conversion between the modes of a table; no partitioned or inheriting tables; `TRUNCATE` is rejected; a history table has no index; an `UPDATE` that changes nothing writes two entries; tables must be ordinary permanent tables in a user schema without generated columns; the extension owner must be a superuser; `ledger_enable` needs READ COMMITTED; `ledger_verify` reads every row (meant for scheduled use) and does not verify client signatures (the verifier does); proof size grows with the number of blocks; builds with `EXEC_BACKEND` (Windows) were not tested. A database whose SQL is older than the installed library must run `ALTER EXTENSION kingres_ledger UPDATE` before its ledger is written again.
- **Keys:** a one-server cluster has no second clock to compare with.

## Analytics

- **`kingres_columnar`:** insert-only (`UPDATE`, `DELETE`, `MERGE` that match a row, row locks, `ON CONFLICT DO UPDATE`, `TABLESAMPLE`, `CLUSTER`, foreign keys, row-level `AFTER` triggers, temporary and unlogged tables are refused with `0A000`); B-tree indexes only; no bitmap or index-only scans; a row cannot be fetched by TID. The 0.2 additions (parallel scan, indexes, logical decoding, space reuse) were reviewed once ([report](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-columnar-c5-c8.md)). Two high findings are being fixed: a `REPEATABLE READ` transaction whose snapshot is older than a compaction finds no rows through an index built or rebuilt after it; and any role that may insert into an indexed table can use up its row numbers with rolled-back transactions, after which no insert succeeds until `VACUUM FULL`. Three medium: logical decoding of rows inserted before an `ADD COLUMN ... DEFAULT` in the same transaction, `amcheck` with `heapallindexed`, and the cost of one insert per savepoint.
- **`kingres_columnar` WAL id:** resolved. It logs under the resource manager id 255, registered for `KingresColumnar` on the [PostgreSQL wiki list of custom WAL resource managers](https://wiki.postgresql.org/wiki/CustomWALResourceManagers). WAL that a development build wrote under the experimental id 128 is not replayed by the release.
- **`kingres_timepart`:** fixes of the 0.2 review not reviewed; a `REPEATABLE READ` or `SERIALIZABLE` transaction whose snapshot is older than the swap and has not read the table yet sees the converted partition empty (as with `TRUNCATE`); a conversion needs a partition without hash, GiST, GIN, BRIN or SP-GiST indexes, exclusion constraints, deferrable unique keys, foreign keys, row triggers and rules; tables with distributed partitions are not converted; one time key column; at most 10000 partitions per call; retention drops whole partitions. The seal and the owner-driven path were not covered in depth by the last review of version 0.1.
- **`kingres_sketch`:** one low finding open (fourth round of the phase 12 reviews); sketches of different precision cannot be united directly; no moving-aggregate form.
- Phase 12 parts for the control plane, the console and `kingres_shard` (repartitioned joins, `MERGE`) are planned.

## Configuration (phase 13)

A check against the design found two warnings of the preview and five integration tests missing. See [[Configuration]].

## Reviews owed (worklog, 2026-11-20)

Step 13 of phase 2b, failover increments 4 to 7, the publication and anchoring, `kingres_timepart` 0.2, columnar C5 to C8, the verifier's anchors, the console and packaging. In progress: switchover (increment 7, round 1 built), phase 9 increment 9.4 (the online forms), phase 7 steps 17 and 20.

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md)
- [contrib/kingres_ledger/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_ledger/README.md)
- [contrib/kingres_columnar/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_columnar/README.md)
- [contrib/kingres_timepart/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_timepart/README.md)
- [contrib/kingres_sketch/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_sketch/README.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/web/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/web/README.md)
- [kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md)
- [kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md)
- [kingres/docs/design/shard-phase10.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase10.md)
