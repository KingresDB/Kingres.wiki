# Testing Strategy

How KingresDB is tested, layer by layer, and how the layers fit with the independent reviews. The commands for running them are on [[Development and Testing]] and [[Building from Source]]; this page explains the strategy. The authority is [testing.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/testing.md). **No check runs on GitHub**: Actions is off for the repository by decision of the project owner, so every suite runs on a developer's machine and its result is recorded in the work log.

## Principles

1. Every phase deliverable includes tests; a phase is not finished while its features have none.
2. A bug fix starts with a test that fails without the fix.
3. Tests do not depend on the developer's machine: no fixed ports, no fixed paths outside the test's temporary directory, no network except to servers the test starts.
4. A flaky test is a bug: fix it or remove it. A TAP file that fails is rerun alone before it is called a real failure (the timing-dependent tests of `kingres_shard` can fail on a loaded machine); a failure that repeats is a defect.
5. A fix is trusted only after a later independent review confirms it ([[Review Process]]).

## Layers

| Layer | What it proves | Tool | Where |
|---|---|---|---|
| Unit and regress | SQL interface, catalog behaviour, error codes and messages, GUCs, upgrade scripts, hook chaining | pg_regress | `contrib/kingres_*/sql/` and `expected/` |
| TAP, one server | Crash recovery, restart, background workers, preload, WAL-level behaviour, standbys | PostgreSQL TAP tests (Perl) | `contrib/kingres_*/t/` |
| TAP, several clusters | Routing across groups, two-phase commit and its recovery, bucket moves, standbys and promotion, stale-map retry | TAP tests that start several clusters | `contrib/kingres_shard/t/` |
| Ledger | Hash chain and Merkle roots against fixed vectors that include `DateStyle`, `extra_float_digits`, `bytea_output` and locale variations (which must not change a hash); tamper detection; independence of the verifier | pg_regress and TAP; Go tests | `contrib/kingres_ledger/`, `kingres/verifier/` |
| Control plane, unit | Pure logic: state machines, task engine, planners, configuration parsing | `go test` (table-driven, `-race`) | `*_test.go` next to the code |
| Control plane, integration | The agent and manager against real PostgreSQL instances, task resume after a restart, leader election, three-`kingresd` cluster tests, failover and rebalance | `go test` against instances; `KINGRES_PG_BIN` set | `kingres/control-plane/` |
| API contract | The spec is valid; every route in the spec exists and every handler is in the spec; responses validate against the schemas | `npm run check` in `kingres/api`; contract tests on both sides; `go generate ./internal/contract` regenerates the operation table (a test fails while it is stale) | `kingres/api`, `kingres/control-plane`, `kingres/web` |
| Web | Components, accessibility queries, behaviour on API errors; layout, keyboard, axe and the content security policy in a real browser; the real flow end to end | Vitest; `npm run test:browser`; `npm run e2e` | `kingres/web/tests`, `browser-tests`, `scripts/e2e` |
| Packaging | The Debian package installs and the unit starts (`test-deb.sh`); the image runs a full cluster flow (`test-image.sh`); the three-node compose cluster forms (`test-compose.sh`); the release script's gates, checksums and tags (`test-release.sh`) | Container-based scripts, once per major | `kingres/packaging/test/` |

Further points:

- **Hook chaining.** Every extension has a test that loads another module using the same hook.
- **Documented anomaly.** With two-phase commit and no global snapshot ([ADR 0009](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0009-two-phase-commit-no-global-snapshot.md)) a cross-shard read can see a partially committed distributed transaction. A test documents it so a later change is noticed.
- **Upgrade.** Each extension has a test that upgrades from the oldest supported version and compares the result with a fresh install.
- **Failure tests.** Behaviours the architecture document marks as needing verification (simultaneous failure of the map group and a shard group, router behaviour during a switchover, in-doubt transactions after failover) get a test when their feature is built.
- **Assertions.** C tests run on a build with assertions enabled (`build.sh` configures one); the release build recipe turns assertions off, so release artifacts are tested separately by the package tests.

## Both PostgreSQL majors

An extension change is complete only when `kingres/dev/ext-majors.sh <extension>` passes on 18 and 19 with warnings as errors. A second major is a second installation, and each job needs an installation of its own because `ext.sh` installs into the one it is given. The control plane's integration suite (`scripts/run-integration.ps1 -Install <installation>`) and the console's end-to-end run (`E2E_PG_INSTALL`) can be pointed at an installation of another major, so the same suite proves each major. The packaging tests run once per major. The final run of every check on both majors is recorded in the check record that the release script reads ([[Release Process]]).

## Integration tests and the shared machine

The integration suite of the control plane builds the test binaries for Linux, copies them into WSL2 and runs them against a private PostgreSQL installation, using a port range of its own and throwaway directories. Because two runs of the same lane would share the staging directory, `run-integration.ps1` takes a system-wide Windows mutex per lane (`Global\kingres-cp-integration` followed by the lane's suffix); runs of the same lane on one machine queue behind it, and runs of different lanes (`-Lane`) run side by side, each with its own staging area, directory of binaries in WSL and, when its extensions differ, its own installation (`-Install`). The run roots and port slices of `run-wsl-tests.sh` keep concurrent runs apart. Tests allowed to skip in the WSL run are listed with a reason in `scripts/wsl-allowed-skips.txt` (the third-party test vectors of the anchoring packages are not in the repository). `KINGRES_TEST_KEEP=1` keeps a run's directories for a post-mortem. Each run works in a private copy of an installation; extensions are never installed into a shared one.

## The gate of 0.4.0 and the correctness campaign

The release gate of 0.4.0 ran, on both PostgreSQL majors from one source: the core regress suites; the suites of every extension (`kingres_shard` TAP and regress, `kingres_ledger`, `kingres_columnar`, `kingres_timepart`, `kingres_sketch`, the LDAP password library, with the install and update scripts checked byte for byte); the cluster tests of the control plane (one at a time); the package tests (Ubuntu 24.04, Debian 12 and Debian 13 packages, and the RPM targets, including an upgrade from 0.3.1 to 0.4.0 and the modes of the packaging); LDAP-enabled and GSSAPI installs; and on kind the chart's host-bit rules, the check of the image by a pod, the manual step into 0.4.0 and the upgrade of a cluster by the operator (2026-12-10, PostgreSQL 18 and 19). The record of the final checks names, for every check, the commit it ran on; after a fix only what the fix touches is run again, and the rest is carried over and said so. The Go tests of the control plane were not run on Windows for this release (they ran on Linux and passed).

**Phase 17 tooling.** The release carries the benchmark and chaos harness and a recorded correctness campaign (a recorded history of client operations and a checker for the guarantees that exist, which are not serializability across groups). **No performance figures are published in 0.4.0**, because no rented machines were used; benchmarks are published only from rented dedicated machines (ADR 0056).

## The gate of 0.5.0

The gate of 0.5.0 follows the owner's rule of 2026-12-12: **no full test and no full gate**. Only what a change touches is tested, on both PostgreSQL majors where it touches C or SQL, and every row of the record that is carried over from an earlier release says so and names the commit it last passed on. From the record of the final checks of the release:

- **Carried:** the core regress suites (324 OK on PostgreSQL 18 and 355 OK on PostgreSQL 19, last run for 0.4.0; `src/` and `doc/` have no change since 0.4.1) and the extensions that did not change.
- **Run for what changed:** `kingres_shard` regress (28 of 28 on both majors) and the 13 changed TAP tests for `kingres_shard` 0.13; targeted cluster tests of the incoming live transfer on PostgreSQL 18 and 19 (the whole life to `finished`, a verification failure and the abandon, an abandon while copying, a structure change) and of phase 25 against real engines; the package tests of the Debian 12, Debian 13 and Ubuntu packages, of the RPM targets (el9, el10, fc44, fc45) and of the SELinux policy; the optional packages; the image tests of the plain, `-full` and `-cdc` images; and the console tests (178 of 178 on the release head, with `vue-tsc`).
- **Real engines for phase 25** (one container each, on a developer machine): MySQL, MariaDB (trials on 11.4), SQL Server (2017 to 2022; not Express), Oracle 23ai Free (a CDB with a PDB) and Db2 11.5, on PostgreSQL 18 and 19. Not tried: Oracle 19c and 21c, RAC, a non-CDB database, SQL Server 2025, `ojdbc8`, managed cloud services and Kubernetes (the MariaDB trials ran on 11.4) ([[Change Data Capture]]).
- **Phase 17.** The tooling is built and has a go-ahead gate; **no benchmark, chaos or failover campaign was run**, so there is no performance figure ([[Benchmark and Chaos Tooling]]).
- **Not run:** the upgrade path 0.4.1 to 0.5.0 on kind, and the Go tests of the control plane on Windows.

## The checks of 0.5.4

0.5.4 follows the same rule: only what a change touches is tested. For `kingres_shard` 0.14 the checks were: a build with `-Werror` on both PostgreSQL majors; the regress suite (28 of 28) and 15 TAP files on both majors; the update from 0.13 to 0.14 gives the same catalog as a fresh install of 0.14; and the new TAP test `t/384`, which fails on the 0.13 function and passes on 0.14. The rest is carried over from earlier records.


## Fuzzing and generated comparison

- **Verifier.** `kingres/verifier/scripts/fuzz.sh [seconds]` runs every fuzz target for a short bounded time (the parsers and verifiers of digests, blocks, proofs, signed notes, checkpoints, tile logs, trust files, row files, JSON and the command-line forms). The seed corpora, which are the published vectors, also run in plain `go test ./...`. One target alone: `go test ./internal/proof -run '^$' -fuzz '^FuzzVerify$' -fuzztime 30s`. The fixtures come from `scripts/gen-fixtures.sh`. The script uses few workers and a bounded time per target, because the machine is shared with long jobs. `scripts/repro-check.sh` builds the release files twice and requires them to be byte for byte the same.
- **Sharding.** The reviews of the pushdown work compare generated statements with a single node on both majors and found a critical defect that way (a `HAVING` without an aggregate).

## Mutants

A mutant is a one-line change that removes a fix or flips a condition. The author or reviewer builds it, runs the tests that should catch it and requires failure. Review reports list their mutants with results ("killed" by a named test, or "survived"); a surviving mutant that is not equivalent is a finding about a missing test. Mutants run in private copies of the installation and are never committed.

## Independent reviews

Reviews are part of the test strategy: a reviewer who did not write the code reads it against its design, runs the suites on both majors, injects faults, attacks each fix with a script, and runs mutants. See [[Review Process]].

## Definition of done

A change is done when it has tests at the right layer and the relevant suites pass locally (C tests on a build with assertions); the formatters and linters pass ([[Coding Standards]]); the documentation is updated; any change to an upstream file has a row in the core-patch register ([[Branching and Synchronisation]]); a dated work-log entry records what was done, how it was verified and what is still open; and any **[Needs verification]** item it depends on was checked. A phase is done when every item of its deliverable is done in this sense and its failure tests have been run.

## Sources

- [kingres/docs/dev/testing.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/testing.md)
- [kingres/control-plane/scripts/run-integration.ps1](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/scripts/run-integration.ps1)
- [kingres/control-plane/scripts/wsl-allowed-skips.txt](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/scripts/wsl-allowed-skips.txt)
- [kingres/verifier/scripts/fuzz.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/verifier/scripts/fuzz.sh)
- [kingres/web/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/web/README.md)
- [kingres/web/package.json](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/web/package.json)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/api/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [kingres/dev/ext-majors.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/dev/ext-majors.sh)
- [kingres/docs/reviews/2026-11-20-kingres-shard-phase9-rebuild.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-20-kingres-shard-phase9-rebuild.md)
- [kingres/docs/reviews/2026-11-20-kingres-shard-phase2b-steps-6-12.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-20-kingres-shard-phase2b-steps-6-12.md)
- [kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/reviews/2026-11-20-kingresd-failover-increments-4-7.md)
