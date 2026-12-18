---
title: Topic of the day — kubectl debug's default --profile quietly became general in Kubernetes 1.36
date: 2026-12-02
domain: daily
tags: [daily, container-orchestration]
stack: [kubernetes, kubectl, kind]
summary: Kubernetes 1.36 switched kubectl debug's default profile from legacy to general, so the exact same bare command now grants SYS_PTRACE it didn't grant before — watched strace attach under the new default, fail with "Operation not permitted" under the old one, and watched the API server refuse to remove an ephemeral container once it's added.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (kubectl client v1.37.3, server v1.37.0) · busybox:1.36 and nicolaka/netshoot@sha256:7c6d613e96cbd29bc74f2d1d35035eeb2ec5e7b1cfbbc3277bd697bc3db7b40a as ephemeral-container images · nginx:1.27-alpine as the target
verified: 2026-12-02
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists Container orchestration — "Kubernetes core, workload APIs, scheduling, upgrades" — in scope, and nothing in this repository has used `kubectl debug` or ephemeral containers before: a `grep` for `ephemeralContainer` or `kubectl debug` across `01-install/`, `02-runbook/`, and `03-troubleshoot/` turned up nothing. [[cka-practice-cluster-and-checks-that-lie]] covers RBAC and etcd drills in the same CKA spirit but never touches debug containers.

The generated `kubectl debug` CLI reference — official, versioned, no third party involved — shows the default value of `--profile` changing between releases:

- `https://v1-35.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/` (fetched 2026-12-02): `--profile string Default: "legacy"`, with `legacy` listed among the options.
- `https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug` — the current/latest reference (fetched 2026-12-02): `--profile string Default: "general"`, and the options text no longer lists `legacy` at all: *"Options are "general", "baseline", "restricted", "netadmin" or "sysadmin". Defaults to "general""*.

Kubernetes v1.36 "Haru" shipped 2026-04-22 ([release announcement](https://kubernetes.io/blog/2026/04/22/kubernetes-v1-36-release/)), which lines up with where third-party guides place the switch — but the two dated reference pages above are the primary source for this document, not the blog posts. The practical effect: a `kubectl debug <pod> --image=... --target=<container>` invocation typed from muscle memory, with no `--profile` flag, now grants a capability (`SYS_PTRACE`) it did not grant on any cluster before 1.36. That is a live security-relevant default change on exactly the command operators reach for first during an incident, which is why it beat the other candidates found in the same search pass:

- **GitHub Actions blocking `pull_request_target` by default from 2026-12-02** — real and precisely dated (today), but proving it needs a GitHub-hosted Actions run against a real `pull_request_target` trigger. No local stand-in exists for GitHub's own token-issuance policy, and this repository's labs avoid anything needing a cloud account.
- **Kubernetes 1.35's in-place Pod resize GA** — already sitting in this repository's backlog as [[2026-08-14-inplace-pod-resize-ga]], not-executed. Picking the same topic again before that one is cleared would be restating the backlog instead of reducing it; it stayed under three open not-executed items this run, so the backlog rule didn't force clearing it, but re-picking the same subject serves no one.

## 30-minute lab

```bash
kind create cluster --name daily-kdebug
kubectl wait --for=condition=Ready node --all --timeout=90s

kubectl run target --image=nginx:1.27-alpine --restart=Never
kubectl wait --for=condition=Ready pod/target --timeout=90s
```

### 1. Debug with no `--profile` flag and read back what it actually granted

```bash
kubectl debug target --image=busybox:1.36 --target=target --container=debug-default -- true
kubectl get pod target -o json | python3 -c "
import json, sys
d = json.load(sys.stdin)
for c in d['spec'].get('ephemeralContainers', []):
    print(c['name'], c.get('securityContext'))
"
```

Observed:

```
debug-default {'capabilities': {'add': ['SYS_PTRACE']}}
```

No `--profile` was passed — this is the default, and it added `SYS_PTRACE`. On any cluster built before Kubernetes 1.36 this same command would have produced `None` here, because the default profile was `legacy`, which sets no security context at all.

### 2. Compare against the explicit old default

```bash
kubectl debug target --image=busybox:1.36 --target=target --container=debug-legacy --profile=legacy -- true
```

Observed, verbatim:

```
Targeting container "target". If you don't see processes from this container it may be because the container runtime doesn't support this feature.
--profile=legacy is deprecated and planned to be removed in v1.39. It is recommended to specify other profile, for example "--profile=general".
```

`--profile=legacy` still works on v1.37 — it's deprecated, not gone — but the current official reference page has already dropped it from the `--profile` options text entirely (see Why this topic). Reading only that page, `legacy` looks like it stopped existing; it hasn't, it's just unlisted and scheduled for removal in v1.39.

### 3. Watch the capability difference actually matter: `strace` under each profile

```bash
kubectl debug target --image=nicolaka/netshoot@sha256:7c6d613e96cbd29bc74f2d1d35035eeb2ec5e7b1cfbbc3277bd697bc3db7b40a \
  --target=target --container=debug-general-strace -- sleep 300
kubectl debug target --image=nicolaka/netshoot@sha256:7c6d613e96cbd29bc74f2d1d35035eeb2ec5e7b1cfbbc3277bd697bc3db7b40a \
  --target=target --container=debug-legacy-strace --profile=legacy -- sleep 300

# wait for both to leave ContainerCreating, then:
kubectl exec target -c debug-general-strace -- timeout 2 strace -p 1
kubectl exec target -c debug-legacy-strace  -- timeout 2 strace -p 1
```

### Verify

Expected (both observed this run): the `general`-profile container (today's default, no flag needed) attaches; the `legacy`-profile container is refused the exact same syscall.

```
--- debug-general-strace (default profile) ---
strace: Process 1 attached
rt_sigsuspend([], 8strace: Process 1 detached
 <detached ...>

--- debug-legacy-strace (--profile=legacy) ---
strace: attach: ptrace(PTRACE_SEIZE, 1): Operation not permitted
```

The `ps aux` view of `nginx`'s processes (PID 1 and workers) is identical from both containers — `--target` shares the process namespace regardless of profile. A check that only confirms "I can see the target's processes" would pass under both profiles and prove nothing about the capability difference; `strace -p 1` is the property that actually distinguishes them.

### 4. Confirm an ephemeral container can't be un-added, once added

```bash
kubectl patch pod target --type=json -p='[{"op":"remove","path":"/spec/ephemeralContainers/0"}]'
```

Observed (truncated — the API server returns the full failed diff):

```
The Pod "target" is invalid: spec: Forbidden: pod updates may not change fields other than `spec.containers[*].image`,`spec.initContainers[*].image`,`spec.activeDeadlineSeconds`,`spec.tolerations` (only additions to existing tolerations),`spec.terminationGracePeriodSeconds` (allow it to be set to 1 if it was previously negative)
```

This matches the official concept doc verbatim: *"Like regular containers, you may not change or remove an ephemeral container after you have added it to a Pod."* ([Ephemeral Containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers), fetched 2026-12-02). One third-party article found during candidate search claimed removal is possible on "supported versions" via a spec patch, without naming a version or citing a source — this run's own API server rejects it outright, so take that claim as wrong rather than version-gated until someone shows an actual cluster where it succeeds.

### Clean up

```bash
kind delete cluster --name daily-kdebug
```

## Traps

**The options text and the actual behavior disagree on whether `legacy` still exists.** The current reference page's options sentence lists five profiles and doesn't mention `legacy`. The flag still accepts it, with a deprecation warning, through at least v1.37. Anyone scripting off the rendered docs page alone would conclude the value was already removed.

**A script written before Kubernetes 1.36 that never passed `--profile` changes behavior silently on upgrade.** Nothing about the command line changes — no flag is added or removed — but the container it creates goes from "no extra capabilities" to "`SYS_PTRACE` granted" the moment the control plane crosses 1.36. On a cluster running an admission policy that denies `ADD` capabilities on ephemeral containers, this is also the point where that previously-silent command starts failing.

**`ps aux` succeeding is not evidence the debug container has useful access.** Both profiles showed the target's full process list in this run, because `--target` wires up PID-namespace sharing independent of the security profile. Only an action that actually needs the capability — `strace`, `gdb`, anything calling `ptrace()` — tells the two profiles apart.

**RBAC, not tested here:** the official ephemeral-containers doc states the default `admin` ClusterRole does not grant `update` on the `pods/ephemeralcontainers` subresource. This lab ran as the kind cluster's default cluster-admin context, which has it implicitly — this document does not demonstrate the RBAC-denied case, only states what the doc says about it.

## If we applied this here

[[onprem-3node-kubeadm-ubuntu]] runs Kubernetes 1.31.14 — below the 1.36 threshold, so `kubectl debug` there still defaults to `legacy` today. The moment that cluster's control plane is upgraded past 1.36, every runbook step and muscle-memory command on that host that calls bare `kubectl debug` without `--profile` starts granting `SYS_PTRACE` it didn't grant before, with no warning beyond the generic deprecation text if someone happens to also pass `--profile=legacy` out of habit. [[cka-practice-cluster-and-checks-that-lie]]'s RBAC section is the natural place to add a drill for the `pods/ephemeralcontainers` subresource grant mentioned in Traps, since that repository already builds RBAC-denial scenarios on kind.

## Follow-ups

- [ ] On a non-cluster-admin service account, confirm `kubectl debug` is refused until `update` on `pods/ephemeralcontainers` is granted, and capture the exact RBAC error 📅 2026-12-16

## Related

[[topics]] — why this topic was selected.
[[cka-practice-cluster-and-checks-that-lie]] — same "the check that passes on the wrong answer" shape, RBAC and kind.
[[onprem-3node-kubeadm-ubuntu]] — the real cluster this default change will eventually reach.
[[2026-08-14-inplace-pod-resize-ga]] — the still-open backlog item from the same Kubernetes release line.
