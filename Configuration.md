# Configuration

There are three layers of configuration: the settings of `kingresd` (the control plane), the PostgreSQL parameters of the servers (managed from the console since phase 13), and the settings of the extensions (PostgreSQL parameters with a `kingres_shard.` or similar prefix). This page covers the first two and points to the third.

## Settings of `kingresd`

Precedence, lowest to highest: built-in default, the JSON config file (`-config` or `KINGRES_CONFIG`), an environment variable, a command-line flag. The keys of the config file are the flag names. Unknown keys and invalid values stop the server at start. The package's unit reads `/etc/kingres/kingresd.json` and `/etc/kingres/kingresd.env`; the env file is readable by root only, so put secrets there, not in the JSON file.

The package's default file:

```json
{
  "listen": "127.0.0.1:8091",
  "data-dir": "/var/lib/kingres",
  "pg-bin-dir": "/opt/kingres/bin",
  "socket-dir": "/run/kingres",
  "pg-port": 5432,
  "pg-listen": "127.0.0.1",
  "log-format": "text",
  "log-level": "info"
}
```

The main settings (the full table, with timeouts and limits, is in the [control-plane README](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)):

| File key | Environment variable | Default | Meaning |
|---|---|---|---|
| `listen` | `KINGRES_LISTEN` | `127.0.0.1:8091` | address of the REST API and the panel |
| `tls-cert-file`, `tls-key-file` | `KINGRES_TLS_CERT_FILE`, `KINGRES_TLS_KEY_FILE` | none | enable HTTPS (both or neither) |
| `data-dir` | `KINGRES_DATA_DIR` | `kingresd-data` (the package sets `/var/lib/kingres`) | node state, setup token, audit log |
| `pg-bin-dir` | `KINGRES_PG_BIN_DIR` | none | directory of `postgres`, `initdb`, `pg_ctl`, `pg_config` |
| `socket-dir` | `KINGRES_SOCKET_DIR` | `<data-dir>/run` | base directory of the unix sockets of the instances; never `/tmp` |
| `pg-port`, `pg-listen` | `KINGRES_PG_PORT`, `KINGRES_PG_LISTEN` | `5432`, `127.0.0.1` | port and `listen_addresses` of the managed instance. In a cluster of several servers `pg-listen` must include the address the other servers reach this one at |
| `internal-listen` | `KINGRES_INTERNAL_LISTEN` | empty (off) | mutual-TLS listener of the internal server-to-server API. Required to join, add or remove servers and for forwarding. By convention the REST port plus one |
| `server-host` | `KINGRES_SERVER_HOST` | machine host name | the name this server is registered under; it is the server id and a name of its certificate |
| `allow-remote-setup` | `KINGRES_ALLOW_REMOTE_SETUP` | `false` | allow setup calls from non-loopback addresses while uninitialized (the setup token is still required) |
| `session-ttl`, `max-sessions` | `KINGRES_SESSION_TTL`, `KINGRES_MAX_SESSIONS` | `8h`, `10000` | session lifetime and bound |
| `login-rate-limit`, `login-rate-window` | `KINGRES_LOGIN_RATE_LIMIT`, `KINGRES_LOGIN_RATE_WINDOW` | `10`, `1m` | login attempts per client address and per user name per window |
| `metrics-token` | `KINGRES_METRICS_TOKEN` | none | bearer token that may scrape `/metrics` |
| `log-level`, `log-format` | `KINGRES_LOG_LEVEL`, `KINGRES_LOG_FORMAT` | `info`, `text` | `debug` to `error`; `text` or `json` |
| `ledger-keys-dir` | `KINGRES_LEDGER_KEYS_DIR` | `<data-dir>/ledger/keys` | private ledger signing keys |
| `ledger-key-passphrase-file` | `KINGRES_LEDGER_KEY_PASSPHRASE_FILE` | none | file with the passphrase that seals the key files; never read from the environment or the command line |
| `ledger-publication-listen` | `KINGRES_LEDGER_PUBLICATION_LISTEN` | empty (off) | listener that serves the published ledger without authentication |
| `ledger-publication-tls-cert`, `-tls-key` | `KINGRES_LEDGER_PUBLICATION_TLS_CERT`, `KINGRES_LEDGER_PUBLICATION_TLS_KEY` | none | TLS for that listener |

Settings for the certificates (`certificate-lifetime`, `certificate-renew-fraction`, ...), the health monitor (`monitor-interval`), the failover timings (`KINGRES_HEARTBEAT_INTERVAL`, `KINGRES_SUSPECT_TIMEOUT`, `KINGRES_FAILURE_TIMEOUT`, `KINGRES_LEASE_DURATION`, `KINGRES_LEASE_RENEW`, `KINGRES_LEASE_MARGIN`) and the client entry point (`KINGRES_CLIENT_LISTEN` and others) are described in the README of the control plane. `kingresd -h` lists the flags and `kingresd -version` prints the version and the contract revision.

The role in the `pg-dsn` is the service role; it needs `CONNECT`, `SELECT` on the `kingres` schema and membership in `pg_monitor`. It is not used to authenticate users.

## PostgreSQL parameters from the console (phase 13)

Phase 13 is built. A check against the design found two warnings of the preview and five integration tests missing. The design is [config-phase13.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/config-phase13.md).

Every parameter that the control plane does not own can be set at four levels: the whole cluster, a server group, one server, and a database. The server, group and cluster levels are rendered into one file per instance; a narrower level beats a wider one (`server` over `serverGroup` over `cluster` over `postgresql.conf` over the built-in default). The database level is `ALTER DATABASE ... SET` with PostgreSQL's own precedence.

A change is validated against what PostgreSQL says about the parameter (type, range, unit, enum, and, for the parameters of a loaded extension, a check inside a rolled-back transaction), previewed, and applied as a task with a step per server. A parameter that needs a restart is shown as pending until the instance restarts. History and revert are kept.

Some parameters are **managed** by `kingresd` and are refused with `config_parameter_managed`: addresses and ports, `shared_preload_libraries`, the TLS files, `password_encryption`, the log settings, the standby connection parameters, `synchronous_commit` (kept per database), `wal_level` and the file locations. A value below a floor that protects `kingresd` is refused with `config_value_below_floor` (for example `max_prepared_transactions` below 1). Superuser-only parameters are refused.

The REST operations are `/config/parameters`, `/config/parameters/{name}`, `/config/changes/preview`, `/config/changes`, `/config/changes/{changeId}/revert`, `/config/servers`, `/config/summary`, `/config/time`, `/config/time-zones` and `/config/restarts`. The console has a Configuration page with a Time tab. The control plane does not set the system clock: it measures and reports the difference between the servers' clocks and alerts when it is too large; time synchronization is the job of NTP or chrony. See [[Control Plane and REST API]] and [[Web Console]].

## Settings of the extensions

- `kingres_shard.*`: for example `kingres_shard.default_bucket_count` (default 128), and the switches of the faster read and write paths such as `kingres_shard.enable_pushdown`. See [[Sharding]] and [[Sharding Query Pushdown]].
- `kingres_ledger.*`: see [[Ledger]].
- `kingres_sketch`, `kingres_timepart` and `kingres_columnar` (for example the memory limits of the sketch aggregates): see [[Analytics Extensions]].

Every GUC of an extension carries the extension's prefix.

## Sources

- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/packaging/deb/kingresd.json](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/deb/kingresd.json)
- [kingres/packaging/deb/kingresd.env](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/deb/kingresd.env)
- [kingres/docs/design/config-phase13.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/config-phase13.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md)
- [kingres/docs/dev/coding-standards.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/coding-standards.md)
