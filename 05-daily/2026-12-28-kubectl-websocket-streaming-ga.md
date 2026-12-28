---
title: Topic of the day — kubectl's exec/port-forward WebSocket streaming (KEP-4006) reaches GA in Kubernetes 1.38, and the opt-out env vars are gone
date: 2026-12-28
domain: daily
tags: [daily, container-orchestration]
stack: [kubernetes, kubectl, kind]
summary: Kubernetes 1.38 locks KEP-4006's WebSocket streaming on for good and removes kubectl's own SPDY opt-out — watched the v1.37 client still honor KUBECTL_PORT_FORWARD_WEBSOCKETS=false (SPDY/3.1 on the wire) and the v1.38 client ignore the same variable outright, confirmed from the --v=8 Upgrade header, not from whether the command merely succeeded.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (cluster left unchanged — no kindest/node v1.38 tag exists on Docker Hub yet, see Traps) · kubectl client v1.37.4 and v1.38.0, both pulled from the official dl.k8s.io release binaries, run against the same v1.37.0 server · nginx:1.27-alpine as the target pod
verified: 2026-12-28
duration: 20–30 min
risk: low
---

## Why this topic

[[topics]] lists Container orchestration — "Kubernetes core, workload APIs, scheduling, upgrades" — in scope. Kubernetes v1.38 ("The Lotus of the Heart") shipped 2026-12-16 ([release announcement](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)). No daily-topic document in the last 30 days covers it: [[2026-12-02-kubectl-debug-default-profile]] is a 1.36 default change, [[2026-12-11-kubectl-kyaml-ga]] is a different kubectl feature, and [[2026-12-23-kubectl-kuberc-stable]] covers `kuberc`, not streaming transport.

Two PRs in the v1.38 milestone, read directly from GitHub (fetched 2026-12-28):

- [kubernetes/kubernetes#142860](https://github.com/kubernetes/kubernetes/pull/142860) — "apiserver, kubelet: promote KEP-4006 WebSocket feature gates to GA": promotes `TranslateStreamCloseWebsocketRequests` (beta since 1.30), `PortForwardWebsockets` (1.31), `AuthorizePodWebsocketUpgradeCreatePermission` (1.35) and `ExtendWebSocketsToKubelet` (1.36) to GA, locked on. "They can no longer be disabled."
- [kubernetes/kubernetes#142861](https://github.com/kubernetes/kubernetes/pull/142861) — "kubectl: always use WebSockets for exec, attach and port-forward": removes the `KUBECTL_REMOTE_COMMAND_WEBSOCKETS` and `KUBECTL_PORT_FORWARD_WEBSOCKETS` environment variables outright — not deprecated, not warned, just gone. Release note: "the features are GA."

Both trace back to [KEP-4006, "Transition from SPDY to WebSockets"](https://github.com/kubernetes/enhancements/issues/4006).

The practical effect, and why this beat the other 1.38 candidate found in the same search pass: **Kubernetes 1.38 also stabilizes pod-level resources and in-place pod-level resize** (per the release blog and third-party coverage), which would have been the more obviously "headline" pick — and it directly extends [[2026-08-14-inplace-pod-resize-ga]]'s container-level resize from a different angle. It was dropped for this run because it needs a Kubernetes 1.38 **node**, and Docker Hub's `kindest/node` repository has no `v1.38.*` tag as of today:

```
$ curl -s "https://hub.docker.com/v2/repositories/kindest/node/tags?page_size=25&ordering=last_updated" | ...
newest tag: v1.37.0, last_pushed 2026-08-26
```

The WebSocket-removal change, by contrast, lives entirely in the **kubectl client** — `dl.k8s.io/release/v1.38.0/bin/linux/amd64/kubectl` is already published — so it can be exercised today against the same v1.37.0 server every other recent daily lab in this repository uses, with no new cluster image required. That server-independence is itself worth confirming, not assuming.

## 30-minute lab

```bash
mkdir -p /tmp/ws-lab/bin
curl -sL -o /tmp/ws-lab/bin/kubectl-1.38 "https://dl.k8s.io/release/v1.38.0/bin/linux/amd64/kubectl"
chmod +x /tmp/ws-lab/bin/kubectl-1.38
cp "$(which kubectl)" /tmp/ws-lab/bin/kubectl-1.37   # whatever v1.37.x client was already installed

kind create cluster --name ws-lab --image kindest/node:v1.37.0
kubectl --context kind-ws-lab wait --for=condition=Ready node --all --timeout=120s

kubectl --context kind-ws-lab run wstarget --image=nginx:1.27-alpine --restart=Never
kubectl --context kind-ws-lab wait --for=condition=Ready pod/wstarget --timeout=120s
```

### 1. v1.37 client, default environment — `exec` already negotiates WebSocket

```bash
./bin/kubectl-1.37 --context kind-ws-lab --v=8 exec wstarget -- true 2>&1 | grep -iE "Upgrade:|Connection:"
```

Observed:

```
	Connection: Upgrade
	Upgrade: websocket
```

This confirms the gates were already beta-default-on well before 1.38 — nothing about *this* line changes today. What 1.38 changes is whether you can still turn it off.

### 2. v1.37 client, forcing the old transport with the (still honored) opt-out

```bash
KUBECTL_REMOTE_COMMAND_WEBSOCKETS=false ./bin/kubectl-1.37 --context kind-ws-lab --v=8 exec wstarget -- true 2>&1 | grep -iE "Upgrade:|Connection:"
```

Observed:

```
	Connection: Upgrade
	Upgrade: SPDY/3.1
```

The v1.37 client still honors the variable — the wire protocol actually changes from `websocket` to `SPDY/3.1`.

### 3. v1.38 client — the same opt-out, now silently ignored

```bash
./bin/kubectl-1.38 --context kind-ws-lab --v=8 exec wstarget -- true 2>&1 | grep -iE "Upgrade:|Connection:"
KUBECTL_REMOTE_COMMAND_WEBSOCKETS=false ./bin/kubectl-1.38 --context kind-ws-lab --v=8 exec wstarget -- true 2>&1 | grep -iE "Upgrade:|Connection:"
```

Observed, both runs identical:

```
	Connection: Upgrade
	Upgrade: websocket
```

No error, no deprecation warning — the variable has zero effect. An earlier revision of PR #142861 added a warning for this case; the author removed it before merge, so there is nothing in the client's own output to tell you the flag stopped working.

### 4. Same contrast for `port-forward`

Redirect to a file before grepping — see Traps for why piping straight into `grep` lost the lines when `timeout` killed the process.

```bash
timeout 3 ./bin/kubectl-1.38 --context kind-ws-lab --v=8 port-forward pod/wstarget 18080:80 > pf-1.38-default.log 2>&1
KUBECTL_PORT_FORWARD_WEBSOCKETS=false timeout 3 ./bin/kubectl-1.38 --context kind-ws-lab --v=8 port-forward pod/wstarget 18081:80 > pf-1.38-envfalse.log 2>&1
KUBECTL_PORT_FORWARD_WEBSOCKETS=false timeout 3 ./bin/kubectl-1.37 --context kind-ws-lab --v=8 port-forward pod/wstarget 18082:80 > pf-1.37-envfalse.log 2>&1
grep -iE "Upgrade:|Connection:" pf-1.38-default.log pf-1.38-envfalse.log pf-1.37-envfalse.log
```

Observed:

```
pf-1.38-default.log:	Connection: Upgrade
pf-1.38-default.log:	Upgrade: websocket
pf-1.38-envfalse.log:	Connection: Upgrade
pf-1.38-envfalse.log:	Upgrade: websocket
pf-1.37-envfalse.log:	Connection: Upgrade
pf-1.37-envfalse.log:	Upgrade: SPDY/3.1
```

Same pattern as `exec`: only the v1.37 client with the env var set actually gets SPDY on the wire.

### 5. Confirm the forwarded connection is genuinely functional, not just protocol-negotiated

```bash
./bin/kubectl-1.38 --context kind-ws-lab port-forward pod/wstarget 18090:80 &
PF_PID=$!
sleep 2
curl -sS -o /dev/null -w "curl http_code=%{http_code}\n" http://127.0.0.1:18090/
kill $PF_PID

./bin/kubectl-1.38 --context kind-ws-lab exec wstarget -- sh -c 'echo hello-from-pod'
```

Observed:

```
curl http_code=200
hello-from-pod
```

### Verify

The pass condition is the literal value of the `Upgrade:` response header in the `--v=8` trace at connection setup — `websocket` or `SPDY/3.1` — not whether `exec`/`port-forward` worked. **Known false pass:** `kubectl exec wstarget -- true && echo ok` prints `ok` in all four client/env-var combinations above, regardless of which protocol was actually used. A check built on command success alone would never have caught this change — both protocols function; only `--v=8`'s header line distinguishes them.

### Clean up

```bash
kind delete cluster --name ws-lab
rm -rf /tmp/ws-lab
```

## Traps

**Piping a command you intend to `timeout`-kill straight into `grep` can lose the very lines you're checking for.** The first attempt at step 4 ran `timeout 3 kubectl ... --v=8 port-forward ... | grep -iE "Upgrade:|Connection:"` and printed nothing at all, despite `port-forward` logging the headers within the first few milliseconds of connecting. Redirecting to a file first (`... > out.log 2>&1`, then `grep out.log` after the process exits) reproduced the headers every time. The exact mechanism wasn't isolated further here — flushing of klog's buffered writer under SIGTERM through a pipe is the suspect — but the fix (file first, grep after) is cheap and worth defaulting to for any `--v=8` trace you plan to interrupt.

**The `Upgrade:` and `Connection:` lines in `--v=8` output are indented with a literal tab**, not spaces, and sit inside a multi-line `headers=<...>` block. `grep -i "upgrade"` finds them fine, but a reader scanning the raw log by eye, or a script matching on leading whitespace, can miss them.

**This is a client-side change, independent of server version.** [[onprem-3node-kubeadm-ubuntu]] runs Kubernetes 1.31.14 today — far below 1.38 — but if its operators' workstations get `kubectl` upgraded to 1.38 before the cluster itself is touched, any script or alias on that cluster that sets `KUBECTL_PORT_FORWARD_WEBSOCKETS=false` (for example, to route around a corporate proxy that mishandles `Upgrade: websocket` but tolerates `Upgrade: SPDY/3.1`) stops working with no warning, on a cluster that hasn't changed at all.

**SPDY is not removed from kubectl, only the ability to force it is.** PR #142861's own description says kubectl still falls back to SPDY automatically if WebSocket negotiation genuinely fails against the server. This lab did not reproduce that fallback — it would need a server old enough, or a proxy hostile enough, to refuse the WebSocket upgrade outright, and no node image that old was pulled for this run. That fallback path is confirmed by the PR text only, not observed here.

**The pod-level-resize angle of the same release could not be run at all.** See Why this topic — no `kindest/node:v1.38.*` image exists yet. Picking a sub-feature of the same release that happens to be client-only, rather than waiting on an image that doesn't exist, is what made a lab possible today instead of another `not-executed` backlog entry.

## If we applied this here

[[onprem-3node-kubeadm-ubuntu]] is the cluster this matters for first, per the Traps note above — worth grepping that document and any associated tooling for `KUBECTL_PORT_FORWARD_WEBSOCKETS` or `KUBECTL_REMOTE_COMMAND_WEBSOCKETS` before anyone's local `kubectl` gets bumped to 1.38. [[argocd-helm-ha-install]] relies on `kubectl port-forward` for admin UI access; nothing in it sets either variable today, so it is unaffected, but it is the kind of document that would silently stop having an escape hatch if it ever needed one. [[cka-practice-cluster-and-checks-that-lie]] shares this document's shape — a check that passes regardless of the thing actually being tested — and could use this as a second worked example.

## Follow-ups

- [ ] Re-run step 3 against a `kindest/node:v1.38.*` image once Docker Hub carries one, to confirm the server-side gate lock-on itself (not just the kubectl env var removal) behaves as described 📅 2026-01-15

## Related

[[topics]] — why this topic was selected.
[[2026-08-14-inplace-pod-resize-ga]] — the other half of the same Kubernetes release line, still blocked on a server image rather than a client.
[[2026-12-02-kubectl-debug-default-profile]] — same "default changed silently, nothing on the command line hints at it" shape, same CKA-practice link target.
[[cka-practice-cluster-and-checks-that-lie]] — same "the check that passes on the wrong answer" theme.
[[onprem-3node-kubeadm-ubuntu]] — the real cluster whose operators' local `kubectl` could drift ahead of the cluster version first.
[[argocd-helm-ha-install]] — the only install document in this repository that leans on `kubectl port-forward` for routine access.
