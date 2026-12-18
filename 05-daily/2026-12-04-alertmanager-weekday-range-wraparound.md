---
title: Topic of the day — Alertmanager 0.35.0 lets a weekday mute window wrap across the week, e.g. `friday:monday`
date: 2026-12-04
domain: daily
tags: [daily, incident-response]
stack: [alertmanager, prometheus, docker]
summary: Alertmanager 0.35.0 can finally express a weekend-spanning quiet window as one `weekdays: ["friday:monday"]` range — watched the same config hard-reject on 0.34.2 with "start day cannot be before end day", then watched it mute correctly on 0.35.0, and found that `/api/v2/alerts` shows `state: active, mutedBy: []` for an alert that was actually muted the whole time.
source: daily-topic
env: Docker 29.4.2 · prom/alertmanager:v0.34.2 (digest sha256:39d8bb3966c694a124428a3a88fbcffd40bd069129ecd47c059f8a3f17c55f3b) and prom/alertmanager:v0.35.0 (digest sha256:e638797febd034838eca8b98cdbd46f951e9bf7f178777aa8669167406a9946c) · python:3.13-slim (digest sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7) as a minimal webhook receiver
verified: 2026-12-04
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists Incident response — "on-call operations, postmortems, runbook automation" — in scope, and no daily topic in the last 30 days has touched it (the recent picks were networking, GitOps, observability, IaC, container orchestration and CI — see the stack list across `05-daily/`). [[slo-error-budget-burn-rate]] is the only document in this repository that wires Alertmanager at all, and its own `verifiability-note` says plainly: *"Alert routing, silences and on-call escalation are unexercised."* This topic closes a sliver of exactly that gap.

**Alertmanager v0.35.0, released 2026-11-09**, per its own changelog ([CHANGELOG.md at v0.35.0](https://github.com/prometheus/alertmanager/blob/v0.35.0/CHANGELOG.md), fetched 2026-12-04): *"[FEATURE] timeinterval: Allow weekday ranges to wrap around the end of the week, e.g. `friday:monday`. #5579"*. Before this, a `mute_time_intervals` weekday range could only be written `Begin <= End` within a Monday-first week — a weekend on-call quiet window (Friday evening through Monday morning) had no single-range way to say it; it needed splitting into `friday:friday` plus `saturday:sunday` plus `monday:monday`, or similar. The fix is one condition in `timeinterval.go`'s `ContainsTime`: a range where `Begin > End` now wraps instead of being treated as impossible. I confirmed this by reading the source directly, not just the changelog line — `timeinterval/timeinterval.go` at tag `v0.34.2` rejects `Begin > End` in `WeekdayRange.UnmarshalYAML` with `errors.New("start day cannot be before end day")`; the same function at `v0.35.0` drops that check, and `ContainsTime` grows an `else` branch: *"// A range where Begin > End wraps around the end of the week, e.g. friday:monday."*

This beat two other candidates found in the same search pass:

- **Grafana OnCall (OSS)** — a direct fit for "on-call operations," but the project was put into maintenance mode 2025-03-11 and the repository was archived 2026-03-24, with its Cloud-dependent SMS/phone/push notification paths cut off the same day ([Grafana OnCall maintenance-mode post](https://grafana.com/blog/grafana-oncall-maintenance-mode/)). There is no new feature to practise and self-hosting it today starts from a dead end — this is the "tool X is dead" shape `topics.md` excludes, not a lab.
- **Alertmanager 0.34.0's templatable route labels** (same project, earlier release, 2026-08-16) — real, but it changes how labels are written on a route, not a behavior a 30-minute lab can watch fail or pass; the weekday wraparound has a sharp, observable before/after.

## 30-minute lab

Everything here runs in plain Docker — no Kubernetes needed.

```bash
mkdir -p /tmp/am-weekday-lab && cd /tmp/am-weekday-lab
```

### 1. Write the configs

```yaml title="config-bad.yml"
route:
  receiver: default
  group_wait: 1s
  group_interval: 1s
  repeat_interval: 1h
  routes:
    - matchers:
        - alertname="WeekendPage"
      receiver: default
      mute_time_intervals:
        - weekend-window

receivers:
  - name: default

mute_time_intervals:
  - name: weekend-window
    time_intervals:
      - weekdays: ["friday:monday"]
```

```yaml title="config-good.yml"
route:
  receiver: default
  group_wait: 1s
  group_interval: 1s
  repeat_interval: 1h
  routes:
    - matchers:
        - alertname="WeekendPage"
      receiver: webhook
      mute_time_intervals:
        - weekend-window
    - matchers:
        - alertname="WeekdayPage"
      receiver: webhook
      mute_time_intervals:
        - weekday-window

receivers:
  - name: default
  - name: webhook
    webhook_configs:
      - url: http://am-webhook:8089/
        send_resolved: false

mute_time_intervals:
  - name: weekend-window
    time_intervals:
      - weekdays: ["friday:monday"]
  - name: weekday-window
    time_intervals:
      - weekdays: ["monday:wednesday"]
```

```python title="webhook.py"
import sys
import time
from http.server import BaseHTTPRequestHandler, HTTPServer


class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        body = self.rfile.read(length)
        print(f"POST {self.path} at {time.strftime('%Y-%m-%dT%H:%M:%SZ', time.gmtime())}: {body.decode()}", flush=True)
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"ok")

    def log_message(self, fmt, *args):
        pass


HTTPServer(("0.0.0.0", 8089), Handler).serve_forever()
```

`weekday-window` (`monday:wednesday`) deliberately does **not** include today. Today was Friday 2026-12-04 UTC when this ran (`date -u +%A`), so `WeekendPage` is inside its muted window and `WeekdayPage` is not — that difference is the whole test.

### 2. Watch the old version reject the config

```bash
docker run --rm --name am-bad \
  -v "$(pwd)/config-bad.yml:/etc/alertmanager/alertmanager.yml" \
  prom/alertmanager:v0.34.2 --config.file=/etc/alertmanager/alertmanager.yml
```

Observed, verbatim (process exits 1, never binds a port):

```
time=2026-12-04T10:35:14.990Z level=ERROR source=main.go:207 msg="alertmanager exited with error" err="error loading configuration file: start day cannot be before end day"
```

This is a cold-start failure — `alertmanager` never got as far as serving anything on 0.34.2 with this config. It does **not** show what a live `SIGHUP` reload does with the same bad config on an already-running 0.34.2 instance (Alertmanager's reload path can behave differently from its startup path); that's left open below.

### 3. Run the new version and a throwaway webhook receiver

```bash
docker network create am-lab

docker run -d --name am-webhook --network am-lab \
  -v "$(pwd):/app" -w /app python:3.13-slim python webhook.py

docker run -d --name am-new --network am-lab -p 9093:9093 \
  -v "$(pwd)/config-good.yml:/etc/alertmanager/alertmanager.yml" \
  prom/alertmanager:v0.35.0 --config.file=/etc/alertmanager/alertmanager.yml
```

Both start cleanly — `docker logs am-new` ends with `Listening on address=[::]:9093`, no config error.

### 4. Fire both alerts

```bash
curl -s -o /dev/null -w "WeekendPage POST status: %{http_code}\n" -XPOST localhost:9093/api/v2/alerts \
  -H 'Content-Type: application/json' \
  -d '[{"labels":{"alertname":"WeekendPage","severity":"critical"},"annotations":{"summary":"test weekend"}}]'

curl -s -o /dev/null -w "WeekdayPage POST status: %{http_code}\n" -XPOST localhost:9093/api/v2/alerts \
  -H 'Content-Type: application/json' \
  -d '[{"labels":{"alertname":"WeekdayPage","severity":"critical"},"annotations":{"summary":"test weekday"}}]'

sleep 8
```

### Verify

```bash
docker logs am-webhook
```

Observed, verbatim — only one POST ever arrives:

```
POST / at 2026-12-04T10:35:33Z: {"receiver":"webhook","status":"firing","alerts":[{"status":"firing","labels":{"alertname":"WeekdayPage","severity":"critical"},"annotations":{"summary":"test weekday"},"startsAt":"2026-12-04T10:35:30.652158937Z","endsAt":"0001-01-01T00:00:00Z","generatorURL":"","fingerprint":"6a1a0753a4ba0803"}],"notification_reason":"first notification","groupLabels":{},"commonLabels":{"alertname":"WeekdayPage","severity":"critical"},"commonAnnotations":{"summary":"test weekday"},"routeLabels":{},"externalURL":"http://8cd190c0b486:9093","version":"4","groupKey":"{}/{alertname=\"WeekdayPage\"}:{}","truncatedAlerts":0}
```

`WeekendPage` never shows up here — it was muted by `weekend-window` because today falls inside `friday:monday`. That absence is the property that actually matters, and it is also the thing the next check gets wrong.

```bash
curl -s localhost:9093/api/v2/alerts | python3 -c "
import json, sys
for a in json.load(sys.stdin):
    print(a['labels']['alertname'], a['status'])
"
```

Observed, verbatim:

```
WeekdayPage {'inhibitedBy': [], 'mutedBy': [], 'silencedBy': [], 'state': 'active'}
WeekendPage {'inhibitedBy': [], 'mutedBy': [], 'silencedBy': [], 'state': 'active'}
```

**This is the false pass.** `WeekendPage` was muted for the entire run — it never reached the webhook — but `/api/v2/alerts` reports `state: active` and `mutedBy: []` for it, identically to `WeekdayPage`, which fired normally. Anyone scripting a verification check against this endpoint's `status` field would see both alerts pass as "active" and conclude nothing was muted. The property that actually proves muting happened is the metric below, or the receiver's own delivery log.

```bash
curl -s localhost:9093/metrics | grep alertmanager_notifications_suppressed_total
```

Observed, verbatim:

```
alertmanager_notifications_suppressed_total{reason="mute_time_interval"} 14
```

Nonzero, with `reason="mute_time_interval"` — that counter, not `/api/v2/alerts`, is the property. (14, not 1, because `group_interval: 1s` made the dispatcher re-evaluate the still-firing `WeekendPage` group repeatedly during the 8-second wait — a real count, just inflated by an interval this short, which is itself worth knowing before copying these timings into a production config.)

### Clean up

```bash
docker rm -f am-new am-webhook
docker network rm am-lab
```

## Traps

**`/api/v2/alerts`'s `status.state` and `status.mutedBy` do not reflect `mute_time_intervals` suppression.** Both fields read identically for a muted alert and a delivered one in this run. `mutedBy` looks like exactly the field that should answer "was this muted," and it answers wrong. The only properties that showed the real difference were the receiver's own delivery log and `alertmanager_notifications_suppressed_total{reason="mute_time_interval"}`.

**A cold-start rejection is not the same proof as a reload rejection.** This lab only showed `alertmanager` refusing to *start* with the bad config. It says nothing about whether a running 0.34.2 instance that gets `SIGHUP`'d with the same bad config keeps serving its last-good config or also goes down — that's a different code path, untested here, and the gap that matters most before trusting this on a live on-call router.

**The wraparound only works inside a single `weekdays` entry.** `weekdays: ["friday:monday"]` wraps; the old split form `weekdays: ["friday", "saturday", "sunday", "monday"]` (four single-day entries) already worked before 0.35.0 and still does — this release adds a shorter way to write it, not a new capability that was previously impossible. Anyone already using the four-entry form has nothing to migrate for correctness, only for brevity.

## If we applied this here

[[slo-error-budget-burn-rate]]'s burn-rate alerts page on a fast/slow-burn PromQL rule with no time-of-day or day-of-week gating at all — which is correct for a paging alert, but that document's own gap was "routing, silences and on-call escalation unexercised," and this is the piece that would gate a *secondary* low-severity notification (not the page itself) to business hours. Wiring this for real would mean adding a `mute_time_intervals` block to that document's Alertmanager config and routing its webhook receiver through it — and, per the trap above, switching any verification there away from `/api/v2/alerts` status toward `alertmanager_notifications_suppressed_total`.

## Follow-ups

- [ ] Start Alertmanager 0.34.2 with a good config, then `docker kill -s HUP` it after swapping in the `friday:monday` config, and record whether it keeps serving the old config or exits 📅 2026-12-18

## Related

[[topics]] — why this topic was selected.
[[slo-error-budget-burn-rate]] — the only other Alertmanager document here, and the one whose stated gap this lab partially closes.
