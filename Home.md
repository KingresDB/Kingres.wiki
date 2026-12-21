# KingresDB

KingresDB (short name `kingres`) is a database derived from PostgreSQL. It is a thin fork: a small set of core patches, and most of the new behaviour in extensions and in a separate control plane. It adds:

- **Sharding.** Tables are split into a fixed number of hash buckets spread over several servers (`kingres_shard`). See [[Sharding]].
- **A tamper-evident ledger.** Ledger tables keep a hash chain and Merkle blocks, so changes to history can be detected. Digests can be signed, published and anchored outside the database (`kingres_ledger`, `kingresd`, and the standalone verifier `kingres-verify`). See [[Ledger]] and [[The Verifier]].
- **A cluster control plane and web console.** Every node runs `kingresd`, which serves a REST API and a web panel for creating or joining a cluster, managing databases, users and servers, rebalancing and failover. See [[Control Plane and REST API]] and [[Web Console]].
- **Analytics extensions.** Approximate aggregates, time partitioning and columnar storage (`kingres_sketch`, `kingres_timepart`, `kingres_columnar`). See [[Analytics Extensions]].

KingresDB is built for PostgreSQL 18.7 (branch `kingres-18`, the default branch) and for PostgreSQL 19.0 (branch `kingres-19`), from one source of each extension.

KingresDB is derived from PostgreSQL. It is not PostgreSQL and is not endorsed by the PostgreSQL project.

## Status

**The current release is 0.5.6, published on 2026-12-21** (for PostgreSQL 18.7 and 19.0). It supersedes 0.5.5 (2026-12-20), 0.5.4 (2026-12-19), 0.5.3 (2026-12-19), 0.5.2 (2026-12-17), 0.5.1 (2026-12-16), 0.5.0 (2026-12-15), 0.4.1 (2026-12-13), 0.4.0 (2026-12-12), 0.3.1 (2026-12-07), 0.3.0 (2026-12-05), 0.2.3 (2026-12-04), 0.2.2 (2026-12-02), 0.2.1 (2026-12-02), 0.2.0 (2026-11-30), the first release 0.1.0 and its patch release 0.1.1 (both 2026-11-28); 0.1.0 has a wrong answer of the pushdown of some outer joins, which every later release fixes, so install 0.5.6. There is one release per PostgreSQL major: [kingres-0.5.6-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.5.6-pg18) and [kingres-0.5.6-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.5.6-pg19), each with the Debian packages (Ubuntu 24.04, Debian 12 and Debian 13), the RPM packages (RHEL 9 and 10 families, Fedora 44 and 45), the optional packages, the image archives, the signed checksums (in several signed parts) and the signed image digests. The pages of the earlier releases are marked as superseded.

**What 0.5.6 changes** (the sixth patch release of the 0.5 line, 2026-12-21; the notes are on [[Release Notes]]). It has no Breaking list and no migration, and `kingres_shard` stays at 0.14. It brings the fixes of the GitHub issues 101 to 114 and 116: a rebalance that balances each sharded database on its own, a bucket move on PostgreSQL 18, a statement that waits for a server that cannot be reached ends with its `statement_timeout`, change data capture from PostgreSQL 15 and 16, the repair of the ledger of a database restored from a dump, a backup run that is not started while archiving waits for its restart, and a clear answer from the survivor of a two-server cluster; it adds the guide page on a value unique across shard groups; REST contract 0.61.0, additive.

**What 0.5.5 changed** (the fifth patch release of the 0.5 line, 2026-12-20). It has no Breaking list and no migration, and `kingres_shard` stays at 0.14. It fixes the console and control-plane faults found with the screenshots of 0.5.4, ends the SSL "unexpected eof" lines that `kingres_shard` sessions left in the logs of the other servers, and makes `kingres_shard.serializable_across_groups` a cluster-only parameter whose setting is described (issue 54); REST contract 0.60.0, additive.

**What 0.5.4 changed** (the fourth patch release of the 0.5 line, 2026-12-19). **It had a short Breaking list**: a change data capture source whose host name resolves to a refused address is refused again whenever a runner logs in, and IPv4 addresses inside Teredo or the local-use NAT64 prefix are judged as the address they carry (see [[Upgrades]]).

- **Help beside every page of the console** (the Help button and the `h` key), **a step that blocks an action taken where the action waits** ("Turn on ... now", with a confirmation), and **a fresher look**. See [[Web Console]].
- **Go 1.27.5** for every Go program (four findings of the Go standard library), the fixes of a third and a fourth review of the whole system (pull requests 95 and 96), the items that review had left open (pull requests 97 and 98: `kingres_shard` 0.14, console fixes, small fixes of the control plane), and `PATCH /backup/settings` that can repair a stored settings document.
- REST contract 0.59.0 (only descriptions corrected); no migration; `kingres_shard` goes from 0.13 to 0.14 and is updated in every database that has it, the other extensions keep their versions. See [[Upgrades]].

**What 0.5.3 changed** (the third patch release of the 0.5 line, 2026-12-19). **It has no Breaking list**; the Breaking list of 0.5.2 on [[Upgrades]] still applies if you upgrade from 0.5.1 or earlier.

- **The console offers the step an action waits for, and the way back**: a link to the exact tab or the step in place, "Back to <page>" afterwards, and a dialog you left to take that step reopens with what you typed (never a password, key or acknowledgement). See [[Web Console]].
- **Change data capture from MySQL, MariaDB, SQL Server, Oracle and Db2 is repaired**: the server now sees the package `kingres-cdc`, `GET /cdc/servers` and the test of a source work, and a mirror on Kubernetes is refused with 422 `not_available_in_container`. See [[Change Data Capture]].
- **`add_node`** confirms the prepared transaction of a node being added when it can (the node needs plpgsql), and a locale set for the server no longer makes a former primary rewind for nothing.
- REST contract 0.59.0 (additive); no migration and no extension script changes. See [[Upgrades]].

**What 0.5.2 changed** (the second patch release of the 0.5 line, 2026-12-17). **It has a Breaking list: read it on [[Upgrades]] before you upgrade from 0.5.1 or earlier.**

- **An MCP server for AI agents** (new): `kingres-cli mcp serve` lets an AI agent work with the cluster as the person who signed in, never with more than that sign-in may do, and every change needs the person's confirmation except a short safe list. See [[MCP Server]].
- **A planned switchover without the long pause**: on a cluster with two standbys per group it stopped the writes for 134 s and rebuilt a server that needed no rebuild; the measured time is now 9 s to 16 s in all, and the old primary comes back by a plain start when the shutdown checkpoint is proven. The false critical alert "write guard broken" while a server is down is fixed. See [[High Availability]].
- **A stricter REST server and command line** (contract 0.58.0, one operation added, not only additive): S3 endpoints in shared address space (Tailscale) are refused, `DELETE /databases/{databaseName}` needs `confirm`, `kingres-cli query` keeps the case of column names, and nine commands will need `--yes` from 0.6.0. 41 new `kingres-cli` commands cover administration that needed `api call`. See [[Command Line Client]] and [[REST API Reference]].
- No migration and no extension script changes. See [[Upgrades]].

**What 0.5.1 changed** (the first patch
**What 0.5.1 changed** (the first patch release of the 0.5 line, 2026-12-16; the notes are on [[Release Notes]]):

- **Fixes of the issues 83 to 91.** A paused failover of the map group can be answered while the manager leader is gone, a sharded database gets the primaries of every group in its catalog, a failover of a crashed primary gives a clearer verdict and leaves alerts and reports, a cluster moved to a new image one server at a time is migrated by a loop of `kingresd` (alert `systemMigrationPending`), the upgrade of an image cluster verifies releases, and the extensions of KingresDB itself can be updated from the console. See [[High Availability]] and [[Upgrades]].
- **REST contract 0.57.0** (additive: one alert kind and the upgrade state `mixed`); no migration and no extension change. `kingres-cli server add --group` is removed (`server update --group` sets the group). See [[Control Plane and REST API]] and [[Command Line Client]].
- **Two known issues were found after the freeze** (a planned switch-over that can take much longer than its plan, and a false critical alert while a server is down); both are fixed in 0.5.2. See [[Limitations and Known Issues]].

**What 0.5.0 changes** (the first release of the 0.5 line, made from the main branches; the notes are on [[Release Notes]]):

- **Change data capture** (phase 25): a table or a database of PostgreSQL 15 to 19, MySQL, MariaDB, SQL Server, Oracle or Db2 is mirrored into the cluster, read-only, transaction by transaction, and a cutover turns the mirror into a finished migration. The four non-PostgreSQL sources need the optional package `kingres-cdc` (or the `-cdc` image). Off until an administrator starts a mirror. See [[Change Data Capture]].
- **Live transfer, incoming** (phase 24): a database of another PostgreSQL (15 to 19) is read into a new database of the cluster, with a cutover that checks counts or checksums. Off with `liveTransfer.enabled`. See [[Live Transfer]].
- **Optional packages and images** (phase 16, finished): `kingres-plpython`, `kingres-plperl`, `kingres-jit`, `kingres-dev` and `kingres-cdc`, and the images `-full` and `-cdc`. **JIT is off by default.** See [[Optional Packages and Images]].
- **A primary whose postmaster was killed is started again by `kingresd`**, a new design and shortcuts in the console, a role can be made with a ready SCRAM-SHA-256 verifier, and the fixes of the issues 73 to 82. REST contract 0.56.0, migrations 0060 to 0062, `kingres_shard` 0.13 ([[Upgrades]]).
- **The comparison campaign of phase 17 was not run**: the benchmark and chaos tooling is built, and 0.5.0, 0.5.1, 0.5.2, 0.5.3, 0.5.4, 0.5.5 and 0.5.6 publish no performance figure ([[Benchmark and Chaos Tooling]]).


**What 0.4.1 changed** (the first patch release of the 0.4 line; the notes are on [[Release Notes]]):

- **Fixes for the issues 68 to 72** (a single server that could not reach its own node, a backup run without a restore point, the plan of a restore, the target time of a restore, `archive.timeoutSeconds`) and for the defects of the console check of 0.4.0: servers added at the same time, a warm-up that never started, a cluster overview that missed a dead server, the failover readiness, the sign-in of a role that is in no cluster role. See [[Backup Restore and PITR]].
- **Live transfer: the replication login is limited to the addresses of the target** (`--target-address`). **A start without addresses has to acknowledge `transfer_role_any_address`**, so a script or an older `kingres-cli` that started a transfer by the plain call of 0.4.0 is refused (422 `preflight_failed`) until it adds the addresses or the acknowledgement. See [[Live Transfer]].
- **REST contract 0.54.0**, with no new migration and no new extension version. The step from 0.4.0 needs no restart of the instances ([[Upgrades]]).

**What 0.4.0 added** (the largest release since 0.3.0):

- **Backup and restore** (phase 22): incremental physical backups with a WAL archive, repositories on S3-compatible storage or on directories, schedules, retention, verification, restore points, and the restore of a table, a database, an instance or a whole cluster, from the console and `kingres-cli backup`. Off until an administrator turns it on. See [[Backup Restore and PITR]].
- **Clone and snapshots** (phase 23) of a database and of a table, off by default. See [[Clone and Snapshots]].
- **Live transfer of a database** to another PostgreSQL server (phase 24, the outgoing push), off by default. See [[Live Transfer]].
- **Atomic visibility of distributed transactions and the multi-node ledger** (phase 8): set per database, off by default; not a global snapshot. See [[Atomic Visibility]] and [[Ledger]].
- **One credential store** for every secret that KingresDB keeps for another system. See [[Credential Store]].
- **Adopting a database that SQL made** (issue 59). See [[Adopting a Database]]. Also trusted table owners (issue 57), a time-partitioning policy for a table with a DEFAULT partition (issue 58), the OpenAPI document served by every server (issue 61) and the correct open-alert counts (issue 66).
- **The upgrade of a Kubernetes cluster by the operator**, the image check pod and signed image digests. See [[Kubernetes]].
- **Debian 12 and Debian 13 packages**, REST contract 0.53.0, migrations 0050 to 0059, `kingres_shard` 0.12 and `kingres_timepart` 0.5. See [[Installing and Packaging]] and [[Upgrades]].

The step from 0.3.x into 0.4.x is by hand and restarts the instances; the step from 0.4.0 to 0.4.1 needs no restart of the instances ([[Upgrades]]). Nothing new is switched on by the upgrade. The earlier releases, in short: 0.2.0 added the management of third-party extensions (pgvector and pgaudit bundled), more repartitioned joins and `UPDATE ... FROM` / `DELETE ... USING` on the groups, `kingres-cli`, RPM packages, images on Docker Hub and signed checksums. 0.2.1 brought pg_cron back (bundled, off until it is switched on) and added the check `anchors` of a ledger verification and the scheduled audit of the publication. 0.2.2 and 0.2.3 fixed the failover of a server that vanished and adding a server after a failover. **0.3.0** added a rolling upgrade of the whole cluster from the console and `kingres-cli` (phase 19), Warm-up of tables in memory and the WAL on a device of its own (phase 20, off by default), KingresDB on Kubernetes with a Helm chart and an operator (phase 21), and the authentication methods GSSAPI, LDAP and PAM (phase 16). **0.3.1** made the stored LDAP bind password available, added the setting `kingres_shard.serializable_across_groups` and fixed the faults of the issues 55, 56, 60, 62, 63, 64 and 65.

The download and the check of the files are on [[Installing and Packaging]]. The REST contract is 0.59.0 (398 operations). Not built yet: the parts named on [[Status and Roadmap]] (the comparison campaign of phase 17 was not run). One limit to know before you rely on `SERIALIZABLE` in a sharded database: it does not detect write skew across shard groups, and atomic visibility is not a global snapshot ([[Limitations and Known Issues]]).

The container images are public on [Docker Hub](https://hub.docker.com/r/kingres/kingres): `docker pull kingres/kingres:0.5.6-pg18` (or `0.5.6-pg19`; each major also has the tags `-full` and `-cdc`, for example `0.5.6-pg18-full`; `latest-pg18` and `latest-pg19` point to 0.5.6; there is no tag without the major); the operator image `kingres/operator:0.5.6` and the Helm charts are published too (Docker Hub and `ghcr.io/kingresdb`, where the images, the operator and the two charts as OCI artifacts are public packages). From 0.4.0 the signed file `kingres-image-digests` and the table `IMAGE-DIGESTS.md` on the release pages give the registry digest of every image. See [[Installing and Packaging]].

Some boundaries stay and are stated plainly:

- There is no global snapshot across shard groups. Atomic visibility (0.4.0, off by default) makes a read of several groups see a distributed transaction whole or fail, but it is not a global snapshot and write skew across groups remains. See [[Atomic Visibility]], [[Sharding]] and [[Limitations and Known Issues]].
- Failover is new in this release: test your recovery procedure on your own cluster before you rely on it. See [[High Availability]].
- The anchoring to RFC 3161 authorities was tested against local fakes only; 0.4.0 adds recorded OpenTimestamps runs against the public calendars. See [[Ledger Anchoring]].
- Backup and restore are built in 0.4.0 but are **off until an administrator turns them on**, and the multi-server behaviour was tested on one server with fakes for the others, and the S3 client against a fake store only. See [[Backup Restore and PITR]] and [[Limitations and Known Issues]]. Packages are Debian (`.deb`, for Ubuntu 24.04, Debian 12 and Debian 13), RPM (RHEL 9 and 10 families and Fedora 44 and 45) and a container image, for amd64 only (the operator image is also built for arm64). See [[Installing and Packaging]].

The state of every phase, with links to the design documents, is on [[Status and Roadmap]].

## Map of the documentation

The wiki follows the standard documentation set. The sidebar groups the same pages.

### 1. Product documentation

| Page | Content |
|---|---|
| [[Product Overview and Features]] | What exists, by component and phase |
| [[Status and Roadmap]] | The phase table and the roadmap after the first release |
| [[User Guide]] | SQL usage of every extension, with worked examples; details in [[Sharding]], [[Sharding Query Pushdown]], [[Sharding Table Lifecycle]], [[Ledger]], [[The Verifier]] and [[Analytics Extensions]] |
| [[Administrator Guide]] | [[Cluster Setup]], [[Servers Databases and Roles]], [[Rebalancing]], [[High Availability]], [[Configuration]], [[Upgrades]], [[Kubernetes]] (since 0.3.0), [[Memory and Warm-up]] (warm-up of tables and the WAL move; since 0.3.0, off by default) |
| [[REST API Reference]] | Operations, authentication, errors and versioning of the contract; see also [[Control Plane and REST API]] |
| [[Web Console]] | A guide to every page of the console |
| [[Console Tour]] | A tour of the console with a screenshot of every area, made from the 0.5.0 image, including mirrors and their wizard, the incoming transfer, search and shortcuts, backup and restore, warm-up, clone and snapshots, adoption and the settings (the reference of every page is [[Web Console]]) |
| [[Command Line Client]] | `kingres-cli`, the command-line client of the REST API: login, tables or JSON, waiting for tasks, transfers, exit codes; part of release 0.2.0 |
| [[MCP Server]] | `kingres-cli mcp serve`, the Model Context Protocol server for AI agents: access levels, confirmations, secret files; since 0.5.2 |
| [[Extensions]] | Management of third-party extensions (phase 15): the registry, refusals, cluster-wide statements, feature locks; part of release 0.2.0 |
| [[Limitations and Known Issues]] | Stated limits, by area |
| [[Release Notes]] | Every release, 0.1.0 to 0.5.6 (2026-11-28 to 2026-12-21): what each contains and its known limitations |

### 2. Architecture (arc42, with C4 diagrams)

[[Architecture]] is the entry and the map. The chapters are [[Architecture Introduction and Goals]], [[Architecture Constraints]], [[Architecture System Context]], [[Architecture Containers]], [[Architecture Components]], [[Architecture Runtime Views Sharding]], [[Architecture Runtime Views Availability and Ledger]], [[Architecture Deployment]], [[Architecture Crosscutting Concepts]] (with [[Security Model]]), [[Architecture Decisions]], [[Architecture Quality Requirements]] and [[Architecture Risks and Technical Debt]]. The platform view and the capability map are in [[Enterprise Architecture]].

### 3. Data architecture

[[Data Architecture]] is the entry. The models are [[Data Model Sharding]], [[Data Model Ledger]], [[Data Model System Database]] and [[Data Model Analytics]]. Then [[Data Lifecycle]], [[Backup Restore and PITR]], [[Data Security]] and [[Data Quality and Integrity]].

### 4. Development documentation

[[Building from Source]], [[Development and Testing]], [[Repository Layout]], [[Coding Standards]], [[Branching and Synchronisation]], [[Testing Strategy]], [[Review Process]], [[Release Process]] and [[Contributing]].

### 5. Operations

[[Operations]] is the entry. [[Installing and Packaging]], [[Kubernetes]] (since 0.3.0), [[Memory and Warm-up]] (since 0.3.0), [[Upgrades]], [[Backup Restore and PITR]], [[Clone and Snapshots]], [[Live Transfer]], [[Change Data Capture]], [[Optional Packages and Images]], [[Adopting a Database]], [[Credential Store]], [[Atomic Visibility]], [[Monitoring and Alerts]], [[Runbooks]] and [[Troubleshooting]].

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
| Run a cluster on Kubernetes (since 0.3.0) | [[Kubernetes]] |
| Back up and restore a table, a database or the cluster (since 0.4.0; off by default) | [[Backup Restore and PITR]] |
| Copy a database or a table, keep a snapshot, go back (since 0.4.0; off by default) | [[Clone and Snapshots]] |
| Move a database to another PostgreSQL server while it is in use (outgoing since 0.4.0, incoming since 0.5.0) | [[Live Transfer]] |
| Mirror a table or a database of PostgreSQL, MySQL, MariaDB, SQL Server, Oracle or Db2 into the cluster and cut over (since 0.5.0) | [[Change Data Capture]] |
| Read a database of another PostgreSQL into the cluster (the incoming live transfer, since 0.5.0) | [[Live Transfer]] |
| Install PL/Python, PL/Perl, JIT, the development kit or the capture runner (since 0.5.0) | [[Optional Packages and Images]] |
| Know what phase 17 built and why there is no benchmark figure | [[Benchmark and Chaos Tooling]] |
| Bring a database that SQL made under the control plane (since 0.4.0) | [[Adopting a Database]] |
| Know how stored secrets are protected (since 0.4.0) | [[Credential Store]] |
| Read distributed transactions whole across shard groups (since 0.4.0; off by default) | [[Atomic Visibility]] |
| Warm tables in memory, advise memory, move the WAL of a server (since 0.3.0; off by default) | [[Memory and Warm-up]] |
| Fix a problem | [[Troubleshooting]] and [[Runbooks]] |
| Work on the code | [[Development and Testing]] and [[Contributing]] |
| Find a quick answer | [[FAQ]] |

## Repository

- Source: <https://github.com/KingresDB/Kingres> (default branch `kingres-18`; `kingres-19` builds the same extensions against PostgreSQL 19).
- The KingresDB-specific code and documentation are in `kingres/` and `contrib/kingres_*`. Everything else in the tree is the PostgreSQL source it is based on.
- Start with the [README of the project](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/README.md), which holds the phase table and the repository map, and the [user guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/README.md) (quickstart, installation, operator guide, upgrade, limitations).

## Licence

KingresDB's own code is released under the GNU Affero General Public License, version 3 only (`AGPL-3.0-only`). PostgreSQL's code keeps the PostgreSQL License. See [[Contributing]] and the footer of each page.

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md)
- [kingres/docs/adr/0024-agpl-for-kingresdb-code.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0024-agpl-for-kingresdb-code.md)
