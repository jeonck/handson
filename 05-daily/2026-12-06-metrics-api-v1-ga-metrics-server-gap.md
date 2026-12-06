---
title: Topic of the day — metrics.k8s.io graduates to stable v1 in Kubernetes 1.37, but metrics-server still only serves v1beta1
date: 2026-12-06
domain: daily
tags: [daily, container-orchestration]
stack: [kubernetes, kubectl, kind, metrics-server]
summary: Kubernetes 1.37 promotes the Metrics API to a stable `v1`, the API behind `kubectl top` and the HPA — but the reference implementation, metrics-server, only ever registers `v1beta1`. Watched the v1 path 404 on a real 1.37 cluster, watched `kubectl top` silently fall back and never say so.
source: daily-topic
env: kind v0.33.0, kindest/node:v1.37.0 (single control-plane node) · kubectl client v1.37.3 · metrics-server v0.9.1 (official components.yaml)
verified: 2026-12-06
duration: 20–30 min
risk: low
---

## Why this topic

[[topics]] lists Container orchestration — "Kubernetes core, workload APIs" — in scope. No document
here has looked at the Metrics API itself; [[k8s-node-drain-replace]] calls `kubectl top nodes` as a
pre-check and notes it fails with `error: Metrics API not available` on a fresh EKS cluster, but
treats metrics-server as a black box. A `grep` for `metrics.k8s.io` across the repo turned up nothing
outside that one line.

**Kubernetes v1.37 "Garhwal", released 2026-08-26**, promotes `metrics.k8s.io` from `v1beta1` to a
stable `v1` ([release blog](https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/)). A
dedicated post the next day gives the detail: no feature gate is needed, the `v1` schema is
byte-for-byte identical to `v1beta1`, "this is an API-version graduation, not a change to the metrics
that are collected or returned" — but "for the v1 metrics API to be available in your cluster, your
chosen implementation must serve the `v1.metrics.k8s.io` API", and the HPA controller "currently
supports only `v1beta1`"
([Metrics API graduates to stable](https://kubernetes.io/blog/2026/08/27/kubernetes-v1-37-metrics-api-ga/), KEP-5207).

That line — "your chosen implementation must serve it" — is the reason this was worth checking rather
than taking on faith: **metrics-server is that implementation for almost every cluster that isn't a
managed-cloud offering with its own metrics pipeline**, and its latest release, **v0.9.1, published
2026-10-29**, two and a half months after the KEP graduated, lists only dependency bumps and a CA-bundle
fix in its changelog — no mention of `v1`
([release notes](https://github.com/kubernetes-sigs/metrics-server/releases/tag/v0.9.1)). The API is
stable. The thing almost everyone runs to implement it is not there yet. That gap is the lab.

## 30-minute lab

### 1. A real 1.37 cluster, and the API before any implementation exists

```bash
kind create cluster --name metrics-ga --image kindest/node:v1.37.0
kubectl version
```

Observed: `Server Version: v1.37.0`. Before installing anything, the API group doesn't exist at all —
this isn't a core-apiserver feature, it's served entirely by whatever aggregated APIService registers
it:

```bash
kubectl get --raw /apis/metrics.k8s.io/
```

Observed: `Error from server (NotFound): the server could not find the requested resource`, exit `1`.
On a stock 1.37 cluster with nothing deployed, the "stable `v1` API" and the beta it replaced are
equally absent.

### 2. Install metrics-server and watch which version it actually registers

Source: [official install command](https://github.com/kubernetes-sigs/metrics-server#installation).

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.1/components.yaml
```

Observed, in the apply output itself: `apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io
created` — only that one object. No `v1.metrics.k8s.io` APIService is ever created, because v0.9.1's
manifest doesn't define one.

kind's kubelet certificates aren't valid for the node's Docker-bridge IP, so the pod won't come ready
without the usual kind-specific flag (confirmed below, not assumed):

```bash
kubectl -n kube-system get pods -l k8s-app=metrics-server
# 0/1 Pending, then 0/1 Running
kubectl -n kube-system logs -l k8s-app=metrics-server --tail=5
```

Observed: `"Failed to scrape node" err="... x509: cannot validate certificate for 172.18.0.2 because
it doesn't contain any IP SANs"`. Patch it the standard way for a local, non-production cluster:

```bash
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deployment metrics-server --timeout=60s
```

Observed: `deployment "metrics-server" successfully rolled out`, pod `1/1 Running`.

### Verify

Source: [Metrics API graduates to stable](https://kubernetes.io/blog/2026/08/27/kubernetes-v1-37-metrics-api-ga/) for the exact raw paths and the discovery check.

**Pass, observed:**

```bash
kubectl get apiservice v1beta1.metrics.k8s.io -o jsonpath='{.status.conditions}'
# [{"...","message":"all checks passed","reason":"Passed","status":"True","type":"Available"}]
kubectl get --raw /apis/metrics.k8s.io/
# {"kind":"APIGroup","apiVersion":"v1","name":"metrics.k8s.io",
#  "versions":[{"groupVersion":"metrics.k8s.io/v1beta1","version":"v1beta1"}],
#  "preferredVersion":{"groupVersion":"metrics.k8s.io/v1beta1","version":"v1beta1"}}
kubectl top node
# metrics-ga-control-plane   108m   2%   561Mi   3%
```

`kubectl top` returns real numbers and exit `0` — this is the part that reads as "the stable API
works." It doesn't demonstrate that; see Fail below for what it's actually doing.

**Fail, observed (this is the actual point of the lab):**

```bash
kubectl get --raw /apis/metrics.k8s.io/v1/nodes
```

Observed: `Error from server (NotFound): the server could not find the requested resource`, exit `1`.
The `v1` path the official post documents as the graduated, stable endpoint does not exist on this
cluster, and never will until metrics-server (or whatever implementation is deployed) ships support
for it — this is not a kind limitation or a version skew to fix by upgrading the node image.

Confirmed `kubectl top` is quietly using the beta path, not the one that just went GA:

```bash
kubectl top node -v=6 2>&1 | grep metrics.k8s.io
# "Response" ... url="https://127.0.0.1:<port>/apis/metrics.k8s.io/v1beta1/nodes" status="200 OK"
```

No warning, no deprecation notice, no difference in output between the `v1` world the release notes
describe and the `v1beta1` world this cluster is actually running — `kubectl top` prefers `v1` per the
official post, but falls back silently, and the fallback is indistinguishable from success unless you
go looking at the actual request path.

### Clean up

```bash
kind delete cluster --name metrics-ga
```

Observed: cluster and its one container gone, `docker ps -a` empty afterward.

## Traps

**The Metrics API "going stable" is an apiserver-side schema promotion in the Kubernetes repo, not a
cluster capability.** It ships the moment you run any Kubernetes 1.37 binary, with no feature gate —
but `metrics.k8s.io` itself is served entirely by the aggregation layer, by whichever implementation
you deploy. Reading "stable in 1.37" as "my cluster now serves `v1`" is wrong for every cluster still
running metrics-server v0.9.1 or earlier, which, as of this run, is all of them — there is no released
version of metrics-server that registers a `v1.metrics.k8s.io` APIService yet.

**`kubectl top` gives zero signal about which API version answered the call.** It prefers `v1` and
falls back to `v1beta1` per the official post, and both produce the identical table format. The only
way to tell which one actually ran is `-v=6` (or higher) and reading the request URL in the log —
confirmed above. A runbook step that does `kubectl top nodes && echo ok` is checking "some metrics API
answered," not "the stable API is in use," and those are different claims that happen to look the same
today because they return the same numbers.

**The HPA controller doesn't use `v1` either**, per the same official post — confirmed only by reading
the post, not independently re-tested here (that would mean standing up a HorizontalPodAutoscaler and
watching its scrape path, out of scope for this lab's 30 minutes). Worth stating as a documentation
claim, not an observed one: do not assume autoscaling behavior changes just because the cluster is on
1.37.

## If we applied this here

[[k8s-node-drain-replace]]'s spare-capacity pre-check runs `kubectl top nodes` directly and already
notes it fails outright on a fresh EKS cluster until metrics-server is installed. Nothing in that
runbook needs to change today — it never named a Metrics API version, so it was never wrong — but once
any cluster it targets runs metrics-server with `v1` support, that check is still reading `v1beta1`
silently unless someone goes looking, exactly as observed here. Worth a one-line note there once a
metrics-server release actually ships `v1`, not before.

## Follow-ups

- [ ] Re-run step 2's `kubectl apply` of `components.yaml` against the next metrics-server release after v0.9.1 and confirm whether it registers `v1.metrics.k8s.io` 📅 2026-12-20

## Related

[[topics]] — why this topic was selected.
[[k8s-node-drain-replace]] — the one existing document that already calls `kubectl top nodes` as a pre-check, unaware of which API version answers it.
