# Upgrades

How to upgrade a KingresDB installation: the package (or image), and the extensions in each database. **There is no release yet**, so what follows is what the packaging and the extensions support on the branch today; upgrades are tested for a revision bump and for the extension update scripts named below. There is no rollback and no path between PostgreSQL majors.

## The package and the image

- `apt install ./kingres_<new>.deb` upgrades the package. Configuration you changed is kept (conffiles). `postinst` restarts the service, and **a package upgrade restarts the database too**, because new server binaries must not run under old processes. Data in `/var/lib/kingres` is untouched (tested with data present).
- One package name, `kingres`; the major is in the version (`+pg18`, `+pg19`). The package **refuses** to install the other major over an installed (or removed but not purged) one, or over a data directory of the other major.
- `apt remove` stops the service and keeps data, settings and the `kingres` user; `apt purge` also deletes `/var/lib/kingres` and `/etc/kingres`. Back up first ([[Backup Restore and PITR]]).
- A container image is replaced the same way; use a volume that has only ever held one major.
- **Not designed: moving a cluster between PostgreSQL 18 and 19.** The sharding README says that how an operator upgrades a cluster from 18 to 19 is not designed yet; what is certain is that nodes of two majors must not run side by side (a connection between nodes of different majors is refused, and `add_node`, `move_bucket` and `check_cluster` report it). The supported way is to build a new cluster of the other major and move the data. A rolling in-place upgrade and a standby of another major are not supported ([release rules](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)).
- The package does not update the extensions of existing databases for you; its test does it by hand (below).

### Rolling upgrade of servers

Upgrade standbys before primaries. The packaging README gives the reason for the case of `kingres_columnar`: a primary that has begun to write columnar WAL under a new preload list would be ahead of a standby that cannot replay it. Whether a rolling procedure for a whole cluster is tested is not stated in the sources; the shard extension documents an upgrade order (below) and a restart of every node.

## The preload list

`kingresd` preloads `kingres_shard` and `kingres_ledger`, not `kingres_columnar`. `kingres-managed.conf` is written when an instance is created and is rewritten only by a settings change, so a package upgrade leaves an old instance with its old preload list. The packaging README describes the change to `kingresd` that would bring the line up to date at start (adding `kingres_columnar`) as designed in a review round; **do not assume it is built**. Once an instance has written columnar WAL, the library must stay preloaded on it and on every standby for as long as that WAL exists. See [[Analytics Extensions]].

## Extensions

Install the new files on every node, restart the nodes, then run `ALTER EXTENSION <name> UPDATE` in every database that uses the extension. The versions shipped by the current packaging and the update scripts in `contrib/`:

| Extension | Version | Update scripts | Notes |
|---|---|---|---|
| `kingres_shard` | 0.7 | 0.1-0.2, 0.2-0.3, 0.3-0.4, 0.4-0.5, 0.5-0.6, 0.6-0.7 | Packaging tests the update from 0.6. The extension README names the chain from 0.1 and the order below. 0.7 adds the catalog of the table lifecycle (phase 9) |
| `kingres_ledger` | 0.3 | 0.1-0.2, 0.2-0.3, 0.1-0.3 | A 0.1 database reaches 0.3 with one `UPDATE` through the combined script. The 0.3 SQL needs the 0.3 library and the library refuses to write with older SQL until the update is run |
| `kingres_sketch` | 1.0 | none | The first version |
| `kingres_timepart` | 0.2 | 0.1-0.2 | 0.2 adds the conversion to columnar storage; a test compares an upgraded catalog with a new one |
| `kingres_columnar` | 0.2 | 0.1-0.2 | One `ADD COLUMN` on the stripe catalog. Tables of 0.1 stay readable and writable before and after; **there is no way back** (0.1 refuses 0.2's format). `pg_upgrade` is not supported for columnar tables |

### Order for `kingres_shard`

A node whose library is new but whose SQL objects are not yet updated cannot answer the helper functions that the other nodes call. Distributed scans and fan-out writes of the whole cluster fail from the moment a node restarts with the new library until every node has run `ALTER EXTENSION kingres_shard UPDATE`; single-key reads and writes keep working. So: install the new files on every node, restart them one after the other, run `ALTER EXTENSION ... UPDATE` on every node at once and soon after, and do not start a bucket move before: `move_bucket()` refuses unless every active primary reports the shipped version and names the node that does not. A newer library's session is not accepted by an older one (it looks like a lost connection); `check_cluster()` names the node.

For a rolling upgrade across versions that change the protocol between nodes (the extension README describes 0.5 to 0.6), set `kingres_shard.enable_pushdown`, `kingres_shard.enable_bulk_routing` and `kingres_shard.enable_copy_routing` to `off` on every node until the last node is upgraded. The README text for the upgrade section still names 0.6 as the current version while the control file says 0.7 (see [[Limitations and Known Issues]]).

### Builds changed in place

Versions that were not released have had their scripts changed as reviews went on (`kingres_shard` 0.5, `kingres_ledger` 0.3). A database that installed an earlier build of the same version has **no update path** to the later build, because `ALTER EXTENSION UPDATE` does nothing for the same version. The READMEs give the single statement needed in the one known case for `kingres_shard` 0.5 (`ALTER TABLE kingres.pending_node ADD COLUMN node_id pg_catalog.int4;`) and say that a development 0.3 ledger database has to be recreated.

### Ledger databases

A ledger database cannot simply be dropped and recreated: `DROP EXTENSION kingres_ledger` is refused while the registry is not empty, by design. `pg_upgrade` of a cluster with a ledger is tested in the extension suite (binary upgrade mode), but the major-version path of a KingresDB cluster is not designed. The contract has an operation `upgradeLedgerExtension` (task `ledger.upgrade`); the control-plane README says such tasks answer `unsupported_operation` until built, so run `ALTER EXTENSION kingres_ledger UPDATE` yourself.

## Control plane and the console

The migrations of the system database `kingres_system` are embedded in `kingresd` and run when it starts (files `0001` to `0018` and `0030` to `0032` in `internal/sysdb/migrations`; see [[Data Model System Database]]). The console is embedded in the same binary, so it is upgraded with it. A server refuses a peer on another internal API version, and `versionMismatch` alerts when servers differ in version; a rebalance and a failover are refused with `version_mismatch` in that case. Upgrade all servers to the same package.

## Sources

- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md)
- [contrib/kingres_shard/kingres_shard.control](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/kingres_shard.control)
- [contrib/kingres_shard/kingres_shard--0.6--0.7.sql](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/kingres_shard--0.6--0.7.sql)
- [contrib/kingres_ledger/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_ledger/README.md)
- [contrib/kingres_ledger/kingres_ledger--0.1--0.3.sql](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_ledger/kingres_ledger--0.1--0.3.sql)
- [contrib/kingres_columnar/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_columnar/README.md)
- [contrib/kingres_columnar/kingres_columnar--0.1--0.2.sql](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_columnar/kingres_columnar--0.1--0.2.sql)
- [contrib/kingres_timepart/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_timepart/README.md)
- [contrib/kingres_timepart/kingres_timepart--0.1--0.2.sql](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_timepart/kingres_timepart--0.1--0.2.sql)
- [contrib/kingres_sketch/kingres_sketch.control](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_sketch/kingres_sketch.control)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
