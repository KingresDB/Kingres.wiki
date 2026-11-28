# Architecture Risks and Technical Debt

This page is arc42 chapter 11. It collects the limits and risks that the repository states for the first release: [limitations.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md), the "Known limitations" of the [changelog](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/CHANGELOG.md) (section 0.1.0, published on 2026-11-28), and the risk table of [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md). Those documents are the authority; when they change, they win. For the user-visible view see [[Limitations and Known Issues]]; for the phases see [[Status and Roadmap]]. The reviews of each part and what they found are in [kingres/docs/reviews](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/reviews) and the [work log](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md).

## 1. Limits and risks of the first release

| # | Area | Limit or risk | Source |
|---|---|---|---|
| R1 | Consistency | No global snapshot: a statement that spans shard groups reads each group at its own snapshot, so a reader can see a transaction's effects on one group before another; `SERIALIZABLE` is per node only. Atomic visibility of distributed transactions is phase 8, in design and not built (it is not a global snapshot) | [ADR 0009](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0009-two-phase-commit-no-global-snapshot.md), limitations.md |
| R2 | Ledger | One ledger chain per shard group with the aggregate digest of phase 7; no multi-node ledger with consensus (phase 8, in design, not built) | limitations.md |
| R3 | High availability | Failover is new in this release: test your recovery procedure on your own cluster. Automatic failover is off by default. Two failures at once, and a failure during a rebalance, are not tested on a cluster. A cluster of one server has no failover. A failover cannot restore data that no standby had; a real request must accept that explicitly | limitations.md, changelog |
| R4 | Map group failover | A hard failover or a planned switchover of the map group whose candidate then dies cannot be released through REST when the map group has only one standby (every REST call answers 503). The way out is the local command `kingresd -release-map-hold -lost <serverId> -accept-data-loss` on the server of the old leader. The declaration `lostServerId` needs a second standby, a session with a SCRAM password and a current cache of the administrators' keys (`admin-keys-max-age`, 72 hours by default) | limitations.md, [ADR 0026](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0026-the-candidate-of-the-map-group-receives-the-proof-of-the-operators-session.md) |
| R5 | Certificate authority key | The escrow of the CA key is off until an administrator switches it on; a server that holds a copy can become the authority. Without it the new leader after a map group failover raises `certificateAuthorityUnavailable` until the operator restores `pki/ca.key` and `pki/revoked.json` from a backup. There is no automated backup of the key | limitations.md, operator guide |
| R6 | Transfers | Table CSV transfer is off by default, needs TLS and is limited to 2 GiB of decompressed CSV (256 MiB for a reference table). A database export and import carry no roles, grants, functions, triggers, policies or large objects; a ledger table restarts its chain ([ADR 0028](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0028-ledger-tables-are-carried-as-data-and-restart-their-chain.md)). A change of the manager leader at every step of a table transfer or of a database import is not tested on a cluster. An import that cannot go on is paused and needs an operator; the rules are in limitations.md | limitations.md, changelog |
| R7 | Anchoring and publication | Anchoring to RFC 3161 authorities and OpenTimestamps was tested against local fakes only. The check `anchors` of a verification and a scheduled audit of the publication are not built. Not in the first release: an external signer command, publication mirrors and the anchor probe from another server | limitations.md, changelog |
| R8 | Ledger | A check inside the database is relative to a digest kept elsewhere. A database can be dropped with its ledger by every role that has the privileges of its owner or can `SET ROLE` to it. After a restore of the system database the operator accepts the loss and the logs fork against what was published ([ADR 0025](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md)). The signing key's passphrase and the private keys must be backed up by the operator, apart from each other | limitations.md |
| R9 | Sharding | The row-moving distributed scan is slow for large tables by design; it is the fallback that answers every statement. Pushdown makes some differences visible (a cursor without `SCROLL` cannot scan backward; a pushed statement can fail with `KS001`; floating point aggregates can differ in the last digits). A number of shapes are not pushed or are refused (`UPDATE ... FROM` and `DELETE ... USING` across tables, some `MERGE` shapes). The number of buckets is fixed at creation; a bucket split cannot be undone | [ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md), limitations.md |
| R10 | Columnar storage | `kingres_columnar` is append-only (no `UPDATE` or `DELETE`), has B-tree indexes only, no TOAST and no vectorised execution; `CREATE INDEX CONCURRENTLY` and `REINDEX CONCURRENTLY` are refused. It must be preloaded by every instance for as long as its WAL exists; restart the standbys of a group before its primary | limitations.md, [packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md) |
| R11 | Time partitioning | A `REPEATABLE READ` or `SERIALIZABLE` transaction whose snapshot is older than a conversion and has not read the table yet sees the converted partition empty. Retention and conversion of columnar partitions need `kingres_columnar` 0.2 on every server | limitations.md |
| R12 | Upgrade | A cluster runs one PostgreSQL major; there is no move between majors. A planned switchover must not run while servers of two versions run | limitations.md, [[Upgrades]] |
| R13 | Packaging | Debian package and container image for amd64 on Ubuntu 24.04 in 0.1.0 and 0.1.1 (no RPM there); from the release after 0.1.1 also an RPM for the RHEL 9 family, tested on AlmaLinux 9 only and not with SELinux enforcing; no arm64. Packages and images are not signed (the checksums are signed since 0.1.1), there is no apt or dnf repository, no SBOM, and the images of the releases are on Docker Hub (`kingres/kingres`), not in a registry of the project. No automated backup and no point-in-time recovery configuration | limitations.md, changelog |
| R14 | Console and control plane | `kingres-cli` is built on the main branch and ships with 0.2.0 ([[Command Line Client]]); 0.1.0 and 0.1.1 have none. The Extensions tab shows whether an extension is preloaded but not its install state in a database. Some table operations started on another server's instance are not shown, and a server that went back to the last good configuration file is not shown as such (both marked Open in limitations.md) | limitations.md |
| R15 | Legal | The name deliberately avoids the PostgreSQL marks; a legal review of the name is still open | limitations.md |

## 2. Resolved since the first version of this page

- The WAL resource manager id of `kingres_columnar` is no longer experimental: it uses the registered id 255 (`KingresColumnar` on the PostgreSQL wiki list of custom resource managers). WAL that a development build wrote under the experimental id 128 is not replayed by this version.
- Failover of the map group, the planned switchover of the map group, the hard failover while its server is alive, and the escrow of the CA key are built.
- Phases 9 to 13 and 14 (table lifecycle, elasticity, distributed schemas, analytics, configuration, export and import) are built.

## 3. Architectural risks

| Risk | Source | Mitigation named in the sources |
|---|---|---|
| No global snapshot: a cross-group read can see a partially committed distributed transaction | [ADR 0009](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0009-two-phase-commit-no-global-snapshot.md) | Documented; single-group transactions are fully correct; a test documents the anomaly; phase 8 (in design, not built) |
| Map group as single point of failure and DDL bottleneck | architecture.md risks | Synchronous standby, map copied to every node, failover and switchover of the map group |
| A server that takes over a failed neighbour runs two primaries and carries the load of both | architecture.md risks | Capacity headroom; "restore preferred primaries"; alerts |
| The ledger detects but does not prevent | `kingres_ledger` README, architecture.md | External anchoring, publication; `ledger_status` lists roles that can drop a database |
| Rebase cost on each new PostgreSQL major | architecture.md risks, [ADR 0001](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0001-thin-fork-with-extensions.md), [ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md) | Thin fork, a small register of core patches, one source with a compat header; the most exposed parts are the planner integration of `kingres_shard` and `kingres_columnar` |
| Maintenance burden of features on sharding | architecture.md risks | Tests of each feature on a cluster; one line of work at a time on `contrib/kingres_shard` because parallel changes have conflicted before |
| Setup wizard of an uninitialised node claimed by someone on the network | architecture.md risks | One-time setup token, loopback only until used; the container image accepts remote setup, guarded by the token only, so publish its ports on `127.0.0.1` |
| A compromised member of the cluster | control plane README | Stated trust model: every server of a cluster is fully trusted by every other |
| A user database that plants objects in the schema of an extension | [[Security Model]] | The extensions and `extguard` check the schema before a superuser reads or calls anything in it |
| Trademark | architecture.md | The name KingresDB; "derived from PostgreSQL" notice; legal review open |
| Licence | [ADR 0004](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0004-postgresql-license-no-citus-code.md), [ADR 0024](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md) | No Citus code; own code AGPL-3.0-only |
| Time between a committed ledger transaction and a published digest | `kingres_ledger` README | Block interval plus digest interval; anchoring shortens it |

## 4. Open questions

- **Phase 15** (management of third-party extensions) is designed and comes after the first release; extensions that duplicate a function of KingresDB are refused.
- **Moving a cluster between PostgreSQL majors** is not designed ([ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)).
- **Phase 8** (atomic visibility of distributed transactions, and a multi-node ledger with witnesses and a BFT notary of checkpoints) is in design since 2026-11-28 and not built; no core patch of PostgreSQL is made (ADR 0032), it is off by default once built, and the limits above hold until it is released.
- The "Open questions" sections of the design documents ([kingres/docs/design](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/design)) list the rest per phase.

## 5. Technical debt

- **Long documents**: the extension and control plane READMEs are very long; some sections of the control plane README keep the wording of the increment in which they were written (the README says so, and its table "What is implemented" is current). A reader needs the wiki pages to navigate them.
- **No automated build service by decision**: checks depend on discipline and local runs.

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/guide/limitations.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/CHANGELOG.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/README.md
