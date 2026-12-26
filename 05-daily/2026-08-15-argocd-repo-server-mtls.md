---
title: Topic of the day — mutual TLS for Argo CD's repo-server (new in 3.5)
date: 2026-08-15
domain: daily
tags: [daily, gitops-and-delivery]
stack: [kubernetes, argocd, helm, kind]
summary: Enable the new opt-in mTLS between argocd-server/controllers and argocd-repo-server shipped in Argo CD 3.5 — and find that the argo-helm chart doesn't wire it the way the upstream docs promise, so creating the Secret alone does nothing until the volume mount is added by hand.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (kubectl client v1.37.4) · Helm v4.3.3 · argo/argo-cd chart 10.20.14 (app v3.6.7)
verified: 2026-12-26
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists GitOps and delivery — Argo CD, Flux, progressive delivery — as in scope. [[argocd-helm-ha-install]] is the only Argo CD document in this repository, and its own stated scope stops at the ingress: "TLS terminates at the ingress, so the server should accept plaintext." Nothing in it addresses traffic between Argo CD's own components once it's inside the cluster network.

**Argo CD v3.5.0 GA shipped 2026-08-04, with a bug-fix release v3.5.1 following 2026-08-12** — three days before this was written ([releases](https://github.com/argoproj/argo-cd/releases)). Among its changes, per the official 3.4→3.5 upgrade notes (fetched 2026-08-15): an **opt-in mutual TLS (mTLS) mode between `argocd-server`, `argocd-application-controller`, `argocd-applicationset-controller`, `argocd-notifications-controller` and `argocd-repo-server`**, and deprecation of the older `--repo-server-strict-tls` flag in favor of `--repo-server-ca-cert-path` ([3.4 to 3.5 upgrade notes](https://argo-cd.readthedocs.io/en/latest/operator-manual/upgrading/3.4-3.5/)). The mechanism itself is documented separately at [Mutual TLS (mTLS) for repo-server](https://argo-cd.readthedocs.io/en/stable/operator-manual/mtls/), fetched 2026-08-15.

This is a new knob directly on the document already in this repository, not a new tool — which is why it won this slot over the other candidates found in the same search pass:

- **GitHub Actions read-only cache tokens for untrusted triggers** (shipped 2026-06-26, [GitHub changelog](https://github.blog/changelog/2026-06-26-read-only-actions-cache-for-untrusted-triggers/)) — real, CI-relevant, and dated, but proving it needs an actual GitHub-hosted Actions run against a `pull_request_target`-style trigger. That's a cloud dependency this repository's labs avoid; there is no local stand-in for GitHub's token issuance.
- **Flux v2.8/v2.9** (Helm v4 support, CLI plugin system — [Flux v2.8.0 announcement](https://fluxcd.io/blog/2026/02/flux-v2.8.0/)) — a legitimate, never-covered GitOps tool, but this repository's only GitOps document is Argo CD-based. Starting a second GitOps stack from scratch scores lower against "touches an existing document" than deepening the one already here.
- **Argo CD Source Integrity / Source Hydrator** (same 3.5 release, same upgrade notes) — flagged explicitly as **Alpha** in the release, and demonstrating it needs a working dry/hydrated-branch Source Hydrator setup with signed commits, which is a bigger build than 30 minutes and thinner on documented specifics right now.

## 30-minute lab

### 1. Cluster and a chart that actually ships 3.5.x

```bash
kind create cluster --name argocd-mtls-demo
kubectl create namespace argocd
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
helm search repo argo/argo-cd --versions | head -3
```

Take the top line's `APP VERSION`. This lab is written against the mTLS feature that shipped in Argo CD **3.5.0** — confirm the chart you're about to pin actually carries `3.5.0` or newer before continuing; [[argocd-helm-ha-install]] itself pins chart `7.x`, which predates this feature. Scanning the full version list (`helm search repo argo/argo-cd --versions`) once answers this for good: **chart `10.2.3` is the first to ship app `v3.5.0`** (`10.2.2` still carries `v3.4.6`). This run pinned the newest available at the time, chart `10.20.14` / app `v3.6.7` — anything `10.2.3` or newer carries the feature.

```bash
export ARGOCD_CHART_VERSION="10.20.14"
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --version "$ARGOCD_CHART_VERSION" \
  --set redis-ha.enabled=false \
  --set server.extraArgs='{--insecure}' \
  --wait --timeout 10m
```

`redis-ha.enabled=false` is [[argocd-helm-ha-install]]'s own single-node workaround — a kind cluster has one schedulable node, and `redis-ha`'s anti-affinity never satisfies on it.

### 2. A CA and one client certificate

The mTLS docs specify the Secret shape but not how to produce the certs — this is plain OpenSSL, not Argo CD-specific:

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -nodes \
  -keyout client-ca.key -out client-ca.crt \
  -subj "/CN=argocd-mtls-demo-ca"

openssl req -newkey rsa:4096 -nodes \
  -keyout client.key -out client.csr \
  -subj "/CN=argocd-repo-server-client"

openssl x509 -req -in client.csr -CA client-ca.crt -CAkey client-ca.key \
  -CAcreateserial -out client.crt -days 825 -sha256
```

### 3. The secret, by the exact name the docs expect

```bash
kubectl -n argocd create secret generic argocd-repo-server-mtls \
  --from-file=client-ca.crt=client-ca.crt \
  --from-file=client.crt=client.crt \
  --from-file=client.key=client.key
```

Per the [mTLS docs](https://argo-cd.readthedocs.io/en/stable/operator-manual/mtls/), this Secret "is automatically mounted at `/app/config/reposerver/mtls` in every relevant pod" and "no ConfigMap changes or flag overrides are required." **That claim is true only for the raw/kustomize install manifests, not for this Helm chart** — see step 4.

### 4. The secret alone does nothing on this chart

```bash
kubectl -n argocd get deploy,sts
```

First surprise, confirmed rather than assumed: in this non-HA chart install, `argocd-application-controller` really is a `StatefulSet`, not a `Deployment` — the restart command below has to target it separately.

Restarting with just the Secret in place and checking the mount:

```bash
kubectl -n argocd exec deploy/argocd-repo-server -- ls /app/config/reposerver/mtls
```

Observed:

```
Defaulted container "repo-server" out of: repo-server, copyutil (init)
ls: cannot access '/app/config/reposerver/mtls': No such file or directory
command terminated with exit code 2
```

Nothing is mounted — no error at startup, no log line, nothing. The upstream docs' "automatic mount" turns out to be a property of the raw manifests (`manifests/base/*/*.yaml` in `argoproj/argo-cd` at tag `v3.6.7`), which do define an `argocd-repo-server-mtls` volume (`optional: true`) and matching `volumeMount` at `/app/config/reposerver/mtls` on all five components. Diffing that against `kubectl -n argocd get deploy argocd-repo-server -o yaml` on chart `10.20.14` shows **no such volume or mount anywhere in the chart's generated Deployment** — the argo-helm chart (checked up to `10.20.14`) never wires this Secret in by default, despite the chart's app version being well past 3.5.0.

The chart does expose a generic escape hatch per component — `repoServer.volumes` / `repoServer.volumeMounts`, and the equivalent `server.*`, `controller.*`, `applicationSet.*`, `notifications.*` keys — that nothing in the mTLS doc or the chart's own `values.yaml` comments points at. Wiring the same volume onto all five manually is what actually turns the feature on:

```yaml title="mtls-values.yaml"
repoServer:
  volumes:
    - name: argocd-repo-server-mtls
      secret:
        secretName: argocd-repo-server-mtls
        optional: true
  volumeMounts:
    - name: argocd-repo-server-mtls
      mountPath: /app/config/reposerver/mtls
server:
  volumes:
    - name: argocd-repo-server-mtls
      secret:
        secretName: argocd-repo-server-mtls
        optional: true
  volumeMounts:
    - name: argocd-repo-server-mtls
      mountPath: /app/config/reposerver/mtls
controller:
  volumes:
    - name: argocd-repo-server-mtls
      secret:
        secretName: argocd-repo-server-mtls
        optional: true
  volumeMounts:
    - name: argocd-repo-server-mtls
      mountPath: /app/config/reposerver/mtls
applicationSet:
  volumes:
    - name: argocd-repo-server-mtls
      secret:
        secretName: argocd-repo-server-mtls
        optional: true
  volumeMounts:
    - name: argocd-repo-server-mtls
      mountPath: /app/config/reposerver/mtls
notifications:
  volumes:
    - name: argocd-repo-server-mtls
      secret:
        secretName: argocd-repo-server-mtls
        optional: true
  volumeMounts:
    - name: argocd-repo-server-mtls
      mountPath: /app/config/reposerver/mtls
```

### 5. Apply the manual wiring, then restart

```bash
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --version "$ARGOCD_CHART_VERSION" \
  --set redis-ha.enabled=false \
  --set server.extraArgs='{--insecure}' \
  -f mtls-values.yaml \
  --wait --timeout 10m

kubectl -n argocd rollout restart deployment argocd-repo-server argocd-server \
  argocd-applicationset-controller argocd-notifications-controller
kubectl -n argocd rollout restart statefulset argocd-application-controller
kubectl -n argocd rollout status deployment/argocd-repo-server --timeout=120s
kubectl -n argocd rollout status statefulset/argocd-application-controller --timeout=120s
```

### Verify

```bash
kubectl -n argocd exec deploy/argocd-repo-server -- ls /app/config/reposerver/mtls
kubectl -n argocd logs deploy/argocd-repo-server --since=5m | grep -i "ephemeral\|client certificate"
```

Observed, after the manual wiring in step 5:

```
client-ca.crt
client.crt
client.key
```

```
time="2026-12-26T00:56:02Z" level=info msg="mTLS enabled for repo-server: requiring client certificates from CA=/app/config/reposerver/mtls/client-ca.crt"
time="2026-12-26T00:56:02Z" level=info msg="Generated ephemeral health-check client certificate (CN=)"
```

Two things worth flagging about this exact output: the `CN=` is empty — not a placeholder for "some value", it genuinely prints nothing after the `=` in this version, so don't go looking for a real CN there. And the no-mount/no-log-line state from step 4 is the real false-pass case to watch for on this chart: it looks exactly like "mTLS silently succeeded with nothing to show," but it actually means the volume was never wired at all.

```bash
kubectl apply -f - <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: HEAD
    path: guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated: {}
EOF
kubectl -n argocd get applications -A
```

A second, independent check: a fresh `Application` reaches `Synced`/`Healthy` within seconds on the mTLS-enabled cluster — observed directly — proving mTLS authenticates the internal call path without blocking it.

### Clean up

```bash
kind delete cluster --name argocd-mtls-demo
rm -f client-ca.key client-ca.crt client-ca.srl client.key client.csr client.crt mtls-values.yaml
```

## Traps

**The upstream "automatically mounted, no flag overrides required" claim is only true for the raw/kustomize install.** Verified directly: the `manifests/base/*/*.yaml` files in `argoproj/argo-cd` at tag `v3.6.7` wire the `argocd-repo-server-mtls` Secret as a volume on all five components; the argo-helm chart's generated Deployments (checked at chart `10.20.14`) have no such volume at all. Anyone following the official mTLS doc against a Helm install — which is how [[argocd-helm-ha-install]] runs Argo CD here — creates the Secret, sees no error, and gets nothing: no mount, no log line, no mTLS. The fix is the chart's generic `repoServer.volumes`/`volumeMounts` (and the matching keys on `server`, `controller`, `applicationSet`, `notifications`), which neither the mTLS doc nor the chart's own values comments mention in this context.

**The repo-server authenticates, it does not authorize.** Quoting the docs directly: "Any client that holds a certificate signed by the trusted CA will pass — regardless of which component is connecting." Step 3 above hands the same client cert to all five components. A compromised `argocd-applicationset-controller` can present that identical cert and be accepted as if it were `argocd-application-controller`. The docs describe a per-component certificate option (separate cert pairs, one per Secret key or one Secret each) as the actual mitigation — the setup above is the minimum that turns mTLS on, not the setup that makes it mean something. This was not re-tested here — building and verifying a second, differently-scoped cert per component is bigger than this slot.

**`argocd-repo-server-mtls` isn't something `helm upgrade` manages.** It's a plain Secret created and rotated outside the chart entirely, on top of now also needing chart-level `volumes`/`volumeMounts` overrides to even be read — two separate things to keep in sync by hand, unlike nearly everything else in [[argocd-helm-ha-install]]'s `argocd-values.yaml`.

**`argocd-application-controller` is a `StatefulSet` in this chart, not a `Deployment`** — confirmed directly via `kubectl -n argocd get deploy,sts`, not assumed. A restart command that only lists `deployment` silently skips it; its client cert never rotates in and it keeps using the previous mTLS state (or none at all) until something else bounces the pod.

**`--repo-server-strict-tls` is deprecated in the same release that adds this**, per the official 3.4→3.5 upgrade notes — not independently verified in this lab. Anyone with that flag already set in `argocd-cmd-params-cm` from an older install would see a deprecation warning on the exact upgrade that also adds the new feature — easy to misread as the new feature causing the warning, when it's an unrelated flag on its way out.

## If we applied this here

[[argocd-helm-ha-install]] pins chart `7.x`; the first chart to ship app `3.5.0` is `10.2.3` (confirmed this run), so adopting this is a jump of several chart majors, not a point upgrade — that install doc doesn't say what else changed across that range, and a multi-major chart bump is not a same-day change on a document that also carries an HA `redis-ha` warning of its own. On top of the version jump, this lab showed the feature needs *two* additions beyond the Secret the docs describe: the chart-level `volumes`/`volumeMounts` overrides on all five components (step 4 above), which have no precedent anywhere in [[argocd-helm-ha-install]]'s values file today. And even with mTLS turned on, the shared-cert setup provides no real authorization boundary per the trap above — enabling it as-is on that cluster would buy a values-file maintenance burden without the security property the feature name implies.

## Follow-ups

- [x] Confirm which `argo/argo-cd` chart version is the first to ship Argo CD app `3.5.0`, and record it before touching [[argocd-helm-ha-install]]'s pinned chart version — done 2026-12-26: **chart `10.2.3`** is the first to carry app `v3.5.0` (`10.2.2` is still `v3.4.6`), confirmed via `helm search repo argo/argo-cd --versions`.
- [ ] Build the per-component separate-cert variant (one cert pair per component instead of the shared one used here) and confirm it actually rejects a wrong-component cert, since the shared setup above cannot demonstrate the authorization boundary the docs describe 📅 2027-01-09

## Related

[[argocd-helm-ha-install]] — the only Argo CD document here; this feature sits inside its step 3 install command.
[[2026-08-12-cosign-sbom-signing]] — same supply-chain-trust theme, one layer over: image signing versus internal service authentication.
[[topics]] — why this topic was selected.
