# Kubernetes

> **Released in 0.3.0 (2026-12-05); current in 0.5.6 (2026-12-21; the operator code is unchanged, its version is 0.5.6). Two things to know first: the operator image `kingres/operator:0.5.6` is on Docker Hub and on ghcr.io, and the two Helm charts are published as OCI artifacts on ghcr.io; and from 0.4.0 the operator upgrades a cluster of pods (the step into 0.4.0 from 0.3.x is a manual procedure, below).** This page is the short guide. The long one, with every value and field, a troubleshooting table and the full commands, is [kubernetes-howto.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/kubernetes-howto.md) in the repository, and the reference is [kubernetes.md](https://github.com/KingresDB/Kingres/blob/kingres-18-0.5/kingres/docs/guide/kubernetes.md). The charts are in the source tree of the tags `kingres-0.5.6-pg18` and `-pg19` and, since 0.3.1, also at `oci://ghcr.io/kingresdb/charts/kingres-cluster` and `oci://ghcr.io/kingresdb/charts/kingres-operator` (version 0.5.6; there is no classic chart repository). The server images are `kingres/kingres:0.5.6-pg18` and `kingres/kingres:0.5.6-pg19` on Docker Hub (and `ghcr.io/kingresdb/kingres` with the same tags).

Phase 21 gives KingresDB a Helm chart (`kingres-cluster`) and an operator (`kingres-operator`, with the resource `KingresCluster`). In 0.3.x it changes no REST contract (the contract is 0.42.0 in 0.3.1, the same as without Kubernetes); the operator upgrade of 0.4.0 adds optional fields to the contract (0.48.0, additive). The files are in `kingres/deploy/helm/kingres-cluster/`, `kingres/deploy/helm/kingres-operator/` and `kingres/operator/`. For the phase and its place in the plan see [[Status and Roadmap]].

## The model

One pod is one KingresDB server. Inside the pod, `kingresd` runs the server's primary and the standbys of other groups, as it does on a machine. Kubernetes starts, stops and schedules pods; `kingresd` stays the only authority over the cluster: leases, fencing, failover, standbys, adding and removing servers, the settings of PostgreSQL. The chart and the operator make Kubernetes objects and ask `kingresd` through REST for everything else. They never promote a standby, never restart an instance, and never delete a volume claim.

The server id is the stable DNS name of the pod, `<release>-<n>.kingres-hl.<namespace>.svc`, at most 63 characters. So a cluster is named once and cannot be renamed, and a namespace holds one cluster. Use a short name and a namespace of its own.

What runs where, for a cluster named `kdb` in the namespace `db`:

| Object | Notes |
|---|---|
| StatefulSet `kdb` | Pods `kdb-0` to `kdb-N`, one server each; `Parallel`, `OnDelete` (nothing restarts by itself), claims kept |
| Service `kingres-hl` (headless) | The server names `kdb-N.kingres-hl.db.svc` |
| Service `kdb-client` | Port 5432 of the ready pods: applications connect here |
| Service `kdb-console` | Port 8091 (HTTPS) of the ready pods: console, REST API, `kingres-cli` |
| PersistentVolumeClaim `data-kdb-N` | One per server; never deleted by the chart or the operator |
| PodDisruptionBudget `kdb`, NetworkPolicy `kdb` | One pod down at a time; ingress only |
| Secrets `<prefix>-admin-bootstrap`, `-operator`, `-formation`; `kdb-rest-tls`, and in operator mode `kdb-rest-ca` (the key of the REST CA, mounted by no pod) | The first administrator, the account `k8s_operator`, the root of the setup tokens, the certificate |
| ConfigMaps `kdb-ca`, `kdb-formation-record` | The public CA; how far the formation got |
| Deployment `kingres-operator` | Operator path only; one per Kubernetes cluster, in a namespace of its own |
| Job `kdb-formation` | Chart path only: a Helm hook that forms the cluster once |

## The chart and the operator

- **The chart `kingres-cluster`** makes the objects above with the pod security of the compose file (the pod meets the Pod Security Standard "restricted"), probes, a 180 s stop, the optional console Ingress and ServiceMonitor, and a formation Job that forms the cluster after `helm install`. It needs no running operator, only the operator image at install time.
- **The operator `kingres-operator`** does what the chart alone cannot. Its resource `KingresCluster` (`db.kingresdb.com/v1alpha1`, with validation rules) describes the cluster; the operator forms it, adopts an existing one, scales up, scales down by a drain first, keeps the disruption budget, makes its own CA for the REST port (or uses cert-manager or your Secret), rotates its own password and removes what it made on delete (never the claims or the Secrets). It has no ClusterRole and watches only the namespaces you list.
- **`kingresd` settings** added for this: `orchestrator`, `peer-address-refresh` (a pod that gets a new address is found again), `trusted-proxies`, the reload of the REST certificate without a restart, and the memory of a server under a container limit (the limit replaces the memory of the node in `memory.totalBytes`).

Use the operator path unless you must have no controller in the cluster. A cluster that one path made is never taken over by the other.

## What you need

- Kubernetes 1.35 or newer (tested: kind 1.35.8 and 1.37.0, k3s 1.35.5), amd64 nodes (the server image is amd64 only), a storage class with `ReadWriteOnce` volumes that honour `fsGroup`, and a network plugin that enforces NetworkPolicy (otherwise the policy does nothing).
- A choice of PostgreSQL 18 or 19. It is never defaulted and cannot change.
- Memory: the container limit, 8 GiB or more for production (at least 1 GiB x (1 + standbys per group)). Size a pod for the worst case after a failover. Storage: one volume per server, at least `(1 + standbys) x data per group x 1.3`.
- `kubectl`, `helm` 3, `git`, and for the operator image `docker` and the Go version the release pins (see `packaging/build/versions.env`).

## The operator image and the source tree

Since 0.3.1 you do not need to build the operator image: `docker pull kingres/operator:0.4.1` (Docker Hub, amd64 and arm64; also `ghcr.io/kingresdb/operator:0.4.1`) and the charts default to it. For a kind cluster, load it with `kind load docker-image kingres/operator:0.4.1 --name kingres`, or let the nodes pull it. The source tree is still needed to install the charts from files, and to build the image yourself (the only way for 0.3.0, whose image is `kingres/operator:0.3.0`):

```
git clone --branch kingres-0.5.6-pg18 --depth 1 https://github.com/KingresDB/Kingres.git && cd Kingres
bash kingres/operator/scripts/build-image.sh --arch amd64      # optional, only to build the image yourself
docker tag kingres/operator:0.4.1-amd64 kingres/operator:0.4.1
```

To use an image of your own, push it to your registry and set `image.repository` (operator chart) or `formation.image.repository` (cluster chart).

## Install, operator path

```
kubectl create namespace kingres-system
kubectl create namespace db
helm install kop kingres/deploy/helm/kingres-operator -n kingres-system \
  --set 'managedClusters[0].name=kdb' --set 'managedClusters[0].namespace=db'
kubectl -n db create secret generic kdb-admin-bootstrap \
  --from-literal=admin-username=root_admin --from-literal=admin-password='a-long-password-of-your-own'
```

or, without the source tree, from the published chart (0.3.1 and later):

```
helm install kop oci://ghcr.io/kingresdb/charts/kingres-operator --version 0.5.6 -n kingres-system \
  --set 'managedClusters[0].name=kdb' --set 'managedClusters[0].namespace=db'
```

Make the administrator Secret yourself (as above): the operator of 0.3.0 deletes the one it made as soon as the formation is complete, and since 0.3.1 it keeps it (the condition `Formed` says where it is; change the password and delete it when you have read it). Then the resource:

```
apiVersion: db.kingresdb.com/v1alpha1
kind: KingresCluster
metadata: {name: kdb, namespace: db}
spec:
  servers: 3
  postgresMajor: 18
  version: "0.4.1"
  resources: {memory: 8Gi}
  storage: {size: 200Gi}
  scheduling: {antiAffinity: required}
  tls: {mode: operator}
```

`kubectl apply -f` it and watch `kubectl -n db get kingresclusters.db.kingresdb.com kdb -w`: `Forming`, then `Ready` after about one to two minutes. The required fields are `servers`, `postgresMajor`, `version`, `resources.memory` and `storage.size`.

## Install, chart path

Make the Secrets first, so that Helm never sees a value:

```
kubectl -n db create secret generic prod-admin-bootstrap --from-literal=admin-username=root_admin --from-literal=admin-password="$(openssl rand -base64 24)"
kubectl -n db create secret generic prod-operator --from-literal=password="$(openssl rand -base64 24)"
kubectl -n db create secret generic prod-formation --from-literal=key="$(openssl rand -base64 48)"
```

Make a `kubernetes.io/tls` Secret that also holds `ca.crt` (the howto guide has an openssl recipe with the names the certificate needs), or use cert-manager. Then a values file:

```
postgresMajor: 18
servers: 3
resources: {memory: 8Gi}
storage: {size: 200Gi}
auth: {existingSecret: prod}
tls: {existingSecret: prod-rest-tls}
scheduling: {antiAffinity: required}
```

```
helm install kdb kingres/deploy/helm/kingres-cluster -n db -f values.yaml --timeout 15m
```

The pods start empty; the formation Job then initialises server 0 and joins the others. The chart refuses to render, and says what to set, when a required value is missing, the memory or the major is wrong, the name is too long, there is no TLS source, or the Ingress lacks what it needs.

## Sign in and connect

- **Console and CLI.** `kubectl -n db port-forward svc/kdb-console 8091:8091`, then `https://localhost:8091` (the certificate has the name `localhost`). Sign in as the user of the administrator Secret, change the password in the console and delete the Secret. The public CA is in the ConfigMap `kdb-ca` (operator path) or the `ca.crt` of your TLS Secret; `kingres-cli login --url https://localhost:8091 --ca-file ca.crt --user root_admin` (see [[Command Line Client]]). You never type the setup token: the formation derives it.
- **Applications** use the Service `kdb-client`, port 5432. Two things block them until you act: the NetworkPolicy admits only the peers listed in `clientSelectors`, and the default network access rules admit password logins from loopback only, so add a rule for your pod network in the console (Security, Network access). The certificate has no name for the `-client` Service: add it to `tls.extraDnsNames` before you use `sslmode=verify-full`.

## What the chart alone cannot do

These are procedures for you with the chart; the operator does them (except the upgrade).

- **Scale down.** Drain and remove the server first (`kingres-cli server drain <id> --remove-when-done --wait`, see [[Command Line Client]]), then lower `servers` by exactly one with `helm upgrade`. With the operator, lower `spec.servers` by one and it drains first. The claim of the removed server stays; delete it when you are sure. After a scale-up, run a rebalance: a new server owns no data.
- **A lost node.** A pod on an unreachable node stays `Terminating`; the chart and the operator never force-delete it. Once you know the node is gone, taint it `node.kubernetes.io/out-of-service` or delete the node object. Failover is `kingresd`'s and is off by default, so fail the groups over by hand or switch it on in the console.
- **A change of the template** (image, memory limit, `extraEnv`) restarts nothing (`OnDelete`): delete the pods one at a time, the manager leader's server last, waiting for the cluster to be healthy after each.
- **A node drain** is held by the disruption budget to one pod at a time; the operator closes the budget while a server is dead and opens it again after 15 minutes.
- **Backup.** A snapshot of the volumes is not a backup of a cluster of several groups, and a namespace is not a backup either: deleting it deletes the claims. Managed backup and restore is built in 0.4.0 (off until switched on, and a restore of a cluster is not available in a container); see [[Backup Restore and PITR]].

`helm uninstall` leaves the volume claims and the Secrets; installing again with the same name in the same namespace adopts the cluster. With the operator, delete the `KingresCluster` first and the namespace after it, or the resource stays in `Terminating` until you remove the finalizer `db.kingresdb.com/cleanup` by hand.

## The CA keys

The first server holds the key of the certificate authority of the cluster. With the escrow on (the default), a sealed copy goes to the servers that can become the manager leader, once a standby of the map group is ready. With the escrow off, copy `pki/ca.key` and `pki/revoked.json` off the cluster. Without the key a cluster cannot add a server or renew a certificate. Separately, in operator mode the Secret `kdb-rest-ca` holds the key of the CA of the REST certificate; back it up with your other Secrets.

## Upgrade by the operator (since 0.4.0)

**Available from 0.4.0. The step into 0.4.0 is the manual procedure below:** the run is a task of the running `kingresd`, and a cluster that runs 0.3.x has none (the operator reports `UpgradeUnsupported` / `NoImageRun` and changes nothing). From 0.4.0 to the release after it, the operator does the upgrade.

**From 0.4.0 to 0.4.1.** Upgrade the operator chart first (`kingres-operator` 0.4.1; the CRD, the Role and the operator do not change in content, only the version). Then change `spec.version` to `0.4.1` and `spec.image.digest` to the digest of the 0.4.1 image of your major (the signed `kingres-image-digests` of the release page; [[Installing and Packaging]]), approve the staged revision (`spec.update.approve`), and the operator starts the image run and replaces the pods in its order. The check of the image on the nodes (`spec.update.imageCheck`) is `Manual` by default; `Pod` is available. 0.4.1 needs no migration, no extension update and no restart of the instances of its own. This path from 0.4.0 to 0.4.1 was not run on kind for this release unless the work log of 0.4.1 says so; the operator upgrade of 0.4.0 was run with a test image of the next version as its target. As in 0.4.0, backup and restore was not run on Kubernetes, and a restore of a cluster is not available in a container.

`kingresd` stays the authority: it chooses the order of the servers (the manager leader's server last), runs the preflight, waits for every standby to be in sync before the next server, migrates the system database and updates the extensions. The operator only starts the run after you approved it, and deletes the one pod that the run says it waits for. It never pauses, resumes or cancels the run, never rolls back, never answers a confirmation for you and never does a failover.

**What you need.** Every server runs from the image and runs a version that has the image run; the project release key is trusted by the cluster (add the published key once with `kingres-cli upgrade key add`); the signed files of the target release are in the store of the cluster (fetch them in the console, which needs the setting `fetchEnabled` that only an administrator switches on, or upload them).

**Steps.**

1. Change `spec.version` and `spec.image.digest` (the `sha256:` digest of the image you pulled and checked; a tag alone is refused; the signed `kingres-image-digests` of the release lets you check it). Nothing restarts: `status.update` says `Staged` with a revision number, and the condition `UpdatePending` says what to do.
2. Approve that revision in `spec.update.approve`: the revision number, the same digest, the target version typed again, `backupConfirmed: true` (a backup exists and is restorable; nothing checks it), and `acceptedOutages` listing the groups without a synchronous standby (with the default of 3 servers and 1 standby per group no group has one, so every approval needs it; the condition `UpdateBlocked` names the groups), and `acceptVisibilityGap: true` only when a database uses atomic visibility. An approval of another revision is no approval.
3. The operator starts the run (`kingres-cli upgrade status` and the Upgrade page show it as an image run and name the server it waits for). The Upgrade page and `kingres-cli upgrade start` never start the run of a cluster of images: they refuse and say to change the resource. One server at a time, the pod that the run waits for is deleted (a normal delete, never forced) and the run waits for it to come back on the new image and for its standbys to be in sync.
4. At the end the run migrates the system database, updates the extensions in every database and clears `mixed`; the operator clears `status.update`. While the update runs the operator holds every other change that touches pods.

**The image check on the nodes (`spec.update.imageCheck`).** With the default `Manual` the operator makes no check: pull the image on the nodes yourself so that no pod ends in `ImagePullBackOff` after the first server was restarted. With `Pod` (chart value `imageCheck.enabled=true`, which also gives the operator the verb `create` on pods and renders an admission policy that lets it create nothing but that pod) the operator makes one short-lived pod per node that hosts a server, pinned to the node, with the approved digest and the command `kingresd -version`, waits for it and deletes it. A node that cannot pull or run the image gives `UpdateBlocked` with the reason `ImageCheckFailed`, and a denial of the admission policy gives `ImageCheckRefusedByPolicy`; nothing is started.

**When it stops.** If the new image cannot be pulled or the new pod does not start, the run waits 30 minutes for that server and then pauses; the condition `UpdateBlocked` says `RunPaused`. Fix the cause and resume the run in the console. There is no rollback and no restore of the cluster as the exit of a failed image upgrade: roll forward, or restore from the backup. Refusals: a downgrade, a target below `min_from`, a changed internal API or preload list, a cluster that mixes servers from packages and from images, a version that has no image run, a release that is not in the store (`ReleaseNotInStore`).

**Other changes in 0.4.0.** The PostgreSQL server certificate on port 5432 names the client Service (`<name>-client` and its namespace forms), so `sslmode=verify-full` works through the Service. The chart and the operator refuse a network with host bits set (`10.1.2.3/16`) and the formation Job names the refused field. The operator's Role gains `delete` on `pods`, and its CRD gains status fields. The operator image is `kingres/operator:0.4.0`.

**What was run.** On kind (kind v0.33.0, Kubernetes v1.37.0) on 2026-12-10, on PostgreSQL 18 and 19: the operator upgrade by an image run (the refusals, the approval, a pod deleted once and only once with the operator killed after each deletion) and the manual step from 0.3.1. A pod deleted by hand was run on PostgreSQL 19 only, and the image check pod and its reasons on PostgreSQL 18 only. The message of the formation Job for a refused host-bits field was proved by a unit test only, the rendered Ingress with the masked network was not seen on kind, and the pulls of the 0.4.0 images and the clone of its tag were not run on kind.

**From 0.5.5 to 0.5.6.** Upgrade the operator chart first (`kingres-operator` 0.5.6; the CRD, the Role and the operator do not change in content, only the version), then change `spec.version` to `0.5.6` and `spec.image.digest` to the digest of the 0.5.6 image of your major, approve the staged revision (`spec.update.approve`), and the operator replaces the pods in its order. No extension update is needed (`kingres_shard` stays at 0.14). The guide does not claim that this path was run on kind for 0.5.6. 0.5.6 has no Breaking list ([[Upgrades]]). **From 0.5.4 to 0.5.5.** Upgrade the operator chart first (`kingres-operator` 0.5.5; the CRD, the Role and the operator do not change in content, only the version), then change `spec.version` to `0.5.5` and `spec.image.digest` to the digest of the 0.5.5 image of your major, approve the staged revision (`spec.update.approve`), and the operator replaces the pods in its order. No extension update is needed (`kingres_shard` stays at 0.14). The guide does not claim that this path was run on kind for 0.5.5. 0.5.5 has no Breaking list ([[Upgrades]]). **From 0.5.3 to 0.5.4.** Upgrade the operator chart first (`kingres-operator` 0.5.4; the CRD, the Role and the operator do not change in content, only the version), then change `spec.version` to `0.5.4` and `spec.image.digest` to the digest of the 0.5.4 image of your major, approve the staged revision (`spec.update.approve`), and the operator replaces the pods in its order. After the operator upgrade, update `kingres_shard` to 0.14 in every database that has it (console, or the job `extension.update` in `kingres_system`). The guide does not claim that this path was run on kind for 0.5.4. 0.5.4 has a short Breaking list on [[Upgrades]] (among it, a Debezium source whose name resolves to a refused address is refused whenever a runner logs in). **From 0.5.2 to 0.5.3.** Upgrade the operator chart first (`kingres-operator` 0.5.3; the CRD, the Role and the operator do not change in content, only the version), then change `spec.version` to `0.5.3` and `spec.image.digest` to the digest of the 0.5.3 image of your major, approve the staged revision (`spec.update.approve`), and the operator replaces the pods in its order. The guide does not claim that this path was run on kind for 0.5.3. 0.5.3 has no Breaking list. A mirror of a Debezium source (`-cdc` image) is refused on a Kubernetes cluster with 422 `not_available_in_container` ([[Upgrades]]).

**From 0.5.1 to 0.5.2.** Upgrade the operator chart first (`kingres-operator` 0.5.2; the CRD, the Role and the operator do not change in content, only the version), then change `spec.version` to `0.5.2` and `spec.image.digest` to the digest of the 0.5.2 image of your major, approve the staged revision (`spec.update.approve`), and the operator replaces the pods in its order. The guide does not claim that this path was run on kind for 0.5.2. Read the Breaking list of 0.5.2 first ([[Upgrades]]).

**From 0.5.0 to 0.5.1.** Upgrade the operator chart first (`kingres-operator` 0.5.1; the operator code is unchanged), then change `spec.version` to `0.5.1` and `spec.image.digest` to the digest of the 0.5.1 image of your major, approve the staged revision (`spec.update.approve`), and the operator replaces the pods in its order. The guide does not claim that this path was run on kind for 0.5.1. Servers of 0.5.0 and 0.5.1 work together while it lasts ([[Upgrades]]).

**From 0.4.1 to 0.5.0.** Upgrade the operator chart first (`kingres-operator` 0.5.0; the operator code is unchanged), then change `spec.version` to `0.5.0` and `spec.image.digest` to the digest of the 0.5.0 image of your major (the signed file `kingres-image-digests` and `IMAGE-DIGESTS.md` on the release page give it), approve the staged revision (`spec.update.approve`), and the operator starts the image run and replaces the pods in its order. **This path was not run on kind for this release.** The images `-full` and `-cdc` of 0.5.0 are not described for Kubernetes: the chart and the operator use the plain image, and **change data capture on Kubernetes is not done** ([[Change Data Capture]]).


## Upgrade: the manual procedure (into 0.4.0, and for 0.3.x)

The manual procedure serves the step into 0.4.0 and any cluster the operator cannot upgrade.

The manual procedure, one KingresDB version to the next of the same PostgreSQL major, after a backup and after pulling the new image on the nodes:

1. Change the image of the StatefulSet (`kubectl -n db set image sts/kdb kingresd=kingres/kingres:0.4.0-pg18`). Nothing restarts. Do not edit the `KingresCluster` or run `helm upgrade` meanwhile.
2. Delete the pods one at a time, the server of the manager leader last. After each one wait until the pod is Ready on the new image, every server is live and every standby streams with a small lag.
3. When every pod runs the new image, update the extensions in every database, on every primary instance of every server, if the release changed any (see [[Upgrades]]).
4. Check that the alert `versionMismatch` is gone and every server is live. With the operator, then set `spec.version` to the new version, last.

While the pods differ, the cluster is mixed: distributed scans fail until the extensions are updated, no server is added or removed, and there is no switchover. There is no rollback; the backup is the way back. The script `kingres/deploy/test/upgrade/test-upgrade.sh` runs exactly these steps on a cluster of pods (on kind with `run-kind.sh`).

**From 0.3.0 to 0.3.1 (history):** 0.3.1 adds a library to the preload list of every instance (for the stored LDAP bind password), so every instance restarts. On Kubernetes the restart of a pod restarts all its instances, so the procedure above is enough; upgrade the operator chart too. The charts of 0.3.1 default to the operator image `kingres/operator:0.3.1`, which is on Docker Hub; set `formation.image.tag=0.3.0` only if you want to keep the older operator image for a while. The manual steps are also in [From 0.3.0 to 0.3.1](https://github.com/KingresDB/Kingres/blob/kingres-0.3.1-pg18/kingres/docs/guide/upgrade.md) of the upgrade guide.

**From 0.3.1 to 0.4.0:** upgrade the operator chart first (the Role gains `delete` on `pods`, and the CRD gains `status.update.runId`, `releasedRevision` and `imageDigest`; `helm upgrade` carries the CRD), then the steps above with the manager leader's server last, then update the extensions (`kingres_shard` 0.10 to 0.12, `kingres_timepart` 0.4 to 0.5). Restart every instance before `kingres-cli secret rekey` ([[Upgrades]], [[Credential Store]]). The charts of 0.4.0 default to the operator image `kingres/operator:0.4.0`.

## Troubleshooting, the short list

| Symptom | Cause and action |
|---|---|
| Pods `Pending` | The claim is not bound, or `antiAffinity: required` with too few nodes: `kubectl -n db describe pod kdb-0` |
| `ImagePullBackOff` on the operator or the formation Job | In 0.3.0 the operator image is not on Docker Hub: build and load it (see above); from 0.3.1 it is `kingres/operator:0.3.1` on Docker Hub and ghcr.io, so check the tag and the pull access of the nodes |
| The cluster never forms (chart) | `kubectl -n db logs job/kdb-formation`; `helm upgrade` with the same values runs it again |
| Phase `Blocked` | `kubectl -n db describe kingresclusters.db.kingresdb.com kdb`: the condition `Blocked` says the reason (`SecretMissing`, `NamespaceInUse`, `PinMismatch`, `ServerLost`, `FormationRecordedButPodsEmpty` and others) |
| A server `dead` after its volume was lost | Fail its groups over, remove the server from the cluster, and the operator (or the formation Job) joins the empty pod again |
| Applications time out, or are refused | `networkPolicy.clientSelectors`; a network access rule for your pod network |
| The operator is down | The cluster keeps serving and failing over; scaling and status wait until it is back |

## What was tested

Offline: `helm lint`, render and golden tests, and `kubeconform` against Kubernetes 1.35 to 1.37; for the operator, unit tests with a fake client and a fake `kingresd`.

On clusters (kind, with images built from the branch): Kubernetes 1.37.0 (one control plane, three workers) with PostgreSQL 18 and 19, and Kubernetes 1.35.8 with PostgreSQL 18; k3d with Traefik earlier. The scenarios:

| Scenario | Result |
|---|---|
| Formation, with the operator killed during it | pass |
| Scale-up (a join) and scale-down (a drain and removal), also with the operator killed | pass |
| A node lost (a stopped node): the failover of `kingresd` ran with nothing paused and no decision asked | pass |
| A vanished server (a paused node whose connections hang): the failover ran, then a scale-up | pass, except the run below |
| The disruption budget follows a dead server | pass |
| The finalizer on delete, and adoption by a new resource | pass |
| One cluster per namespace | pass |
| Pod Security "restricted", the network policy, ingress-nginx and Traefik, the reload of the certificate, a pod with a new address, a cold start of all pods | pass |
| The manual upgrade procedure, on PostgreSQL 18 and 19 | pass |

The operator logs no promote, fence or failover call in these runs: failover stayed `kingresd`'s. In 0.2.1 the failover of a vanished server began about 14 minutes late; on these runs it begins after about 30 to 120 seconds.

**Not proved:** storage classes other than the local provisioner; managed Kubernetes services (expected to work, not tested by the project); the packaging of PostgreSQL 19 for the earliest runs (the PostgreSQL 19 image was the released 0.2.0 image with the branch `kingresd` copied over it; the later runs built the images from the branch tree); any automatic upgrade.

## Known issue under follow-up: a paused failover under a DNS outage

On one PostgreSQL 19 run on Kubernetes 1.37.0 (the first of two), the failover of a vanished server started after 40 s and then **paused** in its step "Make the catalog follow", with a refused connection to a peer (`could not connect to node ...`). The PostgreSQL log shows name resolution failing for about four minutes during the pause, probably because a cluster DNS (CoreDNS) replica was on the paused node. The failover stayed paused after the node came back, and the scale-up and the disruption-budget check after it failed. A second run, with the CoreDNS pods moved off the victim node first, passed, and so did the same scenario on PostgreSQL 18 (both Kubernetes versions). This is the failover of `kingresd`, not of the operator, and it is **being followed up apart**; until it is closed, do not count on a paused failover finishing by itself when the cluster DNS is lost together with a server, and keep the cluster DNS replicas away from a single node. See [[Runbooks]] and [[Limitations and Known Issues]].

## Limits of the first version

Not supported: OpenShift's restricted user numbers (the image runs as 10001), an ARM server image, an IPv6-only cluster, more than one cluster per namespace, one REST certificate per pod (the certificate is shared), volume expansion by the operator, a second volume for the WAL, and a Gateway API route for the console. The resource `KingresCluster` has fewer settings than the chart (no `extraEnv`, `tolerations` or metrics token). `initial.networkRules` is refused: set the network access in the console after the formation. Drift is found by a hash, not by comparing the live object, so do not edit the objects of the operator by hand; change the resource. The operator pod has no NetworkPolicy of its own and its metrics and health ports are plain HTTP: restrict them yourself where the network is shared. Replacing the operator's own CA has no overlap (years away).
