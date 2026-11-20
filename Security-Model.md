# Security Model

This page summarises how KingresDB authenticates users and servers, what protects secrets, and what the ledger does and does not guarantee. It states the design and the review findings the README reports; it is not a certification. There has been no release, and several security-relevant parts are fixed but not reviewed again; see [[Status and Roadmap]]. To report a vulnerability, read [SECURITY.md](https://github.com/KingresDB/Kingres/blob/kingres-18/.github/SECURITY.md).

## Accounts and roles

- A panel account is a PostgreSQL role, authenticated by PostgreSQL. There is no separate user store ([ADR 0015](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md)). Cluster permissions are membership in four built-in roles with the hierarchy `kingres_admin` > `kingres_ops` > `kingres_readonly` > `kingres_stats`.
- Roles are synchronised to every server with their SCRAM-SHA-256 verifiers, never with plain passwords. Passwords reach PostgreSQL as verifiers computed in `kingresd`.
- LDAP and OIDC are not supported in the first release.
- Every administrative action through the REST API is written to an audit log; the audit file and the `kingresd` log never contain statement text, passwords or tokens.

## The REST API

Every operation passes one guard, in this order: node-state gating (while uninitialized only `/healthz`, `/readyz` and `/setup/*` work), a cross-site check, a rate limit for operations without a session, authentication (a bearer token, a session cookie, or the one-time setup token), a CSRF check for cookie sessions on state-changing requests, the role check against `x-required-role` in the contract, and validation of query parameters. The minimum role of each operation comes from a table generated from `openapi.yaml`. Login attempts are rate limited per client address and per user name. Security headers are set on every response, and the console is tested under a content security policy.

The first setup of a node needs a one-time setup token written to `<data-dir>/setup-token` (owner-only); only the file name is logged. Setup from another machine is refused unless `allow-remote-setup` is set, and the token is still required. The panel listens on loopback by default; for other addresses use TLS. See [[Configuration]].

`/metrics` needs a stats-role session token or the bearer token set in `metrics-token`.

## Servers trust each other by certificates

Creating a cluster creates a certificate authority for it (ECDSA P-256). Each server gets a certificate; certificates renew automatically and can be revoked. Private keys never leave the server that generated them. Server-to-server traffic uses an internal HTTP API with mutual TLS on its own port. That API authenticates by client certificate only, checks the revocation list, authorises by a fixed table of which calls a peer may make, and never executes a path, a program name or SQL text taken from a request, except one statement-execution call that only the leader may make and that is logged with its length and hash. Connections between servers for sharding use the server certificate and no password.

The key of the certificate authority is held by one server. After a failover of the leader the new leader raises a critical alert until the operator restores the key from the old leader's backup (the key is not escrowed). See [[High Availability]].

## Service credentials

`kingresd` runs `initdb`, `pg_ctl` and the instance as the unprivileged user `kingres`. Its service role is a superuser with a SCRAM password in `<data-dir>/service-credentials` (mode 0600); service connections use the instance's unix socket, so the password is not sent over TCP. The systemd unit runs with `NoNewPrivileges`, an empty capability set, `ProtectSystem=strict`, a system-call filter and other restrictions ([[Installing and Packaging]]). A cold copy of `/var/lib/kingres` holds the certificate authority key and the service credentials and must be treated as a secret.

## Ledger secrets

The private signing keys of the ledger are encrypted files (PBKDF2-HMAC-SHA256 and AES-256-GCM) in `ledger-keys-dir`, mode 0600 in a 0700 directory. The passphrase comes from a file, never from the environment or the command line. The review of the key handling found no way for a secret to reach a log, an answer or a stored row ([[Ledger Signing and Publication]]). Back the keys up off the cluster, separately from the passphrase.

## What the ledger guarantees and what it does not

The ledger detects changes to history; it does not prevent them by a privileged user. The extension guards its own tables so that only its own code writes them (a role with inherited privileges of the owner, or a member of `pg_write_all_data`, cannot insert), and reviews tested this in many forms. Limits the README states plainly:

- A database can be dropped with its ledger by every role that has the privileges of its owner or can `SET ROLE` to it. Nothing inside the database prevents that; `ledger_status` lists such roles.
- Tamper evidence outside the database needs the signed publication and the anchors. The anchoring has an open high finding; **until it is fixed, treat nothing as anchored** ([[Ledger Anchoring]]).
- The publication of the ledger is not to be relied on until its fixes are reviewed ([[Ledger Signing and Publication]]).
- The standalone verifier does not trust the database: it checks checkpoints, proofs, bundles, client signatures and anchors against keys and certificates the auditor pins ([[The Verifier]]).

## Sharding and security

The sharding extension forces fixed session settings on the connections it opens to other nodes, and the review of phase 2b found and fixed a case in which a role that was not a superuser could plan nested statements without routing. A function of a non-superuser role, reached through a domain or operator of a table, ran as a superuser during the online copy of `create_distributed_table_concurrently`; it was fixed so that the call refuses such a table. See [[Sharding]] and [[Sharding Table Lifecycle]].

## Reporting

Report a vulnerability privately through the Security tab of the repository (see SECURITY.md). Do not open a public issue for it. A vulnerability in PostgreSQL itself goes to the PostgreSQL security team.

## Sources

- [kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/README.md)
- [kingres/docs/design/control-plane-3.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/docs/design/control-plane-3.md)
- [kingres/control-plane/internal-api.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/control-plane/internal-api.md)
- [contrib/kingres_ledger/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/contrib/kingres_ledger/README.md)
- [kingres/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18/kingres/packaging/README.md)
- [.github/SECURITY.md](https://github.com/KingresDB/Kingres/blob/kingres-18/.github/SECURITY.md) (the new file is on the branch `docs-community` until it is merged)
