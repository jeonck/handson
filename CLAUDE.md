# handson — DevOps hands-on experience repository

Markdown + Git + Claude. The entire state of this repository is `.md` files. No database, no server.

There is one goal — **record what you hit once so the next person can reproduce it exactly.** Not a retrospective; an executable document.

## Language

**Everything in this repository is written in English** — documents, frontmatter, templates, skill instructions, and the site. Field notes may arrive in any language; the document produced from them is English. The site is published for an English-reading audience.

**One exception: `aws/ko/`.** The AWS site has a Korean edition, `aws/ko/`, reachable from a toggle in the page header. It is a
**translation**, never a source: the English document in `aws/` is written and verified first, and the Korean file is its twin
with the same filename. Frontmatter values that are facts (`verified`, `risk`, `stack`, `tags`) stay identical; the prose fields
(`title`, `summary`, `verifiability-note`) are translated. Code blocks are copied byte for byte, never retyped.

## Folder convention

| Folder | Purpose | When to use |
|---|---|---|
| `00-inbox/` | Unsorted field notes | When classification is unclear, park it here |
| `01-install/` | Install guides | Follow it on an empty environment and it comes up |
| `02-runbook/` | Runbooks | The order that makes repeated work come out the same |
| `03-troubleshoot/` | Troubleshooting guides | Branching from symptom down to cause |
| `04-reference/` | Reference | Tool comparisons, config rationale, topic scope |
| `05-daily/` | Daily | Topic of the day, weekly reviews |
| `06-archive/` | Archive | Retired procedures — moved here, never deleted |
| `07-templates/` | Templates | Starting points for new documents (not published to the site) |

## Document format

Every document starts with frontmatter.

```markdown
---
title: Argo CD HA install with Helm
date: 2026-08-07
domain: install          # inbox | install | runbook | troubleshoot | reference | daily | archive
tags: [gitops, cd]
stack: [kubernetes, argocd, helm]
summary: One-line summary. Appears verbatim on the site card.
source: handson          # handson | daily-topic | weekly-review | standardize
env: Kubernetes 1.31 (EKS) · Helm 3.16
verified: 2026-08-07     # the day this procedure actually ran
verifiability: partial   # lab (default, omit) | partial | field
verifiability-note: Ran on EC2; real NIC behaviour and ufw stay unproven.
duration: 40–60 min
risk: medium             # low | medium | high
---
```

Rules:

- **Filenames are lowercase kebab-case ASCII**, extension `.md`. The filename is both the `[[wikilink]]` target and the URL.
- `summary` is mandatory. The site's card preview uses it.
- `stack` holds lowercase kebab-case tool names. The site's stack axis and search use it.
- **`verified` is only ever a day it actually ran.** Never guess. If that value is false, every freshness number on the site is meaningless. With no basis, leave it empty.
- **When it ran somewhere other than what the document targets, `env` says so.** A procedure for bare metal proven on EC2, or a LAN mechanism proven on a container bridge, is verified — of a substitute. Name the substitute and what it could not exercise; a date alone implies more than was tested. If only part of the document ran, `verified` still takes the date and the banner names the part that did not.
- **`verifiability` separates "not done yet" from "cannot be done here."** Omit it (or use `lab`) when a throwaway lab settles the document end to end. Use `partial` when it ran with a named part it could not exercise, and `field` when no lab settles it at all — the property needs real hardware, real elapsed time, a second cluster, or a real outage. Anything other than `lab` requires a one-line `verifiability-note` naming the blocker, which the site shows verbatim. Without this axis a `field` document sits in the re-verification list looking like laziness, and the unproven half of a `partial` one is invisible behind a date.
- `risk`: `low` = easy to undo, no production impact / `medium` = can affect service, rollback exists / `high` = includes a step that cannot be undone.
- Dates are always absolute `YYYY-MM-DD`. No relative expressions like "last week".
- Follow-ups go under a `## Follow-ups` heading as `- [ ] text 📅 YYYY-MM-DD` — that heading is what makes the site count them as open work rather than as a verification checklist.
- Links are `[[filename]]` without the extension. Pointing at a document that does not exist yet is fine — it marks the writing queue.

## What a procedure document must contain

`install` and `runbook` documents are incomplete without all three.

1. **Verification checklist** — the definition of "it worked", as checkboxes.
2. **Rollback or abort criteria** — where you go back to when it fails.
3. **Where this bit us** — only traps actually hit. Never imagined.

`troubleshoot` documents keep the symptom → branch → action shape, with a check command attached to each cause.

### Every check must be able to fail

A verification step earns its place only if there is a realistic failure it would catch. Four of the
six procedures run on 2026-08-08 shipped a check that passed on a broken cluster — each one read a
*proxy* for the property instead of the property. Evidence in [[2026-08-08-weekly]].

- **Check the property, not a stand-in.** Pod readiness (`1/1`), not pod presence. Volume robustness,
  not whether the data happens to read back. The ARP entry, not the HTTP status code.
- **State the pass condition precisely enough to be wrong.** `1/1` rather than "running"; "the
  client's address" rather than "an address"; `healthy` rather than "attached".
- **Where a check has a known false pass, write it down next to the check.** "curl from a cluster
  node returns 200 whether or not this works" is worth more to the reader than the check itself.
- **Prefer a check you have watched fail.** A pass observed once, with the failing case never seen,
  is an unproven check — mark it as such instead of implying it was tested. Where it is cheap to
  break the thing on purpose, break it, and record both outputs.

The same applies in reverse: a correct result that reads like a failure costs someone an afternoon.
If the expected output looks alarming — an empty field, a `NotReady`, a `patched (no change)` — say
so at the point it appears.

## Writing commands

- Keep the form actually typed. Smoothing it into something that behaves differently is not allowed.
- Replace environment-specific values (host, account, region, ARN, IP) with `<PLACEHOLDER>` or a variable.
- **Never keep credentials.** Tokens, passwords, and keys become `<REDACTED>`.
- Tag code blocks with a language (`bash`, `yaml`). The site counts lines in `bash` blocks to tell a document you follow from a document you read.
- **A block that is the contents of a named file carries its name in the fence**, not in a comment on line one: ```` ```yaml title="values-ingress.yaml" ````. The site renders the name as a header on the block. A filename written as a comment reads as part of the file and gets copied along with it.

## Skills

`.claude/skills/` is the entire behaviour of this repository. Markdown instructions, not code.

- `handson` — sort a lump of field experience into install / runbook / troubleshooting and document it
- `daily-topic` — on days with no notes, build a 30-minute lab from one current DevOps topic
- `weekly-review` — cross-read the last 7 days (observe only, never edit documents)
- `standardize` — promote scattered records into a standard runbook

## Never

- **Delete** a document. Retired procedures move to `06-archive/`.
- Write into `site/`, `scripts/`, or `.github/` **from a skill run.** Those are framework. `handson`, `daily-topic`, `weekly-review` and `standardize` produce documents, never code — a skill that edits the renderer to make its own output look better has stopped being a skill. **Asked directly, change them like any other code**, and say in the commit message that the change did not come from a skill, so the next reader can tell the two apart.
- Create an `.md` without frontmatter. The build skips it.
- **Present a command you never ran as verified.** If it came from official documentation, say so.
- Invent a "common problem" you never actually hit.

## The AWS site (`aws/`)

AWS hands-on documents live in their own vault, `aws/`, with its own `site.config.json` and the same numbered
folders (`aws/02-runbook/`, `aws/04-reference/`, ...). It is built by the same code into `dist/aws/` and published at
<https://handson.metacog.co.kr/aws/>. Everything above — frontmatter, the three required sections, "every check must be
able to fail" — applies unchanged.

- **Where a document goes:** AWS content under `aws/`; everything else in the root folders. A document is in exactly one.
- **Links:** `[[wikilinks]]` resolve only inside the same site. To point at the other site, use a normal markdown link
  (the main site's notes are at `https://handson.metacog.co.kr/#/note/<folder>~<filename>`).
- **Quality baseline:** `aws/quality-baseline.json` starts at zero for missing checklist, rollback and "where this bit
  us" sections. It may only go down; the root site keeps its own, higher baseline for older documents.
- **Korean edition:** every AWS document gets a twin at the same path under `aws/ko/`, built into `dist/aws/ko/`. The toggle
  maps a document to its twin by filename; with no twin it lands on the other edition's document list, not a 404. The Korean
  headings the gate recognises are `중단`/`롤백` (abort/rollback), `함정` (where this bit us) and `후속 조치` (follow-ups).
  Screen text comes from the `ui` dictionary in `aws/ko/site.config.json`; a new screen string needs an entry there.
- **No Capture button:** `"capture": false` hides it on both editions, because its GitHub issues feed the root vault.

## Build

`npm run build` → three builds in order: `node scripts/build.mjs` (root, into `dist/`), `node scripts/build.mjs aws`
(into `dist/aws/`) and `node scripts/build.mjs aws/ko` (into `dist/aws/ko/`). The order matters, because each build clears
its own output folder and the root and `aws` builds contain the ones after them. GitHub Actions runs it on every push.
The sites are <https://handson.metacog.co.kr>, <https://handson.metacog.co.kr/aws/> and <https://handson.metacog.co.kr/aws/ko/>.
