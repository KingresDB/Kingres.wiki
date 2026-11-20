# Contributing

The full rules are in [CONTRIBUTING.md](https://github.com/KingresDB/Kingres/blob/kingres-18/.github/CONTRIBUTING.md) in the repository. This page is a summary for the wiki.

## Report an issue

Open an issue on <https://github.com/KingresDB/Kingres/issues>. Say which branch and which PostgreSQL major you use, what you did, what you expected and what happened, and include the output of `select version()`. **Security problems are not issues**: report them privately (see [[Security Model]] and SECURITY.md).

## Propose a change

1. Open an issue first for anything larger than a small fix, so the design can be agreed.
2. Branch from `kingres-18`, the default branch. `kingres-19` is not edited by hand; its KingresDB directories are synchronised from `kingres-18` ([releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)).
3. Make the change with tests (below), and open a pull request.
4. The maintainers check pull requests locally. There is no GitHub Actions CI, by decision of the project owner.

## Rules

- **English only**, in code, comments, commit messages and documents. Plain prose without marketing language.
- **Licence.** KingresDB's own code is AGPL-3.0-only. New files carry the header `SPDX-License-Identifier: AGPL-3.0-only` (and the copyright line the neighbouring files use). Files from PostgreSQL keep their licence and are changed as little as possible; every change to an upstream file needs a row in the [core patches register](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/core-patches.md). Contributions are accepted under the project's licence (inbound equals outbound); there is no contributor licence agreement.
- **One source for PostgreSQL 18 and 19.** Every extension is one source that builds and passes its tests on both majors; version differences live only in the compatibility header ([ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)).
- **Every change has tests.** A bug fix starts with a test that fails without the fix. See [[Development and Testing]] and [[Testing Strategy]].
- **Do not claim more than is verified.** Documentation states what is built, what is reviewed and what is open.
- The name is KingresDB, short name `kingres`.

## Run the checks before you open a pull request

```
kingres/dev/ext-majors.sh <extension>      # extensions, both majors
cd kingres/control-plane && go vet ./... && go test ./...
cd kingres/web && npm run lint && npm test
```

Details are in [[Building from Source]] and [[Development and Testing]]. The standards are summarised on [[Coding Standards]], the branches on [[Branching and Synchronisation]], where files go on [[Repository Layout]], and how changes are reviewed on [[Review Process]].

## Code of conduct

See [CODE_OF_CONDUCT.md](https://github.com/KingresDB/Kingres/blob/kingres-18/.github/CODE_OF_CONDUCT.md).

## Sources

- [.github/CONTRIBUTING.md](https://github.com/KingresDB/Kingres/blob/kingres-18/.github/CONTRIBUTING.md)
- [kingres/docs/dev/coding-standards.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/coding-standards.md)
- [kingres/docs/dev/testing.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/testing.md)
- [kingres/docs/dev/documentation.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/documentation.md)
- [kingres/docs/dev/core-patches.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/core-patches.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
- [kingres/docs/adr/0024-agpl-for-kingresdb-code.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md)
