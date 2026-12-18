---
title: Grafana Assistant — build a lab with known answers, then grade what the Assistant writes
date: 2026-12-15
domain: install
tags: [observability, ai, promql, logql]
stack: [grafana, grafana-assistant, grafana-cloud, prometheus, loki]
summary: Deterministic traffic from a local Prometheus + Loki lab is pushed to a Grafana Cloud stack, so every number Grafana Assistant should find (10% 5xx, 33.3% on /checkout, 90% under 0.5 s) is known in advance; on one real run all seven prompts met their pass conditions, with one place where its own sentence disagreed with its own panel.
source: handson
env: macOS (Darwin 25.6.0, arm64) · Prometheus 3.14.0 · Loki (Homebrew build, reports no version) · Python 3.13.0 · Grafana Cloud trial stack with Grafana Assistant (the UI shows no Assistant version)
verified: 2026-12-18
verifiability: partial
verifiability-note: Local lab and ground-truth queries re-run 2026-12-18; the Cloud push and every Assistant result come from one run on 2026-12-15 (the token was deleted, so they were not repeated), and the Assistant is non-deterministic, so each pass is a single sample. Self-managed Assistant, Free-plan limits and saving the built dashboard were not exercised.
duration: 60–90 min
risk: low
---

> **Verified in two parts.** The local lab, the ground-truth queries and the wrong-query table ran on **2026-12-15
> and again on 2026-12-18** with the same results. Pushing to a Grafana Cloud stack and grading the Assistant
> ([Part 5](#part-5--what-grafana-assistant-did)) ran **once, on 2026-12-15**; the write-only token was deleted
> afterwards, so those parts were not repeated. The Assistant results are one sample of a non-deterministic
> system: they show the procedure works and where to look, not how often the Assistant is right.

Grafana Assistant is Grafana Cloud's built-in AI agent: you ask about telemetry in natural language and it
writes PromQL/LogQL, answers, and builds dashboards. The risk with a tool like that is a plausible-looking
query that returns the wrong number. So this guide inverts the usual order: build telemetry whose correct
answers you already know, push it to the stack, and only then ask the Assistant. A generated query is
"right" only if it reproduces the known value.

Out of scope: Alloy/OpenTelemetry collection, alerting, Kubernetes, self-managed Grafana as the Assistant host.

## Prerequisites

| Item | Check | Expected |
|---|---|---|
| Grafana Cloud stack with the Assistant | open the stack, top bar **Chat** | a chat panel opens; no terms screen blocked it on a trial stack |
| Permission to create a Cloud access policy | **Administration → Users and access → Cloud access policies** | a **Create access policy** button |
| Prometheus | `prometheus --version` | `3.14.0` |
| Loki | `loki -help 2>&1 \| grep wal-disk-full-threshold` | the flag is listed |
| Free ports | `lsof -nP -iTCP:3100,9090,8000 -sTCP:LISTEN` | no output |
| Free disk | `df -h .` | see the first trap below before ignoring this one |

```bash
brew install prometheus loki
mkdir -p ~/grafana-assistant-lab && cd ~/grafana-assistant-lab && chmod 700 .
mkdir -p data/prom data/loki logs
```

A local Grafana is not needed: the Cloud stack is the Grafana. (One was tried first; see the traps.)

## 1. Write the lab files

The traffic is deterministic on purpose. Every 0.5 s the app records exactly 10 requests — 5×`GET /orders` 200,
2×`POST /orders` 201, 2×`POST /checkout` 200, 1×`POST /checkout` 500 — so the 5xx share is exactly 0.1 overall
and exactly 1/3 on `/checkout`, regardless of window or start time.

```python title="shop_api.py"
"""Deterministic traffic generator: exposes /metrics and pushes logs to Loki.
Every 0.5 s it emits exactly 10 requests, so every ratio is known in advance."""
import base64, json, os, queue, threading, time, urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer

# Local Loki always; Cloud Loki too when CLOUD_LOKI_URL is set (user + token file via env).
TARGETS = [("http://127.0.0.1:3100/loki/api/v1/push", None)]
if os.environ.get("CLOUD_LOKI_URL"):
    tok = open(os.environ["CLOUD_TOKEN_FILE"]).read().strip()
    TARGETS.append((os.environ["CLOUD_LOKI_URL"],
                    base64.b64encode(f'{os.environ["CLOUD_LOKI_USER"]}:{tok}'.encode()).decode()))
BUCKETS = [0.1, 0.5, 1.0, 2.5]
# (method, route, status, count per cycle, duration seconds)
CYCLE = [
    ("GET",  "/orders",   "200", 5, 0.05),
    ("POST", "/orders",   "201", 2, 0.05),
    ("POST", "/checkout", "200", 2, 0.30),
    ("POST", "/checkout", "500", 1, 2.00),
]
lock = threading.Lock()
count = {}   # (method, route, status) -> n
hist = {}    # (route) -> [bucket counts..., +Inf], plus sum
hsum = {}

def record(m, r, s, n, d):
    with lock:
        count[(m, r, s)] = count.get((m, r, s), 0) + n
        b = hist.setdefault(r, [0] * (len(BUCKETS) + 1))
        for i, le in enumerate(BUCKETS):
            if d <= le: b[i] += n
        b[-1] += n
        hsum[r] = hsum.get(r, 0.0) + d * n

def push_logs():
    now = time.time_ns()
    streams, i = {}, 0
    for m, r, s, n, d in CYCLE:
        lvl = "error" if s.startswith("5") else "info"
        msg = "payment gateway timeout" if lvl == "error" else "request completed"
        for _ in range(n):
            line = f'method={m} route={r} status={s} duration_ms={int(d*1000)} msg="{msg}"'
            streams.setdefault(lvl, []).append([str(now + i), line]); i += 1
    body = {"streams": [{"stream": {"app": "shop-api", "level": l}, "values": v} for l, v in streams.items()]}
    for q in QUEUES: q.put(body)

def worker(url, auth, q):
    # One worker per target keeps each stream in order (Loki rejects out-of-order writes) and a
    # slow Cloud push must not slow the 0.5 s tick. Each push drains the whole queue into ONE
    # request: Cloud takes ~2 s per call, so one call per 0.5 s tick falls behind without bound.
    while True:
        bodies = [q.get()]
        while True:
            try: bodies.append(q.get_nowait())
            except queue.Empty: break
        merged = {}
        for b in bodies:
            for st in b["streams"]:
                merged.setdefault(json.dumps(st["stream"], sort_keys=True), {"stream": st["stream"], "values": []})["values"].extend(st["values"])
        hdr = {"Content-Type": "application/json"}
        if auth: hdr["Authorization"] = "Basic " + auth
        try: urllib.request.urlopen(urllib.request.Request(url, json.dumps({"streams": list(merged.values())}).encode(), hdr), timeout=10).read()
        except Exception as e: print("loki push failed:", url.split("/")[2], e, flush=True)

QUEUES = [queue.Queue(maxsize=200) for _ in TARGETS]   # ponytail: a full queue raises; fine for a lab
for (u, a), q in zip(TARGETS, QUEUES): threading.Thread(target=worker, args=(u, a, q), daemon=True).start()

def loop():
    while True:
        for m, r, s, n, d in CYCLE: record(m, r, s, n, d)
        push_logs()
        time.sleep(0.5)

class H(BaseHTTPRequestHandler):
    def log_message(self, *a): pass
    def do_GET(self):
        out = ["# TYPE http_requests_total counter"]
        with lock:
            for (m, r, s), n in sorted(count.items()):
                out.append(f'http_requests_total{{method="{m}",route="{r}",status="{s}"}} {n}')
            out.append("# TYPE http_request_duration_seconds histogram")
            for r, b in sorted(hist.items()):
                for le, v in zip(BUCKETS + ["+Inf"], b):
                    out.append(f'http_request_duration_seconds_bucket{{route="{r}",le="{le}"}} {v}')
                out.append(f'http_request_duration_seconds_sum{{route="{r}"}} {hsum[r]}')
                out.append(f'http_request_duration_seconds_count{{route="{r}"}} {b[-1]}')
        body = ("\n".join(out) + "\n").encode()
        self.send_response(200); self.send_header("Content-Type", "text/plain; version=0.0.4")
        self.send_header("Content-Length", str(len(body))); self.end_headers(); self.wfile.write(body)

threading.Thread(target=loop, daemon=True).start()
HTTPServer(("127.0.0.1", 8000), H).serve_forever()
```

```yaml title="loki.yaml"
auth_enabled: false
server:
  http_listen_port: 3100
  grpc_listen_port: 9096
common:
  instance_addr: 127.0.0.1
  path_prefix: ./data/loki
  storage:
    filesystem:
      chunks_directory: ./data/loki/chunks
      rules_directory: ./data/loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
analytics:
  reporting_enabled: false
```

```yaml title="prometheus.yml"
global:
  scrape_interval: 5s
  external_labels:
    lab: handson-assistant   # lets you tell these series from anything else in the stack
scrape_configs:
  - job_name: shop-api
    static_configs:
      - targets: ["127.0.0.1:8000"]
remote_write:
  - url: <PROM_PUSH_URL>      # ends in /api/prom/push
    basic_auth:
      username: "<PROM_INSTANCE_ID>"
      password_file: <LAB_DIR>/cloud-token
```

## 2. Get a write-only token and the four endpoint values

Create a policy that can only write metrics and logs, with a token that expires, and delete both when finished.

1. **Administration → Users and access → Cloud access policies → Create access policy.** Display name
   `handson-assistant-lab`; tick only **metrics: Write** and **logs: Write**. The **Name** field autofills from the
   display name — typing into it appends rather than replaces, so clear it first.
2. On the new policy, **Add token** (name `handson-lab-token`, expiry **30 days**, the shortest preset), then use the
   dialog's copy button. The token is shown once.
3. Save it from the clipboard without printing it, then empty the clipboard:

```bash
pbpaste | tr -d '\n' > ~/grafana-assistant-lab/cloud-token && chmod 600 ~/grafana-assistant-lab/cloud-token
printf 'bytes=%s prefix=%s\n' "$(wc -c < ~/grafana-assistant-lab/cloud-token | tr -d ' ')" "$(head -c 4 ~/grafana-assistant-lab/cloud-token)"
printf '' | pbcopy
```

Expected: `prefix=glc_` and a length around 160 bytes. Do not `cat` the file.

4. On grafana.com open **your org → your stack → Prometheus → Details** and **Loki → Details**. You need four values:
   the Prometheus push URL and its numeric username (instance ID), and the Loki push URL and its numeric user.
   The two IDs are different numbers, and neither is the stack ID.

## 3. Start the lab

Order matters: Loki first, because the app pushes logs to it from its first cycle.

```bash
cd ~/grafana-assistant-lab
nohup loki -config.file=loki.yaml -ingester.wal-disk-full-threshold=0.99 > logs/loki.log 2>&1 &
nohup prometheus --config.file=prometheus.yml --storage.tsdb.path=data/prom --web.listen-address=127.0.0.1:9090 > logs/prom.log 2>&1 &
until [ "$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:3100/ready)" = "200" ]; do sleep 2; done
CLOUD_LOKI_URL=<LOKI_PUSH_URL> CLOUD_LOKI_USER=<LOKI_USER_ID> CLOUD_TOKEN_FILE=$HOME/grafana-assistant-lab/cloud-token \
  nohup python3 -I shop_api.py > logs/app.log 2>&1 &
```

`<LOKI_PUSH_URL>` ends in `/loki/api/v1/push`. `-ingester.wal-disk-full-threshold=0.99` loosens a safety guard for a
lab that writes a few MB; the reason is in the first trap. Keep it off anywhere that matters.

Check that data reached the stack. In the stack's Explore, or from the browser console on the stack's own page:

```javascript
const q = u => fetch(`/api/datasources/proxy/uid/grafanacloud-prom/api/v1/query?query=${encodeURIComponent(u)}`).then(r => r.json());
(await q('sum by (route,status) (http_requests_total{lab="handson-assistant"})')).data.result
```

Expected after about a minute: four series — `/orders` 200 and 201, `/checkout` 200 and 500 — whose counts sit in
the ratio 5 : 2 : 2 : 1. Then wait about three minutes so a `[1m]` window is full. A stale or missing 500 series
means remote write is not arriving; check `logs/prom.log` for `401`/`403`.

## Part 4 — Ground truth

Run each query directly against the local backends. These are the queries a correct Assistant answer must be
equivalent to; they were also run against the Cloud datasources and returned the same ratios.

```bash title="truth.sh"
#!/usr/bin/env bash
# Ground truth: run each query the Assistant should produce, straight against the backends.
prom() { curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$1" | python3 -c 'import sys,json; r=json.load(sys.stdin)["data"]["result"]; print(*[ (x["metric"] or "{}", round(float(x["value"][1]),4)) for x in r], sep="\n")'; }
loki() { curl -s -G http://127.0.0.1:3100/loki/api/v1/query --data-urlencode "query=$1" | python3 -c 'import sys,json; r=json.load(sys.stdin)["data"]["result"]; print(*[ (x["metric"] or "{}", round(float(x["value"][1]),4)) for x in r], sep="\n")'; }
echo "P1 5xx share of all requests (expect 0.1)";        prom 'sum(rate(http_requests_total{status=~"5.."}[1m])) / sum(rate(http_requests_total[1m]))'
echo "P2 5xx share per route (expect /checkout 0.3333)"; prom 'sum by (route) (rate(http_requests_total{status=~"5.."}[1m])) / sum by (route) (rate(http_requests_total[1m]))'
echo "P3 requests per second (expect ~20)";              prom 'sum(rate(http_requests_total[1m]))'
echo "P4 share served within 0.5s (expect 0.9)";         prom 'sum(rate(http_request_duration_seconds_bucket{le="0.5"}[1m])) / sum(rate(http_request_duration_seconds_count[1m]))'
echo "L1 error lines in 1m (expect ~120 = 2/s)";         loki 'sum(count_over_time({app="shop-api",level="error"}[1m]))'
echo "L2 error share of all lines (expect 0.1)";         loki 'sum(count_over_time({app="shop-api",level="error"}[1m])) / sum(count_over_time({app="shop-api"}[1m]))'
echo "L3 lines per route (expect /orders 70%, /checkout 30% of the total)"; loki 'sum by (route) (count_over_time({app="shop-api"} | logfmt [1m]))'
```

```bash
./truth.sh
```

Output from the 2026-12-18 run (the 2026-12-15 run differed only in the totals: P3 `19.8131`, L1 `118`, L3 `354` / `826`):

```
P1 5xx share of all requests (expect 0.1)
('{}', 0.1)
P2 5xx share per route (expect /checkout 0.3333)
({'route': '/checkout'}, 0.3333)
P3 requests per second (expect ~20)
('{}', 19.8203)
P4 share served within 0.5s (expect 0.9)
('{}', 0.9)
L1 error lines in 1m (expect ~120 = 2/s)
('{}', 119.0)
L2 error share of all lines (expect 0.1)
('{}', 0.1)
L3 lines per route (expect /orders 70%, /checkout 30% of the total)
({'route': '/checkout'}, 357.0)
({'route': '/orders'}, 833.0)
```

Two outputs look slightly off and are not: P3 is `19.8203`, not `20`, and L1 is `119`, not `120`. The app's
`sleep(0.5)` runs after the work, so the tick is a touch slower than 0.5 s, and `rate()` and `count_over_time`
extrapolate to window edges. Expect roughly ±3% on totals. The **ratios** (P1, P2, P4, L2) are exact because
numerator and denominator come from the same samples. Grade ratios exactly and totals within 5%.

### The checks can fail — watched, not assumed

Each wrong query below is a mistake an LLM-written query plausibly makes; each returned a different number from
the right one in this lab (run against the local backends before the Assistant was involved).

| Question | Plausible wrong query | Returned | Correct | Why it is wrong |
|---|---|---|---|---|
| 5xx share overall | `sum(rate(http_requests_total{status="500"}[1m]))` | `1.9818` | `0.1` | a rate answering "what share" (`1.9634` on 2026-12-15; it moves with the window) |
| 5xx share overall | `avg(rate(http_requests_total{status=~"5.."}[1m]) / ignoring(status,method) group_left sum without(status,method)(rate(http_requests_total[1m])))` | `0.3333` | `0.1` | averages only the series that have 5xx, dropping the healthy 90% of traffic |
| error log lines | `sum(count_over_time({app="shop-api"} \|= "error" [1m]))` | `[]` (empty) | `119` | the error is the label `level="error"`; the text says `payment gateway timeout` and never contains "error" |

The last row is the dangerous one: an empty result reads as "no errors", a confident wrong answer.

## Part 5 — What Grafana Assistant did

Each prompt was typed into a **fresh conversation** (the **+** in the chat header) so earlier answers could not
help. Prompts gave no metric names, labels or datasource. The stack had other data in it, and the Assistant found
`http_requests_total` and the logs on its own ("Searched 2x–4x" before answering), choosing the stack's built-in
Prometheus and Loki datasources without asking. It defaulted to a **3-hour** window for ratios and said how much
history existed when that mattered.

| # | Prompt | What it produced | Verdict |
|---|---|---|---|
| A1 | What share of shop-api requests are 5xx? | `10%` from `sum(increase(http_requests_total{job="shop-api",status=~"5.."}[3h])) / sum(increase(http_requests_total{job="shop-api"}[3h]))` | **pass** — a share of two sums, not a rate |
| A2 | Which route has the highest error rate? | `/checkout` at `33.3%`; `/orders` at `0%` | **pass on the result.** The query text was not visible in the conversation, so this is graded on the number only |
| A3 | How many requests per second is shop-api serving? | `19.4 req/s` from `sum(rate(http_requests_total{job="shop-api"}[4m]))` | **pass.** The query is right; the value is 3% under 20 (the lab itself measured 19.8 locally), so the guide's original "within ~2%" was too tight and is now 5%. It also noted only ~11 minutes of history existed |
| A4 | What fraction of requests finish within 0.5 seconds? | `90%` overall, `/orders` `100%`, `/checkout` `66.7%`, from the `le="0.5"` bucket over `+Inf` | **pass** — `/checkout` is exactly 2 of its 3 requests |
| A5 | How many error log lines in the last minute? | prose said **113**, its result panel said **119**; filtered on `level="error"` | **pass on the pass condition, with a flaw** — see below |
| A6 | What is the error message in the shop-api logs, and which route does it come from? | `payment gateway timeout`, `POST /checkout`, quoting the actual line from `{service_name="shop-api", level="error"}` | **pass.** It added "points to a 2-second timeout when the service calls the payment gateway" — an inference from `duration_ms=2000`; nothing in this lab calls a gateway |
| A7 | Build a dashboard for shop-api showing request rate, error share and latency | a plan of 8 panels, then a built dashboard | **pass** — every panel query below matched when run by hand |

**A5's flaw is the reason this guide says to read the query.** The sentence and the panel came from the same
answer and differed by 6 lines. Both fall inside the 5% tolerance, so a grader who only compared totals would have
passed it and never noticed. Compare the number to the query it claims to come from.

### A7 in detail

The plan step has a **Preview** button. **Preview shows placeholder data** — each panel carried a *Sample data* badge
and read `1.34K req/s`, which has nothing to do with the stack. Only **Build** runs the real queries (the result
read `19.8 req/s` and `10%`). The built dashboard opened as **Unsaved**, and a search of saved dashboards found
nothing, so it persists only if someone presses Save. Each panel's query was read from the page's scene object and
evaluated by hand on the stack's Prometheus with the dashboard variables set to "all":

| Panel | Observed on hand evaluation | Expected from the lab | Match |
|---|---|---|---|
| Error share (5xx, range) | `0.1000` | `0.1` | yes |
| Error share by route | `/orders 0.0000`, `/checkout 0.3333` | same | yes — it appends `or ... * 0` so `/orders` shows 0 instead of vanishing |
| Requests by status | `200 11.95`, `201 3.41`, `500 1.71` | `14 : 4 : 2` | proportions yes; totals 15% low, see the lag trap |
| p50 latency | `0.0714` | `0.0714` | yes |
| p95 latency | `1.7500` | `1.75` | yes |
| p99 latency | `2.3500` | `2.35` | yes |
| p95 by route | `/checkout 2.275`, `/orders 0.095` | — | consistent |

The p95 of `1.75` s looks wrong because the slow requests take exactly 2.0 s. It is not: `histogram_quantile`
interpolates linearly inside the `(1, 2.5]` bucket. Where the expected output looks alarming, say so — this is that.

## Verification checklist

- [ ] `grep -c 'push failed' ~/grafana-assistant-lab/logs/app.log` prints `0` **and** `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:3100/ready` prints `200` — `/ready` alone is a false pass (WAL trap)
- [ ] `./truth.sh` prints `0.1` for P1 and L2, `0.9` for P4, and `/checkout 0.3333` for P2
- [ ] the wrong-query table reproduces: `1.98`-ish, `0.3333`, and `[]`
- [ ] on the stack, the newest `{app="shop-api"}` log entry is under ~10 s old (a growing lag means the batching trap below)
- [ ] the stack's `http_requests_total{lab="handson-assistant"}` has a `500` series whose count is 1/10 of the total
- [ ] A1–A7 each graded against the pass conditions by reading the generated query, not only the sentence
- [ ] after cleanup, the access policy is gone from the list, `cloud-token` is gone from disk, and nothing is listening on 3100/9090/8000

## Rollback

```bash
pkill -f "loki -config.file=loki.yaml"; pkill -f "prometheus --config.file=prometheus.yml"; pkill -f "shop_api.py"
rm -f ~/grafana-assistant-lab/cloud-token
rm -rf ~/grafana-assistant-lab
```

Then, in the stack, delete the `handson-assistant-lab` access policy (trash icon; this removes its tokens). Do not touch
other policies on the page — one existed already and was not part of this lab. What stays behind: the pushed series
(`lab="handson-assistant"`) and log lines (`app="shop-api"`) age out with the stack's retention, the Assistant
conversations stay in its history, and the unsaved dashboard was never created.

## Where this bit us

- **Loki accepted connections but refused every write: `Ingester is shutting down`.** The host disk was at 97%
  (14 GiB free of 460 GiB). Loki's WAL throttles writes above 90% disk use — the log line was
  `disk usage exceeded threshold, throttling writes usage_percent=97.06% threshold_percent=90.00%`. The app logged
  `loki push failed: HTTP Error 500` every cycle while `/ready` returned `200`. Fix used here:
  `-ingester.wal-disk-full-threshold=0.99`. The real fix is free disk.
- **`/ready` is not "ready to take writes".** Loki returned `503` at 6 s after start and `200` by about 18 s. The app does
  not retry, so start it only after `/ready` is `200` (the `until` loop above).
- **One Cloud push per tick cannot keep up, and nothing errors.** A Cloud push takes about 2 s; the first version pushed
  once per 0.5 s tick, sequentially to both targets. The loop slowed to ~4 req/s locally, and after separating the
  targets the Cloud side still fell behind: its newest entry was 80 s old while local Loki was current, and the app
  log stayed empty because every push returned 204. A hand-sent probe returned `204` in 1.92 s, which is what
  exposed it. The fix in `shop_api.py` is one queue and worker per target, each push draining the whole queue into a
  single request. A check that would have caught it: the age of the newest log line on the stack, not the app log.
- **Totals on the stack lag the local ones; ratios do not.** At the same moment local Prometheus showed 19.6 req/s and the
  stack showed 17.7, with every per-status rate low by the same 15%. Remote-write delivery trails the scrape, so the
  last seconds of a `[1m]` window are missing. Grade ratios exactly and totals loosely, or wait and re-query.
- **An empty LogQL result is not "no errors".** Filtering log text for `error` returned `[]` while the `level="error"`
  label matched 119 lines. The Assistant avoided this one, but a person reading its output could still be fooled by
  an empty panel.
- **Dashboard Preview is placeholder data** — see A7. Judging the Assistant's dashboard from the preview would have
  graded invented numbers.
- **A click can start an Assistant conversation.** On the Hosted Prometheus metrics connection page, clicking one of
  the "method" cards started a conversation from the Assistant's suggested prompt instead of selecting the card. It
  changed nothing in the stack, but it spends Assistant usage, which the trial limits.
- **Revocation is not instant.** Deleting the access policy warns that it can take up to 15 minutes. A probe about a
  minute after deleting still got `204`. The policy was deleted and the file removed from disk, but the token
  was not shown to be rejected; see the follow-ups.
- **Homebrew Grafana 13.2.0 has no Prometheus datasource.** Provisioning `type: prometheus` gave health
  `Plugin not registered`, and `/api/plugins?type=datasource` listed only `loki` of the two. This is why the procedure
  uses the Cloud stack as its Grafana. A catalog install was not tried.
- **`A="-s -u admin:pw"; curl $A ...` fails in zsh** with `option -s -u ...: is unknown`; zsh does not word-split the
  variable. Write the flags inline.

## Follow-ups

- [ ] Re-run A1–A7 several times on the same data and record how often each passes; this guide holds one sample
- [ ] Capture the query behind A2 (expand **Queries** or use **Open in Explore**); it was not visible in the transcript text
- [ ] Re-run once the trial ends, on the Free plan, and record the hard monthly-user and token limits the docs describe
- [ ] Try the Assistant from a self-managed Grafana 13.x connected to the same stack (the docs disagree on 13.0.0 vs 13.1.0)
- [ ] Confirm the deleted token is rejected after the 15-minute window
- [ ] Press Save on a built dashboard and record what the Assistant leaves in the stack
- [ ] Try the lab as Podman containers with pinned image tags, for readers without Homebrew

## Related

[[2026-08-11-prometheus-3-13-lts]] — an earlier Prometheus lab (not executed there); this one shares the `prometheus` stack
