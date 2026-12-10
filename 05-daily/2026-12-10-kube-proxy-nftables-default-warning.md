---
title: Topic of the day — kube-proxy's new "mode left unset" warning (KEP-5343) never reaches a Kubernetes Event, and nftables mode's scary startup error in kind isn't a failure
date: 2026-12-10
domain: daily
tags: [daily, container-orchestration, platform-networking]
stack: [kubernetes, kube-proxy, kind]
summary: Kubernetes 1.37 makes kube-proxy log a warning when `mode` is left blank, but despite the KEP's own description it never raises a Kubernetes Event — and switching to the real replacement, nftables, starts clean but then logs a non-fatal netlink error that looks like a crash while real service traffic keeps working; IPVS, meanwhile, still starts fine in 1.37 with only a deprecation log, not the hard failure a few secondary sources predicted.
source: daily-topic
env: kind v0.33.0, kindest/node:v1.37.0 (single control-plane node) · kubectl client v1.37.3
verified: 2026-12-10
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists "Container orchestration" and "Platform networking" in scope, and this sits on both: kube-proxy's backend choice is the thing every ClusterIP, NodePort, and LoadBalancer Service depends on. **KEP-5343: Make nftables the default kube-proxy backend** ([KEP page, kubernetes.dev](https://www.kubernetes.dev/resources/keps/5343/)) is the mechanism Kubernetes is using to retire the `iptables` default: starting in **v1.37** (released 2026-08-26, ["Garhwal"](https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/)), kube-proxy is supposed to warn, "via logs and events," whenever `mode` is left unset and it falls back to `iptables` — ahead of switching that default to `nftables` in a later release. The companion **KEP-5495: Deprecate ipvs mode in kube-proxy** targets disabling the IPVS proxier by default in **v1.40** and removing it in **v1.43**, and the project's own [2026-11-16 blog post on the removal](https://kubernetes.io/blog/2026/11/16/ipvs-removal/) states the reason up front: "the kernel IPVS API has turned out to be a bad match for the Kubernetes Services API."

This also touches two existing documents directly. [[metallb-l2-onprem]]'s step 1 tells the reader that on a kubeadm 1.31 cluster, a blank `mode:` in the `kube-proxy` ConfigMap "prints `mode: \"\"`... Empty means 'the default', which is iptables, and this setting is not required." That sentence is accurate for 1.31 and, as this lab confirms, still accurate for 1.37 — but it now has an expiration date tied to KEP-5343's default flip. [[onprem-k8s-kubespray-envoy-gateway]] pins `kube_proxy_mode: ipvs` explicitly in its kubespray inventory — exactly the setting KEP-5495 is phasing out.

**Candidates dropped from this slot:**
- **GitHub's read-only Actions cache tokens for untrusted triggers** ([changelog, 2026-06-26](https://github.blog/changelog/2026-06-26-read-only-actions-cache-for-untrusted-triggers/); follow-up [`cache-mode` control, 2026-09-10](https://github.blog/changelog/2026-09-10-control-github-actions-cache-access-with-cache-mode)) — real, dated, and squarely in the CI/supply-chain scope, but observing the read-only-vs-read-write split needs an actual GitHub-hosted run triggered from a fork pull request against a live repository. That is a cloud dependency this skill's labs explicitly rule out, not something reproducible against `kind`/`docker` alone.
- **Cilium or Istio service mesh** — no dated December 2026 release turned up in search; the most recent Istio change notes found (1.31.x) had no confirmed release date, so it didn't clear the "cite why now" bar.
- **OpenTelemetry Collector** — only nightly builds are dated this week (early December 2026); the last confirmed stable tag is from late November. Not a strong enough "now" trigger.

## 30-minute lab

### 1. Build a kind cluster on v1.37.0, and check what it ships in the `kube-proxy` ConfigMap by default

```bash
kind create cluster --name daily-topic --image kindest/node:v1.37.0
kubectl -n kube-system get configmap kube-proxy -o jsonpath='{.data.config\.conf}' | grep 'mode:'
```

Observed: `mode: iptables` — **kind sets the field explicitly**, unlike the blank default [[metallb-l2-onprem]] describes for a kubeadm 1.31 cluster. On an unmodified kind cluster, KEP-5343's new warning never fires; reproducing it needs a deliberate edit (next step).

```bash
POD=$(kubectl -n kube-system get pods -l k8s-app=kube-proxy -o jsonpath='{.items[0].metadata.name}')
kubectl -n kube-system logs "$POD" | grep -iE 'mode|proxier'
```

Observed, with `mode: iptables` set explicitly:
```
I... server_linux.go:144] "Using iptables Proxier"
```
No warning.

### 2. Blank the mode field and watch the warning actually appear

```bash
kubectl -n kube-system get configmap kube-proxy -o jsonpath='{.data.config\.conf}' > /tmp/cur.conf
sed -i 's/^mode: .*/mode: ""/' /tmp/cur.conf
kubectl -n kube-system patch configmap kube-proxy --type merge -p \
  "$(kubectl -n kube-system create configmap kube-proxy --from-file=config.conf=/tmp/cur.conf --dry-run=client -o json \
    | python3 -c 'import json,sys; d=json.load(sys.stdin); print(json.dumps({"data":d["data"]}))')"
kubectl -n kube-system delete pod -l k8s-app=kube-proxy
```

```bash
POD=$(kubectl -n kube-system get pods -l k8s-app=kube-proxy -o jsonpath='{.items[0].metadata.name}')
kubectl -n kube-system logs "$POD" | grep -iE 'mode specified|Using.*Proxier'
```

Observed, verbatim:
```
E... server_linux.go:141] "No kube-proxy mode specified: defaulting to 'iptables'. Note that in Kubernetes 1.40 the default mode will switch to 'nftables'. If you wish to continue using 'iptables' mode, you must explicitly specify 'mode: iptables' in the kube-proxy config file, or '--proxy-mode iptables' on the kube-proxy command line."
I... server_linux.go:144] "Using iptables Proxier"
```

Note the `E` klog prefix (error-level), not `W` (warning-level) — worth knowing if a log-based alert filters by level.

### 3. Check for the Event the KEP page says should also exist

```bash
kubectl -n kube-system get events --field-selector type=Warning
kubectl -n kube-system get events --sort-by=.lastTimestamp | grep -i 'mode\|proxy'
```

**Observed: no Event anywhere mentions the mode default.** Every Event tied to the kube-proxy pod was a routine `Scheduled`/`Pulled`/`Created`/`Started`/`Killing` lifecycle event. The KEP page states the warning comes "via logs and events" — only the log half showed up here.

### 4. Switch to the actual replacement, nftables, explicitly

```bash
# edit config.conf's mode to "nftables", patch the ConfigMap, delete the kube-proxy pod again
```

Observed, verbatim:
```
I... server_linux.go:231] "Using nftables Proxier"
I... server.go:530] "Version info" version="v1.37.0"
...
E... proxier.go:1285] "Failed to list existing sets" err="receiveAckAware: netlink receive: no such file or directory" ipFamily="IPv4"
E... proxier.go:1285] "Failed to list existing sets" err="receiveAckAware: netlink receive: no such file or directory" ipFamily="IPv6"
```

No crash, no restart — the pod stayed `1/1 Running`. Checked whether this error was actually breaking anything:

```bash
kubectl create deployment nginx --image=nginx:1.27-alpine
kubectl expose deployment nginx --port=80
kubectl wait --for=condition=available deployment/nginx --timeout=60s
kubectl run curltest --image=busybox:1.36 --restart=Never -it --rm --command -- \
  wget -qO- --timeout=5 http://nginx.default.svc.cluster.local
```

Observed: nginx's welcome page HTML came back. The netlink error is cosmetic in this sandbox (a nested-container limitation talking to `nf_tables` over netlink from inside kind's docker-in-docker node, not a defect in the nftables proxier), but it reads exactly like the kind of error someone would page on at 2am.

### 5. Switch to `ipvs` explicitly, and check whether KEP-5495 already makes it fail in v1.37

```bash
# edit config.conf's mode to "ipvs", patch, delete pod
kubectl -n kube-system logs <new-pod> | head -10
```

Observed, verbatim:
```
I... server_linux.go:191] "Using ipvs Proxier"
E... server_linux.go:193] "The ipvs proxier has been deprecated and will be disabled by default in Kubernetes 1.40 and removed in Kubernetes 1.43. Migrate to the 'nftables' proxier instead."
```

Pod stayed `1/1 Running`. **This corrects a claim this run's own search turned up** — a secondary source read as saying the `KubeProxyIPVS` gate already defaults to `false` in v1.37 and that IPVS mode errors out. It does not, as of v1.37.0: it runs, and only logs a deprecation warning, with the same `1.40`/`1.43` numbers the removal blog post gives.

### Verify

**Pass, observed:** step 2's exact warning text when `mode` is blank; step 1's silence when `mode: iptables` is explicit; step 4's working Service despite the alarming netlink log; step 5's deprecation-only (non-fatal) IPVS startup.

**Fail, observed** — break it on purpose with an invalid value:

```bash
sed -i 's/^mode: .*/mode: bogus/' /tmp/cur.conf
# patch, delete pod
kubectl -n kube-system get pods -l k8s-app=kube-proxy
kubectl -n kube-system logs <new-pod>
```

Observed:
```
NAME               READY   STATUS   RESTARTS
kube-proxy-mzx7v   0/1     Error    1 (7s ago)

E... run.go:72] "command failed" err="failed validate: KubeProxyConfiguration.Mode.ProxyMode: Invalid value: \"bogus\": must be iptables, ipvs, nftables or blank (blank means the best-available proxy [currently iptables])"
```
`CrashLoopBackOff`, not a silent no-op — and the validator's own words confirm "blank means ... iptables" as the still-current behavior in v1.37.

### Clean up

```bash
kind delete cluster --name daily-topic
docker rmi kindest/node:v1.37.0
rm -f /tmp/cur.conf
```

Ran clean in this session — `docker ps -a` empty afterward, image untagged and deleted.

## Traps

**The new warning never reaches a Kubernetes Event, only a log line, despite the KEP page's own "via logs and events" description.** Anyone building an alert on `kubectl get events` (or an Event-based tool like `kubewatch`) to catch clusters still relying on the implicit default will see nothing — this is log-only in v1.37.0. Confirmed by checking events immediately after the warning appeared in logs, not assumed from the absence.

**An unmodified kind cluster never exercises this warning**, because kind's own kube-proxy ConfigMap already sets `mode: iptables` explicitly. A reader trying to reproduce "the new 1.37 warning" against a stock `kind create cluster` will see nothing happen and may wrongly conclude the KEP didn't ship — the warning only fires once `mode` is blanked out deliberately, which is the opposite of what most real clusters do.

**The nftables proxier's startup error looks exactly like a crash and is not one.** `"Failed to list existing sets" err="receiveAckAware: netlink receive: no such file or directory"` fired on every IP family, at `E`-level, immediately after a clean "Using nftables Proxier" line — and the pod stayed `1/1 Running` with working Services the whole time. This is a kind-in-docker netlink-socket limitation, not a defect in nftables mode itself; filing it as an nftables bug, or paging on it, would be the wrong response. Worth re-testing on a real (non-nested) node before trusting that this error is always benign elsewhere.

**IPVS does not hard-fail in v1.37 — it only logs a deprecation warning.** A plausible-sounding secondary source (not the primary KEP or release blog) suggested the `KubeProxyIPVS` gate already defaults to `false` this release and kube-proxy exits with an error in IPVS mode. Running it showed otherwise: `ipvs` still starts and works in v1.37.0. Treat any claim about exact gate-flip versions as unverified until run against the real binary — this is the second time in two weeks this repository has caught a version-numbered claim about kube-proxy/kubelet behavior that didn't match what the binary actually did (see [[2026-12-09-kubelet-crashloopbackoff-max-delay]]'s beta-gate check).

## If we applied this here

[[metallb-l2-onprem]]'s step 1 ("blank means iptables, and this setting is not required") stays correct through v1.37 — confirmed here, not just inherited — but it is now a claim with a sunset: once a cluster reaches v1.40, the same blank field stops meaning `iptables` and starts meaning `nftables`, which changes what "If kube-proxy runs in IPVS mode, MetalLB L2 requires `strictARP: true`" is even checking. That document's "Check which mode you are in" step should be re-read before this repository's [[onprem-3node-kubeadm-ubuntu]] cluster, or any kind lab, is ever upgraded past v1.37.

[[onprem-k8s-kubespray-envoy-gateway]]'s explicit `kube_proxy_mode: ipvs` pin is the setting KEP-5495 is retiring. Nothing breaks today or at v1.37 — confirmed above — but the 1.40 default-disable and 1.43 removal dates are real, and that document doesn't currently mention either.

## Follow-ups

- [ ] Re-run step 2 and step 5 of this lab against `kindest/node:v1.40.0` once it's published, to confirm the default actually switches to nftables and IPVS actually gets disabled by default as both KEPs state 📅 2027-04-01

## Related

[[topics]] — why this topic was selected.
[[metallb-l2-onprem]] — the document whose "blank mode means iptables" claim this adds a version-bound expiration to.
[[onprem-k8s-kubespray-envoy-gateway]] — pins `kube_proxy_mode: ipvs` explicitly, the setting KEP-5495 is phasing out.
[[2026-12-09-kubelet-crashloopbackoff-max-delay]] — same pattern of a version-numbered KEP claim not matching the binary's actual behavior once run.
