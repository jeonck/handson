---
title: How AWS decides who may read an S3 object — identity policies, resource policies, and Block Public Access
date: 2026-12-18
domain: reference
tags: [aws, s3, iam, access-control]
stack: [aws, s3, iam]
summary: A top-down explanation of the two places AWS looks for a "yes" (the identity's policy and the resource's policy), how they combine inside one account and across accounts, and where S3 Block Public Access sits above both, checked with a lab that ran on a real account.
source: handson
env: AWS CLI 2.35.11 on macOS · one standalone AWS account, home region us-east-1 · one test bucket, one IAM user, both deleted afterwards
verified: 2026-12-18
verifiability: partial
verifiability-note: The lab ran once, on one standalone account; rows 4, 5, 6, 9 and 10 need a second AWS account and stay from documentation.
duration: 20 min to read, 15 min to run
risk: low
---

> **Status.** "The model" comes from AWS documentation, read on 2026-12-18. The lab then ran on a real account the same day:
> Parts A and B are observed, with their output below. Part C (another AWS account) did not run, so rows 4, 5, 6, 9
> and 10 are still documentation only, and the case table says which rows were seen.

This is the concept under [[aws-account-level-guardrails]] (rung 1): before switching a guard on for the whole account,
know what the guard looks at. It goes from the biggest idea down to the smallest, and each level uses only the one above.

## The model

### Level 1 — every request is one question

AWS asks the same thing for every request: **may this principal (who) do this action (what) to this resource (which)?**
The default answer is no. Access happens only when something says yes **and** nothing says no.

### Level 2 — a "yes" can be written in two places

| | Identity-based policy | Resource-based policy |
|---|---|---|
| Attached to | the **who**: an IAM user, group or role | the **which**: the resource, here an S3 bucket |
| Says | "this person may do these things" | "these people may do these things to me" |
| Names a `Principal`? | no, the principal is whoever it is attached to | **yes**, it must say who |
| In S3 | an IAM policy | a **bucket policy** |

Picture an office building. The identity policy is the **badge** an employee carries: it lists the doors that person may
open. The resource policy is the **guest list at one door**: it names who may come in. A door can open because the badge
says so, or because the guest list says so.

### Level 3 — how the two combine

| Who is asking | What must say yes | Why |
|---|---|---|
| A principal in the **same account** as the bucket | the identity policy **or** the bucket policy; one is enough | one owner controls both sides |
| A principal in **another account** | the identity policy in *their* account **and** the bucket policy in *yours*; both | two owners, and each must consent |
| Anyone, in any case | an explicit `Deny` in any policy wins over every `Allow` | a no is final |

This is why "another account's IAM permission" is not enough on its own: it is only one of the two consents. SCPs,
permission boundaries and session policies can also restrict, and they must all allow too.

### Level 4 — reading one bucket policy

A statement has four parts: `Effect` (Allow or Deny), `Principal` (who), `Action` (what), `Resource` (which).

- `Principal` can name **one account, one user or one role**. That grants access to specific people.
- `Principal: "*"` means **everyone**: signed-in users of any account and anonymous callers. That is a *public* grant.
- "Everyone" is still limited by `Action` and `Resource`. `Action: s3:GetObject` on `bucket/*` lets everyone read objects,
  not write or delete them. Public does not mean full control.

### Level 5 — Block Public Access, the guard above the policies

Block Public Access (BPA) is **not another policy**. It is a guard that sits above the resource policy and looks only for
grants to **everyone**. It never grants anything and it never looks at where a request comes from.

| Flag | What it does to a public grant |
|---|---|
| `BlockPublicPolicy` | **rejects saving** a new bucket policy that is public; does not touch a policy already saved |
| `RestrictPublicBuckets` | makes an **already saved** public policy ineffective: only AWS services and authorised users in the bucket owner's account can still use the bucket |
| `BlockPublicAcls`, `IgnorePublicAcls` | the same two ideas for ACLs, the older mechanism; not covered here |

It can be set on one bucket or on the whole account. New buckets are created with all four flags on and ACLs off (since
April 2023), so a fresh bucket is already guarded; to see a bucket *without* the guard you must remove it on purpose.

**What it does not do**, which is where the misreadings below come from:

- It does not block by location. A signed-in IAM user on a home network is unaffected.
- It does not grant access. A user with no allow anywhere is still denied.
- It does not block a grant that names a specific account. **One exception:** S3 treats a policy as public if any single
  statement is public, so a policy that mixes `Principal: "*"` with a named account is public as a whole, and with
  `RestrictPublicBuckets` on, the named-account statement stops working too.

## The cases

"Guard" is `RestrictPublicBuckets` for an existing policy. Assumes no explicit `Deny` anywhere.

| # | Who | Their identity policy | Bucket policy | Guard | Access | Seen |
|---|---|---|---|---|---|---|
| 1 | same-account user | allows | none | any | **yes** | seen (B2) |
| 2 | same-account user | none | names that user | any | **yes** | seen (B3b) |
| 3 | same-account user | none | none | any | **no** | seen (B1, B3a) |
| 4 | other-account user | allows | none | any | **no** | docs only |
| 5 | other-account user | none | names that account | any | **no** | docs only |
| 6 | other-account user | allows | names that account | off | **yes** | docs only |
| 7 | anyone, signed out | not applicable | `Principal: "*"` allows | off | **yes** | seen (A4) |
| 8 | anyone, signed out | not applicable | `Principal: "*"` allows | on | **no** | seen (A6) |
| 9 | other-account user | allows | names that account only | on | **yes** | docs only; same-account version seen (B3b) |
| 10 | other-account user | allows | names that account **and** `"*"` in the same policy | on | **no** | docs only |

Rows 7 and 8 use the same policy; only the guard differs. That pair is the whole point of BPA. Row 10 is the trap in row 9.

## Predict first

Write your answer before reading the next section.

| Question | Your guess |
|---|---|
| 1. A user in another account has `s3:GetObject` in their own account. Your bucket policy says nothing. Can they read? | |
| 2. You add a bucket policy naming their account. Does turning BPA on break their access? | |
| 3. A policy with `Principal: "*"` is saved while BPA is off, and BPA is then turned on. Is the policy deleted? Does it still work? | |
| 4. A signed-in IAM user on a home network reads the bucket with BPA on. Allowed? | |
| 5. With `BlockPublicPolicy` on and a public policy already saved, can anonymous callers still read? | |

Answers from the documentation: 1 no (row 4); 2 no (row 9), unless the same policy also has a `"*"` statement (row 10);
3 not deleted, but ineffective (row 8); 4 yes, BPA does not look at location; 5 yes, that flag only blocks *saving*.
Items 3 and 5 are the least intuitive; the lab saw both (A6, A5). Item 4 was seen with the account's own principal (A6).

## Misreadings that came up while learning this

Each of these was a real wrong turn. They are listed because the next learner will probably take the same ones.

1. **"BPA blocks the public internet."** It blocks grants to *everyone*, not traffic from the internet. A signed-in user
   from any network is judged by their policies as usual.
2. **"Other accounts can never reach the bucket."** A grant that names one account is not public (row 9).
3. **"The other account's IAM permission is enough."** It is half; the bucket's owner must say yes too (row 4).
4. **"`Principal: "*"` allowed but BPA 'off' — that contradicts."** The "off" was the *guard*, not the allow. Say
   "no guard" or "guard on" and the contradiction disappears; "BPA off" is a double negative that reads badly.
5. **"A named-account grant always survives BPA."** Not if the same policy also holds a public statement (row 10). This
   one was stated too flatly in the lesson that produced this page, and corrected after reading the documentation.

## Lab

Part A needs only the current credentials and touches one test bucket, not the account setting. Part B needs a non-root
identity. Part C cannot run here. The test file is the word `hello`; it was publicly readable for about a minute in A4 and
A5, then closed in A6. The account had no buckets and no IAM users before, and has none after.

### Part A — the guard on one bucket (root credentials were enough)

```json title="public-read-policy.json"
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<BUCKET>/*"
    }
  ]
}
```

```bash
BUCKET=handson-s3-access-$(date +%s)
aws s3api create-bucket --bucket $BUCKET --region us-east-1
aws s3api get-public-access-block --bucket $BUCKET
echo hello > hello.txt && aws s3api put-object --bucket $BUCKET --key hello.txt --body hello.txt
curl -s -o /dev/null -w '%{http_code}\n' https://$BUCKET.s3.amazonaws.com/hello.txt
curl -s -o /dev/null -w '%{http_code}\n' https://$BUCKET.s3.amazonaws.com/no-such-key.txt
sed "s/<BUCKET>/$BUCKET/" public-read-policy.json > p.json
aws s3api put-bucket-policy --bucket $BUCKET --policy file://p.json
aws s3api delete-public-access-block --bucket $BUCKET
aws s3api put-bucket-policy --bucket $BUCKET --policy file://p.json
curl -s -o /dev/null -w '%{http_code}\n' https://$BUCKET.s3.amazonaws.com/hello.txt
aws s3api put-public-access-block --bucket $BUCKET --public-access-block-configuration BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=true,RestrictPublicBuckets=false
aws s3api put-bucket-policy --bucket $BUCKET --policy file://p.json
curl -s -o /dev/null -w '%{http_code}\n' https://$BUCKET.s3.amazonaws.com/hello.txt
aws s3api put-public-access-block --bucket $BUCKET --public-access-block-configuration BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=true
curl -s -o /dev/null -w '%{http_code}\n' https://$BUCKET.s3.amazonaws.com/hello.txt
aws s3api get-object --bucket $BUCKET --key hello.txt /dev/stdout
```

What was observed (account id masked):

| Step | Observed | Reading |
|---|---|---|
| A1 `get-public-access-block` on the new bucket | all four flags `true`, with no account-wide setting | a new bucket is guarded by default; confirmed on this account |
| A2 anonymous GET, no policy, guard on | `403` | **not proof of anything alone**: a key that does not exist also gave `403` (see below) |
| A3 save the public policy, all four on | `AccessDenied ... because public policies are prevented by the BlockPublicPolicy setting`, and the denied principal was the **root user** | the guard names the flag that stopped it, and root is not exempt |
| A4 delete the bucket guard, save the same policy, anonymous GET | saved, then `200` | row 7: public policy, no guard |
| A5 only `BlockPublicPolicy` on: save again, then anonymous GET | save rejected with the same message; the policy already stored was still there; anonymous GET still `200` | that flag blocks *saving*, it does not neutralise what is saved |
| A6 only `RestrictPublicBuckets` on: anonymous GET, then a signed GET | anonymous `403`; signed GET returned `hello`; the public policy was still stored | row 8: the same policy, now ineffective, not deleted |

### Part B — identity policy against bucket policy in one account

The root user cannot call `AssumeRole`, and identity policies do not restrict the root user, so this part needs a real
non-root identity: an IAM user with no permissions, no console password, and one access key whose secret is written
straight to a mode-600 file and never printed.

```bash
aws iam create-user --user-name handson-lab-reader
umask 077
aws iam create-access-key --user-name handson-lab-reader --query 'AccessKey.[AccessKeyId,SecretAccessKey]' --output text | awk '{print "export AWS_ACCESS_KEY_ID=" $1 "\nexport AWS_SECRET_ACCESS_KEY=" $2}' > lab.env
```

The script runs each case as that user and **retries until it sees the expected result**, because IAM changes take a few
seconds to apply. It reads `bucket.txt` (the bucket name) and `lab.env`.

```bash title="partb.sh"
#!/usr/bin/env bash
set -u
export AWS_PAGER=""
BUCKET=$(cat bucket.txt); ACCT=$(aws sts get-caller-identity --query Account --output text)
U=handson-lab-reader; UARN="arn:aws:iam::$ACCT:user/$U"
mask() { sed "s/$ACCT/<ACCOUNT_ID>/g"; }

# What the lab user sees. Prints OK, or the S3 error code.
lab_get() { local out; out=$(env -u AWS_PROFILE bash -c 'source lab.env; aws s3api get-object --bucket "'$BUCKET'" --key hello.txt /dev/null --query ContentLength --output text 2>&1'); case "$out" in [0-9]*) echo OK;; *) echo "$out" | grep -o 'AccessDenied\|NoSuchKey\|InvalidAccessKeyId\|SignatureDoesNotMatch' | head -1 | grep . || echo "UNPARSED: $(echo "$out" | tr -d '\n' | head -c 80)";; esac; }
# Retry until the lab user's result equals $1 (IAM changes take a moment). Print the result and the attempt it settled on.
expect() { local want=$1 got n; for n in 1 2 3 4 5 6 7 8; do got=$(lab_get); [ "$got" = "$want" ] && { echo "$got (attempt $n)"; return 0; }; sleep 4; done; echo "WANTED $want, STILL $got after 8 attempts"; return 1; }
allow_identity() { cat <<J
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:GetObject","Resource":"arn:aws:s3:::$BUCKET/*"}]}
J
}
deny_identity() { cat <<J
{"Version":"2012-10-17","Statement":[{"Effect":"Deny","Action":"s3:GetObject","Resource":"arn:aws:s3:::$BUCKET/*"}]}
J
}
bucket_policy() { cat <<J
{"Version":"2012-10-17","Statement":[{"Effect":"$1","Principal":{"AWS":"$UARN"},"Action":"s3:GetObject","Resource":"arn:aws:s3:::$BUCKET/*"}]}
J
}
echo "guard on bucket: $(aws s3api get-public-access-block --bucket $BUCKET --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,IgnorePublicAcls,BlockPublicPolicy,RestrictPublicBuckets]' --output text | tr '\t' ',')  (all four on for every step below)"

echo "B1  no identity policy, no bucket policy (row 3):      $(expect AccessDenied)"
aws iam put-user-policy --user-name $U --policy-name lab-allow --policy-document "$(allow_identity)"
echo "B2  identity policy allows, no bucket policy (row 1):  $(expect OK)"
aws iam delete-user-policy --user-name $U --policy-name lab-allow
echo "B3a identity policy removed again, still no bucket policy: $(expect AccessDenied)"
aws s3api put-bucket-policy --bucket $BUCKET --policy "$(bucket_policy Allow)" && echo "    bucket policy naming the user saved while the guard is fully on"
echo "B3b no identity policy, bucket policy names the user (row 2): $(expect OK)"
aws iam put-user-policy --user-name $U --policy-name lab-deny --policy-document "$(deny_identity)"
echo "B4a bucket policy ALLOWS, identity policy explicitly DENIES:   $(expect AccessDenied)"
aws iam delete-user-policy --user-name $U --policy-name lab-deny
aws iam put-user-policy --user-name $U --policy-name lab-allow --policy-document "$(allow_identity)"
aws s3api put-bucket-policy --bucket $BUCKET --policy "$(bucket_policy Deny)"
echo "B4b identity policy ALLOWS, bucket policy explicitly DENIES:   $(expect AccessDenied)"
```

```bash
chmod +x partb.sh && ./partb.sh
```

Output, 2026-12-18:

```text
guard on bucket: True,True,True,True  (all four on for every step below)
B1  no identity policy, no bucket policy (row 3):      AccessDenied (attempt 1)
B2  identity policy allows, no bucket policy (row 1):  OK (attempt 3)
B3a identity policy removed again, still no bucket policy: AccessDenied (attempt 3)
    bucket policy naming the user saved while the guard is fully on
B3b no identity policy, bucket policy names the user (row 2): OK (attempt 1)
B4a bucket policy ALLOWS, identity policy explicitly DENIES:   AccessDenied (attempt 2)
B4b identity policy ALLOWS, bucket policy explicitly DENIES:   AccessDenied (attempt 1)
```

| Step | Observed | Row |
|---|---|---|
| B1 no identity policy, no bucket policy | `AccessDenied` | 3 |
| B2 identity policy allows, no bucket policy | `OK`, on the 3rd attempt | 1 |
| B3b no identity policy, bucket policy names the user, guard fully on | `OK` | 2, and a named principal survives the guard |
| B4a bucket policy allows, identity policy has an explicit `Deny` | `AccessDenied` | an explicit `Deny` wins |
| B4b identity policy allows, bucket policy has an explicit `Deny` | `AccessDenied` | an explicit `Deny` wins, from either side |

### Cleanup, and what proves it worked

```bash
aws iam delete-user-policy --user-name handson-lab-reader --policy-name lab-allow
aws iam delete-access-key --user-name handson-lab-reader --access-key-id <ACCESS_KEY_ID>
aws iam delete-user --user-name handson-lab-reader
aws s3api delete-bucket-policy --bucket $BUCKET
aws s3api delete-object --bucket $BUCKET --key hello.txt
aws s3api delete-bucket --bucket $BUCKET
aws s3api head-bucket --bucket $BUCKET
rm -f lab.env p.json hello.txt
```

| Check | Observed |
|---|---|
| the deleted key no longer works | `InvalidClientTokenId`, on the **2nd** attempt, about 4 seconds later |
| `head-bucket` after deleting | `404 Not Found` |
| account afterwards | 0 IAM users, 0 buckets, no account-wide guard, as before |

### Part C — cross-account (did not run)

Rows 4 to 6, 9 and 10 need a second AWS account, which this series does not have. They stay "from documentation" until
one exists.

## Verification checklist

- [x] A new bucket reports all four flags `true` before anything is configured (A1)
- [x] The same public policy is rejected with the guard on and returns `200` with it removed (A3, A4)
- [x] `BlockPublicPolicy` rejects a new save but leaves a saved policy working (A5)
- [x] `RestrictPublicBuckets` makes a saved policy ineffective for anonymous callers while the account's own principal still reads (A6)
- [x] An identity policy alone, and a bucket policy alone, each grant a same-account user access; neither grants none (B1 to B3)
- [x] An explicit `Deny` in either policy overrides an `Allow` in the other (B4)
- [x] Nothing is left behind: key rejected, bucket `404`, 0 users, 0 buckets
- [ ] Cross-account rows 4 to 6, 9 and 10 observed on a second account

## Where this bit us

- **A `403` from an anonymous request proves almost nothing.** With the guard on and no policy, a key that does **not
  exist** also returned `403`, because an anonymous caller has no list permission and S3 will not reveal which. An earlier
  draft of this page said `404` would mean a wrong key. The result only means something paired with a signed request that
  shows the key exists (A2) and a later `200` from the same URL (A4).
- **My first result parser reported every denial as an empty string.** The AWS CLI starts an error with a blank line, and
  the parser read only the first line, so the four denial steps "failed" while the allow steps passed. A run where only
  the denials fail looks like a policy problem and is a parser problem. It was caught because the failures were all in one
  direction; the parser now reads the whole output and a self-test checks it against one known denial.
- **IAM changes are not instant, in both directions.** Granting took 2 failed tries before the 3rd worked (B2), and, worse,
  after the allow was removed the user still read the file for 2 tries (B3a). A single check right after a removal can
  falsely pass. Hence the retry-until-expected loop, and the attempt number is recorded.
- **The deleted key still worked for a moment.** It was rejected on the 2nd attempt, about 4 seconds after deletion.
- **Root is not exempt from the guard.** A3's denial named the root user. If a script run as root cannot save a policy,
  look at Block Public Access before looking at permissions.

## Follow-ups

- [ ] Write the next lesson: what happens when the bucket guard and the account guard disagree
- [ ] Obtain a second account, or mark rows 4 to 6, 9 and 10 `field` permanently
- [ ] Observe the mixed-policy case (row 10) on a second account, with `RestrictPublicBuckets` on
- [ ] Re-run the lab after rung 1 turns the guard on for the whole account, and record whether a new bucket then differs

## Sources

AWS documentation, read through search results on 2026-12-18:
[Policy evaluation within a single account](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-basics.html),
[Cross-account policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html),
[Blocking public access to your S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html),
[S3 default security settings for new buckets](https://aws.amazon.com/about-aws/whats-new/2023/04/amazon-s3-security-best-practices-buckets-default/),
[Switch to an IAM role (API)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-api.html).
The example that one public statement makes a whole policy public was read on the Spanish-language page of the Block
Public Access guide; the English page was not re-read.

## Related

[[aws-landing-zone-handson-ladder]] — the series this belongs to.
[[aws-account-baseline-audit]] — rung 0; it reports that the account-wide guard is not set.
[[aws-account-level-guardrails]] — rung 1, the next document, which switches the guard on for the whole account.
