---
title: Topic of the day — the Flux Operator's Web UI, and the "page" it returns 200 for instead of 404
date: 2026-12-22
domain: daily
tags: [daily, gitops-and-delivery]
stack: [flux, kubernetes, kind]
summary: The Flux Operator ships an embedded Web UI with no install step of its own — stood it up in kind, watched it show a real GitOps sync succeed and then fail, and found its API returns HTTP 200 for a path that doesn't exist, which breaks curl -o /dev/null -w "%{http_code}" as a health check against it.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (kubectl server v1.37.0) · flux-operator Helm chart `oci://ghcr.io/controlplaneio-fluxcd/charts/flux-operator` version 0.65.0 (pulled fresh, no pin available upstream) · Flux distribution v2.10.2 (helm-controller v1.7.3, kustomize-controller v1.10.3, notification-controller v1.10.2) reconciled by the operator from a `FluxInstance`, not applied with `flux install`
verified: 2026-12-22
duration: 30 min
risk: low
---

## Why this topic

[[topics]] lists "GitOps and delivery — Argo CD, Flux, progressive delivery" in scope. The only
existing Flux document here, [[2026-12-13-flux-oci-layer-digest-verification]], installs Flux's core
controllers directly from `install.yaml` and never touches the Flux Operator or any UI — its own
`env` line says so explicitly ("applied from the official `install.yaml` core manifest with
`kubectl apply`, not `flux install`"). That document is about source integrity on the way in; this
one is about the thing that watches the result, and it uses a different install path entirely (an
operator + CRD, not a controller manifest), so it is a genuinely different angle on the same stack,
not a repeat.

**Flux Operator's Web UI went GA with Flux v2.8.0, announced 2026-02-24** — ["Announcing Flux 2.8
GA"](https://fluxcd.io/blog/2026/02/flux-v2.8.0/): "a new release of Flux Operator comes with a
dedicated Flux Web UI." Flux v2.9 (2026-06, [announcement](https://fluxcd.io/blog/2026/06/flux-v2.9.0/))
extended it with a workload dashboard and a pod log viewer. The [Flux Operator
roadmap](https://fluxoperator.dev/roadmap/), fetched 2026-12-22, lists the UI's MVP (SSO, multi-tenant
RBAC) as shipped in Q4 2025 and a UI GA milestone still provisional for Q1 2027 — so "GA" in the blog
title refers to the Flux distribution release the UI shipped alongside, not a separate UI maturity
claim. Worth knowing before trusting it as a production dashboard: the UI itself is still pre-GA by
the project's own roadmap, nine-plus months after the "Announcing ... GA" post.

Install instructions came from the [Flux Operator installation
guide](https://fluxoperator.dev/docs/guides/install/) (Helm command) and the [Get Started
page](https://fluxoperator.dev/get-started/) (the `FluxInstance` manifest shape), both fetched
2026-12-22. The [Web UI standalone-install
page](https://fluxoperator.dev/docs/web-ui/standalone-install/), same fetch date, names the access
path — and turned out to be wrong about one concrete detail, see Traps.

## 30-minute lab

### 1. Cluster and the operator

```bash
kind create cluster --name daily-flux --wait 90s

helm install flux-operator oci://ghcr.io/controlplaneio-fluxcd/charts/flux-operator \
  --namespace flux-system \
  --create-namespace

kubectl -n flux-system wait --for=condition=available deploy/flux-operator --timeout=90s
```

This pulled chart `0.65.0` from the OCI registry — there is no documented version to pin to, the
install guide doesn't name one.

### 2. Hand it a FluxInstance, not `flux install`

```yaml title="flux-instance.yaml"
apiVersion: fluxcd.controlplane.io/v1
kind: FluxInstance
metadata:
  name: flux
  namespace: flux-system
spec:
  distribution:
    version: "2.x"
    registry: "ghcr.io/fluxcd"
    artifact: "oci://ghcr.io/controlplaneio-fluxcd/flux-operator-manifests"
  components:
    - source-controller
    - kustomize-controller
    - helm-controller
    - notification-controller
  cluster:
    type: kubernetes
    size: medium
    multitenant: false
    networkPolicy: true
    domain: "cluster.local"
```

```bash
kubectl apply -f flux-instance.yaml
kubectl -n flux-system wait fluxinstance/flux --for=condition=ready --timeout=90s
kubectl -n flux-system get pods
```

The official Get Started page applies this through `flux operator install -f flux-instance.yaml`,
the Flux CLI's operator plugin. Plain `kubectl apply` on the same file worked identically here — the
operator reconciles the custom resource regardless of which client created it — but that plugin was
never installed or tried in this sandbox, so only the `kubectl apply` path is actually verified.

### 3. Give it something real to sync

```yaml title="gitops-demo.yaml"
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: podinfo
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/stefanprodan/podinfo
  ref:
    branch: master
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: podinfo
  namespace: flux-system
spec:
  interval: 2m
  path: ./kustomize
  prune: true
  sourceRef:
    kind: GitRepository
    name: podinfo
  targetNamespace: default
```

```bash
kubectl apply -f gitops-demo.yaml
kubectl -n flux-system get gitrepository,kustomization
kubectl -n default get deploy podinfo
```

### 4. Open the UI — and find out the docs named the wrong Service

```bash
kubectl -n flux-system get svc
kubectl -n flux-system port-forward svc/flux-operator 9080:9080
# browse http://localhost:9080
```

### Verify

The Web UI's own backend, not `kubectl`, is the thing under test here — it's a separate process
reading the same CRDs, and it can lag or misreport independently of them.

```bash
curl -s http://localhost:9080/api/v1/resources
```

Expected and observed, Kustomization and GitRepository both reconciled:

```json
{"resources":[
  {"name":"podinfo","kind":"Kustomization","namespace":"flux-system","status":"Ready","message":"Applied revision: master@sha1:22cc9488154ed7ab702cb3977d833e484edc4f81", ...},
  {"name":"podinfo","kind":"GitRepository","namespace":"flux-system","status":"Ready","message":"stored artifact for revision 'master@sha1:22cc9488154ed7ab702cb3977d833e484edc4f81'", ...},
  {"name":"flux","kind":"FluxInstance","namespace":"flux-system","status":"Ready", ...}
]}
```

Then broke it on purpose — pointed the Kustomization at a path that doesn't exist in the repo:

```bash
kubectl -n flux-system patch kustomization podinfo --type=merge -p '{"spec":{"path":"./does-not-exist"}}'
```

`kubectl get kustomization podinfo` immediately showed `Ready: False`, reason `ArtifactFailed`,
message `kustomization path not found: stat /tmp/kustomization-.../does-not-exist: no such file or
directory`. The same `curl .../api/v1/resources` call then returned `"status":"Failed"` for the
`podinfo` Kustomization with that exact message — the UI's API tracked the real failure, not a
cached or stale "Ready".

**But `kubectl -n default get deploy podinfo` still showed `2/2` ready the whole time.** A failed
fetch halts reconciliation; it does not roll back or prune what was already applied. If the check
you actually run is "is the Deployment up", a Flux Kustomization can sit broken indefinitely behind
it and nothing downstream will ever tell you — only the Kustomization's own `Ready` condition (or
this UI) shows it.

### Clean up

```bash
kind delete cluster --name daily-flux
```

## Traps

**The install guide's `kubectl -n flux-system port-forward svc/flux-web 9080:9080` names a Service
that does not exist in chart `0.65.0`.** `kubectl -n flux-system get svc` lists `flux-operator`,
`notification-controller`, `source-controller`, `webhook-receiver` — no `flux-web`. The UI is served
from the `flux-operator` Service itself, on the same port (`9080`) the docs named, just a different
Service name. Port-forwarding `svc/flux-operator` instead works. This could be a docs/chart version
skew rather than a permanent fact — if a future chart reintroduces a separate `flux-web` Service,
check `kubectl get svc` first rather than trusting either name blind.

**Every path under the UI's origin returns HTTP 200, including ones that don't exist.** `curl -s -o
/dev/null -w "%{http_code}" http://localhost:9080/api/v1/instance` returns `200` — and so does the
same command against `/bogus-path-xyz`. Both bodies are byte-identical (`md5sum` matched) to the body
served for `/`: it's the SPA's `index.html` shell, served as a catch-all for any route the backend
doesn't recognize, instead of a 404. **An HTTP 200 from this server proves nothing about whether the
path is real.** The actual API routes (`/api/v1/resources`, `/api/v1/report`, `/api/v1/events`, …)
were found by `grep -oE '/api/[a-zA-Z0-9/_.{}-]{3,40}' ` against the served JS bundle, not from any
documentation page — none of the three official pages fetched for this lab (install guide, web-ui
index, standalone-install) list the API surface at all. If you're scripting a health check against
this service, check the JSON shape of the body, not the status code.

**With no SSO configured, the UI logs you in as `Anonymous` automatically — there is no login
screen.** The first response from `/` sets `Set-Cookie: auth-provider=...` decoding to
`{"authenticated":true,"autoLogin":false,"provider":"Anonymous"}`. That's a reasonable default for a
`kubectl port-forward` session where getting in already proves cluster access, but it means anyone
who can reach the Service directly — a careless `Ingress`, a `NodePort`, a flat pod network — is
already an authenticated UI session with no credential check. The [standalone-install
page](https://fluxoperator.dev/docs/web-ui/standalone-install/) only says to put TLS and SSO in front
of it if exposed through Ingress/Gateway API; it doesn't say the unconfigured default is open, which
is the part worth knowing before anyone wires this into a real Ingress.

## If we applied this here

[[2026-12-13-flux-oci-layer-digest-verification]] would gain a second observability layer almost for
free — the FluxInstance CRD route doesn't replace the `install.yaml` controllers, it's an
alternative way to run the same ones, so adopting the operator there means re-installing via Helm +
FluxInstance rather than layering the UI on top of the existing manifests. [[argocd-helm-ha-install]]
has no equivalent single-pane dashboard question yet — Argo CD ships its own UI by default, so the
comparison would be "is Argo CD's UI's reconciliation status trustworthy the same way," a different
daily topic, not an extension of this one. The RBAC/multi-tenancy half of the Web UI (OIDC, per-tenant
scoping) was not exercised here at all — `multitenant: false` in the FluxInstance above sidesteps it
entirely, and it's the half most relevant to [[argocd-helm-ha-install]]'s HA / multi-team framing.

## Follow-ups

- [ ] Configure `multitenant: true` and OIDC on the FluxInstance and confirm a second, unprivileged kubeconfig actually gets a scoped view in the UI rather than the cluster-wide one seen here 📅 2027-01-05
