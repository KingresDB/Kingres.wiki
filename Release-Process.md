# Release Process

**No release and no beta exists.** Nothing is tagged on either branch and no tag is published on GitHub until the first beta. The project owner decided on 2026-11-15 that the first release contains every phase of the roadmap except phase 8 (phases 0 to 7, 2b and 9 to 13), and that nothing is tagged or published before all of them are finished ([[Status and Roadmap]]). This page describes the process as written in [releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md); it has not been exercised yet.

## One KingresDB per PostgreSQL major

KingresDB is released for every supported PostgreSQL major at the same time, from one state of its own code ([ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)). Whoever installs it chooses the major. A cluster runs one major: all its servers are installed from the same branch, and moving a cluster from one major to the next is a separate procedure that is not designed yet.

## What a release is

A release is one commit of `kingres-18` and the sync commit of `kingres-19` made from it, both tagged, with the artifacts built from each. Branches and the sync rule are on [[Branching and Synchronisation]].

| Thing | PostgreSQL 18 | PostgreSQL 19 |
|---|---|---|
| Tag | `kingres-<version>-pg18` | `kingres-<version>-pg19` |
| Debian package | `kingres_<version>+pg18-<revision>_amd64.deb` | `kingres_<version>+pg19-<revision>_amd64.deb` |
| Image tag | `kingres:<version>-pg18` | `kingres:<version>-pg19` |
| What the server reports | `18.x (KingresDB <version>)` | `19.x (KingresDB <version>)` |

`<version>` is `kingres_version` in the top-level `meson.build` (`0.1.0` today), the same on both branches. `kingres:<version>` without a suffix is not published. Release tags point to commits of the product branches and are never moved. Upstream PostgreSQL tags are never pushed.

## Conditions before a tag

On each branch:

1. The whole tree builds without a compiler warning and the upstream regression suite passes.
2. The suites of every KingresDB extension pass in tree.
3. The integration suite of the control plane passes against instances of that major.
4. The package tests pass: the Debian package, the image and the three-node compose cluster.
5. The console's checks pass (they do not depend on the major and are run once).
6. The two branches agree: `git diff kingres-18 kingres-19 -- 'contrib/kingres_*' kingres` prints nothing.
7. `kingres-19` is on a final upstream `REL_19_x` tag, not a release candidate. Until then it is a pre-release and nothing is tagged from it.

All of these are run on a developer's machine (there is no GitHub Actions) and their results go in the work log.

## Building the artifacts

The release build recipe is `kingres/packaging/build/build.sh`. It builds from a clean snapshot of a revision (so uncommitted work is never built): the server, client programs and contrib modules with meson as an optimised build with assertions off, the web console, and `kingresd` with the console embedded, as static Linux binaries; then it stages an installation tree under `/opt/kingres`. The image and the `.deb` are made from that tree. The recipe reads the PostgreSQL major from the source it is given and checks it against the server it built, so the major is never typed twice. The toolchain versions (Go, Node.js) and their checksums are pinned in `kingres/packaging/build/versions.env`, and changing them is a reviewed change. See [[Installing and Packaging]].

## State of the two branches

On 2026-11-15, when `releases.md` recorded its state: `kingres-18` was on `REL_18_7` and the default branch; `kingres-19` existed on `REL_19_RC2` with the three then-registered core patches and sync commits. The whole tree built with assertions and no warning, the core regression suite passed, the extension suites passed in tree, and out of tree every extension passed on both majors with `-Werror`. Not checked on 19 at that date: the control plane's integration suite and the packaging. The README of 2026-11-17 and later entries say the control plane's integration suite passes on 19; the packaging README says it builds either major. Check [[Limitations and Known Issues]] and the work log for the current state.

## History rewrite

Both branches were rewritten once on 2026-11-16 by decision of the project owner (see [[Branching and Synchronisation]]). It is not a precedent, and nothing is rewritten after the first release is tagged.

## Not decided

Support periods per major (PostgreSQL 18 is supported upstream until 2030-11-14, but KingresDB's own policy is open), the numbering relative to PostgreSQL's, and the upgrade of a cluster between majors.

## Sources

- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
- [kingres/docs/dev/upstream-sync.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/upstream-sync.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/packaging/build/build.sh](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/build/build.sh)
- [kingres/packaging/build/versions.env](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/build/versions.env)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/adr/0023-one-extension-source-for-several-majors.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)
