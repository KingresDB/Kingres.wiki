# Adopting a Database

Since release 0.4.0 (2026-12-12; issue 59, REST contract 0.46.0) the control plane can **adopt** a database that SQL made. The control plane keeps the settings of a database (sharding, the ledger mode, durability, the approximate aggregates) in a row of its own system database, written when the database is made with `POST /databases`. A database that SQL `CREATE DATABASE` made, or that was restored with `pg_restore --create`, has no such row, so the approximate aggregates, the ledger of a table and the settings of durability answered 409 for it. Adoption writes the row for a database that already exists. The other way, to make the database through the control plane and restore the dump into it, stays valid ([[Migrating from PostgreSQL]]). The guide is section 18 of the [operator guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md).

## What adoption does and does not do

It registers the database and writes a record of how it came under control (`Database.adoption`). It moves, copies, rewrites and drops no data, and **it creates no database on any server**: a database that SQL made exists on the server where the statement ran, and where it is missing it stays missing (the check `missing_on` says so). Only if you ask does it install the ledger extension, change the owner or set the durability. It never turns sharding on (use `PATCH /databases/{name}` afterwards) and never installs the analytics extensions. **There is no way back in this release:** the registration is removed only by dropping the database through the control plane.

## Look first

The Databases page shows a band "Databases not managed by the control plane" with an **Adopt** button for an administrator; `kingres-cli database unmanaged` lists them. The dialog, or `kingres-cli database adopt-check DB` (exit status 7 when the database cannot be adopted; `GET /databases/{name}/adoption`), runs **26 checks** on every server and changes nothing. Each check has a code, a severity and a text that says what to do.

- **Refusals** stop the adoption: a name that no operation can handle (rename it first); the private database of an import, a clone or a transfer; a database that accepts no connection; a sharding catalog (`kingres_shard` is installed: use the database import); a schema `kingres` that no extension of KingresDB owns, or an extension schema that cannot be trusted; a refused extension of the registry; an owner that does not exist on every server; a database that exists with objects of its own on more than one server; a ledger that is older than the library, that has the chain of another database of the cluster, whose own verification reports problems, or that is not the same on every server; and an event trigger that no extension owns and that is not safe to keep.
- **Warnings** need their code in `acknowledge` (the dialog has a box for each): an owner that is a superuser, event triggers of a superuser's function in the closed schema of an extension, an extension that the registry does not list, functions, operators or types in the schema `public` that no extension owns, and a `synchronous_commit` of the database that is none of the three levels.
- **Information:** the locale, the servers where the database is missing, the cost of the ledger, the number of sessions and the size.

## The ledger

`ledger.mode: optIn` installs `kingres_ledger` in the database on every server that has it. The chain starts then, with a new identity; no table is put under ledger control (do that per table). The extension adds event triggers, cannot be removed once a table is under ledger control, and a database that has it **cannot be cloned or gone back to a snapshot** ([[Clone and Snapshots]]), so back the database up first ([[Backup Restore and PITR]]). A database that already has the ledger extension (it came from KingresDB) is adopted with its own chain, which is never replaced, and the mode must be `optIn`.

## The task

`database.adopt` has the steps "Check the database again" (the preflight runs again: it is a statement about a moment), "Change the owner", "Install the ledger", "Set the durability" (each only if asked) and "Register the database", which is the commit point. A cancel before it leaves what was done and registers nothing. The adoption gives way: it is refused (409 `operation_in_progress`) while a failover, a change of servers, a restore, a rebalance or an upgrade is unfinished, and a failover is never refused for an adoption. The audit event is `adoptDatabase`, also when the request is refused. `kingres-cli database adopt DB ...` starts it.

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md (section 18)
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/migrate-from-postgresql.md
