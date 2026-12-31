---
title: Topic of the day — Gateway API v1.7's TCPRoute is Standard/v1 now, but Envoy Gateway still ships an older, experimental-channel CRD bundle that serves v1alpha2 too
date: 2026-12-31
domain: daily
tags: [daily, platform-networking]
stack: [kubernetes, gateway-api, envoy-gateway, kind, helm]
summary: Gateway API v1.6 promoted TCPRoute/UDPRoute to the Standard v1 channel in June 2026 and the current v1.7.1 standard-install CRDs no longer serve v1alpha2 at all — but Envoy Gateway v1.10.1's own Helm chart still bundles an older, experimental-channel CRD set that serves both, so its own TCP-routing docs (written in v1alpha2) still work today only because of that bundle, and pre-installing the newer standalone CRDs first — which this repo's own migration runbook calls "harmless" — actually breaks the Helm install outright with a field-ownership conflict.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (kubectl client v1.37.4, server v1.37.0) · Gateway API v1.7.1 standard-install.yaml applied directly from GitHub, then removed · Envoy Gateway v1.10.1 via `helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.1` (Helm v4.3.3) · nginx:1.27-alpine as the backend · Docker 29.4.2 · traffic verified through the Gateway's Service via `kubectl port-forward`, not a real external LoadBalancer or NodePort path — kind has no cloud load balancer, see Traps
verified: 2026-12-31
verifiability: partial
verifiability-note: Routing was proven end to end but through a port-forward to the Gateway's own ClusterIP-backed LoadBalancer Service, not through the NodePort or an actual external address — real cloud LB behaviour (the `<pending>` EXTERNAL-IP never resolving) stays unproven here.
duration: 30 min
risk: low
---

## Why this topic

[[topics]] lists "Platform networking — ingress, Gateway API, service mesh, DNS" explicitly. Gateway
API has three entries already in this repository — [[2026-08-07-gateway-api]],
[[ingress-nginx-to-gateway-api-migration]], and [[2026-11-19-ingress-nginx-retirement-gateway-api-migration]]
— and all three state the same rule about `TCPRoute`: it lives in the `experimental` channel, not
`standard`. That was true once. It stopped being true on **2026-06-30**, when **Gateway API v1.6.0**
shipped and promoted both `TCPRoute` and `UDPRoute` from the Experimental channel / `v1alpha2` to the
Standard channel / `gateway.networking.k8s.io/v1` (["Gateway API v1.6: TCPRoute and UDPRoute Graduate
to Standard", kubernetes.io blog, posted 2026-08-03](https://kubernetes.io/blog/2026/08/03/gateway-api-v1-6-release/)).
[[2026-08-07-gateway-api]] was written five weeks *after* that release and still states the old rule —
it was already stale the day it was written. The runbook was written 2026-12-02, almost half a year
after v1.6, and repeats the same claim.

The current upstream releases, checked directly against the GitHub releases API today rather than
assumed:

```bash
curl -s https://api.github.com/repos/kubernetes-sigs/gateway-api/releases/latest   # -> v1.7.1, published 2026-12-18T19:49:23Z
curl -s https://api.github.com/repos/envoyproxy/gateway/releases/latest           # -> v1.10.1, published 2026-12-10T04:33:45Z
```

Envoy Gateway is the controller this repository's own migration runbook already exercises twice
([[2026-11-19-ingress-nginx-retirement-gateway-api-migration]],
[[onprem-k8s-kubespray-envoy-gateway]]), so it's also the one whose *current* official docs were worth
checking against the *current* upstream Gateway API release — not just reading the kubernetes.io
announcement and assuming every controller caught up. [Envoy Gateway's own TCP-routing guide](https://gateway.envoyproxy.io/docs/tasks/traffic/tcp-routing/)
still shows `TCPRoute` at `apiVersion: gateway.networking.k8s.io/v1alpha2` today, six months after v1
became Standard. That gap between "what the spec says" and "what the controller's own docs still show"
is the actual topic.

## 30-minute lab

### 1. Cluster

```bash
kind create cluster --name gwapi-tcproute
kubectl wait --for=condition=Ready node --all --timeout=90s
```

### 2. Install the current Standard-channel CRDs directly, and check what TCPRoute actually serves

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.1/standard-install.yaml
kubectl get crd tcproutes.gateway.networking.k8s.io \
  -o jsonpath='{range .spec.versions[*]}{.name}{" served="}{.served}{" storage="}{.storage}{"\n"}{end}'
```

Observed:

```
v1 served=true storage=true
v1alpha2 served=false storage=false
```

`v1alpha2` isn't just deprecated here — the standalone v1.7.1 standard bundle doesn't serve it at all.
Applying the exact `v1alpha2` `TCPRoute` from Envoy Gateway's own current docs against these CRDs
confirms it:

```bash
kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1alpha2
kind: TCPRoute
metadata:
  name: tcp-app-test
spec:
  parentRefs:
  - name: tcp-gateway
    sectionName: foo
  rules:
  - backendRefs:
    - name: foo
      port: 3001
EOF
```

```
error: resource mapping not found for name: "tcp-app-test" namespace: "default" from "STDIN":
no matches for kind "TCPRoute" in version "gateway.networking.k8s.io/v1alpha2"
ensure CRDs are installed first
```

### 3. Install Envoy Gateway on top — and watch it fail

This repo's migration runbook calls the separate CRD step "harmless" for Envoy Gateway because the
chart "installs the CRDs itself... same CRDs, same channel." Tried it anyway, on top of the CRDs from
step 2:

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.1 -n envoy-gateway-system --create-namespace
```

```
Error: INSTALLATION FAILED: failed to install CRD crds/gatewayapi-crds.yaml: conflict occurred while
applying object /tcproutes.gateway.networking.k8s.io apiextensions.k8s.io/v1, Kind=CustomResourceDefinition:
Apply failed with 4 conflicts: conflicts with "kubectl-client-side-apply" using apiextensions.k8s.io/v1:
- .metadata.annotations.api-approved.kubernetes.io
- .metadata.annotations.gateway.networking.k8s.io/bundle-version
- .metadata.annotations.gateway.networking.k8s.io/channel
- .spec.versions
```

Not harmless, and not silent either — a loud install failure, not the "whichever source installed
first wins, silently" behaviour the runbook documents for the on-prem case. `kubectl apply`'s
client-side field manager and Helm's own CRD-install step fight over ownership of the same object.

### 4. Remove the standalone CRDs and let the chart own its own bundle

```bash
kubectl delete -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.1/standard-install.yaml
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.1 -n envoy-gateway-system --create-namespace
kubectl -n envoy-gateway-system rollout status deployment/envoy-gateway --timeout=180s
```

This succeeds. Pulling the chart apart shows why the doc example still works at all:

```bash
helm pull oci://docker.io/envoyproxy/gateway-helm --version v1.10.1 --untar
grep "gateway.networking.k8s.io/bundle-version\|gateway.networking.k8s.io/channel" \
  gateway-helm/charts/crds/crds/gatewayapi-crds.yaml | head -2
```

```
    gateway.networking.k8s.io/bundle-version: v1.6.1
    gateway.networking.k8s.io/channel: experimental
```

Envoy Gateway v1.10.1 bundles Gateway API **v1.6.1, experimental channel** — not the current v1.7.1
standard-only bundle. The experimental channel is a superset: its `TCPRoute` CRD serves both versions:

```
v1 served=true storage=true
v1alpha2 served=true storage=false
```

That's the real reason the official doc example hasn't broken — not because v1alpha2 is still fine
upstream, but because this controller's shipped CRDs haven't moved past the bundle that still serves it.

### 5. GatewayClass, Gateway, backend, and a v1 TCPRoute

```bash
kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
EOF
kubectl wait --for=condition=Accepted gatewayclass/eg --timeout=60s

kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: tcp-gateway
spec:
  gatewayClassName: eg
  listeners:
  - name: foo
    protocol: TCP
    port: 8088
    allowedRoutes:
      kinds:
      - kind: TCPRoute
EOF

kubectl create deployment tcp-backend --image=nginx:1.27-alpine
kubectl expose deployment tcp-backend --port=3001 --target-port=80
kubectl rollout status deployment/tcp-backend --timeout=90s

kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: TCPRoute
metadata:
  name: tcp-app-v1
spec:
  parentRefs:
  - name: tcp-gateway
    sectionName: foo
  rules:
  - backendRefs:
    - name: tcp-backend
      port: 3001
EOF
```

### Verify

```bash
kubectl get gateway tcp-gateway -o yaml
```

Observed — the **Gateway-level** `Programmed` condition is `False`:

```yaml
status:
  conditions:
  - message: The Gateway has been scheduled by Envoy Gateway
    reason: Accepted
    status: "True"
    type: Accepted
  - message: No addresses have been assigned to the Gateway
    reason: AddressNotAssigned
    status: "False"
    type: Programmed
  listeners:
  - attachedRoutes: 1
    conditions:
    - message: Sending translated listener configuration to the data plane
      reason: Programmed
      status: "True"
      type: Programmed
```

That top-level `Programmed: False` *looks* like a failure and is not one here — on kind, there's no
cloud load balancer to assign an address, so `AddressNotAssigned` is the expected shape, not a sign the
route failed to program. The **listener-level** `Programmed: True` is the condition that actually
reflects whether Envoy got the config; checking only the Gateway-level condition would read a correct
setup as broken.

Real traffic, through the TCPRoute, not just a config check:

```bash
kubectl -n envoy-gateway-system get svc -l gateway.envoyproxy.io/owning-gateway-name=tcp-gateway
kubectl -n envoy-gateway-system port-forward svc/envoy-default-tcp-gateway-<hash> 18088:8088 &
curl -s -o /dev/null -w "http_status=%{http_code}\n" http://127.0.0.1:18088/
```

```
http_status=200
```

(An actual `nginx` welcome-page body came back, confirmed by piping the same `curl` without
`-o /dev/null`.) The current, Standard-channel, `v1` `TCPRoute` works end to end against Envoy Gateway
v1.10.1, once the chart's own CRD bundle is what's installed.

**The deprecated `v1alpha2` TCPRoute also still works, right now, against this same controller** — a
second listener (`bar`, port 8089) and a `v1alpha2` TCPRoute routed to the same backend both came up
and served real `200`s. The only sign anything had moved on was a warning printed by `kubectl apply`
itself, not a failure:

```
Warning: The v1alpha2 version of TCPRoute has been deprecated and will be removed in a future release of the API. Please upgrade to v1.
```

**Deliberate failure, watched:** a `TCPRoute` pointed at a backend `Service` that doesn't exist:

```yaml
status:
  parents:
  - conditions:
    - message: Route is accepted
      reason: Accepted
      status: "True"
      type: Accepted
    - message: service default/does-not-exist not found
      reason: BackendNotFound
      status: "False"
      type: ResolvedRefs
```

`Accepted: True` on its own is a false pass here — the route is syntactically fine and still broken.
`ResolvedRefs` is the condition that actually catches a bad `backendRef`.

### Clean up

```bash
helm uninstall eg -n envoy-gateway-system
kind delete cluster --name gwapi-tcproute
rm -rf gateway-helm
```

## Traps

**Checking `Programmed` on the `Gateway` object itself, instead of on the listener, reads a healthy
kind lab as broken.** Without a cloud load balancer, the Gateway's own `Programmed` condition sits at
`False`/`AddressNotAssigned` forever, even though the listener underneath is fully programmed and
passing real traffic. [[2026-08-07-gateway-api]]'s own Verify step checks
`kubectl get gateway shared -o jsonpath='{.status.conditions[*].type}'` for `Programmed` without this
caveat — on NGINX Gateway Fabric with a `NodePort` Service and an `extraPortMappings` kind config it
apparently didn't hit this, but Envoy Gateway's default `LoadBalancer` Service type does.

**A Helm chart that "bundles its own CRDs" is not automatically on the same version as whatever you'd
install manually by following the latest upstream release page.** Envoy Gateway v1.10.1 — the current
release as of this run — still ships Gateway API v1.6.1 CRDs under the `experimental` channel label,
one minor behind the v1.7.1 `standard`-only bundle available upstream the same day. "Same CRDs, same
channel" is an assumption, not something to take for granted across a controller release and the
upstream spec release independently.

**Applying the newer standalone CRDs first does not fail silently — it fails loudly, and differently
from the failure mode this repo's existing runbook documents.** The runbook's existing "needs
confirmation" note describes an *already-installed-elsewhere* CRD surviving a Helm install untouched,
version mismatch and all. What actually happened here is the opposite direction and much noisier: Helm's
own CRD-install step refused to proceed at all, citing field-manager ownership conflicts with
`kubectl`'s prior apply. Two different failure shapes for two different orderings of the same two
actors.

## If we applied this here

[[2026-08-07-gateway-api]]'s Traps section ("`standard` carries GatewayClass, Gateway, and HTTPRoute;
`experimental` adds TCPRoute, TLSRoute, and others") and the matching line in
[[ingress-nginx-to-gateway-api-migration]] are both wrong as a blanket statement about the Gateway API
project today — `TCPRoute` moved to `standard` in v1.6 (2026-06-30). They are, by coincidence, still
*operationally* correct for the exact controller the migration runbook uses, only because Envoy Gateway
v1.10.1 hasn't bundled anything past the v1.6.1 experimental CRD set yet — so TCPRoute remains
reachable there under both channel labels regardless of which one is technically right upstream.

The runbook's CRD-install comparison table's claim that running the separate `kubectl kustomize`/apply
step is "harmless... dead weight" for Envoy Gateway is the line that's actually wrong today, not just
stale: it is only harmless if nobody runs it with a Gateway API release newer than what the chart
bundles. Pin the comparison table to "skip the separate step entirely for Envoy Gateway" rather than
"harmless to run anyway," and it stops being a trap waiting for whoever updates the Gateway API tag
next.

## Follow-ups

- [ ] Correct the CRD-channel claim in [[2026-08-07-gateway-api]]'s Traps section and the matching row
      in [[ingress-nginx-to-gateway-api-migration]] to name the Gateway API v1.6 TCPRoute/UDPRoute
      promotion, and change "harmless" to "skip this step for Envoy Gateway" 📅 2027-01-15

## Related

[[topics]] — why this topic was selected.
[[2026-08-07-gateway-api]] — states the now-superseded CRD-channel rule this lab tested against.
[[ingress-nginx-to-gateway-api-migration]] — the runbook whose "harmless" CRD-install claim this lab's step 3 directly contradicts.
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] and [[onprem-k8s-kubespray-envoy-gateway]] — this repository's other Envoy Gateway runs, both predating this version check.
