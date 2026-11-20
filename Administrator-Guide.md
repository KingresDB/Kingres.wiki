# Administrator Guide

This guide is for the person who sets up and runs a KingresDB cluster. It is a map: each task has a page of its own, and the pages name what is built, what is reviewed and what is still open.

**No release and no beta exists yet** (see [[Release Notes]]). Everything here describes the code on the branch `kingres-18` today. Failover and switchover must not be relied on yet; read [[High Availability]] before you plan a cluster with standbys.

## What an administrator works with

| Thing | What it is | Page |
|---|---|---|
| Server | One machine with one `kingresd` and one or more PostgreSQL instances. Its id is the host name it registers under | [[Servers Databases and Roles]] |
| Manager leader | The server that runs the primary of the map group (group 0). Mutating cluster operations are forwarded to it | [[Control Plane and REST API]] |
| Shard group | One primary plus its standbys. Buckets of distributed tables are assigned to groups | [[Sharding]] |
| Cluster role | Membership in `kingres_admin`, `kingres_ops`, `kingres_readonly` or `kingres_stats`; it decides what the REST API and the console allow | [[Servers Databases and Roles]] |
| Task | A durable, resumable long operation (create a database, add a server, rebalance, failover). Followed under `/tasks` | [[REST API Reference]] |

## Tasks of an administrator

| You want to | Read |
|---|---|
| Install the package or run the container | [[Installing and Packaging]] |
| Create a cluster, add or remove a server, understand ports and certificates | [[Cluster Setup]] |
| Create databases, roles, grants and network access rules; change server groups | [[Servers Databases and Roles]] |
| Spread buckets over new servers, drain a server | [[Rebalancing]] |
| Set up standbys, fail over or switch over, restore preferred primaries | [[High Availability]] |
| Change `kingresd` settings or PostgreSQL parameters | [[Configuration]] |
| Upgrade the package or the extensions | [[Upgrades]] |
| Work in the console | [[Web Console]] |
| Script the cluster | [[REST API Reference]] |
| Set up the ledger signing, publication and anchoring | [[Ledger Signing and Publication]], [[Ledger Anchoring]] |
| Monitor, back up, restore, respond to an incident | [[Operations]], [[Monitoring and Alerts]], [[Backup Restore and PITR]], [[Runbooks]], [[Troubleshooting]] |
| Know what does not work yet | [[Limitations and Known Issues]] |

## A first cluster in outline

1. Install the package (or start the container) on every server of one PostgreSQL major. All servers of a cluster run the same major; moving between majors is not designed ([[Upgrades]]).
2. On the first server, read the one-time setup token and create the cluster from the console or with `POST /api/v1/setup/init-cluster`.
3. On each further server set `server-host`, `internal-listen` and `pg-listen`, then either join it (`POST /api/v1/setup/join-cluster` on the new server) or add it from the cluster (`POST /api/v1/servers`). Prefer a pinned certificate fingerprint. See [[Cluster Setup]].
4. Create a database with sharding (and the ledger, if wanted) enabled, then distribute tables with SQL ([[Sharding]]) or from the console.
5. A new server holds no buckets until a rebalance runs ([[Rebalancing]]).

## Things to know before you rely on it

- The control plane passes its integration suite on PostgreSQL 18 and 19. Rebalancing is built and reviewed in three rounds; the fixes of the last round are not reviewed again.
- Failover is built in several forms (by hand, of the map group, automatic, planned switchover) and none is fully reviewed. A review of 2026-11-20 found three high defects, which are being fixed. Automatic failover is off by default.
- Nothing may be treated as anchored outside the database until the open high finding of the anchoring code is fixed ([[Ledger Anchoring]]).
- Every server of a cluster is fully trusted by every other server; see [[Security Model]].
- There is no automated backup and no point-in-time-recovery set-up in the package; see [[Backup Restore and PITR]].

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
