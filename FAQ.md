# FAQ

## Is KingresDB released?

No. There is no release and no beta. The first release will contain every phase of the roadmap except phase 8. See [[Status and Roadmap]].

## Is it PostgreSQL?

No. It is derived from PostgreSQL, keeps PostgreSQL's code under its own licence, and is not endorsed by the PostgreSQL project. Clients that speak the PostgreSQL protocol connect to it.

## Which PostgreSQL versions are supported?

18 (branch `kingres-18`, the default, on `REL_18_7`) and 19 (branch `kingres-19`, on `REL_19_RC2` until PostgreSQL 19 is released). Every extension is one source that passes its tests on both. A cluster runs one major, and moving a cluster between majors is not designed. See [[Building from Source]].

## What licence is it under?

KingresDB's own code is AGPL-3.0-only. PostgreSQL's code keeps the PostgreSQL License. The root `COPYRIGHT` file says which covers which part. See [[Contributing]].

## Can I use it in production?

Not yet in any sense the project supports: there is no release. Several parts have open findings or fixes that no independent review has confirmed. Failover must not be relied on ([[High Availability]]), the publication of the ledger is not to be relied on, and nothing may be treated as anchored ([[Ledger Anchoring]]).

## How is data distributed?

By hash into a fixed number of buckets per colocation group (default 128, set with `kingres_shard.default_bucket_count`). Each bucket belongs to a shard group. Tables with the same colocation group are placed together so that joins on the distribution key run in one group. Small tables can be reference tables, kept in full on every node. See [[Sharding]].

## Is a cross-shard read consistent?

A statement that spans shard groups reads each group at its own snapshot; there is no global snapshot (phase 8, future roadmap). A transaction that touches one shard group is fully correct. Distributed writes use two-phase commit.

## Do all queries work on distributed tables?

The scan that moves rows to the originating node answers every query shape and is permanent ([ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md)); pushdown paths only make some queries faster and can each be switched off. A few differences from a single node are named in the README of the extension. See [[Sharding Query Pushdown]].

## Can I turn an existing table into a distributed one?

Yes, since phase 9 (`create_distributed_table` on a table that holds rows, and an online form). Turning it back, and changing the distribution column, bucket count or group, is built and not reviewed. Partitioned tables as distributed tables are not built yet. See [[Sharding Table Lifecycle]].

## Does the ledger stop someone from changing data?

No. It makes changes to history detectable: a hash chain and Merkle blocks, signed and published checkpoints, and a standalone verifier that does not trust the database. A privileged role can still change or drop data, and a database can be dropped with its ledger. See [[Ledger]] and [[Security Model]].

## What does the verifier need?

A published checkpoint, bundle or proof, and keys or certificates you pin yourself. It does not connect to the database it is checking. See [[The Verifier]].

## Where is Patroni or etcd?

Not shipped. Standby management and failover are inside `kingresd`, fenced by leases from a majority of servers ([ADR 0021](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0021-failover-in-kingresd.md)).

## How do I monitor it?

`kingresd` serves `/metrics` for an external Prometheus (with a bearer token set by `metrics-token`) and keeps a short in-memory history for the console's charts. No metrics store is bundled ([ADR 0020](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0020-no-bundled-metrics-store.md)).

## Why is there no CI badge?

GitHub Actions is not used. Maintainers run the checks locally. See [[Development and Testing]].

## How do I report a security problem?

Privately, through the repository's Security tab, "Report a vulnerability". See [[Security Model]].

## Where is the design?

[[Architecture]] and the [architecture document](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md).

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/dev/releases.md)
- [kingres/docs/adr/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/README.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md)
- [COPYRIGHT](https://github.com/KingresDB/Kingres/blob/kingres-18/COPYRIGHT)
