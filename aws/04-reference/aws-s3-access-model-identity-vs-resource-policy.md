---
title: How AWS decides who may read an S3 object — identity policies, resource policies, and Block Public Access
date: 2026-12-18
domain: reference
tags: [aws, s3, iam, access-control]
stack: [aws, s3, iam]
summary: A top-down explanation of the two places AWS looks for a "yes" (the identity's policy and the resource's policy), how they combine inside one account and across accounts, and where S3 Block Public Access sits above both, checked with a lab that ran on a real account.
source: handson
env: AWS CLI 2.35.11 on macOS · two standalone AWS accounts (A owns the bucket, B holds the test user), neither in an Organization, home region us-east-1 · one test bucket and two IAM users, all deleted afterwards
verified: 2026-12-18
duration: 20 min to read, 25 min to run
risk: low
---

> **Status.** "The model" comes from AWS documentation, read on 2026-12-18. The lab then ran on two real accounts the same
> day, with output below: Part A (the guard on one bucket), Part B (same account) and Part C (a second account). Every row
> of the case table was seen at least once. One run, one pair of standalone accounts; accounts inside an Organization are
> not covered.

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
- It does not block a grant that names a specific account. **One exception** (seen in C-R10): S3 treats a policy as public if any single
  statement is public, so a policy that mixes `Principal: "*"` with a named account is public as a whole, and with
  `RestrictPublicBuckets` on, the named-account statement stops working too.

## The cases

"Guard" is `RestrictPublicBuckets` for an existing policy. Assumes no explicit `Deny` anywhere.

| # | Who | Their identity policy | Bucket policy | Guard | Access | Seen |
|---|---|---|---|---|---|---|
| 1 | same-account user | allows | none | any | **yes** | seen (B2) |
| 2 | same-account user | none | names that user | any | **yes** | seen (B3b) |
| 3 | same-account user | none | none | any | **no** | seen (B1, B3a) |
| 4 | other-account user | allows | none | any | **no** | seen (C-R4) |
| 5 | other-account user | none | names that account | any | **no** | seen (C-R5) |
| 6 | other-account user | allows | names that account | off | **yes** | seen (C-R6) |
| 7 | anyone, signed out | not applicable | `Principal: "*"` allows | off | **yes** | seen (A4) |
| 8 | anyone, signed out | not applicable | `Principal: "*"` allows | on | **no** | seen (A6) |
| 9 | other-account user | allows | names that account only | on | **yes** | seen (C-R9); same-account version seen (B3b) |
| 10 | other-account user | allows | names that account **and** `"*"` in the same policy | on | **no** | seen (C-R10a to f) |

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
   one was stated too flatly in the lesson that produced this page, corrected after reading the documentation, and then
   seen to be true in C-R10.

## Lab

Part A needs only the current credentials and touches one test bucket, not the account setting. Part B needs a non-root
identity in the same account. Part C needs a second account: account A owns the bucket, account B holds a test user. The
test file is the word `hello`; it was publicly readable for about a minute in A4 and A5, and for a few seconds in C-R10e.
Account A had no buckets and no IAM users before and has none after. Account B had one IAM user of its own, which was not
touched, plus the test user, which was deleted.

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

### Part C — across two accounts

Account B's own admin user (not the root user) created a second test user with no permissions and one access key. Account
A's bucket policy named B's **account** (`arn:aws:iam::<B_ID>:root`), the usual way to let another account's identities
in. Row 6 and row 9 differ only in the guard. Row 10 puts `Principal: "*"` and the named account in **one** policy.

Two things the script does on purpose: an `AccessDenied` must be seen three times in a row before it counts (a removal can
lag), and an `EXIT` trap deletes everything even if a step fails halfway.

```bash title="partc.sh"
#!/usr/bin/env bash
# Cross-account cases. Account A = default profile (owns the bucket). Account B = profile lab-b (admin, used only to create the test user).
set -u
export AWS_PAGER=""
unset AWS_PROFILE AWS_DEFAULT_PROFILE
A_ID=$(aws sts get-caller-identity --query Account --output text)
B_ID=$(aws sts get-caller-identity --profile lab-b --query Account --output text)
[ "$A_ID" != "$B_ID" ] || { echo "same account, stop"; exit 1; }
BUCKET=handson-s3-xacct-$(date +%s)
U=handson-lab-b-reader
mask() { sed -e "s/$A_ID/<A_ID>/g" -e "s/$B_ID/<B_ID>/g"; }
a() { aws "$@"; }
b() { aws --profile lab-b "$@"; }

cleanup() {
  echo "--- cleanup"
  a s3api delete-bucket-policy --bucket $BUCKET >/dev/null 2>&1
  a s3api delete-object --bucket $BUCKET --key hello.txt >/dev/null 2>&1
  a s3api delete-bucket --bucket $BUCKET >/dev/null 2>&1
  for p in $(b iam list-user-policies --user-name $U --query 'PolicyNames[]' --output text 2>/dev/null); do b iam delete-user-policy --user-name $U --policy-name $p; done
  for k in $(b iam list-access-keys --user-name $U --query 'AccessKeyMetadata[].AccessKeyId' --output text 2>/dev/null); do b iam delete-access-key --user-name $U --access-key-id $k; done
  b iam delete-user --user-name $U >/dev/null 2>&1
  rm -f lab-b.env p.json hello.txt
  echo "A bucket gone: $(a s3api head-bucket --bucket $BUCKET 2>&1 | grep -o '404' | head -1)"
  echo "B users left: $(b iam list-users --query 'Users[].UserName' --output text)"
  echo "B user keys file removed: $([ -e lab-b.env ] && echo NO || echo yes)"
}
trap cleanup EXIT

# what the B test user sees when reading A's object
lab_get() { local out; out=$(env bash -c 'source lab-b.env; aws s3api get-object --bucket "'$BUCKET'" --key hello.txt /dev/null --query ContentLength --output text 2>&1'); case "$out" in [0-9]*) echo OK;; *) echo "$out" | grep -o 'AccessDenied\|NoSuchKey\|InvalidAccessKeyId\|SignatureDoesNotMatch' | head -1 | grep . || echo "UNPARSED: $(echo "$out" | tr -d '\n' | head -c 80)";; esac; }
# OK: first time we see it. AccessDenied: must be seen 3 times in a row (a removal can lag).
expect() { local want=$1 got n streak=0
  for n in $(seq 1 10); do got=$(lab_get)
    if [ "$got" = "$want" ]; then streak=$((streak+1)); [ "$want" = OK ] && { echo "OK (attempt $n)"; return 0; }; [ $streak -ge 3 ] && { echo "$want x3 (settled by attempt $n)"; return 0; }
    else streak=0; fi; sleep 4; done; echo "WANTED $want, LAST $got after 10 attempts"; return 1; }
guard() { a s3api put-public-access-block --bucket $BUCKET --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=$1,RestrictPublicBuckets=$2; }
b_identity_allow() { b iam put-user-policy --user-name $U --policy-name lab-allow --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"s3:GetObject\",\"Resource\":\"arn:aws:s3:::$BUCKET/*\"}]}"; }
b_identity_none() { b iam delete-user-policy --user-name $U --policy-name lab-allow >/dev/null 2>&1; }
named_stmt() { echo "{\"Sid\":\"NamedAccount\",\"Effect\":\"Allow\",\"Principal\":{\"AWS\":\"arn:aws:iam::$B_ID:root\"},\"Action\":\"s3:GetObject\",\"Resource\":\"arn:aws:s3:::$BUCKET/*\"}"; }
star_stmt() { echo "{\"Sid\":\"Everyone\",\"Effect\":\"Allow\",\"Principal\":\"*\",\"Action\":\"s3:GetObject\",\"Resource\":\"arn:aws:s3:::$BUCKET/*\"}"; }
put_policy() { a s3api put-bucket-policy --bucket $BUCKET --policy "{\"Version\":\"2012-10-17\",\"Statement\":[$1]}"; }

echo "== setup"
a s3api create-bucket --bucket $BUCKET --region us-east-1 >/dev/null && echo hello > hello.txt && a s3api put-object --bucket $BUCKET --key hello.txt --body hello.txt >/dev/null && echo "A: bucket + hello.txt created, guard=$(a s3api get-public-access-block --bucket $BUCKET --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,IgnorePublicAcls,BlockPublicPolicy,RestrictPublicBuckets]' --output text | tr '\t' ',')"
b iam create-user --user-name $U >/dev/null && echo "B: user created (no permissions)"
umask 077
b iam create-access-key --user-name $U --query 'AccessKey.[AccessKeyId,SecretAccessKey]' --output text | awk '{print "export AWS_ACCESS_KEY_ID=" $1 "\nexport AWS_SECRET_ACCESS_KEY=" $2}' > lab-b.env
echo "B: key stored, mode $(stat -f '%Lp' lab-b.env)"
for i in 1 2 3 4 5 6; do r=$(env bash -c 'source lab-b.env; aws sts get-caller-identity --query Arn --output text 2>&1'); case "$r" in arn:*) echo "B user works: $(echo $r | mask)"; break;; *) sleep 4;; esac; done

echo "== row 4: B identity allows, no bucket policy, guard all on"
guard true true >/dev/null; b_identity_allow
echo "R4   $(expect AccessDenied)"
echo "== row 5: no B identity policy, bucket policy names B account, guard all on"
b_identity_none; put_policy "$(named_stmt)" && echo "   (named-account policy saved with guard fully on)"
echo "R5   $(expect AccessDenied)"
echo "== row 9: B identity allows + bucket policy names B account, guard all on"
b_identity_allow
echo "R9   $(expect OK)"
echo "== row 6: same, bucket guard removed"
a s3api delete-public-access-block --bucket $BUCKET
echo "R6   $(expect OK)"
echo "== row 10: ONE policy with '*' AND the named account; BlockPublicPolicy off (so it can be saved), RestrictPublicBuckets on"
guard false true >/dev/null
put_policy "$(star_stmt),$(named_stmt)" && echo "   (mixed policy saved)"
echo "R10a B user, mixed policy, RestrictPublicBuckets on:   $(expect AccessDenied)"
echo "R10b account A's own root reads it (signed):           $(a s3api get-object --bucket $BUCKET --key hello.txt /dev/null --query ContentLength --output text 2>&1 | grep -o '^[0-9]*\|AccessDenied' | head -1)"
echo "R10c anonymous GET:                                    $(curl -s -o /dev/null -w '%{http_code}' https://$BUCKET.s3.amazonaws.com/hello.txt)"
echo "== control: same mixed policy, RestrictPublicBuckets off (bucket briefly public, 'hello' only)"
guard false false >/dev/null
echo "R10d B user, mixed policy, guard off:                  $(expect OK)"
echo "R10e anonymous GET, guard off (control):               $(curl -s -o /dev/null -w '%{http_code}' https://$BUCKET.s3.amazonaws.com/hello.txt)"
guard false true >/dev/null
echo "== remove only the '*' statement, RestrictPublicBuckets back on"
put_policy "$(named_stmt)" && echo "   (named-only policy saved)"
echo "R10f B user, named-only policy, RestrictPublicBuckets on: $(expect OK)"
```

```bash
bash partc.sh
```

Output, 2026-12-18 (account ids masked by the script):

```text
== setup
A: bucket + hello.txt created, guard=True,True,True,True
B: user created (no permissions)
B: key stored, mode 600
B user works: arn:aws:iam::<B_ID>:user/handson-lab-b-reader
== row 4: B identity allows, no bucket policy, guard all on
R4   AccessDenied x3 (settled by attempt 3)
== row 5: no B identity policy, bucket policy names B account, guard all on
   (named-account policy saved with guard fully on)
R5   AccessDenied x3 (settled by attempt 4)
== row 9: B identity allows + bucket policy names B account, guard all on
R9   OK (attempt 2)
== row 6: same, bucket guard removed
R6   OK (attempt 1)
== row 10: ONE policy with '*' AND the named account; BlockPublicPolicy off (so it can be saved), RestrictPublicBuckets on
   (mixed policy saved)
R10a B user, mixed policy, RestrictPublicBuckets on:   AccessDenied x3 (settled by attempt 3)
R10b account A's own root reads it (signed):           6
R10c anonymous GET:                                    403
== control: same mixed policy, RestrictPublicBuckets off (bucket briefly public, 'hello' only)
R10d B user, mixed policy, guard off:                  OK (attempt 1)
R10e anonymous GET, guard off (control):               200
== remove only the '*' statement, RestrictPublicBuckets back on
   (named-only policy saved)
R10f B user, named-only policy, RestrictPublicBuckets on: OK (attempt 1)
--- cleanup
A bucket gone: 404
B users left: metacogpe01
B user keys file removed: yes
```

| Step | Observed | Row |
|---|---|---|
| R4 B's identity policy allows, no bucket policy, guard on | `AccessDenied` x3 | 4 |
| R5 no identity policy in B, bucket policy names B's account, guard on | `AccessDenied` x3; the policy saved fine with the guard fully on | 5 |
| R9 identity policy allows **and** bucket policy names B's account, guard on | `OK` | 9 |
| R6 same, bucket guard removed | `OK` | 6 |
| R10a one policy holding `"*"` **and** B's account, `RestrictPublicBuckets` on, B reads | `AccessDenied` x3 | 10 |
| R10b account A's own root, same moment | read `6` bytes | the guard spares the bucket owner |
| R10c anonymous GET, same moment | `403` | public part is neutralised |
| R10d same policy, guard off, B reads | `OK` | the guard, not the policy, caused R10a |
| R10e same policy, guard off, anonymous GET | `200` | the control: it really was public |
| R10f remove only the `"*"` statement, guard on, B reads | `OK` | removing the public statement restores B's access |

R10d and R10f are what make R10a mean something. A denial alone could be a typo in the policy or a delay; the same policy
working with the guard off, and working again with only the public statement removed, narrows it to the guard.

Cleanup proved itself in the same output: bucket `404`, B left with only its own user, secrets file removed. B's test key
went away with the user and was not separately tried afterwards.

## Verification checklist

- [x] A new bucket reports all four flags `true` before anything is configured (A1)
- [x] The same public policy is rejected with the guard on and returns `200` with it removed (A3, A4)
- [x] `BlockPublicPolicy` rejects a new save but leaves a saved policy working (A5)
- [x] `RestrictPublicBuckets` makes a saved policy ineffective for anonymous callers while the account's own principal still reads (A6)
- [x] An identity policy alone, and a bucket policy alone, each grant a same-account user access; neither grants none (B1 to B3)
- [x] An explicit `Deny` in either policy overrides an `Allow` in the other (B4)
- [x] Nothing is left behind: key rejected, bucket `404`, 0 users, 0 buckets
- [x] Cross-account rows 4, 5, 6, 9 and 10 observed on a second account (C)
- [x] One public statement makes the whole policy public: with `RestrictPublicBuckets` on, B is denied, and removing that statement restores B (R10a, R10f)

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
- **The default guard hides the row 10 trap.** A policy with `"*"` cannot even be saved on a fresh bucket, because
  `BlockPublicPolicy` rejects it. To build the mixed policy the script had to turn `BlockPublicPolicy` **off** first. In
  real life row 10 appears on a bucket whose public statement was saved earlier, or before the guard was turned on, and
  someone later adds a named-account statement beside it and wonders why it does nothing.
- **A denial needs a witness.** R10a alone says "denied". It means something because R10d and R10f show the same
  policy allowing B when the guard is off or the public statement is gone.

## Follow-ups

- [ ] Write the next lesson: what happens when the bucket guard and the account guard disagree
- [ ] Re-run Part C with both accounts in one Organization and add an `aws:PrincipalOrgID` statement, to see whether org membership changes any row
- [ ] Re-run the lab after rung 1 turns the guard on for the whole account, and record whether a new bucket then differs

## Sources

AWS documentation, read through search results on 2026-12-18:
[Policy evaluation within a single account](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-basics.html),
[Cross-account policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html),
[Blocking public access to your S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html),
[S3 default security settings for new buckets](https://aws.amazon.com/about-aws/whats-new/2023/04/amazon-s3-security-best-practices-buckets-default/),
[Switch to an IAM role (API)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-api.html).
The example that one public statement makes a whole policy public was read on the Spanish-language page of the Block
Public Access guide; the English page was not re-read. The behaviour itself was then observed in C-R10.

## Related

[[aws-landing-zone-handson-ladder]] — the series this belongs to.
[[aws-account-baseline-audit]] — rung 0; it reports that the account-wide guard is not set.
[[aws-account-level-guardrails]] — rung 1, the next document, which switches the guard on for the whole account.
