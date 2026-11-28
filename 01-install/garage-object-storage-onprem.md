---
title: Garage on the on-prem cluster — an S3 endpoint that fits two nodes
date: 2026-08-16
domain: install
tags: [on-prem, storage, object-storage, s3, data-platform]
stack: [kubernetes, garage, helm, longhorn, ingress-nginx, cert-manager, kubectl]
summary: Stand up an S3-compatible endpoint for Trino, Spark, Airflow, barman-cloud and Longhorn's backup target. One Garage instance at replication factor 1 with Longhorn owning redundancy — and Garage terminates no TLS at all, which is what makes the in-cluster side simpler than MinIO's.
source: handson
env: Garage 2.3.0 (AGPLv3) · Kubernetes 1.31.14 (kubeadm, Calico 3.28.2) · Longhorn 1.7.2 · ingress-nginx chart 4.11.3 · cert-manager 1.16.2 · MetalLB 0.14.8 · Helm 3.22 · in-tree chart at script/helm — run on 3× AWS EC2 t3.medium (2026-11-28), not on bare metal; barman-cloud run earlier on kind (2026-08-17)
verified: 2026-11-28
verifiability: partial
verifiability-note: Sections 1–7, the checklist and a powered-off node ran on EC2 on Longhorn. The ingress was reached through kube-proxy from inside the cluster, never from a LAN workstation — a VPC cannot carry MetalLB L2.
duration: 45–75 min
risk: medium
---

> **Verified 2026-11-28 on three EC2 instances, on Longhorn.** Sections 1–7 and every checklist item
> ran, on the storage this document is written for, and the node under `garage-0` was powered off
> to test the premise the whole design rests on. The premise held for the data and **not** for the
> recovery: the object came back byte-identical on the other node, but only after a human
> force-deleted the pod and six more minutes passed — see [Where this bit us](#where-this-bit-us).
> The ingress was tested through ingress-nginx and its certificate, but from a cluster node rather
> than a LAN workstation, because a VPC cannot carry MetalLB L2.
>
> **Earlier, 2026-08-17, on a two-node kind cluster.** Sections 1–7 were executed and the
> chart values corrected from what the chart actually ships. barman-cloud was driven against the
> resulting endpoint end to end — WAL archived and restored byte-identical, a base backup taken, and
> a restored cluster returning exactly the rows that existed at backup time and none of the ones
> added after it.
>
> That run used kind's local-path provisioner rather than Longhorn, which is what the 2026-11-28 run
> closed. Still not exercised: Longhorn's backupstore writing *backups* into this endpoint — the
> target connected and listed, and the backups themselves went to NFS. See the Follow-ups.

An S3 endpoint for the data platform: [[trino-query-engine-onprem]], [[spark-on-k8s-onprem]],
[[airflow-orchestration-onprem]] remote logging, [[postgresql-cnpg-onprem]]'s barman-cloud backups,
and eventually [[longhorn-backup-target-onprem]].

**Read [[s3-object-storage-options]] first** — it is why this is Garage rather than MinIO or Ceph,
and it records what this choice gives up. The short version: MinIO's open-source line is archived
with an unpatched CVSS 8.8, Ceph does not fit in 4 GB per node, and Garage is built for deployments
this size.

> **The decision is recorded: Garage, 2026-08-16**, in that page's Decision section, with what it
> accepts and what would reverse it. AIStor was rejected on cost rather than capability — if Garage
> disappoints, that is the option to revisit first, and the evaluation behind it does not need
> redoing.

## The two decisions this document makes for you

**One instance, `replication_factor 1`, redundancy owned by Longhorn.** Upstream is explicit that
this factor is not for production — *"There is no redundancy, and data will be unavailable as soon as
one node fails or its network is disconnected. Do not use this for anything else than test
deployments"*
([configuration reference](https://garagehq.deuxfleurs.fr/documentation/reference-manual/configuration/)).
That warning is written for Garage on bare disks. Here the disk underneath is a Longhorn volume
already replicated across both workers, so a node loss means Longhorn reattaches the volume and the
pod restarts on the survivor — an outage, then full read *and write* service.

The alternative, factor 2 across two nodes, is worse for this workload rather than better: upstream
says data then *"remains available in read-only mode when one node is down, but write operations will
fail"* — and it doubles storage on top of Longhorn's own two copies. **Neither option survives a node
loss without interruption.** That is the two-node arithmetic in [[schedulable-node-budget]], not
something Garage does badly.

**No TLS inside Garage.** Garage does not terminate TLS at all — *"The main reason to add a reverse
proxy in front of Garage is to provide TLS to your users"*
([reverse proxy cookbook](https://garagehq.deuxfleurs.fr/documentation/cookbook/reverse-proxy/)).
So the split is clean, and simpler than the MinIO arrangement:

| Client | Route | Scheme |
|---|---|---|
| In-cluster (Trino, Spark, Airflow, CNPG) | Service, directly | **plain HTTP** — no certificate, no CA to trust |
| Workstations, anything off-cluster | ingress-nginx with a cert from the internal CA | HTTPS |

That removes the whole per-runtime CA-truststore problem the MinIO route creates. It also means the
S3 API is unauthenticated-in-transit inside the cluster — acceptable only because that traffic stays
on the Calico overlay; say so out loud rather than discovering it in an audit.

## Prerequisites

| Item | Check | Expected |
|---|---|---|
| Cluster healthy | `kubectl get nodes` | all `Ready` |
| Default StorageClass | `kubectl get storageclass` | `longhorn (default)` — see [[longhorn-storage-onprem]] |
| Helm | `helm version --short` | v3 |
| Ingress controller | `kubectl get ingressclass` | the annotation check in [[ingress-nginx-onprem]] returns one `true` |
| Internal CA issuer | `kubectl get clusterissuer` | `Ready: True` — see [[cert-manager-onprem]] |
| Schedulable node count | `kubectl get nodes -o custom-columns='NODE:.metadata.name,TAINTS:.spec.taints[*].key'` | `2`, matching [[schedulable-node-budget]] |
| `git` on the workstation | `git --version` | any — the chart is not on a Helm repo |

---

## 1. Get the chart

There is no hosted Helm repository. The chart lives in the Garage source tree
([Deploying on Kubernetes](https://garagehq.deuxfleurs.fr/documentation/cookbook/kubernetes/)), so
pin it by checking out a tag rather than tracking a branch:

```bash
git clone https://git.deuxfleurs.fr/Deuxfleurs/garage
cd garage
git checkout v2.3.0
cd script/helm
```

```bash
git describe --tags
```

Record the tag in this document's `env`. A chart consumed from `main` is an unpinned dependency that
changes under you between installs — the same trap as every other chart in this repository.

## 2. Generate the secrets before installing

Two values must exist and must survive reinstalls. Generate them once and keep them where secrets
belong, not in the values file:

```bash
openssl rand -hex 32       # rpc_secret — 32-byte hex, per the configuration reference
openssl rand -base64 32    # admin_token
```

`rpc_secret` identifies the cluster to itself and is mandatory. `admin_token` guards the admin API;
the configuration reference notes that before v2.0 an unset token disabled those endpoints entirely,
while 2.x supports dynamically defined tokens with scopes and expiry — this document uses the simple
static token.

**Corrected 2026-08-17 against the chart.** Two things the first draft got wrong:

- **If `garage.rpcSecret` is empty the chart generates one and stores it in a Secret itself** — its
  own comment says so. Doing nothing is a valid choice; the risk is that a `helm upgrade` which
  regenerates it would split the cluster, so supply your own for anything you intend to keep.
- To supply it, the value is **`garage.existingRpcSecret`** — a Secret name, with the value under the
  key `rpcSecret`. There is **no `adminToken` value in this chart**; the admin token is configured
  through the garage.toml `[admin]` section, via `garage.additionalTopLevelConfig` or an
  `existingConfigMap`.

```bash
kubectl create namespace garage
kubectl -n garage create secret generic garage-rpc \
  --from-literal=rpcSecret='<REDACTED>'
```

```yaml
# then, in the values file
garage:
  existingRpcSecret: garage-rpc
```

Always read the chart's own value names rather than a document's — a Secret nothing reads is a
silent failure, and that is exactly what the first draft of this section produced:

```bash
grep -n -i -A3 'rpcSecret\|existingRpcSecret\|admin' ./garage/values.yaml
```

## 3. Values

Three of these were wrong in the first draft and were corrected against the chart on 2026-08-17.
Read `values.yaml` at your tag rather than trusting any of it:

```yaml title="values-garage.yaml"
garage:
  # A STRING, not a number. The chart ships `replicationFactor: "3"` quoted, and
  # the value is templated straight into garage.toml.
  replicationFactor: "1"

  # LMDB is the default since 0.9.0. See the trap about unclean shutdowns below.
  dbEngine: "lmdb"

deployment:
  # Under `deployment:`, NOT at the top level, and the chart's default is 3.
  # Leave it alone and you get a three-node StatefulSet with two pods Pending.
  replicaCount: 1

image:
  # The chart's own comment reads "default to amd64 docker image". On arm64 the
  # pod never starts; `dxflrs/arm64_garage` is what the 2026-08-17 run used.
  repository: dxflrs/amd64_garage

persistence:
  meta:
    storageClass: longhorn
    size: 5Gi          # chart default is 100Mi
  data:
    storageClass: longhorn
    size: <DATA_SIZE>  # chart default is 100Mi
```

Two things to size deliberately rather than accept:

- **Separate meta and data volumes.** Upstream recommends metadata on the faster device and data on
  the larger one ([real-world cookbook](https://garagehq.deuxfleurs.fr/documentation/cookbook/real-world/)).
  Both are Longhorn here, so the speed argument does not apply — but keeping them apart still means a
  data volume filling up does not take the metadata store down with it.
- **`<DATA_SIZE>` against Longhorn's real capacity.** Longhorn stores two replicas of whatever you
  ask for, so a 40 Gi data volume consumes 80 Gi across the two workers' disks.
  `storageMinimalAvailablePercentage=25` from [[longhorn-storage-onprem]] will refuse to schedule a
  replica onto a nearly full disk, and the failure surfaces as a `Pending` PVC.

Upstream publishes **no RAM or CPU minimum** for a Garage node. That is not the same as "it is
light" — nothing here has been measured. Leave requests unset for the first run and set them from
`kubectl top pod` afterwards, which is also the second follow-up.

## 4. Install

```bash
helm install --create-namespace --namespace garage garage ./garage -f values-garage.yaml
```

```bash
kubectl -n garage get statefulset,pod,pvc
```

The chart deploys a StatefulSet with the meta and data PVCs from its volume-claim templates. Wait
for `1/1`, not merely `Running`.

## 5. Bootstrap the layout — the step that is easy to skip

**A running Garage pod stores nothing until a layout is applied.** This is the trap of the whole
procedure: everything looks healthy, the S3 endpoint answers, and writes fail or vanish because no
node has been assigned a role.

```bash
kubectl exec --stdin --tty -n garage garage-0 -- ./garage status
```

Take the node ID from that output, then assign it a zone and a capacity
([quick start](https://garagehq.deuxfleurs.fr/documentation/quick-start/)):

```bash
kubectl exec -n garage garage-0 -- ./garage layout assign -z <ZONE> -c <CAPACITY> <NODE_ID_PREFIX>
```

```bash
kubectl exec -n garage garage-0 -- ./garage layout apply --version 1
```

`assign` stages a change; **`apply` is what commits it**, and the version number is not optional.
`-c` is the capacity this node contributes — omit it and the node holds no data.

```bash
kubectl exec -n garage garage-0 -- ./garage status
```

The node should now show its role, zone and capacity rather than only being connected.

**Observed 2026-08-17.** Before `assign`, `garage status` listed the node under a heading that reads
**`==== HEALTHY NODES ====`** with `NO ROLE ASSIGNED` in the Capacity column — the pod was `1/1` and
upstream's own output called it healthy while it stored nothing. `assign` replied *"Role changes are
staged but not yet committed"*, and only after `apply` did the row carry `dc1` and a capacity.

## 6. Expose it

**In-cluster** consumers use the Service directly, over plain HTTP:

```text
http://garage.garage.svc.cluster.local:3900
```

Confirm the actual Service name and port from the chart rather than trusting that line — it is the
one value here most likely to differ:

```bash
kubectl -n garage get svc
```

On the 2026-08-17 run the chart created **`garage`** and **`garage-headless`**, both exposing
**3900** (S3 API) and **3902**, which makes the in-cluster URL above correct as written for a release
named `garage` in a namespace named `garage`. The 2026-11-28 run created the same two.

**Every client must sign for region `garage`.** The chart writes `s3_region = "garage"` into
`garage.toml`, and Garage rejects a request signed for any other region. Three consumers on
2026-11-28 each defaulted to a different AWS region and each got a bare `400`:

| Client | Signed for | Where to set `garage` |
|---|---|---|
| barman-cloud ([[postgresql-cnpg-onprem]]) | `us-east-1` | `ObjectStore` → `s3Credentials.region`, a Secret key |
| S3A ([[spark-on-k8s-onprem]]) | `us-east-2` | `spark.hadoop.fs.s3a.endpoint.region` |
| Longhorn backup target ([[longhorn-backup-target-onprem]]) | the region segment you type | `s3://<BUCKET>@garage/` |

The client never says why. barman logged `An error occurred (400) when calling the HeadBucket
operation: Bad Request`; S3A logged `Status Code: 400 … null: null`. The reason is only in Garage's
own log, so that is where to look first:

```bash
kubectl -n garage logs garage-0 -c garage | grep 'unexpected scope'
```

```text
error 400 Bad Request, Authorization header malformed, unexpected scope: '20261128/us-east-1/s3/aws4_request', expected: '20261128/garage/s3/aws4_request'
```

**Off-cluster** access goes through ingress-nginx with a certificate from the internal CA:

```yaml title="garage-ingress.yaml"
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: garage-s3
  namespace: garage
  annotations:
    cert-manager.io/cluster-issuer: <INTERNAL_CA_ISSUER>
    # S3 clients upload objects far larger than the 1 MiB default. Without this,
    # uploads fail at 413 — the same trap recorded in [[ingress-nginx-onprem]].
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
spec:
  ingressClassName: nginx
  tls:
    - hosts: [<S3_HOST>]
      secretName: garage-s3-tls
  rules:
    - host: <S3_HOST>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <GARAGE_SVC>
                port:
                  number: 3900
```

Path-style addressing keeps this to one hostname. Virtual-host style (`<BUCKET>.<S3_HOST>`) needs a
wildcard DNS record and a wildcard certificate; newer AWS SDKs default to virtual-host style, so
every client will need path-style set explicitly — decide which, and write it down.

## 7. A bucket and a scoped key

```bash
kubectl exec -n garage garage-0 -- ./garage bucket create <BUCKET>
kubectl exec -n garage garage-0 -- ./garage key create <KEY_NAME>
```

`key create` prints the access key and secret. **They are shown once** — capture them into the
consumer's Secret, not into a terminal you will close.

```bash
kubectl exec -n garage garage-0 -- ./garage bucket allow --read --write <BUCKET> --key <KEY_NAME>
```

Grant `--owner` only where the key genuinely needs to manage the bucket itself.

> **Garage has no bucket policies.** It implements none of the S3 policy endpoints and uses
> *"its own system instead, built around a per-access-key-per-bucket logic"*
> ([S3 compatibility](https://garagehq.deuxfleurs.fr/documentation/reference-manual/s3-compatibility/)).
> Access scoping is real, but any procedure written against `PutBucketPolicy` — including the scoped-key
> checks in [[minio-object-storage-onprem]] — has to be rewritten against `bucket allow`, not
> re-pointed at a new endpoint.

---

## Verification checklist

Every item states a pass condition precisely enough to be wrong, and several name the false pass
sitting next to them.

- [x] `kubectl -n garage get pod` — `1/1`, not merely `Running`. 2026-11-28: `1/1` after 20 s
- [x] `garage status` shows the node **with a role, zone and capacity**. **False pass:** a node
  appears in `status` as soon as it is connected, before any layout exists — and stores nothing.
  Watched both sides 2026-11-28: `NO ROLE ASSIGNED` under `HEALTHY NODES`, and a `bucket create` in
  that state failed `InternalError (500): Internal error: Layout not ready`; after `apply`, `dc1`
  and the capacity. `-c 8G` displays as `7.5 GiB` — the flag is decimal gigabytes, the display is
  binary
- [x] `garage layout show` reports the applied version, and it is the version you applied —
  `Current cluster layout version: 1`
- [x] `kubectl -n longhorn-system get volumes.longhorn.io` — both Garage volumes `attached` / **`healthy`**, not merely `attached`.
  2026-11-28: `healthy` only after fixing the StorageClass replica count in [[longhorn-storage-onprem]] — with that
  document's earlier command, a PVC from the same StorageClass came up `degraded`
- [x] Put an object with the scoped key, record its checksum, get it back, **checksums match** — 4 KiB
  and 32 MiB objects, md5 identical
- [x] **The object survives the pod being destroyed.** `kubectl -n garage delete pod garage-0`, wait for the StatefulSet to bring it back, then get the object again and compare checksums. This is the check that tests the storage layer rather than the API.
  2026-11-28: the replacement pod landed on the *other* worker, Longhorn reattached both volumes there,
  and the 32 MiB object's md5 matched
- [x] **The object survives the node being powered off** — and the endpoint does not come back on its
  own. See [Where this bit us](#where-this-bit-us): byte-identical after recovery, but recovery needed a
  forced pod delete and about six minutes more
- [x] **A multipart upload completes.** Verified 2026-08-17: a 32 MiB `aws s3 cp` round-tripped with matching md5, and the explicit API path — `create-multipart-upload`, two `upload-part`, `list-parts`, `complete-multipart-upload`, plus `abort-multipart-upload` — all succeeded. S3A and barman-cloud both depend on this, and a single small `PutObject` exercises none of it
- [x] **The scoped key is denied on a bucket it was not granted.** Create a second bucket, do not grant the key, and confirm the write is refused. **Run the denial** — a key that works where it should proves nothing about where it should not.
  2026-11-28: `PutObject` and `ListObjectsV2` on the ungranted bucket both `AccessDenied … Operation is not allowed for this key`; the same key's write to its own bucket succeeded in the same minute
- [x] An unimplemented endpoint returns **501 Not Implemented** (try `GetBucketPolicy`). This confirms both that you are talking to Garage and that the client tolerates the boundary —
  `HTTP/1.1" 501`, `Unimplemented action: GetBucketPolicy`
- [x] From a workstation with the internal CA trusted and **no `-k`**: `https://<S3_HOST>/` completes the TLS handshake. **False pass:** a `curl` from inside the cluster to the Service proves nothing about the ingress path — it never touches ingress-nginx or the certificate.
  2026-11-28, from a cluster node to the **ingress address** (`--resolve <S3_HOST>:443:<INGRESS_IP>`),
  which does go through ingress-nginx and its certificate: `verify=0`, issuer the internal CA, `403`
  for the unauthenticated request; the same `curl` without `--cacert` failed. Not from a LAN machine.
  `openssl x509 -noout -subject` prints an empty `subject=` — the ingress-shim certificate carries the
  name only in its SAN, which is correct
- [x] An upload larger than 1 MiB succeeds **through the ingress route**, not only through the Service — this is what `proxy-body-size` is for.
  Watched both 2026-11-28: a 5 MiB `PutObject` through the ingress returned an ETag; with the annotation
  removed the same upload failed `An error occurred (413) … Request Entity Too Large`
- [x] Deleting a test bucket frees space: Longhorn's used capacity for the data volume drops —
  **but only after two delays you have to wait out or trigger.** See [Where this bit us](#where-this-bit-us);
  checked immediately, this fails on a correct system

## Rollback

```bash
kubectl -n garage delete ingress garage-s3
helm uninstall garage -n garage
```

**`helm uninstall` leaves the `garagenodes.deuxfleurs.fr` CRD behind** — the Kubernetes cookbook says
so explicitly. Remove it only if nothing else expects it:

```bash
kubectl get crd garagenodes.deuxfleurs.fr
kubectl delete crd garagenodes.deuxfleurs.fr
```

**The PVCs outlive the release.** A StatefulSet's volume-claim templates are not deleted by
`helm uninstall`, which is the behaviour you want on an accident and the one that silently keeps data
after a deliberate removal:

```bash
kubectl -n garage get pvc            # still there
kubectl -n garage delete pvc --all   # destroys every object stored — no undo
kubectl delete namespace garage
```

Anything holding data in this bucket — CNPG backups, Airflow logs, Iceberg tables — loses it here.
Check what points at this endpoint before running that line.

## Where this bit us

From the 2026-11-28 run on EC2 and Longhorn.

**The node-loss premise holds for the data and not for the recovery.** The design above says a node
loss means "Longhorn reattaches the volume and the pod restarts on the survivor". The worker under
`garage-0` first had kubelet stopped, then was powered off (UTC, 2026-11-28):

| Time | What happened |
|---|---|
| 19:47:49 | kubelet stopped on the worker. The Garage container kept running |
| ~19:48:30 | Node `Unknown` (`NotReady`). Kubernetes marks every pod on such a node unready; the Service's endpoint went `ready=false`, and from the first valid probe on (19:52) in-cluster clients got `Connection refused` from the ClusterIP |
| ~19:53 | Eviction marked `garage-0` for deletion. It stayed `Terminating` — a StatefulSet does not create a replacement until the old pod is confirmed gone, and nothing can confirm it on a node without a kubelet. Longhorn's `node-down-pod-deletion-policy` was `do-nothing`, its default |
| 19:54:50 | Instance powered off. No change: still `Terminating`, still refused |
| 19:58:07 | `kubectl -n garage delete pod garage-0 --force --grace-period=0` |
| 19:58–20:04 | The new pod went to the surviving worker and sat with `Multi-Attach error … Volume is already exclusively attached to one node` until the attach-detach controller force-detached |
| 20:04:20 | `1/1` on the survivor; the probe object read back with the same md5 |

So "Longhorn owns redundancy" is true for the bytes. The endpoint was down for 16 minutes, and it
would have stayed down without the forced delete. Two documented ways to remove the human —
Longhorn's `node-down-pod-deletion-policy: delete-both-statefulset-and-deployment-pod`, and the
Kubernetes `node.kubernetes.io/out-of-service` taint for non-graceful shutdown — were **not** run here.

Probe from a pod on a node you are *not* breaking. The first S3 probe in this run lived on the stopped
node, and reported `DOWN` for the wrong reason — `kubectl exec` needs that node's kubelet.

**"Deleting a bucket frees space" failed twice before it passed.** After uploading 200 MiB and then
deleting every object and the bucket:

| When | Filesystem used | Longhorn `actualSize` |
|---|---|---|
| after upload | — | 490,496,000 |
| bucket deleted, +120 s | 245,216 KB | 490,496,000 |
| +21 min (past Garage's block GC) | 1,572 KB | 490,496,000 |
| after `fstrim` on the volume's mount | — | 240,939,008 |

Garage deletes unreferenced blocks only after `BLOCK_GC_DELAY` — 600 seconds, in
`src/block/manager.rs` at v2.3.0. Longhorn then keeps counting freed filesystem blocks until the
filesystem is trimmed. Run it on the node holding the volume:

```bash
sudo fstrim -v /var/lib/kubelet/pods/<POD_UID>/volumes/kubernetes.io~csi/<PV_NAME>/mount
```

Longhorn documents a `filesystem-trim` recurring-job task for doing this on a schedule; it was not run
here.

**The prerequisite Longhorn install made every volume `degraded`.** [[longhorn-storage-onprem]]'s
command at the time set `defaultReplicaCount=2`, which does not reach the `longhorn` StorageClass; a
PVC came up with three replicas, one unschedulable. Garage's two volumes were `healthy` only after
`persistence.defaultClassReplicaCount=2`. That document is corrected.

**Every non-Garage-aware client signed for the wrong region.** Section 6 now says so, with the line to
grep for. Three clients, three different defaults, the same bare `400`.

What went right: every corrected value in sections 2–3 matched the chart at v2.3.0; the layout trap
reproduced exactly as the 2026-08-17 note describes; the denial, the 501 and the 413 each failed the
way the checklist says they should.

## Failure points documented upstream

These come from Garage's own documentation. The layout entry was hit, on both runs.

**LMDB and unclean shutdowns** — LMDB is the default engine since 0.9.0 and the configuration
reference notes limitations "regarding unclean shutdowns and architecture portability". On
Kubernetes, an unclean shutdown is a routine event: an OOMKill, a node loss, an eviction. Worth
knowing before it happens rather than after. ([configuration reference](https://garagehq.deuxfleurs.fr/documentation/reference-manual/configuration/))

**A layout that was assigned but never applied** — `assign` alone changes nothing. Section 5.

**Replication factor 1 is documented as test-only** — *"Do not use this for anything else than test
deployments."* This document takes that route deliberately, with Longhorn underneath, and says so;
it is a decision to re-make if the storage layer ever changes. ([configuration reference](https://garagehq.deuxfleurs.fr/documentation/reference-manual/configuration/))

**No object versioning** — *"Garage does not (yet) support object versioning"*, and
`GetBucketVersioning` is a stub returning "not enabled". There is no S3-level recovery from an
overwrite or a mistaken delete; whatever protects this data has to sit elsewhere.
([S3 compatibility](https://garagehq.deuxfleurs.fr/documentation/reference-manual/s3-compatibility/))

**No object lock, no server-side-encryption endpoints, partial lifecycle** — lifecycle supports only
`AbortIncompleteMultipartUpload` and `Expiration`. A retention policy expressed any other way will
not be enforced. (same page)

**Missing endpoints return 501** — clients that treat 501 as a transport error rather than a
capability answer will retry it. (same page)

## Follow-ups

- [ ] Re-point the four consumers at this endpoint — the procedure is now written, [[s3-consumer-wiring]], but nobody has run it. [[trino-query-engine-onprem]], [[spark-on-k8s-onprem]], [[postgresql-cnpg-onprem]] and [[airflow-orchestration-onprem]] still carry `https://` and a CA-trust requirement written for MinIO, which Garage does not need in-cluster 📅 2026-08-30
- [ ] Set resource requests from `kubectl top pod` under a real load — upstream publishes no minimum, so the first numbers have to be measured rather than copied
- [x] Prove barman-cloud against Garage — done 2026-08-17: `check-wal-archive`, WAL archive and restore byte-identical, `barman-cloud-backup`, `backup-list`, and a `barman-cloud-restore` into a separate cluster that came up with exactly the rows present at backup time and none added after it, with WAL fetched back from Garage during recovery
- [ ] Prove **Longhorn's backupstore** against Garage. 2026-11-28 got as far as the target: `s3://<BUCKET>@garage/` reported `available: true`, `@us-east-1` and a missing bucket both reported `false` with the reason. No backup was written to Garage — that run's backups went to an off-cluster NFS export, per [[longhorn-backup-target-onprem]]. **Could not be done on kind:** `iscsid` refuses to start inside a rootless-podman node — the unit is skipped by `ConditionVirtualization=!private-users`, and run by hand it exits with `failed to mlockall`. Needs a rootful container runtime, a Linux host, or real VMs 📅 2026-09-15
- [x] Re-run sections 3–5 with **Longhorn** as the StorageClass — done 2026-11-28 on EC2, including a powered-off node. The data premise held; the recovery premise did not, see Where this bit us
- [ ] Pick and test a way to recover from node loss without a human: Longhorn's `node-down-pod-deletion-policy`, or the `out-of-service` taint. Until then the S3 endpoint's recovery time is "however long until someone force-deletes `garage-0`, plus six minutes" 📅 2026-12-15
- [ ] Decide the retention story now that lifecycle is `Expiration`-only, before Airflow logs and WAL archives accumulate

## Related

[[s3-consumer-wiring]] — the standard procedure for re-pointing the four consumers below at this
endpoint instead of the MinIO one they were written against.
[[s3-object-storage-options]] — why Garage, what it gives up, and what would reverse the decision.
[[minio-object-storage-onprem]] — the incumbent this replaces. Kept as the record; its scoped-key checks do not port directly, because Garage has no bucket policies.
[[longhorn-storage-onprem]] — owns redundancy under this deployment, which is the whole reason factor 1 is defensible.
[[schedulable-node-budget]] — where the two-node write-availability limit comes from.
[[ingress-nginx-onprem]] — terminates the TLS Garage does not, and the source of the `proxy-body-size` trap.
[[cert-manager-onprem]] — issues the certificate the ingress presents.
[[longhorn-backup-target-onprem]] — a consumer, and the one with a circularity problem: a cluster's backups living inside that cluster.
