# KingresDB

KingresDB (short name `kingres`) is a database derived from PostgreSQL. It is a thin fork: a small set of core patches, and most of the new behaviour in extensions and in a separate control plane. It adds:

- **Sharding.** Tables are split into a fixed number of hash buckets spread over several servers (`kingres_shard`). See [[Sharding]].
- **A tamper-evident ledger.** Ledger tables keep a hash chain and Merkle blocks, so changes to history can be detected. Digests can be signed, published and anchored outside the database (`kingres_ledger`, `kingresd`, and a standalone verifier). See [[Ledger]] and [[The Verifier]].
- **A cluster control plane and web console.** Every node runs `kingresd`, which serves a REST API and a web panel for creating or joining a cluster, managing databases, users and servers, rebalancing and failover. See [[Control Plane and REST API]] and [[Web Console]].
- **Analytics extensions.** Approximate aggregates, time partitioning and columnar storage (`kingres_sketch`, `kingres_timepart`, `kingres_columnar`). See [[Analytics Extensions]].

KingresDB is built for PostgreSQL 18 (branch `kingres-18`, the default branch) and for PostgreSQL 19 (branch `kingres-19`), from one source of each extension.

KingresDB is derived from PostgreSQL. It is not PostgreSQL and is not endorsed by the PostgreSQL project.

## Status

**There is no release and no beta yet.** The first release will contain every phase of the roadmap except phase 8, which is future roadmap. Some phases are done, some are built but not independently reviewed, and some are still being built. Several reviews found defects that are fixed but not yet reviewed again, and a few findings are still open. In particular:

- Failover and switchover in the control plane must not be relied on yet. See [[High Availability]].
- Nothing may be treated as anchored outside the database until an open high finding in the anchoring code is fixed. See [[Ledger Anchoring]].
- The publication of the ledger: a second review found that the fixes for its first review hold, and it found new defects in the restore path and in anchoring that are being fixed. See [[Ledger Signing and Publication]].

The exact state of every phase, with links to the design documents and to the review reports, is on [[Status and Roadmap]]. This wiki states open findings plainly; where it says a part is unreviewed, it is.

## Map of the documentation

The wiki follows the standard documentation set. The sidebar groups the same pages.

### 1. Product documentation

| Page | Content |
|---|---|
| [[Product Overview and Features]] | What exists and what is planned, by component and phase |
| [[Status and Roadmap]] | The phase table, with the state of every review |
| [[User Guide]] | SQL usage of every extension, with worked examples; details in [[Sharding]], [[Sharding Query Pushdown]], [[Sharding Table Lifecycle]], [[Ledger]], [[The Verifier]] and [[Analytics Extensions]] |
| [[Administrator Guide]] | [[Cluster Setup]], [[Servers Databases and Roles]], [[Rebalancing]], [[High Availability]], [[Configuration]], [[Upgrades]] |
| [[REST API Reference]] | Operations, authentication, errors and versioning of the contract; see also [[Control Plane and REST API]] |
| [[Web Console]] | A guide to every page of the console |
| [[Limitations and Known Issues]] | Open findings and stated limits |
| [[Release Notes]] | Unreleased; what has been built, by date |

### 2. Architecture (arc42, with C4 diagrams)

[[Architecture]] is the entry and the map. The chapters are [[Architecture Introduction and Goals]], [[Architecture Constraints]], [[Architecture System Context]], [[Architecture Containers]], [[Architecture Components]], [[Architecture Runtime Views Sharding]], [[Architecture Runtime Views Availability and Ledger]], [[Architecture Deployment]], [[Architecture Crosscutting Concepts]] (with [[Security Model]]), [[Architecture Decisions]], [[Architecture Quality Requirements]] and [[Architecture Risks and Technical Debt]]. The platform view and the capability map are in [[Enterprise Architecture]].

### 3. Data architecture

[[Data Architecture]] is the entry. The models are [[Data Model Sharding]], [[Data Model Ledger]], [[Data Model System Database]] and [[Data Model Analytics]]. Then [[Data Lifecycle]], [[Backup Restore and PITR]], [[Data Security]] and [[Data Quality and Integrity]].

### 4. Development documentation

[[Building from Source]], [[Development and Testing]], [[Repository Layout]], [[Coding Standards]], [[Branching and Synchronisation]], [[Testing Strategy]], [[Review Process]], [[Release Process]] and [[Contributing]].

### 5. Operations

[[Operations]] is the entry. [[Installing and Packaging]], [[Upgrades]], [[Backup Restore and PITR]], [[Monitoring and Alerts]], [[Runbooks]] and [[Troubleshooting]].

### 6. Glossary and FAQ

[[Glossary]] and [[FAQ]].

## Where to start

| You want to | Read |
|---|---|
| Know what KingresDB is and what is built | [[Product Overview and Features]] |
| Understand the design | [[Architecture]], then [[Glossary]] |
| Try SQL on the extensions | [[User Guide]] |
| Build it | [[Building from Source]] |
| Install a package or run a container | [[Installing and Packaging]] |
| Run and configure a cluster | [[Administrator Guide]] and [[Operations]] |
| Fix a problem | [[Troubleshooting]] and [[Runbooks]] |
| Work on the code | [[Development and Testing]] and [[Contributing]] |
| Find a quick answer | [[FAQ]] |

## Repository

- Source: <https://github.com/KingresDB/Kingres> (default branch `kingres-18`; `kingres-19` builds the same extensions against PostgreSQL 19).
- The KingresDB-specific code and documentation are in `kingres/` and `contrib/kingres_*`. Everything else in the tree is the PostgreSQL source it is based on.
- Start with the [README of the project](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md), which holds the phase table and the repository map.

## Licence

KingresDB's own code is released under the GNU Affero General Public License, version 3 only (`AGPL-3.0-only`). PostgreSQL's code keeps the PostgreSQL License. See [[Contributing]] and the footer of each page.

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
- [kingres/docs/adr/0024-agpl-for-kingresdb-code.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md)
