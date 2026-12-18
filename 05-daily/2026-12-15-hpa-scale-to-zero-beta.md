---
title: Topic of the day — HorizontalPodAutoscaler scale-to-zero goes Beta in Kubernetes 1.37
date: 2026-12-15
domain: daily
tags: [daily, container-orchestration]
stack: [kubernetes, kubectl, kind, helm, prometheus]
summary: Kubernetes 1.37 lets an HPA hold minReplicas at 0 as a core, on-by-default feature — but only for Object/External metrics, never CPU. Built a real External-metric pipeline (Prometheus + prometheus-adapter) in kind, watched a Deployment actually scale to zero and back, and watched the API server reject a CPU-only HPA at minReplicas 0 outright.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (kubectl client v1.37.3, server v1.37.0) · Helm v4.3.2 · prometheus-community/prometheus-adapter chart 5.4.4 (app v0.12.0) · prom/prometheus:v3.9.1 · python:3.13-alpine as a synthetic metric source (no real workload metric existed to scrape, so this lab fabricates one instead of pretending CPU can do the job)
verified: 2026-12-15
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists Container orchestration — "Kubernetes core, workload APIs, scheduling, upgrades" — in scope. Nothing in this repository has an HPA document at all: a `grep` for `HorizontalPodAutoscaler` or `autoscal` across `01-install/`, `02-runbook/`, and `03-troubleshoot/` only turns up incidental mentions inside unrelated install guides, never a dedicated document.

**Kubernetes v1.37 "Garhwal" shipped 2026-08-26** ([release announcement](https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/)), and a dedicated post a week later, **"Kubernetes v1.37: Scale Workloads to Zero with HorizontalPodAutoscaler"** (2026-09-02, <https://kubernetes.io/blog/2026/09/02/kubernetes-v1-37-hpa-scale-to-zero-beta/>), confirms the `HPAScaleToZero` feature gate moved from Alpha to **Beta, enabled by default on both `kube-apiserver` and `kube-controller-manager`**. Quoting that post: *"Before v1.37 you needed an add-on or external component, or you had to enable the Alpha feature gate, to scale from zero. It is now part of core Kubernetes."* The gate itself dates back to v1.16 as Alpha; v1.36 added the `ScaledToZero` status condition; v1.37 is the first release where no flag is required on a stock cluster.

Two other candidates were found in the same search pass and dropped:

- **kubectl 1.37's KYAML output going GA, and the Metrics API going GA** — both real, both in 1.37, but both already covered in this repository within the last 30 days ([[2026-12-11-kubectl-kyaml-ga]] and [[2026-12-06-metrics-api-v1-ga-metrics-server-gap]]). Repeating either would restate, not add.
- **DRA Extended Resource support going GA in 1.37** — real, but it needs resource-claim-capable hardware or a DRA driver stand-in; the official docs don't describe a kind-friendly path, and this repository's labs avoid anything that can't finish in a stock kind cluster.

Scale-to-zero connects directly to a standing constraint already recorded in this repository: [[schedulable-node-budget]] caps its 3-machine on-prem cluster at **2 schedulable nodes** and sizes every add-on to fit inside that budget up front. A workload that can legitimately hold zero replicas when idle, instead of occupying a scheduling slot permanently, changes what "fits the budget" means — which is also why this is a different angle on capacity than [[2026-08-14-inplace-pod-resize-ga]] (in-place resize changes the cost of *getting size wrong*; scale-to-zero changes the cost of *staying idle*).

## 30-minute lab

The feature only activates for **Object or External metrics** — never CPU or memory, because those come from running Pods and there are none to measure at zero. There is no built-in External metrics source on a stock cluster, so this lab stands up the smallest real pipeline that can feed one: a synthetic metric exporter → Prometheus → `prometheus-adapter`. The shape is deliberately the same as the official blog's own demo (which also uses the Prometheus Adapter), substituting a fabricated `queue_consumer_lag` series for one the blog assumes you already have.

```bash
kind create cluster --name daily-hpa --image kindest/node:v1.37.0
kubectl wait --for=condition=Ready node --all --timeout=120s
```

### 1. Confirm the API-level rejection first — it needs no metrics pipeline at all

```bash
kubectl create deployment queue-worker --image=registry.k8s.io/pause:3.10 --replicas=1
kubectl wait --for=condition=available deploy/queue-worker --timeout=60s

cat <<'EOF' | kubectl apply -f -
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: queue-worker-cpu-only
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: queue-worker
  minReplicas: 0
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
EOF
```

Observed, verbatim:

```
The HorizontalPodAutoscaler "queue-worker-cpu-only" is invalid: spec.metrics: Forbidden: must specify at least one Object or External metric to support scaling to zero replicas
```

The API server itself enforces this — not the controller, not an admission webhook. A CPU-only HPA with `minReplicas: 0` never gets past `kubectl apply`.

```bash
kubectl delete hpa queue-worker-cpu-only
```

### 2. Build the synthetic External metric: exporter → Prometheus

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: lag-exporter-script
data:
  serve.py: |
    import http.server, socketserver
    def read_lag():
        try:
            with open("/cfg/lag", "r") as f:
                return f.read().strip()
        except FileNotFoundError:
            return "0"
    class Handler(http.server.BaseHTTPRequestHandler):
        def do_GET(self):
            lag = read_lag()
            body = f'queue_consumer_lag{{name="worker_tasks",namespace="default"}} {lag}\n'.encode()
            self.send_response(200)
            self.send_header("Content-Type", "text/plain")
            self.end_headers()
            self.wfile.write(body)
        def log_message(self, *args):
            pass
    with socketserver.TCPServer(("", 8080), Handler) as httpd:
        httpd.serve_forever()
  lag: "30"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lag-exporter
spec:
  replicas: 1
  selector: {matchLabels: {app: lag-exporter}}
  template:
    metadata: {labels: {app: lag-exporter}}
    spec:
      containers:
      - name: exporter
        image: python:3.13-alpine
        command: ["python3", "/cfg/serve.py"]
        volumeMounts: [{name: cfg, mountPath: /cfg}]
      volumes: [{name: cfg, configMap: {name: lag-exporter-script}}]
---
apiVersion: v1
kind: Service
metadata: {name: lag-exporter}
spec:
  selector: {app: lag-exporter}
  ports: [{port: 8080, targetPort: 8080}]
EOF
kubectl wait --for=condition=available deploy/lag-exporter --timeout=90s
```

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata: {name: prometheus-config}
data:
  prometheus.yml: |
    global:
      scrape_interval: 5s
    scrape_configs:
    - job_name: lag-exporter
      static_configs:
      - targets: ["lag-exporter.default.svc.cluster.local:8080"]
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: prometheus}
spec:
  replicas: 1
  selector: {matchLabels: {app: prometheus}}
  template:
    metadata: {labels: {app: prometheus}}
    spec:
      containers:
      - name: prometheus
        image: prom/prometheus:v3.9.1
        args: ["--config.file=/etc/prometheus/prometheus.yml"]
        ports: [{containerPort: 9090}]
        volumeMounts: [{name: cfg, mountPath: /etc/prometheus}]
      volumes: [{name: cfg, configMap: {name: prometheus-config}}]
---
apiVersion: v1
kind: Service
metadata: {name: prometheus}
spec:
  selector: {app: prometheus}
  ports: [{port: 9090, targetPort: 9090}]
EOF
kubectl wait --for=condition=available deploy/prometheus --timeout=120s
```

### 3. Expose the series through the External Metrics API with `prometheus-adapter`

```yaml title="adapter-values.yaml"
prometheus:
  url: http://prometheus.default.svc.cluster.local
  port: 9090
rules:
  default: false
  external:
  - seriesQuery: '{__name__="queue_consumer_lag",name!=""}'
    metricsQuery: 'sum(<<.Series>>{<<.LabelMatchers>>}) by (name)'
    resources:
      overrides:
        namespace:
          resource: namespace
```

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install hpa-demo prometheus-community/prometheus-adapter -f adapter-values.yaml
kubectl rollout status deploy/hpa-demo-prometheus-adapter --timeout=120s
```

### Verify

```bash
kubectl get --raw '/apis/external.metrics.k8s.io/v1beta1/namespaces/default/queue_consumer_lag?labelSelector=name%3Dworker_tasks'
```

Expected, and observed this run:

```
{"kind":"ExternalMetricValueList","apiVersion":"external.metrics.k8s.io/v1beta1","metadata":{},"items":[{"metricName":"queue_consumer_lag","metricLabels":{"name":"worker_tasks"},"timestamp":"2026-12-15T15:20:42Z","value":"30"}]}
```

If `items` comes back empty here, stop and fix the pipeline before creating the HPA — an empty list is a legitimate response (no error), which is exactly what makes it easy to mistake for "it's fine, just no traffic yet" instead of "the adapter can't see the series." The cause caught in this run: the synthetic metric had no `namespace` label, so the adapter's `resources.overrides.namespace` match against the requested namespace silently matched nothing.

### 4. Create the HPA at `minReplicas: 0` and drive the metric down

```bash
kubectl scale deploy/queue-worker --replicas=1
cat <<'EOF' | kubectl apply -f -
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: queue-worker
  annotations:
    kubernetes.io/description: "Scales queue-worker based on the number of queued tasks"
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: queue-worker
  minReplicas: 0
  maxReplicas: 10
  behavior:
    scaleDown: {stabilizationWindowSeconds: 30}
    scaleUp: {stabilizationWindowSeconds: 0}
  metrics:
  - type: External
    external:
      metric:
        name: queue_consumer_lag
        selector: {matchLabels: {name: worker_tasks}}
      target: {type: Value, value: "30"}
EOF
```

```bash
kubectl patch configmap lag-exporter-script --type merge -p '{"data":{"lag":"0"}}'
# the exporter reads this file from a ConfigMap volume — kubelet's periodic sync means
# the new value takes up to ~60s to actually reach the container, not immediately
```

### Verify: it actually reaches zero, and the condition says why

```bash
kubectl describe hpa queue-worker
kubectl get deploy queue-worker
```

Observed (after the stabilization window elapsed):

```
Conditions:
  Type            Status  Reason              Message
  ----            ------  ------              -------
  AbleToScale     True    SucceededRescale    the HPA controller was able to update the target scale to 0
  ScalingActive   True    ValidMetricFound    the HPA was able to successfully calculate a replica count...
  ScaledToZero    True    ScaledToZero        the HPA controller scaled the workload to zero
Events:
  Normal  SuccessfulRescale  0s  horizontal-pod-autoscaler  New size: 0; reason: All metrics below target
```

```
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
queue-worker   0/0     0            0           3m59s
```

`queue-worker` at `0/0` is the pass condition here, not a failure to read — this is the one place in this lab where an empty-looking result means the feature worked.

### 5. Push the metric back up and watch it come back from zero

```bash
kubectl patch configmap lag-exporter-script --type merge -p '{"data":{"lag":"90"}}'
```

Observed, once the ConfigMap sync caught up:

```
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
queue-worker   3/3     3            3           4m57s
```

```
Conditions:
  Type            Status  Reason              Message
  ScaledToZero    False   NotScaledToZero     the HPA controller did not scale the workload to zero
Events:
  Normal  SuccessfulRescale  61s  horizontal-pod-autoscaler  New size: 0; reason: All metrics below target
  Normal  SuccessfulRescale   1s  horizontal-pod-autoscaler  New size: 3; reason: external metric queue_consumer_lag(...) above target
```

`lag=90` against `target value: 30` computed to 3 replicas (`ceil(90/30)`), exactly as the external-metric `Value` target type is documented to behave.

### Clean up

```bash
helm uninstall hpa-demo
kind delete cluster --name daily-hpa
```

## Traps

**A manual `kubectl scale --replicas=0` is not the same state as the controller scaling to zero, and the HPA tells the two apart.** With the external metric still at 90 (target 3, well above zero), running `kubectl scale deploy/queue-worker --replicas=0` by hand produced this, watched directly:

```
Conditions:
  Type            Status  Reason              Message
  ScalingActive   False   ScalingDisabled     scaling is disabled since the replica count of the target is zero
  ScaledToZero    False   NotScaledToZero     the HPA controller did not scale the workload to zero
```

The HPA did **not** fight the manual zero back up to 3, even though the metric said it should — it just stopped evaluating (`ScalingActive=False`). This matches the official post's claim verbatim: *"Manually setting a Deployment to zero has always paused autoscaling."* Anyone reading only `ScaledToZero` as "is this thing at zero" will misread a manual pause as the new controller-driven behavior, or vice versa — the two fields answer different questions and both need checking.

**A broken metrics pipeline does not scale the workload to zero — it freezes it where it was.** Scaling `prometheus-adapter` itself to zero while `queue-worker` sat at 3 replicas produced:

```
ScalingActive   False   FailedGetExternalMetric   the HPA was unable to compute the replica count: unable to get external metric default/queue_consumer_lag/...: the server is currently unable to handle the request
```

`queue-worker` stayed at 3 — the HPA could not compute a new desired count, so it kept the last one rather than defaulting to 0 or 1. An operator who assumes "no metric = scale to zero for safety" will be wrong in both directions: a stuck-high workload doesn't get cheaper, and a workload legitimately at zero doesn't get revived just because the adapter came back — it needs a real metric read above target first.

**ConfigMap-backed synthetic metrics carry their own lag, and it looks exactly like adapter lag.** This lab's exporter reads `/cfg/lag` from a ConfigMap volume on every request; kubelet's periodic sync (not instantaneous) means a `kubectl patch configmap` can take up to roughly a minute to actually change what the exporter serves. In this run that showed up as the HPA appearing not to react to a metric change that, from the API's point of view, hadn't happened yet. A real Prometheus-scraped workload metric doesn't have this specific lag, but anyone reusing this exporter pattern for a different demo will hit it again.

**`resources.overrides` in a `prometheus-adapter` external rule silently drops series that don't carry the override label.** The first attempt in this run used `queue_consumer_lag{name="worker_tasks"}` with no `namespace` label, and the external-metrics query returned `"items":[]` — HTTP 200, no error, nothing to grep for. The adapter's own logs showed nothing wrong either; the series simply never matched the namespace filter. Adding `namespace="default"` to the exporter's output label set fixed it. The official blog's own demo scrapes a real in-cluster workload via Kubernetes service discovery, which attaches `namespace` automatically — a fabricated series has to add it by hand, and nothing warns you it's missing.

## If we applied this here

[[schedulable-node-budget]] fixes this cluster's budget at 2 schedulable nodes and sizes every add-on to fit inside that number *while running*. Scale-to-zero changes that equation only for workloads that have real idle periods and an Object/External metric to prove it — queue consumers, batch-trigger workers, anything gated on an external signal rather than request volume. It does nothing for the always-on components that budget already accounts for (Longhorn, Argo CD, ingress-nginx), and setting `minReplicas: 0` on any of those would just mean "scaling is disabled" the first time someone's manual intervention or a readiness blip drops it to zero, per the first Trap above. The blocker to actually using this here: none of this repository's on-prem workloads currently export an Object or External metric at all — `queue_consumer_lag` in this lab is fabricated specifically because nothing real exists yet to scale on.

## Follow-ups

- [ ] Confirm whether `metrics-server`-backed CPU HPAs on [[onprem-3node-kubeadm-ubuntu]] (currently Kubernetes 1.31) reject `minReplicas: 0` the same way once that cluster is upgraded past 1.37, since the rejection is API-server-side and version-gated, not add-on-side 📅 2026-12-22

## Related

[[topics]] — why this topic was selected.
[[schedulable-node-budget]] — the standing capacity constraint this feature partially changes.
[[2026-08-14-inplace-pod-resize-ga]] — the other open capacity-related backlog item from the same release line, still not-executed.
[[2026-12-11-kubectl-kyaml-ga]] and [[2026-12-06-metrics-api-v1-ga-metrics-server-gap]] — the other Kubernetes 1.37 changes already covered, dropped as candidates for today.
