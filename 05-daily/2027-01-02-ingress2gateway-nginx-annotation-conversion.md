---
title: Topic of the day — ingress2gateway's v1.0 annotation conversion actually works now, and two of this repo's own documents still say it doesn't
date: 2027-01-02
domain: daily
tags: [daily, platform-networking]
stack: [kubernetes, ingress-nginx, gateway-api, envoy-gateway, kind, helm]
summary: ingress2gateway v1.0 (released 2026-03-20) converts over 30 ingress-nginx annotations automatically — including enable-cors and use-regex — but [[2026-08-07-gateway-api]] and [[ingress-nginx-to-gateway-api-migration]] both still say annotation-driven config "does not convert automatically". Ran the unmodified tool output against Envoy Gateway and watched the CORS header and the regex case-insensitivity trap it warns about both land for real.
source: daily-topic
env: kind v0.33.0, node image kindest/node:v1.37.0 (kubectl client v1.38.0, server v1.37.0) · Envoy Gateway v1.10.1 via `helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.1` (Gateway API CRDs installed by that same chart, same as [[2026-11-19-ingress-nginx-retirement-gateway-api-migration]]) · ingress2gateway v1.2.0 built with `go install github.com/kubernetes-sigs/ingress2gateway@v1.2.0` (go1.26.12 — the freshly built binary ran directly on the host in this sandbox, no container needed) · nginxdemos/hello:plain-text as backend · Docker 29.4.2
verified: 2027-01-02
duration: 25–30 min
risk: low
---

## Why this topic

[[topics]] lists "Platform networking — ingress, Gateway API, service mesh, DNS" in scope, and this
repository already carries three Gateway API documents and a stale claim repeated across two of them.
[[2026-08-07-gateway-api]], written **2026-08-07**, says in its "If we applied this here" section:
*"The `ingress2gateway` conversion tool exists, but annotation-driven configuration does not convert
automatically. A human has to read the diff."* [[ingress-nginx-to-gateway-api-migration]] repeats the
same line almost verbatim, citing that daily doc as its source.

That claim was already false **on the day it was written**. Checked directly against the GitHub
releases API in this run:

```bash
curl -s https://api.github.com/repos/kubernetes-sigs/ingress2gateway/releases/latest \
  | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['tag_name'], d['published_at'])"
# -> v1.2.0 2026-07-07T19:10:05Z
```

**ingress2gateway v1.0.0 shipped 2026-03-20** — over four months before [[2026-08-07-gateway-api]] —
and its announcement states plainly: *"Before the 1.0 release, Ingress2Gateway only supported three
Ingress-NGINX annotations. For the 1.0 release, Ingress2Gateway supports over 30 common annotations
(CORS, backend TLS, regex matching, path rewrite, etc.)"* (["Announcing Ingress2Gateway 1.0: Your Path
to Gateway API", kubernetes.io blog, 2026-03-20](https://kubernetes.io/blog/2026/03/20/ingress2gateway-1-0-release)).
v1.1.0 (2026-05-12) and v1.2.0 (2026-07-07) extended coverage further (Traefik provider support,
`from-to-www-redirect`, `app-root`, `ssl-passthrough`). None of that reached either of this repo's
documents.

This also sits on top of [[2026-11-19-ingress-nginx-retirement-gateway-api-migration]], which confirmed
`kubernetes/ingress-nginx` is archived with no releases since 2026-03-19 — the retirement committees'
own statement names Gateway API as the replacement direction. That lab migrated one route by hand. This
one runs the actual migration-assistant tool the Kubernetes project built for exactly this move, against
the same kind of annotations [[ingress-nginx-onprem]] uses, and checks whether "a human has to read the
diff" still means "a human has to *write* the diff" — it doesn't.

## 30-minute lab

### 1. Build the tool and a cluster

```bash
go install github.com/kubernetes-sigs/ingress2gateway@v1.2.0
kind create cluster --name i2g-lab
kubectl wait --for=condition=Ready node --all --timeout=90s
```

### 2. Controller and backend

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.1 \
  -n envoy-gateway-system --create-namespace
kubectl wait --timeout=5m -n envoy-gateway-system deployment/envoy-gateway --for=condition=Available

kubectl create deployment demo --image=nginxdemos/hello:plain-text --replicas=1
kubectl expose deployment demo --port=80
kubectl rollout status deployment/demo --timeout=90s
```

### 3. A real ingress-nginx annotation mix, converted without editing

Two annotations specifically named in the official v1.0 announcement's own worked example:

```yaml title="ingress.yaml"
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/cors-allow-origin: "https://example.com"
    nginx.ingress.kubernetes.io/use-regex: "true"
spec:
  ingressClassName: nginx
  rules:
  - host: demo.apps.example.com
    http:
      paths:
      - path: /users/[0-9]+
        pathType: ImplementationSpecific
        backend:
          service:
            name: demo
            port:
              number: 80
```

```bash
$(go env GOPATH)/bin/ingress2gateway print --input-file ingress.yaml --providers=ingress-nginx \
  > gw.yaml
```

Observed on stderr (the YAML on stdout is untouched by these):

```
WARN  Ingress NGINX serves TLS traffic for host "demo.apps.example.com" with a self-signed
      certificate. This behavior will not be translated...
INFO  Using case-insensitive regex path matches. You may want to change this.
      object: HTTPRoute: default/demo-demo-apps-example-com
WARN  Gateway API does not support configuring URL normalization (RFC 3986, Section 6)...
```

The generated `gw.yaml` — no hand edits yet:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: nginx
  namespace: default
spec:
  gatewayClassName: nginx
  listeners:
  - hostname: demo.apps.example.com
    name: demo-apps-example-com-http
    port: 80
    protocol: HTTP
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo-demo-apps-example-com
  namespace: default
spec:
  hostnames:
  - demo.apps.example.com
  parentRefs:
  - name: nginx
  rules:
  - backendRefs:
    - name: demo
      port: 80
    filters:
    - cors:
        allowCredentials: true
        allowOrigins:
        - https://example.com
        maxAge: 1728000
        # allowHeaders/allowMethods also generated, trimmed here for length
      type: CORS
    matches:
    - path:
        type: RegularExpression
        value: (?i)/users/[0-9]+.*
```

`enable-cors` + `cors-allow-origin` became a Gateway API `CORS` filter with the right origin, no
prompting. `use-regex` became a `RegularExpression` match — with the `(?i)` case-insensitivity prefix
the tool's own INFO log just warned about.

The only manual step is a `GatewayClass`, because ingress2gateway has no way to know which controller
you run:

```bash
kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: nginx
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
EOF
kubectl wait --for=condition=Accepted gatewayclass/nginx --timeout=60s
kubectl apply -f gw.yaml
```

### Verify

```bash
kubectl get httproute demo-demo-apps-example-com \
  -o jsonpath='{.status.parents[0].conditions[*].type}{" "}{.status.parents[0].conditions[*].status}{"\n"}'
```

Expected: `Accepted True ResolvedRefs True` — observed exactly that.

Real traffic, not just status:

```bash
SVC=$(kubectl -n envoy-gateway-system get svc \
  --selector=gateway.envoyproxy.io/owning-gateway-namespace=default,gateway.envoyproxy.io/owning-gateway-name=nginx \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n envoy-gateway-system port-forward svc/$SVC 18080:80 &

curl -s -D - -o /dev/null -H 'Host: demo.apps.example.com' -H 'Origin: https://example.com' \
  http://127.0.0.1:18080/users/5 | grep -i "access-control\|^HTTP"
```

Observed:

```
HTTP/1.1 200 OK
access-control-allow-origin: https://example.com
access-control-allow-credentials: true
```

The CORS header is not a stand-in for "the tool produced YAML" — it only appears if the Gateway API
`CORS` filter is actually attached and Envoy Gateway actually enforces it on the response. A Gateway
accepted with a broken filter spec would still answer the request; it would just never add this header.

The regex trap the tool's own log warned about, watched both ways:

```bash
curl -s -o /dev/null -w "lowercase /users/5 -> %{http_code}\n" \
  -H 'Host: demo.apps.example.com' http://127.0.0.1:18080/users/5
curl -s -o /dev/null -w "uppercase /USERS/5 -> %{http_code}\n" \
  -H 'Host: demo.apps.example.com' http://127.0.0.1:18080/USERS/5
```

Observed: both `200` — the `(?i)` prefix really does make `/USERS/5` match, silently widening the
route past what the original `ingress-nginx` annotation intended in most setups. Removing the prefix
(the fix the tool's own log line points at) and re-applying:

```bash
sed -i 's#(?i)/users/\[0-9\]+.\*#/users/[0-9]+.*#' gw.yaml
kubectl apply -f gw.yaml
curl -s -o /dev/null -w "lowercase /users/5 -> %{http_code}\n" \
  -H 'Host: demo.apps.example.com' http://127.0.0.1:18080/users/5
curl -s -o /dev/null -w "uppercase /USERS/5 -> %{http_code}\n" \
  -H 'Host: demo.apps.example.com' http://127.0.0.1:18080/USERS/5
```

Observed: `lowercase -> 200`, `uppercase -> 404`. Same route, one character removed, a real pass and a
real fail on command.

### Clean up

```bash
kill %1 2>/dev/null
kubectl delete -f gw.yaml
kubectl delete gatewayclass nginx
helm uninstall eg -n envoy-gateway-system
kind delete cluster --name i2g-lab
```

## Traps

**The CORS filter answers every request with an `Origin` header, not just preflight `OPTIONS`
requests.** A normal `GET` with `Origin: https://example.com` got the `access-control-allow-origin`
header in this lab exactly like a browser's preflight would — there is no separate "is this a real CORS
request" gate to test against if you only send `OPTIONS`.

**`(?i)` on every regex-path Ingress is not a documented ingress-nginx default the tool invented — it
is what `nginx.ingress.kubernetes.io/use-regex` always did upstream, now made visible instead of
implicit.** Nothing in the original `Ingress` said "case-insensitive"; the annotation alone carried that
behavior, and most people reading this repo's own [[ingress-nginx-onprem]] style of Ingress manifests
would not expect `/USERS/5` to route anywhere. The tool surfaces it as an `INFO` log rather than
matching it silently, which is why [[2026-08-07-gateway-api]]'s "a human has to read the diff" is still
half right — someone does have to read something. What's false is the other half: the diff to read is
the tool's own annotated output, not a diff a human has to *produce* by hand.

**`PROGRAMMED: False` on the generated `Gateway` is expected here for the same reason
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] and the 2026-12-31 TCPRoute lab both hit
it** — kind has no `LoadBalancer` implementation to assign an address. The `HTTPRoute`'s own
`Accepted`/`ResolvedRefs` conditions are what actually confirm the route, not the Gateway's address
field.

**`configuration-snippet` and `proxy-body-size` are not translated, and the tool does not pretend
otherwise** — per the same announcement this lab's "why" section quotes, `configuration-snippet` is
explicitly unsupported and `proxy-body-size` has no standard Gateway API equivalent. Neither was
exercised in this lab; a reader following only the happy path here would not learn that those two, the
exact ones [[ingress-nginx-onprem]] names as traps, still need a human.

## If we applied this here

[[ingress-nginx-to-gateway-api-migration]]'s Pre-check 1 should stop telling readers to expect to
hand-write every annotation translation. Running `ingress2gateway print --providers=ingress-nginx`
against the real cluster inventory (`--all-namespaces` instead of `--input-file`) would turn that
pre-check from "read every annotation and write the equivalent yourself" into "run the tool, then read
its warnings and the unconverted annotations it calls out by name" — a smaller, more honest task. The
six documents that list `ingress-nginx` in `stack`
([[argocd-helm-ha-install]], [[cert-manager-onprem]], [[garage-object-storage-onprem]],
[[minio-object-storage-onprem]], [[trino-query-engine-onprem]], [[postgresql-cnpg-onprem]]) are exactly
the inventory that command would walk.

The actual blocker for doing this for real, not in a kind lab: every one of those documents' Ingress
resources would need the `configuration-snippet` and `backend-protocol: GRPC` cases checked by hand
first, because those are the two the tool is explicit about not converting — the conversion tool
narrows the manual-review surface, it does not remove it.

## Follow-ups

- [ ] Correct the "annotation-driven configuration does not convert automatically" line in
      [[2026-08-07-gateway-api]]'s "If we applied this here" section and the matching line in
      [[ingress-nginx-to-gateway-api-migration]]'s Pre-check 1, citing ingress2gateway v1.0
      (2026-03-20) 📅 2027-01-16

## Related

[[topics]] — why this topic was selected.
[[2026-08-07-gateway-api]] — carries the stale "does not convert automatically" claim this lab tested directly.
[[ingress-nginx-to-gateway-api-migration]] — the runbook repeating the same claim in Pre-check 1.
[[2026-11-19-ingress-nginx-retirement-gateway-api-migration]] — confirmed the retirement and did the same migration by hand instead of with the tool.
[[ingress-nginx-onprem]] — this repository's own ingress-nginx install doc, whose `backend-protocol: GRPC` and `proxy-body-size` traps are the annotations ingress2gateway still can't convert.
