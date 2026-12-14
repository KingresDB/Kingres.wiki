# Architecture Constraints

Chapter 2 of the arc42 structure ([[Architecture]]). Constraints are things the design must live with; each row names its source.

## Technical constraints

| Constraint | Detail | Source |
|---|---|---|
| Thin fork | Core patches only where an extension cannot do the job; each patch has an ID `KP-NNNN`, a register row and a test. The register has four entries: the product version in `meson.build`, the KingresDB section of the top-level `README.md`, the extension list in `contrib/meson.build` and the `LICENSE` file | [ADR 0001](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0001-thin-fork-with-extensions.md), [core-patches.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/core-patches.md) |
| Two PostgreSQL majors from one source | `kingres-18` on `REL_18_7`, `kingres-19` on `REL_19_0` (PostgreSQL 19.0). The KingresDB directories are byte for byte equal on both branches; version differences live in a compatibility header (`pg_compat.h`) | [ADR 0002](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0002-base-on-postgresql-18.md), [ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0023-one-extension-source-for-several-majors.md), [releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md) |
| One major per cluster | All servers of a cluster run one major, one package name with the major in the version; moving a cluster between majors is not designed | [releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md), [packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md) |
| Meson only | The autoconf files are left as upstream ships them; a KingresDB build uses meson | [core-patches.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/core-patches.md) |
| Sharding as an extension | The planner and executor are reached through hooks and custom scans, not by changing the executor | [ADR 0001](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0001-thin-fork-with-extensions.md), [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md) |
| No global snapshot | Two-phase commit with Read Committed per shard; a statement spanning groups reads each group at its own snapshot. Phase 8 (released in 0.4.0) adds atomic visibility for covered read-only statements, off by default; it is not a global snapshot ([[Atomic Visibility]]) | [ADR 0009](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0009-two-phase-commit-no-global-snapshot.md) |
| Fixed bucket count | Fixed hash buckets per colocation group (1 to 4096, chosen when a table is distributed; the implemented default is 128, see the note in the ADR; `kingres.alter_distributed_table` can change the bucket count by rebuilding the table in one transaction while writers wait); a bucket can be split (phase 10), which cannot be undone | [ADR 0007](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0007-fixed-hash-buckets.md) |
| The complete scan is permanent | Every faster path is an addition, never a replacement | [ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0022-the-complete-scan-stays.md) |
| Control plane stack | Go backend, Vue 3 and TypeScript frontend, OpenAPI contract first | [ADR 0016](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0016-go-backend-react-frontend-openapi-first.md), [ADR 0017](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0017-vue-for-the-web-panel.md) |
| Failover without Patroni or etcd | Leases granted by a majority of the servers, inside `kingresd` | [ADR 0021](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0021-failover-in-kingresd.md) |
| No bundled metrics store | A short in-memory history and a `/metrics` endpoint for an external Prometheus | [ADR 0020](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0020-no-bundled-metrics-store.md) |
| Target platform | Ubuntu 24.04, amd64: a Debian package (`.deb`) and a container image per major (0.1.0 and 0.1.1), and since 0.2.0 also an RPM per major for the RHEL 9 and 10 families and Fedora 44 and 45 (AlmaLinux 9 and 10 and Fedora tested); no arm64, no Windows server package; the packages themselves are not signed and there is no apt or dnf repository (the checksums are signed since 0.1.1) | [packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md), [ADR 0014](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0014-one-package-panel-on-every-node.md) |
| Build environment | C code is built and tested in WSL2 (Ubuntu 24.04) on the developer machine; Go and Node.js build natively | [ADR 0005](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0005-wsl2-build-environment.md) |
| Preload list | `kingresd` sets `shared_preload_libraries = 'kingres_shard,kingres_ledger,kingres_columnar,pg_stat_statements'` on every instance; `kingres_columnar` and `pg_stat_statements` are left out when their library is absent. `kingres_columnar` registers a WAL resource manager (id 255, registered on the PostgreSQL wiki list), so a columnar write needs the preload, which takes effect at a restart: restart the standbys of a group before its primary | [packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md) |

## Organisational and legal constraints

| Constraint | Detail | Source |
|---|---|---|
| Licence | KingresDB's own code is AGPL-3.0-only; PostgreSQL's code keeps the PostgreSQL License; no Citus code is copied. New files carry the AGPL header | [ADR 0024](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0024-agpl-for-kingresdb-code.md), [ADR 0004](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0004-postgresql-license-no-citus-code.md), [COPYRIGHT](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/COPYRIGHT) |
| Trademark | The name must not contain PostgreSQL marks; the repository states that KingresDB is not PostgreSQL and is not endorsed by the PostgreSQL project | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md), [root README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/README.md) |
| Tags only for releases | The first release, 0.1.0, was published on 2026-11-28 with the tags `kingres-0.1.0-pg18` and `kingres-0.1.0-pg19`. It contains every phase except phase 8 (all built) and phase 15 came in 0.2.0; tags exist only for releases | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md), [releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md) |
| No continuous integration | No CI workflow of this project exists, runs or is published on GitHub, by decision of the project owner; every check runs on a developer's machine. ADR 0005 and the research mention a CI job as a plan; that plan is not followed | [packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md), [ADR 0005](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0005-wsl2-build-environment.md) |
| Independent review | Built parts are reviewed by independent reviews whose reports are kept; findings are fixed with a test that fails without the fix | [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/README.md), [[Review Process]] |
| One line of work on `kingres_shard` at a time | Parallel changes to `contrib/kingres_shard` have conflicted before | [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md), "Phases 9 to 12" |
| Branch rules | Development on `kingres-18`; `kingres-19` receives sync commits and is not rebased by a sync; tags only for releases | [releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md), [[Branching and Synchronisation]] |

## Conventions

English only in code, comments, documents and messages; an SPDX header in every own file; tests that fail without the fix. See [[Coding Standards]].

## Sources

- [kingres/docs/dev/core-patches.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/core-patches.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [kingres/docs/adr/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/README.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/README.md)
