# Atomic Visibility

Since release 0.4.0 (2026-12-12; phase 8, [ADR 0074](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/adr/0074-release-0-4-0-also-carries-phase-8-after-phase-23.md); REST contract 0.51.0, migrations 0056 to 0058, `kingres_shard` 0.12) KingresDB can make a read of several shard groups see a distributed transaction whole. It is **off by default**, set **per database**, and has a cluster-wide kill switch. The guide is section 20 of the [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/operator-guide.md); the design is [phase8-atomic-visibility.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/design/phase8-atomic-visibility.md). It makes no change to the PostgreSQL core ([ADR 0032](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/adr/0032-phase-8-makes-no-core-patch.md)).

## What it gives, and what it does not

With atomic visibility switched on for a database, a **read-only statement that reads more than one shard group** is designed so that it never sees a two-phase-commit transaction on one group and not on another, and sees each group in one state for the whole statement. Where the protocol cannot be sure, the statement **fails with a clear error** instead of reading. Until the model, the test harness and an independent review have closed the conditions of the design, "designed to" is the honest wording.

It is **not a global snapshot** and not snapshot isolation across groups: the order of two transactions that are independent in the database but related in the application can still be seen inverted across groups (a reply visible before its post), and **write skew across groups remains** (issue 54; see `kingres_shard.serializable_across_groups` in [[Limitations and Known Issues]]). Write related rows in one transaction, or keep related data in one group. It covers only read-only statements (autocommit, or the read-only part of a `READ COMMITTED` transaction before its first write); `REPEATABLE READ` and `SERIALIZABLE` statements run as before. A transaction that lost its part at a participant after an asynchronous failover is partial in the database itself and is read as it is.

## The stages

Going up is one stage at a time; going down may skip stages. The console page Database, Atomic visibility and `kingres-cli atomic-visibility status DATABASE` show the state.

| Stage | What happens |
|---|---|
| `off` | nothing is recorded or checked; the primary of every group must have the objects of the extension (the page says what a node lacks) |
| `record` | every distributed transaction writes a small evidence row at each participant; nothing changes for readers |
| `observe` | covered statements run as before and also run the protocol as a shadow that counts what it would have done |
| `enforce` | covered statements read from validated snapshots or fail; a prepare phase longer than the window is rolled back at its origin. The scope is `autocommit` (start here) or `statements` |

A change is a task (`atomicVisibility.setMode`). For a few seconds while the settings of the nodes change, an origin whose settings differ refuses to start a distributed transaction; repeat the write. After a failover a promoted group is **not ready** until the manager has restored readiness (about 3 to 4 seconds by default), and covered statements that include it fail with "evidence missing". **The kill switch** (`kingres-cli atomic-visibility kill`, `unkill`) is one cluster-wide switch: every statement that starts after the reload runs as without the feature, and recording goes on, so taking it off again is safe.

Settings: `kingres_shard.dtx_window` 1 s, `av_slop` 500 ms, `av_wait_timeout` 5 s, `av_max_rounds` 20, `av_young_wait` 6 s, `dtx_member_retention` 60 s, `dtx_member_max_rows` 5 000 000, `av_max_parts` 16. In 0.4.0 the manager compares the nodes with these defaults, so a changed value shows as "settings differ" and the stage is refused. Alerts: see [[Monitoring and Alerts]]. Upgrading a cluster with a database that uses atomic visibility needs `acceptVisibilityGap` in the approval ([[Kubernetes]]).

## The multi-node ledger

Part 2 of phase 8 adds independent witnesses (k-of-n cosignatures of the aggregate logs) and a notary of checkpoints to the ledger. Witnesses and validators that the project runs are one trust domain with the operator: they prove that the mechanism works, not that the operator is honest. See [[Ledger]] and [[Ledger Signing and Publication]]. Neither is on by default: no witness is listed and the notary submitter is off.

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/operator-guide.md (section 20)
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/design/phase8-multinode-ledger.md
