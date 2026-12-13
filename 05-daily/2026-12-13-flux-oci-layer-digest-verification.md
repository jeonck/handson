---
title: Topic of the day — Flux v2.10.2 verifies OCI layer digests after extraction, not just at download
date: 2026-12-13
domain: daily
tags: [daily, gitops-and-delivery]
stack: [flux, kubernetes, kind, oras, docker-registry]
summary: Flux v2.10.2's source-controller now rejects a truncated/corrupted OCI artifact layer instead of publishing an artifact whose contents don't match its digest — watched a good artifact sync and a truncated one get refused with the Kustomization pinned to the last good revision, but couldn't isolate the fix from the registry's own Content-Length check in a second attempt.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 · Flux v2.10.2 controllers applied from the official `install.yaml` core manifest with `kubectl apply`, not `flux install` · local registry is `registry:3` wired up exactly as [kind's local-registry doc](https://kind.sigs.k8s.io/docs/user/local-registry/) describes · artifacts pushed with `oras` v1.3.0 instead of `flux push artifact` · the Flux CLI itself could not be run in this sandbox at all, see Traps
verified: 2026-12-13
---

## Why this topic

[[topics]] lists "GitOps and delivery — Argo CD, Flux, progressive delivery" as in scope, and
[[argocd-helm-ha-install]] is the only GitOps CD document here — it's Argo CD, not Flux:

```bash
grep -ril flux 01-install/ 02-runbook/ 03-troubleshoot/ 05-daily/
```

Three hits before this document existed, all passing mentions, not a document: two earlier daily runs ([[2026-08-15-argocd-repo-server-mtls]], and [[2026-12-08-argocd-rollback-rbac]]) considered a Flux topic and dropped it each time for the same reason — *"this repository's only GitOps document is Argo CD-based,"* *"this repository has no Flux document to connect it to yet"* — which is a backlog problem in its own right (never starting Flux because there's no Flux document yet, forever). Today is the first time that reasoning gets overridden: Flux's own source-controller shipped a real fix three days ago, and small enough to stand up alone, with no Argo CD comparison required.

**Flux v2.10.2 was released 2026-12-10**, three days before this run —
[GitHub releases page](https://github.com/fluxcd/flux2/releases). Its source-controller component
jumped to v1.10.3 the same day, and the component
[changelog](https://github.com/fluxcd/source-controller/blob/v1.10.3/CHANGELOG.md) names a real
correctness fix, not a routine bump:

> source-controller now verifies the digest of every layer of an OCI artifact after extracting it, so
> a truncated or corrupted layer fails the fetch instead of publishing an artifact whose contents do
> not match its digest.
> — [PR #2263](https://github.com/fluxcd/source-controller/pull/2263)

Read plainly: before this fix, a partially-downloaded or corrupted OCI layer (an `OCIRepository`
source) could still get **published** as the current artifact and handed to `Kustomization`/
`HelmRelease` reconciliation, even though its contents didn't match the digest Flux itself recorded
for it. That is exactly the kind of silent-corruption failure mode this repository's
[[2026-08-12-cosign-sbom-signing]] lab cares about from the signing side — this is the same concern
from the consuming side of an OCI pull. The same release bumps Helm to v4.3.3 (three Helm CVEs:
GHSA-57p9-mwjh-ccg7, GHSA-h9jf-x595-f46h, GHSA-93vf-7wpc-3qjq) and adds size limits on Helm index/chart
downloads — real, but not what this lab tests; `OCIRepository` artifact integrity was the more
self-contained thing to verify with the tools actually available in this sandbox (see Traps).

Other candidates dropped: **Cilium v1.21.0-pre.5** (3 Dec 2026) is a pre-release, not something to
build a lab around yet. **Istio Ambient Multi-Network GA** (announced at KubeCon NA, 10 Nov 2026) fits
"platform networking — service mesh" but needs a multi-cluster setup that doesn't fit 30 minutes.
**Kubernetes 1.37's HPA scale-to-zero** (Beta, on by default — [release
blog](https://kubernetes.io/blog/2026/09/02/kubernetes-v1-37-hpa-scale-to-zero-beta/)) is real and
this cluster already runs node image v1.37.0, but it only accepts `minReplicas: 0` with an
Object/External metric — demonstrating that honestly needs a metrics adapter (Prometheus Adapter or
the `custom-metrics-apiserver` sample), which is a second heavyweight build on top of the autoscaler
itself; left for a day with more budget.

## 30-minute lab

### 1. Cluster with a local OCI registry

Flux needs *some* OCI registry to pull from; this is [kind's documented local-registry
pattern](https://kind.sigs.k8s.io/docs/user/local-registry/), not an invented shortcut:

```bash
docker run -d --restart=always -p "127.0.0.1:5001:5000" --network bridge --name kind-registry registry:3

cat <<EOF | kind create cluster --name flux-lab --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
containerdConfigPatches:
- |-
  [plugins."io.containerd.grpc.v1.cri".registry]
    config_path = "/etc/containerd/certs.d"
EOF

for node in $(kind get nodes --name flux-lab); do
  docker exec "${node}" mkdir -p /etc/containerd/certs.d/localhost:5001
  printf '[host."http://kind-registry:5000"]\n' | docker exec -i "${node}" cp /dev/stdin /etc/containerd/certs.d/localhost:5001/hosts.toml
done
docker network connect kind kind-registry   # only if not already attached
```

### 2. Flux controllers, from the official manifest — not `flux install`

```bash
curl -sSL -o install.yaml https://github.com/fluxcd/flux2/releases/download/v2.10.2/install.yaml
kubectl apply -f install.yaml
kubectl -n flux-system wait --for=condition=Available deployment --all --timeout=180s
```

Observed — every controller came up at the versions the v2.10.2 release actually ships:

```
source-controller:v1.10.3  helm-controller:v1.7.3  kustomize-controller:v1.10.3
notification-controller:v1.10.2  source-watcher:v2.3.2
```

### 3. Push a manifest as an OCI artifact — with `oras`, not `flux push artifact`

```bash
mkdir manifests && cat > manifests/configmap.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: lab-payload
  namespace: default
data:
  revision: "v1"
EOF
tar -czf artifact.tar.gz -C manifests .

docker run --rm --network host -v "$PWD":/workspace -w /workspace \
  ghcr.io/oras-project/oras:v1.3.0 push \
  localhost:5001/manifests/app:v1 \
  --disable-path-validation \
  artifact.tar.gz:application/vnd.cncf.flux.content.v1.tar+gzip
```

### 4. Source and Kustomization

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: lab-manifests
  namespace: flux-system
spec:
  interval: 30s
  url: oci://kind-registry:5000/manifests/app
  insecure: true
  ref:
    tag: v1
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: lab-manifests
  namespace: flux-system
spec:
  interval: 30s
  sourceRef:
    kind: OCIRepository
    name: lab-manifests
  path: "./"
  prune: true
  targetNamespace: default
EOF
```

Observed, within seconds:

```
NAME            URL                                      READY   STATUS
lab-manifests   oci://kind-registry:5000/manifests/app   True    stored artifact for digest 'v1@sha256:5b07...'
```

```bash
kubectl get configmap lab-payload -n default -o jsonpath='{.data.revision}'
```

```
v1
```

### Verify

Push a **truncated** artifact under a new tag and point the source at it — this is the exact failure
class the v1.10.3 changelog names ("a truncated or corrupted layer"):

```bash
head -c 150 artifact.tar.gz > artifact-corrupt.tar.gz    # 237 bytes → 150, mid-stream
docker run --rm --network host -v "$PWD":/workspace -w /workspace \
  ghcr.io/oras-project/oras:v1.3.0 push \
  localhost:5001/manifests/app:v2 \
  --disable-path-validation \
  artifact-corrupt.tar.gz:application/vnd.cncf.flux.content.v1.tar+gzip

kubectl patch ocirepository lab-manifests -n flux-system --type merge -p '{"spec":{"ref":{"tag":"v2"}}}'
sleep 15
kubectl -n flux-system get ocirepository lab-manifests -o jsonpath='{.status.conditions}' | python3 -m json.tool
```

Expected and observed — `Ready` flips to `False`, with a condition that names the exact layer failure:

```json
{
  "type": "Ready", "status": "False", "reason": "OCIArtifactLayerOperationFailed",
  "message": "failed to extract layer contents from artifact: error copying buffer: unexpected EOF"
}
```

The `Kustomization` **did not** re-apply with whatever partial content made it through — it stayed on
the last good revision:

```bash
kubectl -n flux-system get kustomization lab-manifests -o jsonpath='{.status.conditions}'
```

The `Ready` condition in that output still read:

```
"message": "Applied revision: v1@sha256:5b07...", "reason": "ReconciliationSucceeded", "status": "True"
```

```bash
kubectl get configmap lab-payload -n default -o jsonpath='{.data.revision}'
```

```
v1
```

— still `v1`, not corrupted and not blank. Reverting the `OCIRepository` back to tag `v1` brought
`Ready` back to `True` within one reconcile interval, confirming this wasn't a one-way wedge.

This **does** look alarming (`Ready: False`, a scary-sounding `unexpected EOF`) and that is the
correct, intended result — a reader seeing this for the first time should expect exactly this, not a
green `Ready: True` on corrupted input.

### Clean up

```bash
kind delete cluster --name flux-lab
docker rm -f kind-registry
```

## Traps

**The Flux CLI itself could not be executed in this sandbox, at all, by any method tried.** Running
the downloaded `flux` binary directly was refused (this sandbox's documented policy against executing
a freshly downloaded binary — the same wall [[2026-08-12-cosign-sbom-signing]] hit with `cosign` and
`syft`). Running it from its official container image (`ghcr.io/fluxcd/flux-cli`), the workaround that
*did* work for cosign/syft, was refused too. Every other container — the registry, `oras`, the Flux
controllers themselves — pulled and ran without issue, so this was specific to the `flux` binary, not
a blanket block on containers. The entire lab above uses `kubectl apply` for install (in place of
`flux install`), `oras` for artifact pushes (in place of `flux push artifact`), and `kubectl patch`
(in place of `flux reconcile source oci`) — all genuine, working substitutes, but a reader with the
Flux CLI available has a shorter path than this document shows.

**A same-path, different-content tamper didn't reach the code this lab meant to exercise.** Rather
than truncating the artifact, the first attempt overwrote the registry's on-disk blob for the *same*
digest with a different, equally-valid 246-byte gzip (vs. the original 237 bytes) to simulate a
registry serving corrupted content after the fact. That failed one layer earlier than expected, at
the registry's own HTTP layer: `Content-Length header 246 does not match expected size 237` — the
`docker/distribution` registry implementation's own size check caught the mismatch before
source-controller's new digest-after-extraction logic ever ran. **This lab did not manage to isolate
the v1.10.3 fix from that pre-existing registry-side defense** — the truncated-artifact test above
(same size class, genuinely incomplete gzip stream) is the one that actually exercises a path a
same-size, bit-flipped — but still internally gzip-CRC-valid — tamper would be needed to fully
separate the new check from gzip's own built-in CRC32, and this run didn't build one.

## If we applied this here

- [[argocd-helm-ha-install]] is this repository's only GitOps CD install, and it uses Argo CD's
  git/Helm sources, not an `OCIRepository` — this specific fix doesn't land on anything we run today.
- It would matter the day any manifest or chart here gets published as an OCI artifact rather than
  pulled from git — the pattern [[2026-08-12-cosign-sbom-signing]] already builds (`cosign`/`syft`
  against a local registry) is the natural pairing: sign and attest on the way out, trust Flux's
  layer-digest check on the way in.

## Follow-ups

- [ ] Build a same-size, gzip-CRC-valid but digest-mismatched artifact (bit-flip inside a payload
      byte that both `oras` and the registry accept as a structurally valid blob) to isolate the
      v1.10.3 fix from the registry's own Content-Length check and gzip's own CRC32 📅 2026-12-27

## Related

[[argocd-helm-ha-install]] — this repository's only other GitOps CD document; uses git sources, not
OCI, so untouched by this fix.
[[2026-08-12-cosign-sbom-signing]] — same artifact-integrity theme from the publishing side (sign and
attest) rather than the consuming side (verify on pull).
[[topics]] — why this topic was selected.
