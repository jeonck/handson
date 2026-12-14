---
title: Topic of the day — Grafana Alloy 1.22's loki.enrich reaches public preview, and a stale duplicate inventory entry wins with no warning
date: 2026-12-14
domain: daily
tags: [daily, observability]
stack: [alloy, loki, docker]
summary: Grafana Alloy 1.22 promotes loki.enrich (log-to-inventory label enrichment) to public preview and makes target_to_log_match required — watched a clean single-match enrichment succeed, then watched a stale duplicate inventory entry silently override it with no error or warning anywhere, and watched an unmatched log pass through unenriched rather than erroring.
source: daily-topic
env: Docker 29.4.2 (containers only, no Kubernetes) · Grafana Alloy v1.22.1 and Loki 3.7.11, both run from their official images — no host binaries installed
verified: 2026-12-14
---

## Why this topic

[[topics]] lists "Observability — Prometheus, OpenTelemetry, Grafana, log pipelines, SLOs" as in
scope, and this repository already has [[grafana-correlate-three-signals]],
[[loki-logs-labels-and-cardinality]] and [[opentelemetry-tracing-two-services]] — Grafana Alloy
itself (Grafana's OpenTelemetry Collector distribution, the successor to Grafana Agent) has never
appeared in any document here:

```bash
grep -ril 'alloy\|grafana\|opentelemetry\|otel' --include='*.md' .
```

**Grafana Alloy v1.22.0 shipped 2026-11-12** —
[CHANGELOG.md at tag v1.22.0](https://raw.githubusercontent.com/grafana/alloy/v1.22.0/CHANGELOG.md),
confirmed by direct fetch rather than a secondary summary. The entries that matter here:

> Promote `loki.enrich` and `prometheus.enrich` to public preview. (#7597)
> Add multi-label matching to `loki.enrich`. (#7053)
>
> **Breaking changes:** Removes `target_match_label`, `logs_match_label` and `metrics_match_label`
> from `loki.enrich` and `prometheus.enrich`. The `target_to_log_match` and `target_to_metric_match`
> arguments are now required. (#7587)

Read plainly: before 1.22, these components matched a log (or metric) against exactly one inventory
label. Now they take a map of several label pairs that must *all* match — useful for telling two
hosts with the same IP on different VLANs apart — but the component's own documented behavior for
*duplicate* matches (a stale and a current inventory entry both claiming the same key) was worth
confirming for real rather than taking on faith, because it sits exactly on the kind of silent-wrong
output this repository exists to flag. [grafana/alloy v1.22.1 release
page](https://github.com/grafana/alloy/releases/tag/v1.22.1) is the patch actually run below
(2026-12-09, no changes to `loki.enrich` itself over 1.22.0).

Candidates dropped: **Terraform 1.13** has no December 2026 news — it was superseded by the 1.15/1.16
line over a year ago, so there is nothing current to write about. **GitHub Actions** has no dated
December 2026 changelog entry beyond a scheduled policy change (blocking `pull_request_target` by
default from 2026-12-02), which is an enforcement date on GitHub's platform, not something to run
in a 30-minute lab. **Argo Rollouts / Flagger Gateway API support** turned up nothing newer than
2022–2024 announcements. **Alertmanager silence automation** turned up only third-party blog posts
against the existing, unchanged v2 silence API — no project release to anchor a lab to.

## 30-minute lab

### 1. Loki, from the official single-binary quickstart

```bash
mkdir -p alloy-lab/loki-config alloy-lab/logs
cd alloy-lab
curl -fsSL "https://raw.githubusercontent.com/grafana/loki/v3.7.11/cmd/loki/loki-local-config.yaml" \
  -o loki-config/loki-local-config.yaml

docker network create alloy-lab-net
docker run -d --name loki --network alloy-lab-net -p 3100:3100 \
  -v "$PWD/loki-config":/mnt/config \
  grafana/loki:3.7.11 -config.file=/mnt/config/loki-local-config.yaml
```

Loki's ingester holds itself unready for ~15s after startup by design — wait for a real `200`, not a
fixed `sleep`:

```bash
until [ "$(curl -s -o /dev/null -w '%{http_code}' http://localhost:3100/ready)" = "200" ]; do sleep 2; done
```

### 2. Three log sources, one with a deliberately stale inventory entry

Three files simulate three hosts. `host-a` and `host-b` are clean; `host-c`'s IP was never added to
the inventory at all — both real traps below come from the `loki.enrich` config, not these files:

```bash
touch logs/host-a.log logs/host-b.log logs/host-c.log
```

```alloy title="config.alloy"
// host-a reports 10.0.0.5 — this IP has two inventory entries below (stale + current).
loki.source.file "host_a" {
  targets = [
    {__path__ = "/logs/host-a.log", source_ip = "10.0.0.5"},
  ]
  forward_to = [loki.enrich.default.receiver]
}

// host-b reports 10.0.0.6 — a single, clean inventory entry.
loki.source.file "host_b" {
  targets = [
    {__path__ = "/logs/host-b.log", source_ip = "10.0.0.6"},
  ]
  forward_to = [loki.enrich.default.receiver]
}

// host-c reports 10.0.0.7 — not present in the inventory at all.
loki.source.file "host_c" {
  targets = [
    {__path__ = "/logs/host-c.log", source_ip = "10.0.0.7"},
  ]
  forward_to = [loki.enrich.default.receiver]
}

loki.enrich "default" {
  targets = [
    // Stale entry: 10.0.0.5 used to be the dc1 web host. Never removed when the IP was reassigned.
    {source_ip = "10.0.0.5", site = "dc1", tier = "web"},
    {source_ip = "10.0.0.6", site = "dc1", tier = "db"},
    // Current entry: 10.0.0.5 was reassigned to a dc2 cache host.
    {source_ip = "10.0.0.5", site = "dc2", tier = "cache"},
  ]

  target_to_log_match = {
    source_ip = "source_ip",
  }

  labels_to_copy = ["site", "tier"]

  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

```bash
docker run -d --name alloy --network alloy-lab-net -p 12345:12345 \
  -v "$PWD/config.alloy":/etc/alloy/config.alloy \
  -v "$PWD/logs":/logs \
  grafana/alloy:v1.22.1 run --server.http.listen-addr=0.0.0.0:12345 \
  --stability.level=public-preview /etc/alloy/config.alloy
```

`loki.enrich` is public preview, not stable — `--stability.level=public-preview` is required or
Alloy refuses to load the component at all (documented in the [v1.22 `loki.enrich`
reference](https://grafana.com/docs/alloy/v1.22/reference/components/loki/loki.enrich/)).

```bash
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) host-a web request served" >> logs/host-a.log
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) host-b db query executed" >> logs/host-b.log
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) host-c unknown source, no inventory entry" >> logs/host-c.log
```

### Verify

```bash
for ip in 10.0.0.5 10.0.0.6 10.0.0.7; do
  curl -s -G http://localhost:3100/loki/api/v1/query_range \
    --data-urlencode "query={source_ip=\"$ip\"}" --data-urlencode 'limit=5' \
    --data-urlencode "start=$(date -u -d '-5 minutes' +%s)000000000" \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['data']['result'][0]['stream'])"
done
```

Observed, all three:

```
10.0.0.5: {'detected_level': 'unknown', 'filename': '/logs/host-a.log', 'service_name': 'unknown_service', 'site': 'dc2', 'source_ip': '10.0.0.5', 'tier': 'cache'}
10.0.0.6: {'detected_level': 'unknown', 'filename': '/logs/host-b.log', 'service_name': 'unknown_service', 'site': 'dc1', 'source_ip': '10.0.0.6', 'tier': 'db'}
10.0.0.7: {'detected_level': 'unknown', 'filename': '/logs/host-c.log', 'service_name': 'unknown_service', 'source_ip': '10.0.0.7'}
```

`host-b` (the single-match case) is the "it worked" line: `site=dc1, tier=db`, exactly the one
inventory entry for `10.0.0.6`. The other two lines are the two traps below — neither looks like a
failure, which is the problem.

### Clean up

```bash
docker rm -f loki alloy
docker network rm alloy-lab-net
cd .. && rm -rf alloy-lab
```

## Traps

**A stale duplicate inventory entry wins silently, and the winning output looks completely healthy.**
`host-a`'s log carries `source_ip=10.0.0.5`, which matches *two* entries in `loki.enrich`'s `targets`
list — the old one (`dc1`/`web`) and the new one (`dc2`/`cache`). The component's own docs say "the
last one in the `targets` list is used," and that is exactly what happened: `host-a` came out tagged
`site=dc2, tier=cache`, silently wrong if the reader expected `dc1`/`web`. `docker logs alloy` has
nothing — no warning, no error, not even at debug level — for the whole run:

```bash
docker logs alloy 2>&1 | grep -i 'warn\|error\|duplicate\|skip'
```

returned a single unrelated `memlimit` info line and nothing else. **This is the check that would
pass on a broken inventory**: a reviewer looking only at "did `host-a`'s log get a `site` and `tier`
label at all?" sees yes, ships it, and never learns the values came from the wrong entry. The actual
property to check is which entry won, not whether enrichment happened — and the only way to catch
that is to compare the output against the inventory list's *order*, since `loki.enrich` gives no
other signal. Target order in the real `discovery.http`/`discovery.relabel` case (the documented
example) comes from the discovery component and can reorder between refreshes, so this isn't a
one-time inventory-hygiene problem — it can flip which entry wins on a later reload with no config
change at all.

**An unmatched log is forwarded unchanged, not dropped and not errored.** `host-c`'s `10.0.0.7` has
no entry in `targets` at all; its stream kept only the labels it already had (`filename`,
`source_ip`) with no `site`/`tier` added, and no mention of it anywhere in Alloy's logs either. This
is the documented behavior ("Logs missing a match label, or with an empty value, are forwarded
unchanged") and it is the right call for logs, but a reader who expects a strict
allow/deny-list — where a log with no inventory entry would be dropped or flagged — will not get that
from this component; it degrades to "unenriched," not "rejected."

## If we applied this here

- None of [[grafana-correlate-three-signals]], [[loki-logs-labels-and-cardinality]] or
  [[opentelemetry-tracing-two-services]] runs Alloy today — they predate it or use a different
  collector — so this specific component doesn't land on anything running here yet.
- If Alloy's `loki.enrich` is ever adopted for tagging on-prem log streams by host inventory (the
  kind of lookup [[onprem-3node-kubeadm-ubuntu]]'s nodes would need), the inventory source feeding it
  has to de-duplicate on the match key before it reaches `targets` — this lab shows the component will
  not catch a duplicate for you, and order alone decides the outcome.

## Follow-ups

- [ ] Reproduce the same duplicate-target override using `discovery.http` + `discovery.relabel` (the
      documented real-world path) instead of a static `targets` literal, to confirm target order
      there is genuinely discovery-driven and not fixed by config order 📅 2026-12-28

## Related

[[grafana-correlate-three-signals]] — same Grafana/Loki stack, no Alloy yet.
[[loki-logs-labels-and-cardinality]] — the label-cardinality document this enrichment pattern feeds
labels into directly.
[[opentelemetry-tracing-two-services]] — same OpenTelemetry Collector lineage (Alloy embeds one),
different signal (traces, not logs).
[[topics]] — why this topic was selected.
