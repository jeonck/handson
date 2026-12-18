---
title: Topic of the day — Alertmanager 0.35.0 unifies silence-expiry boundary logic, and the fix is invisible to a black-box poll
date: 2026-12-17
domain: daily
tags: [daily, incident-response]
stack: [alertmanager, docker]
summary: Alertmanager 0.35.0 fixed a documented race where the silence store and the `/api/v2/silences` status endpoint could disagree about whether a silence was still muting right at its end time — tried to reproduce the disagreement on the pre-fix version with curl polling, and could not catch it, which is itself the trap worth writing down.
source: daily-topic
env: Docker 29.4.2 · prom/alertmanager:v0.34.2 (digest sha256:39d8bb3966c694a124428a3a88fbcffd40bd069129ecd47c059f8a3f17c55f3b) and prom/alertmanager:v0.35.1 (digest sha256:4e3d029e69c7f61dd53a2b31a3dc427a2b81736cffca185c0854075e07969e36)
verified: 2026-12-17
duration: 30–40 min
risk: low
---

## Why this topic

[[topics]] lists Incident response — "on-call operations, postmortems, runbook automation" — in scope, and nothing in the recent 30 days of [[05-daily]] material covers it dedicatedly (the closest neighbor, [[2026-12-04-alertmanager-weekday-range-wraparound]], already found a related bug: `/api/v2/alerts` reporting `state: active, mutedBy: []` for an alert that was actually muted by a weekday time interval the whole time). [[slo-error-budget-burn-rate]] names "alert routing, silences and on-call escalation" as explicitly unexercised in this repository — this is the first document to touch silences directly.

**Alertmanager v0.35.0 shipped 2026-11-09** ([releases](https://github.com/prometheus/alertmanager/releases)). Among its fixes, two PRs merged together:

- [#5665](https://github.com/prometheus/alertmanager/pull/5665) — *"Treat a silence as active when `starts_at <= at < ends_at`. Previously, the store treated it as active at exact `ends_at` while API status reported it as expired."* Applies the same boundary rule to queries, state counts, muting, expiration and updates, and makes extending an already-expired silence create a new ID while preserving the old expired record rather than mutating it.
- [#5666](https://github.com/prometheus/alertmanager/pull/5666) — each read or write of silences now uses a single evaluation time, instead of each code path calling its own `now()`.

That is a real, changelog-confirmed inconsistency between **the property that matters (is this alert actually suppressed right now)** and **the proxy people check instead (does the silence's API status say "expired")** — exactly the class of bug this repository tracks. Worth checking whether a lab can actually observe it.

## 30-minute lab

### 1. Pull both versions and start the pre-fix one

```bash
docker pull prom/alertmanager:v0.34.2
docker pull prom/alertmanager:v0.35.1

cat > alertmanager.yml <<'EOF'
route:
  receiver: 'null'
  group_wait: 1s
  group_interval: 1s
  repeat_interval: 1h
receivers:
  - name: 'null'
EOF

docker run -d --name am-old -p 9093:9093 \
  -v "$PWD/alertmanager.yml:/etc/alertmanager/alertmanager.yml" \
  prom/alertmanager:v0.34.2
```

### 2. Post an alert, then a silence ending 10 seconds out

```bash
NOW=$(date -u +%Y-%m-%dT%H:%M:%S.000Z)
curl -s -XPOST localhost:9093/api/v2/alerts -H 'Content-Type: application/json' -d '[{
  "labels":{"alertname":"LabTest","severity":"test"},
  "annotations":{"summary":"test"},
  "startsAt":"'"$NOW"'"
}]'

START=$(date -u +%Y-%m-%dT%H:%M:%S.000Z)
END=$(date -u -d "+10 seconds" +%Y-%m-%dT%H:%M:%S.000Z)
curl -s -XPOST localhost:9093/api/v2/silences -H 'Content-Type: application/json' -d '{
  "matchers":[{"name":"alertname","value":"LabTest","isRegex":false}],
  "startsAt":"'"$START"'",
  "endsAt":"'"$END"'",
  "createdBy":"lab",
  "comment":"boundary test"
}'
```

### 3. Poll the silence status and the alert's suppression state across the boundary

```bash
SID=<silenceID from step 2>
for i in $(seq 1 20); do
  curl -s "localhost:9093/api/v2/silences?filter=alertname%3DLabTest" \
    | python3 -c "import json,sys;d=json.load(sys.stdin);print('silence',[s['status']['state'] for s in d if s['id']=='$SID'][0])"
  curl -s localhost:9093/api/v2/alerts \
    | python3 -c "import json,sys;d=json.load(sys.stdin);print('alert',[a['status']['state'] for a in d if a['labels']['alertname']=='LabTest'][0])"
  sleep 0.3
done
```

Repeat steps 1–3 against `prom/alertmanager:v0.35.1` on a second port (`-p 9094:9093 --name am-new`) to compare.

### 4. Try to "extend" an already-expired silence

```bash
OLDSID=<an already-expired silence's id>
curl -s -XPOST localhost:9093/api/v2/silences -H 'Content-Type: application/json' -d '{
  "id": "'"$OLDSID"'",
  "matchers":[{"name":"alertname","value":"LabTest","isRegex":false}],
  "startsAt":"'"$(date -u +%Y-%m-%dT%H:%M:%S.000Z)"'",
  "endsAt":"'"$(date -u -d "+60 seconds" +%Y-%m-%dT%H:%M:%S.000Z)"'",
  "createdBy":"lab",
  "comment":"extend attempt"
}'
curl -s "localhost:9093/api/v2/silences?filter=alertname%3DLabTest" | python3 -m json.tool
```

### 5. Verify

Watched on both v0.34.2 and v0.35.1: polling every ~0.3s across the boundary, `silence` flips `active → expired` and `alert` flips `suppressed → active` in the **same poll tick**, on both versions. No disagreement between the two fields was observed at this resolution, on either version.

```
t=01:46:57.925 end-t=+0.11 silence=active  alert=suppressed
t=01:46:58.266 end-t=-0.23 silence=expired alert=active
```

The `alertmanager_silences{state=...}` gauge also matched the API's own count (`active 1`, `expired 1`) on `/metrics` after the test — this is the metric a dashboard would actually watch, and it agreed with both the silence-list endpoint and the alert-list endpoint every time it was checked.

**This is the expected-looking result that is actually the trap — see below.**

### Clean up

```bash
docker rm -f am-old am-new
rm alertmanager.yml
```

## Traps

**A pass here does not mean the pre-fix bug doesn't exist — it means this check cannot catch it.** PR #5665 describes the store and the API computing "is this silence still active" with two separate boundary comparisons; PR #5666 says each evaluation now shares a single timestamp instead of each code path calling its own `now()`. That means the inconsistency window, if it exists, is bounded by how far apart in wall-clock time the dispatcher's mute decision and the HTTP handler's status computation happen to land — not something a shell loop issuing one HTTP request per field, 300ms apart, has any chance of straddling. I ran the same test shape against the pre-fix binary (v0.34.2) and never saw the two fields disagree. That is not evidence the bug was absent in v0.34.2; it is evidence that external polling is the wrong tool to confirm or refute this specific fix. Anyone tempted to "verify the CVE/bugfix is real" by curling in a loop will get a clean, reassuring, and meaningless result either way.

**`GET /api/v2/silences/{id}` (plural, with an ID suffix) 404s** — `{"code":404,"message":"path ... was not found"}`. The per-ID lookup on this API version is singular: `GET /api/v2/silence/{id}`. The endpoint that actually returns a `status.state` field per silence is the list endpoint, `GET /api/v2/silences?filter=...`. Easy to lose ten minutes here if the plural form is assumed from the creation endpoint's path (`POST /api/v2/silences`, plural).

**Extending an already-expired silence by POSTing with the same `id` silently mints a new ID and leaves the old record untouched** — confirmed identically on both v0.34.2 and v0.35.1, so it is not new behavior introduced by this release (the PR's "preserves the expired record" note describes existing-and-kept behavior for this scenario, not a change observable here — my attempt landed well after expiry, not in the narrow "at or after end time" window the PR actually targets). Any runbook or chatops automation that tracks "the silence I created" by ID across a restart/renewal cycle will silently start tracking a different object the first time it tries to extend one that already expired, with no error to surface the drift.

## If we applied this here

[[slo-error-budget-burn-rate]] flags silences and on-call escalation as unexercised — this lab only closes the narrowest slice of that gap (lifecycle-boundary consistency of a single manually-created silence), not routing, grouping, or paging. [[2026-12-04-alertmanager-weekday-range-wraparound]] already found the same family of bug from the opposite direction (time-interval muting under-reported through `/api/v2/alerts`); the lesson repeats here: **`/api/v2/alerts`'s `status` block is the property that matters for "is this noisy right now," and the silence's own `status.state` is a proxy for it** — this lab found them agreeing at normal human timescales, but has no way to promise they agree inside a single request's processing window.

## Follow-ups

- [ ] Write a Go test (or find the upstream one referenced by #5665/#5666) that forces the store's and the API's evaluation clocks apart by more than a scheduler tick, to get a reproduction that external HTTP polling cannot 📅 2026-12-24

## Related

[[topics]] — why this topic was selected.
[[2026-12-04-alertmanager-weekday-range-wraparound]] — the same muting-vs-reporting mismatch pattern, found from the time-interval-mute side.
[[slo-error-budget-burn-rate]] — names silences and on-call escalation as the unexercised gap this lab partially closes.
