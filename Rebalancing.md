# Rebalancing

Rebalancing moves hash buckets between shard groups so that the placement matches the target: after a server is added, before a server is removed or drained, after the replica count or a server group changed, or when the placement is skewed. This page is the administrator's view. The extension functions are in [[Sharding]]; the control-plane implementation is in [[Control Plane and REST API]].

**State: built (phase 4), reviewed in three rounds.** The first review had two high findings about fencing; they and the other findings were fixed. The review of those fixes confirmed thirteen of fourteen and found seven more; the review of the next round found no critical defect and two high ones (the watchdog stopped a healthy primary when a group stopped being enforced; a move in its switching step could be cancelled when the session that watched it died). They and eight others are fixed, and **these fixes are not reviewed again**. Several moves at once, the strategy by disk size and draining as an automatic procedure are phase 10 and are **planned, not built**. See [[Status and Roadmap]] and [[Limitations and Known Issues]].

## When a rebalance is needed

`GET /rebalance` (`kingres_readonly`) answers `needed` and the `reasons`: `serverAdded`, `serverRemoved`, `replicaCountChanged`, `replicasMissing`, `skewed`, `serverGroupChanged`. The state is `idle`, `running`, `stopping`, `stopped` (a paused run) or `failed` (the last run failed). The console shows the same on the Rebalance page.

## Preview, start, stop, resume

1. **Preview.** `POST /rebalance/plan` (`kingres_readonly`) returns the plan that would be used, without moving anything (`moveLimit` caps the list, default 200, up to 5000). The plan comes from `kingres.rebalance_plan()`.
2. **Start.** `POST /rebalance` (`kingres_ops`) starts one cluster-wide task of kind `rebalance` (202 with a `Task`). Options: `databases` (omitted or empty means all) and `maxConcurrentMoves`. **This version runs one move at a time whatever the value**; the contract says it accepts and records the number only.
3. **Follow.** The task has the steps `Check that the cluster can rebalance`, `Compute the plan`, `Move buckets` and `Write the report`. In the third step the plan is computed again before every move and the first move that is not backing off is made through `kingres.move_bucket(...)` on the map group primary.
4. **Stop.** `POST /rebalance/stop` (`kingres_ops`) sets a flag: the move in flight is cancelled through the extension (before its switch it is undone; a move already switching cannot be cancelled and is asked again until it ends, so the switch is never interrupted), no other move starts, and the task becomes `paused` (state `stopping`, then `stopped`).
5. **Resume.** `POST /rebalance` again goes on with the same task. A start is a new decision of a person: the attempts and skips of the stopped round do not count, the request's options replace the old ones, and the plan is computed again.
6. **Cancel.** `POST /tasks/{id}/cancel` on a paused rebalance ends the run as cancelled and raises no `taskFailed` alert.

A stopped rebalance does not block `updateServer` or `removeServer`; between a stop and a start an operator can change `shouldHaveShards` ([[Servers Databases and Roles]]).

## Refusals before a start

A start is refused with 409 and a code, before any task exists: `rebalance_in_progress`, `operation_in_progress` (another task adds, removes or leaves a server), `failover_in_progress`, `version_mismatch` (servers differ in extension version or PostgreSQL major), `cluster_inconsistent` (`kingres.check_cluster()` reports something that makes moving unsafe), `no_receiving_server`, `nothing_to_rebalance`. 503 `map_group_unavailable` while the map group is failing over. The same conditions are checked again before each move; one that stops holding stops the run (outcome `stopped`, `stoppedBy` `safetyRule`) instead of failing it. A run also stops when it has made more than three times the first plan plus ten moves, because something else keeps changing the placement.

A rebalance and a server operation (`server.add`, `server.remove`, `server.leave`, `server.failover`) exclude each other; the database enforces it. A failover first stops a running rebalance, and nothing resumes it afterwards: a person starts it again.

## Failures and retries

A failed move is tried again after 30 s times its failure count, up to three tries, while other buckets go on. A bucket that fails three times is given up and the run ends `failed` (the report is written first and the alert `taskFailed` carries the task). Skipped moves are in the report and are not failures: a group lost its lease, a group needs a synchronous standby that is not in sync, or the target disk is low (**the disk check was not verified on real servers**: no server reports its disk yet).

After a restart of `kingresd` or a change of the manager leader the new leader claims the task under a new epoch and settles a move left `running` through the extension (`resume_bucket_moves()`), never with its own SQL. A holder that lost the task's lease writes nothing. A call to `move_bucket` that has a record is not cancelled; the next holder waits for the live move.

## What a move does to standbys

A move changes who owns data, not where standbys are. The replication slot and subscription of a move are on the source and target primaries. A failover during a move fails and undoes it. `kingresd` writes `wal_level = logical` into the instances it creates; an instance created earlier needs a restart, and the start check says so.

## Reports

`GET /rebalance/reports` and `/rebalance/reports/{reportId}` (the id is the task id) list every run with placement before and after and the result of each move.

## Not verified on real servers

From the control-plane README: the free-disk check, the lease check for groups whose primary runs on another server (the leader knows only its own leases) and a leader change in the middle of a move (the tests restart the leader's `kingresd` but cannot move the map group). One narrow window remains by design: a process frozen between the guard's liveness check and its write on the socket longer than the idle timeout can issue a late call; the data stays correct and the report may miss that move.

## Sources

- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/api/openapi.yaml](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/docs/design/shard-phase4.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase4.md)
- [kingres/docs/design/shard-phase10.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/shard-phase10.md)
- [kingres/docs/reviews/2026-11-16-kingresd-rebalance.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-16-kingresd-rebalance.md)
- [kingres/docs/reviews/2026-11-16-kingresd-rebalance-fixes.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-16-kingresd-rebalance-fixes.md)
- [kingres/docs/reviews/2026-11-17-kingresd-stabilisation-and-rebalance-second-fixes.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-17-kingresd-stabilisation-and-rebalance-second-fixes.md)
