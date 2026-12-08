---
title: Topic of the day — Argo CD 3.6's rollback RBAC action is opt-in, and `sync` silently grants it until you turn the switch on
date: 2026-12-08
domain: daily
tags: [daily, gitops-and-delivery]
stack: [kubernetes, argocd, kind]
summary: A dedicated `rollback` RBAC action shipped in Argo CD 3.6, but it's disabled by default — anyone with `sync` can already roll back until `server.rbac.rollback.enforce.enable` is turned on, and the PR that added the feature names a different, dead config key than the one that actually ships.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 · Argo CD v3.6.4 installed from the official non-HA `install.yaml` via `kubectl apply --server-side` (not Helm, not HA) · argocd CLI run from the matching quay.io/argoproj/argocd:v3.6.4 container image, not a host binary
verified: 2026-12-08
duration: 30–45 min
risk: low
---

## Why this topic

[[topics]] lists GitOps and delivery — "Argo CD, Flux, progressive delivery, release strategy" — in scope. [[argocd-helm-ha-install]] is this repository's only Argo CD document, and it explicitly scopes SSO out: *"SSO (OIDC) and Argo CD Image Updater are out of scope — wire those in first and every login failure has two possible causes instead of one."* Its own open follow-up, flagged in [[2026-11-15-weekly]] as the single oldest unresolved item in the whole repository (86+ days at last count), is `- [ ] Wire up OIDC (SSO), then disable the local admin account`. The moment that happens, every user stops being `admin` and starts being whatever role an RBAC policy gives them — which makes "does `sync` also mean `rollback`?" a real question instead of an academic one.

**PR [argoproj/argo-cd#28924](https://github.com/argoproj/argo-cd/pull/28924), "feat: support separate RBAC permission for application rollback,"** merged 2026-08-20 (closes issue #21160) and shipped in **Argo CD v3.6.0, released 2026-11-03** (confirmed via the GitHub Releases API, `published_at: 2026-11-03T22:29:38Z` — the official blog/changelog post was not found, so the release API is the primary source used here for the date). This run used **v3.6.4** (released 2026-12-02), the latest patch at the time of writing.

[[2026-11-20-argocd-3-6-server-side-diff-default]] already covered Argo CD 3.6 in this repository, 18 days before this document — but that document is about how diffs get computed (Server-Side Apply applications picking up Server-Side Diff automatically). This one is about who is allowed to press the rollback button, an unrelated access-control surface in the same release. Nothing in that document touches RBAC, and nothing here touches diff computation.

This topic beat two other candidates found in the same search pass:

- **Flux's new SPIFFE/mTLS controller authentication (v2.10, GA 2026-10-26)** — real and dated, but proving it needs a SPIRE server issuing workload identities, which is a second whole system to stand up before touching the feature itself. Out of scope for 30–45 minutes, and this repository has no Flux document to connect it to yet.
- **Argo CD 3.6's OCI ApplicationSet generator, and the fact that its own docs admit it never verifies cosign/sigstore signatures on the artifacts it pulls** — a genuinely good match for [[2026-08-12-cosign-sbom-signing]], but it needs a local OCI registry wired into kind's containerd config (`hosts.toml` patching) before the generator itself can even be exercised. That's a legitimate next daily-topic pick, not this one — rollback RBAC needed nothing but Argo CD itself and finished inside the time budget with both the pass and the fail case watched.

## 30-minute lab

```bash
kind create cluster --name argocd-rbac-lab
kubectl create namespace argocd
kubectl create namespace demo

# Plain `kubectl apply` fails here — see Traps — use server-side apply.
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/install.yaml \
  --server-side --force-conflicts

kubectl -n argocd wait --for=condition=available --timeout=180s \
  deployment/argocd-server deployment/argocd-repo-server deployment/argocd-applicationset-controller
```

```bash
# admin CLI access, via the server's own image so the CLI version matches exactly
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d > /tmp/argocd-pass.txt
kubectl -n argocd port-forward svc/argocd-server 8080:443 &

mkdir -p /tmp/argocd-config && chmod 777 /tmp/argocd-config
argocd() { docker run --rm --network host -v /tmp/argocd-config:/home/argocd/.config/argocd quay.io/argoproj/argocd:v3.6.4 argocd "$@"; }

argocd login localhost:8080 --username admin --password "$(cat /tmp/argocd-pass.txt)" --insecure
```

### 1. Create an Application and get two sync-history entries

Rollback needs at least two history entries — a fresh app with one sync has nothing to roll back to.

```bash
cat <<'EOF' | kubectl apply -f -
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
    namespace: demo
EOF

argocd app sync guestbook --timeout 120
kubectl -n argocd patch application guestbook --type merge -p '{"spec":{"source":{"targetRevision":"6865767"}}}'
argocd app sync guestbook --timeout 120
argocd app history guestbook
```

Observed:

```
SOURCE  https://github.com/argoproj/argocd-example-apps.git
ID      DATE                           REVISION
0       2026-12-08 07:06:20 +0000 UTC  HEAD (8088f4c)
1       2026-12-08 07:06:36 +0000 UTC  6865767 (6865767)
```

### 2. Create a `dev` account with `sync` and nothing else

```bash
kubectl -n argocd patch configmap argocd-cm --type merge -p '{"data":{"accounts.dev":"login"}}'
argocd account update-password --account dev --current-password "$(cat /tmp/argocd-pass.txt)" --new-password 'DevPass123!'

kubectl -n argocd patch configmap argocd-rbac-cm --type merge -p '{"data":{
  "policy.csv":"p, role:dev, applications, sync, default/*, allow\ng, dev, role:dev\n",
  "policy.default":"role:readonly"
}}'

mkdir -p /tmp/argocd-config-dev && chmod 777 /tmp/argocd-config-dev
argocd-dev() { docker run --rm --network host -v /tmp/argocd-config-dev:/home/argocd/.config/argocd quay.io/argoproj/argocd:v3.6.4 argocd "$@"; }
argocd-dev login localhost:8080 --username dev --password 'DevPass123!' --insecure
```

### 3. Rollback with no rollback permission, and the switch still off

```bash
kubectl -n argocd get cm argocd-cm -o jsonpath='{.data}' | grep -o 'rollback[^,}]*' || echo "no rollback key set — default is disabled"
argocd-dev app rollback guestbook 0
```

Observed: it **succeeds**. `dev` has only `applications, sync, default/*, allow` — no `rollback` grant anywhere — and the rollback completes anyway, because with the feature left at its default, "the rollback action falls back to requiring the `sync` permission," per the official RBAC docs ([argo-cd.readthedocs.io/en/stable/operator-manual/rbac](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/), fetched 2026-12-08 against the v3.6.0 tag content). This is the trap: a cluster that upgrades to 3.6 and does nothing else has not changed its rollback exposure at all — every `sync`-capable user could already roll back, same as every version before 3.6.

### 4. Turn enforcement on and watch the same command get refused

```bash
kubectl -n argocd patch configmap argocd-cm --type merge -p '{"data":{"server.rbac.rollback.enforce.enable":"true"}}'
argocd-dev app rollback guestbook 0
```

Observed — no restart of `argocd-server` was performed, and the change took effect on the next call:

```
{"level":"fatal","msg":"rpc error: code = PermissionDenied desc = permission denied","time":"2026-12-08T07:07:10Z"}
```

Server-side log for the same call:

```
{"msg":"user tried to rollback application which they do not have access to: rpc error: code = PermissionDenied desc = permission denied: applications, rollback, default/guestbook, sub: dev, iat: 2026-12-08T07:06:55Z","security":2,"user":"dev"}
```

`dev` can still `argocd app sync guestbook` right after this — only `rollback` is now gated; `sync` keeps working on the same account with the same policy.

### 5. Grant `rollback` explicitly, confirm it works again

```bash
kubectl -n argocd patch configmap argocd-rbac-cm --type merge -p '{"data":{
  "policy.csv":"p, role:dev, applications, sync, default/*, allow\np, role:dev, applications, rollback, default/*, allow\ng, dev, role:dev\n"
}}'
argocd-dev app rollback guestbook 0
```

Observed: succeeds, `grpc.code":"OK"` in the server log, same as step 3 — **the success case looks identical in the audit trail regardless of which permission actually authorized it.** See Traps.

### Clean up

```bash
kind delete cluster --name argocd-rbac-lab
rm -rf /tmp/argocd-config /tmp/argocd-config-dev /tmp/argocd-pass.txt
```

## Traps

**Plain `kubectl apply -f install.yaml` fails on Argo CD's own CRDs.** This run hit it directly: `The CustomResourceDefinition "applicationsets.argoproj.io" is invalid: metadata.annotations: Too long: may not be more than 262144 bytes` — `kubectl apply`'s client-side three-way merge stores the entire previous manifest in a `last-applied-configuration` annotation, and Argo CD's CRDs are big enough to blow past etcd's annotation size limit. `--server-side --force-conflicts` (used throughout this lab) skips that annotation entirely. `argocd-helm-ha-install` doesn't hit this because it installs via the Helm chart, not raw `kubectl apply` of the upstream manifest — anyone who switches that document's install method to raw manifests for any reason will hit this on first try.

**The PR that added this feature names a config key that does not exist in what shipped.** PR #28924's own description says the flag is `policy.enableSeparateRollbackPermission: 'true'` set in `argocd-rbac-cm`. The actual shipped mechanism — confirmed by testing it directly in steps 3–4 above, not just by reading docs — is `server.rbac.rollback.enforce.enable: 'true'` set in `argocd-cm`, a different key in a different ConfigMap. Setting the PR's key does nothing; `argocd-rbac-cm`'s `policy.csv` has no way to express a "require this feature" flag at all, only `p`/`g` grant lines. Anyone wiring this up from the GitHub PR description alone, instead of the versioned RBAC docs, configures a no-op.

**The enforcement toggle took effect without restarting `argocd-server`.** `argocd-cm` changes are picked up by the server's own ConfigMap informer; no rollout restart was issued between steps 3 and 4 above, and the very next `rollback` call already saw the new behavior. Worth stating because plenty of other `argocd-cm` keys (resource customizations, some controller-level settings) do need a restart — this one specifically does not, and assuming otherwise would mean waiting on a restart that was never needed.

**The audit log line is the same shape whether `rollback` was actually checked or `sync` was used as a fallback.** `"user initiated rollback to 0"` / `grpc.code":"OK"` appears in step 3 (no rollback grant, enforcement off) and step 5 (explicit rollback grant, enforcement on) with no field distinguishing which permission path was taken. A check built around "did the rollback event log show success" would pass in both the secure and the insecure configuration — only the `PermissionDenied` line in step 4, captured by actually flipping the switch and trying the denied case, proves enforcement does anything at all.

## If we applied this here

[[argocd-helm-ha-install]] pinned **argo-cd chart 7.x** on 2026-08-07 — before PR #28924 even merged (2026-08-20) and well before v3.6.0 shipped (2026-11-03). That cluster does not have this action at all yet; the chart would need bumping past whatever `argo-cd` chart version first vendors app version 3.6 before `server.rbac.rollback.enforce.enable` means anything there. Until then, `argocd-helm-ha-install`'s open follow-up — wire up OIDC, then disable the local `admin` account — would land every SSO user on whatever role Argo CD's RBAC maps them to, and `sync` would quietly carry `rollback` along with it by default, the same gap demonstrated in step 3 here. Deciding the rollback policy belongs in the same pass as the OIDC follow-up, not as an afterthought once SSO already shipped.

## Follow-ups

- [ ] When [[argocd-helm-ha-install]]'s chart is bumped to an app version ≥3.6, set `server.rbac.rollback.enforce.enable: 'true'` and add an explicit `rollback` grant line for whichever role ends up doing releases 📅 2026-12-22

## Related

[[topics]] — why this topic was selected.
[[argocd-helm-ha-install]] — the only Argo CD document here; the chart it pins predates this feature entirely.
[[2026-11-20-argocd-3-6-server-side-diff-default]] — same release, the other half of what 3.6 changed, unrelated surface.
[[2026-08-12-cosign-sbom-signing]] — the dropped OCI-generator-signature candidate from this same search pass, left for a future run.
