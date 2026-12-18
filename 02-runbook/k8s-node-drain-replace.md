---
title: Draining and replacing a production node
date: 2026-08-07
domain: runbook
tags: [maintenance, capacity, kubernetes]
stack: [kubernetes, kubectl, aws-eks, terraform]
summary: Empty a live worker node and swap in a new one without downtime. The PDB pre-check and the abort criteria are half the procedure.
source: handson
env: Kubernetes 1.36 (EKS 1.36.5) · Managed Node Group (AL2023, 3× t3.medium) · kubectl 1.36.4 · Terraform 1.15.7 with terraform-aws-modules/eks 21.30.0 — first run 2026-08-07 on EKS 1.31
verified: 2026-11-28
verifiability: partial
verifiability-note: Ran end to end on a throwaway EKS cluster with synthetic workloads. Service dashboards, alert silences and the GitOps branch of step 6 had nothing real to act on.
duration: 20–40 min per node
risk: high
---

> **Re-run 2026-11-28 on a fresh EKS 1.36 cluster** built for it, with a workload whose PDB allowed
> zero disruptions, one with an `emptyDir`, and a three-replica service. Every step ran, including
> terminating the instance. The procedure works; **four of its checks did not check what they said**,
> and one warning about Terraform was wrong. See [Where this bit us](#where-this-bit-us). EKS 1.31,
> the version this was first written on, can no longer be created — the oldest version
> `aws eks describe-cluster-versions` listed was 1.32, in extended support.

The same procedure covers kernel patching, instance type changes, AMI refreshes, and clearing out a zombie node. **One node at a time**, always. Two half-drained nodes stuck behind a PDB is the hardest state to recover from.

> This procedure is reversible up to step 3. After step 4 (node deletion) the only move left is waiting for the replacement.

## Pre-checks (before the maintenance window, not during)

### 1. Spare capacity

Confirm the remaining nodes can absorb this one's load.

```bash
kubectl top nodes
kubectl describe node <NODE> | grep -A5 "Allocated resources"
```

On EKS `kubectl top nodes` fails with `error: Metrics API not available` until metrics-server is
installed — it is not part of a new cluster. And `Allocated resources` counts **requests**: on
2026-11-28 a node running three application pods read `memory 0 (0%)`, because none of them declared
any. A node full of request-less pods looks empty to this check and to the scheduler alike.

If the CPU/memory requests on the surviving nodes would land above 90%, **add capacity first**. Waiting on a scale-out mid-drain is an incident, not a maintenance step.

### 2. PodDisruptionBudgets — the step that matters most

```bash
kubectl get pdb -A
```

Any PDB showing `ALLOWED DISRUPTIONS` of `0` will stall the drain on that pod indefinitely.

```bash
# which pods on this node are covered by a PDB, and how many disruptions that PDB allows
kubectl get pdb -A -o json > pdb.json
kubectl get pods -A --field-selector spec.nodeName=<NODE> -o json | jq -r --slurpfile p pdb.json '
  .items[] as $pod | $p[0].items[]
  | select(.metadata.namespace == $pod.metadata.namespace)
  | select(.spec.selector.matchLabels as $m | $m | to_entries | all(. as $e | $pod.metadata.labels[$e.key] == $e.value))
  | "\($pod.metadata.namespace)/\($pod.metadata.name)\tpdb=\(.metadata.name)\tallowed=\(.status.disruptionsAllowed)"'
```

```text
default/solo-858d679d98-thdtl   pdb=solo   allowed=0
default/web-86858b4994-6gcr7    pdb=web    allowed=1
```

Any `allowed=0` line is a pod the drain will stall on. The command this replaced printed each pod's
owner kind (`ReplicaSet`) and nothing about PDBs. This one matches `matchLabels` only — a PDB using
`matchExpressions` will not appear, so cross-check against `kubectl get pdb -A`.

Common causes of `ALLOWED DISRUPTIONS = 0`:

| Cause | Check | Action |
|---|---|---|
| replicas=1 with `minAvailable: 1` | `kubectl get deploy <NAME>` | temporarily scale to 2 for the window — **and record it, see below** |
| one pod already unhealthy | `kubectl get pods -l <SELECTOR>` | fix that pod first |
| single-instance StatefulSet | `kubectl get sts` | agree a downtime window with the owning team |

**Write down every replica count you change, before you change it.** Step 6 puts them back, and it
can only do that from a list. Capture it into a file rather than the scrollback — the window may
outlive the terminal, and on the 2026-08-07 run this list was never written down, which is why the
restore could not be confirmed afterwards.

```bash
# before scaling anything, snapshot what the affected workloads are set to
kubectl get deploy -A \
  -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name,REPLICAS:.spec.replicas' \
  > replicas-before-<CHANGE_TICKET>.txt
```

```bash
# then scale, one at a time, so the file above stays the source of truth
kubectl -n <NS> scale deploy <NAME> --replicas=2
```

### 3. What only exists on this node

```bash
# pods using emptyDir or hostPath — draining destroys that data
kubectl get pods --field-selector spec.nodeName=<NODE> -A -o json | jq -r '.items[]
  | select(.metadata.ownerReferences[0].kind != "DaemonSet")
  | select(any(.spec.volumes[]?; has("emptyDir") or has("hostPath")))
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

The earlier form of this filter printed a pod once per matching volume and included DaemonSet pods,
which the drain leaves alone: on EKS the one real answer came buried under `aws-node` six times and
`kube-proxy` three times.

Tell the owning teams about anything listed here. Without `--delete-emptydir-data` the drain refuses; with it the data is gone. Picking one of those quietly is not an option.

### 4. Communication

- Change ticket number in hand
- Start and end announced in the owning channel, with expected duration and rollback conditions
- Silence alerts **for this node only**, always with an expiry

## Execution

### Step 1 — cordon (reversible)

Record what the replacement will be compared against in step 5 **first** — after `cordon` the node
carries a `node.kubernetes.io/unschedulable` taint the new node will not have:

```bash
kubectl get node <NODE> -o jsonpath='{.metadata.labels}' > node-labels-before.json
kubectl get node <NODE> -o jsonpath='{.spec.taints}' > node-taints-before.json
```

Stops new pods scheduling here. Everything already running keeps running.

```bash
kubectl cordon <NODE>
kubectl get node <NODE>          # STATUS: Ready,SchedulingDisabled
```

Rollback: `kubectl uncordon <NODE>`

### Step 2 — drain (reversible, but reversing causes another reshuffle)

```bash
kubectl drain <NODE> \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --grace-period=120 \
  --timeout=15m \
  --skip-wait-for-delete-timeout=60
```

Why each flag is there:

- `--ignore-daemonsets` — DaemonSet pods cannot move anywhere else. Without this the drain refuses immediately.
- `--delete-emptydir-data` — only after pre-check 3 confirmed and agreed it.
- `--grace-period=120` — **replaces** every evicted pod's own `terminationGracePeriodSeconds`, in both
  directions; it is not a ceiling. On 2026-11-28 a pod whose spec said `30` was deleted with
  `deletionGracePeriodSeconds=120`, and since its process ignored SIGTERM it took the full two minutes.
  Keep the flag only if every pod should get exactly this long. Leaving it out uses each pod's own
  value (kubectl's default; not run here).
- `--timeout=15m` — prevents an unbounded wait. If it trips, a human needs to decide.

**When the drain looks stuck, the cause is in the drain's own output**, not in Events. On 2026-11-28
a drain held by a zero-disruption PDB printed this sixteen times in 90 seconds, while
`kubectl get events -A | grep -i evict` returned nothing at all — a refused eviction is an API
response, not an Event:

```text
error when evicting pods/"solo-858d679d98-djmnm" -n "default" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
```

That sends you back to pre-check 2. From another terminal, the PDB and the node's pods are what to
watch:

```bash
kubectl get pdb -A
kubectl get pods --field-selector spec.nodeName=<NODE> -A -w
```

With `solo` scaled to 2 as pre-check 2 says, the same drain finished in 7 seconds.

### Step 3 — confirm it is empty (last reversible point)

```bash
kubectl get pods -A --field-selector spec.nodeName=<NODE>,status.phase!=Succeeded,status.phase!=Failed
```

Only DaemonSet and static pods should remain. If anything else is there, **do not proceed**.

**One `--field-selector`, comma-joined.** This step used to pass the flag twice, and kubectl keeps only
the last one: on 2026-11-28 that form listed all 14 pods in the cluster, on every node, instead of
the drained node's two DaemonSet pods — so by its own rule you would abort a drain that had
succeeded.

Also check that the evicted pods are actually serving, not merely scheduled.

```bash
kubectl get pods -A -o wide --no-headers | grep -v Running | grep -v Completed
```

`--no-headers` is what lets "no output" mean "nothing wrong"; without it the header line always
survives both `grep -v`s.

Look at service metrics here (error rate, p99). If they moved against baseline, stop, `uncordon`, and find out why.

### Step 4 — remove the node (not reversible)

On a managed node group, terminate the instance and let the ASG bring up a replacement.

```bash
# EKS managed node group — resolve the instance ID
INSTANCE_ID=$(kubectl get node <NODE> -o jsonpath='{.spec.providerID}' | awk -F/ '{print $NF}')
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
```

Terraform does **not** see this. After terminating a managed-node-group instance by hand on
2026-11-28, both of these returned `No changes. Your infrastructure matches the configuration.`
Terraform manages the node group and its scaling config, not the instances the ASG creates — so an
instance terminated by hand leaves no drift, and a node group someone resized by hand would (not run
here).

```bash
terraform plan -target=module.eks.module.eks_managed_node_group
terraform plan
```

What happened instead, timed from `terminate-instances`: the node `NotReady` at 4 s, its node object
**deleted by EKS at 33 s**, the replacement registered at 105 s and `Ready` at 120 s.

### Step 5 — verify the replacement

```bash
kubectl get nodes -w        # wait for the new node to reach Ready
kubectl get node <NEW_NODE> -o jsonpath='{.status.nodeInfo.kubeletVersion}{"\n"}'
kubectl get node <NEW_NODE> -o jsonpath='{.metadata.labels}' | jq
```

If the old node object lingers as `NotReady`, clean it up. On EKS it did not — it was gone 33 seconds
after the terminate — so this is for clusters without a cloud controller removing nodes.

```bash
kubectl delete node <NODE>
```

### Step 6 — put back what the pre-checks changed (**the drain is not finished until this is done**)

Pre-check 2 scaled workloads up so their PDBs would allow eviction. Those replicas are now costing
money and, more importantly, they are a lie about the service's real topology — the next person to
read `replicas: 2` will assume it was a capacity decision.

```bash
# what is set now, against what you recorded before the window
kubectl get deploy -A \
  -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name,REPLICAS:.spec.replicas' \
  | diff - replicas-before-<CHANGE_TICKET>.txt
```

```bash
kubectl -n <NS> scale deploy <NAME> --replicas=1
```

Empty `diff` output is the pass condition. **A non-empty diff here is the normal case on first
run** — it lists exactly what is still bumped, which is the point.

If the workload is managed by Argo CD or another GitOps controller, scaling it back by hand is
reverted or fought over by the controller. Change it where the replica count is declared, and
confirm the sync — see [[argocd-helm-ha-install]].

This step is deliberately inside the procedure rather than in Follow-ups. It was a follow-up until
2026-08-15, and in that form it survived two weekly reviews without being done.

### Step 7 — hand back what pre-check 2 found

Pre-check 2 produced a list of services whose PDB allowed zero disruptions. That list is the most
useful thing this maintenance window generated, and it is worth more to the owning teams than to you
— every one of those services will stall the next drain too.

```bash
kubectl get pdb -A -o custom-columns=\
'NS:.metadata.namespace,NAME:.metadata.name,ALLOWED:.status.disruptionsAllowed,MIN:.spec.minAvailable,MAX:.spec.maxUnavailable'
```

Send the rows with `ALLOWED = 0` to the teams that own them, with what you had to do to work around
each one. Doing this at the end of the window, while the detail is fresh, is the difference between
a list someone acts on and a list someone rediscovers next quarter.

## Abort criteria (any one of these — stop and uncordon)

- Drain past 15 minutes with no identified cause
- An evicted pod sitting `Pending` on another node — that is a capacity signal
- Service error rate visibly above baseline
- `MemoryPressure` on any remaining node
- Replacement node not `Ready` within 10 minutes

After aborting, write down why. Aborting twice for the same reason is a problem with the procedure, not with the day.

## Verification checklist

- [x] All nodes `Ready`, none `SchedulingDisabled`
- [x] `kubectl get pods -A --no-headers | grep -v Running | grep -v Completed` comes back empty — without `--no-headers` it never does
- [x] New node's kubelet version, labels, and taints match the old one, compared against the files saved before step 1. 2026-11-28: `v1.36.5-eks-9adbfea` both, labels identical including the zone; the only taint difference was the cordon taint, in a file captured after `cordon`
- [x] DaemonSets show `DESIRED == READY` — `aws-node` and `kube-proxy` 3/3
- [ ] Service dashboard error rate and p99 back to pre-maintenance levels
- [x] Every workload scaled up in pre-check 2 is back to its original count — `diff` against `replicas-before-<CHANGE_TICKET>.txt` is empty.
      Watched both 2026-11-28: before scale-back the `diff` printed `< default solo 2` / `> default solo 1`; after, nothing
- [ ] For GitOps-managed workloads, the replica count is back **in Git**, not just in the cluster
- [ ] Alert silence lifted
- [ ] Change ticket closed with an end record

## Where this bit us

From the 2026-11-28 run on EKS 1.36. The procedure itself worked — drain, terminate, replacement,
restore. What failed were the checks around it.

**Step 3's "is it empty" listed the whole cluster.** Two `--field-selector` flags; kubectl kept the
second. A correctly drained node looked like it still held fourteen pods.

**The drain-stuck advice pointed at a place with nothing in it.** `kubectl get events | grep -i evict`
returned nothing while the drain refused the same eviction sixteen times. The message is in the drain
output.

**`--grace-period=120` lengthened a 30-second pod to 120 seconds.** It overrides, it does not cap.

**Pre-checks 2 and 3 printed the wrong thing.** Pre-check 2's command could not show PDB coverage at
all; pre-check 3's showed the right pod among nine DaemonSet lines. Both replaced with commands that
ran.

**The Terraform drift warning was wrong.** No drift after terminating an instance by hand.

**Smaller:** `kubectl top` needs metrics-server, which EKS does not install; the "serving" check and
the checklist's empty-output item could never pass with the header line in them; the step 5 taint
comparison needs a snapshot taken before `cordon`.

What went right: the PDB stall looked exactly as described and pre-check 2's scale-up cleared it; the
replica snapshot and `diff` in step 6 caught the bumped replica and confirmed its return; the ASG
replaced the node with identical labels in two minutes.

## Follow-ups

**Two items were removed from this list on 2026-08-15 because they were never follow-ups.** Scaling
the workloads back, and handing the teams the `ALLOWED DISRUPTIONS = 0` list, are closing steps of
this procedure — they belong to the maintenance window that created them, not to some later week.
They are now step 6 and step 7, and the verification checklist fails without them.

The scale-back from the 2026-08-07 run cannot be closed from here, and the reason is the defect this
change fixes: **the run never recorded which workloads it scaled.** Anyone with access to that
cluster should run the `diff` in step 6 against its current state; there is nothing in this
repository to compare against. Whether that cluster still has bumped replicas is unknown, not
resolved.

- [ ] Confirm on the EKS cluster whether the 2026-08-07 window left workloads at 2 replicas, using step 6's `diff` against the live state 📅 2026-08-22
- [ ] Decide whether pre-check 2's scale-up should be automated with the snapshot file, so the list cannot go unrecorded again

## Related

[[pod-crashloopbackoff]] — when pods die as soon as they land on the new node.
[[argocd-helm-ha-install]] — the Argo CD controller runs at 1 replica, so syncing pauses briefly during this procedure. Confirm recovery with `argocd app list` right after the drain.
