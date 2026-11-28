---
title: Pin a fixed IP to a LoadBalancer service in a MetalLB environment
date: 2026-08-08
domain: runbook
tags: [networking, metallb, load-balancer]
stack: [kubernetes, metallb, kubectl]
summary: Give a "type: LoadBalancer" service — an ingress controller or any other — a fixed address from a MetalLB pool via annotation, instead of leaving assignment to chance.
source: handson
env: MetalLB 0.14.8, then 0.16.2 · Kubernetes 1.31.14 (kubeadm, Calico 3.28.2) · Helm 3.22 — run on 2× AWS EC2 t3.medium, not on a LAN
verified: 2026-11-28
verifiability: partial
verifiability-note: Assignment, conflicts, recreate, rollback and the Helm trap ran on EC2 against MetalLB 0.14.8 and 0.16.2. Whether the pinned address answers ARP for a LAN client stays unproven — a VPC cannot carry L2.
duration: 15–20 min
risk: low
---

> **Run 2026-11-28 — and the annotation this page first gave did nothing.** On MetalLB 0.14.8, the
> version [[metallb-l2-onprem]] installs, `metallb.io/loadBalancerIPs` is not a key MetalLB reads: the
> service took the next free address and no event, log line or error said so. That prefix arrived in
> 0.15. The run also found that a pin does **not** reserve its address while the service is absent,
> and that rollback does not do what this page said. See [Where this bit us](#where-this-bit-us).
>
> Its earlier claim of confirmation from [[ingress-nginx-onprem]] does not hold: that document pins
> with the same key on 0.14.8, and it pins the **first** address of the pool — which is also what
> auto-assignment hands out first. A pin that is ignored and a pin that works look identical there.

By default MetalLB hands a `type: LoadBalancer` service the next free address in its pool. That is fine
for a service nobody points DNS at, but recreating the service — a chart upgrade, a namespace
rebuild — can hand it a different address next time, and every record pointing at the old one goes
stale. Pinning fixes the address to the service definition instead of to chance.

Assumes MetalLB is installed and an `IPAddressPool` already exists — see [[metallb-l2-onprem]].

## Prerequisites

| Item | Check | Expected |
|---|---|---|
| MetalLB installed and assigning addresses | `kubectl -n metallb-system get pods` | controller and speakers `Running` |
| An `IPAddressPool` covering the address you want | `kubectl -n metallb-system get ipaddresspool -o yaml` | the target address falls inside a listed range |
| The target address is not already claimed | `kubectl get svc -A -o jsonpath='{range .items[?(@.status.loadBalancer.ingress)]}{.status.loadBalancer.ingress[0].ip}{"\t"}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'` | the address does not appear in the list |
| The MetalLB version, which decides the annotation key | `kubectl -n metallb-system get deploy controller -o jsonpath='{.spec.template.spec.containers[0].image}'` | see the table in step 1 |
| The target address is in a pool with `autoAssign: false` | `kubectl -n metallb-system get ipaddresspool` | see step 0 — otherwise the pin holds only while the service exists |

## 0. Keep pinned addresses out of auto-assignment

**A pin is a request, not a reservation.** On 2026-11-28, with one pool and `autoAssign: true`, the
pinned service was deleted — what a chart reinstall or a namespace rebuild does — and six ordinary
services were created. The sixth was handed the pinned address. The recreated pinned service then sat
`<pending>` until that service went away. Every DNS record pointing at the address now reached the
wrong service.

Split the range: auto-assignment from one pool, pinned addresses from another that is never handed
out unasked.

```yaml title="metallb-pools.yaml"
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: lan-pool
  namespace: metallb-system
spec:
  addresses: ["<AUTO_RANGE>"]
  autoAssign: true
  avoidBuggyIPs: true
---
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: pinned-pool
  namespace: metallb-system
spec:
  addresses: ["<PINNED_RANGE>"]
  autoAssign: false        # only a service that names an address gets one from here
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: lan-l2
  namespace: metallb-system
spec:
  ipAddressPools: [lan-pool, pinned-pool]
```

```bash
kubectl apply -f metallb-pools.yaml
kubectl -n metallb-system get ipaddresspool
```

With this in place the same test came out right: the six ordinary services filled `lan-pool`, the
sixth went `<pending>` rather than taking a pinned address, and the recreated pinned service got its
address back in about 120 ms. Remember the `L2Advertisement` — a pool it does not list is assigned
from but never announced.

## 1. Annotate the service

The old `spec.loadBalancerIP` field is deprecated; MetalLB reads the address from an annotation
instead. **Which annotation depends on the MetalLB version**, and the wrong one is ignored without a
word. From `controller/service.go` at each tag, and run on 2026-11-28:

| MetalLB | `metallb.universe.tf/loadBalancerIPs` | `metallb.io/loadBalancerIPs` |
|---|---|---|
| 0.14.8 | **read** — the only prefix this version knows | **ignored** — next free address, no event |
| 0.15.x | read, deprecated (source) | read (source) |
| 0.16.2 | read, and the controller logs `"event":"deprecatedAnnotation"` | read |

The file below uses the key that worked on both versions run. On 0.15 or later, `metallb.io/` is the
one that will not be removed.

```yaml title="service.yaml"
apiVersion: v1
kind: Service
metadata:
  name: <SERVICE_NAME>
  namespace: <NAMESPACE>
  annotations:
    metallb.universe.tf/loadBalancerIPs: "<FIXED_IP>"   # inside the pinned-pool range from step 0
spec:
  type: LoadBalancer
  selector:
    <SELECTOR_KEY>: <SELECTOR_VALUE>
  ports:
    - name: http
      port: 80
      targetPort: http
```

```bash
kubectl apply -f service.yaml
```

For a Helm-managed service (an ingress controller, for example), set the same annotation under its
`service` values block rather than editing the rendered manifest:

```yaml title="values.yaml"
controller:
  service:
    type: LoadBalancer
    annotations:
      metallb.universe.tf/loadBalancerIPs: "<FIXED_IP>"
```

**Put every key of that block under one `service:`.** A second `service:` key at the same level
replaces the first wholesale, and Helm says nothing: on 2026-11-28 Helm 3.22 rendered and installed a
values file with two `service:` keys, the annotation from the first was gone, and the service took
the pool's first free address. This is not specific to ingress-nginx — it reproduced with a
four-line chart of its own.

An unrecognized annotation key is silently ignored rather than rejected — a typo here does not error,
it just leaves the service on a random address. Observed both ways on 2026-11-28: a singular
`loadBalancerIP` and a `metallb.io/` key on 0.14.8 each produced a working service on an unrequested
address.

**Reading your annotation back is not the check** — it was there, exactly as written, on the service
MetalLB ignored. Read the one MetalLB writes. Its prefix is the prefix your version reads, and its
pool should be the pinned pool:

```bash
kubectl get svc -n <NAMESPACE> <SERVICE_NAME> -o jsonpath='{.metadata.annotations}'
```

```text
"metallb.universe.tf/ip-allocated-from-pool":"lan-pool"     ← 0.14.8, auto-assigned: the pin did not apply
"metallb.io/ip-allocated-from-pool":"pinned-pool"           ← 0.16.2, pinned
```

## 2. Confirm the assignment

```bash
kubectl get svc -n <NAMESPACE> <SERVICE_NAME>
```

`EXTERNAL-IP` must read exactly `<FIXED_IP>`. Two ways this step reads as success without being one:

- **Still `<pending>` after a minute** — the address is outside every `IPAddressPool` range, or it is
  already held by another service. The reason is in the service's events, not in `kubectl get`:

  ```bash
  kubectl describe svc -n <NAMESPACE> <SERVICE_NAME> | tail -20
  ```

  The events on 2026-11-28, reason `AllocationFailed` in both cases:

  ```text
  Failed to allocate IP for "default/dup": can't change sharing key for "default/dup", address also in use by default/pinned
  Failed to allocate IP for "default/outside": ["10.250.1.100"] is not allowed in config
  ```

  The first is a second service asking for an address already held — the pool is not corrupted, the
  address is just taken. Neither service ever falls back to another address; it stays `<pending>`.

- **A different address than the one you asked for** — the annotation key was misspelled, is the
  wrong prefix for this MetalLB version, or landed in the wrong block (a second `service:` key in Helm
  values overwrites the first rather than merging). `EXTERNAL-IP` showing *any* address is not the
  check; it has to be the address you named.
- **The address you asked for, by coincidence.** If `<FIXED_IP>` is the next address auto-assignment
  would have handed out anyway — the first address of a fresh pool — an ignored pin passes this step.
  Step 0's separate pool removes the coincidence; without it, pin something other than the first
  free address when you test.

## Rollback

**Removing the annotation does not move the service.** On 2026-11-28 the service kept its pinned
address after the annotation was removed — MetalLB leaves a valid assignment alone. What changes is
that the address is no longer held by anything durable: delete the service, and it goes back to the
pool, where step 0's `autoAssign: false` is the only thing stopping another service from taking it.

```bash
kubectl annotate svc -n <NAMESPACE> <SERVICE_NAME> metallb.universe.tf/loadBalancerIPs-
```

To actually move a service off the address, remove the annotation and then delete and recreate the
service (only the deletion half was watched here).

Anything that had the old fixed address recorded (DNS, `/etc/hosts`, firewall rules) now points at a
service with a different one — update those before removing the annotation on anything already in use.

## Verification checklist

- [x] `kubectl get svc -n <NAMESPACE> <SERVICE_NAME>` shows `EXTERNAL-IP` equal to `<FIXED_IP>` exactly, not merely non-`<pending>` —
      watched fail 2026-11-28 with the wrong-version key (`.240` for a requested `.245`)
- [x] MetalLB's own `ip-allocated-from-pool` annotation names the pinned pool, with the same prefix as your key
- [x] `<FIXED_IP>` falls inside a range listed by `kubectl get ipaddresspool -o yaml`, in a pool with `autoAssign: false`
- [x] `kubectl describe svc` carries no `AllocationFailed` event — watched present for a taken address and an out-of-pool address
- [x] Re-running `kubectl apply` on the same manifest keeps the same `EXTERNAL-IP` (proves the pin survived a reconcile, not just the first assignment) — `service/pinned unchanged`, same address
- [x] **Delete the service, create an unpinned one, recreate the pinned one** — it gets its address back. Failed with a single auto-assign pool; passed with step 0
- [ ] From a machine on the LAN that is not a cluster node, the address answers. **False pass:** `curl` from a cluster node returned `200` here, which kube-proxy answers locally whether or not anything is announced. Not runnable in a VPC

## Where this bit us

From the 2026-11-28 run on EC2, MetalLB 0.14.8 and then 0.16.2.

**The annotation key was the wrong one for the MetalLB this repository installs.** `metallb.io/`
arrived in 0.15; 0.14.8's source defines only `AnnotationPrefix = "metallb.universe.tf"`. The pin was
ignored with no event and no log line, the service worked on the next free address, and reading the
annotation back showed exactly what was written. Fixed in step 1, with the version table.

**A pinned address was taken while its service was gone.** One auto-assigning pool; delete the pinned
service, create others, recreate it — `<pending>`, its address in use by an unrelated service. Step 0.

**Rollback did not do what this page said.** Removing the annotation left the address in place.

**The event is `AllocationFailed`, not `AssignmentError`**, with the two messages quoted in step 2.

**The Helm duplicate-key trap reproduced** outside ingress-nginx, with no warning from Helm 3.22.

Assignment itself took 96–128 ms in every case that succeeded.

## Follow-ups

- [x] Run this end to end against a real MetalLB pool, record the actual allocation-failure messages and how long assignment takes, and fill in `env`/`verified` — done 2026-11-28, on EC2 rather than a LAN
- [x] Check whether the duplicate `service:` key trap from [[ingress-nginx-onprem]] reproduces for a non-ingress service — it does, silently, Helm 3.22
- [ ] Re-check [[ingress-nginx-onprem]]'s pin, which uses `metallb.io/loadBalancerIPs` on 0.14.8 and pins the pool's first address. By this run's evidence the pin was ignored and the address came from auto-assignment; that document's "verified" pin needs re-running with a non-first address 📅 2026-12-15

## Related

[[metallb-l2-onprem]] — installs MetalLB and the `IPAddressPool` this procedure pins into.
[[ingress-nginx-onprem]] — the same annotation, verified, pinning an ingress controller specifically, with the replica/topology considerations that come with it.
