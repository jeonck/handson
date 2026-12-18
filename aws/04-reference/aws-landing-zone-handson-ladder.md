---
title: AWS account and landing-zone governance — a hands-on ladder from easy to hard
date: 2026-12-18
domain: reference
tags: [aws, governance, landing-zone, learning-path]
stack: [aws, aws-cli, organizations, control-tower]
summary: Twelve rungs from a read-only audit to Control Tower, drift and GCP/Azure parity, each one a document meant to run on a real account, ordered by blast radius so the first five touch only that one account and can each be undone.
source: handson
env: Planned against one standalone AWS account (CLI, home region us-east-1); only rung 0 has run so far.
duration: 12 rungs, 15–90 min each
risk: low
---

Scope: AWS multi-account structure (Organizations, OUs, Control Tower, account vending and baselines), carrying the same
standards to GCP and Azure, guardrails (SCPs, permission boundaries, org policies, tagging, network segmentation), and
account onboarding, decommissioning and drift remediation.

## How every rung is built

1. **Predict.** A table of questions with a blank "your guess" column, filled in *before* the commands run.
2. **Run.** Typed commands, placeholders for ids.
3. **Break it on purpose.** A guardrail is not proven until something it should refuse is refused. Each rung includes
   the attempt that must fail and the exact error.
4. **Re-run rung 0.** [[aws-account-baseline-audit]] before and after; the finding that disappears is the evidence.
5. **Gap.** One short section naming the rows where the prediction was wrong. This is the metacognition.

## The ladder

Ordered by blast radius, not by topic. A rung never needs anything the earlier rungs did not leave behind.

| # | Document | What it teaches | Touches | Undo | Status |
|---|---|---|---|---|---|
| 0 | [[aws-account-baseline-audit]] | read the account's state; where each check lies | nothing | n/a | written, ran 2026-12-18 |
| 0b | [[aws-s3-access-model-identity-vs-resource-policy]] | the two places a "yes" is written, and what Block Public Access does and does not look at | one test bucket, one test IAM user | delete both | written, ran 2026-12-18 (cross-account rows from docs only) |
| 1 | [[aws-account-level-guardrails]] | Block Public Access, EBS default encryption, password policy; and getting off the root key | the one account | one command each | not started |
| 2 | [[aws-iam-permission-boundary]] | a permission boundary caps what a delegated admin can create | one test role | delete the role | not started |
| 3 | [[aws-tag-guardrail-iam-conditions]] | enforce tags at create time with condition keys, see the denial | one test role | delete the policy | not started |
| 4 | [[aws-default-vpc-cleanup]] | network segmentation starts by removing what you did not design | 16 default VPCs | `create-default-vpc` | not started |
| 5 | [[aws-detective-baseline]] | CloudTrail, Access Analyzer, a budget alert; what each costs | trail bucket, analyzer, budget | delete each | not started |
| 6 | [[aws-organizations-first-ou]] | create the organization and an OU; the account becomes the management account | the account's role in the world | delete org only while empty | **needs your decision** |
| 7 | [[aws-scp-deny-region]] | an SCP that denies a region, and the fact that it does not bind the management account | a **second** account | detach the policy | **needs a second account** |
| 8 | [[aws-control-tower-landing-zone]] | landing zone, log archive and audit accounts, baselines | many resources, standing cost | hard; has its own decommission | **needs your decision** |
| 9 | [[aws-account-vending-and-decommission]] | onboard an account, then close it; what closing does and does not remove | accounts | closing is slow and rate-limited | **needs your decision** |
| 10 | [[aws-drift-detect-and-remediate]] | change something by hand, detect it, put it back | one governed account | re-apply | not started |
| 11 | [[gcp-azure-governance-parity]] | map the same standards to GCP org policies and Azure management groups and policy | nothing here | n/a | **no GCP/Azure account or CLI on this machine** |

Rungs 1–5 change only the one account and each can be undone; rung 5 may add a small standing cost (log storage, a budget), which is documentation's claim and not yet measured. Rungs 6–9 change the account's place in the
world or create accounts, so each waits for an explicit yes. Rung 11 can only be written as a `field` document until a
GCP and an Azure account exist.

## What is proven and what is not

Rung 0 ran. Everything else in the table is a plan, not a result, and the "needs" column is the plan's claim, not
something tried. The statement that an SCP does not bind the management account is from AWS documentation and is
the first thing rung 7 must check, not assume.

## Follow-ups

- [ ] Decide whether the series may create an AWS Organization in the current account (rung 6)
- [ ] Decide whether to provide a second account, and a mailbox that can receive one more (rungs 7 and 9)
- [ ] Decide whether Control Tower is in scope, given its standing cost (rung 8)
- [ ] Obtain a GCP project and an Azure subscription, or mark rung 11 `field` permanently

## Related

[[aws-account-baseline-audit]] — rung 0.
[LocalStack — a local AWS that accepts any credentials and ignores your IAM policy](https://handson.metacog.co.kr/#/note/01-install~localstack-local-aws-and-its-limits) — why these rungs run on a real account and not an emulator.
