# Security Model

This page summarises how KingresDB authenticates users and servers, what protects secrets, which checks keep a user database from taking over the privileged service role, and what the ledger does and does not guarantee. It states the design as the repository documents and the code have it; it is not a certification. The first release, 0.1.0, was published on 2026-11-28; the limits are on [[Limitations and Known Issues]]. To report a vulnerability, read [SECURITY.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/.github/SECURITY.md).

## Accounts and roles

- A panel account is a PostgreSQL role, authenticated by PostgreSQL. There is no separate user store ([ADR 0015](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md)). Cluster permissions are membership in four built-in roles with the hierarchy `kingres_admin` > `kingres_ops` > `kingres_readonly` > `kingres_stats`.
- Roles are synchronised to every server with their SCRAM-SHA-256 verifiers, never with plain passwords. Passwords reach PostgreSQL as verifiers computed in `kingresd`.
- OIDC is not supported. LDAP, GSSAPI (Kerberos) and PAM authentication of PostgreSQL logins are managed by the control plane from release 0.3.0 (phase 16, see the section on external authentication below); the packages and images of release 0.3.0 are built with the three methods (owner decision of 2026-12-03, see [[Status and Roadmap]]); a server of an earlier build writes such a rule as reject. The sign-in of the console stays by password, and it needs a password verifier of the role (see the section on external authentication below). The stored bind password of LDAP search and bind is held out of 0.3.0.
- Every administrative action through the REST API is written to an audit log; the audit file and the `kingresd` log never contain statement text, passwords or tokens.

## The REST API

Every operation passes one guard, in this order: node-state gating (while uninitialized only `/healthz`, `/readyz` and `/setup/*` work), a cross-site check, a rate limit for operations without a session, authentication (a bearer token, a session cookie, or the one-time setup token), a CSRF check for cookie sessions on state-changing requests, the role check against `x-required-role` in the contract, and validation of query parameters. The minimum role of each operation comes from a table generated from `openapi.yaml` (contract 0.34.0). Login attempts are rate limited per client address and per user name. Security headers are set on every response, and the console is tested under a content security policy.

`/metrics` needs a stats-role session token or the bearer token set in `metrics-token`.

## The setup token

The first setup of a node needs a one-time setup token written to `<data-dir>/setup-token` (owner-only, mode 0600; it exists only while the node is uninitialized); only the file name is logged. Setup from another machine is refused unless `allow-remote-setup` is set (default `false`), and the token is still required. Failed setup-token attempts are rate limited and are audit events. To add a server, the cluster needs the setup token of the new node and the SHA-256 fingerprint of the new node's self-signed internal certificate (sent as `X-Kingres-Pin-Sha256`), so the leader talks to the node it meant to add. See [[Cluster Setup]] and [[Configuration]].

## TLS defaults

| Channel | Default | How to change |
|---|---|---|
| REST API and console (`listen`) | Plain HTTP on `127.0.0.1:8091` | `tls-cert-file` and `tls-key-file` (both or neither) turn on HTTPS and the `Strict-Transport-Security` header. For another address use TLS or a TLS-terminating proxy |
| Internal API between servers (`internal-listen`) | Off until set; when on, a separate listener with TLS 1.3 and mutual TLS under the cluster certificate authority | Not optional once on |
| PostgreSQL instances | `ssl = on` (TLS 1.3, the server certificate, `ssl_ca_file` the cluster CA, `ssl_crl_file` the revocation list); between servers the generated `pg_hba.conf` takes a certificate rule first, and the sharding connections use `sslmode=verify-full` | Network login of clients is refused until rules are added on the network access page |
| Ledger publication listener | Off; when on, plain HTTP and no authentication | `ledger-publication-tls-cert` and `ledger-publication-tls-key` |
| Table and database transfers | Off (`dataTransfer.enabled`); they need TLS | The cluster setting |
| Anchoring | Outgoing requests reach exactly the configured host and port, follow no redirect and use no proxy | The target configuration |

## The container port note

The container image listens on `0.0.0.0:8091` over plain HTTP and accepts setup from other machines (`KINGRES_ALLOW_REMOTE_SETUP=true`), guarded only by the setup token, because a published port reaches `kingresd` from the Docker bridge and not from loopback. Its database port 5432 listens on `0.0.0.0` too. Publishing the port with `docker run -p 8091:8091` on a network that is not trusted sends the setup token and the first password in clear text. Publish both ports on `127.0.0.1`, as the compose file does, or on a private network only, or put TLS in front ([install guide](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/install.md)).

## Servers trust each other by certificates

Creating a cluster creates a certificate authority for it (ECDSA P-256). Each server gets a certificate; certificates renew automatically and can be revoked (the authority itself is not rotated). Private keys never leave the server that generated them. Server-to-server traffic uses an internal HTTP API with mutual TLS on its own port. That API authenticates by client certificate only, checks the revocation list, authorises by a fixed table of which calls a peer may make, and never executes a path, a program name or SQL text taken from a request, except one statement-execution call that only the leader may make and that is logged with its length and hash. A forwarded request carries the proof (`fwdproof`) that the forwarding server holds a session of the user it names. Connections between servers for sharding use the server certificate and no password.

The trust model is stated: every server of a cluster is fully trusted by every other. A server that is not the leader cannot call the leader-only calls, a removed server's certificate is revoked, but someone who controls one server's key can act as any role on all of them.

## The certificate authority key and its escrow

The key of the certificate authority (`pki/ca.key`, with `pki/revoked.json`) is held by the manager leader. After a failover of the map group the new leader can issue, renew and revoke certificates only if it has the key:

- **Escrow, off by default.** An administrator can switch the escrow on and off (`getCaEscrow`, `setCaEscrow`, `rotateCaEscrow`; the Certificate authority tab of the Security page). With it on, the leader seals the CA key and the revocation list to every server that hosts a ready standby of the map group and keeps the copies current (after every revocation, when the standbys change, and at least every 6 hours). A new leader opens its own copy and goes on without an alert. A server that holds a copy can become the authority, so switch it on only when those servers are as trusted as the leader; a removed server that held a copy and cannot be reached must be treated as knowing the key. Rotation makes new escrow keys and reseals the copies; it does not change the CA key.
- **Without the escrow** the new leader raises the critical alert `certificateAuthorityUnavailable` until the operator restores `pki/ca.key` and `pki/revoked.json` from a backup of the old leader. There is no automated backup of the key.

See [[High Availability]].

## Service credentials

`kingresd` runs `initdb`, `pg_ctl` and the instance as the unprivileged user `kingres`. Its service role is a superuser with a SCRAM password in `<data-dir>/service-credentials` (mode 0600); service connections use the instance's unix socket and a fixed search path, so the password is not sent over TCP. The systemd unit runs with `NoNewPrivileges`, an empty capability set, `ProtectSystem=strict`, a system-call filter and other restrictions ([[Installing and Packaging]]). A cold copy of `/var/lib/kingres` holds the certificate authority key and the service credentials and must be treated as a secret. A server that runs the lease protocol does not start without `kingres-watchdog`.

## The extension schema and catalog trust checks

The service role is a superuser, and it opens sessions in databases whose owners, and roles with `CREATE` on the database, are not trusted. A name such as `kingres.ledger_pending` tells nothing about who made the object: a database owner could create the schema `kingres`, a view in it and a function that the view calls, and a superuser session that reads the view would run that function as a superuser. Two layers close this:

- **In the extensions.** `kingres_shard`, `kingres_ledger` and `kingres_columnar` do not trust a schema that lets another role create objects, an extension catalog that is not the installed extension's own, or a registry that cannot be trusted. The check of the schema runs in every install and upgrade script. The search path of the privileged SQL of `kingres_shard` is fixed. What an extension moves into the schema `kingres` belongs to the bootstrap superuser, and the schemas `kingres` and `kingres_*` are refused to other extensions. The ledger refuses `UPDATE`, `DELETE` and `TRUNCATE` of a table that looks like a ledger table while it cannot be one.
- **In `kingresd` (`extguard` and `extgate`).** Before the service role reads or calls anything in the schema of a KingresDB extension in a user database, `extguard` decides with one catalog query that (1) a row of `pg_extension` exists and its owner is a superuser, (2) the schema of the extension is owned by a superuser, (3) the ACL of the schema grants `CREATE` to no role that is not a superuser and not to PUBLIC, and (4) every relation, function, type, operator and other object in the schema is a member of an extension owned by a superuser (the extensions `kingres_shard`, `kingres_ledger`, `kingres_timepart` and `kingres_columnar` share the schema `kingres`). The answer is installed, absent or untrusted. `extgate` turns an untrusted answer into a refusal with the code `extension_unavailable` that names the database and the check that failed, or into the old "not installed" behaviour where the caller can do without. The monitor raises the alert `extensionSchemaUntrusted` (contract 0.24.0) and `kingresd` reads nothing in a schema it does not trust. A `kingresd` guard is made per transaction or pass and never kept for the life of the process.
- **When a server is added.** Copying extensions to an added server checks the package, the schema owner and the leader's version. An owner difference of an extension schema on the added server skips that extension and raises the alert `extensionSkipped` (contract 0.30.0), one for each skipped extension; it clears when a later apply succeeds or the database is dropped.

The package `spooftest` holds the test of the schema spoof. The marker tables of the transfers have row security and a checked tag.

## Transfers

Export and import of a table (CSV) and of a database (a zip archive) are off until `dataTransfer.enabled` is on, and need TLS. The files are staged on disk sealed in 64 KiB segments with AES-256-GCM under a master key that is never inside the staging directory ([ADR 0027](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0027-transfers-are-staged-encrypted-files-run-as-the-requesting-role.md)). Transfers run as the PostgreSQL role that asked, never as the service role, so PostgreSQL's own privileges are the guarantee. The archive of a database import is treated as hostile input: it is read again from its bytes, every statement is classified by a grammar before anything is made, a role that is dangerous or that has a login member that can act as it is refused, and the structure is loaded into a private database that only the service role can reach during its own steps.

## Failover and the operator's proof

A hard failover of the map group that declares the candidate lost (`lostServerId`) carries the proof of the operator's session and goes only to the server whose primary of the map group is held back. That server checks it against the keys of the administrators that it cached on disk (`failover/admin-keys.json`, younger than `admin-keys-max-age`, 72 hours by default), so one member's certificate is not enough to forge it ([ADR 0026](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0026-the-candidate-of-the-map-group-receives-the-proof-of-the-operators-session.md)). A hard failover that accepts a loss of data needs `kingres_admin`. The local command `kingresd -release-map-hold` needs both `-lost` and `-accept-data-loss` and is audited. A restored system database is accepted by an operator, and the acceptance is a signed event ([ADR 0025](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md)).

## Ledger secrets

The private signing keys of the ledger are Ed25519 files in `ledger-keys-dir`, mode 0600 in a 0700 directory. They are sealed with PBKDF2-HMAC-SHA256 and AES-256-GCM when `ledger-key-passphrase-file` is set; otherwise they are in clear text and `kingresd` logs a warning. The passphrase comes from a file, never from the environment or the command line. The review of the key handling found no way for a secret to reach a log, an answer or a stored row ([[Ledger Signing and Publication]]). Anchor target credentials are write-only through the API. Back the keys up off the cluster, separately from the passphrase.

## What the ledger guarantees and what it does not

The ledger detects changes to history; it does not prevent them by a privileged user. The extension guards its own tables so that only its own code writes them (a role with inherited privileges of the owner, or a member of `pg_write_all_data`, cannot insert), and reviews tested this in many forms. Limits stated plainly:

- A database can be dropped with its ledger by every role that has the privileges of its owner or can `SET ROLE` to it. Nothing inside the database prevents that; `ledger_status` lists such roles.
- A check inside the database is relative to a digest that you keep elsewhere. Tamper evidence outside the database needs the signed publication and the anchors. Anchoring to RFC 3161 authorities and OpenTimestamps was tested against local fakes only ([[Ledger Anchoring]]).
- After a restore of the system database the aggregate log and the events cannot be re-derived: the operator accepts the loss, and the logs fork against what was published.
- The standalone verifier does not trust the database: it checks checkpoints, proofs, bundles, client signatures and anchors against keys and certificates the auditor pins, and proves what is in the files it is given and nothing else ([[The Verifier]]).

## Sharding and security

The sharding extension forces fixed session settings on the connections it opens to other nodes. A fragment runs with the rights of the session role, never of the node, and a group parses a fragment again and refuses a forged one. A table whose objects a non-superuser could use to run code as a superuser during the online copy of `create_distributed_table_concurrently` is refused. See [[Sharding]] and [[Sharding Table Lifecycle]].

## Reporting

Report a vulnerability privately through the Security tab of the repository (see SECURITY.md). Do not open a public issue for it. A vulnerability in PostgreSQL itself goes to the PostgreSQL security team.

## External authentication and the stored LDAP bind password

Release 0.3.0 (phase 16). The control plane writes the methods `gss`, `ldap` and `pam` into the network access rules (type `hostssl`, or `hostgssenc` for `gss`); a role that signs in this way is made with `externalAuth` (no password verifier; it cannot sign in to the console).

- **A server whose build lacks a method** writes the rule as `reject` (never lets a later rule admit the user), raises `authMethodUnavailable`, and a rule set that brings the method into use is refused while any server lacks it. A server that is to join, or to host a new standby, is checked first.
- **LDAP only over TLS.** `ldaps`, or `ldap` with STARTTLS; the TLS settings of the LDAP library are read on every server (the system `ldap.conf`, `.ldaprc`, `ldaprc` in the data directory, the `LDAP*` variables) and a setting that does not verify the certificate (`TLS_REQCERT never`, `allow`, `try`) turns every `ldap` rule into `reject` and raises `ldapTlsUnverified`. A state that cannot be established fails closed. A role name outside `[A-Za-z0-9._@-]` cannot be made `externalAuth`, and `ldapRoleNameUnsafe` is raised for a role made by SQL.
- **Kerberos** needs the keytab at the fixed path `/etc/kingres/krb5.keytab` (owner root, group of the service user, mode 0640, a regular file, not a symlink), placed by the administrator as root; `kingresd` checks the file and never reads or stores it (`kerberosKeytabMissing`).
- **The stored bind password of LDAP search and bind is held out of 0.3.0 and available in 0.3.1** (in 0.3.1 `pg_hba.conf` holds only a reference to a sealed secret and the preload library `kingres_ldap_password` gives the password to the server at login; code that runs as the service user can still read the sealed store; the rest of this item describes 0.3.0; owner decision of 2026-12-04, [ADR 0062](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0062-the-stored-ldap-bind-password-is-held-out-of-0-3-0.md), which revises decision R-P16-1). PostgreSQL reads the bind password from `pg_hba.conf` in clear text, and the independent security review of phase 16 showed a second path: when a login fails, PostgreSQL writes the matched line of `pg_hba.conf`, password included, to its log, so the password would reach the log files, their rotation and everything that collects them. What is available instead: LDAP **simple bind**, and **search and bind with an anonymous search** (where the directory allows it). A rule that names a stored password (`bindPasswordRef`) is refused in validation, the four operations that store, activate, delete or confirm a bind password answer 422 `unsupported_operation` with a sentence that says so, and the renderer never writes `ldapbindpasswd` (a rule that names a reference is written as `reject`). The code of the sealed store is kept behind one gate and is switched on again in 0.3.1, when the fix is the password hook of PostgreSQL with an encrypted value in the file. As a second layer, the log readers of `kingresd` replace the value of `ldapbindpasswd` with `[redacted]` (also in the csvlog form).
- **Console sign-in needs a password verifier.** `kingresd` used to take a successful connection to PostgreSQL with the typed password as the proof, so when the first rule for a role was `ldap` or `pam`, the directory or PAM password signed the role in to the console. Sign-in now also requires a password verifier of the role (SCRAM-SHA-256, or MD5 as a safety net, with a warning) and that the typed password is the one it was made from; an `externalAuth` role has no verifier and is refused. An MD5 role still cannot sign in, because the rules that `kingresd` renders use `scram-sha-256` only: set its password again. The password is folded with SASLprep as PostgreSQL does it (also for the SCRAM key), so a password with a compatibility character is accepted. On an unmanaged PostgreSQL where the role of the DSN may not read `pg_authid`, the sign-in is checked by the connection only, with one warning in the log.
- **Other fixes of the review.** The secret reads (`/secret/state`, `/secret/fetch`) need a current member of the cluster, and the secret writes need the fence header; with `extensions-allow-unlisted`, the untrusted languages (`plpython3u`, `plperlu`, `pltclu` and the like) are still refused; a keytab that another group than the service group may read is reported as too open; and `getServerPackages` is read on the leader.
- **What was tested:** unit tests of the sealed store, the review fixes (four rounds), the tuple, the reject rendering and the refusals on both PostgreSQL majors; the alert for an unreadable peer on a three-server cluster on both majors. **Not yet run:** the stored-password tests on a cluster, and the real directory and KDC tests, which need a build with the methods and Docker containers.

## The credential store (0.4.0)

Every secret that KingresDB keeps for another system (object-store keys, repository keys, the logins of a live transfer, the stored LDAP bind password) lives in one store, sealed per server under a key of its own and bound to the place it may be sent to. No REST call returns a secret; only the manager leader pushes; a restored or cloned cluster has none. The honest limits: with the default key file the key lies beside the sealed files (a copy of the files is protected, a person who reads both as the service user is not); a database superuser can read the store; root reads everything; a removed server keeps what it held until its store is wiped, so change the secret at the external system. See [[Credential Store]].

## Trusted table owners (0.4.0)

The conversion to columnar storage and the runs of a time-partitioning policy execute code of the table owner (an index expression, for example) in the session of the service role. They are therefore open only for tables of superusers and of the roles in the cluster setting `analytics.trustedOwners` (empty by default; an entry is bound to the role's identity and audited). **Trusting an owner is equivalent to giving that role superuser rights over those tables.** See [[Analytics Extensions]].

## Backups, snapshots and transfers (0.4.0)

A repository can be encrypted (`shared-key`, or `public-key` for which no server can read the repository); the recovery sheet of a shared key is shown once and must be kept outside the cluster ([[Backup Restore and PITR]]). A snapshot is on the same disks and is not a backup ([[Clone and Snapshots]]). A live transfer hands a replication password to the target server, whose administrators can read it ([[Live Transfer]]). Since 0.4.1 the replication role of a transfer (`kingres_xfer_<id>`) is also limited by `pg_hba.conf` rules that the cluster writes on every instance, ahead of the administrator's rules: `hostssl` from the target addresses of the start only, a `reject` from every other address, and no connection without TLS; a start without addresses has to acknowledge `transfer_role_any_address`. A transfer that 0.4.0 started has no such rules until it is abandoned and started again with `--target-address`. In 0.4.1 a login of a PostgreSQL role that is in no cluster role is answered 403 `no_cluster_role` after the password has been proved; a wrong password, an unknown role and a role that cannot log in stay 401, so the answer does not tell anybody who does not know the password whether a role exists.

## Mirrors, incoming transfers, untrusted languages (0.5.0)

- **The read-only guard of a mirror.** A mirrored table can be changed only by the applier role of its mirror: the owner role has no privileges, a trigger on every distributed and local mirrored table refuses every other writer, and the applier role holds `INSERT`, `UPDATE`, `DELETE` and `TRUNCATE`. A reference table has **no trigger** (none can be made on it), so only its privileges protect it: a superuser, a role granted `ALL` and a member of `pg_write_all_data` can write it; the keeper raises `cdcReferenceWritable`. A database superuser can write any mirrored table deliberately; that is detected (`mirrorGuardBroken`, repaired by `cdc.guard.repair` when `guardRepair` is on), not prevented ([[Change Data Capture]]).
- **What the product writes to a source.** Nothing, except Oracle's flush table (acknowledgement `connector_writes:oracle`) and the Db2 heartbeat row (`connector_writes:db2`). It never changes the source's settings, logging or capture jobs; the preflight prints the statements and the administrator runs them. The source's password is a secret of the credential store (kind `cdc-source`; [[Credential Store]]); passwords and keys are read from files by `kingres-cli`, never from an argument.
- **The runner and the drivers.** The runner of `kingres-cdc` runs under its own system user in a sandbox and holds the source's credentials only while it runs. The MySQL, Oracle and Db2 drivers are added by root with `kingres-cdc-driver add` (a ZIP check, never run or loaded, a root-owned directory, SHA-256 recorded); there is no upload through the console, because a file the service could write would let a database superuser put code into the reader. The connection to the source is verified (`verify-full` or `verify-ca`).
- **The spool is not encrypted.** A source transaction above a few megabytes is written to a file in the state directory of `kingresd` (mode 0600, directory 0700) until it is acknowledged.
- **The reject rule of an incoming transfer.** The role that asked for an incoming transfer is refused every login to the private database of the transfer, on every server; only the node sessions of the row router write into it, and they enforce the privileges of that role. The rule is written as `+role` and applied again every two minutes.
- **Untrusted languages.** PL/Python (`plpython3u`) and PL/Perl (`plperlu`) run with the rights of the service user, which can read the key of the certificate authority, the ledger signing keys and the credential files of the cluster. Only a superuser can create a function in them, only `kingres_admin` may switch the language on (a confirmation text and a reason, audited as `language.untrusted.enable` and `.disable`). `plperl` (trusted) is in a Safe compartment that is a weaker boundary than the rest of the registry, and the install revokes `USAGE` from `PUBLIC` ([[Optional Packages and Images]]).
- **A role with a ready verifier.** `passwordVerifier` accepts only the SCRAM-SHA-256 form and is never returned, logged or audited.


## Sources

- [kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0015-panel-accounts-are-postgresql-roles.md)
- [kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0025-restore-of-the-system-database-is-accepted-by-an-operator.md)
- [kingres/docs/adr/0026-the-candidate-of-the-map-group-receives-the-proof-of-the-operators-session.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0026-the-candidate-of-the-map-group-receives-the-proof-of-the-operators-session.md)
- [kingres/docs/adr/0027-transfers-are-staged-encrypted-files-run-as-the-requesting-role.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/adr/0027-transfers-are-staged-encrypted-files-run-as-the-requesting-role.md)
- [kingres/control-plane/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/README.md)
- [kingres/control-plane/internal/extguard/extguard.go](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/internal/extguard/extguard.go)
- [kingres/control-plane/internal-api.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/control-plane/internal-api.md)
- [kingres/docs/design/control-plane-3.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/design/control-plane-3.md)
- [kingres/docs/guide/operator-guide.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/operator-guide.md)
- [kingres/docs/guide/install.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/install.md)
- [kingres/CHANGELOG.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/CHANGELOG.md)
- [contrib/kingres_ledger/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/contrib/kingres_ledger/README.md)
- [kingres/packaging/README.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/packaging/README.md)
- [.github/SECURITY.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/.github/SECURITY.md)
