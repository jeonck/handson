---
title: etcd snapshot backup and restore — static pod and systemd-service clusters
date: 2027-01-02
domain: runbook
tags: [on-prem, etcd, disaster-recovery, backup]
stack: [kubernetes, etcd, kubeadm, containerd, kubectl]
summary: A snapshot that reports success proves nothing about whether it restores, and the two clusters this repository builds run etcd two different ways — a kubeadm static pod and kubespray's systemd service — so the same restore command is wrong on one of them. The static-pod path below is fully verified on a kind cluster; the systemd-service restore has never been run to completion anywhere in this repository and is marked as such rather than presented as proven.
source: standardize
env:
verified:
duration: 20–30 min
risk: medium
---

> ⚠️ This runbook was synthesized from [[cka-practice-cluster-and-checks-that-lie]] (section 2 —
> snapshot, restore, and both verification layers, run and verified on a kind cluster with static-pod
> etcd) and [[onprem-k8s-kubespray-envoy-gateway]] (section 5 and lesson D — systemd-service etcd on a
> real on-prem-style cluster, where only `snapshot save` and `snapshot status` were actually run; the
> restore half was never completed, and that document's own follow-up to close the gap, dated
> 2026-12-05, is still open). [[onprem-3node-kubeadm-ubuntu]] is the cluster this exists to cover —
> its own Follow-ups has carried "Set up etcd backups" unactioned since 2026-08-08, on a single-control-
> plane cluster where "a single control plane means etcd is the whole cluster." **Nobody has executed
> this document in this order.** Fill in `verified` after the first real run, and do not mark the
> systemd-service step (Step 3b) as trustworthy until someone has actually run it once — see the note
> at that step.

Run this as a drill before you need it for real, and keep the first real incident run short: identify
the deployment type, snapshot, and stop — do not practice the restore on a cluster you cannot afford to
lose.

## Why this is its own procedure

Two sources in this repository took an etcd snapshot and tried to read it back, on two different
cluster-build paths, and neither alone is the whole story:

| Built by | etcd runs as | Where `etcdctl`/`etcdutl` live | What was actually run |
|---|---|---|---|
| kubeadm, by hand or via kind — [[onprem-3node-kubeadm-ubuntu]], [[cka-practice-cluster-and-checks-that-lie]] | a **static pod**, `/etc/kubernetes/manifests/etcd.yaml` | only inside the etcd container, which is distroless — exec in via `crictl` | Full save-and-restore cycle, verified on kind. **Never run on the real EC2 cluster** [[onprem-3node-kubeadm-ubuntu]] builds |
| kubespray — [[onprem-k8s-kubespray-envoy-gateway]] | a **systemd service** — `kubectl get pods -n kube-system` never shows it | `/usr/local/bin/etcdctl.sh` and `etcdutl`, directly on the host | `snapshot save` and `snapshot status` only. **Restore never attempted** |

One cause — "take a backup of etcd" — two topologies that change every command after `snapshot save`,
and the repository has a fully worked answer for only one of them. That asymmetry is the reason this
is a separate document instead of a paragraph added to one of the three sources: copying the
static-pod restore steps onto a kubespray cluster fails immediately, because there is no pod to stop
and no `/etc/kubernetes/manifests/etcd.yaml` to move.

Both sources independently hit the same false-positive shape, from different angles:

- [[onprem-k8s-kubespray-envoy-gateway]]: `etcdctl snapshot restore <file>` with no `--data-dir` on
  etcd 3.7.4 exits **`0`**, prints help, and restores nothing. `etcdctl snapshot` on that version has
  only `save` — the restore verb is not there to fail loudly, it silently does not exist.
- [[cka-practice-cluster-and-checks-that-lie]]: on etcd 3.6.0 the restore verb has moved to `etcdutl`
  entirely; `etcdctl` does not have it at all.

Neither version puts a working `snapshot restore` under `etcdctl`. **Use `etcdutl snapshot restore
... --data-dir <dir>` every time, never `etcdctl`**, regardless of which etcd version the cluster
happens to run.

---

## Pre-checks

### 1. Which topology is this cluster?

```bash
kubectl -n kube-system get pod -l component=etcd
```

A static-pod cluster returns one `etcd-<node>` pod, `1/1 Running`. A systemd-service cluster (anything
kubespray built) returns nothing here — that absence *is* the answer, not a broken query. Go to 1a or
1b accordingly.

### 1a. Static pod — read the real paths from the running config

Do not assume `/var/lib/etcd` and the usual cert paths; read them from the pod that is actually
running:

```bash
kubectl -n kube-system get pod etcd-<NODE> \
  -o jsonpath='{range .spec.containers[0].command[*]}{@}{"\n"}{end}' | grep -E 'data-dir|cert|key|trusted'
```

```
  --cert-file=/etc/kubernetes/pki/etcd/server.crt
  --data-dir=/var/lib/etcd
  --key-file=/etc/kubernetes/pki/etcd/server.key
  --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
```

### 1b. systemd service — read the paths from the unit and the wrapper script

```bash
sudo systemctl cat etcd | grep -E 'data-dir|cert|key|trusted'
cat /usr/local/bin/etcdctl.sh
```

kubespray's `etcdctl.sh` wrapper already carries the cert flags; use it for `save` rather than
reconstructing the `etcdctl` invocation by hand. There is no `etcdutl.sh` equivalent shipped — the
plain `etcdutl` binary on `PATH` takes the same cert-free flags `snapshot restore` needs.

### 2. Plant a marker before touching anything

Without a known-before-and-after fact, "the cluster came back" is the only available check, and it
passes whether the restore did anything or not (see Step 4). Plant one now, on any cluster, before a
drill or a real snapshot:

```bash
kubectl create ns etcd-drill --dry-run=client -o yaml | kubectl apply -f -
kubectl -n etcd-drill create configmap marker --from-literal=state=before-snapshot
```

### 3. Communication

Only needed before practicing the restore (Step 4 onward) against a cluster anyone else depends on.

- Change ticket number
- Who is told, and when
- Confirm nobody else is mid-deploy — the restore rewinds every object in etcd, not just the one you are testing

---

## Execution

### Step 1 — Snapshot (reversible; changes nothing)

**Static pod:**

```bash
CTR=$(crictl ps --name etcd -q | head -1)
crictl exec $CTR etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/lib/etcd/snapshot.db
```

On a kind node, `crictl` itself runs inside the node's container, so wrap the whole command in
`podman exec <NODE> ...` (or `docker exec`, depending on the kind provider) — see
[[cka-practice-cluster-and-checks-that-lie]] section 2 for the exact kind form. **On a real VM this
wrapper layer does not exist; run `crictl` directly over SSH on the control-plane node.** That
direct-on-a-real-node form has not been run by either source — see the gap called out at Step 3a.

**systemd service:**

```bash
sudo /usr/local/bin/etcdctl.sh snapshot save /tmp/snap.db
```

Rollback: deleting the snapshot file changes nothing the cluster depends on.

### Step 2 — Prove the snapshot is restorable, not just saved

`snapshot save` succeeding is not evidence the file can be read back — check it explicitly before
trusting it:

```bash
etcdutl snapshot status /tmp/snap.db -w table
```

A non-zero key count is the pass condition. An empty or zero-key snapshot means something upstream of
this command already had nothing in it, and restoring it will not bring anything back.

### Step 3 — Diverge the cluster (drill only — skip this on a real incident)

```bash
kubectl -n etcd-drill delete configmap marker
kubectl -n etcd-drill create configmap after --from-literal=state=created-after-snapshot
```

This is what gives Step 4 something to fail on. Skip it when the snapshot is the real, only copy of a
cluster that is actually in trouble — there is nothing to prove and every extra command is time lost.

### Step 3a — Restore, static pod

Verified on a kind cluster; **not yet run on a real kubeadm node** — the container-exec wrapper
differs (see Step 1), and that difference has not been exercised end to end outside kind.

```bash
etcdutl snapshot restore /var/lib/etcd/snapshot.db --data-dir /var/lib/etcd/restored
```

Restoring into a subdirectory of the existing data-dir is deliberate: on kind, `/var/lib/etcd` is the
only path mounted from the node, so it is the only place the container can write that survives it. On
a real host this constraint may not apply, but restoring beside the live data rather than over it
keeps the old `member/` directory available for this step's own rollback regardless.

```bash
mkdir -p /tmp/held
mv /etc/kubernetes/manifests/etcd.yaml /tmp/held/
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/held/
mv /var/lib/etcd/member /var/lib/etcd/member.old
mv /var/lib/etcd/restored/member /var/lib/etcd/member
mv /tmp/held/etcd.yaml /etc/kubernetes/manifests/
mv /tmp/held/kube-apiserver.yaml /etc/kubernetes/manifests/
```

Moving the manifests out stops the static pods; the kubelet restarts them when the manifests return.
Swapping `member/` in place keeps `--data-dir` correct in the existing manifest, so it needs no edit —
one less thing to get wrong under time pressure. (On kind, every line above runs through
`crictl exec`/`podman exec` — see [[cka-practice-cluster-and-checks-that-lie]] section 2 for that
exact wrapping. On a real node these run directly, unverified as noted above.)

Rollback: move `/var/lib/etcd/member.old` back to `/var/lib/etcd/member` with the manifests held out
the same way, then restore them. The pre-restore data is never deleted, only renamed.

### Step 3b — Restore, systemd service — **not verified, do not trust under incident pressure**

Neither source in this repository ran this step. What follows is inferred from the static-pod
sequence above plus the systemd unit's own `--data-dir` flag read in Pre-check 1b — it is a plan, not
a confirmed procedure, and it stays that way until someone runs it once and reports what actually
happened.

```bash
sudo systemctl stop etcd
sudo etcdutl snapshot restore /tmp/snap.db --data-dir </path/from precheck 1b>/restored
# swap the data directory the unit actually points at — confirmed path from Pre-check 1b, not assumed
sudo systemctl start etcd
```

The open question this leaves: whether kubespray's `etcd` unit re-derives its data directory from a
fact or an inventory variable on every start, which could undo a manual directory swap on the next
`cluster.yml` run. That question is exactly what [[onprem-k8s-kubespray-envoy-gateway]]'s own
follow-up (originally 📅 2026-12-05) was supposed to answer and did not.

### Step 4 — Verify (both topologies)

**The check that passes either way — run it, then do not stop here:**

```
  kubectl get nodes       : Ready
  kubectl get --raw=/healthz : ok
  etcd pod/service        : 1/1 Running  (or active, for systemd)
```

Skip the restore entirely and these three lines look identical. They prove etcd is running, not which
data it loaded.

**The check that can fail:**

```bash
kubectl -n etcd-drill get configmap marker   # must exist, state=before-snapshot
kubectl -n etcd-drill get configmap after    # must be NotFound
```

Both halves are needed. `marker` alone passes if the restore silently did nothing and the drill had
simply not deleted it yet; `after` alone passes if etcd came up completely empty. Together they pin
the database to one specific point in time.

One more signal that the restore really happened, not just that etcd started:

```bash
etcdctl member list   # before and after
```

A restored member gets etcd's default member ID and a raft log that starts over (term resets, applied
index drops to a small number). **A member ID that did not change means you are still talking to the
old data directory** — the restore did not take, even though every other check above is green.

---

## Abort criteria (any one of these — stop immediately)

- Pre-check 1a/1b cannot read the real data-dir and cert paths from the live config. Do not fall back
  to remembered or documented defaults — a wrong `--data-dir` either errors loudly or, worse, silently
  restores into a path nothing reads.
- No marker exists from before the snapshot being restored. Without it you cannot run the check that
  can fail, only the one that passes either way — plant one and take a fresh snapshot first.
- A step below asks to restore directly over the live data directory rather than into a staging path.
  That is the mistake this runbook exists to prevent; stop and re-read Step 3a.
- This is a live incident on a kubespray (systemd-service) cluster. Step 3b is unverified — fall back
  to rebuilding the cluster from the install procedure rather than trusting an untested restore path
  under time pressure, unless the alternative is certain, total data loss.
- `etcdctl snapshot status` (or `etcdutl snapshot status`) on the snapshot file itself reports a
  zero or implausibly low key count before you have even started the restore.

## Verification checklist

- [x] `etcdutl snapshot status` reads back a snapshot just taken, with a non-zero key count — verified on kubespray (635 keys) and on kind (1,937,440-byte file, non-empty)
- [x] `etcdctl snapshot restore` without `--data-dir` exits `0` on etcd 3.7.4 and restores nothing — verified on kubespray
- [x] `etcdctl` has no restore verb at all on etcd 3.6.0 — verified on kind
- [x] After restore, `get nodes` / `/healthz` / etcd `1/1 Running` all pass regardless of whether the restore worked — verified on kind (the check that passes either way)
- [x] After restore, `marker` returns and `after` is `NotFound` — verified on kind (the check that can fail)
- [x] The etcd member ID changes after a real restore — verified on kind
- [ ] Any of the above, run once on the real cluster [[onprem-3node-kubeadm-ubuntu]] builds, outside kind
- [ ] Step 3b (systemd-service restore), run once, anywhere, to completion

## Where this bit us

**A restore command that "succeeded" restored nothing, and the exit code said so too.** Writing
[[onprem-k8s-kubespray-envoy-gateway]], `etcdctl snapshot restore <file>` with no `--data-dir` on
etcd 3.7.4 returned `0`. It had printed help text to stdout and done nothing else — `etcdctl snapshot`
on that build only implements `save`. A script that checked `$?` and moved on would have reported a
successful restore of a cluster that never changed. This is why Step 3/3a's verification layer checks
a planted fact, not a process exit code.

**The exit code itself was nearly read wrong, on the way to finding the trap above.**
`etcdctl snapshot restore ... | head -5; echo $?` reported `0` — that was `head`'s exit status, piped
through, not the restore command's. Measuring the real exit code required dropping the pipe
([[shell-differences-that-produce-wrong-output]] has the general form of this; this was a live
instance of it).

**`snapshot save` succeeding was trusted as proof the file was restorable, and it is not the same
check.** [[onprem-k8s-kubespray-envoy-gateway]]'s own verification checklist flags this directly:
`etcdutl snapshot status` reading back a non-zero key count is a separate, necessary check, not implied
by `save` exiting `0`. Step 2 above exists because of that line.

**The restore verb's location moved between the two etcd versions these sources ran, in opposite
directions of "missing."** On etcd 3.6.0 (kind, [[cka-practice-cluster-and-checks-that-lie]]),
`etcdctl` never had `snapshot restore` at all. On etcd 3.7.4 (kubespray), `etcdctl snapshot restore`
exists as a flag-less, silently-broken command. Neither version's `etcdctl` is the right tool for a
restore on either side — `etcdutl` is, every time, which is the one piece of advice that held across
both.

## Follow-ups

- [ ] Run Step 3a on the real EC2 cluster from [[onprem-3node-kubeadm-ubuntu]] and close that document's standing "Set up etcd backups" follow-up, open since 2026-08-08
- [ ] Run Step 3b once on a kubespray cluster, record what actually happens, and either confirm or rewrite the unverified commands there — closes [[onprem-k8s-kubespray-envoy-gateway]]'s open follow-up, originally dated 2026-12-05 in that document 📅 2027-01-20
- [ ] Find out whether kubespray's `etcd` systemd unit or inventory re-derives `--data-dir` on a later `cluster.yml` run, which would undo a Step 3b directory swap silently
- [ ] Set `verified` once either restore path has run to completion outside a drill

## Related

[[cka-practice-cluster-and-checks-that-lie]] — the fully verified static-pod save-and-restore drill
this runbook's Step 1/Step 3a/Step 4 are built from.
[[onprem-k8s-kubespray-envoy-gateway]] — the systemd-service topology, the `etcdctl`/`etcdutl` version
trap, and the open restore follow-up this runbook exists to eventually close.
[[onprem-3node-kubeadm-ubuntu]] — the real cluster with no backup procedure yet; this document is the
answer to its standing follow-up.
[[shell-differences-that-produce-wrong-output]] — the exit-code-through-a-pipe trap
(`... | head -5; echo $?` reporting `head`'s status, not the command's) that nearly published a wrong
finding while writing the kubespray source for this runbook.
[[pod-crashloopbackoff]] — if the control-plane pods do not come back after Step 3a's manifest swap.
