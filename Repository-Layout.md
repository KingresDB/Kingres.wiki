# Repository Layout

KingresDB lives in one repository. The root of the repository is the PostgreSQL source tree (the fork); KingresDB's own code is added next to it and is never mixed into upstream directories except through registered core patches ([ADR 0003](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0003-single-repository-layout.md)). The current layout is described in [repository-layout.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/repository-layout.md); the sketch with a `postgres/` subdirectory in the architecture document is superseded by it.

## Directory tree

```
<repository root>/                 Upstream PostgreSQL tree (branch kingres-18, base REL_18_7)
  contrib/
    kingres_shard/                 Sharding extension (C)
    kingres_ledger/                Ledger extension (C)
    kingres_columnar/              Columnar table access method (C)
    kingres_sketch/                Approximate aggregates (C)
    kingres_timepart/              Time partitioning and retention (SQL and PL/pgSQL)
    ...                            Upstream contrib modules, untouched
  src/, doc/, config/, ...         Upstream PostgreSQL, changed only by registered core patches
  .github/                         CONTRIBUTING.md, CODE_OF_CONDUCT.md, SECURITY.md
  kingres/
    README.md                      Project entry point: phase table, repository map, status
    CHANGELOG.md                   Changes by release (0.1.0 was released on 2026-11-28)
    LICENSE, COPYRIGHT, AUTHORS    The licence of KingresDB's own code (AGPL-3.0-only) and the authors
    api/                           OpenAPI contract (openapi.yaml); the REST API is defined here first
    brand/                         Brand files that the console and the documents use
    control-plane/                 Go module: kingresd, kingres-watchdog and kingres-cli (the last is part of 0.2.0)
      cmd/                         One subdirectory per executable (main packages only)
      internal/                    All other Go packages
    web/                           Vue 3 and TypeScript console
    verifier/                      Standalone ledger verifier (does not trust the database)
    packaging/                     Release build recipe, release script, container image, development cluster, Debian package, artifact tests
    dev/                           Developer scripts: build.sh, ext.sh, ext-majors.sh, setup-ubuntu.sh
    docs/
      architecture.md              Design and decisions (source of truth for design)
      guide/                       User guides: install, quickstart, operator guide, upgrade, limitations
      research/                    Research notes behind the architecture document
      design/                      One design document per phase
      adr/                         Architecture decision records, one decision each
      dev/                         How to work on the project
      reviews/                     Independent review reports
      release-notes-template.md    Template of the release notes that the release script fills
      worklog.md                   Dated record of work done
```

Each extension directory holds `kingres_<name>.control`, the install script `kingres_<name>--<version>.sql`, one upgrade script per step, `src/` (C sources and the compatibility header `pg_compat.h`), `Makefile` (PGXS) and `meson.build`, `sql/` and `expected/` for pg_regress, `t/` for TAP tests and a `README.md`. `kingres_timepart` is SQL only. See [[Coding Standards]] for the rules.

## What each part is

| Path | Role | Wiki page |
|---|---|---|
| `contrib/kingres_shard` | Catalog, bucket map, planner and executor hooks, two-phase commit, background worker, bucket movement, standbys | [[Sharding]] |
| `contrib/kingres_ledger` | Ledger tables, block builder, digest and verify functions, client signatures | [[Ledger]] |
| `contrib/kingres_sketch`, `kingres_timepart`, `kingres_columnar` | Analytics | [[Analytics Extensions]] |
| `kingres/control-plane` | `kingresd`: agent, manager, client router, REST API, with the web console embedded; `kingres-watchdog`, the small program that covers a dead or hung `kingresd` | [[Control Plane and REST API]] |
| `kingres/api` | The OpenAPI contract that the server and the client are checked against | [[REST API Reference]] |
| `kingres/web` | The web console | [[Web Console]] |
| `kingres/verifier` | Command-line verifier that does not import the control plane or any server code | [[The Verifier]] |
| `kingres/packaging` | Packages, images and the release script | [[Installing and Packaging]], [[Release Process]] |

The sketch's `agent`, `manager`, `api` and `cli` are roles, not separate directories: they are Go packages under `kingres/control-plane/internal/` of the single `kingresd` binary. The `patches/` directory of the sketch is replaced by the core-patch register. The sketch's `deploy/` and `ci/` do not exist; if they are needed they go under `kingres/deploy/` and `kingres/ci/` so that the top level stays upstream's.

## Where new code goes

Decide in this order and stop at the first rule that fits.

1. **Can it be an extension?** Anything that runs inside a backend or background worker and can be done with hooks, CustomScan, transaction callbacks, background workers or SQL goes in `contrib/kingres_*`.
2. **Is it a process outside PostgreSQL?** Instance lifecycle, the client router, cluster management, the task engine, the REST API and the command-line client go in `kingres/control-plane/`. The agent must not be a background worker, because it has to be able to start and restart postgres.
3. **Is it user interface?** It goes in `kingres/web/` and talks only to the REST API in `kingres/api/openapi.yaml`; a panel feature needs the API change first.
4. **Is it verification that must not trust the server?** It goes in `kingres/verifier/` and must not import the control-plane module or server code.
5. **Is it packaging, service files or images?** `kingres/packaging/`.
6. **Only if none of these can work: a core patch.** See [[Branching and Synchronisation]].

Other placement rules: test code lives next to the code it tests (`sql/`, `expected/` and `t/` in each extension, `*_test.go` beside Go code, `*.test.ts` in `kingres/web/tests` and beside components); do not create new top-level directories in the repository root; do not edit upstream `doc/` to describe KingresDB (its documentation is in `kingres/docs/`).

## Documentation map

| Document | Holds |
|---|---|
| `kingres/README.md` | What the project is, repository map, status |
| `kingres/CHANGELOG.md` | Changes by release |
| `kingres/docs/guide/` | The user guides: install, quickstart, operator guide, upgrade, limitations |
| `kingres/docs/architecture.md` | The design; separates sourced facts, **[Recommendation]** and **[Needs verification]** items |
| `kingres/docs/design/` | Design per phase (see [[Status and Roadmap]]) |
| `kingres/docs/adr/` | One decision per file ([[Architecture Decisions]]) |
| `kingres/docs/dev/` | Setup, standards, layout, core patches, upstream sync, testing, documentation, releases |
| `kingres/docs/reviews/` | Review reports ([[Review Process]]) |
| `kingres/docs/worklog.md` | Dated record of work, newest first |
| `contrib/kingres_*/README.md` | User-facing description of one extension |
| `kingres/api/openapi.yaml` | The REST contract |

## Sources

- [kingres/docs/dev/repository-layout.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/repository-layout.md)
- [kingres/docs/dev/documentation.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/documentation.md)
- [kingres/docs/adr/0003-single-repository-layout.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0003-single-repository-layout.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/README.md)
- [kingres/docs/dev/core-patches.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/core-patches.md)
