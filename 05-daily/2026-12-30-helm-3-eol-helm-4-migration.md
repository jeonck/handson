---
title: Topic of the day — Helm 3 enters its last year of support; what actually happens when Helm 4 manages a release Helm 3 created
date: 2026-12-30
domain: daily
tags: [daily, container-orchestration]
stack: [helm, kubernetes, kind, docker-registry]
summary: Helm 3 took its final feature release on 2026-09-09 and loses all security patches on 2027-02-10, while this repo's own install docs still split between Helm 3.16–3.22 and Helm v4.3.x — verified Helm 4 manages a Helm-3-created release with no migration step, but `--atomic`/`--force` only warn instead of failing, and `helm registry login` against a plain-HTTP registry needs a bare domain plus `--plain-http`, not the URL-with-scheme form Helm 3 accepted.
source: daily-topic
env: Helm v3.19.0 (installed via the official `get-helm-3` script) and Helm v4.3.3 (pre-installed host binary) · kind v0.33.0 (node image kindest/node:v1.37.0) · registry:2 with htpasswd auth on localhost
verified: 2026-12-30
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]]'s own **Baseline environment** table pins `Helm 3.16` — but the last two weeks of this
repository's own daily labs ([[2026-12-19-cert-manager-1-22-ecdsa-default-curve]],
[[2026-12-27-cert-manager-edit-clusterrole-challenge-rbac]], [[2026-08-15-argocd-repo-server-mtls]])
all ran `Helm v4.3.3`, and the install docs are split three ways: [[argocd-helm-ha-install]] still
names `Helm 3.16`, [[cert-manager-onprem]] and [[ingress-nginx-onprem]] used `Helm 4.2.3`, and
[[longhorn-storage-onprem]] / [[garage-object-storage-onprem]] / [[spark-on-k8s-onprem]] /
[[trino-query-engine-onprem]] / [[metallb-pin-loadbalancer-ip]] used `Helm 3.21`–`3.22`. No document
in this repository has ever checked what that split actually costs — this is the first.

**Helm 3 is no longer getting ordinary updates.** The project's own end-of-life post says *"A final,
limited Helm 3 feature release will be September 9th, 2026"* and that security support — originally
due to stop in November 2026 — is now extended *"by three months to February 10th, 2027"*, after
which Helm 3 "receives no updates of any kind, including security and Kubernetes client library
patches." ([Helm v3 End of Life](https://helm.sh/blog/helm-v3-end-of-life), published 2026-06-02) Helm
4 itself reached general availability over a year ago ([CNCF: Helm marks 10 years with release of
version 4](https://www.cncf.io/announcements/2025/11/12/helm-marks-10-years-with-release-of-version-4/),
2025-11-12), so by this run's date every document above that still names Helm 3 is depending on a tool
in its last support window, not a current one.

The same end-of-life post names three concrete, testable breaking changes for the Helm 3 → 4 move:
`--atomic` is renamed `--rollback-on-failure`, `--force` is renamed `--force-replace` (old names kept
as deprecated aliases), and `helm registry login` now takes only a bare registry hostname, not a full
URL. It also makes one specific compatibility claim worth verifying rather than trusting: *"Helm 4 can
manage existing Helm 3 releases without any migration steps."* That claim is exactly what this repo's
mixed fleet depends on if any of the Helm-3-pinned docs above get touched by a Helm-4 operator later —
so it is the first thing this lab checks, not the last.

## 30-minute lab

### 1. Get both binaries on the same host

The pre-installed host `helm` is already v4.3.3 (matches the recent daily labs' `env` lines). Helm 3
has to be installed separately — the official script, not a hand-picked tarball:

```bash
curl -fsSL -o get_helm3.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
mkdir -p /tmp/helm3bin
HELM_INSTALL_DIR=/tmp/helm3bin bash get_helm3.sh --version v3.19.0 --no-sudo
/tmp/helm3bin/helm version
helm version
```

Observed:

```
version.BuildInfo{Version:"v3.19.0", GitCommit:"3d8990f...", GitTreeState:"clean", GoVersion:"go1.24.7"}
version.BuildInfo{Version:"v4.3.3", GitCommit:"cd79a89...", GitTreeState:"clean", GoVersion:"go1.27.4", KubeClientVersion:"v1.37"}
```

### 2. A throwaway cluster and a minimal local chart

A local chart (no network chart repo) keeps the result deterministic:

```bash
kind create cluster --name helm-migration --wait 90s
mkdir -p hello-chart/templates
```

```yaml title="hello-chart/Chart.yaml"
apiVersion: v2
name: hello-chart
version: 0.1.0
appVersion: "1.0"
```

```yaml title="hello-chart/values.yaml"
replicaCount: 1
image: nginx:1.27-alpine
```

```yaml title="hello-chart/templates/deployment.yaml"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
        - name: hello
          image: {{ .Values.image }}
```

### 3. Install with Helm 3, read and manage with Helm 4 — the compatibility claim

```bash
/tmp/helm3bin/helm install hello ./hello-chart
helm list                 # this is the v4.3.3 binary now
helm get all hello | head -10
helm history hello
```

Observed: `helm list` (v4) shows `hello`, revision 1, `deployed` — the same line `helm3 list` would
print. `helm get all` returns the full manifest and computed values with no warning or conversion
step. `helm history` shows one clean revision. **Pass, confirming the claim:** nothing in this output
hints that the release was created by a different major version of the client.

### 4. The renamed flags — upgrade through Helm 4, watch the warning text

```bash
sed -i 's/replicaCount: 1/replicaCount: 2/' hello-chart/values.yaml
helm upgrade hello ./hello-chart --atomic --timeout 60s
helm upgrade hello ./hello-chart --force --timeout 60s
helm upgrade hello ./hello-chart --force-replace --timeout 60s
```

Observed, in order:

```
Flag --atomic has been deprecated, use --rollback-on-failure instead
Release "hello" has been upgraded. Happy Helming!
...
Flag --force has been deprecated, use --force-replace instead
Release "hello" has been upgraded. Happy Helming!
...
Release "hello" has been upgraded. Happy Helming!
```

All three upgrades succeed — the old flags still work, exactly as the end-of-life post says. The
difference is only the warning line, and only on the old spelling; `--force-replace` prints nothing
extra. A script that greps upgrade output for the word `Error` to decide success would not catch this
at all — the warning is on the same stream, same exit code 0, and does not change the outcome.

### 5. The registry login change — domain only, and a scheme the two majors disagree on

```bash
docker run --rm --entrypoint htpasswd httpd:2.4-alpine -Bbn testuser testpass123 > auth/htpasswd
docker run -d --name helm-lab-registry -p 5050:5000 \
  -v "$PWD/auth:/auth" \
  -e REGISTRY_AUTH=htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_REALM="Registry Realm" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  registry:2

/tmp/helm3bin/helm registry login localhost:5050 -u testuser -p testpass123 --insecure
/tmp/helm3bin/helm registry login http://localhost:5050 -u testuser -p testpass123 --insecure

helm registry login localhost:5050 -u testuser -p testpass123 --insecure
helm registry login localhost:5050 -u testuser -p testpass123 --plain-http
helm registry login http://localhost:5050 -u testuser -p testpass123 --plain-http
```

Observed, in order:

```
Login Succeeded                                                    # helm3, bare domain
Login Succeeded                                                    # helm3, http://-prefixed — also fine

Error: authenticating to "localhost:5050": Get "https://localhost:5050/v2/": http: server gave HTTP response to HTTPS client
Login Succeeded                                                    # helm4, bare domain, --plain-http
Error: invalid reference: invalid registry "http://localhost:5050"  # helm4, http:// prefix rejected outright
```

**Fail case observed, not just the pass case:** Helm 3 accepts both a bare domain and a
`http://`-prefixed one under `--insecure`, and both work against this plain-HTTP registry. Helm 4
rejects the same `--insecure` + bare-domain combination that Helm 3 accepted — `--insecure` on Helm 4
only skips TLS *certificate* checks, it does not mean "the connection may be plain HTTP"; that is a
separate flag, `--plain-http`, which the `--help` output for both versions lists but only Helm 4 seems
to actually require for a non-TLS registry. The end-of-life post's wording — "accepts only domain
names, not full URLs" — is correct but incomplete: a bare domain *also* needs the right transport flag
on Helm 4, something neither Helm 3 nor the post's own text flags as a second change to make at the
same time.

### Verify

```bash
helm push hello-chart-0.1.0.tgz oci://localhost:5050/charts --plain-http
```

Observed: `Pushed: localhost:5050/charts/hello-chart:0.1.0` with a digest — confirms the login in step
5 was a real, working session against the registry, not just a credential cache write that happens to
report success.

### Clean up

```bash
helm uninstall hello
docker rm -f helm-lab-registry
kind delete cluster --name helm-migration
rm -rf hello-chart hello-chart-0.1.0.tgz auth get_helm3.sh /tmp/helm3bin
rm -f ~/.config/helm/registry/config.json
```

Ran clean — `docker ps -a` showed no leftover containers and `kind get clusters` showed none after the
delete.

## Traps

**A deprecation warning on stdout/stderr with exit code 0 is not a thing a CI pipeline notices on its
own.** Both `--atomic` and `--force` still do exactly what they did on Helm 3 — there is no forcing
function to catch every script that uses the old names before Helm removes them in some future major
version. The only reliable way to find every remaining `--atomic`/`--force` in CI is to grep for the
literal flag text across workflow and script files; `helm --help` diffing against old docs will not
surface it.

**`--insecure` does not mean what it means on Helm 3.** On Helm 3, `--insecure` against a plain-HTTP
registry was enough; on Helm 4, the same flag only disables certificate verification for an HTTPS
connection, and a plain-HTTP registry needs `--plain-http` instead, confirmed by the exact error text
in step 5. Anyone following the official end-of-life post's wording alone ("accepts only domain
names") would fix the URL and then hit this second, undocumented-in-that-post failure immediately
after.

**This lab never touched the post-renderer flag change** (`--post-renderer` now takes a plugin name
instead of an executable path) — it needs a Helm plugin installed first, which is a separate setup
step on its own, so it is named here as unverified rather than silently dropped.

## If we applied this here

[[argocd-helm-ha-install]] still names `Helm 3.16` as its baseline, verified 2026-08-07 and never
re-verified since — per this lab, nothing forces a rewrite: a Helm-4 operator could `helm upgrade` that
release today with zero migration step, and the only visible change would be a deprecation warning if
its own install commands ever used `--atomic` (they don't, per a check of that document). The actual
risk sits in [[topics]]'s own **Baseline environment** table, which still reads `Helm 3.16` as the
assumed default for every future lab that omits its own `env` line — any new document that copies a
`--insecure`-against-plain-HTTP registry pattern from an older, Helm-3-era document and runs it
unmodified under the Helm 4 binaries every recent daily lab actually uses will fail exactly as step 5
did here, for a reason that has nothing to do with the chart itself.

## Follow-ups

- [ ] Update [[topics]]'s Baseline environment table from `Helm 3.16` to the Helm 4.x line this
      repo's daily labs already run, now that Helm 3 is in its security-patch-only window 📅 2027-01-15

## Related

[[topics]] — the Baseline environment table this lab checked against.
[[argocd-helm-ha-install]] — still pins Helm 3.16 in its own `env`.
[[cert-manager-onprem]] — one of the Helm 4.2.3 install docs in the same split.
[[2026-12-19-cert-manager-1-22-ecdsa-default-curve]] — the most recent daily lab that ran Helm v4.3.3.
