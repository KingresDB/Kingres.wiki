# Release Notes

**State: the current release is 0.2.0, published on 2026-11-30 (see "Release 0.2.0" below); it supersedes the first release, 0.1.0, and its patch release 0.1.1 (2026-11-28).** The first release, 0.1.0, has two GitHub releases, one per PostgreSQL major: [kingres-0.1.0-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.0-pg18) (tag on `kingres-18`) and [kingres-0.1.0-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.0-pg19) (tag on `kingres-19`). Each carries the Debian package of its major, the container image as a `docker save` archive, `SHA256SUMS` and the release notes; the signed release of the verifier is attached to the release of `kingres-0.1.0-pg18`. Check a download with `sha256sum -c SHA256SUMS` ([[Installing and Packaging]]) and the verifier files with `kingres-verify release verify` ([[The Verifier]]). Releases are named `kingres-<version>-pg18` and `kingres-<version>-pg19` (see [[Release Process]]). The sections below that are headed 0.1.0 summarise the section `## [0.1.0] - 2026-11-28` of the CHANGELOG.

A release is made for PostgreSQL 18 and PostgreSQL 19 at the same time from one source, and has one version (`kingres_version` in the top-level `meson.build`). The release script takes the notes of a release from the changelog section and refuses a section that is missing, empty or has a `### Pending` part.


## Release 0.2.0

0.2.0 was published on 2026-11-30 as [kingres-0.2.0-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.0-pg18) (commit `3e5c5da47deb2ebd98323f23939ec615f1b3093d`) and [kingres-0.2.0-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.2.0-pg19) (commit `fd07b560bfac3b7b608d2c5ed55bcee5bb314c0f`), for PostgreSQL 18.7 and 19.0. It supersedes 0.1.1 and 0.1.0. Each page carries the Debian package, four RPM packages (el9, el10, fc44 and fc45), the image archive, and `kingres-SHA256SUMS` with its signed note; the images are also on Docker Hub as `kingres/kingres:0.2.0-pg18` and `0.2.0-pg19` (and `latest-pg18`, `latest-pg19`). The files and how to check them are on [[Installing and Packaging]].

- **Management of third-party extensions** (phase 15; `kingres_shard` 0.10, REST contract 0.35.0 with 192 operations, system database migration 0046): a registry, the refusals `KE001` and `KE002`, cluster-wide `CREATE`, `ALTER` and `DROP EXTENSION`, feature locks, the preload list, and the console and command-line support. **pgvector 0.8.7** and **pgaudit** are bundled in the Debian package, the image and the RPM packages. **pg_cron is not part of 0.2.0**: it was built and tested and then withheld, because it cannot be switched on through the control plane yet; it is refused with `KE002` and planned for a later release. See [[Extensions]].
- **Joins and writes** (`kingres_shard` 0.10): the repartitioned join ships up to three tables and a table that an outer join preserves, a join of tables of two colocation groups is a repartitioned join, and `UPDATE ... FROM` and `DELETE ... USING` run on the shard groups. The arm rule of the outer-join pushdown replaces the 0.1.1 patch. See [[Sharding Query Pushdown]].
- **`kingres-cli`**, the command-line client of the REST API ([[Command Line Client]]); **`kingres_timepart` 0.4** (honours the feature locks).
- **RPM packages** for the RHEL 9 and 10 families and Fedora 44 and 45; the images on **Docker Hub**; **signed checksums** of the product files (`kingres-SHA256SUMS`); an upgrade of the Debian package no longer starts a service that was stopped on purpose.
- **Go 1.27.4** replaces Go 1.27.3: it fixes GO-2026-6859 (net/http, `MaxBytesReader` header race).
- **Fixes:** the preload list can be changed on a one-server install; a restart of the instance that holds the system database no longer leaves the server without a database; the switch plan of an extension agrees with the install; a bootstrap of the map group that was given up releases its lease.
- **Known issues** (two, both about the preload list and its restarts): see [[Limitations and Known Issues]].
- **Upgrade from 0.1.x:** replace the package or the image on every server, one at a time (an upgrade does not start a service that was stopped on purpose), then `ALTER EXTENSION kingres_shard UPDATE` and `ALTER EXTENSION kingres_timepart UPDATE` in each database on every server ([[Upgrades]]). There is no rollback.

## Release 0.1.1

0.1.1 was published on 2026-11-28 as [kingres-0.1.1-pg18](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.1-pg18) and [kingres-0.1.1-pg19](https://github.com/KingresDB/Kingres/releases/tag/kingres-0.1.1-pg19). It is a patch release of 0.1.0 for both majors and changes one thing: no SQL script, `kingres_shard` stays 0.9, the REST contract stays 0.34.0, and `kingresd`, the console and the other extensions are as in 0.1.0. The pages of 0.1.0 are marked "Superseded by 0.1.1". The files and how to check them (the first signed `kingres-SHA256SUMS`) are on [[Installing and Packaging]].
The images of 0.1.1 and 0.1.0 are also on Docker Hub as `kingres/kingres:0.1.1-pg18`, `0.1.1-pg19`, `0.1.0-pg18` and `0.1.0-pg19` (they were `latest-pg18` and `latest-pg19` until 0.2.0; use 0.2.0).

**The fix.** In 0.1.0 a pushdown (a closed query, a partial aggregation or the rows of a join) of a statement such as `(a CROSS JOIN b) LEFT JOIN c ON c.k = a.k AND c.k = b.k` returned too few rows or a too small aggregate: with 6 rows in each of `a` and `b`, a `count(*)` returned 14 instead of 36. The analysis took the equalities of the ON clause of the outer join for equalities that pair `a` with `b`.

- **Who is affected.** Every installation of 0.1.0 on the default settings: a statement on distributed tables of one colocation group whose outer join (`LEFT`, `RIGHT` or `FULL`) has an arm with two or more of those tables that no other equality of the statement joins on their distribution keys, and whose ON clause equates the key of another table with the keys of both. A join with one table on each side, a chain of joins on the keys, every inner join and tables of different colocation groups are not affected.
- **In 0.1.1** such an outer join is not pushed down, and the complete scan answers it (ADR 0022); `EXPLAIN` shows the scan.
- **Workaround for 0.1.0.** `SET kingres_shard.enable_pushdown = off` (the master switch, per session, role, database or in `postgresql.conf` of every server) at the price of no pushdown at all. Switching off only `kingres_shard.enable_pushdown_join` is **not** enough. Rewriting the statement so that the arm is joined on its keys also gives the right answer.
- **Upgrade.** Replace the package or the image of the same major with 0.1.1 and restart; there is no SQL change and no `ALTER EXTENSION`. Upgrade every server of a cluster: a server that is still on 0.1.0 pushes the wrong shape when it plans the statement.

The CHANGELOG of the tags dates the section 2026-11-29 by mistake; the release was made on 2026-11-28.
## Versions in the first release

| Item | Version |
|---|---|
| `kingres_shard` | 0.9 |
| `kingres_ledger` | 0.3 |
| `kingres_sketch` | 1.0 |
| `kingres_timepart` | 0.3 |
| `kingres_columnar` | 0.2 |
| REST contract (`openapi.yaml`) | 0.34.0 (178 operations on 142 paths) |
| Package and image | `kingres_0.1.0+pg18-1_amd64.deb` and `kingres_0.1.0+pg19-1_amd64.deb`; the images `kingres:0.1.0-pg18` and `kingres:0.1.0-pg19` as `docker save` archives |
| Bases | PostgreSQL 18.7 (`kingres-18`, upstream tag `REL_18_7`) and PostgreSQL 19.0 (`kingres-19`, upstream tag `REL_19_0`) |

Every install of an extension has an upgrade path, and `ALTER EXTENSION ... UPDATE` is tested from the earlier versions. See [[Upgrades]].

## What 0.1.0 contains

KingresDB is a thin fork of PostgreSQL 18.7 and 19.0 with sharding, a tamper-evident ledger, a control plane and a web console, and extensions for analytics.

- **Fork and packaging.** A small register of core patches; one source of every extension for both majors ([ADR 0023](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)); KingresDB code under the AGPL-3.0-only, PostgreSQL code under its own licence ([ADR 0024](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md)); a reproducible release build, a Debian package per major, a container image per major, a three-node development cluster in Docker Compose and a release script.
- **Sharding** (`kingres_shard` 0.9). Hash buckets over several servers, writes and reads on any server, two-phase commit with recovery, reference tables, distributed DDL, bucket moves with logical replication, standbys and `promote_node`, distributed deadlock detection, coordinated restore points. Pushdown (closed queries, partial aggregation, sorted streams with limit, colocated joins) and a row router; the complete scan stays as the fallback for every query ([ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md)). Table lifecycle (distribute a table that holds rows, blocking and online; make it ordinary again; change the distribution column, the bucket count or the colocation group; user-partitioned tables; dependent views and storage parameters). Elasticity (split a bucket, weights per server, plans by disk size). Distributed schemas. Analytics in the shard layer: repartitioned joins, `MERGE`, distributed columnar tables, approximate `count(DISTINCT)`. Own SQLSTATEs `KS016` to `KS022` for refusals that the control plane tells apart.
- **Control plane** (`kingresd`, REST contract 0.34.0). Cluster creation and joining, servers, server groups, roles and grants, network access, databases, tasks, alerts, logs and metrics (also a Prometheus endpoint outside the contract), the audit log and a SQL workbench. Rebalance as a task with stop, resume and reports; draining a server with the hand-over of the map group; distributed schemas and table lifecycle as tasks; distribute with related tables; time partitioning of distributed tables; analytics (approximate aggregates, conversion between row and columnar storage, policies and a scheduler); configuration of PostgreSQL parameters and of time from the console; export and import of a table as CSV; escrow of the key of the certificate authority.
- **High availability.** Failover is part of `kingresd` and fenced by leases: manual and automatic failover, planned switchover of an ordinary group and of the map group, restore of preferred primaries, hard failover of the map group while its server is alive (contract 0.28.0; one that accepts a loss of data needs `kingres_admin`), and local recovery of a map group that is held back for good (`kingresd -release-map-hold -lost <serverId> -accept-data-loss`, contract 0.34.0). A server that runs the lease protocol does not start without the program `kingres-watchdog`. The orderly stop of a node asks every instance for its fast shutdown at once, primaries first, and tells each primary's watchdog to stand down; at a start, the primary of a group that has a ready standby waits for its group lease before it serves (see [[High Availability]], "Stopping and starting a node"). The alert `groupWithoutSynchronousStandby` is `critical`.
- **Database export and import** (contract 0.29.0 and 0.30.0). One zip archive of a database with a manifest of SHA-256 sums, an archive check that touches no database, and an import that creates a new database with one commit point; the archive is treated as hostile input ([ADR 0027](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0027-transfers-are-staged-encrypted-files-run-as-the-requesting-role.md)). The ledger of an imported database starts a new chain ([ADR 0028](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0028-ledger-tables-are-carried-as-data-and-restart-their-chain.md)).
- **Security hardening of the extensions.** `kingres_shard`, `kingres_ledger` and `kingres_columnar` do not trust a schema that lets another role create objects; the alert `extensionSchemaUntrusted` and, for a server added with a different owner of an extension schema, `extensionSkipped`. `pg_stat_statements` is preloaded by every instance and created in every database that `kingresd` makes; `plpgsql` is installed there too.
- **Console.** A Vue 3 console on every node: dashboard, servers, shards, rebalance, replication and failover, databases, tables, security, configuration, settings, ledger, workbench, alerts, tasks, logs and this server. See [[Web Console]].
- **Ledger** (`kingres_ledger` 0.3). Append-only and updatable ledger tables, blocks, digests, inclusion proofs, verification, client signatures with a signature policy per table, a write guard; signing keys, a transparency log per chain, an aggregate log per database, a publication listener; anchoring to a WORM object store, an RFC 3161 authority and OpenTimestamps (the last two tested against local fakes only); bundles; acknowledgement of a diverged chain and acceptance of a restored system database as a signed event ([ADR 0025](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md)). The contract has 37 ledger operations.
- **Verifier** (`kingres-verify`). A standalone command, built from the Go standard library only, that checks digests, proofs, signed checkpoints, tile logs, consistency proofs, aggregates, bundles, client signatures and anchors without trusting the database. Its release files are signed with the project's release key; see [[The Verifier]].
- **Analytics extensions.** `kingres_sketch` 1.0, `kingres_columnar` 0.2 (WAL under the resource manager id 255, registered on the PostgreSQL wiki list of custom resource managers; WAL that a development build wrote under the experimental id 128 is not replayed) and `kingres_timepart` 0.3. See [[Analytics Extensions]].
- **Documentation.** A user guide in the repository: quickstart, installation, operator guide, upgrade and limitations.

### Also in 0.1.0 (control plane and high availability, from the changelog)

- **Removal of a server after a rebalance.** The removal of a server that a rebalance emptied a moment ago forces the cleanup of the moves of its groups that are still in the cleaning phase (their old copies are dropped before the retention delay; logged and audited as `cleanupMovedBucketsForced`) and waits for about two minutes, while a move of its groups is still cleaning, instead of failing with SQLSTATE 55006 when another cleanup held one of them at that moment. The task says what it waits for. A refusal for a standby or buckets of the group is returned at once.
- **Giving up a stuck bootstrap of the map group.** A bootstrap that is given up while it still asks for the fence or holder lease no longer keeps the lease: a call that was already on its way adopted the lease after the abandon had let go of it, so the old leader whose primary the abandon started again never won the lease and a drain never ended. The bootstrap now lets go of what it adopted for a journal that was given up, and looks at the journal before every call. The abandon waits at most 25 seconds for a promotion, a create, a remove or a rebuild of a standby on that server and then answers 503 with `Retry-After` (repeat the call), instead of answering nothing until a rebuild of minutes ended; a call that another server forwards there answers the same 503, not "nothing in progress".
- **Starting and stopping instances.** Starting an instance whose postmaster is still shutting down waits for the shutdown (up to the stop timeout) and then starts it, or reports an error. A group lease is enforced only once a standby that a failover may use is ready, so a primary is not fenced while its first standby is being copied.
- **Switchover and failover details.** A planned switchover of the map group survives a clean stop that outlasts the lease of the task (a stop that outlasts that too is rolled back); a switchover ends when the held-back old server has forgotten the leader; the undo of the access rules of the old primary after a promotion carries the term that the promotion made. A planned switchover must not run while servers of two versions run.
- **Rebalance and drain.** A rebalance is held back, or refused with `group_degraded` unless `force` is sent, while a standby lags by more than `maxStandbyLagBytes`. A bucket move or split does not drop an old copy that objects of its owner depend on (the check `check_cluster()` reports `orphan_blocked`); the next cleanup pass after the dependents were dropped finishes the move. A drain that would need to move a schema that cannot move is refused before a task exists.
- **Import.** A drain, a rebalance, the addition or removal of a server and a change of a weight or of `shouldHaveShards` are refused with 409 `operation_in_progress` while a database import runs.

## Security notes of the release

- The container image listens on `0.0.0.0:8091` over plain HTTP and accepts setup from other machines, guarded only by the setup token. Publishing the port on a network that is not trusted sends the setup token and the first password in clear text. Publish it on `127.0.0.1`, or put TLS in front. The database port 5432 also listens on `0.0.0.0` inside the container. See [[Installing and Packaging]].
- The archive of a database import is treated as hostile input, and the transfers run as the role that asked.

## Known limitations of 0.1.0

- No global snapshot across shard groups and no multi-node ledger (phase 8, in design, not built).
- No move of a cluster between PostgreSQL majors; no signed packages, no apt repository; the product checksums are not signed (0.1.1 and later releases sign them).
- Not in the first release: an external signer command for the ledger, publication mirrors, and the anchor probe from another server.
- The Extensions tab shows whether each extension is preloaded; the install state of an extension in a database is not shown in the console.
- Export and import of a database carry no roles, grants, functions, triggers, policies or large objects; a ledger table restarts its chain.
- A failover of the manager leader at every step of a table transfer or of a database import is not tested on a cluster.
- Automatic failover is off by default; two failures at once, and a failure during a rebalance, are not tested on a cluster. A cluster of one server has no failover.
- Under heavy machine load a planned switchover of the map group can be given up and rolled back; the old leader is started again and the task ends `switchover_unproven`; repeat the request. In repeated cluster tests of switchover, PostgreSQL 19 passed 95 of 95 and PostgreSQL 18 passed 93 of 95 on an overloaded test machine; one failure was a task that failed after the promotion (fixed: the steps after the promotion wait for the catalog and then pause), the other such a give-up.
- `kingres_columnar` tables are append-only (no `UPDATE` or `DELETE`), and `CREATE INDEX CONCURRENTLY` and `REINDEX CONCURRENTLY` on them are refused.
- The check `anchors` of a ledger verification and a scheduled audit of the publication are not built (the check answers 422 `unsupported_operation`). Both are built on the main branch, in the next release 0.2.1, not yet released (phase 18, task 1, contract 0.36.0), and are not part of any release yet.
- No automated backup and no point-in-time recovery configuration.
- Packages are Debian (`.deb`) and a container image for amd64 only: no `.rpm` (RPM packages come with 0.2.0), no arm64.

The full list is on [[Limitations and Known Issues]].

## Sources

- [kingres/CHANGELOG.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/CHANGELOG.md)
- [kingres/docs/worklog.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/worklog.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [kingres/api/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/README.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
- [kingres/docs/release-notes-template.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/release-notes-template.md)
- [kingres/docs/adr/0023-one-extension-source-for-several-majors.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0023-one-extension-source-for-several-majors.md)
- [kingres/docs/adr/0024-agpl-for-kingresdb-code.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0024-agpl-for-kingresdb-code.md)
