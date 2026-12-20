# Credential Store

Since release 0.4.0 (2026-12-12) KingresDB keeps the secrets of other systems in one **credential store**: the access key of an object store, the key of an encrypted backup repository, the login of another PostgreSQL server, the replication password of a live transfer, and the bind password of an LDAP rule. KingresDB uses these secrets without a person, so it must hold them. This page says what protects them, what does not, and what you do. The guide is [credential-store.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/credential-store.md); the decision is [ADR 0067](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0067-one-credential-store-sealed-per-server-and-bound-to-where-a-secret-may-be-sent.md). Related pages: [[Security Model]], [[Backup Restore and PITR]], [[Live Transfer]], [[Upgrades]].

## The kinds

| Kind | Used by |
|---|---|
| `backup.s3` | the access key of an S3-compatible repository ([[Backup Restore and PITR]]) |
| `backup.repokey` | the key of an encrypted repository |
| `transfer.connection` | the login of another PostgreSQL server ([[Live Transfer]]) |
| `transfer.role` | the replication password of a transfer |
| `ldap.bind` | the stored bind password of an LDAP rule (since 0.3.1) |

## What protects a secret, and what does not

Read this before you store anything.

- Each server seals every secret it holds under **a key of its own**. The key is made by the server, is never sent to another server and is never in the system database.
- With the default key file (`/var/lib/kingres/secrets/store.key`) the key lies **on the same disk as the sealed files**. The sealing then protects a **copy of the files** (a base backup, a support bundle, a copy of the system database, a stolen disk image taken without the key). It does **not** protect against a person who can read both as the service user, and not against a file backup of the whole data directory, which takes the key with the files.
- A key file that you provide from outside the data directory also protects the whole-directory backup and the stolen disk. It protects nothing more against `root`.
- **A database superuser can read the store.** The instances and the control plane run as the same operating-system user, so a superuser, or a member of `pg_read_server_files` or `pg_execute_server_program`, can read the key and the sealed files. The roles that KingresDB makes never hold those rights; the alert `secretReadableByDbRole` names every other role that does, once an hour. A separate operating-system user for the instances is not planned.
- **Root on the host reads everything.** The files are unlinked, not overwritten: keep `/var/lib/kingres` on an encrypted volume.
- A server that is **removed** keeps what it held until its store is wiped. KingresDB wipes it when it can reach it, and raises `secretRotationDue` for each secret that the server held. The reminder is not the control: **change the secret at the external system** and then confirm it (`kingres-cli secret confirm-rotated <secret> --server <id>`).

**Binding.** Every secret carries, inside its sealed file, the place it may be sent to (endpoint and bucket, host, port, database, user and certificate authority, LDAP servers and DNs). Whoever uses a secret compares that binding with what it is about to do, every time; a secret entered for one place is never sent to another (`secretBindingMismatch`). Moving a repository or a connection is a new secret, entered again.

**Only the manager leader pushes,** and only to the servers of the secret's audience. A server never asks another server for a secret: there is no such call, and no REST call returns a secret or anything derived from one (every answer is `Cache-Control: no-store`).

## Where the key lives

`secrets-key-file` in the config file (the setting `secrets.keyFile`) names a key file that you provide. It is read from the config file only, never from a flag or an environment variable, and never made by the product: if it is missing, every secret on that server is `unreadable` and tasks that need one pause. It holds 32 random bytes, mode `0600`, owned by the service user (a file of root with mode `0640` in the group of the service is accepted, as a systemd credential or a mounted Kubernetes Secret looks). A key manager of your own (KMS, Vault transit) is not built in.

To move from the default key file to your own: put a key file that holds the old and the new key at `secrets-key-file`, run `kingres-cli secret rekey <server>`, drop the old key from your file, and delete `<data-dir>/secrets/store.key` (while it is there the check raises `secretSurroundingsUnsafe`). Replace your key file atomically (`mv` over the old one).

**Restart every instance of a server before `secret rekey` or a new `secrets-key-file`** after an upgrade of the package. The library `kingres_ldap_password` is loaded once, when an instance starts, and an instance started before the upgrade still reads only the old key source. `kingresd` refuses the rekey ("instance N still runs an older kingres_ldap_password library: restart the instance first"), and with a `secrets-key-file` it holds only the stored LDAP bind password on that server until every instance runs the current library. See [[Upgrades]].

## What you see and do

`kingres-cli secret list` and `secret show <id>` (and the tab "Stored secrets" of the Security page) show the kind, the owner, the audience, the active and staged generation, a random version, who changed it and when, when it was last used, and the state on every server: `ok`, `behind`, `missing`, `unreadable`, `bindingMismatch`, `staged` or `unreachable`. No answer shows a secret.

The audience decides which servers are listed: every server for an LDAP or a backup secret, and only the servers that host an instance of the map group for the login of a transfer connection, the replication password of a transfer and the login of a mirror source (`cdc-source`). In a cluster of three servers whose map group runs on two, those secrets therefore show two servers; that is expected, not a missing server.

- `secret discard <id>` drops a staged generation that was not activated.
- `secret rekey <server>` moves one server to a new root key (a task); a crash in the middle leaves both keys and the next run finishes.
- `secret confirm-rotated <id> [--server <id>]` clears the reminder of a removed server.

## Rotation, deletion, backup and restore

- **Rotation is two-phase.** The new value is staged on every server of its audience; it is checked against the real system (a probe object in the bucket, a login to the other server); then it is activated, with no restart. A failed check leaves the old value in force.
- **Deletion** writes a tombstone to every server; a secret that a repository, connection or rule still references is not deleted.
- **A backup of KingresDB never contains the store.** A file backup of `/var/lib/kingres` is yours and does take the key with the files unless you provide the key from outside.
- **A restored or cloned cluster has no secrets.** The alert `secretMissing` is raised, tasks that need a secret pause with `credential_missing`, and each owner must be entered again. There is no export of the store. The one secret that cannot be re-created is the key of an encrypted backup repository: keep the recovery sheet.
- **A lost key** is never replaced silently over files that it would make unreadable: the secrets are marked `unreadable`, the old files are moved aside and the leader pushes them again.

## Pushing to another server

A live transfer hands the replication password to the target in the connection string of a subscription, so it lands in the target's catalog, WAL and backups, and possibly its log. KingresDB narrows this (a connection that does nothing else, statement logging switched off for a superuser login, a short-lived role bound to the target address and rotated after the copy phase), and requires acknowledgements; see [[Live Transfer]].

## Alerts and metrics

`secretMissing`, `secretBehind`, `secretUnreadable`, `secretBindingMismatch`, `secretRotationDue`, `secretSurroundingsUnsafe`, `secretKeyLocationWarning`, `secretReadableByDbRole` ([[Monitoring and Alerts]]); metrics `kingres_secret_*`.

## Sources

- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/credential-store.md
- https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/credential-store-040.md
