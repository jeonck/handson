---
title: Topic of the day — KYAML, kubectl's flow-style YAML subset, goes stable in Kubernetes 1.37
date: 2026-12-11
domain: daily
tags: [daily, container-orchestration]
stack: [kubernetes, kubectl, kind]
summary: kubectl's "-o kyaml" output format — flow-style, every string double-quoted, numbers left bare — graduated to stable in Kubernetes 1.37 with the KUBECTL_KYAML gate removed, and a kuberc default silently replaces the normal table view for every bare "kubectl get", not just the ones that already asked for YAML.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (kubectl client v1.37.3, server v1.37.0) · tested on Docker 29.4.2
verified: 2026-12-11
duration: 25–35 min
risk: low
---

## Why this topic

[[topics]] lists Container orchestration — "Kubernetes core, workload APIs, scheduling, upgrades" — in scope. A `grep -ri kyaml` across the whole repository (every folder, not just the daily log) returned nothing before this document, despite roughly fifty `01-install/` and `02-runbook/` documents that each embed real YAML manifests in fenced code blocks — this repository has never looked at an alternative kubectl can already print.

KYAML is [KEP-5295](https://www.kubernetes.dev/resources/keps/5295/), owned by SIG CLI. Its graduation history, confirmed on the KEP tracking page (fetched 2026-12-11):

| Kubernetes version | Stage |
|---|---|
| 1.34 | Alpha, gated behind `KUBECTL_KYAML=true` |
| 1.35 | Beta, enabled by default (still needed `-o kyaml` on the command line) |
| 1.37 | **Stable** — the `KUBECTL_KYAML` gate is removed; the format is simply always available |

Kubernetes v1.37 ("Garhwal") shipped 2026-08-26 ([release blog](https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/)). The dedicated walkthrough, [How to Pretty-Print Your Kubernetes YAML as KYAML and Why You'd Want To](https://kubernetes.io/blog/2026/08/11/how-to-pretty-print-kubernetes-yaml-as-kyaml/) (Kashish Verma, published 2026-08-11 — two weeks before GA, so it documents the beta-stage flag behavior, not the stable one), explains the motivation: KYAML is a strict, flow-style subset of YAML — "everything valid in KYAML is valid YAML" — that removes whitespace-sensitive structure and silent type coercion (the "Norway Bug," where a bare `NO` parses as boolean `false`) by always quoting strings and always using `{}`/`[]` instead of indentation.

This is purely a client-side `kubectl` printer feature — the [KYAML reference page](https://kubernetes.io/docs/reference/encodings/kyaml/) and the KEP both state the API server never sees or stores it. Nothing it touches conflicts with this repository's own YAML conventions in `CLAUDE.md`; it's a different way to *read* a manifest, not a new way to *write* one here.

## 30-minute lab

```bash
kind create cluster --name kyaml-lab --image kindest/node:v1.37.0
kubectl wait --for=condition=Ready node --all --timeout=90s
```

### 1. Deploy something with both string and numeric fields

```bash
cat > deploy.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo
  labels:
    app: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
EOF
kubectl apply -f deploy.yaml
kubectl rollout status deployment/demo --timeout=90s
```

### 2. Read it back as KYAML

```bash
kubectl get deployment demo -o kyaml | head -20
```

Observed:

```
---
{
  apiVersion: "apps/v1",
  kind: "Deployment",
  metadata: {
    ...
  },
  spec: {
    progressDeadlineSeconds: 600,
    replicas: 2,
    ...
```

Every string value (`"apps/v1"`, `"Deployment"`, `"25%"` for `maxSurge`) is double-quoted. `replicas: 2`, `generation: 1`, and `progressDeadlineSeconds: 600` are left bare — KYAML quotes strings, not numbers, confirming "always double-quoted" means string-typed fields specifically, not every scalar.

### 3. Confirm it round-trips through a plain YAML parser and back into the cluster

```bash
kubectl get deployment demo -o kyaml > out.kyaml
python3 -c "
import yaml
d = yaml.safe_load(open('out.kyaml'))
print(d['kind'], d['spec']['replicas'], type(d['spec']['replicas']))
"
kubectl apply -f out.kyaml
```

Observed: `Deployment 2 <class 'int'>` — PyYAML parses it with no special handling, and `replicas` comes back as a real `int`, not a string. `kubectl apply -f out.kyaml` printed `deployment.apps/demo configured`, exit `0` — the format round-trips as input, not just output.

### 4. Write a manifest by hand directly in KYAML and apply it — no conversion step

```bash
cat > handwritten.kyaml <<'EOF'
---
{
  apiVersion: "v1",
  kind: "Pod",
  metadata: {
    name: "kyaml-written",
    labels: {
      app: "demo"
    }
  },
  spec: {
    containers: [{
      name: "nginx",
      image: "nginx:1.27-alpine"
    }]
  }
}
EOF
kubectl apply -f handwritten.kyaml
```

Observed: `pod/kyaml-written created`, exit `0`, and `kubectl get pod kyaml-written` showed it reach `Running` normally. KYAML is accepted as kubectl's manifest input today, with no conversion tool in the loop — it's valid YAML, so nothing about `kubectl apply` needed to change.

### Verify

```bash
kubectl get deployment demo -o kyml 2>&1       # deliberate typo, see Fail below
```

**Pass, observed:** steps 2–4 above — `-o kyaml` output, re-applied successfully, and a hand-written KYAML manifest created a real Pod.

**Fail, observed:**

- Typo in the format name (`-o kyml`): `error: unable to match a printer suitable for the output format "kyml", allowed formats are: ... kyaml ... yaml` — exit `1`. A clean, specific error; `kyaml` is listed among the valid choices so it's easy to spot the typo once you see this.
- `kubectl diff -f deploy.yaml -o kyaml`: `error: unknown shorthand flag: 'o' in -o` — `kubectl diff` doesn't accept `--output` at all, regardless of format. It always prints its own diff view.
- `kubectl version -o kyaml`: `error: --output must be 'yaml' or 'json'` — `kubectl version` has its own hand-written output check that never learned about `kyaml`. Not every `kubectl` subcommand that takes `-o` routes through the same printer registry `get`/`create`/`apply` share — a check that only ever tried `kubectl get -o kyaml` would never catch this.

### 5. The `KUBECTL_KYAML` gate from the beta era no longer gates anything

```bash
KUBECTL_KYAML=false kubectl create -f deploy.yaml --dry-run=client --validate=false -o kyaml | head -3
```

Observed: still produces KYAML output — flow-style, `apiVersion: "apps/v1"` and all. On 1.35/1.36 (beta), the walkthrough above says this variable, set to `false`, would have turned the feature off; on this 1.37 server/client it's stable and the gate has been deleted from the binary, so the variable is now inert. A runbook or CI step written during the beta window to explicitly disable KYAML this way does nothing on 1.37+ and nobody is told.

### 6. `kuberc` can make KYAML the default for every bare `kubectl get` — not just the ones already asking for YAML

```bash
kubectl get deployment demo        # before: normal table
kubectl kuberc set --section defaults --command get --option output=kyaml
cat ~/.kube/kuberc
kubectl get deployment demo        # after: no -o flag typed, see what changes
```

Observed, before:

```
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
demo   2/2     2            2           12s
```

Observed, after setting the `kuberc` default, same command, same flags:

```
---
{
  apiVersion: "apps/v1",
  kind: "Deployment",
  ...
```

Setting `output=kyaml` as a `kuberc` default for the `get` command replaces the normal table view, not merely the behavior of an already-explicit `-o yaml`/`-o json`. Anyone who sets this expecting "YAML instead of YAML" gets "YAML instead of the table they read all day" on every subsequent bare `kubectl get`, until the `~/.kube/kuberc` file is edited or removed again.

### Clean up

```bash
rm -f ~/.kube/kuberc
kubectl delete -f handwritten.kyaml
kubectl delete -f deploy.yaml
kind delete cluster --name kyaml-lab
rm -f deploy.yaml out.kyaml handwritten.kyaml
```

Ran clean in this session — `docker ps -a` empty afterward, and `kubectl get deployment demo` back to the normal table the moment `~/.kube/kuberc` was removed.

## Traps

**The `KUBECTL_KYAML` environment variable only ever did anything during alpha/beta (1.34–1.36).** At GA in 1.37 the gate is removed from the binary entirely, so the variable — set to either `true` or `false` — is silently ignored. See step 5. Anything written against the beta-era blog post needs re-checking on a 1.37+ client.

**`-o kyaml` is not universally accepted wherever `-o` is.** `kubectl diff` rejects the flag outright; `kubectl version` accepts `-o` but has its own allow-list that doesn't include `kyaml`. The feature lives in the `k8s.io/cli-runtime` printers package that `get`/`create`/`apply`/`describe`-adjacent commands share — commands with their own bespoke output logic don't automatically pick it up.

**A `kuberc` default for `get`'s `output` option is not scoped to "only when I would have typed `-o` anyway."** It overrides the table view for every bare `kubectl get`, confirmed in step 6. This is a per-command default, not a fallback that only kicks in for YAML-ish requests.

**This is exclusively a client-side formatter.** The KYAML reference page and KEP-5295 both state the API server, etcd, and admission never see KYAML — they always store and validate ordinary YAML/JSON after kubectl decodes whatever was typed. There is nothing here that changes what a cluster accepts; only what a human reading `kubectl get ... -o kyaml` sees.

## If we applied this here

None of this repository's documents need to change — `CLAUDE.md` already requires plain indented YAML in fenced ` ```yaml ` blocks with the filename in the fence, and that convention is about what a reader pastes into a file, not about what `kubectl get` happens to print on a terminal. KYAML is a candidate for commands and output shown as *terminal output* in a future document (e.g. "here's what `kubectl get -o kyaml` actually prints"), the way [[2026-12-02-kubectl-debug-default-profile]] already shows raw `kubectl` output verbatim — but it is not a replacement for the manifest blocks in [[argocd-helm-ha-install]], [[onprem-3node-kubeadm-ubuntu]], or any other install doc, since those are files a reader copies and runs, not `kubectl get` output.

The one place this would actually bite: if any runbook here ever scripted `KUBECTL_KYAML=false` to suppress the format during the 1.35/1.36 beta window (none currently does — confirmed by the same repo-wide grep above), that script would need updating, because the variable stops doing anything on a 1.37+ client per step 5.

## Follow-ups

- [ ] Confirm whether `kubectl kuberc set` writes to `~/.kube/kuberc` or a path derived from `--kubeconfig`/`KUBECONFIG` on a real multi-context host, since this lab only ran with the default kubeconfig 📅 2026-12-18

## Related

[[topics]] — why this topic was selected.
[[2026-12-02-kubectl-debug-default-profile]] — same "a kubectl default quietly changed between minor versions" shape, same Kubernetes 1.3x release cadence.
[[argocd-helm-ha-install]] — one of the largest YAML-manifest documents in this repository, cited above as what KYAML does not replace.
