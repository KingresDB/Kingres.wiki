# Release Notes

**State: unreleased.** KingresDB has no release and no beta, and nothing is tagged. The project owner decided on 2026-11-15 that the first release contains every phase of the roadmap except phase 8, and that nothing is tagged or published before all of them are finished. Releases will be named `kingres-<version>-pg18` and `kingres-<version>-pg19` (see [[Release Process]]). No release version number has been chosen, and this page invents none.

What follows is a summary, by date, of what was built, taken from the dated [work log](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md). The work log is the authority; it also lists, for each entry, how the work was verified and what stayed open. For the current review state read [[Status and Roadmap]] and [[Limitations and Known Issues]].

## Versions in the current build

From the packaging README, the package build carries:

| Item | Version |
|---|---|
| `kingres_shard` | 0.7 |
| `kingres_ledger` | 0.3 |
| `kingres_sketch` | 1.0 |
| `kingres_timepart` | 0.2 |
| `kingres_columnar` | 0.2 |
| REST contract (`openapi.yaml`) | 0.13.0 |
| Package recipe and image tag | `0.1.0` (`kingres_0.1.0+pg18-<revision>_amd64.deb`, `kingres:0.1.0-pg18`, and the same for 19) |
| Upstream | PostgreSQL 18.7 (`REL_18_7`) on `kingres-18`; PostgreSQL 19 release candidate 2 (`REL_19_RC2`) on `kingres-19` |

Every install of an extension has an upgrade path; `ALTER EXTENSION ... UPDATE` is tested from `kingres_shard` 0.6, `kingres_ledger` 0.1, `kingres_timepart` 0.1 and `kingres_columnar` 0.1. See [[Upgrades]].

## 2026-11-20

- Phase 2b steps 7 to 13: partial aggregation, objects of extensions (the `kingres_sketch` aggregates run in part by the groups), sort and limit by the groups, the join of tables placed together done by the groups, the remaining tests. No SQL object was added; they ship in `kingres_shard` 0.7. A node that lacks an extension a statement uses is reported as lacking it (`KS001`).
- Independent reviews: steps 6 to 12 (one critical defect, a `HAVING` condition without an aggregate returned every group on two paths; fixed), step 13 (no wrong answer in 5120 generated statements per major; three medium defects fixed, not reviewed again), the online rebuild of phase 9 (two high defects, fixed).
- Phase 9 increment 9.4: `undistribute_table` and `alter_distributed_table`, blocking and online.
- Failover: automatic failover (off by default), switchover of a group (`mode: graceful`), the failover of the map group. A review of increments 4 to 7 found three high defects, being fixed.
- Anchoring: the review of the wiring into `kingresd` and of the publication fixes found one open high finding.
- `kingres_timepart` 0.2: conversion of old partitions to columnar storage and back; its review found one high defect, fixed. `kingres_columnar` 0.2 additions reviewed once; two high findings being fixed.
- Two moderate npm advisories in build tools of the console and of the contract check were fixed by raising the versions.

## 2026-11-19 (three entries)

- Phase 2b: the row router (a multi-row `INSERT`, `INSERT ... SELECT` and `COPY FROM` routed row by row, `kingres_shard.enable_bulk_routing`, `enable_copy_routing`), the colocated `INSERT ... SELECT` run whole by each group, closed queries run whole by each group (step 6). `kingres_shard` 0.6 had no change of a table, view or signature; 0.7 followed.
- Phase 9 increments 9.1 to 9.3 (`kingres_shard` 0.7): the report of what prevents a change, `create_distributed_table` of a table that holds rows (blocking), and the online form `create_distributed_table_concurrently`. Their review found a critical defect (a change committed by a transaction already open when the call began was lost), fixed.
- Failover in `kingresd`: increment 3 (a failover started by hand, with a dry run), the old primary back as a standby (`pg_rewind` or a new copy), the console for failover, then the failover of the map group (REST contract 0.13.0).
- Phase 7 in `kingresd`: the keys (creation, rotation, retirement, revocation, trust file), the collector and the publication (a transparency log per chain, an aggregate log per database, signed checkpoints, a publication listener), anchoring with three kinds of target (WORM object store, RFC 3161, OpenTimestamps), contract 0.11.0 and 0.12.0.
- The verifier reads a publication, checks aggregates, bundles and client signatures, follows key events from a pinned trust file, has a monitor, and checks anchors.
- `kingres_ledger` 0.3: client signatures, two fix rounds, and the second review judged the policy reliable.
- `kingres_columnar` 0.2: unique indexes and primary keys, a parallel scan, logical decoding of inserts, reuse of free space; the fixes for the twelfth review.
- Console: the Ledger page (keys, anchoring, client keys, bundles, divergence, audit of the publication), the failover console, contract 0.12.0.
- Packaging: the new versions of the extensions.

## 2026-11-18 (three entries)

- Failover in `kingresd`: increments 0 to 2 (standbys in the catalog, leases and instances per group, lease transfer, read calls); their fixes (FO-01 to FO-16); increment 3.
- Phase 7 libraries in `kingresd`, written and reviewed (keys and logs three times, anchoring five times): an encrypted key file, the Merkle tree in tiles, signed checkpoints, proofs; WORM stores, RFC 3161 and OpenTimestamps.
- `kingres_ledger` 0.3: the guard that makes the ledger tables writable by the extension's code only (several more reviews), then client signatures.
- The verifier: further fix rounds; reviews ended after the eighth on the reviewer's advice.
- `kingres_shard` 0.5: fixes for the fourth, fifth and sixth reviews of the call sequences (`kingres_shard.control_call_timeout`, `KS015`).
- `kingres_columnar` 0.1: the eleventh and twelfth reviews and fixes; the closing check on 2026-11-18 closed the review track of 0.1.
- Phase 2b steps 1 and 2: one bucket lookup, the check that tables are placed together, pruning of shard groups; the review compared about 22 000 generated statements with a single node and found no wrong answer.
- Console follows contract 0.10.0 and 0.11.0.

## 2026-11-17

- `kingresd` stabilised: the changes that end the failures of complete runs of the integration suite.
- A write guard for the ledger (the library writes the ledger tables, SQL cannot call a write) after a critical review finding.
- `kingres_shard` 0.5: three reviews and two fix rounds of the call sequences; the design of failover and switchover in the control plane (ten increments).
- `kingres_columnar` 0.1: further reviews and fix rounds (sixth to ninth).
- The verifier and `kingres_ledger` 0.3 part A: three reviews and fixes.
- Phase 2b step 1 and the libraries for anchoring begun.

## 2026-11-16 (two entries)

- The history of both branches was rewritten once, at the request of the project owner.
- Phase 4: rebalancing driven by the control plane (plan by bucket count, one move at a time, stop and start again, takeover, reports) and its independent review and fixes.
- `kingresd` ported to PostgreSQL 19; the packages, the image and the package tests on 19.
- Phase 7 (signing, anchoring, publication, aggregate digest) designed and begun: the verifier's checks of signed checkpoints, tile logs and consistency proofs, and `kingres_ledger` 0.3 functions.
- Fix rounds and reviews in `kingres_shard` 0.5, `kingres_columnar`, `kingres_sketch`, `kingres_timepart` and the verifier.

## 2026-11-15 (three entries)

- One extension source for PostgreSQL 18 and 19 ([ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)) and two product branches, `kingres-18` and `kingres-19`.
- `kingres_shard` 0.3, 0.4 and 0.5: bucket moves and their review; the fix round for the reviews of 0.2 and 0.3; standby nodes, `kingres.promote_node`, prepared transactions across a failover, distributed deadlock detection, `kingres.create_restore_point`.
- `kingres_sketch` 1.0, `kingres_timepart` 0.1 and `kingres_columnar` 0.1, with their first reviews.
- High availability part 1 in `kingresd`: heartbeats, leases with self-fencing, the watchdog `kingres-watchdog`, standbys, the client entry point (contract 0.7.0).
- Phase 13: configuration from the console (contract 0.8.0).
- Control plane with several servers in a cluster, certificates, cluster-wide reads, a real three-node cluster test, independent reviews and fix rounds; REST contract 0.4.0, 0.5.0 and 0.6.0 (71 paths and 88 operations at 0.6.0).
- Licence: KingresDB's own code is AGPL-3.0-only ([ADR 0024](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md)).
- Roadmap: phases 9 to 12 added; the first release is every phase except phase 8.

## 2026-11-14 (four entries)

- Phase 0: the repository, the build environment (WSL2) and the minimal rebrand (core patches KP-0001 and KP-0002).
- Phase 1: `kingres_shard` 0.1; first increment of the ledger, `kingres_ledger` 0.1; REST contract 65 paths and 82 operations; the panel framework changed to Vue 3.
- First independent reviews of both extensions and their fix rounds; REST contract 0.2.0; the first control plane and web panel.
- `kingres_shard` 0.2 (phase 2a), `kingres_ledger` 0.2, the standalone verifier `kingres-verify`, packaging (release build recipe, container image, development cluster, Debian package), REST contract 0.3.0 (69 paths and 86 operations), the control plane up to one real server.

## Sources

- [kingres/docs/worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
- [kingres/docs/adr/0023-one-extension-source-for-several-majors.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)
- [kingres/docs/adr/0024-agpl-for-kingresdb-code.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md)
