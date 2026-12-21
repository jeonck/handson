---
title: Topic of the day — in-place Pod resize goes GA in Kubernetes 1.35
date: 2026-08-14
domain: daily
tags: [daily, container-orchestration]
stack: [kubernetes, kubectl, kind]
summary: Resize a running Pod's CPU and memory without recreating it — GA and on by default since Kubernetes 1.35 — and watch which resource needs a restart to apply and which doesn't, plus a `kubectl patch --type merge` variant that looks equally plausible and fails outright.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.35.5@sha256:ce977ae6d65918d0b58a5f8b5e940429c2ce42fa3a5619ec2bbc60b949c0ac95 (kubectl client v1.37.4, server v1.35.5 — client exceeds server by more than one minor version; kind warns about it but every command below still worked) · Docker 29.4.2
verified: 2026-12-21
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists Container orchestration — Kubernetes core, workload APIs, scheduling — as in scope. In-place Pod resize (KEP-1287) graduated from beta to **stable, enabled by default** in **Kubernetes v1.35**, released 2025-12-17 as "Timbernetes" ([release announcement](https://kubernetes.io/blog/2025/12/17/kubernetes-v1-35-release/)), with a dedicated post two days later confirming the graduation and the mechanics ([In-Place Pod Resize Graduates to Stable, 2025-12-19](https://kubernetes.io/blog/2025/12/19/kubernetes-v1-35-in-place-pod-resize-ga)). The feature itself dates back further — alpha in v1.27, beta in v1.33 — but this is the first release where it needs no feature gate and behaves the same on every cluster.

It connects straight to [[schedulable-node-budget]]: that runbook's standing decision caps this cluster at 2 schedulable nodes and sizes every add-on to fit inside that budget up front, because getting the number wrong today means recreating the workload to fix it. In-place resize changes what "getting it wrong" costs — a Pod that was requested too small can be corrected without a delete/recreate cycle, which matters more, not less, on a tight budget where every reschedule has only one other node to land on.

Command syntax throughout is from the official task doc, [Resize CPU and Memory Resources assigned to Containers](https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/), fetched 2026-08-14.

## 30-minute lab

### 1. Cluster, pinned to a build where the feature is GA

kind v0.32.0 (published 2026-06-02) ships a pre-built node image for Kubernetes v1.35.5 ([release notes](https://github.com/kubernetes-sigs/kind/releases/tag/v0.32.0)). This run used kind v0.33.0 with the same pinned `--image` digest — the node image, not the kind binary version, is what fixes the Kubernetes version:

```bash
kind create cluster --name resize-demo \
  --image kindest/node:v1.35.5@sha256:ce977ae6d65918d0b58a5f8b5e940429c2ce42fa3a5619ec2bbc60b949c0ac95
```

### 2. A Pod with an explicit resize policy per resource

Source: the example on the official task page, trimmed. `cpu` is set to apply without a restart, `memory` is set to require one — the two behave differently in the same Pod on purpose, so one Pod is enough to see both outcomes.

```yaml title="resize-demo.yaml"
apiVersion: v1
kind: Pod
metadata:
  name: resize-demo
spec:
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.8
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired
    - resourceName: memory
      restartPolicy: RestartContainer
    resources:
      requests:
        cpu: 100m
        memory: 50Mi
      limits:
        cpu: 200m
        memory: 100Mi
```

```bash
kubectl apply -f resize-demo.yaml
kubectl wait --for=condition=Ready pod/resize-demo --timeout=60s
kubectl get pod resize-demo -o jsonpath='{.status.containerStatuses[0].restartCount}{"\n"}'
```

Observed: `0` — this is the baseline the two resizes below get compared against.

### 3. Resize CPU — no restart expected

The resize subresource is mandatory here: a plain `kubectl patch` against `spec.containers[*].resources` without `--subresource resize` is rejected, because that field stays immutable outside this specific path (see Traps).

The official task page's command takes no `--type` flag at all, so it runs as kubectl's default strategic merge patch:

```bash
kubectl patch pod resize-demo --subresource resize \
  --patch '{"spec":{"containers":[{"name":"pause","resources":{"requests":{"cpu":"150m"},"limits":{"cpu":"300m"}}}]}}'
```

### 4. Resize memory — restart expected

```bash
kubectl patch pod resize-demo --subresource resize \
  --patch '{"spec":{"containers":[{"name":"pause","resources":{"requests":{"memory":"80Mi"},"limits":{"memory":"150Mi"}}}]}}'
```

### Verify

```bash
# 1) restart count: should still be 0 after the CPU resize, 1 after the memory resize
kubectl get pod resize-demo -o jsonpath='{.status.containerStatuses[0].restartCount}{"\n"}'

# 2) the value the kubelet actually applied, not just what was requested
kubectl get pod resize-demo -o jsonpath='{.status.containerStatuses[0].resources}{"\n"}'

# 3) generation the kubelet has processed vs. the latest spec generation — they should match once settled
kubectl get pod resize-demo -o jsonpath='{.status.observedGeneration}/{.metadata.generation}{"\n"}'
```

Observed on this run: restart count `0` right after step 3, `1` right after step 4 — same Pod, same command shape, different outcome because of the `resizePolicy` set in step 2. `status.containerStatuses[0].resources` showed the new numbers both times (`{"limits":{"cpu":"300m","memory":"100Mi"},"requests":{"cpu":"150m","memory":"50Mi"}}` after step 3, memory bumped to 150Mi/80Mi after step 4). `observedGeneration` matched `metadata.generation` (`2/2`, then `3/3`) within the few seconds this check was run after each patch — on a kind control-plane node with nothing else contending for the kubelet, the resize finished before anyone could have caught it mid-flight, so **the "check `kubectl describe pod` if they differ" advice below is unexercised** — this run never saw them differ, only read about `PodResizeInProgress` in the docs. `kubectl describe pod resize-demo` did show the transition as events rather than a status condition: `ResizeStarted` → (for step 4 only) `Killing: ... resize requires restart` → `ResizeCompleted`, each carrying the generation number it applied.

### Clean up

```bash
kind delete cluster --name resize-demo
```

## Traps

**`kubectl patch --type merge --subresource resize` is not what the docs show, and it fails in a confusing way.** An earlier, unexecuted draft of this lab added `--type merge` to the patch command, reasoning that merge patch is the usual tool for changing one field without touching others. Run against this Pod it rejected the patch twice, differently each time:

```
# merge patch naming only the CPU subfields:
The Pod "resize-demo" is invalid:
* spec.containers[0].resources.requests: Forbidden: resource requests cannot be removed
* spec.containers[0].resources.limits: Forbidden: resource limits cannot be removed
* spec: Forbidden: only cpu and memory resources are mutable

# merge patch naming both cpu and memory explicitly, same values as already set:
The Pod "resize-demo" is invalid: spec: Forbidden: only cpu and memory resources are mutable
```

JSON Merge Patch (RFC 7386, what `--type merge` selects) replaces list-typed fields like `spec.containers` wholesale rather than merging each container by name, so the API server sees an attempt to drop everything on the container the patch didn't spell out — including `resizePolicy` and `image` — and rejects it as touching more than cpu/memory. The official task page's command takes **no `--type` flag**, which runs as kubectl's default strategic merge patch; that patch type merges the `containers` list by its `name` key and leaves every other field alone. Copying a patch command and "helpfully" pinning its type is exactly the kind of edit this repository exists to catch before it reaches a real Pod.

**A plain `kubectl patch` against a running Pod's `resources` field fails, and the error doesn't say "use the resize subresource."** Observed: `The Pod "resize-demo" is invalid: spec: Forbidden: pod updates may not change fields other than ...` followed by a diff of the rejected change — `spec.containers[*].resources` is immutable through the normal Pod update path; it only became mutable through `--subresource resize`. Whoever tries the obvious `kubectl edit pod` first gets a validation error that reads like resize isn't supported at all, rather than "you're patching the wrong path."

**Memory shrink is best-effort, not guaranteed.** The docs are explicit that decreasing memory has no OOM protection — the kubelet applies the lower limit and the container can be OOM-killed if it's still using more than the new limit allows. That is a real restart, but it is not the `resizePolicy`-driven restart this lab demonstrates; it looks the same in `restartCount` and needs `kubectl describe pod` to tell apart from a clean resize-triggered restart. Not independently exercised this run — only the clean `RestartContainer` path above was triggered.

**QoS class cannot change under a resize.** A resize that would flip the Pod from `Burstable` to `Guaranteed` (or vice versa) is rejected outright rather than partially applied. Observed by setting `requests.cpu`/`requests.memory` equal to the then-current `limits` on this Burstable Pod: `The Pod "resize-demo" is invalid: spec: Invalid value: "Burstable": Pod QOS Class may not change as a result of resizing` — worth checking before assuming any request/limit combination is resizable.

## If we applied this here

- [[schedulable-node-budget]]'s standing decision is "size each add-on to 2 schedulable nodes before installing." Today, discovering an add-on was undersized means editing the manifest and letting it reschedule — competing for placement against whatever else is already on the other of the 2 nodes. In-place resize turns some of those corrections into a same-node adjustment instead, which matters specifically because that runbook's budget leaves no spare node to reschedule onto during a drain.
- It does not touch the runbook's other two failure modes. Longhorn's replica count and Argo CD's `redis-ha` anti-affinity are both about *how many Pods* get placed, not the size of one Pod — resize has nothing to offer there.
- Nothing in this repository's on-prem docs sets a `resizePolicy` or uses the kubelet's static CPU/Memory manager policy, so the "incompatible with static policy" limitation in the official docs does not currently block anything here — unconfirmed whether that stays true if [[longhorn-storage-onprem]] or [[argocd-helm-ha-install]] ever pin exclusive CPUs.

## Follow-ups

- [ ] Confirm `kubectl` on the on-prem admin host used for [[onprem-3node-kubeadm-ubuntu]] is v1.32+ before relying on `--subresource resize` there

## Related

[[schedulable-node-budget]] — the node-budget runbook this feature changes the cost model for.
[[2026-12-02-kubectl-debug-default-profile]] — a different Kubernetes default that quietly changed behavior, same "copy the command exactly, don't improve it" lesson.
[[topics]] — why this topic was selected.
