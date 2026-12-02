---
title: Migrate one route from ingress-nginx to Gateway API
date: 2026-12-02
domain: runbook
tags: [networking, ingress, gateway-api, migration]
stack: [kubernetes, gateway-api, envoy-gateway, ingress-nginx, helm, kubectl]
summary: ingress-nginx is archived with no releases since 2026-03-19. Three separate labs in this repository have each stood up Gateway API against a different controller to replace it; this collects what they agree on, the one thing they genuinely disagree on, and the status checks that pass on a cluster serving nothing.
source: standardize
env:
verified:
verifiability: partial
verifiability-note: Every step below has run somewhere — kind, under two different controllers — or on an EC2-substituted on-prem cluster, under Envoy Gateway. It has never run end to end in this consolidated order on one cluster, and no document in this repository has cut live production traffic over during a real DNS change.
duration: 30–60 min per route
risk: medium
---

> ⚠️ This runbook was synthesized from [[2026-08-07-gateway-api]],
> [[2026-11-19-ingress-nginx-retirement-gateway-api-migration]],
> [[onprem-k8s-kubespray-envoy-gateway]] §6–8, and [[ingress-nginx-onprem]].
> Nobody has executed it in this order yet. Fill in `verified` after the first real run.

`kubernetes/ingress-nginx` is archived (confirmed against the GitHub API on 2026-11-19: `archived:
True`, last release `2026-03-19`) and the Kubernetes Steering and Security Response Committees have
named Gateway API as the direction, explicitly warning that "none of the available alternatives are
direct drop-in replacements." This repository has acted on that three times — once with NGINX Gateway
Fabric on kind, once with Envoy Gateway on kind, and once with Envoy Gateway on an on-prem-shaped
cluster — each time standing up `GatewayClass` + `Gateway` + `HTTPRoute` next to an existing Ingress
and moving one real route across. No single one of those three states the full procedure with abort
criteria and a rollback; this does.

## Which controller

Any Gateway API implementation works (NGINX Gateway Fabric, Envoy Gateway, Istio, Cilium, Traefik all
implement the same CRDs). This repository has exercised two, and they disagree on one load-bearing
step:

| | NGINX Gateway Fabric ([[2026-08-07-gateway-api]]) | Envoy Gateway ([[2026-11-19-ingress-nginx-retirement-gateway-api-migration]], [[onprem-k8s-kubespray-envoy-gateway]]) |
|---|---|---|
| Gateway API CRDs | **Separate step.** `kubectl kustomize ".../gateway-api/config/crd/standard?ref=<TAG>" \| kubectl apply -f -` before the controller, or every manifest fails with `no matches for kind "Gateway"` | **Bundled.** The Helm chart installs the CRDs itself — running the separate `kubectl kustomize` step anyway is harmless (same CRDs, same channel) but is dead weight |

**Needs confirmation:** if Gateway API CRDs are already present from another source — a platform
add-on, a previous controller, or (per [[onprem-k8s-kubespray-envoy-gateway]]) a kubespray
`gateway_api_enabled` play — Helm does **not** overwrite them. On that on-prem run,
`bundle-version` read the same value before and after installing Envoy Gateway's chart, which ships
its own copy: whichever source installed first wins, silently. Check which version is live before
installing a second source on top of it:

```bash
kubectl get crd gatewayclasses.gateway.networking.k8s.io -o jsonpath='{.metadata.labels}' | grep -o 'bundle-version[^,}]*'
```

This runbook assumes **one** CRD source. Pick it in Pre-check 2 below and do not install a second.

## Pre-checks

### 1. Inventory what the existing Ingress actually does

```bash
kubectl get ingress -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{"\t"}{.metadata.annotations}{"\n"}{end}'
```

Annotation-driven configuration (`nginx.ingress.kubernetes.io/*`) does not convert to Gateway API
automatically. The `ingress2gateway` tool exists, but per [[2026-08-07-gateway-api]]'s own
"If we applied this here" section, a human still has to read the diff. Read every annotation on the
route you are about to move before writing the `HTTPRoute` — a silently-dropped
`proxy-body-size` or `backend-protocol: GRPC` is the two traps named below, not a hypothetical one.

### 2. Decide the CRD source (see table above) and the controller

Install **one** Gateway API CRD source. If the controller's own chart bundles them (Envoy Gateway
does; confirm for any other controller before assuming it), skip the separate `kubectl apply` —
it is redundant, not wrong, but adds a second thing to keep in sync on upgrade.

```bash
kubectl get crd | grep gateway.networking.k8s.io
```

### 3. Communication

- Change ticket number
- Who is told, and when
- The old and new controllers run on **separate addresses** — the DNS cutover in Step 6 needs its own
  plan and is not implied by anything in Steps 1–5. [[2026-08-07-gateway-api]]'s own guidance: leave
  everything already behind ingress-nginx alone and migrate new services first; only move an existing
  one once the DNS plan above is written down.
- If the route carries production traffic through Argo Rollouts canaries, confirm its Gateway API
  traffic-routing support **before** this runbook, not during it — a mismatch there blocks the whole
  delivery pipeline.

## Execution

### Step 1 — Install the Gateway API CRDs, if the controller does not bundle them (reversible)

```bash
kubectl kustomize "https://github.com/kubernetes-sigs/gateway-api/config/crd/standard?ref=<GATEWAY_API_TAG>" | kubectl apply -f -
kubectl get crd | grep gateway
```

Pin `<GATEWAY_API_TAG>` — do not float `main`. **Mixing CRD channels is a real trap**:
`standard` carries `GatewayClass`/`Gateway`/`HTTPRoute`; `experimental` adds `TCPRoute`, `TLSRoute`
and others. A manifest copied from an `experimental` example against `standard` CRDs fails with an
unrecognised kind.

Rollback: `kubectl delete crd` for the three kinds above — **only if nothing else in the cluster
already depends on them.** Check `kubectl get gateway,httproute -A` first.

### Step 2 — Install the controller (reversible)

Envoy Gateway, the controller exercised twice in this repository:

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm --version <CHART_VERSION> \
  -n envoy-gateway-system --create-namespace --wait --timeout 6m
kubectl wait --timeout=5m -n envoy-gateway-system deployment/envoy-gateway --for=condition=Available
```

The chart ships no `GatewayClass` and no default way to get a real address:

```yaml title="gatewayclass.yaml"
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata: { name: eg }
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

```bash
kubectl apply -f gatewayclass.yaml
```

**Getting a real address depends on what the cluster already has**, and the three sources did this
three different ways:

- **MetalLB already in place** ([[metallb-l2-onprem]]) — do nothing extra. Keep `type: LoadBalancer`
  on the Gateway's generated Service and let MetalLB assign the address, the same as it does for
  ingress-nginx today.
- **On-prem, no MetalLB yet** ([[onprem-k8s-kubespray-envoy-gateway]]) — point the `GatewayClass` at
  an `EnvoyProxy` config that requests `NodePort` instead:

  ```yaml title="envoyproxy-nodeport.yaml"
  apiVersion: gateway.envoyproxy.io/v1alpha1
  kind: EnvoyProxy
  metadata: { name: nodeport, namespace: envoy-gateway-system }
  spec:
    provider: { type: Kubernetes, kubernetes: { envoyService: { type: NodePort } } }
  ```

  ```bash
  kubectl apply -f envoyproxy-nodeport.yaml
  kubectl patch gatewayclass eg --type=merge -p \
    '{"spec":{"parametersRef":{"group":"gateway.envoyproxy.io","kind":"EnvoyProxy","name":"nodeport","namespace":"envoy-gateway-system"}}}'
  ```
- **kind, testing only** ([[2026-11-19-ingress-nginx-retirement-gateway-api-migration]]) —
  leave the Service as `LoadBalancer` (it stays `PROGRAMMED: False`, see Step 4) and reach it with
  `kubectl port-forward`, the same escape hatch Envoy Gateway's own quickstart documents for exactly
  this case.

Rollback: `helm uninstall eg -n envoy-gateway-system`. Ingress traffic is unaffected — nothing has
been pointed at this controller yet.

### Step 3 — Translate the Ingress to Gateway + HTTPRoute (reversible)

The same backend, same host-routing intent, as the three CRDs instead of one:

```yaml title="gateway.yaml"
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: <GATEWAY_NAME>
  namespace: <NAMESPACE>
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same      # not `All` — see the namespace-boundary trap below
```

```yaml title="httproute.yaml"
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: <ROUTE_NAME>
  namespace: <NAMESPACE>
spec:
  parentRefs:
    - name: <GATEWAY_NAME>
  hostnames:
    - "<HOST>"
  rules:
    - matches:
        - path: { type: PathPrefix, value: <PATH> }
      backendRefs:
        - name: <SERVICE>
          port: <PORT>
```

```bash
kubectl apply -f gateway.yaml -f httproute.yaml
```

**If `<PATH>` is anything other than `/`, add a `URLRewrite` filter, or the backend 404s.**
`PathPrefix` matches a prefix — it does not strip it. [[onprem-k8s-kubespray-envoy-gateway]] §7 hit
this directly: an `HTTPRoute` for `/a` with no rewrite sent nginx a request for `/a`, and nginx
returned its own 404 **with an HTML body**. Add the filter:

```yaml
      filters:
        - type: URLRewrite
          urlRewrite: { path: { type: ReplacePrefixMatch, replacePrefixMatch: / } }
```

An unmatched route's 404 comes from the Gateway itself with an **empty** body. Same status code,
opposite meaning — see the check below.

### Step 4 — Verify wiring before sending it any real traffic

```bash
kubectl get gatewayclass <CLASS> -o jsonpath='{.status.conditions[*].type}{" "}{.status.conditions[*].status}{"\n"}'
kubectl get gateway <GATEWAY_NAME> -n <NAMESPACE>
kubectl get httproute <ROUTE_NAME> -n <NAMESPACE> -o jsonpath='{.status.parents[0].conditions[*].type}{" "}{.status.parents[0].conditions[*].status}{"\n"}'
```

Three independent conditions, and none of them substitutes for another:

- **`GatewayClass` `Accepted`** — `True` means a controller claimed it. `Unknown` (not `False`) with
  an epoch-zero `lastTransitionTime` and the message `Waiting for controller` means **no controller
  ever wrote a status** — the `controllerName` does not match anything running.
  `kubectl get gatewayclass | grep -v False` passes on this broken state, because the value really is
  `Unknown`.
- **`Gateway` `Programmed`** — `True` plus an address is the pass. On kind with no real
  `LoadBalancer` implementation, `False`/`AddressNotAssigned` is **expected**, not a failure — that
  is the state Step 2's port-forward path exists for. On a cluster that does have a working
  LoadBalancer or NodePort mechanism (MetalLB, the `EnvoyProxy` NodePort patch), `False` past a couple
  of minutes is real and means Step 2 is incomplete.
- **`HTTPRoute` `Accepted` and `ResolvedRefs`** — this is the condition that says the route itself is
  wired to a backend that exists. It is independent of the `Gateway`'s own `Programmed` status: one
  on-prem run showed `Gateway Programmed=False AddressNotAssigned` with `HTTPRoute
  Accepted=True ResolvedRefs=True` at the same time — the route was correct and simply had nowhere to
  be reached from yet. `ResolvedRefs=False` means the backend Service name or port is wrong; fix that
  before anything downstream of it is trustworthy.

### Step 5 — Test the route, from somewhere that isn't lying to you

```bash
curl -s -H "Host: <HOST>" http://<ADDRESS>/           # the real route
curl -s -o /dev/null -w '%{http_code}\n' -H "Host: wrong.example" http://<ADDRESS>/   # 404, empty body
```

**If the Gateway's Service is `externalTrafficPolicy: Local` and backed by NodePort, curl from a
node other than the one running the proxy pod, never from the node itself.** A node curling its own
NodePort succeeds with no local endpoint at all — locally-originated traffic skips what `Local`
filters — and passes regardless of whether the mechanism actually works. Find the right node with
`kubectl get pods -n envoy-gateway-system -o wide` and test a cross-node or off-cluster path instead.

**Re-test the upload size the old Ingress allowed — do not assume it carried over.**
[[ingress-nginx-onprem]] configured `proxy-body-size: 50m`, overriding nginx's 1 MiB default. Envoy's
connection buffer caps uploads at **1 MiB regardless of that setting** — a completely different
mechanism that happens to land on the same number as nginx's *default*, not as this cluster's
*configured* limit:

```bash
for sz in 900000 1048576 1100000; do
  head -c $sz /dev/zero > /tmp/b.bin
  curl -s -o /dev/null -w "$sz bytes -> %{http_code}\n" -H "Host: <HOST>" --data-binary @/tmp/b.bin http://<ADDRESS>/
done
```

Raising it is `BackendTrafficPolicy.spec.requestBuffer`
([reference](https://gateway.envoyproxy.io/docs/api/extension_types/#clienttrafficpolicyspec)) —
**not verified in any lab in this repository.** If the old Ingress relied on a `proxy-body-size`
larger than 1 MiB, uploads regress silently at migration unless this policy is applied and re-tested
before cutover.

**gRPC backends have no proven equivalent yet.** `nginx.ingress.kubernetes.io/backend-protocol:
"GRPC"` ([[ingress-nginx-onprem]], used by [[argocd-helm-ha-install]]) maps to a separate `GRPCRoute`
CRD. No lab in this repository has exercised it — do not migrate a gRPC-backed route on the strength
of this runbook alone.

### Step 6 — Cut DNS over (not reversible mid-propagation)

Point the host's DNS record (or `/etc/hosts` entry, for a lab) at the new controller's address instead
of the old one. The two controllers run on separate addresses throughout — nothing about Steps 1–5
touches the old ingress-nginx controller or its Ingress object.

Rollback: point the record back at the old address. Nothing was destroyed; the old `Ingress` object
and its controller are untouched.

### Step 7 — Retire the old Ingress object (reversible until this point)

Only after Step 5's checks pass **and** real traffic has been observed on the new route for a
reasonable soak period:

```bash
kubectl delete -f <old-ingress>.yaml
```

Rollback: `kubectl apply -f <old-ingress>.yaml` recreates it with the same spec, as long as the
backend Service it points at still exists.

## Abort criteria (any one of these — stop immediately)

- `GatewayClass` reads `Accepted=Unknown`, not `True` or `False`. No controller has claimed it;
  proceeding past this point verifies nothing.
- `HTTPRoute` reads `ResolvedRefs=False`. The backend is wrong; do not expose this route to real
  traffic.
- The only passing test in Step 5 was a same-node curl against a `Local`-policy NodePort/LoadBalancer
  Service. That is the documented false pass above, not a result.
- Step 5's upload-size re-test shows a smaller effective limit than the old Ingress allowed, and
  `BackendTrafficPolicy.requestBuffer` has not been applied and re-tested. Do not cut DNS over on an
  unverified regression.
- The route is gRPC-backed and `GRPCRoute` has not been proven against this controller.

## Verification checklist

Each of these is written to fail on the specific broken state the sources above actually observed.

- [ ] `GatewayClass` `Accepted=True` — not merely present in `kubectl get gatewayclass`, which shows a
      row whether or not a controller ever claimed it
- [ ] `Gateway` `Programmed=True` with a non-empty address, where the cluster has a real
      LoadBalancer/NodePort mechanism for it. On kind with none, `False`/`AddressNotAssigned` is the
      documented exception, not a pass — verify traffic through the port-forward path instead
- [ ] `HTTPRoute` `Accepted=True` and `ResolvedRefs=True`, read independently of the `Gateway`'s own
      status
- [ ] The real route returns the expected backend response, with the `Host` header set
- [ ] A wrong `Host` returns 404 with an **empty** body. An HTML-bodied 404 at this step means the
      request reached a backend on the wrong path, not that nothing matched
- [ ] If the route uses a path prefix other than `/`, the backend receives the rewritten path, not the
      original prefix — confirmed from the application log or response body, not just the status code
- [ ] The cross-node or off-cluster test passes, not only the same-node test, when
      `externalTrafficPolicy: Local` is in play
- [ ] The upload size the old Ingress permitted still succeeds against the new route, or the
      regression is recorded and accepted, not silently shipped
- [ ] DNS now resolves the host to the new controller's address, and the old controller's access log
      shows no new requests for it after the soak period

## Where this bit us

Collected from the three source labs; nothing below is hypothetical.

**CRDs without a controller accept anything and report `Unknown`, not `False`.**
[[onprem-k8s-kubespray-envoy-gateway]] created a `GatewayClass` naming a controller that did not
exist and got `Accepted=Unknown`, `Pending`, `lastTransitionTime: 1970-01-01T00:00:00Z` — not the
`False` a careless `grep -v True` would catch.

**`PathPrefix` does not strip the prefix.** Same document, §7: the first route for `/a` had no
`URLRewrite`, nginx received `/a` literally, and returned 404 with an HTML body — which looked exactly
like "nothing matched" until the body was read.

**A NodePort check with `externalTrafficPolicy: Local` passes on every node when curled from itself.**
Measured directly: curling a node's own NodePort returns `200` on all three nodes in a 3-node test
matrix, while only the node actually running the proxy pod serves traffic from anywhere else.

**Helm does not overwrite CRDs that already exist.** Installing Envoy Gateway's chart on a cluster
where kubespray had already installed Gateway API CRDs left `bundle-version` unchanged — the chart's
own copy of the CRDs was never applied, silently.

**`PROGRAMMED: False` on kind looks like a failure and is the expected state.**
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] — kind has no `LoadBalancer`
implementation, so the address never fills in regardless of whether the route itself works; the
`HTTPRoute`'s own `Accepted`/`ResolvedRefs` is the condition that actually answers "is this route
wired up."

**An oversized upload killed the whole test session, not just the one request.** Same document: a
body over the 1 MiB connection-buffer default got `413`, and the `port-forward` tunnel it was sent
through reset (`write: connection reset by peer`) — the next command needed a fresh port-forward, not
just a smaller payload.

## Follow-ups

- [ ] Run this procedure end to end, in this order, on one cluster, and set `verified`
- [ ] Apply `BackendTrafficPolicy.requestBuffer` above 1 MiB against a real route and confirm the
      upload that gets a 413 today succeeds — carried over from
      [[2026-11-19-ingress-nginx-retirement-gateway-api-migration]], still open
- [ ] Route a gRPC-backed service (the [[argocd-helm-ha-install]] path) through a `GRPCRoute` on
      Envoy Gateway and confirm it survives the migration
- [ ] Confirm Argo Rollouts' Gateway API traffic-routing support before moving a canary-managed route
      through this runbook — named as a precondition above, never checked against a real Rollout

## Related

[[ingress-nginx-onprem]] — the install this runbook migrates away from, and the source of the
upload-size and gRPC traps above.
[[2026-08-07-gateway-api]] — the first Gateway API lab in this repository, using NGINX Gateway Fabric;
the source of the CRD-channel and `allowedRoutes.from: All` traps.
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] — the second lab, using Envoy Gateway on
kind, and the source of the `PROGRAMMED: False`-is-expected and body-size findings.
[[onprem-k8s-kubespray-envoy-gateway]] — the only one of the three run outside kind, and the source of
the `URLRewrite`, CRD-ownership, and same-node-NodePort false-pass findings.
[[metallb-l2-onprem]] — supplies the real LoadBalancer address this runbook assumes where one is
available on-prem.
[[argocd-helm-ha-install]] — the gRPC-backed route this runbook explicitly does not yet cover.
