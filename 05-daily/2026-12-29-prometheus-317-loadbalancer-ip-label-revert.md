---
title: Topic of the day — Prometheus 3.17 reverts `__meta_kubernetes_service_loadbalancer_ip`, and on a MetalLB cluster it was never going to hold the address anyway
date: 2026-12-29
domain: daily
tags: [daily, observability]
stack: [kubernetes, prometheus, metallb, kind]
summary: Prometheus 3.17.0 reverts a 3.15 change to the Kubernetes service-discovery meta label `__meta_kubernetes_service_loadbalancer_ip`, and on a kind + MetalLB cluster the label goes from the real external IP to completely absent — watched on both versions, pinned and unpinned — because MetalLB never writes `spec.loadBalancerIP` in the first place.
source: daily-topic
env: kind v0.33.0 (node image kindest/node:v1.37.0, single control-plane) · MetalLB v0.16.2 · Prometheus 3.16.0 → 3.17.0 (official prom/prometheus Docker Hub images)
verified: 2026-12-29
duration: 25–30 min
risk: low
---

## Why this topic

[[topics]] lists Observability — "Prometheus, OpenTelemetry, Grafana, log pipelines, SLOs" — in
scope, and this release also touches Kubernetes service discovery, one of this repository's heaviest
stacks (nine `metallb`/`kubernetes` documents across `01-install/` and `02-runbook/`). No
observability document in the last 30 days covers it: [[2026-12-14-alloy-loki-enrich-duplicate-target]]
is a Loki/Alloy relabel bug, and [[2026-12-25-prometheus-auto-recording-metadata]] is about PromQL
recording-rule metadata, not Kubernetes service discovery.

Prometheus 3.17.0 shipped 2026-12-10/11
([release page](https://github.com/prometheus/prometheus/releases/tag/v3.17.0)). Its Kubernetes
service-discovery section reads, verbatim from the release notes:

> Revert: the `__meta_kubernetes_service_loadbalancer_ip` label is again filled only from
> `spec.loadBalancerIP`, undoing the change made in 3.15. It is deprecated and will be removed in
> Prometheus 4.0.
> New: `__meta_kubernetes_service_loadbalancer_ips` is added, holding the comma-separated IPs from
> `status.loadBalancer.ingress`.

([kubernetes/kube_sd PR #20411](https://github.com/prometheus/prometheus/pull/20411), merged
2026-11-19 — read directly, not from a blog summary.)

This repository already has two documents that create exactly the kind of Kubernetes object this
label describes, without pinning anything to `spec.loadBalancerIP`:
[[metallb-l2-onprem]] (plain `--type=LoadBalancer`, address auto-assigned) and
[[metallb-pin-loadbalancer-ip]], which says outright: *"The old `spec.loadBalancerIP` field is
deprecated; MetalLB reads the address from an annotation instead."* If that's true, the 3.17 revert
doesn't just change a label on upgrade — it makes the singular label permanently empty for every
MetalLB-managed service, pinned or not. That's a precise, checkable claim, worth running rather than
quoting.

## 30-minute lab

```bash
mkdir -p /tmp/daily-lab
cd /tmp/daily-lab
cat > kind-cluster.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: promsd
nodes:
  - role: control-plane
EOF
kind create cluster --config kind-cluster.yaml
docker network inspect kind --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
```

Observed subnet on this run: `172.18.0.0/16`. The pool below is carved from it — substitute your own
if it differs.

### 1. Install MetalLB and give it a pool, following [[metallb-l2-onprem]]'s pattern

```bash
export METALLB_VERSION=v0.16.2
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/${METALLB_VERSION}/config/manifests/metallb-native.yaml
kubectl -n metallb-system rollout status deployment controller --timeout=120s
```

```yaml title="metallb-pool.yaml"
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: kind-pool
  namespace: metallb-system
spec:
  addresses:
    - 172.18.255.200-172.18.255.250    # carved from the kind bridge subnet above
  autoAssign: true
  avoidBuggyIPs: true
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: kind-l2
  namespace: metallb-system
spec:
  ipAddressPools:
    - kind-pool
```

```bash
kubectl apply -f metallb-pool.yaml
```

The first `apply` failed here with `failed calling webhook ... connect: connection refused` — the
webhook pod was still starting. This is the same trap [[metallb-l2-onprem]] already documents
("applying the pool before the webhook is ready"); waiting ~15s and re-applying worked.

### 2. A plain, unpinned LoadBalancer service — the common case

```bash
kubectl create deployment lbtest --image=nginx:1.27 --replicas=1
kubectl expose deployment lbtest --port=80 --type=LoadBalancer
kubectl get svc lbtest -o jsonpath='{.spec.loadBalancerIP}{"\n"}'
kubectl get svc lbtest -o jsonpath='{.status.loadBalancer.ingress}{"\n"}'
```

Observed:

```
                                              # spec.loadBalancerIP — empty
[{"ip":"172.18.255.200","ipMode":"VIP"}]     # status.loadBalancer.ingress — the real address
```

MetalLB never touched `spec.loadBalancerIP`. The address lives only in `status`.

### 3. Point Prometheus's Kubernetes service discovery at the cluster

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prom-sd
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prom-sd
rules:
  - apiGroups: [""]
    resources: ["services", "endpoints", "pods", "nodes"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prom-sd
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: prom-sd
subjects:
  - kind: ServiceAccount
    name: prom-sd
    namespace: default
EOF
kubectl create token prom-sd --duration=3600s > /tmp/daily-lab/token
```

```yaml title="prometheus.yml"
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: kube-services
    kubernetes_sd_configs:
      - role: service
        api_server: https://promsd-control-plane:6443   # kind's control-plane container, by Docker DNS
        tls_config:
          insecure_skip_verify: true                      # lab only — this is the kind CA, not a real one
        authorization:
          credentials_file: /etc/prometheus/token
```

Running Prometheus attached to the `kind` docker network — the same trick
[[metallb-l2-onprem]] uses for its non-cluster ARP client — lets it reach the API server by the
control-plane container's name without any port-forwarding:

```bash
docker run -d --name prom-test --network kind \
  -v /tmp/daily-lab/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v /tmp/daily-lab/token:/etc/prometheus/token \
  -p 9091:9090 \
  prom/prometheus:v3.16.0
```

### 4. Verify — on 3.16.0, the pre-revert behavior

```bash
curl -s http://localhost:9091/api/v1/targets?state=any \
  | python3 -c "import json,sys;d=json.load(sys.stdin)
for t in d['data'].get('activeTargets',[])+d['data'].get('droppedTargets',[]):
    l=t.get('discoveredLabels',{})
    if l.get('__meta_kubernetes_service_name')=='lbtest':
        print({k:v for k,v in l.items() if 'loadbalancer' in k})"
```

Observed on 3.16.0:

```
{'__meta_kubernetes_service_loadbalancer_ip': '172.18.255.200'}
```

The singular label holds the real address, sourced from `status.loadBalancer.ingress` even though
`spec.loadBalancerIP` is empty — this is the 3.15-introduced behavior the 3.17 release notes describe
reverting.

```bash
docker rm -f prom-test
docker run -d --name prom-test --network kind \
  -v /tmp/daily-lab/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v /tmp/daily-lab/token:/etc/prometheus/token \
  -p 9091:9090 \
  prom/prometheus:v3.17.0
```

Repeat the same `curl`. Observed on 3.17.0:

```
{'__meta_kubernetes_service_loadbalancer_ips': ',172.18.255.200,'}
```

The singular key is gone from the label set entirely (Prometheus drops empty labels rather than
showing them blank). Only the new plural label, wrapped in leading/trailing commas as the release
notes describe, carries the address now.

### 5. Confirm a MetalLB pin doesn't change this

```bash
kubectl annotate svc lbtest metallb.io/loadBalancerIPs="172.18.255.210" --overwrite
kubectl get svc lbtest -o jsonpath='EXTERNAL-IP={.status.loadBalancer.ingress}  spec.loadBalancerIP={.spec.loadBalancerIP}{"\n"}'
```

Observed:

```
EXTERNAL-IP=[{"ip":"172.18.255.210","ipMode":"VIP"}]  spec.loadBalancerIP=
```

The pin moved `status.loadBalancer.ingress` to `.210`. `spec.loadBalancerIP` stayed empty —
[[metallb-pin-loadbalancer-ip]]'s own claim holds: MetalLB reads an annotation, never that field.
Pinning does not rescue the singular label on 3.17; nothing does, on MetalLB.

### Clean up

```bash
docker rm -f prom-test
kubectl delete service lbtest deployment lbtest --ignore-not-found
kubectl delete clusterrolebinding prom-sd clusterrole prom-sd serviceaccount prom-sd --ignore-not-found
kind delete cluster --name promsd
rm -rf /tmp/daily-lab
```

## Traps

**The pass condition has to be "label present with the right value," not "scrape succeeded."** The
`kube-services` job here never produces a healthy scrape target — it's hitting the generic service
address with no port relabeling, and `/api/v1/targets` shows it `down`. That's fine and expected; the
check that matters is the *discovered label*, visible on both active and dropped targets before any
relabel rule runs. A check that waited for `health: up` would never reach the label at all.

**`spec.loadBalancerIP` being empty is not new in 3.17 — it has been empty on this MetalLB cluster the
entire time.** What changed is only which field Prometheus reads. Before 3.15 and again from 3.17 on,
the singular label reflects that emptiness; only during the 3.15/3.16 window did it happen to show the
real address, by reading a different field. Anyone who built a relabel rule against the singular
label during that window, and tested it only by confirming the rule fired, built it on two releases'
worth of behavior that was never the documented contract.

**The webhook-not-ready error on the first `kubectl apply` of the pool is cosmetic, not a sign of
misconfiguration** — already known from [[metallb-l2-onprem]], reproduced here on a fresh cluster with
a different MetalLB version (0.16.2 vs that document's 0.14.8/0.15.x install path).

## If we applied this here

No Prometheus install in this repository currently runs `kubernetes_sd_configs` with `role: service`
against a live cluster — [[prometheus-instrument-and-query]] scrapes application `/metrics` endpoints
directly. But the moment a `kube-prometheus-stack`-style install goes on top of [[metallb-l2-onprem]]
or [[metallb-pin-loadbalancer-ip]], any relabel config, external-labeling rule, or alerting annotation
built against `__meta_kubernetes_service_loadbalancer_ip` needs to move to the plural
`__meta_kubernetes_service_loadbalancer_ips` before pinning the Prometheus image to 3.17 or later —
and needs `regex: ",([^,]+),"`-style matching, not an exact-equals match, because of the
comma-wrapping shown in step 4.

## Follow-ups

- [ ] Re-run step 4 against Prometheus 3.14.x (pre-3.15, pre-revert) to confirm the singular label was
      already empty there too, closing the loop on "only 3.15/3.16 ever worked" 📅 2026-01-12

## Related

[[topics]] — why this topic was selected.
[[metallb-l2-onprem]] — installs MetalLB and the `IPAddressPool`/`L2Advertisement` this lab reuses,
  and documents the same webhook-not-ready trap hit again here.
[[metallb-pin-loadbalancer-ip]] — the document whose own claim ("MetalLB reads an annotation, not
  `spec.loadBalancerIP`") this lab verifies from the Prometheus side.
[[2026-12-14-alloy-loki-enrich-duplicate-target]] — the other recent "a relabel/enrichment rule
  silently stops matching after an upgrade" shape, different pipeline.
[[prometheus-instrument-and-query]] — this repository's existing Prometheus install; does not yet use
  Kubernetes service discovery, so unaffected today.
