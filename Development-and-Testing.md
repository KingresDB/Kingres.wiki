# Development and Testing

## No CI on GitHub Actions

KingresDB does not use GitHub Actions: Actions is off for the repository, and no workflow is published. Every check runs on a developer's machine, and the maintainers check pull requests locally. This is a decision of the project owner. The packaging README says the same for its artifact tests.

## Rules

From [testing.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/testing.md):

1. Every phase deliverable includes tests; a phase is not finished while its features have no tests.
2. A bug fix starts with a test that fails without the fix.
3. Tests do not depend on the developer's machine: no fixed ports, no fixed paths outside the test's temporary directory, no network except to servers the test starts.
4. A flaky test is a bug. Fix it or remove it; do not retry until it passes. (A TAP file that fails is rerun alone before it is called a real failure, because the timing-dependent tests of `kingres_shard` can fail on a loaded machine; a failure that repeats is a defect.)

## Test layers

| Layer | Tool | Where |
|---|---|---|
| Extension, single server (SQL interface, error codes, GUCs, upgrade) | pg_regress | `contrib/kingres_*/sql/` and `expected/` |
| Extension, processes and WAL (crash recovery, standbys, background workers) | PostgreSQL TAP tests | `contrib/kingres_*/t/` |
| Multi-node (routing, 2PC recovery, bucket moves, failover) | TAP tests that start several clusters | `contrib/kingres_shard/t/` |
| Ledger | pg_regress and TAP; Go tests of the verifier | extension and `kingres/verifier/` |
| Control plane, unit | `go test` | `*_test.go` next to the code |
| Control plane, integration | `go test` against real instances, three-`kingresd` cluster tests | `kingres/control-plane/` |
| API contract | `npm run check` in `kingres/api`; contract tests on both sides | `kingres/api`, `kingres/control-plane`, `kingres/web` |
| Web | Vitest, a real-browser suite, an end-to-end run | `kingres/web` |
| Packaging | image, compose and Debian package tests (each once per major) | `kingres/packaging/test/` |

For C code run the tests on a build with assertions enabled; `build.sh` configures one. Every extension has a test that loads another module using the same hook, and an upgrade test from the oldest supported version.

## Commands

### Server and extensions

See [[Building from Source]]. In short:

```
kingres/dev/build.sh all                 # server: build, install, core regression suite
kingres/dev/build.sh sync build test-all # every suite, including TAP
kingres/dev/ext.sh kingres_shard all     # one extension against one installation
KINGRES_PG18=<install> KINGRES_PG19=<install> kingres/dev/ext-majors.sh kingres_shard
```

A change to an extension is complete only when `ext-majors.sh` passes on both majors, with warnings as errors.

### Control plane (Go)

From `kingres/control-plane`:

```
go vet ./...
gofmt -l .                          # must print nothing
golangci-lint run ./...
go test ./...                       # unit tests; integration tests skip without a database
CGO_ENABLED=1 go test -race ./...   # needs a C compiler on PATH
```

Integration tests run against real PostgreSQL instances when `KINGRES_PG_BIN` is set. `scripts/run-integration.ps1` builds the test binaries for Linux, copies them into WSL2 and runs them against a private installation; `-Install` points it at an installation of another major, so the same suite runs on 18 and 19. `KINGRES_TEST_KEEP=1` keeps the directories of a run for a post-mortem. After `openapi.yaml` changes, regenerate the operation table with `go generate ./internal/contract`; a test fails while it is stale.

### Verifier

From `kingres/verifier`: `go test ./...` (needs no database; the fixtures are checked in). There are scripts for generating fixtures (`scripts/gen-fixtures.sh`) and for fuzzing (`scripts/fuzz.sh`).

### API contract

From `kingres/api`: `npm run check` (the contract checks) and `npm run lint`.

### Web console

From `kingres/web`:

```
npm run typecheck
npm run lint            # ESLint and prettier --check
npm test                # Vitest, also checks that generated API files and brand files are current
npm run test:browser    # layout, keyboard, axe and the CSP, in a real Chrome or Edge
npm run e2e             # needs Windows with WSL2, Go and Chrome or Edge; run it when the machine is free
```

### C formatting

New C code is formatted with the tree's `pgindent`, using `src/tools/pgindent/typedefs.list`; the code should look like PostgreSQL C code. Every GUC carries the extension's prefix, and every error has a specific SQLSTATE and a test that asserts it. The rules per language are in [coding-standards.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/coding-standards.md).

## Definition of done

A change is done when: it has tests at the right layer and the relevant suites pass locally; the formatters and linters pass; the documentation is updated; any change to an upstream file has a row in the core-patches register; and a dated entry in the work log records what was done, how it was verified and what is still open.

## Independent reviews

A large part of the work is checked by independent reviews, each written as a report in [kingres/docs/reviews](https://github.com/KingresDB/Kingres/tree/kingres-18/kingres/docs/reviews). A review reads the code against its design, compares generated statements with a single node, injects faults, and tries to break the claims in the README. Findings are graded (critical, high, medium, low), fixed with a test that fails without the fix, and the fixes are reviewed again in a later round. The README says plainly which fixes have not been reviewed yet. See [[Status and Roadmap]] for the state.

## Mutants

To check that a test really tests the fix, a reviewer or the author applies a one-line mutant (the fix removed or a condition changed) and requires the test to fail. The reports list the mutants of a round; for example the review of the failover fixes lists which tests fail for their one-line mutants. A test that passes with the fix removed is a finding.

## Fuzzing and generated comparison

The sharding reviews compare thousands of generated statements with a single node on both majors; the verifier is fuzzed and tested with single-bit changes of bundles; the Ed25519 checks are compared against an independent model. These runs are described in the reports; they are part of the review, not of a CI pipeline.

## Resource cautions

On Windows with WSL, a full disk on C: stops WSL; check free space before runs, clean scratch areas, and cap fuzzers. Each test run or agent should use its own private copy of a PostgreSQL installation, because `ext.sh` installs extensions into the installation it is given.

## Sources

- [kingres/docs/dev/testing.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/testing.md)
- [kingres/docs/dev/coding-standards.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/coding-standards.md)
- [kingres/docs/dev/documentation.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/documentation.md)
- [kingres/docs/dev/core-patches.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/core-patches.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/web/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/web/README.md)
- [kingres/verifier/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/verifier/README.md)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/dev/ext-majors.sh](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/dev/ext-majors.sh)
- [kingres/docs/worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md)
