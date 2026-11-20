# Glossary

**Aggregate digest.** A digest over the heads of the ledger chains of all shard groups of a database, published as its own log. See [[Ledger Signing and Publication]].

**Anchoring.** Recording a checkpoint of the ledger in a place outside the database (a WORM object store, an RFC 3161 time-stamp authority, OpenTimestamps) so that rewriting history can be detected later. See [[Ledger Anchoring]].

**Bucket.** One hash partition of a distributed table. The bucket count is fixed per colocation group. See [[Sharding]].

**Checkpoint.** A signed statement of the size and root of a transparency log of a ledger chain. See [[Ledger Signing and Publication]].

**Colocation group.** A set of tables with the same bucket count and placement, so equal keys are in the same shard group.

**Complete scan.** The distributed scan that moves rows to the originating node and evaluates the statement there. It answers every query and stays in every version ([ADR 0022](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0022-the-complete-scan-stays.md)). See [[Sharding Query Pushdown]].

**Control plane.** `kingresd` on every server: agent, manager, client router and REST API. See [[Control Plane and REST API]].

**Distributed table.** A table hash-distributed over the shard groups.

**Failover.** Promoting a standby when the primary of a group is lost. See [[High Availability]].

**Ledger table.** A table whose changes are kept in a hash chain and in Merkle blocks by `kingres_ledger`. See [[Ledger]].

**Lease.** A time-limited right to be the primary of a group, granted by a majority of the servers and used to fence an old primary.

**Leader (manager leader).** The `kingresd` on the server that holds the primary of the map group; it runs the tasks and accepts cluster changes.

**Map group.** Shard group 0. Its primary holds the authoritative catalog and the system database `kingres_system`.

**Node.** One PostgreSQL instance known to `kingres_shard`.

**Phase.** A unit of the roadmap, numbered 0 to 13. Phase 8 is future roadmap. See [[Status and Roadmap]].

**Pushdown.** Running a statement, or a part of it, inside the shard groups instead of moving rows. Each path is optional and switchable.

**Reference table.** A small table kept in full on every node.

**Server group.** In the REST contract, a rack or zone label of servers, used for configuration. Not a shard group.

**Shard group.** One primary and its standbys; owns a set of buckets.

**Standby.** A physical replica of a primary in a shard group.

**Switchover.** A planned move of a group's primary to a standby, without losing data. Contrast with failover.

**Tile log.** The Merkle tree of a chain stored in tiles, which a verifier can fetch and check.

**Transparency log.** The log kept for a ledger chain, with signed checkpoints and consistency proofs.

**Verifier.** The standalone program `kingres-verify` that checks published ledger data without trusting the database. See [[The Verifier]].

**WORM.** Write once, read many; the kind of object store used as an anchoring target.

## Sources

- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/architecture.md)
- [kingres/docs/design/ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-phase7.md)
- [kingres/docs/design/ha-phase5.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ha-phase5.md)
- [kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0018-manager-leader-follows-the-map-group-primary.md)
- [contrib/kingres_shard/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_shard/README.md)
