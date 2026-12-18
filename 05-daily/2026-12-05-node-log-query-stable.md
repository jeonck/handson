---
title: Topic of the day — Node Log Query goes stable in Kubernetes 1.36, and it crash-loops the kubelet if you get the two flags backwards
date: 2026-12-05
domain: daily
tags: [daily, incident-response]
stack: [kubernetes, kubectl, kind]
summary: Kubernetes 1.36 makes Node Log Query stable — read a node's kubelet/journald logs through the API server, no SSH and no `kubectl debug` pod. Watched it serve real logs, watched a bad kubelet config crash-loop the node, watched the RBAC check actually deny, and watched `kubectl get --raw` with `--token` silently ignore the token and pass as admin.
source: daily-topic
env: kind 0.33.0, kindest/node:v1.36.4 (single control-plane node) · kubectl client v1.37.3
verified: 2026-12-05
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists "Incident response — on-call operations, postmortems, runbook automation" and "Container orchestration" in scope. No document here touches node-level log access without `kubectl exec`/`kubectl debug` — [[2026-12-02-kubectl-debug-default-profile]] covers the ephemeral-container route, but that needs a Pod placed on the node and a container image pulled; Node Log Query needs neither.

**Node Log Query graduated to stable in Kubernetes v1.36**, released 2026-04-22. The `NodeLogQuery` feature gate is now locked to `true` ([Kubernetes v1.36 release blog](https://kubernetes.io/blog/2026/04/22/kubernetes-v1-36-release/), [System Logs — Log query, kubernetes.io](https://kubernetes.io/docs/concepts/cluster-administration/system-logs/)). The KEP (introduced v1.27, beta in v1.30) reached stable eight months before this was written — old enough that it's reasonable to expect it on a current cluster, new enough that nothing here had tried it yet. A `grep` for `NodeLogQuery`, `enableSystemLogHandler`, or `nodes/proxy` across this repo turned up nothing outside this document.

The feature matters for on-call specifically: before it, reading kubelet/containerd-level logs on a node meant SSH to the node (not always possible — managed node groups, Bottlerocket, Talos) or a privileged debug pod. This gives a cluster-admin a `kubectl get --raw` call instead, authorized through normal RBAC.

## 30-minute lab

### 1. Create a kind cluster with the kubelet config this feature actually needs

Source: [System Logs — Log query](https://kubernetes.io/docs/concepts/cluster-administration/system-logs/). The docs say the feature needs `enableSystemLogHandler` and `enableSystemLogQuery` both `true` on the target node — see Traps for why setting only one of them the wrong way doesn't just disable the feature, it stops the kubelet from starting at all.

```yaml title="kind-config.yaml"
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  kubeadmConfigPatches:
  - |
    kind: KubeletConfiguration
    enableSystemLogHandler: true
    enableSystemLogQuery: true
```

```bash
kind create cluster --name node-log-query --image kindest/node:v1.36.4 --config kind-config.yaml
kubectl wait --for=condition=Ready node --all --timeout=120s
```

Observed: cluster came up, node `Ready` in ~20s. `kindest/node:v1.36.4` runs Debian 13 "trixie" with systemd 257 as PID 1 inside the container — `journalctl` is present, which this feature depends on (see Traps). Confirmed the patch landed:

```bash
docker exec node-log-query-control-plane cat /var/lib/kubelet/config.yaml | grep -i systemlog
# enableSystemLogHandler: true
# enableSystemLogQuery: true
```

### 2. Read kubelet's journald logs through the API server

Source: [System Logs — Log query](https://kubernetes.io/docs/concepts/cluster-administration/system-logs/) (verbatim command form).

```bash
NODE=node-log-query-control-plane
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/logs/?query=kubelet&tailLines=5"
```

Observed: five real journald lines, e.g. `Dec 05 02:49:02.461867 node-log-query-control-plane kubelet[727]: I1205 ... "Observed pod startup duration" pod="kube-system/coredns-589f44dc88-qvphb" podStartSLOduration=12.46...`. No SSH, no `kubectl exec`, no pod placed on the node.

### 3. Filter by pattern, and read a plain file instead of a systemd unit

```bash
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/logs/?query=kubelet&pattern=coredns" | wc -l
# 6
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/logs/?query=alternatives.log" | head -3
# update-alternatives 2026-12-05 02:48:34: run with --set iptables /usr/sbin/iptables-nft
```

Observed: `pattern` is a PCRE match applied server-side before the result is returned — 6 of the tail lines mentioned `coredns`. `query` also accepts a bare filename under `/var/log/` — this one has nothing to do with journald.

### Verify

**Pass, observed:** the two commands in step 2 and 3 above — real log content, exit `0`.

**Fail, observed — three different ways, each confirmed by actually breaking it:**

1. **Omit `query` entirely.** `kubectl get --raw "/api/v1/nodes/${NODE}/proxy/logs/"` returns exit `0` and an HTML directory listing of `/var/log` (`<a href="alternatives.log">`, `<a href="containers/">`, `<a href="pods/">`) — **not an error**. See Traps: this is the shape that costs someone a debugging session, because it looks like a response to the query you asked, and it is not.
2. **Set `enableSystemLogHandler: false` with `enableSystemLogQuery: true`.** The kubelet refuses to start at all: `journalctl -u kubelet` showed `"command failed" err="failed to validate kubelet configuration, error: invalid configuration: enableSystemLogHandler is required for enableSystemLogQuery"`, repeating every ~1s as systemd auto-restarted it, node stuck `NotReady`. This settles the ambiguity the upstream docs leave open — see Traps.
3. **Set both flags `false` and query anyway.** `kubectl get --raw ".../logs/?query=kubelet"` → `Error from server (MethodNotAllowed): the server does not allow this method on the requested resource`, exit `1`. This is the actual "feature is off" error — distinct from both failures above.

### RBAC, confirmed both ways

```bash
kubectl auth can-i get nodes/proxy --as=system:serviceaccount:default:restricted-viewer
# no
```

A service account with only `get,list` on `pods` cluster-wide, tested through a **separate kubeconfig carrying only its token** (no client cert): `Error from server (Forbidden): ... cannot get resource "nodes/proxy" in API group "" at the cluster scope`, exit `1`. After granting a ClusterRole with `verb: get, resource: nodes/proxy` and binding it to that service account, the same call returned real log lines, exit `0`.

### Clean up

```bash
kind delete cluster --name node-log-query
```

Observed: cluster and its one container gone, `docker ps -a` empty afterward.

## Traps

**`kubectl get --raw ... --token=<token>` silently ignores the token if the current context already carries a client certificate, and the call succeeds as the admin identity from the kubeconfig.** Tried to prove the RBAC-denial case above with `--token=$(kubectl create token restricted-viewer)` against the default `kind-node-log-query` context — it returned real logs, exit `0`, looking exactly like "a low-privileged service account can read node logs." Retried with a **deliberately garbage token string** on the same command — still exit `0`, same logs. The flag was never exercised. The fix is a kubeconfig that carries *only* the token (`kubectl config set-credentials ... --token=... ` into a fresh file with `set-cluster`/`set-context`, no client-cert user) — that one correctly returned `Forbidden`. A check against `kubectl get --raw --token=` without this is a check that always passes.

**`enableSystemLogHandler` and `enableSystemLogQuery` are not independent switches — one depends on the other, and getting it backwards doesn't disable the feature, it stops the kubelet from starting.** The current upstream docs are internally inconsistent about which flag still matters now that the `NodeLogQuery` feature gate is locked to `true` in v1.36: one passage says both must be `true`, another says `enableSystemLogHandler` is "the only option required." Neither passage mentions that `enableSystemLogQuery: true` with `enableSystemLogHandler: false` fails kubelet *config validation* outright (`enableSystemLogHandler is required for enableSystemLogQuery`), crash-looping the node. Set both together, or neither.

**A request with no `query` parameter is not a failure — it's a directory listing of `/var/log` on the node, returned as `200`/exit `0`.** If a runbook checks only the exit code to confirm "node log access works," this passes on a misconfigured call that queried nothing. The pass condition has to be the log *content* (a kubelet line, a timestamp you expect), not a non-error exit code.

**The RBAC warning in the docs is not decorative.** [System Logs](https://kubernetes.io/docs/concepts/cluster-administration/system-logs/) warns that `get` on `nodes/proxy` "also authorizes access to powerful kubelet APIs that can be used to execute commands in any container running on the node" — this was not independently re-verified here (would need a second lab exercising `kubectl exec`/`attach` through the same proxy path), but it means the ClusterRole granted above for "read-only" log access is not read-only in practice. Treat it as node-root-equivalent when deciding who gets it.

**This needs journald (or `/var/log/<service>.log`), which rules Talos out entirely.** [[talos-kubernetes-local-cluster]] runs an immutable OS with no systemd and no shell — there is no `journalctl` to query and no kubeadm-style `kubeadmConfigPatches` to set these kubelet flags through. Not tested here (no Talos node was stood up for this), but the architecture makes it a documentation-only conclusion, not a guess: Talos's own docs describe log access through `talosctl logs`, a different mechanism entirely.

## If we applied this here

[[onprem-3node-kubeadm-ubuntu]] and [[onprem-k8s-kubespray-envoy-gateway]] both run kubeadm/kubespray on real Ubuntu nodes with systemd — `enableSystemLogHandler`/`enableSystemLogQuery` would need adding to the kubelet config on every node (a kubeadm `KubeletConfiguration` patch or `/var/lib/kubelet/config.yaml` edit plus restart, same as this lab), and then **`get` on `nodes/proxy` only to whoever is actually on call** — see the RBAC trap above about what else that grant allows. [[talos-kubernetes-local-cluster]] cannot use this at all; `talosctl logs` is the equivalent there, unexplored in this document.

[[2026-12-02-kubectl-debug-default-profile]] is the other node-diagnostics document in this repo — that one needs a Pod scheduled on the node and a debug image pulled; this one needs neither, which matters when the node is the thing that's unhealthy and scheduling a new pod onto it is exactly what you can't rely on.

## Follow-ups

- [ ] Exercise `nodes/proxy` exec/attach (not just `logs/`) against a running container on a kind node, to confirm or correct the "node-root-equivalent" reading of the RBAC warning above 📅 2026-12-19

## Related

[[topics]] — why this topic was selected.
[[2026-12-02-kubectl-debug-default-profile]] — the other node/pod-level diagnostic path in this repo, needs a Pod on the node where this does not.
[[onprem-3node-kubeadm-ubuntu]] — a real systemd/journald target this applies to.
[[talos-kubernetes-local-cluster]] — a target this cannot apply to at all.
