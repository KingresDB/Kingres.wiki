# Optional Packages and Images

Release 0.5.0 (2026-12-15) finishes phase 16 ([ADR 0081](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0081-phase-16-is-finished-in-0-5-0-one-build-five-packages-two-images-and-jit-off-by-default.md)) and adds the change data capture package of phase 25. One build makes a main package and optional packages. None of the optional packages is installed by an upgrade, and none needs a change of the REST contract. This page follows section 16.6 of the [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md) and the guide [install.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/install.md).

## The packages

| Package (Debian and Ubuntu) | RPM name | What it holds |
|---|---|---|
| `kingres` | `kingres-pg<N>` | The server, the extensions, `kingresd`, the console. No interpreter and no LLVM library. |
| `kingres-plpython` | `kingres-pg<N>-plpython` | PL/Python (`plpython3u`). |
| `kingres-plperl` | `kingres-pg<N>-plperl` | PL/Perl (`plperl`, `plperlu`). |
| `kingres-jit` | `kingres-pg<N>-jit` | JIT compilation (LLVM). |
| `kingres-dev` | `kingres-pg<N>-devel` (also provides `kingres-dev`) | Headers, the PGXS kit (`pgxs.mk`, `Makefile.global`), `libpq.so` and the static helper libraries, so that `make USE_PGXS=1 PG_CONFIG=/opt/kingres/bin/pg_config` builds a third-party extension. `/opt/kingres/bin/pg_config` itself is in the main package. |
| `kingres-cdc` | `kingres-pg<N>-cdc` | The runner for change data capture from MySQL, MariaDB, SQL Server, Oracle and Db2, with its own Java 21 runtime and the SQL Server and MariaDB JDBC drivers ([[Change Data Capture]]). |

- The record of `kingres-cdc` names its version as `<version>+pg<major>` (for example `0.5.4+pg18`) since 0.5.4, like the records of PL/Python, PL/Perl and JIT; before, it named the full Debian version. Nothing compares it.
- Since 0.5.3 `kingres-cdc` ships a package record, so the server, the Servers page and `kingres-cli server packages` list it; in the alert `packageSetDiffers` a difference in it is information only, as for JIT.
- Every optional package needs the main package of **exactly the same version** and the same PostgreSQL major. Install a version as a set, for example `apt-get install ./kingres_*.deb ./kingres-plpython_*.deb` or `dnf install ./*.rpm`.
- The optional packages never restart the service. The **RPM main package restarts the service once** after an upgrade (`%posttrans`), and it restarts a service that had failed; it leaves the host's service alone when it is installed into another root.
- The main Debian package refuses to stay beside a `kingres-cdc` of another version.
- The packages are built for the Debian packages (Ubuntu 24.04, Debian 12 and Debian 13) and for the RPM targets; `kingres-dev` carries no path of the source directory.
- **The console upgrade does not install optional packages.** The upgrade manifest of 0.5.0 names the main package of each platform only; install the optional packages on a server after it has reached 0.5.0, never before (see [[Upgrades]]).

## The languages

`plpython3u`, `plperlu` and `plperl` are entries of the extension registry ([[Extensions]]). A language needs its package on **every** server, because a function must exist on every node of the placement and on every standby; a server without it has the blocker `packageMissing` and the install is refused with `KE004` before any SQL. An untrusted language (`plpython3u`, `plperlu`) can be switched on by a `kingres_admin` only, with an acknowledgement and a reason; functions in it run with the rights of the service user, which can read the key of the certificate authority, the ledger signing keys and the credential files of the cluster. The switch is audited (`language.untrusted.enable` and `.disable`). For `plperl` the install revokes `USAGE` from `PUBLIC`; you grant it to the roles that need it. See [[Security Model]].

## JIT is off by default

The managed configuration writes `jit = off`. A cluster that relied on JIT must install `kingres-jit` (or use the `-full` image) and switch it on again with the configuration page or `kingres-cli config set jit on`; a server without the package ignores the setting. The project did not run the forced-JIT test of its own extensions on both majors, so it does not make JIT the default. The build makes no bitcode, so JIT compiles expressions and tuple deforming but does not inline server functions.

## The images

| Image tag | Contents |
|---|---|
| `kingres:<version>-pg<N>` | The main package only: none of the three optional packages. |
| `kingres:<version>-pg<N>-full` | The main package plus `plpython`, `plperl`, `jit` and Perl. |
| `kingres:<version>-pg<N>-cdc` | The plain image plus `kingres-cdc`. |

Neither image carries `kingres-dev`. The tags are on Docker Hub (`kingres/kingres`) and on `ghcr.io/kingresdb` as for every release ([[Installing and Packaging]]). The `-full` and `-cdc` images are not described for Kubernetes: change data capture on Kubernetes is not done ([[Kubernetes]]).

## Checking a file

The checksums of 0.5.0 are signed in several parts, because a signed note holds at most 32 lines. Find the part that lists your file (`kingres-SHA256SUMS-pg18-deb`, `-pg18-rpm`, `-pg18-image`, the same three for `pg19`, and `-manifest`), check it with `sha256sum -c --ignore-missing <part>`, and verify its note with `kingres-verify release verify --sums <part> --note <part>.note --key <release key> --binary <file>`. Every file is in exactly one part. See [[Installing and Packaging]] and [[The Verifier]].

## Sources

- [kingres/docs/adr/0081](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0081-phase-16-is-finished-in-0-5-0-one-build-five-packages-two-images-and-jit-off-by-default.md)
- [kingres/docs/guide/install.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/install.md)
- [kingres/docs/guide/operator-guide.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md)
- [kingres/CHANGELOG.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/CHANGELOG.md)
