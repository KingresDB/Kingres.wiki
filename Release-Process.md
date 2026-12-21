# Release Process

**The first release, 0.1.0, was published on 2026-11-28, and so was its patch release 0.1.1 (see "Patch releases" below); the current release is 0.5.6 (2026-12-21, see "The release 0.5.6" below; before it came 0.5.5, 2026-12-20, 0.5.4, 2026-12-19, 0.5.3, 2026-12-19, 0.5.2, 2026-12-17, 0.5.1, 2026-12-16, 0.5.0, 2026-12-15, 0.4.1, 2026-12-13, and 0.4.0, 2026-12-12).** The tags are `kingres-0.1.0-pg18` (on `kingres-18`) and `kingres-0.1.0-pg19` (on `kingres-19`), with one GitHub release for each ([kingres-0.1.0-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.0-pg18), [kingres-0.1.0-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.0-pg19)); the changelog heading reads `## [0.1.0] - 2026-11-28`. The project owner decided that the first release contains every phase of the roadmap except phase 8 (atomic visibility and the multi-node ledger; in design, nothing built) and phase 15 (third-party extension management, designed, after 0.1.0), and that nothing was tagged or published before they were finished ([[Status and Roadmap]]). This page describes the process of [releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md) and the script [release.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/release/release.sh); the script was used for the release 0.1.0 (its own test, `kingres/packaging/test/test-release.sh`, runs it against a small test repository).

## One KingresDB per PostgreSQL major

KingresDB is released for every supported PostgreSQL major at the same time, from one state of its own code ([ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)). Whoever installs it chooses the major. A cluster runs one major: all its servers are installed from the same branch, and moving a cluster from one major to the next is a separate procedure that is not designed yet.

## What a release is

A release is one commit of `kingres-18` and the sync commit of `kingres-19` made from it, both tagged, with the artifacts built from each. Branches and the sync rule are on [[Branching and Synchronisation]].

| Thing | PostgreSQL 18 | PostgreSQL 19 |
|---|---|---|
| Tag | `kingres-<version>-pg18` | `kingres-<version>-pg19` |
| Debian package | `kingres_<version>+pg18-<revision>_amd64.deb` | `kingres_<version>+pg19-<revision>_amd64.deb` |
| RPM, one per target (RHEL 9 and 10 families, Fedora 44 and 45; from 0.2.0; 0.1.0 and 0.1.1 have none) | `kingres-pg18-<version>-<revision>.el9.x86_64.rpm`, `.el10`, `.fc44`, `.fc45` | `kingres-pg19-<version>-<revision>.el9.x86_64.rpm`, `.el10`, `.fc44`, `.fc45` |
| Image tag | `kingres:<version>-pg18` | `kingres:<version>-pg19` |
| What the server reports | `18.x (KingresDB <version>)` | `19.x (KingresDB <version>)` |

`<version>` is `kingres_version` in the top-level `meson.build` (`0.1.0` at the first release), the same on both branches. `kingres:<version>` without a suffix is not published: the major is always chosen explicitly. Release tags point to commits of the product branches and are never moved. Upstream PostgreSQL tags are never pushed. The packages are `.deb` files and a container image; there is no rpm and no arm64 build.

## Gates before a tag

On each branch:

1. The whole tree builds without a compiler warning and the upstream regression suite passes (checks `tree-build` and `core-regress`).
2. The suites of every KingresDB extension pass in tree (`extension-suites`).
3. The integration suite of the control plane passes against instances of that major (`integration`).
4. The package tests pass: the Debian package, the RPM of every target (from 0.2.0; not required with `--skip-rpm`), the image and the three-node compose cluster (`package-deb`, `package-rpm-<target>`, `package-rpm-selinux-<target>`, `package-image`, `package-compose`). The targets are listed in `packaging/rpm/targets.txt` (el9, el10, fc44, fc45, each with a base image pinned by digest); the script builds the RPM once per target and refuses a release in which a target of that list is missing on either product branch, so a target is never dropped silently.
5. The console's checks pass; they do not depend on the major and are run once (`console`, major `all`).
6. The two branches agree: `git diff kingres-18 kingres-19 -- 'contrib/kingres_*' kingres` prints nothing.
7. Both branches are on a final upstream release (a pre-release such as `19rc2` is refused).
8. The heading of the release in `kingres/CHANGELOG.md` carries its date, **set by hand in the commit that is tagged** (for the first release `## [0.1.0] - 2026-11-28` in place of `## [0.1.0] - not released`). The script reads the changelog from the commit `--commit18` and never edits it. The heading must still start with `## [<version>]`, and the section must have no `### Pending` part.

**GitHub Actions are not used.** Actions is off for the repository and no workflow is published; every check runs on a developer's machine, and its result goes in the work log and in the record of checks below.

## The release script

`kingres/packaging/release/release.sh` makes a release from the two product branches:

```
kingres/packaging/release/release.sh --version <version> --commit18 <sha> --commit19 <sha> \
    --checks-file <record> --out <dir> [--work <dir>] [--revision N] [--skip-images] [--sign-tags] [--dry-run]
```

1. **Gates.** All are checked, every failure is listed, nothing is built if one fails: a clean working tree (untracked files count); `kingres-18` and `kingres-19` at the commits named; `kingres_version` of `meson.build` equal to `--version` on both; PostgreSQL major 18 and 19, both final releases; `contrib/kingres_*` and `kingres` identical on both commits; neither tag exists; `kingres/CHANGELOG.md` has a section `## [<version>]` without a `### Pending` part; the release-notes template exists; the **record of the final checks** says every required check passed on the right commit; the output directory is empty; Docker is available unless `--skip-images` is given.
2. **Builds**, per major, from the commit of the branch: `build/build.sh`, `deb/build-deb.sh` and, unless skipped, `docker/build-image.sh` and `docker save`. Artifacts go to `<dir>/pg18` and `<dir>/pg19`.
3. **Checksums:** `<dir>/SHA256SUMS`, checked with `sha256sum -c`. They are not signed.
4. **Release notes:** `<dir>/RELEASE-NOTES.md`, made from `kingres/docs/release-notes-template.md` with the changelog section, the artifacts and the recorded checks.
5. **Tags:** `kingres-<version>-pg18` and `kingres-<version>-pg19` are created **locally**, as annotated tags (signed with `--sign-tags`), on the two commits, as the very last step.
6. It prints the manual steps and stops: pushing the branches and the tags, and creating the GitHub release of each tag with its files. **The script never pushes and never contacts GitHub.**

`--dry-run` runs every gate and prints the plan and the manual steps; it builds nothing, writes nothing, creates no tag and exits non-zero when a gate fails. Without Docker, `--skip-images` builds the packages only; the notes then say the images were not built, and the image checks are not required. Signing the checksums, signing packages and images and publishing them are the project owner's decisions and are not part of the script.

### The record of the final checks (`--checks-file`)

A text file kept by whoever ran the checks, one line per run: `<commit> <major> <check> <pass|fail> [text]`, where `<major>` is `18`, `19` or `all`; lines that start with `#` and blank lines are ignored. The required checks are, per major, `tree-build`, `core-regress`, `extension-suites`, `integration`, `package-deb`, `package-image` and `package-compose` (the last two not with `--skip-images`), and for `all` the `console` check. A later line replaces an earlier one for the same major and check, and a check recorded on another commit does not count (the commit must be the one named by `--commit18` for `18` and `all`, and by `--commit19` for `19`). The script does not run these multi-hour suites; it refuses to release without them. Without `--checks-file` every run is refused, and a dry run reports the missing record as a failed gate.

### Building the artifacts

`kingres/packaging/build/build.sh` builds from a clean snapshot of a revision (so uncommitted work is never built): the server, client programs and contrib modules with meson as an optimised build with assertions off, the web console, and `kingresd` with the console embedded, as static Linux binaries; then it stages an installation tree under `/opt/kingres`. The image and the `.deb` are made from that tree. The recipe reads the PostgreSQL major from the source it is given and checks it against the server it built, so the major is never typed twice. The toolchain versions (Go, Node.js) and their checksums are pinned in `kingres/packaging/build/versions.env`, and changing them is a reviewed change. See [[Installing and Packaging]].

## After the script

Push the branches and the tags, then create the GitHub release of each tag with its files.

**The verifier release.** A KingresDB release makes only the product tags `kingres-<version>-pg18` and `kingres-<version>-pg19`; no separate `v<version>` tag is made. The signed release of the verifier (`kingres/verifier/scripts/release.sh`) is therefore cut with `--tag kingres-<version>-pg18`, by the holder of the release key, on a machine with the Go release of its `go.mod` (1.27.3). It builds the verifier files, writes `SHA256SUMS`, signs it with the release key (Ed25519, key name `kingres-verify-release`) and verifies the signed note it made before it prints anything. The public key and its fingerprint are on [[The Verifier]], section "The release key", and in the verifier's README.


## Patch releases

A patch release of a minor line is made on a **maintenance branch of that line**, so that the new work of the product branches stays out of it. 0.1.1 (2026-11-28) is the first one: `kingres-0.1.1-pg18` is commit `b70e7d0c90` on `kingres-18-0.1`, and `kingres-0.1.1-pg19` is commit `c796d5f43f` on `kingres-19-0.1`. How it was made, as the record for the next one:

- The tags were made by hand; the release script was not used for them.
- The checksums were signed with tools built from `kingres-18`, because the `release.sh` in the tag predates the signing: `kingres-SHA256SUMS` and `kingres-SHA256SUMS.note`, signed with the release key. They are checked with a verifier built from `kingres-18` after 2026-11-28 ([[Installing and Packaging]], [[The Verifier]]).
- The verifier was not released again; its files stay on the page of `kingres-0.1.0-pg18`.
- The heading of the `[0.1.1]` section in the CHANGELOG of the tags carries the date 2026-11-29 by mistake; the real date is 2026-11-28, and the tag is not moved.
- The release pages of 0.1.0 were edited to say "Superseded by 0.1.1".

What 0.1.1 fixes is on [[Release Notes]].

**The maintenance branches are never merged into the main branches.** Fixes flow one way, from the main branch to the maintenance branch, commit by commit; the version commits and release notes of a patch release stay on the maintenance branch only.

**How long a maintenance branch lives.** GitHub keeps only the maintenance branches of the line of the newest release (decided by the project owner on 2026-12-02). When a release is published, the maintenance branches of every older line are deleted from GitHub in the same sitting, after a check that each branch ends at the commit of the last release tag of its line; for example `kingres-18-0.2` and `kingres-19-0.2` were deleted when 0.3.0 was published on 2026-12-05, and the two branches of the 0.3 line were deleted when 0.4.0 was published on 2026-12-12 (0.3.1 had been released from them; they ended at its tags), so `kingres-18-0.4` and `kingres-19-0.4` were the branches of the newest line until 0.5.0 (2026-12-15), when `kingres-18-0.5` and `kingres-19-0.5` were made at its tags and the two branches of the 0.4 line were deleted (they ended at the tags of 0.4.1). The release tags are never deleted: they keep the code, and a deleted maintenance branch can be made again from its last tag if a fix is ever needed. `kingres-18-0.1` and `kingres-19-0.1` were deleted on 2026-12-02 (they ended at the tags `kingres-0.1.1-pg18` and `kingres-0.1.1-pg19`).

## Images on Docker Hub

The release images are public on Docker Hub as `kingres/kingres:<version>-pg18` and `kingres/kingres:<version>-pg19`, and `latest-pg18` and `latest-pg19` point to the newest release; there is no tag without the major. Every release pushes its images there too, by hand after the release pages exist (the script prints the steps and never logs in or pushes):

1. Load each published archive after checking its SHA-256 against the signed `kingres-SHA256SUMS`.
2. Tag it `kingres/kingres:<version>-pgNN` and push it; then move `latest-pgNN` to it.
3. Check that the label `org.opencontainers.image.revision` is the commit of the tag.
4. Log in only with `--password-stdin`, and log out right after the pushes. The archive stays on the release page.
5. Update the overview of the repository on Docker Hub (its front page) in the same sitting: the new rows of the tags table, `latest-pgNN` on the new rows, which version to use, the quick start, and every open known issue; then read it back without logging in. (The overviews of 0.2.1 and 0.2.2 were updated on 2026-12-02.)


## What release 0.2.1 added to the release process

Everything in this section is part of release 0.2.1 (2026-12-02, tagged on `kingres-18` and `kingres-19`); 0.2.0 does not have it.

- **The release script checks the executable bit.** `release.sh` runs `packaging/test/test-modes.sh` on both release commits before anything is built and refuses the release, naming the files, when a `*.sh` file or Debian maintainer script of `kingres/packaging` is not committed as 100755. `packaging-modes` is a required check of the record of the final checks.
- **The source archives are fetched first.** `release.sh` fills the source cache of the bundled extensions for both commits after the gates and the key and before its first build, and refuses a release when it cannot (`KINGRES_EXT_CACHE`, default `~/.cache/kingres/ext-sources`). To release without a network at that moment, run `packaging/extensions/fetch-sources.sh` earlier on a machine that has one, copy the cache over and set `KINGRES_EXT_FETCH_OFFLINE=1`, so that a missing file is an error and never a download. `release.sh` refuses `KINGRES_EXT_FETCH=0` and also `KINGRES_RPM_UNPINNED_BUILDER` and `KINGRES_EXT_ALLOW_UNPINNED`. See [[Building from Source]].
- **The RPM builder packages are pinned.** `packaging/rpm/pins/<target>.txt` lists the exact version of every package of each builder (el9, el10, fc44, fc45); `builder-packages.sh` installs those and checks that the installed set equals the list. The aim is that a builder layer rebuilt on another day is the same builder, so the bytes of the bundled extensions are the ones of the registry. The proof for the release record is one pinned build per family (el9 and fc45); it is part of the record of a release, so read the record of 0.2.1 in the developer release notes for what was shown.
- **When the pins are renewed.** Owner decision of 2026-11-30: the Fedora pins (fc44, fc45) and the EPEL pins (el10) are renewed with every release; the el9 and el10 pins also whenever a build says a pin is gone, when the base image digest of `targets.txt` moves, or for a security update of the toolchain the project wants. The release manager does it with `packaging/rpm/pin-builder.sh --target T` (it records the packages of a fresh container of the base image, proves them in a second one, and writes the pin file only when the proof passes), a day or more before the release, not on the release day. If the renewed pins change an extension digest, the digest sets of that target are pinned again in the same commit; if not, nothing else changes.
- **What the AlmaLinux vault fallback covers.** On el9 and el10 a pinned package that left the mirrors is looked for in the AlmaLinux vault of the minor release in the pin file. It does not help when that minor is still the current one and the vault has no tree for it yet (not shown either way; the fallback was shown only for a package of an earlier minor), when errata inside a minor replaced the build there too, or for EPEL (the vault has none, so a vanished EPEL pin on el10 has no fallback). Fedora keeps only the newest build of a package, so a Fedora pin can vanish within weeks and has no fallback. Every one of these stops the build before any compile and ships nothing unpinned.
- **Smaller changes.** The release notes template now gives the check of the signed checksums with `kingres-verify release verify`; the package tests (`test-compose.sh`, `test-deb.sh`, `test-rpm.sh`, `test-image.sh`) always end with their summary even when a diagnostic read fails; `KINGRES_IMAGE_JOBS=8` holds the compile jobs of the image build to 8 (see [[Installing and Packaging]]).

## The release 0.5.6 (2026-12-21)

0.5.6 is the sixth patch release of the 0.5 line (2026-12-21, the day after 0.5.5). It is made for both majors by the release script from the maintenance branches `kingres-18-0.5` and `kingres-19-0.5` (the shared trees of the kingres-18 line are equal to those of kingres-19), with the tags `kingres-0.5.6-pg18` and `kingres-0.5.6-pg19`; the images `kingres/kingres:0.5.6-pg18` and `-pg19`, and the variants `-full` and `-cdc` of each, go to Docker Hub and to GitHub Packages, with the operator image `kingres/operator:0.5.6` and the two Helm charts.

- **The version.** `kingres_version` in the top-level `meson.build` is 0.5.6, and both Helm charts are at `version` and `appVersion` 0.5.6 with their golden renderings. The date 2026-12-21 is set in the commit that is tagged: the heading of the `[0.5.6]` section of the CHANGELOG (a new empty `[Unreleased]` section stands above it), the READMEs, the guide, `limitations.md` and the release record (gate 6c of the release script checks them).
- **What the release changes** (the CHANGELOG has the full text): the fixes of the GitHub issues 101 to 114 and 116: a rebalance that balances each sharded database on its own (issue 110), a bucket move on PostgreSQL 18 (103), a statement that waits for a server that cannot be reached (102), change data capture from PostgreSQL 15 and 16 (112), the repair of the ledger of a database restored from a dump (105), backup before the restart that switches archiving on (114), the survivor of a two-server cluster (111), and the guide page on a value unique across shard groups (116). `kingres_shard` stays at 0.14 (the C source changed, no version script) and the REST contract goes from 0.60.0 to 0.61.0 (additive: one operation, two optional fields, two problem codes and texts).
- **Upgrading from 0.5.5** is an ordinary package or image upgrade, one server at a time; there is no extension update ([[Upgrades]]). The change a user notices: the rebalance, the refused drop of a database that a mirror targets, and the 409 of a backup run before the archive restart.
- **The final checks** are carried from earlier records for what the changes do not touch; the record of the final checks names each check, the commit it ran on and the commit it was carried from.

## The release 0.5.5 (2026-12-20)

0.5.5 is the fifth patch release of the 0.5 line (2026-12-20, the day after 0.5.4). It is made for both majors by the release script from the maintenance branches `kingres-18-0.5` and `kingres-19-0.5` (equal to the main branches at the release), with the tags `kingres-0.5.5-pg18` and `kingres-0.5.5-pg19`; the images `kingres/kingres:0.5.5-pg18` and `-pg19`, and the variants `-full` and `-cdc` of each, go to Docker Hub and to GitHub Packages, with the operator image `kingres/operator:0.5.5` and the two Helm charts.

- **The version.** `kingres_version` in the top-level `meson.build` is 0.5.5, and both Helm charts are at `version` and `appVersion` 0.5.5. The date 2026-12-20 is set in the commit that is tagged: the heading of the `[0.5.5]` section of the CHANGELOG, the READMEs, the guide, `limitations.md` and the release record.
- **What the release changes** (the CHANGELOG has the full text): the console and control-plane fixes found with the screenshots of 0.5.4, a C fix of `kingres_shard` (it closes its node connections at the end of a session), and the retest of issue 54 (`kingres_shard.serializable_across_groups` is cluster-only and the guide says how to set it). There are no new GitHub issues and no Breaking list. REST contract 0.60.0 (additive, no operation added), migrations 0050 to 0062 and `kingres_shard` 0.14, as in 0.5.4: no migration and no extension script changes.
- **Upgrading from 0.5.4** is an ordinary package or image upgrade, one server at a time ([[Upgrades]]).

## The release 0.5.4 (2026-12-19)

0.5.4 is the fourth patch release of the 0.5 line (2026-12-19, the same day as 0.5.3). It is made for both majors by the release script from the maintenance branches `kingres-18-0.5` and `kingres-19-0.5` (the sync commit makes the shared trees of the kingres-18 line equal to those of kingres-19), which are equal to the main branches at the release, with the tags `kingres-0.5.4-pg18` and `kingres-0.5.4-pg19`; the images `kingres/kingres:0.5.4-pg18` and `-pg19`, and the variants `-full` and `-cdc` of each, go to Docker Hub and to GitHub Packages, with the operator image `kingres/operator:0.5.4` and the two Helm charts.

- **The version.** `kingres_version` in the top-level `meson.build` is 0.5.4, and both Helm charts are at `version` and `appVersion` 0.5.4 with their golden renderings. The date 2026-12-19 is set in the commit that is tagged: the heading of the `[0.5.4]` section of the CHANGELOG (a new empty `[Unreleased]` section stands above it), the READMEs, the guide, `limitations.md` and the release record (gate 6c of the release script checks them).
- **What the release changes** (the CHANGELOG has the full text): pull requests 95, 96, 97 and 98 (Go 1.27.5 for four findings of the Go standard library, a third and a fourth review of the whole system with their fixes, and the items the fourth review had left open: `kingres_shard` 0.14, console fixes and small fixes of the control plane, the last two from an outside contributor) with the fixes of their review, and three changes of the console (help beside every page, a blocking step taken where the action waits, a fresher look). There are no new GitHub issues. The REST contract stays at 0.59.0 (only descriptions were corrected) and migrations 0050 to 0062 are as in 0.5.3: no migration changed. `kingres_shard` goes from 0.13 to 0.14 (`kingres_shard--0.13--0.14.sql`, two functions): the cleanup of a bucket move waits again for the prepared transactions of its switch, which since 0.5 have the names `kingres_h<group>_...`. The other extensions keep their versions. The library of `kingres_shard` has two C fixes. A new TAP test, `t/384`, fails on the 0.13 function and passes on 0.14.
- **Upgrading from 0.5.3** is an ordinary package or image upgrade, one server at a time, followed by the update of `kingres_shard` to 0.14 in every database that has it ([[Upgrades]]); it has a short Breaking list (a refusal of an address that used to be accepted). The optional package `kingres-cdc` is upgraded with the main package.
- **The final checks** are carried from earlier records for what the changes do not touch; the record of the final checks names each check, the commit it ran on and the commit it was carried from.

## The release 0.5.3 (2026-12-19)

0.5.3 is the third patch release of the 0.5 line (2026-12-19, two days after 0.5.2). It is made for both majors by the release script from the main branches (`kingres-18`, and `kingres-19` by the sync commit), with the tags `kingres-0.5.3-pg18` and `kingres-0.5.3-pg19`; the images `kingres/kingres:0.5.3-pg18` and `-pg19`, and the variants `-full` and `-cdc` of each, go to Docker Hub and to GitHub Packages, with the operator image `kingres/operator:0.5.3` and the two Helm charts.

- **The version.** `kingres_version` in the top-level `meson.build` is 0.5.3, and both Helm charts are at `version` and `appVersion` 0.5.3 with their golden renderings. The date 2026-12-19 is set in the commit that is tagged: the heading of the `[0.5.3]` section of the CHANGELOG, the READMEs, the guide, `limitations.md` and the release record.
- **What the release changes** (the CHANGELOG has the full text): the later console commits of pull request 94 with the fixes of their review, the low findings of the review of 0.5.2, a fix of the C source of `kingres_shard` (`add_node`) and the repair of change data capture for the Debezium sources; there are no new GitHub issues and no Breaking list. REST contract 0.59.0 (additive, no operation added), migrations 0050 to 0062 and `kingres_shard` 0.13, as in 0.5.2: no migration and no extension script changes, but the C source of `kingres_shard` changed.
- **Upgrading from 0.5.2** is an ordinary package or image upgrade, one server at a time ([[Upgrades]]); the package `kingres-cdc` moves with it.
- **The final checks** are carried from earlier records for what the changes do not touch.

## The release 0.5.2 (2026-12-17)

0.5.2 is the second patch release of the 0.5 line (2026-12-17, the day after 0.5.1). It is made for both majors by the release script from the main branches (`kingres-18`, and `kingres-19` by the sync commit), with the tags `kingres-0.5.2-pg18` and `kingres-0.5.2-pg19`; the images `kingres/kingres:0.5.2-pg18` and `-pg19`, and the variants `-full` and `-cdc` of each, go to Docker Hub and to GitHub Packages, with the operator image `kingres/operator:0.5.2` and the two Helm charts.

- **The version.** `kingres_version` in the top-level `meson.build` is 0.5.2, and both Helm charts are at `version` and `appVersion` 0.5.2 with their golden renderings. The date 2026-12-17 is set in the commit that is tagged: the heading of the `[0.5.2]` section of the CHANGELOG (a new empty `[Unreleased]` section stands above it), the READMEs, the guide, `limitations.md` and the release record (gate 6c of the release script checks them).
- **What the release changes** (the CHANGELOG has the full text): two pull requests with the fixes of their reviews (the review of the REST server against its contract, the command line, the console, failover, backup, change data capture, security and tests; and an MCP server for AI agents, the administration commands of `kingres-cli`, the console pages it lacked, a planned switchover without the long pause, the alerts of the failover and the write guard, the extensions of the system database after an image-only roll, and the log of a new node); there are no new GitHub issues. REST contract 0.58.0 (one operation added, not only additive), migrations 0050 to 0062 and `kingres_shard` 0.13, as in 0.5.1: no migration and no extension script changes, but the C source of `kingres_shard` changed.
- **Upgrading from 0.5.1** is an ordinary package or image upgrade, one server at a time ([[Upgrades]]), after the Breaking list has been read: unlike 0.5.1, this patch release has one.
- **The final checks** are carried from earlier records for what the changes do not touch; the record of the final checks names each check, the commit it ran on and the commit it was carried from.

## The release 0.5.1 (2026-12-16)

0.5.1 is the first patch release of the 0.5 line (2026-12-16, the day after 0.5.0). It is made for both majors by the release script from the main branches (`kingres-18`, and `kingres-19` by the sync commit), with the tags `kingres-0.5.1-pg18` and `kingres-0.5.1-pg19`; the images `kingres/kingres:0.5.1-pg18` and `-pg19`, and the variants `-full` and `-cdc` of each, go to Docker Hub and to GitHub Packages, with the operator image `kingres/operator:0.5.1` and the two Helm charts.

- **The version.** `kingres_version` in the top-level `meson.build` is 0.5.1, and both Helm charts are at `version` and `appVersion` 0.5.1 with their golden renderings. The date 2026-12-16 is set in the commit that is tagged: the heading of the `[0.5.1]` section of the CHANGELOG (a new empty `[Unreleased]` section stands above it), the READMEs, the guide, `limitations.md` and the release page of the developer guide (gate 6c of the release script checks them).
- **What the release changes** (the CHANGELOG has the full text, [[Release Notes]] the summary): the issues 83 to 91, the create and the drop of a database on a server that holds only standbys, the removal of a mirror whose preparation failed, the plan of a clone of a database with the ledger, `kingres-cli server add` without `--group` and the console fixes of a walkthrough of 0.5.0. REST contract 0.57.0, migrations 0050 to 0062, `kingres_shard` 0.13, as in 0.5.0: no migration and no extension script changes.
- **Upgrading from 0.5.0** is an ordinary package or image upgrade, one server at a time ([[Upgrades]]); the preload list does not change, so no restart of the instances is needed. In a mixed cluster the two new internal peer calls are answered 404 by the servers of 0.5.0, which the servers of 0.5.1 handle.
- **The final checks** are carried from earlier records for what the fixes do not touch ([[Testing Strategy]]). The known issues found after the freeze are on [[Limitations and Known Issues]].

## The release 0.5.0 (2026-12-15)

0.5.0 is the first release of the 0.5 line, published on 2026-12-15 for PostgreSQL 18.7 and 19.0 as `kingres-0.5.0-pg18` (commit `05192ff7c05bdbb5353ef51d88b486a2069ca9de`) and `kingres-0.5.0-pg19` (commit `be66213e20c009a21929fb79a9fe92967416c5d5`).

- **It is released from the main branches** `kingres-18` and `kingres-19`, as 0.4.0 was. The maintenance branches `kingres-18-0.5` and `kingres-19-0.5` were made at the tag commits, and `kingres-18-0.4` and `kingres-19-0.4` were deleted (the tags of 0.4.0 and 0.4.1 stay; see "How long a maintenance branch lives" above). Every link of the wiki and of the overviews that pointed into the deleted branches was repointed before the deletion.
- **The date is in the tagged commit.** The heading of the `[0.5.0]` section of the CHANGELOG and the pages that name the release date carry 2026-12-15 in the commit that is tagged (0.2.2 had missed it).
- **The signed checksums are made in several parts.** A signed note holds at most 32 lines, and a release has about 90 files, so `release.sh` writes `kingres-SHA256SUMS-pg18-deb`, `-pg18-rpm`, `-pg18-image`, the same three for `pg19`, and `-manifest`, each a self-contained sums file with its own signed note (`<part>.note`), every file in exactly one part, and it refuses a plan or a part of more than 32 lines. The note format and the verifiers already published are unchanged. The release page of each major also carries a legacy `kingres-SHA256SUMS` with its note (the manifest and the main packages of that major) so that the console upgrade of a 0.4.x server still reads it. The console upgrade of 0.5.0 and later reads the parts and still reads the single file of an older release. See [[Installing and Packaging]] and [[Upgrades]].
- **More packages and images.** Besides the main package the script builds, sums, signs and lists the optional packages (`kingres-plpython`, `kingres-plperl`, `kingres-jit`, `kingres-dev`) and `kingres-cdc` (Debian and Ubuntu; `kingres-pg<N>-cdc` on the RPM platforms), and the three images of each major: plain, `-full` and `-cdc` ([[Optional Packages and Images]]). The change data capture runner is built by `cdc/runner/build-runner.sh` in a container. The registry digests are read for every variant (`registry-digests.sh` includes the `-cdc` images) and signed as `kingres-image-digests`.
- **The order of the sitting** for the run: the release commit on the main branch (version, charts, CHANGELOG with the date, guide, upgrade page), the sync commit for `kingres-19`, the release run, the checks of the files and of the notes, the branches and the two tags by explicit refspec (never `--tags`, never upstream tags), the release pages (one per major, the contract of the tag attached, every sums part and its note, the manifest), the old release marked superseded, Docker Hub (six images of the release and the operator), GitHub Packages (images, operator, charts as OCI), the digests, the overviews of the Docker Hub repositories, the check of old links, the deletion of the 0.4 branches, the forward of the main branches, the wiki and the answers to the issues.
- **Lessons of the run.** The executable bit of `cdc/runner/build-runner.sh` had to be committed (the release script runs it directly) and the archive check of `test-modes.sh` reads the scripts of `kingres/cdc/runner` too; the build container of the `kingres-cdc` RPM now gives the files it leaves in the work and output folders back to the caller also when `rpmbuild` fails, so that the clean-up of the work folder no longer fails on files owned by root (the first run stopped there); the table of real block headers of OpenTimestamps was refreshed for the release (block 979992 of 2026-12-13).
- **Registries.** Docker Hub: `kingres/kingres:0.5.0-pg18` and `0.5.0-pg19` and the variants `-full` and `-cdc` of each, with `latest-pg18`, `latest-pg19` and their variants, and `kingres/operator:0.5.0`. GitHub Packages: the same images, `ghcr.io/kingresdb/operator:0.5.0` and the two Helm charts as OCI artifacts (version 0.5.0).
- **The checks of the release** follow the rule of the owner: only what a change touches is tested and the carried rows are named; no full gate is run ([[Testing Strategy]]).
- **What the release changes** is in [[Release Notes]]; the known issues are on [[Limitations and Known Issues]]. No benchmark figure is part of the release ([[Benchmark and Chaos Tooling]]).


## The release 0.4.1 (2026-12-13)

0.4.1 is the first patch release of the 0.4 line, published on 2026-12-13 for PostgreSQL 18.7 and 19.0 as `kingres-0.4.1-pg18` (commit `88cbb81764f2aea21e43775f6dea4dbad85bf701`) and `kingres-0.4.1-pg19` (commit `634745d2658f5858f11bb7e204f7ba420ea5a309`).

- **It is released from the maintenance branches** `kingres-18-0.4` and `kingres-19-0.4`, which were made at the tags of 0.4.0 (see "How long a maintenance branch lives" above; both were deleted at 0.5.0).
- **More on the page:** the same files as 0.4.0 (three `.deb` per major, the RPM packages, the image archive, the signed checksums and the manifest `kingres-upgrade-0.4.1.json`). The signed manifest of 0.4.1 does not list the Debian files either ([[Upgrades]]).
- **Registries.** Docker Hub: `kingres/kingres:0.4.1-pg18` and `0.4.1-pg19` with `latest-pg18` and `latest-pg19`, and `kingres/operator:0.4.1`. GitHub Packages: the same images, `ghcr.io/kingresdb/operator:0.4.1` and the two Helm charts as OCI artifacts (version 0.4.1).
- **No new migration, no extension script changed** (migrations 0050 to 0059; `kingres_shard` 0.12, `kingres_timepart` 0.5, `kingres_ledger` 0.3, `kingres_columnar` 0.2, `kingres_sketch` 1.0); the release script checks the preload list and the internal API against the tag of 0.4.0, so the step from 0.4.0 needs no restart of the instances. The REST contract is 0.54.0.
- **Release tooling.** The executable-bit gate of `release.sh` (`test-modes.sh`) failed once on `kingres-19` with "`test-upgrade-image.sh` not executable" although the file is committed as 100755, and passed on the rerun. The failure could not be reproduced (40 runs of the script and 9000 trials of its archive check), and the script reads the modes from the git objects of the commit, not from a checkout. The archive check piped the listing into `grep -q` once per script, which can fail with SIGPIPE under `pipefail` and was read as "not executable", and used the path as a regular expression; the listing is now read once into a table, each path is compared exactly, and a failure prints the mode the archive has. `test-release.sh` (236 checks) passes.
- **What the release changes** is in [[Release Notes]]; the known issues found after the freeze are on [[Limitations and Known Issues]].

## The release 0.4.0 (2026-12-12)

0.4.0 is the fourth minor release, published on 2026-12-12 for PostgreSQL 18.7 and 19.0 as `kingres-0.4.0-pg18` (commit `7d3d99bd8534b0539cc288c7ce31dd55f8418076`) and `kingres-0.4.0-pg19` (commit `e26ace5acf670215c1a73754d06ac7087c40b47d`).

- **It is released from the main branches** `kingres-18` and `kingres-19`, as 0.3.0 was. The maintenance branches `kingres-18-0.4` and `kingres-19-0.4` were made at the tag commits afterwards (each ends at its tag), and the branches of the 0.3 line were deleted from GitHub, as the rule of the maintenance branches says; the tags of 0.3.x stay. A link to a file of an older release uses the tag form, for example `blob/kingres-0.3.1-pg18/...`, because a link to a deleted branch is broken.
- **The date is set in the commit that is tagged.** The heading of the `[0.4.0]` section of the CHANGELOG, the READMEs, the guide, `releases.md` and the pages that name the release date carry 2026-12-12 in the tagged commit (0.2.2 had missed it; the release script refuses a commit without it). The dates of earlier runs on kind are left as they were.
- **Signed registry digests (new).** After the images are pushed, the release carries `kingres-image-digests` (signed with the release key, with its note) and the table `IMAGE-DIGESTS.md`, which give the registry digest of every image, so a digest can be checked the same way as the checksums ([[The Verifier]]). The signed upgrade manifest may carry an optional `build_commit`; 0.4.0 reads and ignores it.
- **More files on the page:** three `.deb` files per major (Ubuntu 24.04, Debian 12 and Debian 13; the signed manifest of 0.4.0 does not list the Debian files), the RPM packages of the four targets, the image archive, `kingres-SHA256SUMS`, `kingres-upgrade-0.4.0.json` and `openapi-0.4.0.yaml` (the REST contract of the tag, not in the signed sums).
- **Registries.** Docker Hub: `kingres/kingres:0.4.0-pg18` and `0.4.0-pg19` with `latest-pg18` and `latest-pg19`, and `kingres/operator:0.4.0`. GitHub Packages: the same images by manifest copy (identical digests), `ghcr.io/kingresdb/operator:0.4.0` and the two Helm charts as OCI artifacts (version 0.4.0); the packages are public.
- **Release duty: the table of real OpenTimestamps block headers is refreshed for every release** (`kingres-ots-run headers`; for 0.4.0 the newest row is block 979550 of 2026-12-10, checked against three public explorers, with the record kept under `docs/evidence`; the daemon warns again from 2027-12-10).
- **Record of the final checks.** The record names, for every check, the commit it ran on; after a fix only what the fix touches is run again and the rest is carried over, and the record says so. The 0.4.0 checks were the core regress suites, the extension suites of all extensions on both majors, the cluster tests, the packaging modes, the Ubuntu, Debian 12 and 13 and RPM package tests (including the upgrade from 0.3.1) and the runs on kind of the Kubernetes upgrade. GitHub Actions is not used; every check runs locally.
- **What the release changes** (the full text is in [[Release Notes]]): backup and restore, clone and snapshot, live transfer, atomic visibility and the multi-node ledger, the credential store, adoption, the upgrade by the operator and Debian packages. The REST contract is 0.53.0 and the migrations are 0050 to 0059. The step from 0.3.x is by hand ([[Upgrades]]).

## The release 0.3.1 (2026-12-07)

(Superseded by 0.4.0.) 0.3.1 is the first patch release of the 0.3 line, published on 2026-12-07 for PostgreSQL 18.7 and 19.0 as `kingres-0.3.1-pg18` (commit `fc5cd029e18536f789eec893f7b37a3fb190823a`) and `kingres-0.3.1-pg19` (commit `e10a803b8c65bd0e438a4979110c8e33ef13e709`).

- **It was released from the maintenance branches of the 0.3 line**, which were made at the tags of 0.3.0, not from the main branches (the main branches moved on toward 0.4.0). Those branches were deleted when 0.4.0 was published; the tags stay.
- **From 0.3.1 every release pushes more than the images.** Besides `kingres/kingres:<version>-pgNN` and `latest-pgNN` it pushes the operator image `kingres/operator:<version>` (multi-architecture, amd64 and arm64, no `latest`) to Docker Hub, and to GitHub Packages (ghcr.io) the images (`ghcr.io/kingresdb/kingres`, the same tags, copied by manifest so that the digests are identical), `ghcr.io/kingresdb/operator:<version>` and the two Helm charts as OCI artifacts (`oci://ghcr.io/kingresdb/charts/kingres-cluster` and `.../kingres-operator`). `release.sh` prints the steps of the operator image, and a new gate refuses a release whose Helm charts do not say the release version.
- **A file is attached that is not in the checksums:** every release page carries `openapi-0.3.1.yaml`, the REST contract of the tag (0.42.0). It is not part of the signed checksums. The product `kingres-SHA256SUMS` is signed with the release key ([[The Verifier]]).
- **What the release changes** (the full text is in [[Release Notes]]): the stored LDAP bind password, the setting `kingres_shard.serializable_across_groups`, and the fixes of the issues 55, 56, 60, 63, 64 and 65. The preload list changes (a new library), so the step from 0.3.0 is by hand ([[Upgrades]]).

## The release 0.3.0 (2026-12-05)

(Superseded by 0.3.1.) 0.3.0 is the third minor release, published on 2026-12-05 for PostgreSQL 18.7 and 19.0 as `kingres-0.3.0-pg18` and `kingres-0.3.0-pg19` (the tags name the commits); the images are on Docker Hub as `kingres/kingres:0.3.0-pg18`, `0.3.0-pg19`, `latest-pg18` and `latest-pg19`. It is made for both majors by the release script, like 0.1.0 and 0.2.0.

- **It is released from the main branches** `kingres-18` and `kingres-19`, not from a maintenance branch. The maintenance branches of the 0.3 line were made at the tag commits afterwards (and deleted when 0.4.0 was published), and the branches of the 0.2 line (`kingres-18-0.2` and `kingres-19-0.2`) were deleted from GitHub, as the rule of the maintenance branches says; the tags of 0.2.x stay. 0.2.3 is superseded.
- **The date is set in the commit that is tagged:** the heading of the `[0.3.0]` section of the CHANGELOG, the READMEs, the guide and the install guide (gate 6c of the release script checks them).
- **What the release changes** (the full text is in [[Release Notes]]): the upgrade of a cluster from the console and `kingres-cli`, Warm-up and the WAL on its own device, Kubernetes (the Helm chart and the operator), and GSSAPI, LDAP and PAM in the packages. The upgrade helper ships in the Debian package and the RPMs, not in the image. The REST contract is 0.41.0 and the migrations are 0048 and 0049.
- **Three repairs made for the release.** Three package test scripts (`check-release-keys.sh`, `test-wal-mount.sh` and `helper-flow.sh`) were not executable in git and are now (gate 3 of the release script refuses a packaging script that is not executable), and a duplicated `ENV` instruction of the image `Dockerfile` was removed.
- **Upgrading from 0.2.x** is by hand, because no 0.2.x package has the upgrade helper ([[Upgrades]]).

## The patch release 0.2.3 (2026-12-04)

Published on 2026-12-04 for PostgreSQL 18.7 and 19.0 as `kingres-0.2.3-pg18` (commit `349694a0dfc7d4920bdc41a20ef0f01b1e425793`) and `kingres-0.2.3-pg19` (commit `e3ad499e98cab2b0e61e7a1be0dfdfb1ceecb0f4`); the images are on Docker Hub as `kingres/kingres:0.2.3-pg18`, `0.2.3-pg19`, and, until 0.3.0, `latest-pg18` and `latest-pg19`.

- **Why.** Two defects of the 0.2 line: adding a server to a cluster that has had a failover failed with `KS001` (releases 0.1.1 to 0.2.2), and an orphaned failover could wait behind a long task (up to 0.2.2). See [[Release Notes]] and [[Limitations and Known Issues]].
- **From maintenance branches.** As 0.2.2, it was made from `kingres-18-0.2` and `kingres-19-0.2` at 0.2.2, so nothing of 0.3.0 is in it. The REST contract (0.37.0) and the extension versions are those of 0.2.2; there is no SQL change and no migration.

## The patch release 0.2.2 (2026-12-02)

Decided by the project owner on 2026-12-02 ([ADR 0060](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0060-a-vanished-server-is-failed-over-like-a-crashed-one-and-the-fix-ships-in-0-2-2.md)) and published the same day for PostgreSQL 18.7 and 19.0: `kingres-0.2.2-pg18` is commit `4c7f8dc9c82ad450038ebfd31a5c6ef6f1e68e78` and `kingres-0.2.2-pg19` is commit `10ff44579a89a0bc01bd6137bac3db4761f3c2c1` (marked latest). What it contains is on [[Release Notes]].

- **Why.** In 0.2.1 and earlier a group whose primary's host vanishes (packets dropped, no answer) has no primary for many minutes, while a crashed server is failed over in about a minute. No data is at risk; the group is unavailable. See [[Limitations and Known Issues]].
- **From maintenance branches.** The main branches already hold work of 0.3.0, so 0.2.2 was made from `kingres-18-0.2` and `kingres-19-0.2`, cut from the tags `kingres-0.2.1-pg18` and `kingres-0.2.1-pg19`, as `kingres-18-0.1` and `kingres-19-0.1` were cut for 0.1.1. The changes were taken from the main branch commit by commit; nothing of 0.3.0 is in it.
- **What went in.** The failover fix; the fixes on the main branch that matter to a running 0.2.1 cluster (the settings of a server changed by two writers at once, a port clash recognised from the log directory, the job count reaching the bundled extensions, `pg_read_server_logs` removed from the list of dangerous predefined roles); the container build made to work on a clean Docker cache; the renewed pins of the Fedora 44 and 45 builders; and the version number.
- **How it was made.** The release script ran in a clean clone of the two maintenance branches, built the Debian package, the four RPMs and the image of each major, and signed the product `kingres-SHA256SUMS` with the release key. The downloads of the release pages were verified against the signed checksums with `kingres-verify release verify`. The images were loaded after the check of the signed checksums, tagged `0.2.2-pg18` and `0.2.2-pg19`, pushed to Docker Hub, and `latest-pg18` and `latest-pg19` were moved to them; the overview of the repository on Docker Hub was updated in the same sitting.
- **A step that was missed: the date.** The tagged commits still say "not released" in the CHANGELOG heading and in the README and the guide; the date was set in the next commit of each maintenance branch, and the tags were not moved, because the images and the signed checksums name the tagged commits. A guard in the release script against this is being added on the main branches and is not merged yet.
- **The maintenance branches.** `kingres-18-0.2` and `kingres-19-0.2` stayed on GitHub as the branches of the newest line until 0.3.0 was published; they were deleted then (the tags stay). The 0.1 branches were deleted on 2026-12-02, after this release (the tags of 0.1.0 and 0.1.1 stay).

## The release 0.2.1 (2026-12-02)

0.2.1 is the first patch release of the 0.2 line, made for both majors from the main branches `kingres-18` and `kingres-19` themselves (not from a maintenance branch; the main branches held only the work of 0.2.1): `kingres-0.2.1-pg18` is commit `f709a17d5a8279f931bf15e6087dea213fc20658` and `kingres-0.2.1-pg19` is commit `7139e0939fc09eef6406a5dcea09a483841f6a07`. `kingres_version` is 0.2.1 on both branches. Each GitHub release carries the Debian package, the four RPMs, the image archive and the signed `kingres-SHA256SUMS`, and the images are on Docker Hub (`0.2.1-pg18`, `0.2.1-pg19`, `latest-pg18` and `latest-pg19`). The final checks ran on the candidate commits on 2026-12-01; the tagged commits differ from them only in documents and test files, so the checks are carried over by the rule of the record of the final checks. A maintenance line (`kingres-18-0.2` and `kingres-19-0.2`, made from these tags) is made only when a release 0.2.x after 0.2.1 is needed once the work of 0.3.0 has landed; it was used for 0.2.2 (see above). What it contains is on [[Release Notes]].

## The release 0.2.0 (2026-11-30)

0.2.0 is the second release, made for both majors from the commits of `kingres-18` and `kingres-19`: `kingres-0.2.0-pg18` is commit `3e5c5da47deb2ebd98323f23939ec615f1b3093d` and `kingres-0.2.0-pg19` is commit `fd07b560bfac3b7b608d2c5ed55bcee5bb314c0f`. It is the first release with RPM packages (one per target and major, four targets); its product checksums (`kingres-SHA256SUMS` and the signed note) are signed with the release key, and its images are on Docker Hub. What it contains is on [[Release Notes]].
The images of 0.1.0 and 0.1.1 were pushed this way on 2026-11-28. See [[Installing and Packaging]] for how to pull and check one.
## What the release 0.1.0 consists of

Each of the two GitHub releases carries the Debian package of its major (`kingres_0.1.0+pg18-1_amd64.deb`, `kingres_0.1.0+pg19-1_amd64.deb`), the container image of its major as a `docker save` archive (`kingres:0.1.0-pg18`, `kingres:0.1.0-pg19`), `SHA256SUMS` and the release notes (0.1.0 has no RPM and its `SHA256SUMS` is not signed; 0.1.1 has no RPM either, and 0.2.0 adds one per target and major; 0.1.1 and 0.2.0 sign the product checksums as `kingres-SHA256SUMS` with the note `kingres-SHA256SUMS.note`, next to the sums of the verifier). The signed release of the verifier (the binaries for linux-amd64, linux-arm64, darwin-arm64 and windows-amd64, `RELEASE`, `SHA256SUMS` and `SHA256SUMS.note`, signed with the key `kingres-verify-release`) is attached to the release of `kingres-0.1.0-pg18`. How to check the files is on [[Installing and Packaging]] and [[The Verifier]].

## State of the two branches

`kingres-18` is on upstream `REL_18_7` and is the default branch. `kingres-19` is on `REL_19_0` (PostgreSQL 19.0, released upstream on 2026-11-16 and merged into `kingres-19` on 2026-11-22 without a conflict); it is no longer a pre-release branch. The core patches are the same on both. The control plane's integration suite and the packaging checks run against both majors. The numbers of a run belong in the record of checks of that run, not on this page; see [[Limitations and Known Issues]] for what is known to be open.

## History rewrite

Both branches were rewritten once on 2026-11-16 by decision of the project owner (see [[Branching and Synchronisation]]). It is not a precedent, and nothing is rewritten after the first release is tagged.

## Not decided

Support periods per major (PostgreSQL 18 is supported upstream until 2030-11-14, but KingresDB's own policy is open), the numbering relative to PostgreSQL's, and the upgrade of a cluster between majors.

## Sources

- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md)
- [kingres/packaging/release/release.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/release/release.sh)
- [kingres/docs/dev/upstream-sync.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/upstream-sync.md)
- [kingres/CHANGELOG.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/CHANGELOG.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [kingres/packaging/build/build.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/build/build.sh)
- [kingres/packaging/build/versions.env](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/build/versions.env)
- [kingres/verifier/scripts/release.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/verifier/scripts/release.sh)
- [kingres/verifier/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/verifier/README.md)
- [kingres/docs/adr/0023-one-extension-source-for-several-majors.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)
