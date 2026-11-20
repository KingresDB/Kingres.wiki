# Architecture Risks and Technical Debt

This page is arc42 chapter 11. It collects the open findings that [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md) states, the risks of the architecture document, the open questions of the design documents, and the reviews still owed. The README and the [worklog](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md) are the authority; when they change, they win. For the user-visible view see [[Limitations and Known Issues]]; for the phases see [[Status and Roadmap]].

"Fixed, not reviewed" means a fix with a test exists but no later independent review has confirmed it. The project does not trust such a fix yet.

## 1. Open findings and unreviewed fixes

| # | Area | Risk or finding | State |
|---|---|---|---|
| R1 | Failover and switchover | Three high defects of the review of increments 4 to 7: a switchover can hand writes back to the old primary after a promotion that began and timed out (acknowledged writes lost); a repeated map group failover cannot accept data loss; a failed switchover rollback leaves paused writes unrepaired. Also seven medium defects and an old primary that keeps access rules that shut `kingresd` out | Being fixed. **A failover must not be relied on** ([[High Availability]]) |
| R2 | Failover, earlier rounds | Increments 0-2: five lower findings open. Increment 3 fixes (four high, eight medium) not reviewed. Increments 4 to 7 (old primary rebuild, map group failover, automatic failover, switchover) were built and reviewed once | Open or unreviewed |
| R3 | `kingres_shard` 0.5 control calls | One high defect open: when the connection to a node breaks inside two nested subtransactions, the rollback raises an error in an abort callback and the server restarts. Also `kingres_shard.control_call_timeout` does not bound every wait, and a memory leak per failed `RELEASE` | Fix being written ([sixth review of the sequences](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingres-shard-0.5-sixth-sequences.md)) |
| R4 | Anchoring | High: a hundred OpenTimestamps records waiting for a block header stop every other record of every target from being anchored. **Treat nothing as anchored** until fixed | Being fixed |
| R5 | Anchoring and publication | Medium: no way back to signing after a real restore of the system database; target credentials reach other holders only once; one hanging target holds up a pass; the last step does not check again that evidence is of its own checkpoint; one wrong answer of a group retires a real chain for good. TSA and OpenTimestamps tested against local fakes only; the "anchored" outcome through the Bitcoin header source could not be shown | Open or being fixed |
| R6 | Ledger publication | Fixes of the first review of the publication hold (second review); the fixes of the second review are not reviewed. When every copy of the `published.json` record is lost, only a mirror or an auditor with a later checkpoint shows a restore | Residual risk stated |
| R7 | Verifier | Four medium defects of the review of 2026-11-19 fixed, not reviewed; anchor checks and client-signature checks not reviewed | Unreviewed |
| R8 | Ledger guard | A role that is not a superuser could keep a ledger lock without bound through subtransactions; the fix (lock-taking functions only as a statement of their own) is not reviewed. Client signatures were judged ready by the second review | Unreviewed fix |
| R9 | Table lifecycle (phase 9) | Fixes of the critical and high findings of the online copy are confirmed by the second review, which found two more high defects (a function of a non-superuser ran as superuser during the copy; a float key change could be lost with low `extra_float_digits`) and four medium ones; these fixes and increment 4 (`undistribute_table`, `alter_distributed_table`) are not reviewed. A statement touching a plain and a distributed table together keeps a narrow window | Unreviewed |
| R10 | Query pushdown (2b) | All thirteen steps built; fixes of the review of step 13 not reviewed; two tests owed from earlier steps. A cursor without `SCROLL` over a pushed ordered query cannot scan backward (named difference that stays) | Unreviewed fixes |
| R11 | `kingres_columnar` | Two high findings being fixed: a `REPEATABLE READ` transaction older than a compaction finds no rows through an index built after it; a role that may insert can use up row numbers with rolled-back transactions until `VACUUM FULL`. Parallel scan, B-tree indexes, logical decoding of inserts and space reuse were reviewed once and are not reviewed again. Insert-only: no `UPDATE` or `DELETE` | Open |
| R12 | `kingres_timepart` 0.2 | The review found one high defect (a column or unique index added during the conversion lost), four medium, seven low; fixes not reviewed. One stays: a `REPEATABLE READ` or `SERIALIZABLE` transaction older than the swap that has not read the table sees the partition empty. The 0.1 review did not cover the seal and the owner-driven path in depth | Unreviewed; one stated limit |
| R13 | `kingres_sketch` | One low finding open | Open |
| R14 | Phase 13 | Two warnings of the preview and five integration tests missing | Open |
| R15 | Console | `npm audit` lists a moderate advisory of `glob` still open | Open |

## 2. Reviews owed (from the worklog)

Step 13 of phase 2b; failover increments 4 to 7 and the fixes; the journal of the map group failover that survives a restart of `kingresd`; the fixes of anchoring and publication; the control plane and packaging on PostgreSQL 19 beyond the integration suite and package tests the README names. The README states the control plane integration suite passes on 18 and 19 (phase 3 row) and elsewhere that the control plane and packaging "have not been checked on 19 yet": the two statements differ in scope and the second looks like older text.

## 3. Architectural risks

| Risk | Source | Mitigation named in the sources |
|---|---|---|
| No global snapshot: a cross-group read can see a partially committed distributed transaction; serialisable only per node | [ADR 0009](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0009-two-phase-commit-no-global-snapshot.md) | Documented; single-group transactions are fully correct; a test documents the anomaly; phase 8 (future roadmap) |
| Map group as single point of failure and DDL bottleneck | architecture.md risks | Synchronous standby, map copied to every node; failover of the map group is built, unreviewed |
| A server that takes over a failed neighbour runs two primaries and carries the load of both | architecture.md risks | Capacity headroom; "restore preferred primaries" |
| The ledger detects but does not prevent; a database can be dropped with its ledger by roles with the privileges of its owner | `kingres_ledger` README, architecture.md | External anchoring, a monitor, `ledger_status` lists such roles |
| Rebase cost on each new PostgreSQL major | architecture.md risks, ADR 0001, ADR 0023 | Thin fork, three core patches, one source with a compat header; the most exposed parts are the planner integration of `kingres_shard` and `kingres_columnar` |
| Maintenance burden of features on sharding (multi-node removed elsewhere) | architecture.md risks | Tests of each feature on a cluster; one line of work at a time on `contrib/kingres_shard` because parallel changes have conflicted before |
| Setup wizard of an uninitialised node claimed by someone on the network | architecture.md risks | One-time setup token, loopback only until used |
| CA key held by one server, not escrowed | control plane README | Alert `certificateAuthorityUnavailable`; operator restores from backup |
| Not all servers can be trusted: a compromised member | control plane README ("What a compromised member can still do") | Stated trust model: every server is fully trusted |
| Trademark | architecture.md | The name KingresDB; "derived from PostgreSQL" notice |
| Licence | ADR 0004, ADR 0024 | No Citus code; own code AGPL-3.0-only |
| Dependence on background knowledge ("Needs verification" items) | architecture.md | Tick off each item before the phase; items marked throughout the document, several superseded by decisions (for example the bundled etcd and Patroni items by ADR 0021) |
| Time between a committed ledger transaction and a published digest | `kingres_ledger` README | Block interval plus digest interval; anchoring shortens it |

## 4. Open questions and decisions still to be taken or verified

- **Phase 12 storage** ([analytics-phase12-storage.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-storage.md), section 17): a real resource manager id must be reserved on the registry before the first release (`RM_EXPERIMENTAL_ID` in development; the id is part of the WAL format); default codec, stripe and chunk sizes to be tuned by a benchmark; `UPDATE` and `DELETE` deferred to a later phase; converting a plain table without blocking not in this part.
- **Phase 12 queries** (section 17): array parameters for shipped rows (revisit if the bound becomes the complaint); no fallback to the scan on overflow of `repartition_max_bytes` (an error instead); cross-type key equalities not in this phase; widening an earlier pushdown path to `ON CONFLICT DO UPDATE`.
- **Phase 9** (section "Open questions"): sequences of distributed tables stay node-local (a later phase may give per-node ranges); a time-partitioned table with more than 20 000 leaves is refused at `max_partition_leaves`, a design target that tests must measure; the online variant is chosen automatically above 100 000 estimated rows, a threshold to be a control plane setting.
- **Phase 10** (designed, not built): thresholds of automatic rebalancing (0.15, 300 s, 600 s, 3600 s) are to be tuned by measurement and recorded; splits of very large buckets may fail often enough to revisit "undo, do not continue".
- **Phase 11** (designed, not built): default placement rule of schemas, default mode for a new database.
- **Upgrades of a cluster between PostgreSQL majors** are not designed ([ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)).
- **Rolling upgrade procedure** and the exact mechanism of the old "Needs verification" list are partly settled by later ADRs; the architecture document says the ADRs win where they differ.

## 5. Technical debt

- **Documentation drift**: the README's phase table states "state on 2026-11-17" and is extended later; its phase 5 row begins with "automatic failover and switchover are not built" and goes on to describe them as built. The text of the control plane README about leader change ("not implemented") predates the map group failover.
- **Review backlog**: fixes pile up faster than reviews confirm them; every area above with "not reviewed" is such debt.
- **Tests**: several phase 13 integration tests and two tests of phase 2b are owed; the two failover cluster tests that failed once in twelve runs at their last step passed five more times each and no defect was found, but they are timing-dependent.
- **Large documents**: the extension and control plane READMEs are very long (the extension README alone exceeds 300 KB); a reader needs the wiki pages to navigate them.
- **No automated build service by decision**: checks depend on discipline and local runs.

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_ledger/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase9.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase10.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase11.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/analytics-phase12-queries.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-timepart-0.2.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-shard-phase9-rebuild.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingres-columnar-c5-c8.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0001-thin-fork-with-extensions.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0004-postgresql-license-no-citus-code.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0021-failover-in-kingresd.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md
