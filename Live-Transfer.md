# Live Transfer

Since release 0.4.0 (2026-12-12; phase 24, REST contract 0.52.0, system database migration 0059) a database of a KingresDB cluster can be poured into another PostgreSQL server (16 to 19) while it stays in use: the **outgoing push**. **It is off until an administrator switches it on** (`kingres-cli live-transfer enable`; while it is off every operation answers 403 `live_transfer_disabled`). The incoming direction (reading from another PostgreSQL into this cluster) and the REST operations for the cutover and the finish on their own are **not built**. The guide is [live-transfer.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/live-transfer.md); the design is [live-transfer-phase24.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/design/live-transfer-phase24.md). The REST operations are in the tag `LiveTransfer` of the contract ([[REST API Reference]]).

## What a push is

The target pulls the changes: for every group of the cluster there is one logical replication stream, a publication and a slot on the group's primary and a subscription on the target. `kingresd` makes the role, the publications and the slots on the groups, makes the tables and the subscriptions on the target through the connection you saved, watches both sides, and at the end compares the number of rows of every table on both sides. Sequences, enum types and domains are carried (sequence values are set on the target every 5 minutes while the transfer streams; run `kingres-cli live-transfer set-sequences` after you stop the application and before you switch over).

What it does **not** do, by design: it does not carry roles, grants, functions, triggers, views, `TRUNCATE`, large objects or the ledger history; it changes nothing on the target apart from the tables and subscriptions of the transfer; it never changes the replica identity of one of your tables (it prints the statement); it does not freeze the writers (you stop them, then ask for the cutover).

## Before you start

1. **Switch it on.** It needs every server that can lead to answer and to open the key of the [[Credential Store]]; otherwise 422 `credential_seal_unavailable`. The logins of other servers are secrets of that store, bound to the address they were saved for.
2. **Save the target:** `kingres-cli live-transfer connection create NAME --purpose target --host ... --port ... --database ... --user ... --sslmode verify-full --password-file -`, then `connection test ID`. Only `verify-full` and `verify-ca` are offered. A role that is not a superuser needs `CONNECT` and `CREATE` on the database and membership of `pg_create_subscription`. Connect to the target directly, not through a pooler. A connection never goes to an address of the cluster or to a loopback, link-local, site-local, multicast or metadata address.
3. **Network.** The target must reach every instance of every group, and every server that can become the leader must be admitted by the target's `pg_hba.conf`. The network rules of the target and of this cluster are yours.
4. **Every table needs a replica identity** (a primary key, a unique index over `NOT NULL` columns, or `REPLICA IDENTITY FULL`); a table without one blocks the start.
5. **WAL.** `liveTransfer.maxRetainedWalBytes` (20 GiB by default) caps one slot: a warning at half, and at the cap the slot is dropped and the transfer is `broken`. **0.4.0 does not measure the free space of the WAL volume** (the report says `wal_headroom_not_measured`), so size `pg_wal` of every group for the cap times the slots of the transfer (1 plus the sync workers of the target).

## Starting, steps and ending

`kingres-cli live-transfer start DATABASE --connection ID --acknowledge trusted_target`. The preflight runs first and a start refuses in a fixed order (422 `preflight_failed` with every blocker). `trusted_target` is always required: the administrators of the target hold the replication login of this cluster (and `target_may_log_password` as well when the login is not a superuser). The steps are prepare, observe (*copying* until every table is ready, then *streaming*), cut and level, compare (row counts of every table, never skipped), finish and abandon (the target is stopped from reconnecting, the role is made `NOLOGIN`, every slot, subscription, publication and the role are dropped; the target tables are kept unless `--remove-target-tables` is given), and recover after a crash or a change of leader. `kingres-cli live-transfer rotate-secret ID` gives a transfer a new replication password at another time (the server also rotates it once when the copy phase is over). `abandon --target-gone` cleans the source side when the target is gone for good; the cluster does not verify that, the flag is your word.

## Limits

A failover of a group ends the transfer (failover slots are not built); a rebalance of the database is refused while a transfer runs; a change of structure of a published table stalls the target until its administrator makes the same change; it does not work on a cluster that the Kubernetes chart or operator formed; a database named `all`, `replication`, `sameuser`, `samerole` or `samegroup`, or starting with `+` or `@`, cannot be transferred. The structure of the tables, the reads and writes of the groups and of the target, the tasks and the keeper are built and tested with fakes; the runs against real PostgreSQL 18 and 19 of 2026-12-08 found four faults, which are fixed (the guide says which parts were not run on a real cluster). See [[Limitations and Known Issues]] for the exact state, including the unmeasured WAL space. The alerts are in [[Monitoring and Alerts]].

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/live-transfer.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.4/kingres/docs/guide/limitations.md ("Live transfer of a database")
