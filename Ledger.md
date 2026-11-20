# Ledger

`kingres_ledger` (version 0.3) puts ordinary PostgreSQL tables under ledger control. Every change to such a table is hashed and recorded in a hash chain of blocks, so that tampering can be detected later. This page describes the extension inside the database. Signing keys, publication and anchoring are on [[Ledger Signing and Publication]] and [[Ledger Anchoring]]; the independent checker is on [[The Verifier]].

## What the ledger guarantees, and what it does not

The ledger makes tampering **detectable**, not impossible. Anyone who can modify the database files, restore an old backup or replace the server binary can change data. What they cannot do is change it without the change being found by a verification against a digest that was stored outside the database.

- **The digest stored outside the database is the root of trust.** Nothing inside the database, `ledger_verify` included, can prove integrity on its own. An attacker who rewrites the whole chain consistently passes `ledger_verify` and is caught only by `ledger_verify_digest` with a digest exported earlier.
- **There is a window.** A committed transaction is covered by a digest only after it is placed in a block and a digest of that block has left the database. The background worker builds a block about every `kingres_ledger.block_interval` (10 seconds by default).
- The digests that `ledger_generate_digest` records in `kingres.ledger_digest` are not outside the database and are not a root of trust.
- The ledger does not prove what a row version meant, who is allowed to change a row, or that a change was authorised. The user name of a transaction is the role that ran the statement.

## Tables and modes

A table is put under control with `kingres.ledger_enable`. There are two modes:

- **Append-only** (the default): rows can only be inserted.
- **Updatable** (`ledger_enable(table, 'updatable')`): rows can be inserted, updated and deleted, and every old version stays provable. A history table `<table>_ledger_history` keeps each removed version.

Enabling is permanent, and so is the mode. There is no function that switches it off, and a table cannot change mode. Once a table is under control, `DROP TABLE` of it is rejected, and so are `DROP SCHEMA ... CASCADE` of its schema and `DROP OWNED BY` its owner. `DROP EXTENSION kingres_ledger` is rejected while any ledger table exists. `ledger_enable` is therefore not executable by PUBLIC.

Limits of this version: ordinary permanent tables in a user schema only, no generated columns, no partitioned or inheriting tables, no rules, no temporary or unlogged tables, and `TRUNCATE` is rejected in both modes.

## Using it

These calls are taken from the README of the extension:

```sql
SELECT kingres.ledger_enable('public.accounts');            -- existing rows are entered too
SELECT kingres.ledger_enable('public.inventory', 'updatable');
SELECT kingres.ledger_build_block();                        -- normally called on an interval
SELECT kingres.ledger_generate_digest();                    -- store the result OUTSIDE the database
SELECT * FROM kingres.ledger_verify();                      -- no rows when consistent
SELECT kingres.ledger_verify_digest('{...}');               -- a digest exported earlier
SELECT kingres.ledger_inclusion_proof('accounts', kingres.ledger_row_hash(a.*))
  FROM accounts a WHERE id = 1;
SELECT kingres.ledger_verify_proof(proof, digest);          -- uses only its two arguments
```

Write the row as `a.*`, not `a`. `ledger_enable` and the block builder need the READ COMMITTED isolation level.

For an updatable table, an `UPDATE` writes a `D` entry for the old version and an `I` entry for the new one. A `DELETE` writes a `D` entry. The old version goes to the history table.

## Installation

The library must be loaded at server start, then the extension is created as a superuser in each database:

```
shared_preload_libraries = 'kingres_ledger'
```

```sql
CREATE EXTENSION kingres_ledger;
```

The role that creates the extension owns its functions and tables and must stay a superuser. Without the library preloaded, `ledger_enable` refuses to run (SQLSTATE `KL003`). The extension lives in schema `kingres`. To upgrade from 0.2: `ALTER EXTENSION kingres_ledger UPDATE TO '0.3'` after loading the new library.

Settings named in the README: `kingres_ledger.block_interval`, `max_block_transactions`, `worker_timeout`, `lock_hold_limit`, `max_clock_skew`, `enable_batch_delay`, `enable_credit_limit` and `allow_manual_write` (superuser only, see the guard below).

## Blocks and the hash chain

- A trigger records an entry for every changed row version (transaction id, sequence number, row hash). The transaction is queued as pending.
- `ledger_build_block` computes each transaction's Merkle root and writes a block that links to the previous block by hash. Order inside a block is by transaction id, not commit order.
- Block-building workers (a launcher plus short-lived workers, started when recovery has finished, so a standby has none) call the builder on the interval. `block_interval = 0` switches them off. A call to `ledger_build_block()` or `ledger_generate_digest()` builds a block by hand at any time.
- The hash format is version 1: digests, proofs and block hashes made by 0.1 still verify. The format is written out in the README section "Hash format version 1".
- A hot standby can verify the ledger, check digests and build and check proofs; it cannot enable tables or build blocks.

## Verification functions

| Function | What it does |
|---|---|
| `ledger_verify()` | reads every ledger table and entry and returns one row per finding; none means consistent. It is meant for scheduled use. |
| `ledger_verify_digest(digest)` | checks a digest exported earlier against the chain |
| `ledger_verify_recorded` | a verification that is recorded in `ledger_verification` |
| `ledger_inclusion_proof`, `ledger_verify_proof` | prove that one row version is in the ledger; the proof is checked with its digest alone |
| `ledger_head`, `ledger_blocks_entries`, `ledger_block_preimage` | read-only functions that the publisher in `kingresd` uses to build tile logs |
| `ledger_status` | table counts, the last verification, worker state and the roles that can drop the database |

`ledger_head` and `ledger_blocks_entries` are not executable by PUBLIC. Grant `EXECUTE` to the service role of `kingresd`. They detect changed fields, wrong links or hashes, gaps, and rows that point above the head. They do not detect blocks removed from the end together with the rows that refer to them; a digest or signed checkpoint kept elsewhere does.

## The guard

The ledger tables (the nine `kingres.ledger_*` tables, plus the three of client signatures) can be written only by the code of the extension. The rule in the README is: no statement that a role can issue writes a ledger table, whatever the role inherits or owns, except through the public functions doing what they are documented to do, and except a superuser acting as itself with `kingres_ledger.allow_manual_write` set, which leaves a record. Members of `pg_write_all_data` and `pg_maintain` cannot write or lock them either. A role that is not a superuser may call a lock-taking function of the ledger only as a statement of its own, not in a transaction block.

Protections against switching the ledger off (event triggers and a hook in the library) stop mistakes and ordinary privileged use. They are not a security boundary against someone who edits catalogs directly, disables event triggers, removes the library from the configuration or changes files. The README lists every known way. One is stated plainly: a database can be dropped together with its ledger by every role that has the privileges of its owner or can `SET ROLE` to it, and nothing inside the database prevents that. `ledger_status` lists such roles.

## Client signatures

A client can sign the rows it writes, so that the entry shows that the holder of a key wrote it. An attestation is an Ed25519 signature over one ledger entry of one row version in one chain. The server never signs for a client and never sees a private key.

Objects, all ledger tables of the extension itself: `ledger_client_key`, `ledger_client_key_revocation`, `ledger_attestation`. Functions: `ledger_client_key_register(public_key, role_name, label)`, `ledger_client_key_revoke(key_id, reason)`, `ledger_attest(relation, row_hash, op, key_id, nonce, signature)`, `ledger_attestation_message(...)` and `ledger_set_signature_policy(relation, policy)`.

Workflow: read `chain_id` and `table_id`, compute the row hash from the data the client holds (with `kingres-verify row-hash` or its own implementation), write the row, and in the same transaction call `ledger_attest`. An `UPDATE` of an updatable table needs two attestations.

Policy: a table can be switched from `optional` to `required`, never back. With `required`, a transaction that leaves any entry without an attestation fails at `COMMIT` or `PREPARE TRANSACTION` with `KL010`. The switch waits for the open writers of the table. The policy is not covered by a hash: a superuser who edits the catalog can switch it back, and what was written meanwhile is not found by `ledger_verify`. The client must recompute the row hash itself and must not sign a hash that the server returned without doing so.

## Status and open items

- Phase 6 (the ledger) is done at 0.2. Phase 7 (signing, anchoring, publication, aggregate digest) is designed in `ledger-phase7.md`; its extension work in 0.3 is the read functions and client signatures.
- The guard was reviewed seven times. The last review found that it holds in every form tried on both majors. The latest fixes (a role that is not a superuser calls a lock-taking function only as a statement of its own) have not been reviewed yet.
- Client signatures had two reviews. The second could not commit an unattested entry after a switch to `required` in any sequence it built, and judged that the policy can be relied on and that the code needs no further review.
- `ledger_verify` does not verify client signatures; the standalone verifier does.
- Server signatures, anchoring and the aggregate digest are in `kingresd`, not in the extension. See the other pages and the status of phase 7 on [[Status and Roadmap]].

See also [[Security Model]] and [[Configuration]].

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_ledger/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-mvp.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-0.2.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/ledger-phase7.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0013-ledger-tables-and-anchoring-first.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingres-ledger-0.3-guard-seventh-and-client-signatures.md
- https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/reviews/2026-11-18-kingres-ledger-0.3-client-signatures-second.md
