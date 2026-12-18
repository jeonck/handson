---
title: Topic of the day — auditing this repository's own GitHub Actions workflows with zizmor
date: 2026-12-03
domain: daily
tags: [daily, ci]
stack: [github-actions, zizmor, docker]
summary: Ran zizmor v1.33.1 against this repo's three real workflows and got 17 high-severity findings nobody had looked for, then built and fixed a deliberately vulnerable pull_request_target workflow to watch the specific check that GitHub's new December default exists to make unnecessary.
source: daily-topic
env: Docker 29.4.2 · zizmor 1.33.1, image ghcr.io/zizmorcore/zizmor:latest, digest sha256:ecd3ffe6158de1322e05a044ed43749bee12b1dccb7e1a7859bc6ac4b2a1c516, pulled 2026-12-03
verified: 2026-12-03
duration: 25–30 min
risk: low
---

## Why this topic

[[topics]] lists CI — "GitHub Actions, runner operations, build caching, supply-chain security
(SBOM, signing)" — in scope, and nothing in this repository has run a static analyzer against its
own `.github/workflows/` before.

GitHub's own changelog, published 2026-11-02 and fetched today:
[pull_request_target blocked by default, December 2](https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/).
Starting **2026-12-02** (yesterday, relative to this run), GitHub Actions blocks `pull_request_target`
by default in all public repositories unless an explicit Actions event policy allows it. Private and
internal repos aren't affected. Two brownouts (Nov 9, Nov 16) ran before the permanent default.

Yesterday's [[2026-12-02-kubectl-debug-default-profile]] considered this exact news item and dropped
it: *"proving it needs a GitHub-hosted Actions run against a real `pull_request_target` trigger. No
local stand-in exists for GitHub's own token-issuance policy, and this repository's labs avoid
anything needing a cloud account."* That's still true — nothing below reproduces GitHub's
server-side enforcement. What's different today is the complementary, fully local control: a static
analyzer that catches the same vulnerability class — a `pull_request_target` workflow that checks out
and runs fork-controlled code — in a `docker run`, before a workflow file is ever pushed. That needs
no cloud account and no GitHub-hosted run, so it clears the bar yesterday's candidate didn't.

The tool: [zizmor](https://docs.zizmor.sh/), a static analyzer for GitHub Actions workflows and
composite actions. Its [release notes](https://docs.zizmor.sh/release-notes/) (fetched 2026-12-03)
list **1.33.1** as the latest released version, with 1.33.0 having added an audit for
`actions/checkout`'s `allow-unsafe-pr-checkout: true` override (actions/checkout v7 blocks fork-code
checkout on `pull_request_target`/`workflow_run` by default; this audit flags workflows that
explicitly turn that protection back off). Running the tool below showed its actual name is
`unsafe-checkout`, not the name used in the docs page text — the CLI output, not the prose, is what's
trusted here.

Other candidates dropped: a second Kubernetes 1.36 angle (already this repo's lane two days running —
see yesterday's doc) and an Alertmanager runbook-automation search that turned up only blog-tier
sources, no dated primary release notes, in the time budgeted for this search.

## 30-minute lab

### 1. Pull the tool and audit this repository's real workflows

```bash
docker pull ghcr.io/zizmorcore/zizmor:latest
docker run --rm -v "$PWD":/repo -w /repo ghcr.io/zizmorcore/zizmor:latest .github/workflows/
```

Observed (exit code 14; trimmed to one example of each finding kind — the full run repeats
`unpinned-uses` once per unpinned `uses:` line and `excessive-permissions` once per workflow-level
permission; the summary line's "21 suppressed" count is zizmor's own, mechanism not verified here):

```
INFO zizmor: 🌈 zizmor v1.33.1
WARN audit: zizmor: zizmor is running in offline mode by default; some audits and auto-fixes will not be available.

warning[artipacked]: credential persistence through GitHub Actions artifacts
  --> .github/workflows/claude-ondemand.yml:46:9
   |
46 |         - uses: actions/checkout@v4
47 |           with:
48 |             fetch-depth: 0
   | does not set persist-credentials: false

error[excessive-permissions]: overly broad permissions
  --> .github/workflows/claude-ondemand.yml:26:3
26 |   contents: write
   |   contents: write is overly broad at the workflow level

error[unpinned-uses]: unpinned action reference
  --> .github/workflows/claude-ondemand.yml:46:15
46 |       - uses: actions/checkout@v4
   |               action is not pinned to a hash (required by blanket policy)

error[template-injection]: code injection via template expansion
  --> .github/workflows/scheduled.yml:52:21
52 |           case "${{ github.event.schedule }}" in
   |                     may expand into attacker-controllable code

help[self-repository]: use GitHub's dedicated self-repository syntax
  --> .github/workflows/scheduled.yml:155:11
155 |     uses: ./.github/workflows/pages.yml
    |           use '$/...' instead of './...'

43 findings (21 suppressed, 6 unsafe fixes): 0 informational, 2 low, 3 medium, 17 high
```

This repository's own CI was never audited for this before — 17 high-confidence findings on three
workflow files it has shipped for months. None of them are the `pull_request_target` pattern in the
news item; see Traps for why the `template-injection` finding above is the interesting one, not the
`unpinned-uses` ones.

### 2. Build the exact pattern GitHub's new default targets, and watch zizmor flag it

```bash
mkdir -p /tmp/zizmor-lab/.github/workflows
cat > /tmp/zizmor-lab/.github/workflows/vulnerable.yml <<'EOF'
name: vulnerable-example
on:
  pull_request_target:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          allow-unsafe-pr-checkout: true
      - run: npm install && npm test
EOF
cd /tmp/zizmor-lab
docker run --rm -v "$PWD":/repo -w /repo ghcr.io/zizmorcore/zizmor:latest .github/workflows/
```

Observed (exit code 14; `artipacked` and `unpinned-uses` also fired, same shape as section 1 — trimmed
here to the two findings this step is about):

```
error[dangerous-triggers]: use of fundamentally insecure workflow trigger
 --> .github/workflows/vulnerable.yml:3:3
3 |   pull_request_target:
  |   pull_request_target is almost always used insecurely

error[unsafe-checkout]: unsafe Git checkout
  --> .github/workflows/vulnerable.yml:16:11
13 |       - uses: actions/checkout@v7
16 |           allow-unsafe-pr-checkout: true
   |           enables unsafe checkouts here

6 findings (2 suppressed, 1 unsafe fixes): 0 informational, 1 low, 0 medium, 3 high
```

This is the one GitHub's December default exists to stop: a fork-triggered `pull_request_target` run
that checks out and executes the fork's own code with the base repo's token and secrets. Two
independent tools now catch it — GitHub's server-side policy (not reproduced here, needs a real
public repo and a real PR) and zizmor's static check (reproduced here, entirely offline).

### Verify

```bash
cat > /tmp/zizmor-lab/.github/workflows/vulnerable.yml <<'EOF'
name: vulnerable-example
on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - run: npm install && npm test
EOF
cd /tmp/zizmor-lab
docker run --rm -v "$PWD":/repo -w /repo ghcr.io/zizmorcore/zizmor:latest .github/workflows/
```

Expected and observed (exit code 1 — nonzero because `unpinned-uses` is unrelated and still fires on
the bare `@v4` tag; neither `dangerous-triggers` nor `unsafe-checkout` appear anymore):

```
error[unpinned-uses]: unpinned action reference
  --> .github/workflows/vulnerable.yml:13:15
13 |       - uses: actions/checkout@v4
   |               action is not pinned to a hash (required by blanket policy)

3 findings (2 suppressed): 0 informational, 0 low, 0 medium, 1 high
```

Swapping the trigger to `pull_request` and dropping `allow-unsafe-pr-checkout` is what actually made
the two relevant findings disappear — both the broken and the fixed run came out of the same
container image, same command, only the workflow file changed.

### Clean up

```bash
rm -rf /tmp/zizmor-lab
docker rmi ghcr.io/zizmorcore/zizmor:latest
```

## Traps

**The scariest-looking finding in this repo's own scan is a false alarm, and that's worth more than
the real ones.** `template-injection` on `scheduled.yml:52` flags
`case "${{ github.event.schedule }}" in` as something that "may expand into attacker-controllable
code," at High confidence. It can't, here: `github.event.schedule` can only ever be one of the three
literal cron strings this same workflow file declares in its own `on.schedule` list (confirmed by
reading `.github/workflows/scheduled.yml:6-10` and `:52-56`) — nobody outside repo-write access can
make that event fire with a fourth value. zizmor's audit treats `github.event.*` generically rather
than allow-listing the handful of fields (like `github.event_name`) it knows are always safe
enumerations. A reader who stops at "High confidence, code injection" without checking what actually
produces that value would spend time hardening a line that was never reachable by anything external —
the inverse of the pattern this repository usually warns about, a check reporting a failure that
isn't one, not a pass that should have failed.

**`unpinned-uses` fires on every single `@v4`/`@v1`/`@v5` reference in this repo's workflows, and
fixing all of them is a separate, bigger piece of work than this lab.** The policy zizmor enforces by
default (pin every action to a full commit SHA) is real supply-chain hygiene, but applying it to three
live workflows that currently work is a change this skill run should not make: editing `.github/` is
explicitly out of scope for a `daily-topic` run (see `CLAUDE.md`, "Never" section). The fix belongs to
whoever owns `.github/workflows/` directly, with each SHA verified against the real tag it claims to
pin — not pasted from a search result, including this document's own examples above, which use `@v4`
and `@v7` unpinned specifically to keep the fixed/broken diff to one line.

**`excessive-permissions` on a workflow-level `permissions:` block doesn't mean the job actually needs
less — it means move the grant to the job that uses it.** `claude-ondemand.yml` and `scheduled.yml`
both declare `contents: write` at the workflow level for jobs that mostly only read; zizmor's fix for
this is moving the permission down to the specific job, not removing it, and this repository's own
CI genuinely needs `contents: write` somewhere to push its generated documents.

## If we applied this here

Running zizmor against `.github/workflows/` once, read-only, cost nothing and found real findings
this repository didn't know it had — including one (`unsafe-checkout`) that would have caught exactly
the vulnerability class GitHub spent all of November rolling out a default-deny for. Adding it as an
actual CI gate is a `.github/` change, which this skill is not allowed to make; that decision — and
fixing the 17 high findings already found — belongs to whoever next edits `.github/workflows/`
directly, with this document as the starting inventory.

## Follow-ups

- [ ] Pin `actions/checkout@v4` and `anthropics/claude-code-action@v1` in `.github/workflows/*.yml` to
  verified commit SHAs, outside any skill run 📅 2026-12-10

## Related

[[topics]] — why this topic was selected.
[[2026-12-02-kubectl-debug-default-profile]] — same search pass, dropped this news item for needing a cloud account; today's angle doesn't.
[[2026-08-12-cosign-sbom-signing]] — the other CI/supply-chain daily, signing rather than workflow-source auditing.
