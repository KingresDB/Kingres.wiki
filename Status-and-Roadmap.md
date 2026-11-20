# Status and Roadmap

This page is a reader's summary of the phase table in [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md), which is the authority and which carries the full review history. The README's status table is headed "State on 2026-11-17" but its rows were extended up to 2026-11-20; this page follows the rows. When this page and the README differ, the README is right. See [[Product Overview and Features]] for a capability view and [[Limitations and Known Issues]] for the open findings.

**No release and no beta has been made.** The project owner decided on 2026-11-15 that the first release contains every phase except phase 8 (phases 0 to 7, 2b and 9 to 13), and that nothing is tagged or published before all of them are finished. Phase 8 is future roadmap.

How to read the words below:

- **Done** means built, reviewed and with its findings fixed.
- **Built** means the code and its tests exist.
- **Not reviewed** means no independent review has looked at it yet.
- Every review is a report under [kingres/docs/reviews](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/reviews). A "fixed" finding has a test that fails without the fix, but a fix is not trusted until a later review confirms it; the README says "not reviewed yet" for those.

## The phases

| Phase | What | State | Design |
|---|---|---|---|
| 0 | Foundation: fork, branches, rebrand, licence | Done | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) |
| 1 | Sharding MVP | Done (`kingres_shard` 0.2) | [shard-mvp.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-mvp.md) |
| 2 | Distributed DML and DDL, two-phase commit, reference tables | Done (`kingres_shard` 0.2) | [shard-phase2a.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase2a.md) |
| 3 | Control plane, REST API, panel, package | Done; the control plane passes its integration suite on PostgreSQL 18 and 19 | [control-plane-2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/control-plane-2.md), [control-plane-3.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/control-plane-3.md) |
| 4 | Bucket movement and rebalancing | Built; reviewed in three rounds; the high findings of the third round are fixed and those fixes are not reviewed again | [shard-phase4.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase4.md) |
| 5 | High availability | In progress; failover must not be relied on yet | [ha-phase5.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5.md), [ha-phase5-part2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5-part2.md) |
| 6 | Ledger | Done (`kingres_ledger` 0.2, the verifier, the Ledger page) | [ledger-mvp.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-mvp.md), [ledger-0.2.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-0.2.md) |
| 7 | Signing, anchoring, publication, aggregate digest | In progress; most of it is built; anchoring has an open high finding | [ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-phase7.md) |
| 2b | Query pushdown, bulk routing | All thirteen steps built; the review of the last step's fixes is still to come | [shard-phase2b.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase2b.md) |
| 9 | Table lifecycle | In progress: four of ten increments built (`kingres_shard` 0.7); the fourth (undistribute, alter) is not reviewed | [shard-phase9.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase9.md) |
| 10 | Elasticity (split, strategy by disk size, draining) | Designed, not implemented | [shard-phase10.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase10.md) |
| 11 | Distributed schemas | Designed, not implemented | [shard-phase11.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase11.md) |
| 12 | Real-time analytics | In progress: three extensions built; the control plane, console and sharding parts are not | [analytics-phase12-queries.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-queries.md), [analytics-phase12-storage.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-storage.md) |
| 13 | Configuration from the console | Built; a check against the design found two warnings of the preview and five integration tests missing | [config-phase13.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/config-phase13.md) |
| 8 | Global snapshot and multi-node ledger with consensus | Future roadmap, not part of the first release | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md) |

The research and the design of phases 9 to 12 and 13 are in the roadmap section of the architecture document. A comparison with the documentation of Citus 13.0 led to phases 9 to 12.

## Details and open findings by area

### Sharding (phases 1, 2, 2b, 4, 9)

- Phases 1 and 2 are done. See [[Sharding]].
- Phase 4: `kingres_shard` moves buckets and the control plane drives a rebalance (a plan by bucket count, one move at a time, stop and start again, takeover after a restart or a leader change, a report per run), with a page in the console. Reviews: [first](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-16-kingresd-rebalance.md), [of its fixes](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-16-kingresd-rebalance-fixes.md), [of the next round](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-17-kingresd-stabilisation-and-rebalance-second-fixes.md). Several moves at once, the strategy by disk size and draining a server are phase 10.
- Phase 2b: reads and writes that earlier needed the row-moving scan have faster paths: [[Sharding Query Pushdown]]. Reviews: [steps 1-2](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingres-shard-phase2b-steps-1-2.md), [steps 3-4](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-19-kingres-shard-phase2b-steps-3-4.md), [step 5](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-19-kingres-shard-phase2b-step-5.md), [steps 6-12](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-shard-phase2b-steps-6-12.md), [step 13](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-shard-phase2b-step-13.md). The review of steps 6 to 12 found one critical defect (a `HAVING` without an aggregate returned every group on two paths); it is fixed. The fixes of step 13's review are not reviewed yet. One named difference from a single node stays: a cursor declared without `SCROLL` over a query whose groups sort cannot scan backward.
- Phase 9: see [[Sharding Table Lifecycle]]. The fourth increment (`undistribute_table`, `alter_distributed_table`) is built and not reviewed. Partitioned tables follow. Reviews: [increments 1-2](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-19-kingres-shard-phase9-increments-1-2.md), [the online rebuild](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-shard-phase9-rebuild.md).

### High availability (phase 5)

Heartbeats, leases, standbys and the client entry point are in the control plane. `kingres_shard` 0.5 has standby nodes, `promote_node`, prepared transactions across a failover, distributed deadlock detection and coordinated restore points. Failover by an operator's hand and switchover (graceful) are built and not fully reviewed; automatic failover is built, off by default, and not reviewed. Reviews found critical and high defects in several rounds; the latest rounds' fixes are not reviewed again, and the README lists open high findings. **A failover must not be relied on before these are built and reviewed.** See [[High Availability]] for the details and the list of reports.

### Ledger (phases 6 and 7)

Phase 6 is done. Phase 7 has the verifier's checks of signed checkpoints, tile logs and consistency proofs; `kingres_ledger` 0.3 with the functions the chain is published from and with client signatures; key and log libraries and anchoring libraries in the control plane; the collector and the publication; and the Ledger page of the console. A second review found that the fixes for the first review of the publication hold, and found new defects (no way back to signing after a real restore of the system database, and others) that are being fixed; the README states that **until the findings of the anchoring wiring are fixed, nothing should be treated as anchored**. See [[Ledger]], [[Ledger Signing and Publication]], [[Ledger Anchoring]] and [[The Verifier]].

### Analytics (phase 12)

`kingres_sketch` (five reviews, one low finding open), `kingres_timepart` 0.2 (review found one high defect, fixed, fixes not reviewed) and `kingres_columnar` 0.2 (twelve reviews and a closing check on 0.1; the parallel scan, B-tree indexes, logical decoding and space reuse added after them were reviewed once and two high findings are being fixed). See [[Analytics Extensions]].

### Configuration from the console (phase 13)

Built. A check against the design found two warnings of the preview and five integration tests missing. See [[Configuration]].

## Versions of the extensions

`kingres_shard` 0.7, `kingres_ledger` 0.3, `kingres_sketch` 1.0, `kingres_timepart` 0.2 and `kingres_columnar` 0.2 are in the current package build ([packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)). The REST contract is at revision 0.13.0 ([api README](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)). The control plane and the packaging have not been checked on PostgreSQL 19 beyond the integration suite and the package tests the README names.

## Reviews owed

The work log of 2026-11-20 lists the reviews that have not been done yet: step 13 of phase 2b (its fixes), failover increments 4 to 7, the publication and anchoring, `kingres_timepart` 0.2, columnar C5 to C8, the verifier's anchors, the console and the packaging. In progress at the same date: switchover (failover increment 7, round 1 built), phase 9 increment 9.4 (the online forms), and steps 17 and 20 of phase 7. `kingres_columnar` uses `RM_EXPERIMENTAL_ID` for its WAL; a custom id must be reserved before a release.

## Related pages

- [[Product Overview and Features]]: what exists and what is planned, by component and by phase.
- [[Limitations and Known Issues]]: every open finding and every stated limit, grouped by area.
- [[Release Notes]]: what was built, by date (unreleased).
- [[Architecture]] and [[Enterprise Architecture]]: the design and the roadmap as a capability map.

## Where the history is

- The dated record of work, how it was verified and what is open: [worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md).
- Every review report: [kingres/docs/reviews](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/reviews). The file names carry the date and the subject, for example `2026-11-20-kingresd-failover-increments-4-7.md`.
- Decisions: [ADR index](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/README.md).

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)
- [kingres/docs/worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)
