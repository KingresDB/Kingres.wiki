# Enterprise Architecture

The high-level view: how the components fit together as a platform, and the roadmap phases as a capability map. States are those of [[Status and Roadmap]], which follows [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md); where this page and the README differ, the README is right. Nothing is released.

## The platform in layers

```mermaid
flowchart TB
    subgraph people["Users"]
        u1["Administrators"]
        u2["Applications"]
        u3["Auditors"]
    end
    subgraph mgmt["Management plane"]
        console["Web console"]
        rest["REST API, openapi.yaml"]
        kd["kingresd on every server<br/>agent, manager, client entry point"]
        sysdb[("System database")]
    end
    subgraph data["Data plane: PostgreSQL 18 or 19"]
        shard["kingres_shard<br/>distribution, 2PC, movement, standbys"]
        ledger["kingres_ledger<br/>hash chain and Merkle blocks"]
        analytics["Analytics<br/>sketch, timepart, columnar"]
    end
    subgraph trust["Trust plane"]
        sign["Signing keys and publication"]
        anchor["Anchoring"]
        ver["Standalone verifier"]
    end
    subgraph pack["Delivery"]
        pkg["Debian package and container image per major"]
    end
    u1 --> console
    u1 --> rest
    console --> rest
    rest --> kd
    kd --> sysdb
    kd --> shard
    u2 --> shard
    shard --> ledger
    shard --> analytics
    kd --> sign
    ledger --> sign
    sign --> anchor
    u3 --> ver
    ver --> sign
    ver --> anchor
    pkg -.-> kd
```

| Plane | What it does | Where it is described |
|---|---|---|
| Data plane | Stores and queries data across shard groups; keeps the ledger chain; offers analytics | [[Sharding]], [[Ledger]], [[Analytics Extensions]] |
| Management plane | One REST contract; a console; a manager leader per cluster that runs tasks, rebalance, failover, configuration | [[Control Plane and REST API]], [[Web Console]], [[High Availability]] |
| Trust plane | Turns the chain into signed, published and anchored evidence that a verifier that does not trust the database can check | [[Ledger Signing and Publication]], [[Ledger Anchoring]], [[The Verifier]] |
| Delivery | One package or image per PostgreSQL major | [[Installing and Packaging]] |

## Capability map

"Built" means code and tests exist; "reviewed" means an independent review report exists and its findings were handled as the README says. "Planned" means designed and not built.

| Capability | Phase | Component | State |
|---|---|---|---|
| Fork, branches, rebrand, licence | 0 | Repository | Done |
| Hash-distributed and reference tables, routing, correct statements on several groups | 1, 2 | `kingres_shard` 0.2 | Done |
| Control plane, REST API, console, package | 3 | `kingresd`, web, packaging | Done; control plane passes its integration suite on PostgreSQL 18 and 19 |
| Moving buckets and rebalancing | 4 | `kingres_shard`, `kingresd` | Built; reviewed in three rounds; fixes of the third round not reviewed again |
| High availability: standbys, leases, failover, switchover, client entry point | 5 | `kingres_shard` 0.5, `kingresd` | In progress; failover must not be relied on yet |
| Ledger tables, digests, proofs, verifier | 6 | `kingres_ledger` 0.2, `kingres-verify` | Done |
| Signing, publication, aggregate digest, client signatures, anchoring | 7 | `kingres_ledger` 0.3, `kingresd`, verifier | In progress; open high finding in the anchoring wiring: treat nothing as anchored |
| Query pushdown and bulk routing | 2b | `kingres_shard` 0.6 | All thirteen steps built; review of the last step's fixes to come |
| Table lifecycle: distribute existing tables, undistribute, alter | 9 | `kingres_shard` 0.7 | In progress; four of ten increments built |
| Elasticity: split a bucket, strategy by disk size, draining a server | 10 | `kingres_shard` 0.8 (numbering reserved) | **Planned**; designed, not implemented |
| Distributed schemas | 11 | `kingres_shard` 0.9 (numbering reserved) | **Planned**; designed, not implemented |
| Real-time analytics: approximate aggregates, columnar storage, time partitioning | 12 | `kingres_sketch` 1.0, `kingres_timepart` 0.2, `kingres_columnar` 0.2 | Three extensions built, with reviews and open findings; the control plane, console and sharding parts of phase 12 are **planned** (not built) |
| Configuration from the console: PostgreSQL parameters at three levels, time | 13 | `kingresd`, web | Built; a check found two warnings of the preview and five missing integration tests |
| Global snapshot and multi-node ledger with consensus | 8 | n/a | **Future roadmap**; not part of the first release |

Order of the remaining work, as decided by the project owner: phases 4 and 5 first; since 2026-11-17 independent parts of 2b and phase 7 may run in parallel; the first release contains every phase except 8 and nothing is published before all are finished ([architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)).

## Dependencies between phases

```mermaid
flowchart LR
    p3["3 Control plane"] --> p4["4 Rebalance"]
    p3 --> p13["13 Configuration"]
    p2["2 Distributed DML"] --> p2b["2b Pushdown"]
    p4 --> p9["9 Table lifecycle"]
    p2b --> p9
    p4 --> p10["10 Elasticity, planned"]
    p5["5 High availability"] --> p10
    p9 --> p11["11 Distributed schemas, planned"]
    p4 --> p11
    p2b --> p12["12 Analytics"]
    p6["6 Ledger"] --> p7["7 Signing and anchoring"]
```

Dependencies are those of the table in [architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md), "Phases 9 to 12"; phase 13 depends on phase 3 only.

## How the pieces cooperate

- A write to a ledger table in a sharded database is captured by `kingres_ledger` on the group that owns the row; one chain exists per shard group, and phase 7 adds an aggregate digest over the chains. A consistent cut across groups is not provided.
- `kingresd` on the manager leader reads closed blocks, builds logs and signed checkpoints, publishes them and anchors the aggregate; nothing is on the commit path.
- The verifier pins what the auditor holds and treats everything the server says as a claim.
- Rebalance, failover, configuration and ledger jobs are tasks of one engine with fencing epochs, so a task that lost its term cannot act.
- Constraints that cross phases: a columnar table cannot be moved until `kingres_columnar` supports logical decoding, and cannot be split at all; a ledger table cannot be columnar; a distributed schema that holds a ledger table cannot be moved or drained.

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)
- [kingres/docs/design/shard-phase10.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase10.md)
- [kingres/docs/design/shard-phase11.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase11.md)
- [kingres/docs/design/ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-phase7.md)
- [kingres/docs/design/config-phase13.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/config-phase13.md)
