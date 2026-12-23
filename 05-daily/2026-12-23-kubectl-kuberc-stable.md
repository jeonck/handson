---
title: Topic of the day — kubectl's kuberc preferences file goes stable in Kubernetes 1.38, and the old field names fail silently
date: 2026-12-23
domain: daily
tags: [daily, container-orchestration]
stack: [kubernetes, kubectl, kind]
summary: kuberc (kubectl's own alias/default-flag file) graduated alpha → beta → stable in Kubernetes 1.38 with a new kubectl.config.k8s.io/v1 schema. Built an alias and a default-flag override with the stable schema, then watched a file still using the old field names get silently stripped down to one stderr line while the command "succeeds" with no override applied — and watched one invalid alias name take down every kubectl command, not just itself.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (server v1.37.0) · kubectl client v1.38.0 run from the official registry.k8s.io/kubectl:v1.38.0 container image, not a host binary — this sandbox has no v1.38 kubectl on the host yet, see Traps. kuberc is a pure kubectl client-side feature, so the v1.37.0 server is not a gap in anything demonstrated here.
verified: 2026-12-23
duration: 30 min
risk: low
---

## Why this topic

[[topics]] lists Container orchestration — "Kubernetes core, workload APIs, scheduling, upgrades" — in scope, and this area has been the busiest pick this month ([[2026-12-02-kubectl-debug-default-profile]], [[2026-12-05-node-log-query-stable]], [[2026-12-06-metrics-api-v1-ga-metrics-server-gap]], [[2026-12-09-kubelet-crashloopbackoff-max-delay]], [[2026-12-10-kube-proxy-nftables-default-warning]], [[2026-12-11-kubectl-kyaml-ga]], [[2026-12-15-hpa-scale-to-zero-beta]], [[2026-12-16-psi-metrics-vs-cpu-utilization]]). None of those touched the release that actually shipped this week, so this is a genuinely new trigger rather than a repeat.

**Kubernetes v1.38 "Lotus of the Heart" shipped 2026-12-16** ([release announcement](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)). Among its graduations, kuberc — kubectl's own user-preferences file — reached **Stable**, after Alpha in v1.33 and Beta in v1.34, per the release post and [KEP-3104](https://www.k8s.dev/resources/keps/3104). The stable release introduces a new `kubectl.config.k8s.io/v1` API version and a `kubectl kuberc set` / `kubectl kuberc view` CLI, confirmed in the [official kuberc task page](https://kubernetes.io/docs/tasks/extend-kubectl/configure-kuberc/) (fetched 2026-12-23). kubectl still reads the old `v1alpha1` and `v1beta1` files, which the release post calls deprecated but does not say will stop working.

Candidates dropped from the same v1.38 release, in the order they were ruled out:

- **Seccomp profiles from OCI registries** (Alpha) — needs an OCI registry actually serving seccomp profiles and container-runtime wiring to pull them; more setup than a 30-minute lab and nothing in this repository to connect it to yet.
- **Atomic write volume user fields** (Beta) — needs a real multi-writer volume race to show anything; hard to make the failure deterministic in kind inside 30 minutes.
- **Workload-Aware Scheduling Core** (Beta) — a scheduler-internals feature; demonstrating a scheduling difference needs several nodes and real resource pressure, not a quick pass/fail.
- **kuberc going Stable** — picked. It is a pure kubectl client feature (no cluster dependency at all for the parts that matter), it is directly comparable to something already in this repository — [[cka-exam-first-three-minutes]] sets up a *shell* `alias k=kubectl` plus bash completion instead of kubectl's own alias mechanism — and "stable" is a falsifiable claim: the old schema's field names should now do something observable when used under the new `apiVersion`.

## 30-minute lab

```bash
# 1. pull the v1.38 kubectl image and stand up a disposable cluster
#    (kuberc is client-side only — the kind default node image, v1.37.0, is fine)
docker pull registry.k8s.io/kubectl:v1.38.0
kind create cluster --name kuberc-lab
mkdir -p /tmp/kuberc-lab
kind get kubeconfig --name kuberc-lab > /tmp/kuberc-lab/kubeconfig

alias kc='docker run --rm -i --network host -v /tmp/kuberc-lab:/work -e KUBECONFIG=/work/kubeconfig registry.k8s.io/kubectl:v1.38.0'
```

```bash
# 2. build a stable-schema (v1) kuberc file with the new subcommand, at the default path
docker run --rm -i --network host -v /tmp/kuberc-lab:/work \
  -e KUBECONFIG=/work/kubeconfig -e HOME=/work \
  registry.k8s.io/kubectl:v1.38.0 \
  kuberc set --section aliases --name getn --command get --prependarg nodes --option output=wide

cat /tmp/kuberc-lab/.kube/kuberc
```

Writes:

```yaml
aliases:
- command: get
  name: getn
  options:
  - default: wide
    name: output
  prependArgs:
  - nodes
apiVersion: kubectl.config.k8s.io/v1
defaults: null
kind: Preference
```

```bash
# 3. the alias runs 'get nodes -o wide'; the plain command does not
docker run --rm -i --network host -v /tmp/kuberc-lab:/work -e KUBECONFIG=/work/kubeconfig -e HOME=/work registry.k8s.io/kubectl:v1.38.0 getn
docker run --rm -i --network host -v /tmp/kuberc-lab:/work -e KUBECONFIG=/work/kubeconfig -e HOME=/work registry.k8s.io/kubectl:v1.38.0 get nodes
```

```bash
# 4. the old (pre-stable) schema: apiVersion v1alpha1, fields 'overrides' and 'flags'
cat > /tmp/kuberc-lab/v1alpha1.yaml <<'EOF'
apiVersion: kubectl.config.k8s.io/v1alpha1
kind: Preference
overrides:
- command: get
  flags:
  - name: output
    default: wide
EOF
docker run --rm -i --network host -v /tmp/kuberc-lab:/work -e KUBECONFIG=/work/kubeconfig -e KUBERC=/work/v1alpha1.yaml registry.k8s.io/kubectl:v1.38.0 get nodes
```

```bash
# 5. the trap: same content, apiVersion bumped to v1, field names left unchanged
sed 's/v1alpha1/v1/' /tmp/kuberc-lab/v1alpha1.yaml > /tmp/kuberc-lab/v1-wrong-fields.yaml
docker run --rm -i --network host -v /tmp/kuberc-lab:/work -e KUBECONFIG=/work/kubeconfig -e KUBERC=/work/v1-wrong-fields.yaml registry.k8s.io/kubectl:v1.38.0 get nodes
```

```bash
# 6. the correct v1 schema: 'defaults' and 'options'
cat > /tmp/kuberc-lab/v1-correct.yaml <<'EOF'
apiVersion: kubectl.config.k8s.io/v1
kind: Preference
defaults:
- command: get
  options:
  - name: output
    default: wide
EOF
docker run --rm -i --network host -v /tmp/kuberc-lab:/work -e KUBECONFIG=/work/kubeconfig -e KUBERC=/work/v1-correct.yaml registry.k8s.io/kubectl:v1.38.0 get nodes
```

```bash
# 7. break it on purpose: an alias name with a digit in it
cat > /tmp/kuberc-lab/bad-alias.yaml <<'EOF'
apiVersion: kubectl.config.k8s.io/v1
kind: Preference
aliases:
- name: getn1
  command: get
  prependArgs: [nodes]
EOF
docker run --rm -i --network host -v /tmp/kuberc-lab:/work -e KUBECONFIG=/work/kubeconfig -e KUBERC=/work/bad-alias.yaml registry.k8s.io/kubectl:v1.38.0 get nodes; echo "exit: $?"
```

### Verify

Step 3, alias vs. plain command — watched:

```
$ getn
NAME                       STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE  ...
kuberc-lab-control-plane   Ready    control-plane   29s   v1.37.0   172.18.0.2    <none>        Debian ...

$ get nodes
NAME                       STATUS   ROLES           AGE   VERSION
kuberc-lab-control-plane   Ready    control-plane   29s   v1.37.0
```

Expected: `getn` carries the extra columns (`-o wide`); plain `get nodes` does not. Both observed as above.

Step 5, the trap — watched:

```
kuberc: ignoring strict decoding error in /work/v1-wrong-fields.yaml: strict decoding error: unknown field "overrides"
NAME                       STATUS   ROLES           AGE   VERSION
kuberc-lab-control-plane   Ready    control-plane   72s   v1.37.0
```

Expected: a warning line naming the unknown field, then `get nodes` output **without** the `-o wide` columns — the override from step 4's identical-looking file is gone, and nothing but that one stderr line says so. This is the output that looks like it worked but did not; see Traps.

Step 7, the hard-failure contrast — watched:

```
error occurred while applying preferences invalid alias name, can only include alphabetical characters
exit: 1
```

Expected: nonzero exit and **no node list at all**, even though this command never invoked the broken alias — a single malformed alias in the file blocks every kubectl invocation while that `KUBERC` is set.

### Clean up

```bash
kind delete cluster --name kuberc-lab
rm -rf /tmp/kuberc-lab
```

## Traps

**A schema-version mismatch warns once on stderr and then silently drops your override, while the command still exits 0.** Step 5's file is byte-for-byte step 4's file with `v1alpha1` swapped for `v1`. kubectl does not reject it — it logs `strict decoding error: unknown field "overrides"`, discards that section, and runs the command anyway with no override. If that warning scrolls off a terminal, or a script only checks the exit code, the operator never learns their preferences stopped applying; `get nodes` "succeeds" either way, just with fewer columns.

**One invalid alias takes down every kubectl command, not just the alias.** Step 7's `getn1` is never invoked — the command run is plain `get nodes` — and it still fails, because kubectl validates the whole kuberc file (all aliases, not just the one in use) before running anything. A single typo in an alias you never call blocks every other command for as long as `KUBERC` points at that file. This is the opposite failure mode from the one above: an unrecognized field degrades quietly, an invalid value on a recognized field blocks everything.

**The documented deprecation of v1alpha1/v1beta1 produces no warning in practice.** Step 4 ran the old schema with no stderr output at all — not even a hint that the file uses a deprecated API version. The [release post](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/) says those versions "are deprecated," which reads as something kubectl would tell you; in this build it does not, for a well-formed old-schema file.

**`kubectl kuberc set` only auto-creates the file at the default path, `$HOME/.kube/kuberc`.** Pointing `KUBERC` at a path that does not exist yet and running `kuberc set` or `kuberc view` against it fails with `open ...: no such file or directory` rather than creating it. Step 2 above works because it uses the default `$HOME/.kube/kuberc` location (`HOME=/work`); a custom `KUBERC` path needs the file created (even as an empty `Preference` stub) before `set` will touch it.

## If we applied this here

[[cka-exam-first-three-minutes]] sets up `alias k=kubectl` plus `complete -F __start_kubectl k` for the exam terminal — exactly the kind of shortcut kuberc's `aliases` section replaces, with the advantage that it travels with the kubectl binary instead of the shell. It would not help in that document as written, though: CNCF exam environments pin a specific, usually older, kubectl version, and nothing here confirms that version accepts `kubectl.config.k8s.io/v1` files yet. Swapping the shell alias for a kuberc file in that runbook before checking the exam's actual kubectl version would trade a mechanism that is known to work for one that might silently no-op — exactly the step-5 trap above, in an exam room.

More generally, this repository's declared [[topics|baseline environment]] pins kubectl 1.31. Every kubectl-based document here currently predates stable kuberc and would need either a kubectl 1.38+ binary or the container-image approach used in this lab before the stable schema (as opposed to the alpha one, which has been usable since kubectl 1.33) is available to write into any of them.

## Follow-ups

- [ ] Check whether the CKA exam environment's provided kubectl version accepts `kubectl.config.k8s.io/v1` kuberc files before proposing it as a replacement for the shell alias in [[cka-exam-first-three-minutes]] 📅 2026-12-30

## Related

[[topics]] — why this topic was selected.
[[cka-exam-first-three-minutes]] — the existing alias/completion setup this feature could eventually replace.
