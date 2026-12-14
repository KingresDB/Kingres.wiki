# Benchmark and Chaos Tooling

**Release 0.5.0 (2026-12-15) publishes no performance figure and no comparison with PostgreSQL and Patroni.** The tooling of phase 17 is built, but the benchmark, chaos and failover campaign has **not been run**. A later figure will say that it comes from one developer machine under WSL2, not dedicated hardware ([ADR 0082](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0082-the-comparison-campaign-of-0-5-0-runs-on-the-developer-machine-and-every-figure-says-so.md)). This page describes what exists. Do not read any number in the other pages as a benchmark; the figures of change data capture on [[Change Data Capture]] are trial figures of one runner, and the figures in the work log of the warm-up ([[Memory and Warm-up]]) are single-machine measurements.

## What is built

- `kingres/bench` and the command `kingres-bench`: the orchestrator `campaign-run.sh`, the failover tables (`failover.sh`), the bucket-move measurement (`w7-move.sh`), the system scripts for PostgreSQL, PostgreSQL with Patroni and the two KingresDB systems as containers on one docker network, the workloads W1 to W6, the commands `kingres-bench failover-run` and `campaign-report`, and the single-instance scripts of the warm-up measurements of phase 20 (`single.sh`).
- The honesty rules of the design ([design](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/benchmark-chaos-phase17.md), section 4): no figure without the setup that produced it, every figure with its spread, the same settings on every system (checked by a settings gate), correctness before speed, no run dropped, no "TPC" claim, the limits of a run printed with it, and a baseline configured as its own documentation recommends.
- The tooling is **not part of any package or image**.

## The go-ahead gate

No benchmark, chaos, failover or campaign script starts a system, a cluster, a load or a fault unless the owner's go-ahead file exists. A dry run only lists the cells. The campaign waits for the owner's permission, so nothing of it ran for 0.5.0.

## What is not known

There is no KingresDB figure for throughput, latency, scaling over servers, the time of a failover or the cost of a bucket move, and no comparison with PostgreSQL with Patroni. The one defect that preparation found, a primary whose postmaster was killed and stayed down (finding F-1), is fixed in 0.5.0 ([[High Availability]]).

## Sources

- [kingres/docs/design/benchmark-chaos-phase17.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/benchmark-chaos-phase17.md)
- [kingres/bench/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/bench/README.md)
- [kingres/bench/harness.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/bench/harness.md)
