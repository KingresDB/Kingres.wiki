# Ledger Anchoring

**Warning: until the open high finding is fixed, treat nothing as anchored.** The review of the wiring of anchoring into `kingresd` (2026-11-20) found that a hundred OpenTimestamps records that wait for a block header stop every other record of every target from being anchored. This is being fixed. It also found five medium defects, listed below.

## What anchoring is

An **anchor** is evidence that the digest of an aggregate checkpoint existed at a time that an outside party vouches for. What is anchored is the aggregate checkpoint of a database (see [[Ledger Signing and Publication]]). It commits to every chain of the database and to every earlier round, so one anchor covers everything before it. TSA and OpenTimestamps receive the SHA-256 of the checkpoint text. A WORM target stores the full signed note. Anchoring runs every `anchor.intervalSeconds` for each database whose latest aggregate checkpoint is newer than the last anchored one, and on demand (`anchorLedgerNow`). Only the latest checkpoint is anchored.

Anchoring shortens the window in which an attacker could rewrite history unnoticed. It does not make the cluster tamper-proof.

## Target kinds

| Kind | What it is | Notes from the documents |
|---|---|---|
| `worm` | an S3-compatible object store with Object Lock | credentials are write-only (`accessKeyId`, `secretAccessKey`, optional `sessionToken`) and are never returned; a target may instead name `credentialsPath` |
| `tsa` | an RFC 3161 time-stamp authority | needs a `caBundlePath` against which the token is checked; tested against local fakes only |
| `ots` | OpenTimestamps (calendars and Bitcoin headers) | tested against local fakes only; without a `headerSource` a calendar's answer is only a claim, shown as `submitted` and never counted as anchored |

Targets are managed through the REST operations `listLedgerAnchorTargets`, `createLedgerAnchorTarget`, `getLedgerAnchorTarget`, `updateLedgerAnchorTarget`, `deleteLedgerAnchorTarget` and `testLedgerAnchorTarget`. Records are managed with `listLedgerAnchors`, `retryLedgerAnchor` and `downloadLedgerAnchor` (formats `json`, `tsr`, `ots`). Outgoing requests go to the configured host and port only, follow no redirect and use no proxy.

## What "anchored" means

A record is anchored only when the library of its kind returned a receipt whose evidence its own parser reads back. The time means different things per kind:

- WORM: the store's `Last-Modified`, the store's word.
- TSA: the token's `genTime`, the authority's word, within its accuracy.
- OpenTimestamps: "no later than" the miner's time of the Bitcoin header, an error of the order of hours.

None says that the checkpoint is the latest or that no other history was anchored.

## Alerts

`ledgerNotAnchored` (info, or warning when `anchor.required`), `ledgerAnchorBehind`, `ledgerAnchorFailed` and `ledgerAnchorConflict`. An operator should keep at least one anchor in a different administrative domain, and run a monitor (`kingres-verify monitor`) so that a rollback is seen even if every target is silent.

## Verification by an auditor

The standalone verifier re-checks anchors from the auditor's own inputs (`kingres-verify anchors`): a time-stamp token against the certificates the auditor pinned, an OpenTimestamps proof against a Bitcoin header the auditor supplies, and a WORM object that the auditor fetches again. Without those inputs the result is status 3 (could not check), never success. See [[The Verifier]].

## Open items (from the review of 2026-11-20)

- High, being fixed: a hundred OpenTimestamps records waiting for a block header stop every other record of every target from being anchored.
- Medium: a real restore of the system database has no way back to signing; the credentials of a target reach the other holders only once; one target that hangs holds up the whole pass; the last step does not check again that the evidence is of its own checkpoint; one wrong answer of a group retires a real chain for good.
- The "anchored" outcome through the Bitcoin header source could not be shown without a library change; the claim path is tested up to `claimed`.
- The verifier's anchor checks have not been reviewed yet.

The Ledger page of the console has an anchoring tab (targets, their test, the records and the evidence); see [[Web Console]].

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-phase7.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/verifier/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/api/openapi.yaml
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-20-kingresd-anchoring-wiring-and-publication-fixes.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingresd-anchoring-libraries-fifth.md
