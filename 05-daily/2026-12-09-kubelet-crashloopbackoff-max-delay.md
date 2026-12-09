---
title: Topic of the day — capping the CrashLoopBackOff delay per node (KEP-5593), and an out-of-range value takes the kubelet down with it
date: 2026-12-09
domain: daily
tags: [daily, incident-response, container-orchestration]
stack: [kubernetes, kubelet, kind]
summary: Kubernetes' kubelet can now cap the CrashLoopBackOff delay per node instead of growing to the 5-minute default — watched the default backoff actually widen (13s, 25s, 59s), watched the capped version stay flat at ~10-15s, and watched an out-of-range value crash-loop the kubelet itself with the exact validation error.
source: daily-topic
env: kind v0.33.0, kindest/node:v1.37.0 (single control-plane node), kubelet v1.37.0 · kubectl client v1.37.3
verified: 2026-12-09
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists both "Container orchestration — Kubernetes core, workload APIs, scheduling, upgrades" and "Incident response — on-call operations, postmortems, runbook automation" in scope, and this feature sits exactly on the line between them: it's a kubelet-level config change whose entire point is shortening the time a crash-looping workload spends unreachable during an incident. [[pod-crashloopbackoff]] already documents the symptom (*"the container died and kubelet is restarting it on a widening backoff (10s → 20s → … → 5m)"*) but treats that growth as fixed. It no longer is.

**KEP-5593: Configure the max CrashLoopBackOff delay** ([KEP page, kubernetes.dev](https://www.kubernetes.dev/resources/keps/5593/)) adds a `crashLoopBackOff.maxContainerRestartPeriod` field to `KubeletConfiguration` (`kubelet.config.k8s.io/v1beta1`), gated by `KubeletCrashLoopBackOffMax`. It split off KEP-4603 ("Tune Crashloop Backoff"), reached **Alpha in v1.32 and Beta in v1.35** — the KEP page's own beta graduation criteria state the gate is enabled by default. This lab ran on **kindest/node:v1.37.0**, two minor versions past that beta milestone, and confirmed the gate is on by default first-hand: setting the field produced no "feature disabled, ignoring" warning in the kubelet log, and the field visibly changed behavior (see below).

Scope, per the KEP: the field is **per-node, not per-pod** — a rejected alternative design (`restartPolicy: Rapid` on the Pod) was turned down over node-stability and API-skew concerns, so this is something a cluster operator sets in kubelet config, not something a workload author sets in a manifest. Valid range is **1–300 seconds**; the default (unset) keeps today's behavior (10s initial delay, 300s cap) unchanged — this is opt-in, not a default-behavior change.

**Candidates dropped from this slot:**
- **HPA scale-to-zero reaching Beta in the same v1.37 release** ([Kubernetes v1.37 HPA blog, 2026-09-02](https://kubernetes.io/blog/2026/09/02/kubernetes-v1-37-hpa-scale-to-zero-beta/)) — a strong, dated candidate, but it only works with an object or external metric (the API server rejects `minReplicas: 0` with CPU/memory alone), which means standing up Prometheus plus `prometheus-adapter` and getting the aggregation layer's APIService registered correctly — well past a 30-minute budget and a well-known source of unrelated cert/APIService failures in kind. Logged here as a topic worth returning to with a dedicated lab slot, not dropped for lack of merit.
- **Argo CD 3.6 features (OCI ApplicationSet generator, OTel tracing)** — Argo CD was already this slot's topic twice in the last 30 days ([[2026-11-20-argocd-3-6-server-side-diff-default]], [[2026-12-08-argocd-rollback-rbac]]); a third pass within the window didn't clear the "not repeated" bar without a sharply different angle.
- **Grafana Workflows / IRM for incident automation** — the closest fit to "runbook automation" in this week's search results, publicly previewed 2026-10-20, but it's a Grafana Cloud feature with no local, no-spend equivalent — ruled out by [[topics]]'s own "no cloud spend" constraint.
- **`kubectl run --filename`/`-f` deprecation flagged in the v1.37 sneak peek** — real and dated, but it's a one-line behavior change with no failure mode worth a 30-minute lab around.

## 30-minute lab

### 1. Build a kind cluster on the exact version this graduated into, and watch the *default* backoff actually widen

```bash
kind create cluster --name crashloop-lab --image kindest/node:v1.37.0
kubectl wait --for=condition=Ready node/crashloop-lab-control-plane --timeout=120s
```

```yaml title="crasher.yaml"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crasher
spec:
  replicas: 1
  selector:
    matchLabels:
      app: crasher
  template:
    metadata:
      labels:
        app: crasher
    spec:
      containers:
      - name: crasher
        image: busybox:1.36
        command: ["sh", "-c", "echo dying now; exit 1"]
```

```bash
kubectl apply -f crasher.yaml
```

Polled `restartCount` every second and timestamped every change — no `sleep N; check once` here, the point is the *interval between* restarts:

```
restart 0→1   immediate (no backoff before the first retry)
restart 1→2   ~13s later
restart 2→3   ~25s later
restart 4→5   ~59s later   (logged separately, after a gap)
```

**Observed, not assumed:** the interval roughly doubles each time (13s → 25s → 59s), which lines up with the documented default sequence (10s, 20s, 40s, 80s, 160s, capped at 300s) once scheduling and image-pull jitter are allowed for. **This lab did not wait out the full climb to the 300s cap** — that's a further ~10 minutes of pure waiting for a number this document already has on good authority ([[pod-crashloopbackoff]], and the KEP page's own "300s" default) — so the 300s figure itself is cited, not re-observed here.

### 2. Set the per-node cap, and confirm the gate is on by default

The kind node runs kubelet as a real systemd unit inside the node container — no static pod, so this is a straight file edit plus restart, not a `kubectl` operation:

```bash
kubectl delete deployment crasher
docker exec crashloop-lab-control-plane sh -c \
  "printf 'crashLoopBackOff:\n  maxContainerRestartPeriod: 10s\n' >> /var/lib/kubelet/config.yaml"
docker exec crashloop-lab-control-plane systemctl restart kubelet
docker exec crashloop-lab-control-plane systemctl is-active kubelet
```

Observed: `active`, and nothing in `journalctl -u kubelet` about the field being ignored — the beta gate really is on by default on this version, confirmed by behavior, not assumption (see Traps for the duplicate-key wrinkle this command leaves behind).

### 3. Redeploy, and watch the cap actually hold

```bash
kubectl apply -f crasher.yaml
```

Same per-second polling as step 1:

```
restart 1→2   10s
restart 2→3   13s
restart 3→4   11s
restart 4→5   12s
restart 5→6   13s
restart 6→7   15s
restart 7→8   11s
restart 8→9   13s
restart 9→10  14s
```

**Observed:** nine consecutive restarts, every interval 10-15s, no doubling — flat where step 1 was exponential. That flatness, not a single "it worked" line, is the actual proof the field took effect.

### 4. Break it on purpose: a value outside 1-300s

```bash
docker exec crashloop-lab-control-plane sh -c \
  "sed -i 's/maxContainerRestartPeriod: 10s/maxContainerRestartPeriod: 400s/' /var/lib/kubelet/config.yaml"
docker exec crashloop-lab-control-plane systemctl restart kubelet
docker exec crashloop-lab-control-plane journalctl -u kubelet --no-pager -n 5
```

Observed, verbatim:

```
E1209 05:31:01.865729    3004 run.go:72] "command failed" err="failed to validate kubelet configuration,
error: invalid configuration: CrashLoopBackOff.MaxContainerRestartPeriod (got: 400 seconds) must be set
between 1s and 300s, path: &TypeMeta{Kind:,APIVersion:,}"
```

The kubelet exited 1, and systemd restarted it into the same failure every ~1s — the node went `NotReady` for as long as the bad value stayed in the file. This matches the KEP's documented validation range exactly.

Fixed it back (`400s` → `10s` in the same file, `systemctl restart kubelet`) and confirmed the node returned `Ready` within 10s.

### Verify

**Pass, observed:** step 3's nine restart intervals, all 10-15s, contrasted against step 1's widening 13s/25s/59s sequence. A single flat interval could be luck; nine in a row with no growth is the property, not a proxy for it.

**Fail, observed:** step 4's kubelet validation error and the node going `NotReady` — a config mistake here doesn't silently no-op, it takes the node down.

### Clean up

```bash
kind delete cluster --name crashloop-lab
docker ps -a   # empty afterward
```

## Traps

**Appending `crashLoopBackOff: maxContainerRestartPeriod: 10s` to a kubeadm-generated `config.yaml` creates a duplicate top-level key** — the file already had `crashLoopBackOff: {}` from kubeadm's own defaulting, further up the file. The behavior in step 3 proves the kubelet used the appended (last) value, which matches "last key wins" for the YAML parser in use here, but that's an accident of parser behavior, not a documented guarantee. The correct fix is editing the existing `crashLoopBackOff: {}` line in place. This lab used `sed`/`sh -c` append-and-observe instead of an in-place edit because it was faster to demonstrate, and the result happened to be correct — flagging it as a trap rather than a recommended technique.

**The first restart has no backoff at all.** Any check or runbook step that assumes "the delay before the first restart proves backoff is active" is checking a restart that was never delayed — the growth (and later, the cap) only shows up from the second crash onward.

**A kubelet restart resets the backoff state it's tracking.** Comparing "before" and "after" behavior on the same node only works if you let a fresh crash loop establish itself after the kubelet restart — reusing restart counts or timing observed before the restart will not reflect the new setting.

**Out-of-range input doesn't degrade gracefully — it takes the kubelet, and therefore the whole node, down.** The default behavior this field exists to improve (a workload stuck in a slow backoff) is strictly less bad than what a typo produces here. Validate the value out-of-band before it ever reaches a real node's config.

**This is a node-wide setting with no per-workload override.** One noisy legacy container and one workload where the full 300s cap is actually protecting a downstream dependency cannot get different values on the same node — the KEP's own rejected-alternatives section explicitly ruled out a per-pod `restartPolicy: Rapid` knob for this reason.

## If we applied this here

[[pod-crashloopbackoff]]'s line about the backoff "widening to 5m" stays correct as the *default* — this doesn't change what a cluster looks like out of the box, only what an operator can opt into. [[onprem-3node-kubeadm-ubuntu]] is the one document here that actually manages kubelet config on real nodes via kubeadm; applying this there means a `KubeletConfiguration` patch plus a kubelet restart on every node, one at a time — this lab restarted kubelet on a disposable single-node kind cluster with no running workloads to protect, which hides the real blocker: restarting kubelet on a production node is itself a disruptive action that the on-call runbook doesn't currently cover, and doing it node-by-node without first draining risks exactly the kind of brief `NotReady` window this lab watched happen on purpose in step 4.

## Follow-ups

- [ ] Apply the `crashLoopBackOff.maxContainerRestartPeriod` patch through kubeadm's `KubeletConfiguration` patch mechanism (not a manual file edit) against one node of [[onprem-3node-kubeadm-ubuntu]], to confirm the in-place edit avoids the duplicate-key trap seen here 📅 2026-12-23

## Related

[[topics]] — why this topic was selected.
[[pod-crashloopbackoff]] — the troubleshooting doc whose "widening backoff" description this adds a node-level override to.
[[onprem-3node-kubeadm-ubuntu]] — the real kubeadm target this would need to be applied to, node by node.
