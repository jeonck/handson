---
title: Audit an AWS account's governance baseline without changing anything
date: 2026-12-18
domain: runbook
tags: [aws, governance, landing-zone, audit]
stack: [aws, aws-cli, iam, organizations]
summary: A read-only script that prints 16 governance facts about one AWS account in about 50 seconds. On a never-hardened standalone account it flagged 7 of them, including that the audit itself was running as the root user with an access key.
source: handson
env: AWS CLI 2.35.11 on macOS (arm64) · one standalone AWS account, called as the root user with an access key · home region us-east-1 · 17 enabled regions
verified: 2026-12-18
verifiability: partial
verifiability-note: Ran against one account in one state (standalone, never hardened), so the pass branch was seen only for root MFA; member accounts, organizations and Control Tower states were not audited, and a non-root read-only identity was not tried.
duration: 15 min to write, 50 s to run
risk: low
---

Rung 0 of the ladder in [[aws-landing-zone-handson-ladder]]. Run it before every later rung and again after it: the
findings that disappear are the evidence that the rung did something. It only calls `Describe*`, `List*` and `Get*`,
so it is safe to run any time, on any number of accounts, one account per run.

## Predict first (this is the metacognition part)

Before step 1, write your guess for each row. The point is not the score; it is finding the rows where your picture of
the account was wrong, because those are the rows you would have got wrong in a real review.

| Question | Your guess | This account (2026-12-18) |
|---|---|---|
| Which identity is the CLI using? | | the **root user** |
| Is the account in an AWS Organization? | | no |
| Does the root user have an access key? | | yes, 1 |
| Is root MFA on? | | yes |
| How many IAM users / roles? | | 0 users, 5 roles (all service-linked) |
| Is S3 Block Public Access set for the whole account? | | no |
| Is EBS encryption on by default? | | no |
| Is there a CloudTrail trail, GuardDuty, AWS Config, Access Analyzer? | | none of the four, in the home region |
| How many regions have a default VPC? | | 16 of 17 (one region unanswered, see below) |
| Is there any budget alert? | | no |

## Pre-checks

### 1. Know which account you are about to read

```bash
aws sts get-caller-identity
```

Pass condition: the `Arn` is the identity you meant, and the 12-digit `Account` is the account you meant. If you have
several profiles, a stale `AWS_PROFILE` is the usual way to audit the wrong account. The script prints this as its
first line, but check it *before* running anything that is not read-only.

### 2. Confirm the script only calls read operations

```bash
grep -oE '\$A [a-z0-9-]+ [a-z0-9-]+' aws-baseline-audit.sh | awk '{print $3}' | grep -vE '^(describe|get|list)-'
```

Pass condition: **no output** (and exit status 1, which is `grep -v` finding nothing to print). Any line printed is an
API operation that is not `describe-`, `get-` or `list-`. Watched failing: with `get-ebs-encryption-by-default`
edited to `enable-ebs-encryption-by-default` in a copy, it printed that operation. It checks the *call*, not the words:
the obvious `grep -E 'create|put|delete|enable'` matches `output` and `enabled regions` and prints 14 lines on the
unmodified script.

## Execution

### Step 1 — Save the script (reversible: it is one file)

```bash title="aws-baseline-audit.sh"
#!/usr/bin/env bash
# Read-only baseline audit of ONE AWS account. Changes nothing; every call is a Describe/List/Get.
# Timeouts matter: a region that does not answer must not hang the whole report.
set -u
export AWS_PAGER=""
A="aws --cli-connect-timeout 5 --cli-read-timeout 15"
row() { printf '%-34s %s\n' "$1" "$2"; }

ID=$($A sts get-caller-identity --query Arn --output text 2>&1); ACCT=$($A sts get-caller-identity --query Account --output text 2>&1)
row "caller" "$(echo "$ID" | sed "s/$ACCT/<ACCOUNT_ID>/")"
case "$ID" in *:root) row "caller is root" "YES  <- finding";; *) row "caller is root" "no";; esac

ORG=$($A organizations describe-organization --query 'Organization.Id' --output text 2>&1)
case "$ORG" in o-*) row "in an organization" "YES ($ORG)";; *AWSOrganizationsNotInUse*) row "in an organization" "no  <- finding";; *) row "in an organization" "UNKNOWN: $(echo "$ORG" | head -c 80)";; esac

S=$($A iam get-account-summary --query 'SummaryMap' --output json 2>&1)
j() { echo "$S" | python3 -c "import sys,json; print(json.load(sys.stdin).get('$1','?'))" 2>/dev/null || echo "?"; }
row "root MFA enabled" "$([ "$(j AccountMFAEnabled)" = 1 ] && echo yes || echo 'NO  <- finding')"
row "root access keys present" "$([ "$(j AccountAccessKeysPresent)" = 0 ] && echo no || echo "$(j AccountAccessKeysPresent)  <- finding")"
row "IAM users / roles" "$(j Users) / $(j Roles)"

$A iam get-account-password-policy >/dev/null 2>&1 && row "password policy" "set" || row "password policy" "none (IAM default)  <- finding"
$A s3control get-public-access-block --account-id "$ACCT" >/dev/null 2>&1 && row "S3 account Block Public Access" "set" || row "S3 account Block Public Access" "not set  <- finding"
E=$($A ec2 get-ebs-encryption-by-default --query EbsEncryptionByDefault --output text 2>&1 | head -c 20)
row "EBS encryption by default (home)" "$([ "$E" = True ] && echo True || echo "$E  <- finding")"

REGIONS=$($A account list-regions --region-opt-status-contains ENABLED ENABLED_BY_DEFAULT --query 'Regions[].RegionName' --output text | tr '\t' '\n' | sort)
row "enabled regions" "$(echo "$REGIONS" | wc -l | tr -d ' ')"
VPC=$(echo "$REGIONS" | xargs -P 8 -I{} sh -c 'n=$('"$A"' ec2 describe-vpcs --region {} --filters Name=isDefault,Values=true --query "length(Vpcs)" --output text 2>/dev/null); echo "{}=${n:-UNKNOWN}"' | sort)
row "regions with a default VPC" "$(echo "$VPC" | grep -c '=1')  (unknown: $(echo "$VPC" | grep -c UNKNOWN))"

row "CloudTrail trails (home region)" "$($A cloudtrail describe-trails --query 'length(trailList)' --output text 2>&1 | head -c 20)"
row "GuardDuty detectors (home)" "$($A guardduty list-detectors --query 'length(DetectorIds)' --output text 2>&1 | head -c 20)"
row "Config recorders (home)" "$($A configservice describe-configuration-recorders --query 'length(ConfigurationRecorders)' --output text 2>&1 | head -c 20)"
row "Access Analyzer analyzers (home)" "$($A accessanalyzer list-analyzers --query 'length(analyzers)' --output text 2>&1 | head -c 20)"
# Budgets returns null (not []) when there are none, so length() errors; list names instead and keep the exit code.
B=$($A budgets describe-budgets --account-id "$ACCT" --query 'Budgets[].BudgetName' --output text 2>&1); rc=$?
if [ $rc -ne 0 ]; then row "budgets" "UNKNOWN: $(echo "$B" | head -c 60)"
elif [ -z "$B" ] || [ "$B" = "None" ]; then row "budgets" "none  <- finding"; else row "budgets" "$B"; fi
echo "unknown-region detail: $(echo "$VPC" | grep UNKNOWN | tr '\n' ' ')"
```

### Step 2 — Run it

```bash
chmod +x aws-baseline-audit.sh && ./aws-baseline-audit.sh
```

Output from the 2026-12-18 run. The account id is masked by the script itself:

```text
caller                             arn:aws:iam::<ACCOUNT_ID>:root
caller is root                     YES  <- finding
in an organization                 no  <- finding
root MFA enabled                   yes
root access keys present           1  <- finding
IAM users / roles                  0 / 5
password policy                    none (IAM default)  <- finding
S3 account Block Public Access     not set  <- finding
EBS encryption by default (home)   False  <- finding
enabled regions                    17
regions with a default VPC         16  (unknown: 1)
CloudTrail trails (home region)    0
GuardDuty detectors (home)         0
Config recorders (home)            0
Access Analyzer analyzers (home)   0
budgets                            none  <- finding
unknown-region detail: ap-southeast-1=UNKNOWN 
```

Two lines look like errors and are not: `budgets none` means the account has no AWS Budgets at all, and
`password policy none (IAM default)` is a finding with almost no impact here, because the account has 0 IAM users and a
password policy only governs IAM users' console passwords.

Rollback: nothing to roll back; the run changes no state.

## How to read each line (and where a line can lie)

| Line | Command behind it | Counts as a pass | Known false pass or blind spot |
|---|---|---|---|
| caller | `sts get-caller-identity` | an ARN that is not `:root` | none; but the audit works for any identity, including one that cannot read half the lines |
| in an organization | `organizations describe-organization` | `o-…` id | any other error prints `UNKNOWN`, not `no` — an access-denied is not "no organization" |
| root MFA | `iam get-account-summary` → `AccountMFAEnabled` | `1` | says nothing about *which* MFA: a virtual authenticator and a hardware key both read `1` |
| root access keys | same summary → `AccountAccessKeysPresent` | `0` | none |
| password policy | `iam get-account-password-policy` | the call succeeds | a policy can exist and be weak; this only checks that one exists |
| S3 Block Public Access | `s3control get-public-access-block` | the call succeeds | a config with some of the four flags off also succeeds; the script does not read the flags |
| EBS encryption by default | `ec2 get-ebs-encryption-by-default` | `True` | **per region**; only the home region is read |
| default VPC per region | `ec2 describe-vpcs --filters isDefault` in every enabled region | depends on policy | a region that does not answer prints `UNKNOWN`, never `0` |
| CloudTrail, GuardDuty, Config, Access Analyzer | `describe-trails`, `list-detectors`, `describe-configuration-recorders`, `list-analyzers` | a count above 0 | GuardDuty, Config and Access Analyzer are per region: `0` in the home region says nothing about the other 16. Whether `describe-trails` also lists a trail created in another region was not tested |
| budgets | `budgets describe-budgets` | at least one name | none |

Where a check was actually watched failing: every line marked `<- finding` above is a failure that printed on a real
account. Where it was not: only root MFA printed a pass. The pass branch of the other checks is read from the code,
not observed, until a later rung fixes the finding and the audit is re-run.

## Abort criteria (any one of these — stop)

- The first line shows an ARN or account other than the one you meant.
- The table contains a raw `aws: [ERROR]` line instead of a value. Version 1 of this script did exactly that for
  budgets; a raw error in the middle of the table means a line is unreliable, not that the account is fine.
- `unknown-region detail:` names regions you cannot explain. The "16 of 17" figure then covers only the answered ones.

## Verification checklist

- [x] The first line is the identity and account you meant, with the account id shown as `<ACCOUNT_ID>`.
- [x] Every row has a value or an explicit `UNKNOWN: …`; no row is blank and no raw `aws: [ERROR]` text appears.
- [x] `enabled regions` equals the count from `aws account list-regions --region-opt-status-contains ENABLED ENABLED_BY_DEFAULT`.
- [x] `regions with a default VPC` plus the regions on the `unknown-region detail` line equals `enabled regions`.
- [x] Nothing changed: `aws iam get-account-summary` reports the same `Roles` and `Users` before and after.
- [ ] You wrote your guesses in the table above *before* looking at the output, and you can name the rows you got wrong.

## Where this bit us

- **`length(Budgets)` errors on an account with no budgets.** `--query 'length(Budgets)'` printed
  `invalid type for value` in the middle of the table, because the response has no `Budgets` key at all rather than an
  empty list. The script now lists `Budgets[].BudgetName` and checks the exit code instead.
- **One enabled region never answered.** `ec2.ap-southeast-1.amazonaws.com` hit the CLI connect timeout in the first
  loop, in a separate probe, and in both script runs. The cause was not diagnosed (network path from this machine, or
  the region itself, are both untested). Without `--cli-connect-timeout 5` the per-region loop ran past 180 s and the
  shell moved the whole survey to the background. The script prints `UNKNOWN` for it on purpose: reporting it as `0`
  would have made the totals look complete.
- **macOS has no `timeout` command.** A first attempt to bound the probe with `timeout 30 aws …` failed with
  `command not found`; the CLI's own `--cli-connect-timeout` and `--cli-read-timeout` do the job.
- **The first read-only check I wrote was itself wrong.** `grep -E 'create|put|delete|update|enable|attach'` was meant to
  print nothing on a read-only script; it printed 14 lines because `output` contains `put` and `enabled` contains
  `enable`. A check that cannot pass is as useless as one that cannot fail, and this one was only caught by running it
  before documenting it. Pre-check 2 now matches the API verb instead.
- **The audit itself was the first finding.** The only credentials on this machine are the root user's access key, so
  every call in this document ran as root. That is why the first lines read as alarming; fixing it is the first job of
  [[aws-account-level-guardrails]], not something to wave through.

## Follow-ups

- [ ] Find out why `ap-southeast-1` does not answer from this machine, so the region count can close
- [ ] Extend the script to read the four Block Public Access flags and every region's EBS default, not only the home region
- [ ] Re-run this script after each later rung and paste the diff into that rung's document
- [ ] Try the script with a non-root read-only identity and record which lines turn `UNKNOWN`

## Related

[[aws-landing-zone-handson-ladder]] — the series this is rung 0 of.
[LocalStack — a local AWS that accepts any credentials and ignores your IAM policy](https://handson.metacog.co.kr/#/note/01-install~localstack-local-aws-and-its-limits) — why this series uses a real account: LocalStack accepted any credentials and ignored an explicit Deny, so it cannot show a guardrail refusing anything.
