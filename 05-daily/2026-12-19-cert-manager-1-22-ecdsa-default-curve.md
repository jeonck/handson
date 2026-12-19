---
title: Topic of the day — cert-manager 1.22 changes the default ECDSA curve from P-256 to P-384, and it only bites on reissue
date: 2026-12-19
domain: daily
tags: [daily, ci]
stack: [kubernetes, cert-manager, helm, kind]
summary: cert-manager 1.22.0 (released two days before this run) silently changes what an ECDSA Certificate with no explicit `size` gets issued with — verified on kind that an existing certificate is untouched by the upgrade itself but picks up the new curve the next time it reissues, while an explicit `size: 256` stays pinned.
source: daily-topic
env: kind v0.33.0 (node image kindest/node:v1.37.0) · cert-manager chart v1.21.4 → v1.22.0 · Helm v4.3.3
verified: 2026-12-19
duration: 25 min
risk: low
---

## Why this topic

[[topics]] lists CI's "supply-chain security" explicitly, and cert-manager's own Gateway API /
TLS work sits inside that same trust chain. This repository already has an install document for the
tool — [[cert-manager-onprem]] — so a cert-manager release is one of the few topics that touches
existing content directly rather than starting a stack from zero.

**cert-manager v1.22.0 shipped 2026-12-17, two days before this run**, alongside a same-day v1.21.4
patch. ([GitHub releases](https://github.com/cert-manager/cert-manager/releases)) Its release notes
flag one change explicitly as **"Potentially breaking"**: *"The default curve for ECDSA private keys
has changed from P-256 to P-384."* It applies only to a `Certificate` whose `spec.privateKey` sets
`algorithm: ECDSA` with no `size` — and the same notes add a detail easy to miss: *"The new default
does not re-issue anything by itself. [...] Affected Certificates stay `Ready` and keep their current
key and certificate until they are next issued."* That second sentence is the part worth a lab: a
change that is invisible on upgrade day and only shows up later, at whatever moment something else
triggers reissuance. ([v1.22.0 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.22.0))

The same release also adds alpha ML-DSA (post-quantum) key support and ListenerSet private-key
algorithm inheritance from a parent Gateway — both from the official release notes, **neither run in
this lab**; ML-DSA needs a feature gate this lab didn't enable, and ListenerSet needs a Gateway API
implementation on top of the cluster, which is a separate 30 minutes on its own.

## 30-minute lab

### 1. Cluster and cert-manager v1.21.4 (the last release with the old default)

```bash
kind create cluster --name cm-lab
helm repo add jetstack https://charts.jetstack.io
helm repo update jetstack
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --version v1.21.4 \
  --set crds.enabled=true \
  --wait --timeout 5m
kubectl -n cert-manager rollout status deployment cert-manager-webhook --timeout=180s
```

### 2. A self-signed issuer and a Certificate with no explicit key size

```yaml title="issuer.yaml"
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned
spec:
  selfSigned: {}
```

```yaml title="cert-a.yaml"
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: cert-a
  namespace: default
spec:
  secretName: cert-a-tls
  commonName: cert-a.example.internal
  dnsNames:
    - cert-a.example.internal
  privateKey:
    algorithm: ECDSA        # no `size` — this is the field the default governs
  issuerRef:
    name: selfsigned
    kind: ClusterIssuer
```

```bash
kubectl apply -f issuer.yaml -f cert-a.yaml
kubectl wait --for=condition=Ready certificate/cert-a --timeout=60s
kubectl get secret cert-a-tls -o jsonpath='{.data.tls\.key}' | base64 -d | openssl ec -noout -text | grep -i "NIST CURVE"
```

Observed: `NIST CURVE: P-256` — the old default, under the old chart version.

### 3. Upgrade to v1.22.0 and recheck the existing certificate

```bash
helm upgrade cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --version v1.22.0 \
  --set crds.enabled=true \
  --wait --timeout 5m
kubectl -n cert-manager rollout status deployment cert-manager-webhook --timeout=180s
kubectl get certificate cert-a -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}{"\n"}'
kubectl get secret cert-a-tls -o jsonpath='{.data.tls\.key}' | base64 -d | openssl ec -noout -text | grep -i "NIST CURVE"
```

Observed: `True`, then `NIST CURVE: P-256` — unchanged. The upgrade by itself did nothing to the
existing key, matching the release note's claim.

### 4. A brand-new certificate under v1.22.0, same spec

```yaml title="cert-b.yaml"
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: cert-b
  namespace: default
spec:
  secretName: cert-b-tls
  commonName: cert-b.example.internal
  dnsNames:
    - cert-b.example.internal
  privateKey:
    algorithm: ECDSA
  issuerRef:
    name: selfsigned
    kind: ClusterIssuer
```

```bash
kubectl apply -f cert-b.yaml
kubectl wait --for=condition=Ready certificate/cert-b --timeout=60s
kubectl get secret cert-b-tls -o jsonpath='{.data.tls\.key}' | base64 -d | openssl ec -noout -text | grep -i "NIST CURVE"
```

Observed: `NIST CURVE: P-384` — same spec, same cluster, different curve, purely because the
certificate was issued after the chart upgrade. That one-line diff between step 2 and step 4 is the
entire breaking change.

### 5. Verify — force `cert-a` to reissue, and check which default it gets

The release note's claim was that an *existing* certificate waits until its next issuance. Deleting
the TLS secret is the cheapest way to force one without `cmctl`.

```bash
kubectl delete secret cert-a-tls
kubectl wait --for=condition=Ready certificate/cert-a --timeout=60s
kubectl get secret cert-a-tls -o jsonpath='{.data.tls\.key}' | base64 -d | openssl ec -noout -text | grep -i "NIST CURVE"
```

**Pass, observed:** `NIST CURVE: P-384`. The exact same `Certificate` object that stayed on P-256
through the upgrade in step 3 flipped to P-384 the moment it actually reissued — the default is read
at issuance time, not stored on the object, and not frozen by when the `Certificate` was first
created.

**Fail case also observed, for contrast:** an ECDSA `Certificate` with `size: 256` set explicitly,
created fresh under v1.22.0, still comes out `NIST CURVE: P-256` — the default only fires when `size`
is absent, exactly as the release note states, and this is the one check in this lab that could have
caught a cert-manager regression if the explicit value had been silently overridden too (it wasn't).

### Clean up

```bash
helm uninstall cert-manager -n cert-manager
kind delete cluster --name cm-lab
```

Ran clean — `docker ps -a` showed no leftover containers and no cert-manager CRDs survive the cluster
delete (no separate CRD cleanup needed on a throwaway `kind` cluster, unlike a real cluster where
`crds.enabled=true` on an upgrade does not remove old CRDs by itself).

## Traps

**The change is invisible exactly when it matters most.** A `helm upgrade` that completes with no
errors tells you nothing about which curve any given certificate will get next — that only shows up
whenever something else forces reissuance (manual renewal, a `cmctl renew`, secret deletion, or the
scheduled renewal at two-thirds of lifetime). A fleet upgraded today and quiet for 60 days could start
handing out P-384 keys on a random Tuesday with no corresponding deploy that day — the trigger is the
certificate's own renewal clock, not the cert-manager upgrade.

**P-256 remains fully supported; this is a default, not a removal.** Any `Certificate` that already
pins `size: 256` explicitly — like the root CA in [[cert-manager-onprem]]'s `internal-ca.yaml`, which
sets `algorithm: ECDSA` / `size: 256` — is unaffected by this change in either direction. Confirmed in
step 5's fail-case check.

**This lab did not touch the companion warning in the same release notes** — that a `Certificate`
with an ECDSA or Ed25519 key and no `spec.usages` now requests only `Digital Signature` as its key
usage, and that external issuers not yet updated for that may reject the request. `cert-a` and `cert-b`
here both used the self-signed issuer, which accepted a digital-signature-only request without
complaint; that says nothing about how a different issuer would behave, so this is named as unverified
rather than left out.

## If we applied this here

[[cert-manager-onprem]] pins `algorithm: ECDSA` / `size: 256` on the one certificate it creates by
hand (the internal CA root) — unaffected by this change, confirmed above. But that document's Path A
also issues a *second* certificate purely through the `cert-manager.io/cluster-issuer` Ingress
annotation (`demo-tls`), and ingress-shim-created certificates do not set `privateKey.algorithm` at
all — they default to RSA, not ECDSA, so this specific change does not reach them either. The actual
exposure is anywhere a *future* document in this repo writes `algorithm: ECDSA` without a `size`, which
this lab shows is a real difference in output depending only on which chart version was installed
that day — worth a line in any new cert-manager document pinning `size` explicitly rather than relying
on the implicit default either way.

## Follow-ups

- [ ] When [[cert-manager-onprem]] next gets a version bump past cert-manager 1.21, add an explicit
      `size` to every `algorithm: ECDSA` block in it so the document stops depending on whichever
      default happens to be current 📅 2027-01-19

## Related

[[topics]] — why this topic was selected.
[[cert-manager-onprem]] — the existing install document this release affects.
[[argocd-helm-ha-install]] — depends on cert-manager-onprem for its TLS prerequisite.
