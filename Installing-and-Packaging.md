# Installing and Packaging

No release exists yet. This page describes the artifacts that the packaging directory builds today, from a branch of the repository, and the first run of a node. All checks of the packaging run on developer machines; there is no CI workflow.

## What the package contains

- The server of the built major (PostgreSQL 18.7 or 19rc2), its client programs (with a `kingres-` prefix, for example `kingres-psql`), all contrib modules, and the five KingresDB extensions: `kingres_columnar`, `kingres_ledger`, `kingres_shard`, `kingres_sketch` and `kingres_timepart`.
- `kingresd`, one static Go binary with the web panel embedded, and `kingres-watchdog`, the lease watchdog next to it.
- `kingres-verify`, the standalone ledger verifier ([[The Verifier]]).
- The systemd unit `kingres.service` and a default configuration (package only).

`kingresd` preloads `kingres_shard` and `kingres_ledger`, but not `kingres_columnar`. Without the preload `CREATE EXTENSION kingres_columnar` works and a columnar table can be read; creating one, writing, and converting a partition to columnar storage are refused with a message that names `shared_preload_libraries`. See [[Analytics Extensions]].

## One release per PostgreSQL major

There is one package name, `kingres`, and the major is in the version: `kingres_0.1.0+pg18-1_amd64.deb` and `kingres_0.1.0+pg19-1_amd64.deb`. Only one can be installed on a system, and all servers of a cluster run one major. The `preinst` script refuses to install the package of the other major over an installed (or removed but not purged) one, or over a data directory of the other major, before anything is unpacked. Moving a cluster between majors is not designed. The container image tags are `kingres:0.1.0-pg18` and `kingres:0.1.0-pg19`.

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

```
kingres/packaging/docker/build-image.sh --rev kingres-18        # kingres:0.1.0-pg18
docker run -d --name kingres --stop-timeout 120 \
  -p 127.0.0.1:8091:8091 -p 127.0.0.1:5432:5432 \
  -v kingres-data:/var/lib/kingres kingres:0.1.0-pg18
docker exec kingres cat /var/lib/kingres/setup-token
```

Use a volume with one major only. The image is multi-stage, runs as a non-root user and starts `kingresd` as the entry point. No secret is baked in.

### Development cluster

`kingres/packaging/docker/compose.yaml` and `tokens.sh` describe a three-node cluster of one image on one network. See the README for how the three nodes are made one cluster.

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

## Upgrade, remove, purge

- **Upgrade**: `apt install ./kingres_<new>.deb`. Settings you changed are kept; the service restarts, which restarts the database; data in `/var/lib/kingres` is untouched. Update the extensions yourself ([[Upgrades]]). On a rolling upgrade of a cluster with standbys, upgrade the standbys first (a primary that begins to write columnar WAL under a new preload list would otherwise be ahead of a standby that cannot replay it).
- **Remove** (`apt remove kingres`): the service and the database are stopped cleanly, the program files go; data, settings and the `kingres` user stay.
- **Purge** (`apt purge kingres`): also deletes `/var/lib/kingres` (every database of this node, the certificates, the audit log), `/etc/kingres`, the user and the group. Take a backup first ([[Backup Restore and PITR]]).
- The package of the other major is refused by `preinst`; the way to the other major is a purge (after a logical backup) or another machine.
- A change of the preload list: an old instance keeps `shared_preload_libraries = kingres_shard,kingres_ledger` after an upgrade until `kingresd` is changed to bring it up to date; this change was listed as still to be made when the packaging README was written. Check `SHOW shared_preload_libraries` before relying on columnar writes ([[Analytics Extensions]]).

## The service and its restart modes

`kingres.service` runs as `kingres:kingres` (never root) with a hardened sandbox. The database is an independent process:

| What | Command | Effect |
|---|---|---|
| Restart only the manager | `systemctl kill --kill-whom=main --signal=SIGTERM kingres` | `kingresd` restarts and adopts the running instance; connections stay open |
| Restart everything | `systemctl restart kingres` | the database is shut down fast, then everything starts again |
| Stop everything | `systemctl stop kingres` | the database is shut down |

A package upgrade restarts everything. After an upgrade, update the extensions of existing databases yourself with `ALTER EXTENSION ... UPDATE`; nothing does it for you ([[Upgrades]]). For monitoring and runbooks see [[Operations]].

## Not included yet

No Patroni, no etcd and no metrics store (by decision); no `kingres-cli`; no RPM, arm64 or Windows; no package signing or apt repository; no image publishing; no SBOM; no `-dbgsym` or `kingres-dev` package; no major-version upgrade path and no rollback; no automated backup and no point-in-time-recovery configuration. The README of the packaging lists the rest. Its text that the compose test does not exercise failover is older than the failover code; see [[High Availability]].

## Sources

- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/packaging/build/build.sh](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/build/build.sh)
- [kingres/packaging/deb/build-deb.sh](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/deb/build-deb.sh)
- [kingres/packaging/deb/kingresd.json](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/deb/kingresd.json)
- [kingres/packaging/deb/kingresd.env](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/deb/kingresd.env)
- [kingres/packaging/deb/kingres.service](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/deb/kingres.service)
- [kingres/packaging/docker/build-image.sh](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/docker/build-image.sh)
- [kingres/packaging/docker/compose.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/docker/compose.yaml)
- [kingres/packaging/deb/postinst](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/deb/postinst)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
