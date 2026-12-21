# Installing and Packaging

The current release is 0.5.6 (2026-12-21), which supersedes 0.5.5, 0.5.4, 0.5.3, 0.5.2, 0.5.1, 0.5.0, 0.4.1, 0.4.0, 0.3.1, 0.3.0, 0.2.3, 0.2.2, 0.2.1, 0.2.0, the first release, 0.1.0, and its patch release 0.1.1 (see "Download a release" below). This page describes the artifacts of a release, which the packaging directory builds from a branch of the repository, and the first run of a node. There are three kinds of artifact: a Debian package (`.deb`; since 0.4.0 also one for Debian 12 and one for Debian 13) and a container image, for amd64 on Ubuntu 24.04, and, since 0.2.0, RPM packages per major and system (RHEL 9 and 10 families, Fedora 44 and 45; amd64), `kingres-pg18` and `kingres-pg19`, tested on AlmaLinux 9 and 10 and Fedora 44 and 45. All checks of the packaging run on developer machines; there is no CI workflow. The same text in full is the install guide, [install.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/install.md). **0.1.0 and 0.1.1 have no RPM.**

## What the package contains

- The server of the built major (PostgreSQL 18.7 or 19.0), its client programs (with a `kingres-` prefix, for example `kingres-psql`), all contrib modules, and the five KingresDB extensions: `kingres_columnar`, `kingres_ledger`, `kingres_shard`, `kingres_sketch` and `kingres_timepart`.
- `kingresd`, one static Go binary with the web panel embedded, and `kingres-watchdog`, the lease watchdog next to it.
- `kingres-verify`, the standalone ledger verifier ([[The Verifier]]).
- Since 0.2.0 (0.1.0 and 0.1.1 have none): the two bundled third-party extensions pgvector (`vector`) and pgaudit, in `/opt/kingres/extensions/<project>/` with links where PostgreSQL looks, in the Debian package, the image and the RPM packages. Since 0.2.1 pg_cron 1.6.8 is bundled too (off until it is switched on; it is not part of 0.2.0; [[Extensions]]).
- Since 0.3.0: the package, the RPMs and the image are built with GSSAPI, LDAP and PAM (the Debian package depends on `libldap2`, `libgssapi-krb5-2` and `libpam0g`, the RPMs on `libldap`, `libgssapi_krb5` and `libpam`; they ship `/etc/pam.d/kingres`, which denies everything until you replace it); the Debian package and the RPMs also ship the upgrade helper `kingres-upgrade-helper` with its socket and service units (the image does not); the Helm chart and the operator for Kubernetes are in the repository ([[Kubernetes]]).
- The systemd unit `kingres.service` and a default configuration (package only).

`kingresd` writes `shared_preload_libraries = 'kingres_shard,kingres_ledger,kingres_columnar,pg_stat_statements'` for every instance it manages. A library whose file the installation does not have is left out (`kingres_columnar` and `pg_stat_statements` are the optional ones). The parameter is managed: the settings API refuses a change of it (`config_parameter_managed`). The list takes effect at a restart of the instance; an instance made by an earlier package gets the new list when `kingresd` starts and runs without the library until it is restarted. Until then `CREATE EXTENSION kingres_columnar` works and a columnar table can be read, but creating one, writing, and converting a partition to columnar storage are refused with a message that names `shared_preload_libraries`, and the control plane refuses a conversion until every instance of every server has loaded the library. See [[Analytics Extensions]].

## One release per PostgreSQL major

There is one package name, `kingres`, and the major is in the version: `kingres_0.1.0+pg18-1_amd64.deb` and `kingres_0.1.0+pg19-1_amd64.deb`. Only one can be installed on a system, and all servers of a cluster run one major. The `preinst` script refuses to install the package of the other major over an installed (or removed but not purged) one, or over a data directory of the other major, before anything is unpacked. There is no procedure to move a cluster between majors. The container image tags are `kingres:0.1.0-pg18` and `kingres:0.1.0-pg19`.

## Download a release

**The current release is 0.5.6** (2026-12-21). It supersedes 0.5.5, 0.5.4, 0.5.3, 0.5.2, 0.5.1, 0.5.0, 0.4.1, 0.4.0, 0.3.1, 0.3.0, 0.2.3, 0.2.2, 0.2.1, 0.2.0, 0.1.1 and 0.1.0; the release pages of the older ones say "Superseded". 0.1.0 has a known wrong answer of the pushdown of some outer joins, 0.2.0 has the faults that 0.2.1 fixes, 0.2.1 has the slow failover of a vanished server that 0.2.2 fixes, and 0.2.2 cannot add a server to a cluster that has had a failover (`KS001`), which 0.2.3 fixes; 0.3.0 contains all of those fixes and adds the upgrade of a cluster from the console, Warm-up, Kubernetes and GSSAPI, LDAP and PAM, 0.3.1 (the first patch release of the 0.3 line) added the stored LDAP bind password and the setting for write skew across shard groups, 0.4.0 added backup and restore, clone and snapshot, live transfer, atomic visibility, the credential store, the upgrade of a Kubernetes cluster by the operator and Debian 12 and 13 packages, 0.4.1 (the first patch release of the 0.4 line) fixed the issues 68 to 72 and the defects found in 0.4.0, and 0.5.0 finishes the optional packages (PL/Python, PL/Perl, JIT, the development kit and the change data capture runner), adds the incoming live transfer and change data capture, restarts a crashed primary and fixes the issues 73 to 82, and 0.5.1 (the first patch release of the 0.5 line) fixes the issues 83 to 91 and the defects of two walkthroughs of the console, and 0.5.2 (the second patch release of the 0.5 line) adds the MCP server for AI agents and a stricter REST server and command line, with a Breaking list to read before the upgrade ([[Release Notes]], [[MCP Server]]), and 0.5.3 (the third patch release of the 0.5 line, with no Breaking list) finishes the console review of pull request 94 and repairs change data capture for the Debezium sources, and 0.5.4 (the fourth patch release of the 0.5 line, with a short Breaking list) brings Go 1.27.5, the fixes of two more reviews of the whole system, and help beside every page of the console, and 0.5.5 (the fifth patch release of the 0.5 line, with no Breaking list) fixes the console and control-plane faults found with the screenshots of 0.5.4 and the SSL "unexpected eof" lines in the logs, and 0.5.6 (the sixth patch release of the 0.5 line, with no Breaking list) fixes the issues 101 to 114 and 116 (the rebalance of several sharded databases, a bucket move on PostgreSQL 18, a statement that waits for a server that cannot be reached, change data capture from PostgreSQL 15 and 16, the ledger of a restored database, backup before the archive restart, the survivor of a two-server cluster). Install 0.5.6.

| Major | Release | Files |
|---|---|---|
| PostgreSQL 18 | [kingres-0.5.6-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.5.6-pg18) (tag `kingres-0.5.6-pg18`) | `kingres_0.5.6+pg18-1_amd64.deb` (Ubuntu 24.04), `kingres_0.5.6+pg18-1+deb12_amd64.deb` (Debian 12), `kingres_0.5.6+pg18-1+deb13_amd64.deb` (Debian 13), four RPMs `kingres-pg18-0.5.6-1.el9.x86_64.rpm`, `.el10`, `.fc44` and `.fc45`, the optional packages (`kingres-plpython`, `kingres-plperl`, `kingres-jit`, `kingres-dev` and `kingres-cdc` for each Debian system, `kingres-pg18-plpython`, `-plperl`, `-jit`, `-devel` and `-cdc` for each RPM target), the image archives of the plain, `-full` and `-cdc` images (`kingres-0.5.6-pg18-image.tar.gz`, `-image-full.tar.gz`, `-image-cdc.tar.gz`), the signed checksums in parts (`kingres-SHA256SUMS-pg18-deb`, `-pg18-rpm`, `-pg18-image`, `-manifest`, each with its `.note`), a legacy `kingres-SHA256SUMS` with its note, `kingres-upgrade-0.5.6.json`, `kingres-image-digests` with its note and `IMAGE-DIGESTS.md`, `openapi-0.5.6.yaml` |
| PostgreSQL 19 | [kingres-0.5.6-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.5.6-pg19) (tag `kingres-0.5.6-pg19`) | the same files with `pg19` in place of `pg18` (`kingres_0.5.6+pg19-1_amd64.deb`, `kingres-pg19-0.5.6-1.el9.x86_64.rpm`, `kingres-SHA256SUMS-pg19-deb`, `-pg19-rpm`, `-pg19-image`, and so on) |

`openapi-0.5.6.yaml` is the REST contract of the tag (0.61.0); it is attached for reading and is not part of the signed checksums. **From 0.5.0 the signed checksums are in several parts** (a signed note holds at most 32 lines): find the part that lists your file (every file is in exactly one part), and check it with its own note, as in the commands below with `kingres-SHA256SUMS-pg18-deb` and `kingres-SHA256SUMS-pg18-deb.note` in place of the single file; the loop that checks every part is in the README of the verifier. The legacy `kingres-SHA256SUMS` on the page lists the manifest and the main packages of that major only, for the console upgrade of a 0.4.x server. The sums of 0.2.0 name the files of both majors by their plain names, without a folder, and are **signed** with the release key. Download the files of your major and the two sums files into one empty directory and check them:

```
sha256sum -c --ignore-missing kingres-SHA256SUMS-pg18-deb
kingres-verify release verify --sums kingres-SHA256SUMS-pg18-deb --note kingres-SHA256SUMS-pg18-deb.note \
    --key kingres-verify-release+dc5771ec+AW28IvL0KLUPGpksjDjO9JpNUPiUkg9oJmwQ8Z2Ik5mt \
    --binary kingres_0.5.6+pg18-1_amd64.deb
```

Every line that is checked must read `OK`, and the second command must print `VERIFIED`. Take the key from the documentation ([[The Verifier]]), not from the download place, and use a `kingres-verify` built from this tag: the verifier of 0.1.0 refuses file names with a `+` and files over 256 MiB. The packages and images themselves are not signed, and there is no apt or dnf repository.

Install on the system you have:

```
sudo apt install ./kingres_0.5.6+pg18-1_amd64.deb                  # Ubuntu 24.04 (Debian: the +deb12 or +deb13 file)
sudo dnf install ./kingres-pg18-0.5.6-1.el9.x86_64.rpm             # or .el10, .fc44, .fc45 (the file of your system)
docker pull kingres/kingres:0.5.6-pg18                              # Docker Hub; or: docker load -i kingres-0.5.6-pg18-image.tar.gz
```

**What is new in the files of 0.5.0.** Optional packages (none is installed by default and each needs the main package of exactly the same version): `kingres-plpython`, `kingres-plperl`, `kingres-jit` and `kingres-dev` (RPM: `kingres-pg<N>-plpython`, `-plperl`, `-jit`, `-devel`), and `kingres-cdc` (RPM: `kingres-pg<N>-cdc`) for change data capture; install a version as a set, for example `sudo apt install ./kingres_0.5.1+pg18-1_amd64.deb ./kingres-plpython_*.deb` or `sudo dnf install ./*.rpm`. The optional packages never restart the service; the **RPM main package restarts the service once** after an upgrade. The images are the plain image (no optional package), `-full` (PL/Python, PL/Perl, JIT and Perl) and `-cdc` (the plain image plus `kingres-cdc`); `kingres-dev` is in neither. **JIT is off by default**; install `kingres-jit` and switch it on to use it. The MariaDB JDBC driver in `kingres-cdc` (MariaDB Connector/J) is LGPL-2.1-or-later, shipped as an unmodified, replaceable jar with its licence text in the package; the MySQL, Oracle and Db2 drivers are supplied by the administrator ([[Change Data Capture]]). Details on [[Optional Packages and Images]].

**What is new in the files of 0.4.0.** One Debian package per Debian release: the `.deb` of earlier releases was built for Ubuntu 24.04 and needs `libicu74`, so on Debian it did not install (`Depends: libicu74 ... is not installable`); the `+deb12` and `+deb13` files are built in a container of their own release against the libraries of that release, with the same layout under `/opt/kingres`, the same service and the same maintainer scripts. A Debian host installs 0.4.0 as a new package (there is no upgrade from an earlier `.deb` on Debian). The signed manifest `kingres-upgrade-0.4.0.json` does not list the Debian files, so the console upgrade of a Debian node starts with the release after 0.4.0. **The signed manifest of 0.4.1 does not list the Debian files either**, so a Debian node takes the `+deb12` or `+deb13` file of 0.4.1 by hand, one server at a time (`apt install ./kingres_0.4.1+pg18-1+deb12_amd64.deb`, over the 0.4.0 package of the same Debian release; [[Upgrades]]).

**Registries and digests.** Docker Hub: `kingres/kingres:0.5.6-pg18` and `0.5.6-pg19` (and the variants `-full` and `-cdc` of each) with `latest-pg18` and `latest-pg19` (and their variants), and the operator image `kingres/operator:0.5.6` (amd64 and arm64, no `latest`). GitHub Packages (`ghcr.io/kingresdb`): the same images (copied by manifest, so the digests are identical), `ghcr.io/kingresdb/operator:0.5.6` and the Helm charts as OCI artifacts (`oci://ghcr.io/kingresdb/charts/kingres-cluster` and `oci://ghcr.io/kingresdb/charts/kingres-operator`, version 0.5.6). The signed file `kingres-image-digests` (with its note) and the table `IMAGE-DIGESTS.md` on the release page give the registry digest of every image; check the file with `kingres-verify` as for the checksums, then compare the digest of the image you pulled (for example `docker buildx imagetools inspect kingres/kingres:0.4.0-pg18`). The operator upgrade of a cluster needs that digest ([[Kubernetes]]).

**Libraries.** The package, the RPMs and the image are built with GSSAPI, LDAP and PAM, and 0.3.1 and later add the preload library `kingres_ldap_password` (it gives the stored LDAP bind password to the server at login; see [[Credential Store]]).

**The release 0.4.0 (2026-12-12, superseded by 0.4.1).** [kingres-0.4.0-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.4.0-pg18) and [kingres-0.4.0-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.4.0-pg19): the files are named as above with 0.4.0 (three `.deb` per major, `kingres-upgrade-0.4.0.json`, `openapi-0.4.0.yaml`, contract 0.53.0). Its image tags stay on Docker Hub (`kingres/kingres:0.4.0-pg18`, `0.4.0-pg19`). The step from 0.4.0 to 0.4.1 is in [[Upgrades]].

**The release 0.3.1 (2026-12-07, superseded by 0.4.0).** [kingres-0.3.1-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.3.1-pg18) and [kingres-0.3.1-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.3.1-pg19): the files are named as above with 0.3.1, one Ubuntu 24.04 `.deb` per major, and `openapi-0.3.1.yaml` (0.42.0).

**The release 0.3.0 (2026-12-05, superseded by 0.3.1).** [kingres-0.3.0-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.3.0-pg18) and [kingres-0.3.0-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.3.0-pg19). Its image tags stay on Docker Hub (`kingres/kingres:0.3.0-pg18`, `0.3.0-pg19`). The stored LDAP bind password is not in it, and the step from 0.3.0 to 0.3.1 is by hand ([[Upgrades]]).

**The release 0.2.3 (2026-12-04, superseded by 0.3.0 and 0.3.1).** [kingres-0.2.3-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.3-pg18) (commit `349694a0dfc7d4920bdc41a20ef0f01b1e425793`) and [kingres-0.2.3-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.3-pg19) (commit `e3ad499e98cab2b0e61e7a1be0dfdfb1ceecb0f4`), with the same kinds of file as 0.3.0 (`kingres_0.2.3+pg<N>-1_amd64.deb`, `kingres-pg<N>-0.2.3-1.<dist>.x86_64.rpm`, `kingres-0.2.3-pg<N>-image.tar.gz`, signed `kingres-SHA256SUMS`); its images are `kingres/kingres:0.2.3-pg18` and `0.2.3-pg19`.

**The release 0.2.2 (2026-12-02, superseded by 0.2.3, 0.3.0 and 0.3.1).** [kingres-0.2.2-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.2-pg18) (commit `4c7f8dc9c82ad450038ebfd31a5c6ef6f1e68e78`) and [kingres-0.2.2-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.2-pg19) (commit `10ff44579a89a0bc01bd6137bac3db4761f3c2c1`), with the same kinds of file as 0.3.0 (`kingres_0.2.2+pg<N>-1_amd64.deb`, `kingres-pg<N>-0.2.2-1.<dist>.x86_64.rpm`, `kingres-0.2.2-pg<N>-image.tar.gz`, signed `kingres-SHA256SUMS`); its images are `kingres/kingres:0.2.2-pg18` and `0.2.2-pg19`.

**The release 0.2.1 (2026-12-02, superseded by 0.2.2, 0.2.3, 0.3.0 and 0.3.1).** [kingres-0.2.1-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.1-pg18) (commit `f709a17d5a8279f931bf15e6087dea213fc20658`) and [kingres-0.2.1-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.1-pg19) (commit `7139e0939fc09eef6406a5dcea09a483841f6a07`), with the same kinds of file as 0.3.0 (`kingres_0.2.1+pg<N>-1_amd64.deb`, `kingres-pg<N>-0.2.1-1.<dist>.x86_64.rpm`, `kingres-0.2.1-pg<N>-image.tar.gz`, signed `kingres-SHA256SUMS`); its images are `kingres/kingres:0.2.1-pg18` and `0.2.1-pg19`.

**The release 0.2.0 (2026-11-30, superseded by 0.2.1, 0.2.2, 0.2.3, 0.3.0 and 0.3.1).** [kingres-0.2.0-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.0-pg18) (commit `3e5c5da47deb2ebd98323f23939ec615f1b3093d`) and [kingres-0.2.0-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.0-pg19) (commit `fd07b560bfac3b7b608d2c5ed55bcee5bb314c0f`), with the same kinds of file as 0.2.2 (`kingres_0.2.0+pg<N>-1_amd64.deb`, `kingres-pg<N>-0.2.0-1.<dist>.x86_64.rpm`, `kingres-0.2.0-pg<N>-image.tar.gz`, signed `kingres-SHA256SUMS`); its images are `kingres/kingres:0.2.0-pg18` and `0.2.0-pg19`.

**The release 0.1.1 (2026-11-28, superseded by 0.2.0, 0.2.1, 0.2.2, 0.2.3, 0.3.0 and 0.3.1).** [kingres-0.1.1-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.1-pg18) and [kingres-0.1.1-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.1-pg19), with `kingres-SHA256SUMS` (signed) and no RPM; its images are `kingres/kingres:0.1.1-pg18` and `0.1.1-pg19` (commits `b70e7d0c90` and `c796d5f43f`).

**The release 0.1.0 (superseded by 0.1.1, 0.2.0, 0.2.1, 0.2.2, 0.2.3, 0.3.0 and 0.3.1).** Each major has its own release on GitHub, made on 2026-11-28:

| Major | Release | Files |
|---|---|---|
| PostgreSQL 18 | [kingres-0.1.0-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.0-pg18) (tag `kingres-0.1.0-pg18` on `kingres-18`) | `kingres_0.1.0+pg18-1_amd64.deb`, the image `kingres:0.1.0-pg18` as a `docker save` archive, `SHA256SUMS`, the release notes, and the signed release of the verifier |
| PostgreSQL 19 | [kingres-0.1.0-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.0-pg19) (tag `kingres-0.1.0-pg19` on `kingres-19`) | `kingres_0.1.0+pg19-1_amd64.deb`, the image `kingres:0.1.0-pg19` as a `docker save` archive, `SHA256SUMS`, the release notes |

Download the files of one release into an empty directory, put the package and the image archive into a folder `pg18/` (or `pg19/`) next to `SHA256SUMS` (it lists the files of both majors with that folder; GitHub shows them without folders), and check them before you install anything:

```
sha256sum -c --ignore-missing SHA256SUMS
```

Every line must read `OK` (`--ignore-missing` skips the files of the other major). Load the image with `docker load -i <archive>`. The packages and images are not signed and there is no apt repository; the `SHA256SUMS` of 0.1.0 is not signed either (0.1.1 and later releases sign it). Since 0.1.1 the checksums are signed: `kingres-SHA256SUMS` (the plain names of the files of both majors) and the signed note `kingres-SHA256SUMS.note`, checked with `kingres-verify release verify --sums kingres-SHA256SUMS --note kingres-SHA256SUMS.note --key <release key> --binary <file>`; the packages and images themselves stay unsigned. `SHA256SUMS` protects against a damaged download, not against a release page that someone else controls. The signed files are those of the verifier, which is attached to the release of `kingres-0.1.0-pg18` as the binaries, `RELEASE`, `kingres-verify-SHA256SUMS` and `kingres-verify-SHA256SUMS.note`; check them as [[The Verifier]] describes, with `kingres-verify release verify` and the public release key.

Since 0.1.1 the files are checked the same way for the product: the sums of the packages and images are named `kingres-SHA256SUMS`, list the files without a folder (so `sha256sum -c --ignore-missing kingres-SHA256SUMS` works in the download directory), and come with `kingres-SHA256SUMS.note`, a note signed with the release key; `kingres-verify release verify --sums kingres-SHA256SUMS --note kingres-SHA256SUMS.note --key <key> --binary <file>` must print `VERIFIED`. `scripts/release.sh` now writes the verifier's sums under the names `kingres-verify-SHA256SUMS` and `kingres-verify-SHA256SUMS.note` itself.

## Build the artifacts

Requirements: an unprivileged Linux user (Ubuntu 24.04), the packages of `kingres/dev/setup-ubuntu.sh` plus `libsystemd-dev libxml2-dev liburing-dev libnuma-dev uuid-dev dpkg-dev file`, and the pinned Go and Node.js versions:

```
kingres/packaging/build/toolchain.sh ~/toolchain
export PATH=~/toolchain/go/bin:~/toolchain/node/bin:$PATH
```

The release recipe builds from a commit or a product branch, with `git archive`, so uncommitted work is never built:

```
kingres/packaging/build/build.sh --rev kingres-18 --work ~/w18      # or --rev kingres-19
```

It builds the server, the panel (`npm ci`, `npm run build`), `kingresd` and `kingres-verify` (with `CGO_ENABLED=0 go build -trimpath -buildmode=pie`), checks that every `contrib/kingres_*` extension is in the staged tree, and checks the staged tree (no assertions, full RELRO and `BIND_NOW`, static `kingresd`).

### Debian package

```
kingres/packaging/deb/build-deb.sh --work ~/w18 --lint
sudo apt install ./kingres_0.1.0+pg18-1_amd64.deb
```

The product is installed under `/opt/kingres`, the state is under `/var/lib/kingres`, the configuration under `/etc/kingres` (`kingresd.json`, and `kingresd.env`, readable by root only, for secrets).

### Container image

**On Docker Hub** (https://hub.docker.com/r/kingres/kingres)**.** The images of the releases are public as `kingres/kingres:0.1.0-pg18`, `0.1.0-pg19`, `0.1.1-pg18`, `0.1.1-pg19`, `0.2.0-pg18`, `0.2.0-pg19`, `0.2.1-pg18`, `0.2.1-pg19`, `0.2.2-pg18`, `0.2.2-pg19`, `0.2.3-pg18`, `0.2.3-pg19`, `0.3.0-pg18`, `0.3.0-pg19`, `0.3.1-pg18`, `0.3.1-pg19`, `0.4.0-pg18`, `0.4.0-pg19`, `0.4.1-pg18`, `0.4.1-pg19`, `0.5.0-pg18`, `0.5.0-pg19`, `0.5.1-pg18`, `0.5.1-pg19`, `0.5.2-pg18`, `0.5.2-pg19`, `0.5.3-pg18`, `0.5.3-pg19`, `0.5.4-pg18`, `0.5.4-pg19`, `0.5.5-pg18`, `0.5.5-pg19`, `0.5.6-pg18`, `0.5.6-pg19`, and `latest-pg18` and `latest-pg19` (both point to 0.5.6). From 0.5.0 each major also has the variants `0.5.0-pg18-full` and `0.5.0-pg18-cdc` (and `-pg19-full`, `-pg19-cdc`) with `latest-pg18-full`, `latest-pg18-cdc` and so on. There is no tag without the major. **Use 0.5.6:** 0.1.0 has a known wrong answer of the pushdown of some outer joins, 0.2.0 has the faults that 0.2.1 fixes, and 0.2.1 fails over a vanished server slowly, which 0.2.2 fixes, and 0.2.2 cannot add a server after a failover (`KS001`), which 0.2.3 fixes; 0.5.6 has all of those fixes ([[Release Notes]]). Every release pushes its images there too. Pull and run (Linux shell; the Windows form is below):

```
docker pull kingres/kingres:0.5.6-pg18
docker run -d --name kingres --stop-timeout 120 \
  -p 127.0.0.1:8091:8091 -p 127.0.0.1:5432:5432 \
  -v kingres-data:/var/lib/kingres kingres/kingres:0.5.6-pg18
docker exec kingres cat /var/lib/kingres/setup-token
```

Each pushed image is the image of the release archive (the same holds for 0.4.1 and the tags `kingres-0.4.1-pg18` and `kingres-0.4.1-pg19`, and for 0.4.0 and its tags), and its label `org.opencontainers.image.revision` is the commit of the tag: `docker inspect --format '{{index .Config.Labels "org.opencontainers.image.revision"}}' kingres/kingres:0.3.1-pg18` gives the commit of the tag `kingres-0.3.1-pg18` (`fc5cd029e18536f789eec893f7b37a3fb190823a`; and `kingres/kingres:0.3.1-pg19` that of `kingres-0.3.1-pg19`, `e10a803b8c65bd0e438a4979110c8e33ef13e709`), and the same holds for 0.3.0 and its tags; for 0.2.3 it gives `349694a0dfc7d4920bdc41a20ef0f01b1e425793` (pg19: `e3ad499e98cab2b0e61e7a1be0dfdfb1ceecb0f4`); for 0.2.2 it gives `4c7f8dc9c82ad450038ebfd31a5c6ef6f1e68e78` (pg19: `10ff44579a89a0bc01bd6137bac3db4761f3c2c1`); for 0.2.1 it gives `f709a17d5a8279f931bf15e6087dea213fc20658` (pg19: `7139e0939fc09eef6406a5dcea09a483841f6a07`); for 0.2.0 it gives `3e5c5da47deb2ebd98323f23939ec615f1b3093d` (pg19: `fd07b560bfac3b7b608d2c5ed55bcee5bb314c0f`); for 0.1.1 it gives `b70e7d0c90ac8bb31585ac248a848b55a93ae4f2` (pg19: `c796d5f43f1b6151e97fbcd4223fda8e7ef96b4f`). That shows the source, not a signature; the images are not signed, and the bytes are checked with the archive on the release page and the signed `kingres-SHA256SUMS`. The archive and `docker load` remain the offline way. The commands below build or load a local image `kingres:<version>-pgNN`.

**The operator image and GitHub Packages (since 0.3.1).** From 0.3.1 every release also publishes the image of the Kubernetes operator to Docker Hub as `kingres/operator:<version>` (`kingres/operator:0.4.1`, multi-architecture, amd64 and arm64; there is no `latest` tag; the image of 0.3.0, `kingres/operator:0.3.0`, was published afterwards by hand from its tag). The same images are on GitHub Packages: `ghcr.io/kingresdb/kingres` with the same tags (`0.4.1-pg18`, `0.4.1-pg19`, `latest-pg18`, `latest-pg19`), copied by manifest so that the digests are identical to Docker Hub, `ghcr.io/kingresdb/operator:0.4.1`, and the Helm charts as OCI artifacts, `oci://ghcr.io/kingresdb/charts/kingres-cluster` and `oci://ghcr.io/kingresdb/charts/kingres-operator`, version 0.4.1 (see [[Kubernetes]]). The Debian packages and the RPMs stay on the release pages only.

```
kingres/packaging/docker/build-image.sh --rev kingres-18        # kingres:0.1.0-pg18
docker run -d --name kingres --stop-timeout 120 \
  -p 127.0.0.1:8091:8091 -p 127.0.0.1:5432:5432 \
  -v kingres-data:/var/lib/kingres kingres:0.1.0-pg18
docker exec kingres cat /var/lib/kingres/setup-token
```

Since 0.2.1 the image build compiles with every CPU of the machine, and `KINGRES_IMAGE_JOBS=8 kingres/packaging/docker/build-image.sh --rev kingres-18` holds it to 8 jobs (the build argument `JOBS` of the Dockerfile, like `KINGRES_RPM_JOBS` for the RPM build); the build of the bundled extensions in the same step does not take the value yet and still uses every CPU.

Since 0.2.1, `build-image.sh` and `build-rpm.sh` first fetch the source archives of the bundled extensions into a cache on the host (`KINGRES_EXT_CACHE`, default `~/.cache/kingres/ext-sources`; `KINGRES_EXT_FETCH_OFFLINE=1` or `--offline` of `fetch-sources.sh` uses the cache only; `KINGRES_EXT_FETCH=0` gives the old behaviour, a download inside the build, and a release refuses it). The Docker build gets the checked archives through the build context and downloads none, so a dropped connection during the build can no longer fail it for that reason. Each archive is checked again inside the build. See [[Building from Source]].

**On Windows** (Docker Desktop) the commands differ in three ways:

- In **Git Bash** the path in `docker exec kingres cat /var/lib/kingres/setup-token` is rewritten into a Windows path and the command fails with `cat: 'C:/Users/.../Git/var/lib/kingres/setup-token': No such file or directory`. Use `MSYS_NO_PATHCONV=1 docker exec kingres cat /var/lib/kingres/setup-token` or `docker exec kingres cat //var/lib/kingres/setup-token`. PowerShell and CMD need no change.
- In PowerShell or CMD, load the image with `docker load -i kingres-0.5.6-pg18-image.tar.gz`; no `gunzip` is needed.
- The backslash line continuation is bash only. In PowerShell put `docker run` on one line, or end each line with a backtick; keep the ports on `127.0.0.1`:

```
docker run -d --name kingres --stop-timeout 120 `
  -p 127.0.0.1:8091:8091 -p 127.0.0.1:5432:5432 `
  -v kingres-data:/var/lib/kingres kingres/kingres:0.5.6-pg18
```

Use a volume with one major only. The image is multi-stage, runs as a non-root user and starts `kingresd` as the entry point. No secret is baked in. It has no config file; its settings are environment variables. It runs as the non-root user `kingres` (uid and gid 10001). A plain `docker run` does not make the root file system read-only or drop capabilities; the compose file does, and the compose tests run it that way. To run it so with `docker run`, add `--read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges:true`. Give `docker stop` time to shut the database down (`--stop-timeout 120`).

**Security note: publish the ports on `127.0.0.1` or a private network only.** Inside the container the HTTP port (8091) listens on `0.0.0.0` over plain HTTP and accepts setup from other machines (`KINGRES_LISTEN=0.0.0.0:8091`, `KINGRES_ALLOW_REMOTE_SETUP=true`); only the setup token guards it. The PostgreSQL port (5432) also listens on `0.0.0.0` inside the container (`KINGRES_PG_LISTEN=0.0.0.0`). `docker run -p 8091:8091` on a network that is not trusted sends the setup token and the first administrator password in clear text. Publish both ports on `127.0.0.1` as above, or put TLS in front (`KINGRES_TLS_CERT_FILE`, `KINGRES_TLS_KEY_FILE`). By default the database accepts no network login: add rules on the network access page before other containers connect.

### Development cluster

`kingres/packaging/docker/compose.yaml` and `tokens.sh` describe a three-node cluster of one image on one network. See the README for how the three nodes are made one cluster. Since 0.5.6 the compose example sets `KINGRES_PEER_ADDRESS_REFRESH=5s` on every node, so that a server that comes back with another address is admitted again by the managed access rules (issue 113); a compose cluster of your own whose servers can come back at another address needs the same setting (the default of `kingresd` outside Kubernetes stays off).

## First run

The service starts at the end of the installation. The node is uninitialized and the panel listens on `127.0.0.1:8091` only.

```
sudo cat /var/lib/kingres/setup-token
```

Open `http://127.0.0.1:8091/` on the server (from elsewhere, `ssh -L 8091:127.0.0.1:8091 server`), enter the token, choose "create cluster" and give a cluster name and an administrator account. `kingresd` creates the instance, the administrator role, the cluster certificate authority and the system database, and starts the instance. The same through the API: `POST /api/v1/setup/init-cluster` with the header `X-Setup-Token`, then poll `GET /api/v1/setup/state`. A second server joins with `POST /api/v1/setup/join-cluster`.

To reach the panel from other machines, set `KINGRES_LISTEN` and TLS (`KINGRES_TLS_CERT_FILE`, `KINGRES_TLS_KEY_FILE`) in `/etc/kingres/kingresd.env`; setup from other machines needs `KINGRES_ALLOW_REMOTE_SETUP=true`. See [[Configuration]].

## Connecting

```
kingres-psql -h 127.0.0.1 -p 5432 -U <administrator> postgres
```

Use TCP. Logins from other addresses need access rules, set in the panel's network access page. Logical backup: `kingres-pg_dump -h 127.0.0.1 -U <admin> -Fc shop > shop.dump`. The whole state of a node is `/var/lib/kingres`; a cold copy includes the certificate authority key and the service credentials, so treat it as a secret.

## Installed layout

| Path | Content |
|---|---|
| `/opt/kingres/{bin,lib,share}` | the product: server, clients, `kingresd`, `kingres-verify`, extensions, `share/BUILD-INFO` |
| `/usr/bin/kingres-psql`, `kingres-pg_dump`, `kingres-pg_dumpall`, `kingres-pg_restore`, `kingres-pg_basebackup`, `kingres-pg_isready`, `kingres-pg_config`, `kingresd`, `kingres-verify` | symbolic links into `/opt/kingres/bin`. The server programs (`postgres`, `initdb`, `pg_ctl`) are not on the `PATH` |
| `/usr/lib/systemd/system/kingres.service` | the one service of the node |
| `/etc/kingres/kingresd.json` | settings (conffile): listen address, data directory, `pg-bin-dir`, `socket-dir`, `pg-port`, `pg-listen`, log settings |
| `/etc/kingres/kingresd.env` | environment and secrets such as `KINGRES_METRICS_TOKEN` and the TLS file names (conffile, 0600, root) |
| `/var/lib/kingres` | the node's state, created by `postinst`: `node-state.json`, `setup-token` (only while uninitialized), `audit.jsonl`, `pki/` (the CA key `ca.key` and the certificates), `service-credentials`, `ledger/keys` (signing keys, on the servers that may sign), `instances/1/pgdata` (the database) |
| `/var/lib/kingres/instances/1/pgdata/log/` | PostgreSQL server log, rotated by weekday; the log of `kingresd` is in the journal (`journalctl -u kingres`) |
| `/run/kingres/1` | the Unix socket of the instance |
| `/usr/share/doc/kingres/` | copyright, the AGPL-3.0 text, changelog, dependency lists |

## Ports

| Port | Use | Default |
|---|---|---|
| 8091 | REST API and console (`listen`) | `127.0.0.1` only |
| 8092 | internal server-to-server API with mutual TLS (`internal-listen`), by convention the port above `listen`; needed to join, add or remove servers and for forwarding | off until set |
| 5432 | the PostgreSQL instance (`pg-port`, `pg-listen`) | `127.0.0.1`; in a cluster `pg-listen` must include the address the other servers reach |
| `ledger-publication-listen` | the published ledger, no authentication by design | off |
| `client-listen`, `client-standby-listen` | the client entry point | off |

Between the servers of a cluster open the internal API port and the PostgreSQL port. See [[Configuration]] and [[Cluster Setup]].

Keep every port you choose (the instance, the standby ports, the console, the internal API) outside the kernel's range of source ports (`cat /proc/sys/net/ipv4/ip_local_port_range`, usually 32768-60999), or add it to `net.ipv4.ip_local_reserved_ports`: an outgoing connection can hold a port of that range when the instance binds it, and the instance then starts without that address. The defaults are outside the range. From 0.3.0 `kingresd` logs a warning at start for a port inside the range; see [[Limitations and Known Issues]].

### RPM package (RHEL 9 and 10 families, Fedora; from 0.2.0)

**0.1.0 and 0.1.1 have no RPM.** Since 0.2.0 there is one RPM per PostgreSQL major and per system, for amd64. It is the Debian package in RPM form: the same layout under `/opt/kingres`, the same commands in `/usr/bin` (`kingres-cli` and its man page included), the service `kingres.service`, the settings in `/etc/kingres` and the state in `/var/lib/kingres`. Each file is built in Docker in a container of its own system from a clean snapshot of a commit (the base images are pinned by digest), so take the file whose dist tag is yours (`cat /etc/os-release`); the file of another system is neither built nor tested for yours:

| Your system | File (PostgreSQL 18; `kingres-pg19-...` for 19) |
|---|---|
| RHEL 9, AlmaLinux 9, Rocky Linux 9 | `kingres-pg18-<version>-<revision>.el9.x86_64.rpm` |
| RHEL 10, AlmaLinux 10, Rocky Linux 10 | `kingres-pg18-<version>-<revision>.el10.x86_64.rpm` |
| Fedora 44 | `kingres-pg18-<version>-<revision>.fc44.x86_64.rpm` |
| Fedora 45 | `kingres-pg18-<version>-<revision>.fc45.x86_64.rpm` |

**The builder packages are pinned (since 0.2.1; 0.2.0 does not have it).** `kingres/packaging/rpm/pins/<target>.txt` lists the exact version of every package of the el9, el10, fc44 and fc45 builders. `builder-packages.sh` installs exactly those in one transaction, checks that the installed set equals the list, and fails before any compile when a pinned version has left the mirrors; `build-rpm.sh` refuses a target that has no pin file. Before the pins, the builder packages were the updates of the day the builder layer was made, so a builder rebuilt on another day could give an extension library other bytes. When a pinned AlmaLinux package has left the mirrors the build tries the AlmaLinux vault of the minor release recorded in the pin file; Fedora has no such fallback. See [[Release Process]] for the limits and for when the pins are renewed.

The packages are tested on AlmaLinux 9, AlmaLinux 10.3, Fedora 44 and Fedora 45. Rocky Linux and RHEL themselves were not run (AlmaLinux of the same major is binary compatible); Fedora 43 and earlier, RHEL 8 and CentOS Stream are not built. SELinux was analysed with `sesearch` against the policy of each system and no policy module is needed by that analysis; the service was **not** run with SELinux enforcing (the test kernel has none). A release does not drop a target silently: the release script reads the targets from `packaging/rpm/targets.txt` and refuses a release in which a target of the list is missing on either product branch.

```
sudo dnf install ./kingres-pg18-<version>-<revision>.el9.x86_64.rpm      # or .el10, .fc44, .fc45
```

- **One major per machine.** The package name carries the major and the two conflict, so `dnf` refuses one over the other before it changes anything; the package also refuses a data directory of the other major that stays after a removal.
- **Upgrade**: `sudo dnf install ./kingres-pg18-<new>.rpm`; after an upgrade of the operating system to the next release (for example Fedora 44 to 45), install the file of the new system. A settings file you changed is kept; a changed default is written next to it as `*.rpmnew`. An upgrade restarts a running service but does not start one that was stopped on purpose (the same holds for the Debian package since 0.1.1).
- **Remove**: `sudo dnf remove kingres-pg18` stops the node and removes the programs; data, user and group stay, and a settings file you changed stays as `*.rpmsave`. RPM has no purge: to delete everything, remove `/var/lib/kingres`, `/etc/kingres` and the user by hand, after a backup.
- **Firewall**: the package opens no port; open 8091 (console), 8092 (server-to-server API) and 5432 (database) where other machines must reach them.
- **Checking**: the RPM is listed in the signed `kingres-SHA256SUMS` (see "Download a release"). There is no RPM signature, no source RPM and no dnf repository. For one state of the builder the build is reproducible (`check-reproducible.sh`).

The details are in [kingres/packaging/rpm/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/rpm/README.md) and in the install guide, [install.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/install.md).

## Upgrade, remove, purge

- **Upgrade**: `apt install ./kingres_<new>.deb` (since 0.1.1 an upgrade does not start a service that was stopped on purpose). Settings you changed are kept; the service restarts, which restarts the database; data in `/var/lib/kingres` is untouched. Update the extensions yourself ([[Upgrades]]). On a rolling upgrade of a cluster with standbys, upgrade the standbys first (a primary that begins to write columnar WAL under a new preload list would otherwise be ahead of a standby that cannot replay it).
- **Remove** (`apt remove kingres`): the service and the database are stopped cleanly, the program files go; data, settings and the `kingres` user stay.
- **Purge** (`apt purge kingres`): also deletes `/var/lib/kingres` (every database of this node, the certificates, the audit log), `/etc/kingres`, the user and the group. Take a backup first ([[Backup Restore and PITR]]).
- The package of the other major is refused by `preinst`; the way to the other major is a purge (after a logical backup) or another machine.
- The preload list: after an upgrade, `kingresd` rewrites the managed file of an old instance at its start, but the new list takes effect only at the restart of the instance. Check `SHOW shared_preload_libraries` before relying on columnar writes, and restart standbys of a group before its primary ([[Analytics Extensions]]).

## The service and its restart modes

`kingres.service` runs as `kingres:kingres` (never root) with a hardened sandbox. The database is an independent process:

| What | Command | Effect |
|---|---|---|
| Restart only the manager | `systemctl kill --kill-whom=main --signal=SIGTERM kingres` | `kingresd` restarts and adopts the running instance; connections stay open |
| Restart everything | `systemctl restart kingres` | the database is shut down fast, then everything starts again |
| Stop everything | `systemctl stop kingres` | the database is shut down |

A package upgrade restarts everything. After an upgrade, update the extensions of existing databases yourself with `ALTER EXTENSION ... UPDATE`; nothing does it for you ([[Upgrades]]). For monitoring and runbooks see [[Operations]].

## Not included yet

No Patroni, no etcd and no metrics store (by decision); `kingres-cli` is part of release 0.2.0 (2026-11-30) and later ([[Command Line Client]]), not in 0.1.0 or 0.1.1; no RPM in 0.1.0 and 0.1.1 (RPMs for el9, el10, Fedora 44 and 45 from 0.2.0, see above), no arm64 or Windows; no signature on the packages themselves (RPM signature, SRPM) and no apt or dnf repository; no SBOM; no `-dbgsym` or `kingres-dev` package; no major-version upgrade path and no rollback; no automated backup and no point-in-time-recovery configuration. The compose test does not exercise removing a server, failover, switchover or rebalance (the cluster tests of the control plane do; see [[High Availability]]). The README of the packaging lists the rest.

## Sources

- [kingres/docs/guide/install.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/install.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [kingres/packaging/build/build.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/build/build.sh)
- [kingres/packaging/deb/build-deb.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/deb/build-deb.sh)
- [kingres/packaging/deb/kingresd.json](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/deb/kingresd.json)
- [kingres/packaging/deb/kingresd.env](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/deb/kingresd.env)
- [kingres/packaging/deb/kingres.service](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/deb/kingres.service)
- [kingres/packaging/docker/build-image.sh](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/docker/build-image.sh)
- [kingres/packaging/docker/compose.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/docker/compose.yaml)
- [kingres/packaging/deb/postinst](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/deb/postinst)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md)
