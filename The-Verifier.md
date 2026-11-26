# The Verifier

`kingres-verify` is a standalone command-line verifier for the ledger (see [[Ledger]]). It checks digests, inclusion proofs, exported block headers, signed checkpoints, tile logs, aggregate digests, bundles, client signatures and anchors **without trusting the database**. An auditor runs it on their own machine with files obtained earlier. It is an independent second implementation of hash format version 1, written from the documentation, and it is checked against fixtures from a real server.

It uses the Go standard library only (no third-party modules), so that an auditor can read all of it and build it with one command.

## Build

```
cd kingres/verifier
go build -o kingres-verify ./cmd/kingres-verify
```

Go 1.27.3 or later. `go test ./...` needs no database.

## The release key

The release files of `kingres-verify` (the binaries, `RELEASE` and `SHA256SUMS`) are signed: `SHA256SUMS.note` is a signed note over `SHA256SUMS`, made with the project's release key. The key is Ed25519, key name `kingres-verify-release`, held by the project owner:

```
public key:  bbwi8vQotQ8amSyMOM70mk1Q+JSSD2gmbBDxnYiTma0=
key string:  kingres-verify-release+dc5771ec+AW28IvL0KLUPGpksjDjO9JpNUPiUkg9oJmwQ8Z2Ik5mt
fingerprint: 81ac03cf18cf327bcdb757473e71851ec1d8c19eb6d6a8f33a08cb2574bcffd5
```

Check the files before you run anything, with a verifier you already trust (a build of your own, or one from an earlier release):

```
kingres-verify release verify --sums SHA256SUMS --note SHA256SUMS.note \
    --key kingres-verify-release+dc5771ec+AW28IvL0KLUPGpksjDjO9JpNUPiUkg9oJmwQ8Z2Ik5mt \
    --binary kingres-verify-linux-amd64
```

The line you want is `VERIFIED`. The same values are printed in [kingres/verifier/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/verifier/README.md) ("The release key"); do not trust a key that is not in both places. The key has no expiry date; if it is ever replaced, the new key is announced on this page and in the README before a release is signed with it.

## What it can and cannot prove

It verifies what is in the files you give it, nothing else.

- The digest must be obtained and kept outside the control of the database. A digest read from the database you are checking proves nothing.
- A proof shows that an entry with a given `row_hash` and `table_id` is in the ledger. To learn that a row you hold is in the ledger, recompute its row hash from your own data (`row-hash`) and give it to `proof --row-hash` with `--table-id`.
- It does not prove that a row was not changed later in the table, that no other rows exist, or anything about transactions not yet in a block covered by a digest.
- Block times are the server's clock; they are evidence only against an external anchor.
- `checkpoint` without `--state` shows that a checkpoint is signed by a key you trust, not that it is the latest one.

## Exporting from a database

```
psql -X -At -c "SELECT kingres.ledger_generate_digest()" > digest.json
psql -X -At -c "SELECT kingres.ledger_inclusion_proof('app.accounts', kingres.ledger_row_hash(a.*)) FROM app.accounts a WHERE id = 1" > proof.json
```

Store the digest where the operators of the database cannot change it.

## Commands

| Command | Purpose |
|---|---|
| `proof` | verify an inclusion proof against a trusted digest: `kingres-verify proof --proof proof.json --digest digest.json [--table-id N] [--row-hash HEX] [--op I\|D\|any]` |
| `row-hash` | compute the row hash from your own data: `kingres-verify row-hash --table-id N --columns columns.json` |
| `digest-chain` | check that several digests of one chain are mutually consistent |
| `blocks` | recompute the hashes of an export of block headers: `blocks --blocks blocks.jsonl (--digest digest.json \| --chain-id HEX)` |
| `trust init`, `trust show`, `trust follow` | make, inspect and follow the trust file |
| `checkpoint` | verify one signed checkpoint of a chain or aggregate log; with `--state` it also proves from tiles that it extends the one you recorded |
| `consistency` | check a consistency proof between two checkpoints |
| `aggregate` | verify an aggregate digest |
| `proof --bundle`, `bundle verify`, `bundle fetch` | verify or download a bundle of a publication |
| `monitor` | poll a publication, keep the last checkpoint seen and detect a rollback or fork |
| `attestation` | verify a client signature on a row against a digest or bundle |
| `anchors` | verify the anchors of an aggregate checkpoint (WORM, RFC 3161, OpenTimestamps) |
| `version`, `--help` | version and usage |

A publication source (`--source`) can be a directory, a `.tar.gz` file or an `https://` address (plain `http://` only for loopback). Example from the README:

```
kingres-verify checkpoint --trust trust.json --log chain:<id>[:e<N>]|aggregate:<id> [--source DIR | --note FILE] [--state FILE]
```

Proofs are for one entry with the operation `I` (inserted) or `D` (removed). `--op I` or `--op D` makes the expected operation your explicit choice.

## Worked example: is this row in the ledger

1. On the server, export a digest and keep it outside the database: `psql -X -At -c "SELECT kingres.ledger_generate_digest()" > digest.json`.
2. From your own copy of the row, build `columns.json`: one object per non-NULL column in column order, with `name` and `send_hex` (the hex of the type's binary send form; for example `encode(int4send(id), 'hex')` after `SET client_encoding = 'UTF8'`). The table id is `SELECT table_id FROM kingres.ledger_table WHERE relid = 'app.accounts'::regclass`.
3. `kingres-verify row-hash --table-id N --columns columns.json` prints the row hash (64 hex characters).
4. Later, export a proof from the server (`kingres.ledger_inclusion_proof(...)`, see above) and run `kingres-verify proof --proof proof.json --digest digest.json --table-id N --row-hash HEX --op I`. A digest of the same block as the proof or later is needed; an older digest fails at the step `chain-walk`.

Exit status `0` and the word `VERIFIED` mean the entry is in the chain the digest commits to. Per the README, only `checkpoint` and `consistency` can end with status 3, and only `checkpoint --state` with status 4.

## Exit statuses

| Status | Meaning |
|---|---|
| 0 | everything that was asked for was verified |
| 1 | a verification failed, or a file has a form it must not have |
| 2 | usage or input error, or the result could not be written |
| 3 | incomplete: the publication does not contain something that was asked for. Treat it as an alert, never as "probably fine": a publisher that hides a fork can withhold the tile that would show it. |
| 4 | a fork or rollback was found and the conflicting checkpoint could not be saved |

`--json` prints one JSON object instead of text, with the same status. Text from the inputs is escaped so that no input can forge a line of output.

## What it does not trust, and its stored state

- It trusts only the trust file that **you** made from a key you obtained outside the cluster. A key that is revoked or outside its validity window is not used for new checkpoints. `max_tree_size` retires a key at a known size.
- With `--state FILE` it keeps the last verified checkpoint so that a rollback or fork is found. The file holds only what was verified, the whole path of its directory must be private, and a lock stops two runs from writing at once.
- Key events from the publication are verified under your trust file before they narrow it. A key revoked by a verified event vouches for nothing.
- Anchors: the evidence file is the cluster's claim and nothing in it is believed. Each kind is checked from your inputs (`--worm-url`, the `tsa_roots` of your trust file, `--btc-header HEIGHT:HEX`). Without that input the result is status 3.

## Status

The verifier was reviewed in many rounds. The reviews of the earlier steps ended on the reviewer's advice after the eighth, with no input found that makes it report something it did not verify. The review of the publication and client signatures found no input that accepts a wrong checkpoint, tile, proof or signature (about 52 000 single-bit changes of a bundle, some 5 000 Ed25519 edge cases, a property test of the proofs against an independent implementation) and four medium defects. Those are fixed, each with a test, and **not reviewed again**. The anchor checks and the check of client signatures are not reviewed yet either. See [[Status and Roadmap]], [[Ledger Signing and Publication]] and [[Ledger Anchoring]].

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/verifier/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_ledger/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-phase7.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-19-kingres-verifier-publication-and-client-signatures.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingres-verifier-seventh-fixes.md
