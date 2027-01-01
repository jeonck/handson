---
title: Topic of the day — Trivy's new crypto scanner catches a weak key in table output and misses it completely in CycloneDX
date: 2027-01-01
domain: daily
tags: [daily, ci]
stack: [docker, trivy, openssl]
summary: Trivy v0.77.0's experimental --scanners crypto flags a 1024-bit RSA key and fails the build under --format table — the identical image, identical --exit-code 1, identical --severity filter, exits 0 under --format cyclonedx, because CycloneDX gets the full key inventory but none of the findings.
source: daily-topic
env: Docker 29.4.2 · aquasec/trivy:0.77.0, digest sha256:6c905f47039ccead7e05e9c452b9a880e02d5a410d7eb6b70fa71fd9f7f54a36 · alpine:3.22 (docker.io/library/alpine:3.22@sha256:49340b346798875b5592e5d420241f2f9cfba5f47e62ebb1446a1b34734e898f) as the base for both test images · openssl 3.5.10-r0 from Alpine 3.22's own repo
verified: 2027-01-01
duration: 25–30 min
risk: low
---

## Why this topic

[[topics]] lists CI — "GitHub Actions, runner operations, build caching, supply-chain security
(SBOM, signing)" — in scope. [[2026-08-12-cosign-sbom-signing]] is the only existing document here
that builds, signs, and scans a container image, and it never looks at the cryptographic *strength*
of what's inside the image — only at signing and SBOM attestation of the image as a whole. No
document in this repository mentions Trivy at all: a `grep -ri trivy` across every folder here
turned up nothing before this one.

**Trivy v0.77.0 shipped 2026-12-01** — confirmed directly against the GitHub API
(`api.github.com/repos/aquasecurity/trivy/releases`), one month before this run, not from a
third-party mirror. Its release-highlights discussion,
[discussion #11808](https://github.com/aquasecurity/trivy/discussions/11808), lists five new,
**experimental**, built-in "crypto" checks — `CRYPTO-0001` through `CRYPTO-0005` — covering
SHA-1-signed certificates, RSA keys under 2048 bits, weak EC curves, expired certificates, and
guessable EC private keys. None of Trivy's existing scanners (`vuln`, `misconfig`, `secret`) open a
`.pem`/`.key`/`.crt` file and judge the strength of what's actually inside it — this is new surface
area, not a rehash of something the tool already did. The official docs page for it
(`trivy.dev/docs/latest/guide/scanner/crypto/`) gave a command shape and a claim ("CycloneDX output
contains only the CBOM, no findings") but its own example output was explicitly marked as written to
match the documented structure, not captured — so nothing from that page is presented below as
observed; everything under "30-minute lab" was run against real images, today.

Candidates dropped:

- **cert-manager's own 1.19.1 RBAC fix** is already this repository's most recent CI-adjacent daily
  ([[2026-12-27-cert-manager-edit-clusterrole-challenge-rbac]]) — same certificate-issuance space, a
  different failure mode (who can request a cert, not how strong the cert's key is).
- **OpenTofu 1.14** was dropped — as of this run its own `CHANGELOG.md` on `main` still lists 1.14.0
  under "Unreleased." Nothing to verify yet; the latest actually-released OpenTofu is 1.13.14
  (28 Dec 2026), and this repository already has two 1.13 daily-topics
  ([[2026-12-01-opentofu-lint-flag]], [[2026-12-12-opentofu-convert-assume-functions]]).
- **GitHub Apps "workload federation"** (public preview, announced 2026-12-18) was dropped because
  proving it needs a live, org-owned GitHub App and a real Actions run against GitHub's own token
  endpoint — this repository's labs stay off anything needing a cloud account, and registering an App
  is a change to a real external account, not a throwaway lab.
- **Kubernetes 1.38** (released 2026-12-16) was dropped for every feature checked: no `kindest/node`
  image for v1.38 exists on Docker Hub as of this run (checked directly against the Docker Hub API,
  179 tags total, none above `v1.37.0`) — the same wall [[2026-12-28-kubectl-websocket-streaming-ga]]
  hit three days ago. Picking another 1.38 feature today would hit the identical, already-documented
  wall.

## 30-minute lab

### 1. Build a deliberately weak image

```bash
mkdir -p /tmp/trivy-crypto-lab && cd /tmp/trivy-crypto-lab
cat > Dockerfile.weak <<'EOF'
FROM alpine:3.22
RUN apk add --no-cache openssl
RUN mkdir -p /certs && \
    openssl genrsa -out /certs/weak-rsa1024.key 1024 && \
    openssl req -x509 -new -key /certs/weak-rsa1024.key -sha1 -days 3650 \
      -subj "/CN=legacy-weak" -out /certs/weak-rsa1024.crt
EOF
docker build -f Dockerfile.weak -t trivy-crypto-lab:weak .
```

A 1024-bit RSA key, self-signed with SHA-1 — both choices were common a decade ago and are exactly
what `CRYPTO-0001` (weak signature algorithm) and `CRYPTO-0002` (RSA key under 2048 bits) exist to
catch.

### 2. Scan it

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:0.77.0 image --scanners crypto --format table trivy-crypto-lab:weak
```

Observed (the two `INFO` lines are Trivy's own startup log, unedited):

```
2027-01-01T01:59:00Z	INFO	Detected OS	family="alpine" version="3.22.8"
2027-01-01T01:59:00Z	INFO	Number of language-specific files	num=0

Report Summary

┌───────────────────────────────────────┬────────┬────────┐
│                Target                 │  Type  │ Crypto │
├───────────────────────────────────────┼────────┼────────┤
│ trivy-crypto-lab:weak (alpine 3.22.8) │ alpine │   -    │
├───────────────────────────────────────┼────────┼────────┤
│ trivy-crypto-lab:weak                 │ crypto │   6    │
└───────────────────────────────────────┴────────┴────────┘
Legend:
- '-': Not scanned
- '0': Clean (no security findings detected)


trivy-crypto-lab:weak (crypto)
==============================
Total: 6 (UNKNOWN: 0, LOW: 0, MEDIUM: 4, HIGH: 2, CRITICAL: 0)

┌──────────┬─────────────┬───────────────────────────────────────────────┬───────────────────────────────────┬────────────────────────────────────────────────┐
│ Severity │   Rule ID   │                     Asset                     │               File                │                    Message                     │
├──────────┼─────────────┼───────────────────────────────────────────────┼───────────────────────────────────┼────────────────────────────────────────────────┤
│ HIGH     │ CRYPTO-0002 │ RSA-1024 public key                           │ certs/weak-rsa1024.crt            │ RSA key is 1024 bits, less than 2048           │
│          │             │                                               │                                   │ https://avd.aquasec.com/crypto/crypto-0002/    │
│          │             ├───────────────────────────────────────────────┼───────────────────────────────────┤                                                │
│          │             │ RSA-1024 private key (PKCS#8)                 │ certs/weak-rsa1024.key            │                                                │
│          │             │                                               │                                   │                                                │
├──────────┼─────────────┼───────────────────────────────────────────────┼───────────────────────────────────┼────────────────────────────────────────────────┤
│ MEDIUM   │ CRYPTO-0001 │ legacy-weak certificate                       │ certs/weak-rsa1024.crt            │ Certificate is signed with RSA-PKCS1-1.5-SHA-1 │
│          │             │                                               │                                   │ https://avd.aquasec.com/crypto/crypto-0001/    │
│          │             ├───────────────────────────────────────────────┼───────────────────────────────────┤                                                │
│          │             │ ACCVRAIZ1 certificate                         │ etc/ssl/certs/ca-certificates.crt │                                                │
│          │             │                                               │                                   │                                                │
│          │             ├───────────────────────────────────────────────┤                                   │                                                │
│          │             │ Certum Trusted Network CA certificate         │                                   │                                                │
│          │             │                                               │                                   │                                                │
│          │             ├───────────────────────────────────────────────┤                                   │                                                │
│          │             │ TWCA Root Certification Authority certificate │                                   │                                                │
│          │             │                                               │                                   │                                                │
└──────────┴─────────────┴───────────────────────────────────────────────┴───────────────────────────────────┴────────────────────────────────────────────────┘
```

**6 findings, but only 2 assets (the key and the cert) are ours.** The other 4 — `CRYPTO-0001` on
three root CAs inside `etc/ssl/certs/ca-certificates.crt` — are Alpine 3.22's own default trust
store, shipped by the base image, not by anything in this Dockerfile. Confirmed by scanning
`alpine:3.22` with nothing added:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:0.77.0 image --scanners crypto --format table alpine:3.22
```

Observed: `Total: 3 (... MEDIUM: 3 ...)` — the exact same three CA certificates, nothing else. Every
Alpine-based image this scanner ever looks at starts at 3, not 0.

### 3. Fix the weak key, rescan, watch the diff

```bash
cat > Dockerfile.strong <<'EOF'
FROM alpine:3.22
RUN apk add --no-cache openssl
RUN mkdir -p /certs && \
    openssl ecparam -name prime256v1 -genkey -noout -out /certs/strong-ecp256.key && \
    openssl req -x509 -new -key /certs/strong-ecp256.key -sha256 -days 3650 \
      -subj "/CN=modern-strong" -out /certs/strong-ecp256.crt
EOF
docker build -f Dockerfile.strong -t trivy-crypto-lab:strong .
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:0.77.0 image --scanners crypto --format table trivy-crypto-lab:strong
```

Observed: `Total: 3 (... MEDIUM: 3 ...)` — identical to the bare `alpine:3.22` baseline above. The
`CRYPTO-0002` HIGH finding is gone; only the three pre-existing CA certificates remain. Same tool,
same command, only the Dockerfile changed — this is the one pass observed here that was also watched
fail first, not assumed.

### Verify

A bare `Total: N` count, or a bare `--exit-code 1`, is the wrong check here — the baseline noise
(3 MEDIUM findings, on *every* Alpine image) means an unfiltered `--exit-code 1` never passes, fixed
key or not:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.77.0 \
  image --scanners crypto --format table --exit-code 1 trivy-crypto-lab:strong >/dev/null; echo $?
```

Observed: `1` — on the already-fixed image, because of the baseline CA certs, not because of
anything this lab introduced. The check that actually isolates *our* problem filters by severity:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.77.0 \
  image --scanners crypto --format table --exit-code 1 --severity HIGH,CRITICAL \
  trivy-crypto-lab:weak >/dev/null; echo "weak: $?"
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.77.0 \
  image --scanners crypto --format table --exit-code 1 --severity HIGH,CRITICAL \
  trivy-crypto-lab:strong >/dev/null; echo "strong: $?"
```

Observed: `weak: 1`, `strong: 0`. Watched both ways, same command, only the image changed — the
baseline's own CA certs are MEDIUM, so they never trip a `--severity HIGH,CRITICAL` gate; the key
that's actually our problem is HIGH, so it does.

### Clean up

```bash
docker rmi trivy-crypto-lab:weak trivy-crypto-lab:strong aquasec/trivy:0.77.0
rm -rf /tmp/trivy-crypto-lab
```

## Traps

**The exact check from "Verify" above passes silently under `--format cyclonedx`, with the identical
weak key present.** Same image, same `--severity HIGH,CRITICAL --exit-code 1`, only the `--format`
flag changed:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.77.0 \
  image --scanners crypto --format cyclonedx --exit-code 1 --severity HIGH,CRITICAL \
  --output /tmp/weak.cdx.json trivy-crypto-lab:weak; echo $?
```

Observed: `0`. Inspecting `/tmp/weak.cdx.json` shows why: the CycloneDX BOM has a `vulnerabilities`
key — and it is `[]`, empty, every time, for this scanner. The weak key is not hidden from the
*inventory*: `components` lists `"name": "RSA-1024 public key"` and `"name": "RSA-1024 private key"`
with `"size": 1024` right there in `cryptoProperties`, fingerprinted and located at
`certs/weak-rsa1024.key`. The asset is fully described. The finding that the asset is weak simply
never reaches CycloneDX's `vulnerabilities` array — only `--format table` and `--format json`
carry it. A pipeline that generates a CycloneDX SBOM as its compliance artifact, and gates on that
artifact's exit code or its vulnerability count, will ship the 1024-bit key clean every time,
even though the evidence it would need to catch it was sitting unused in the same file.

**This repository's own [[2026-08-12-cosign-sbom-signing]] lab generates and verifies an SPDX SBOM
for supply-chain attestation — exactly the kind of pipeline this gap would sit inside undetected.**
That lab never ran Trivy's crypto scanner and had no weak key to find; the connection here is the
failure mode, not a specific finding: "the SBOM step ran and the pipeline stayed green" proves
nothing about the cryptographic strength of what got attested, because the format that is usually the
one checked into a release is the one format this scanner doesn't report through.

**Building the weak key inside a multi-stage Dockerfile and only copying the image name into a scan
step is not enough** — Trivy scans the image's filesystem layers, so a weak key generated in an
earlier `FROM` stage and never `COPY`'d into the final image is invisible to this scanner, same as it
would be to anyone else inspecting the shipped image. That's correct behavior, not a bug, but it's
easy to build a "fixed" multi-stage image that actually just moved the weak key out of view rather
than out of existence, if the key is regenerated at every build without ever checking whether an old
one leaked into an earlier layer still present on disk.

## If we applied this here

None of this repository's Dockerfiles ([[2026-08-12-cosign-sbom-signing]]'s signing lab, or any install guide
that builds a custom image) currently generate or ship a private key inside the image — grep across
`01-install/`, `02-runbook/`, and `05-daily/` for `openssl genrsa` or `BEGIN PRIVATE KEY` turns up
only this document. The more relevant tie-in is **cert-manager**, which this repository already runs
in [[cert-manager-onprem]] and several Longhorn/ingress guides — cert-manager issues certificates at
runtime inside the cluster, not baked into an image, so this specific scanner (`trivy image`, layers
only) has nothing to look at there; scanning a live cluster's issued certificates would need a
different tool or a different Trivy target entirely, not demonstrated here.

## Follow-ups

- [ ] Confirm whether `trivy fs` or `trivy repo` (not `trivy image`) can also run the `crypto`
      scanner against loose `.pem`/`.key` files outside a container — the official docs page said
      only `trivy image` is supported, but that page's own example output was unverified, so the
      restriction itself hasn't been tested directly here 📅 2027-01-15

## Related

[[topics]] — why this topic was selected.
[[2026-08-12-cosign-sbom-signing]] — the other CI/supply-chain daily in this repo; SBOM attestation and signing, not scanned for cryptographic strength until today.
[[2026-12-03-zizmor-github-actions-audit]] — same CI area, same "the tool has a documented blind spot, find it by hand" shape, different layer of the stack (workflow source vs. shipped key material).
