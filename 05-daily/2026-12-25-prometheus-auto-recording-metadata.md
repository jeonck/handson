---
title: Topic of the day — Prometheus 3.17's automatic recording-rule metadata deduces the wrong type the moment you aggregate
date: 2026-12-25
domain: daily
tags: [daily, observability]
stack: [prometheus, promql, docker]
summary: Prometheus 3.17.0's experimental auto-recording-metadata feature deduces a counter's type for a passthrough recording rule, then silently falls back to "gauge" the instant you wrap the same counter in sum() — confirmed with both cases queried live, plus the flag turned off to watch the deduction disappear entirely.
source: daily-topic
env: Docker 29.4.2 · prom/prometheus:v3.17.0 (official image, revision 09044a3c)
verified: 2026-12-25
duration: 25–30 min
risk: low
---

## Why this topic

[[topics]] lists "Observability — Prometheus, OpenTelemetry, Grafana, log pipelines, SLOs" in scope.
[[prometheus-instrument-and-query]] is this repository's only Prometheus document, and it stops at
instrumentation and three PromQL queries against raw scraped series — it never touches recording
rules or metric metadata. No document here mentions `auto-recording-metadata`, `__type__`, or
`__unit__`. Same tool, a genuinely different angle: what a recording rule's *output* claims to be,
not what a scrape target reports.

**Prometheus 3.17.0 was published 2026-12-10**, fifteen days before this was written
([release notes](https://github.com/prometheus/prometheus/releases)). Its changelog adds, verbatim:

> `[FEATURE] Rules: Add --enable-feature=auto-recording-metadata to automatically deduce series metadata for recording rules.` ([PR #20274](https://github.com/prometheus/prometheus/pull/20274))

This followed the PROM-103 proposal and ships alongside the `type-and-unit-labels` feature flag,
which is what turns the deduced `__type__`/`__unit__` into labels you can actually query — without
it, the deduction happens but there is nothing to look at.

Two other 3.17.0 features were found in the same release and dropped:

- **Bitwise PromQL operators (`bitand`, `bitor`, `bitxor`)** ([PR #19827](https://github.com/prometheus/prometheus/pull/19827)) — real and dated the same day, but it's a syntax addition with no failure mode to watch for; there's nothing to trap.
- **Unquoted Unicode and dotted metric names** ([PR #20169](https://github.com/prometheus/prometheus/pull/20169), [PR #20345](https://github.com/prometheus/prometheus/pull/20345)) — a display/parsing change, cosmetic for this repository's ASCII metric names.

The metadata-deduction feature won the slot because it changes what a recording rule's output
*claims about itself* without changing a single number in the result — exactly the kind of gap this
repository's "every check must be able to fail" rule exists for.

## 30-minute lab

### 1. A Prometheus that scrapes itself, with three recording rules over its own metrics

No separate app needed — `prometheus_http_requests_total` is a real counter Prometheus exposes about
itself, scraped from the moment it starts.

```yaml title="prometheus.yml"
global:
  scrape_interval: 5s
  evaluation_interval: 5s

rule_files:
  - rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]
```

```yaml title="rules.yml"
groups:
  - name: metadata-demo
    interval: 5s
    rules:
      - record: job:prometheus_http_requests:passthrough
        expr: prometheus_http_requests_total{job="prometheus"}

      - record: job:prometheus_http_requests:summed
        expr: sum by (handler) (prometheus_http_requests_total{job="prometheus"})

      - record: job:prometheus_http_requests:summed_typed
        expr: sum by (handler) (prometheus_http_requests_total{job="prometheus"})
        metadata:
          type: counter
          unit: requests
          help: Explicitly typed sum, metadata override wins over the fallback.
```

Source for the `metadata:` block's syntax and the override-wins rule:
[recording rules reference](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).

### 2. Run it with both flags the deduction needs

```bash
docker run -d --name promtest -p 9090:9090 -v "$(pwd)":/etc/prometheus \
  prom/prometheus:v3.17.0 \
  --config.file=/etc/prometheus/prometheus.yml \
  --enable-feature=auto-recording-metadata,type-and-unit-labels
```

`auto-recording-metadata` alone deduces the metadata but has nowhere to show it — the docs say it
must run "alongside" `metadata-wal-records` or `type-and-unit-labels`
([feature flags reference](https://prometheus.io/docs/prometheus/latest/feature_flags/)); only the
latter surfaces the result as a queryable label, so that's the one used here.

### Verify

```bash
sleep 15
curl -sS "http://localhost:9090/api/v1/query?query=job:prometheus_http_requests:passthrough" | jq '.data.result[0].metric'
curl -sS "http://localhost:9090/api/v1/query?query=job:prometheus_http_requests:summed" | jq '.data.result[0].metric'
curl -sS "http://localhost:9090/api/v1/query?query=job:prometheus_http_requests:summed_typed" | jq '.data.result[0].metric'
```

**Pass, observed:**

```
# passthrough — bare selector, schema preserved, type deduced correctly
{"__name__": "job:prometheus_http_requests:passthrough", "__type__": "counter",
 "code": "200", "handler": "/", "instance": "localhost:9090", "job": "prometheus"}

# summed — sum() by (handler), schema NOT preserved, falls back to gauge
{"__name__": "job:prometheus_http_requests:summed", "__type__": "gauge", "handler": "/"}

# summed_typed — same sum(), but explicit metadata: overrides the fallback
{"__name__": "job:prometheus_http_requests:summed_typed", "__type__": "counter",
 "__unit__": "requests", "handler": "/"}
```

`summed` and `summed_typed` run the *identical* PromQL expression. The only difference is a four-line
`metadata:` block, and it's the difference between a series that claims to be a `gauge` and one that
correctly claims `counter`. This is the pass case for "deduction happened" — it is also the false
pass this document exists to flag: a sum of a counter is still monotonically non-decreasing in any
normal case, and nothing about reading `__type__: gauge` on `summed` tells you that writing
`rate(job:prometheus_http_requests:summed[5m])` is still the right move, not `job:...:summed` itself.
`__type__` here reflects what the aggregation operator is allowed to prove, not what the data
actually is.

**Fail, observed (restarted the same config with `auto-recording-metadata` left off, `type-and-unit-labels` still on):**

```bash
docker rm -f promtest
docker run -d --name promtest-noauto -p 9091:9090 -v "$(pwd)":/etc/prometheus \
  prom/prometheus:v3.17.0 \
  --config.file=/etc/prometheus/prometheus.yml \
  --enable-feature=type-and-unit-labels
sleep 15
curl -sS "http://localhost:9091/api/v1/query?query=job:prometheus_http_requests:passthrough" | jq '.data.result[0].metric'
curl -sS "http://localhost:9091/api/v1/query?query=job:prometheus_http_requests:summed_typed" | jq '.data.result[0].metric'
```

```
# passthrough — no __type__ at all now, even though it's a bare selector of a counter
{"__name__": "job:prometheus_http_requests:passthrough",
 "code": "200", "handler": "/", "instance": "localhost:9090", "job": "prometheus"}

# summed_typed — unaffected, because explicit metadata: was never deduction
{"__name__": "job:prometheus_http_requests:summed_typed", "__type__": "counter",
 "__unit__": "requests", "handler": "/"}
```

Without `auto-recording-metadata`, `passthrough` loses `__type__` entirely rather than keeping
whatever the source series had — deduction is all-or-nothing per rule, not a label that rides along
for free once `type-and-unit-labels` is on. `summed_typed` is untouched, because it was never
deduced in the first place; it comes from the static `metadata:` block, which works with or without
the deduction flag.

### Clean up

```bash
docker rm -f promtest promtest-noauto
docker rmi prom/prometheus:v3.17.0
rm -f prometheus.yml rules.yml
```

Ran clean in this session — no leftover containers (`docker ps -a` empty afterward).

## Traps

**Aggregation breaks type deduction, even when the aggregation obviously preserves the semantics a
human would assign.** `sum by (handler) (counter_metric)` is still describing something that only
goes up, but the deduction rule only looks at whether the *expression shape* is on a fixed allow-list
— selectors, sorting, `topk`/`bottomk`/`limitk`/`limit_ratio`, scalar comparison filters, set
operators, and non-renaming `label_replace()`/`label_join()` — and aggregation operators are not on
it. Confirmed above: identical query, identical numbers, `gauge` without the four-line override.

**Turning the flag off doesn't leave the old behavior in place for rules that happened to work before
— it removes the label outright**, even from a rule (`passthrough`) that is exactly the kind of bare
selector the feature is supposed to handle best. A dashboard or alerting rule built to key off
`__type__="counter"` existing at all, rather than off a specific value, breaks the moment this
experimental flag is toggled off in a config rollback — and the rollback for an experimental feature
is exactly the kind of change that looks safe to revert.

**`metadata:` on a recording rule and automatic deduction are two unrelated code paths that happen to
write the same labels.** The static block works identically whether or not `auto-recording-metadata`
is enabled — it is not "deduction with a manual override," it is a separate, always-on mechanism that
deduction defers to when both are present. Worth knowing before assuming turning off the experimental
flag removes metadata from *every* recording rule in a rule file; it only removes the deduced half.

## If we applied this here

[[prometheus-instrument-and-query]]'s `orders_requests_total` counter and `orders_request_seconds`
histogram are exactly the kind of series this feature targets, but that document has no recording
rules at all yet — every query in it runs ad hoc against raw scraped series. The first recording rule
added there for real dashboard use (something like `sum by (endpoint) (rate(orders_requests_total[5m]))`)
would hit precisely the `sum()`-plus-`rate()` combination this lab shows losing its type to the
gauge fallback — both operators are off the schema-preserving list — so adopting this flag in that
document would mean deciding up front whether every rate-and-sum rule gets an explicit `metadata:`
block, or whether `__type__` on recording-rule output is simply not trusted for anything derived.

## Follow-ups

- [ ] Confirm whether `rate()` alone (no `sum()`) also falls back to gauge, or whether its output is
      specifically recognized as the rate-of-a-counter case 📅 2027-01-15

## Related

[[topics]] — why this topic was selected.
[[prometheus-instrument-and-query]] — the only other Prometheus document here, and the series this feature would apply to first.
