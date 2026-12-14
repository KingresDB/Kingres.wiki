# Architecture System Context

Chapter 3 of the arc42 structure ([[Architecture]]), and level 1 of the C4 model: the system as one box, the people and the systems around it.

## Diagram

```mermaid
flowchart TB
    admin["Administrator<br/>creates and runs a cluster"]
    dev["Application and client<br/>SQL over the PostgreSQL protocol"]
    auditor["Auditor<br/>checks the ledger offline"]
    monitor["Monitoring system<br/>Prometheus scrape"]
    kingres["KingresDB cluster<br/>PostgreSQL with extensions, kingresd, web console"]
    anchors["Anchoring targets<br/>WORM store, RFC 3161 authority, OpenTimestamps"]
    mirror["Mirrors and monitors<br/>copy the published checkpoints"]
    upstream["Upstream PostgreSQL source<br/>REL_18_7 and REL_19_0"]

    admin -->|"web console and REST API, HTTPS or HTTP"| kingres
    dev -->|"PostgreSQL protocol"| kingres
    monitor -->|"GET /metrics with a token"| kingres
    kingres -->|"signed note, time-stamp request, calendar submission"| anchors
    kingres -->|"publication listener, plain HTTP or TLS"| mirror
    auditor -->|"reads the publication, queries a digest"| kingres
    auditor -->|"checks anchors with pinned inputs"| anchors
    upstream -.->|"merged by hand at a release of PostgreSQL"| kingres
```

## Neighbours

| Neighbour | Interaction | Notes | Source |
|---|---|---|---|
| Administrator | Web console and REST API on the panel port (default `127.0.0.1:8091`; plain HTTP unless `tls-cert-file` and `tls-key-file` are set); first run uses a one-time setup token | Accounts are PostgreSQL roles; a role hierarchy decides what an administrator may do | [ADR 0015](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md), [control-plane README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md) |
| Operator files | An administrator uploads and downloads CSV files of one table and zip archives of one database through the REST API (off until the cluster setting `dataTransfer.enabled` is on; TLS needed). The server stages them as encrypted files and runs the transfer as the role that asked | An uploaded archive is treated as hostile input | [ADR 0027](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0027-transfers-are-staged-encrypted-files-run-as-the-requesting-role.md), [[Operations]] |
| Application or client | Ordinary PostgreSQL connections to any server; optionally through the client entry point of `kingresd`, which forwards to the primary of the group without reading SQL | The entry point is off unless `client-listen` is set | [control-plane README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md) |
| Auditor | The standalone verifier (`kingres-verify`) reads digests, proofs and the published logs and trusts only what the auditor pinned | Without the pinned inputs the result is "could not check", never success | [verifier README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/verifier/README.md), [[The Verifier]] |
| Monitoring system | `GET /metrics` in the Prometheus text format; needs a stats-role session token or the configured `metrics-token` | No metrics store is bundled | [ADR 0020](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0020-no-bundled-metrics-store.md), [control-plane README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md) |
| Anchoring targets | `kingresd` sends the signed aggregate checkpoint (WORM) or its SHA-256 (TSA, OpenTimestamps) to targets chosen by the administrator | Target kinds are `worm`, `tsa` and `ots`. The RFC 3161 and OpenTimestamps paths were tested against local fakes only | [[Ledger Anchoring]], [ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/ledger-phase7.md) |
| Mirrors and monitors | Anyone may fetch the published checkpoints, tiles, entry bundles, events and key ring from the publication listener, which has no authentication | Off unless `ledger-publication-listen` is set | [[Ledger Signing and Publication]], [control-plane README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md) |
| Upstream PostgreSQL | The fork is based on a PostgreSQL release tag and takes minor releases by a documented procedure | KingresDB is not endorsed by the PostgreSQL project | [upstream-sync.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/upstream-sync.md), [releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md) |
| Operating system | systemd unit `kingres.service`, files under `/opt/kingres`, `/etc/kingres`, `/var/lib/kingres`; or a container | See [[Architecture Deployment]] | [packaging README](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md) |

## What is outside the system

- A network time source: the control plane measures and reports the clock difference between servers but does not set the system clock ([architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md), "Phase 13").
- External key custody: the ledger signing key lives in a file of `kingresd`. An external signer is named in the design as an option and is not described as built here ([ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/ledger-phase7.md), section 3.2.3).
- A global consensus layer: a multi-node ledger with consensus (witnesses and a notary of checkpoints) and atomic visibility of distributed transactions are phase 8, released in 0.4.0 and off by default; neither is a global snapshot ([[Atomic Visibility]]).

The inner structure is on [[Architecture Containers]].

## Sources

- [kingres/docs/architecture.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/architecture.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md)
- [kingres/docs/design/ledger-phase7.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/ledger-phase7.md)
- [kingres/verifier/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/verifier/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [kingres/docs/dev/upstream-sync.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/upstream-sync.md)
- [kingres/docs/dev/releases.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/dev/releases.md)
