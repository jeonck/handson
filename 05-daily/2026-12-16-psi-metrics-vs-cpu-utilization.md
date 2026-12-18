---
title: Topic of the day — kubectl top and PSI can disagree about the same pod, and only one of them is telling you it's starving
date: 2026-12-16
domain: daily
tags: [daily, container-orchestration]
stack: [kubernetes, kubectl, kind, metrics-server]
summary: Kubernetes' PSI metrics (stable since 1.36) measure time a container actually spent waiting for CPU, not how much of it it used — built two pods that looked almost identical under `kubectl top` and were nowhere near identical under PSI, then flipped one from starved to fine and watched both numbers move.
source: daily-topic
env: kind v0.33.0, kindest/node:v1.37.0 (single control-plane node, host kernel 7.0.0-1020-azure, cgroup v2) · kubectl client v1.37.3 · metrics-server v0.9.1 (official components.yaml)
verified: 2026-12-16
duration: 25–30 min
risk: low
---

## Why this topic

[[topics]] lists Container orchestration in scope, and [[2026-12-06-metrics-api-v1-ga-metrics-server-gap]]
already established that `kubectl top` only ever reports CPU *utilization* — a number of millicores
used, nothing about whether that pod got to run whenever it wanted to. Neither that document nor
[[k8s-node-drain-replace]], which gates a node drain on "spare capacity," has asked whether utilization
is even the right signal for "is this pod in trouble."

Kubernetes' own docs give the answer: **Pressure Stall Information (PSI) metrics went GA in
Kubernetes v1.36** behind the feature gate `KubeletPSI`, which is locked to `true` and cannot be
disabled from that version on — first available (alpha) in v1.33
([Understand PSI Metrics](https://kubernetes.io/docs/reference/instrumentation/understand-psi-metrics/)).
A kubernetes.io blog post dated **2026-12-01**, "Beyond CPU Utilization: Using PSI to Diagnose
Kubernetes Resource Contention," makes the specific claim this lab tests: two pods can report the
same CPU utilization and differ wildly in how much time they spent *waiting* for CPU
([post](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)).
That is a direct, checkable claim about a metric this repository has only ever used the weaker half
of (`kubectl top`, `container_cpu_usage_seconds_total`) — worth running rather than taking on faith.

## 30-minute lab

### 1. A cluster new enough to have it, and confirm the gate is actually on

```bash
kind create cluster --name psi-lab
kubectl version
```

Observed: `Server Version: v1.37.0` — past the v1.36 GA line. Confirmed the gate is live on this
specific cluster, not assumed from the version number alone:

```bash
kubectl get --raw /metrics | grep 'kubernetes_feature_enabled{name="KubeletPSI"'
```

Observed: `kubernetes_feature_enabled{name="KubeletPSI",stage=""} 1`. Also confirmed the node's actual
kernel meets the documented requirement (Linux ≥4.20, `CONFIG_PSI=y`, cgroup v2) rather than trusting
that a container runtime automatically provides it:

```bash
docker exec psi-lab-control-plane sh -c "stat -fc %T /sys/fs/cgroup/; cat /sys/fs/cgroup/cpu.pressure"
```

Observed: `cgroup2fs`, and a non-empty `cpu.pressure` line — kind's node container shares the host
kernel, so this is really asking whether the *host* has PSI, not the node image.

### 2. Install metrics-server — the utilization half, already documented as lagging

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deployment/metrics-server -n kube-system --timeout=90s
```

Observed: `deployment "metrics-server" successfully rolled out` (v0.9.1, same certificate-SAN fix
[[2026-12-06-metrics-api-v1-ga-metrics-server-gap]] already documents — not re-explained here).

### 3. Two pods that will look close on utilization and are not close on pressure

```yaml title="psi-pods.yaml"
apiVersion: v1
kind: Pod
metadata:
  name: cpu-stress
  labels: {app: cpu-stress}
spec:
  containers:
  - name: cpu-stress
    image: polinux/stress
    command: ["stress", "--cpu", "4", "--timeout", "600s"]
    resources:
      limits: {cpu: "500m"}
      requests: {cpu: "500m"}
---
apiVersion: v1
kind: Pod
metadata:
  name: cpu-quiet
  labels: {app: cpu-quiet}
spec:
  containers:
  - name: cpu-quiet
    image: polinux/stress
    command: ["stress", "--cpu", "1", "--timeout", "600s"]
    resources:
      limits: {cpu: "1"}
      requests: {cpu: "100m"}
```

`cpu-stress` asks for 4 busy-loops but is capped at 500m — demand far exceeds its allowance.
`cpu-quiet` asks for 1 busy-loop against a 1-core limit — demand roughly matches its allowance.

```bash
kubectl apply -f psi-pods.yaml
kubectl wait --for=condition=Ready pod/cpu-stress pod/cpu-quiet --timeout=90s
sleep 45
```

### Verify

**The proxy — `kubectl top`, utilization only (run one pod at a time; this `kubectl` build errors on
multiple positional pod names):**

```bash
kubectl top pod cpu-stress
kubectl top pod cpu-quiet
```

Observed:

```
NAME         CPU(cores)   MEMORY(bytes)
cpu-stress   501m         0Mi

NAME        CPU(cores)   MEMORY(bytes)
cpu-quiet   924m         0Mi
```

Read as "percent of own limit," both pods look similarly maxed out — 100% and 92%. **This is the known
false read**: utilization pinned at (or near) a container's own limit looks the same whether that
container is getting exactly what it needs or is being strangled far below what it's actually asking
for. Nothing in this output distinguishes the two.

**The property — PSI, from the kubelet's own stats, not an aggregated API:**

```bash
NODE=psi-lab-control-plane
kubectl get --raw "/api/v1/nodes/$NODE/proxy/stats/summary" | python3 -c "
import json,sys
d=json.load(sys.stdin)
for pod in d['pods']:
    name=pod['podRef']['name']
    if name in ('cpu-stress','cpu-quiet'):
        for c in pod.get('containers',[]):
            psi=c.get('cpu',{}).get('psi',{})
            s=psi.get('some',{}); f=psi.get('full',{})
            print(name, 'some.avg10=%s full.avg10=%s' % (s.get('avg10'), f.get('avg10')))
"
```

Observed, after ~2.5 minutes of sustained load:

```
cpu-stress some.avg10=87.0 full.avg10=87.0
cpu-quiet  some.avg10=2.39 full.avg10=2.39
```

`cpu-stress` spent 87% of the last 10 seconds with *every* thread in the container stalled waiting
for CPU (`full`) — genuinely starving. `cpu-quiet` spent 2.4% — essentially fine. The same contrast is
visible via Prometheus-format metrics on `/metrics/cadvisor`, source for the exact metric name:
[Understand PSI Metrics](https://kubernetes.io/docs/reference/instrumentation/understand-psi-metrics/):

```bash
kubectl get --raw "/api/v1/nodes/$NODE/proxy/metrics/cadvisor" \
  | grep 'container_pressure_cpu_waiting_seconds_total{container="cpu-stress"'
```

Observed a steadily climbing cumulative counter (`124.05`, then `125.80` seconds a second apart) —
confirming it's a `_total` counter, not a point-in-time gauge; alerting on it needs `rate()`, not a
raw threshold.

**Watched the same check flip from fail to pass**, not just once each on two different pods — deleted
`cpu-stress`, recreated it with the demand and the limit matched (`stress --cpu 2` against a 2-core
limit, requests lowered to fit the node's 4 allocatable cores), waited the same ~45s:

```bash
kubectl top pod cpu-stress
# cpu-stress   1987m   0Mi
```

Observed PSI on the identical pod name, same command, only the limit/demand ratio changed:

```
some.avg10=0.21 full.avg10=0.05
```

Utilization went from "501m at a 500m cap" to "1987m at a 2-core cap" — both read as "near 100% of
limit" in isolation — while PSI went from 87 to 0.21. The check caught the state change; it is not a
check that only ever reads one way.

### Clean up

```bash
kind delete cluster --name psi-lab
```

Observed: cluster's single container gone, `docker ps -a` empty afterward.

## Traps

**A pod at 100% of its own CPU limit and a pod at 2% of its own CPU limit can report the identical
utilization percentage if their limits differ enough** — `cpu-stress` and `cpu-quiet` above both read
as "~100% of request/limit" under `kubectl top`, and only differed by looking at the limit numbers
side by side, which nothing automates. PSI collapses that back to one comparable number regardless of
what limit a pod happens to have.

**PSI is per-cgroup, so it reflects contention *inside* the container's own allowance, not "is the
node out of CPU."** `cpu-stress`'s 87% pressure came entirely from its own 500m cap being too small for
4 busy-loops — the node itself had spare cores the whole time (`kubectl describe node` showed only
~30% of allocatable CPU requested). A high PSI number is "this container's own limit is the
bottleneck," not automatically "the node needs more capacity" — conflating the two would send someone
to add nodes when the actual fix is raising one container's `limits.cpu`.

**The scheduler enforces `requests`, not `limits`, when a pod is created** — the first attempt to
recreate `cpu-stress` with `requests: 4` failed `FailedScheduling: 0/1 nodes are available: 1
Insufficient cpu` on a 4-core node that already had other pods' requests reserved, even though the
*limit* needed to actually allow 4 busy-loops to run unthrottled. Sizing a stress pod's `limits` to
match the demand you want to prove is unthrottled still requires `requests` low enough to schedule.

**`container_pressure_cpu_waiting_seconds_total` is a cumulative counter, confirmed by watching it
climb between two `grep` calls a second apart** — a dashboard built on its raw value instead of
`rate(...)` will always show an ever-growing number and never a current pressure level, which is what
the `avg10`/`avg60`/`avg300` fields in the Summary API are for instead.

## If we applied this here

[[2026-12-06-metrics-api-v1-ga-metrics-server-gap]] already flags that `kubectl top` silently answers
from `v1beta1`; this adds that even a correct utilization answer is the wrong signal for "is this pod
suffering." [[schedulable-node-budget]] sizes add-ons against CPU *requests* on the on-prem two-node
budget — it has no step that asks whether a workload already placed there is actually stalling on CPU,
only whether the arithmetic of requests fits. Before trusting that budget under real load, a PSI check
per workload (one `kubectl get --raw .../stats/summary` call) would catch what request-vs-allocatable
math cannot: a pod whose request looks generous but whose limit is still too tight under its actual
burst behavior.

## Follow-ups

- [ ] Run the same `cpu-stress`/`cpu-quiet` pair on the real on-prem cluster from [[schedulable-node-budget]] and check whether any already-placed workload shows `full.avg10` above single digits under normal load 📅 2026-12-23

## Related

[[topics]] — why this topic was selected.
[[2026-12-06-metrics-api-v1-ga-metrics-server-gap]] — the utilization half of this same `kubectl top` / metrics-server setup, and why it already under-reports.
[[schedulable-node-budget]] — sizes add-ons by request arithmetic alone; no step here currently checks real CPU pressure on placed workloads.
