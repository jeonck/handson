---
title: Topic of the day — Istio's prometheus.istio.io/scrape-targets merges a second app metrics port, and a dead target still returns 200
date: 2026-12-24
domain: daily
tags: [daily, platform-networking]
stack: [kubernetes, istio, kind]
summary: Service mesh has never been covered in this repository despite being named in scope — installed Istio 1.32.2 on kind, sidecar-injected a pod with two separate application metrics endpoints, and watched pilot-agent's multi-target scrape-merge feature combine both with Envoy's own stats into one endpoint, including the admission-time rejection and the silent partial failure that still comes back HTTP 200.
source: daily-topic
env: kind v0.33.0 (node image kindest/node:v1.36.1, kubectl client v1.37.4, server v1.36.1) · Istio 1.32.2 (istioctl, profile=minimal) · prom/node-exporter:v1.9.1 · busybox:1.36 · Docker 29.4.2 with the containerd image store
verified: 2026-12-24
duration: 30 min
risk: low
---

## Why this topic

[[topics]] lists "Platform networking — ingress, Gateway API, service mesh, DNS" explicitly, and a
repo-wide search for `istio`, `linkerd`, `cilium`, or "service mesh" turns up nothing outside
`topics.md` and passing mentions in [[2026-08-07-gateway-api]] and
[[ingress-nginx-to-gateway-api-migration]] — both about ingress replacement, neither about a mesh.
Service mesh is the one named item in that scope line this repository has never actually installed.

**Istio 1.32.2 is the current stable release, published 2026-11-09** ([GitHub releases API](https://github.com/istio/istio/releases) —
`tag_name: 1.32.2`, `published_at: 2026-11-09T...`). Its predecessor, **1.31.0 (released 2026-08-31,
per the official announcement)**, shipped a feature that lands directly on this repository's existing
observability work: the `prometheus.istio.io/scrape-targets` pod annotation, which lets
`pilot-agent` scrape more than one application metrics endpoint per pod and merge them — along with
Envoy's own stats — into the single endpoint anything scraping a sidecar-injected pod actually reads
([1.31 change notes](https://istio.io/latest/news/releases/1.31.x/announcing-1.31/change-notes/)).
1.32 keeps the feature and adds a `istio_agent_scrape_format_total` counter for which exposition
format was negotiated ([1.32 change notes](https://istio.io/latest/news/releases/1.32.x/announcing-1.32/change-notes/)).
This is exactly the kind of thing that would quietly change what [[prometheus-instrument-and-query]]'s
scraped output looks like if a mesh ever sat in front of that service, so it won the slot over two
other candidates found in the same search pass:

- **Cilium 1.20's Gateway API extensions** — real, but search results gave conflicting release dates
  (July, August, and October 2026 across different sources) and no December item; without a dated
  primary source to confirm against, it didn't meet this skill's "cite why, with a date" rule.
- **GitHub Actions changelog items** — the most recent indexed post was from September 2026; nothing
  dated to December 2026 turned up, so there was no current item to write from.

## 30-minute lab

### 1. A kind cluster pinned inside Istio's supported Kubernetes range

Istio 1.32 supports Kubernetes 1.33.x and up; `kindest/node:v1.36.0` doesn't exist as a published tag,
but `v1.36.1` does.

```bash
kind create cluster --name istio-scrape-demo --image kindest/node:v1.36.1
```

### 2. Istio, minimal profile — no ingress gateway needed for this

```bash
curl -sL https://istio.io/downloadIstio | ISTIO_VERSION=1.32.2 sh -
export PATH="$PATH:$PWD/istio-1.32.2/bin"
istioctl x precheck
istioctl install --set profile=minimal -y
kubectl label namespace default istio-injection=enabled --overwrite
```

`istioctl x precheck` and the install both ran directly as downloaded binaries in this sandbox — no
container-image workaround was needed here, unlike [[2026-08-12-cosign-sbom-signing]]'s run.

### 3. A pod with two application metrics targets, declared with the new annotation

```yaml title="scrape-demo-pod.yaml"
apiVersion: v1
kind: Pod
metadata:
  name: scrape-demo
  annotations:
    prometheus.istio.io/scrape-targets: "9100:/metrics,9200:/custom-metrics"
spec:
  containers:
  - name: node-exporter
    image: prom/node-exporter:v1.9.1
    args: ["--web.listen-address=:9100"]
    ports:
    - containerPort: 9100
  - name: custom-metrics
    image: busybox:1.36
    command: ["sh", "-c"]
    args:
      - |
        mkdir -p /www
        printf '# HELP demo_custom_metric A hand-written demo metric\n# TYPE demo_custom_metric gauge\ndemo_custom_metric 42\n' > /www/custom-metrics
        httpd -f -p 9200 -h /www
    ports:
    - containerPort: 9200
```

```bash
kubectl apply -f scrape-demo-pod.yaml
kubectl wait --for=condition=Ready pod/scrape-demo --timeout=90s
kubectl get pod scrape-demo
```

Expect `3/3` — `node-exporter`, `custom-metrics`, and the injected `istio-proxy`. A pod stuck at
`2/3` with no `istio-proxy` container at all means the namespace label from step 2 didn't take before
the pod was created; the webhook only acts at admission time, not retroactively.

### Verify

```bash
kubectl exec scrape-demo -c istio-proxy -- curl -s localhost:15020/stats/prometheus > merged.out
grep -c "^node_" merged.out
grep "demo_custom_metric" merged.out
grep -c "^envoy_" merged.out
```

**Pass, observed:** `482` lines of `node_` metrics, `demo_custom_metric 42` with its `# HELP`/`# TYPE`
lines intact, and `424` lines of `envoy_` metrics — all three sources, from two different containers
plus the sidecar itself, merged into the one endpoint `pilot-agent` exposes. Nothing here proves the
*merge logic* specifically — it would look identical if three unrelated endpoints happened to agree on
metric-name prefixes — but it does prove both declared targets and Envoy's own stats are all reachable
through the single port that any real Prometheus scrape config would point at.

**Rejection case, also observed:** a second pod declaring `prometheus.istio.io/scrape-targets:
"15020:/metrics"` — colliding with the agent's own status port — was refused before it was even
created:

```
Error from server: error when creating "scrape-collide-pod.yaml": admission webhook
"namespace.sidecar-injector.istio.io" denied the request: failed to process pod: invalid
prometheus scrape targets: target port 15020 conflicts with agent port
```

**False-pass case, also observed:** a third pod declared a second target on port `9999`, where
nothing was listening. The merged endpoint still answered `200`, still returned the good
`node_exporter_build_info` metric, and the *only* sign anything had failed was one new line:
`istio_agent_scrape_failures_total{type="application"} 1`. Before that first failed scrape, the
`istio_agent_scrape_failures_total` metric does not appear in the output at all — it isn't initialized
to `0`, it simply doesn't exist yet. A `curl | grep -c istio_agent_scrape_failures_total` that returns
`0` on a freshly started pod proves nothing either way; it has to be checked for presence after a
scrape has actually had the chance to fail.

### Clean up

```bash
kubectl delete pod scrape-demo scrape-fail-demo --ignore-not-found
kind delete cluster --name istio-scrape-demo
```

## Traps

**`kind load docker-image` fails outright under Docker's containerd image store.** Both
`prom/node-exporter:v1.9.1` and `busybox:1.36` are multi-platform manifest lists, and this sandbox's
Docker uses `driver-type: io.containerd.snapshotter.v1`. `kind load docker-image` always runs `ctr
images import --all-platforms`, and that failed for both images with `ctr: content digest
sha256:... not found` — the local containerd store doesn't hold every platform's blobs even after
`docker pull --platform linux/amd64`, because dedup returns the same cached image ID regardless of
the `--platform` flag passed to `pull`. The fix that actually worked: `docker save <image> -o x.tar`,
`docker cp x.tar <node>:/root/x.tar` (not `/tmp` — a `docker cp` into the kind node's `/tmp` silently
landed nowhere checkable; `/root` worked), then `docker exec <node> ctr --namespace=k8s.io images
import --platform linux/amd64 /root/x.tar` — importing one platform explicitly instead of asking for
all of them.

**The merge endpoint's `200` is not evidence that every declared target succeeded.** Confirmed above:
a pod with one working target and one pointed at nothing still serves `200` with the working target's
metrics intact. Anyone using "the merged endpoint returned `200`" as a health check for the
scrape-targets annotation is checking a proxy for the property, not the property — the actual check is
the presence of `istio_agent_scrape_failures_total`, not the HTTP status.

**`kindest/node:v1.36.0` doesn't exist; `v1.36.1` does.** kind's published node images don't follow
Kubernetes' own patch numbering one-for-one — worth checking `docker pull kindest/node:<tag>` before
assuming the `.0` patch is the one that got built.

## If we applied this here

None of this repository's existing Kubernetes documents — [[argocd-helm-ha-install]],
[[cert-manager-onprem]], [[ingress-nginx-onprem]], [[longhorn-storage-onprem]] — run with a mesh in
front of them, so none of their pods carry this annotation or any sidecar at all. The direct link is
[[prometheus-instrument-and-query]]'s FastAPI service: if that service were ever sidecar-injected, its
single `/metrics` endpoint would need to move from a plain Prometheus scrape target to this
annotation (or stay unmeshed) the moment a second metrics source — Envoy's own stats — entered the
same pod. That's a real decision this lab surfaces but doesn't make: nothing here measures the
resource cost of adding `istio-proxy` to every pod in a cluster already sized without it.

## Follow-ups

- [ ] Confirm whether `prometheus.istio.io/scrape-targets` has any effect on an ambient-mode
      (sidecar-less) workload, or whether it's a sidecar-only mechanism 📅 2027-01-10

## Related

[[topics]] — why this topic was selected.
[[prometheus-instrument-and-query]] — the existing instrumented service this feature would affect if meshed.
[[2026-08-07-gateway-api]] and [[ingress-nginx-to-gateway-api-migration]] — this repo's only other platform-networking entries, both ingress-layer rather than service-mesh.
[[2026-08-12-cosign-sbom-signing]] — the other recent daily-topic run that noted how freshly downloaded binaries behave in this sandbox.
