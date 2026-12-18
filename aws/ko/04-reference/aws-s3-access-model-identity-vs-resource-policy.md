---
title: AWS는 누가 S3 객체를 읽을 수 있는지 어떻게 결정하는가 — 신원 기반 정책, 리소스 기반 정책, 퍼블릭 액세스 차단
date: 2026-12-18
domain: reference
tags: [aws, s3, iam, access-control]
stack: [aws, s3, iam]
summary: AWS가 "허용"을 찾는 두 곳(신원의 정책과 리소스의 정책), 한 계정 안과 계정 사이에서 둘이 결합하는 방식, 그리고 둘 위에 놓인 S3 퍼블릭 액세스 차단의 위치를 위에서 아래로 설명하고, 실제 계정에서 실행한 실습으로 확인한다.
source: handson
env: AWS CLI 2.35.11 (macOS) · 단독 AWS 계정 2개(A는 버킷 소유, B는 테스트 사용자 보유), 둘 다 Organizations에 속하지 않음, 홈 리전 us-east-1 · 테스트 버킷 1개와 IAM 사용자 2명, 모두 실습 후 삭제
verified: 2026-12-18
duration: 읽는 데 20분, 실행 25분
risk: low
---

> **상태.** "모델" 부분은 2026-12-18에 읽은 AWS 문서에서 가져왔다. 실습은 같은 날 실제 계정 두 곳에서 실행했고 출력을 아래에
> 붙였다. A부(버킷 하나의 차단 장치), B부(같은 계정), C부(두 번째 계정)다. 경우 표의 모든 행을 적어도 한 번은 직접 봤다.
> 실행은 한 번, 단독 계정 한 쌍이다. Organizations 안의 계정은 다루지 않았다.

[[aws-account-level-guardrails]](1단계)의 바탕이 되는 개념이다. 계정 전체에 차단 장치를 켜기 전에, 그 장치가 무엇을 보는지
알아야 한다. 가장 큰 개념에서 가장 작은 개념으로 내려가며, 각 단계는 바로 위 단계만 사용한다.

## 모델

### 1단계 — 모든 요청은 하나의 질문이다

AWS는 모든 요청에 같은 질문을 한다. **이 주체(누가)가 이 동작(무엇을)을 이 리소스(어디에)에 해도 되는가?** 기본 답은
거부다. 무언가가 허용하고 **동시에** 아무것도 거부하지 않을 때만 접근이 일어난다.

### 2단계 — "허용"은 두 곳에 쓸 수 있다

| | 신원 기반 정책 (identity-based) | 리소스 기반 정책 (resource-based) |
|---|---|---|
| 붙는 곳 | **누가**: IAM 사용자, 그룹, 역할 | **어디에**: 리소스. 여기서는 S3 버킷 |
| 하는 말 | "이 사람은 이런 일을 해도 된다" | "이런 사람들이 나에게 이런 일을 해도 된다" |
| `Principal`을 적는가? | 아니오. 붙어 있는 대상이 곧 주체다 | **예**. 누구인지 반드시 적는다 |
| S3에서는 | IAM 정책 | **버킷 정책** |

사무실 건물을 떠올리면 쉽다. 신원 정책은 직원이 들고 다니는 **출입증**이다. 그 사람이 열 수 있는 문이 적혀 있다. 리소스
정책은 **한 문 앞의 방문자 명단**이다. 들어올 수 있는 사람이 적혀 있다. 문은 출입증이 허락해서 열릴 수도 있고, 명단이
허락해서 열릴 수도 있다.

### 3단계 — 둘이 결합하는 방식

| 요청하는 사람 | 무엇이 허용해야 하는가 | 이유 |
|---|---|---|
| 버킷과 **같은 계정**의 주체 | 신원 정책 **또는** 버킷 정책. 하나면 충분 | 한 소유자가 양쪽을 모두 통제한다 |
| **다른 계정**의 주체 | *그쪽* 계정의 신원 정책 **그리고** *내* 계정의 버킷 정책. 둘 다 | 소유자가 둘이고 각자 동의해야 한다 |
| 모든 경우 | 어느 정책이든 명시적 `Deny`가 있으면 모든 `Allow`보다 우선한다 | 거부는 최종이다 |

그래서 "다른 계정의 IAM 권한"만으로는 부족하다. 두 동의 중 하나일 뿐이다. SCP, 권한 경계, 세션 정책도 접근을 제한할 수
있고, 그것들도 모두 허용해야 한다.

### 4단계 — 버킷 정책 하나 읽기

문장 하나는 네 부분이다. `Effect`(허용 또는 거부), `Principal`(누가), `Action`(무엇을), `Resource`(어디에).

- `Principal`은 **계정 하나, 사용자 하나, 역할 하나**를 지정할 수 있다. 특정한 사람에게 접근을 주는 것이다.
- `Principal: "*"`는 **모든 주체**를 뜻한다. 어느 계정의 로그인한 사용자든 익명 호출자든 모두 포함한다. 이것이 *퍼블릭*
  허용이다.
- "모두"도 `Action`과 `Resource`로 제한된다. `bucket/*`에 대한 `Action: s3:GetObject`는 모두에게 객체 읽기만 허용할 뿐
  쓰기나 삭제는 허용하지 않는다. 퍼블릭이라고 해서 전체 권한이 아니다.

### 5단계 — 정책 위에 놓인 차단 장치, 퍼블릭 액세스 차단

퍼블릭 액세스 차단(BPA)은 **또 하나의 정책이 아니다.** 리소스 정책 위에 놓여서 **모든 주체**에게 주는 허용만 찾는 차단
장치다. 무언가를 허용해 주지도 않고, 요청이 어디서 왔는지도 보지 않는다.

| 플래그 | 퍼블릭 허용에 하는 일 |
|---|---|
| `BlockPublicPolicy` | 퍼블릭인 새 버킷 정책의 **저장을 거부**한다. 이미 저장된 정책은 건드리지 않는다 |
| `RestrictPublicBuckets` | **이미 저장된** 퍼블릭 정책을 무효로 만든다. AWS 서비스와 버킷 소유 계정의 권한 있는 사용자만 버킷을 쓸 수 있다 |
| `BlockPublicAcls`, `IgnorePublicAcls` | ACL(오래된 방식)에 대한 같은 두 가지 아이디어. 여기서는 다루지 않는다 |

버킷 하나에도, 계정 전체에도 걸 수 있다. 새 버킷은 네 플래그가 모두 켜지고 ACL은 꺼진 채로 만들어진다(2023년 4월부터).
그래서 새 버킷은 이미 보호되어 있고, 차단 장치가 *없는* 버킷을 보려면 일부러 지워야 한다.

**하지 않는 일**이 아래 오해들이 나오는 지점이다.

- 위치로 막지 않는다. 집 네트워크에서 로그인한 IAM 사용자는 영향을 받지 않는다.
- 접근을 주지 않는다. 어디에도 허용이 없는 사용자는 여전히 거부된다.
- 특정 계정을 지정한 허용은 막지 않는다. **단 한 가지 예외**(C-R10에서 확인): S3는 문장 하나라도 퍼블릭이면 그 정책을 퍼블릭으로
  취급한다. 그래서 `Principal: "*"`와 특정 계정 지정이 한 정책에 섞여 있으면 정책 전체가 퍼블릭이고,
  `RestrictPublicBuckets`가 켜져 있으면 특정 계정 문장도 함께 작동하지 않는다.

## 경우 표

"차단 장치"는 이미 저장된 정책에 대한 `RestrictPublicBuckets`다. 명시적 `Deny`는 어디에도 없다고 가정한다.

| # | 누가 | 그 사람의 신원 정책 | 버킷 정책 | 차단 장치 | 접근 | 확인 |
|---|---|---|---|---|---|---|
| 1 | 같은 계정 사용자 | 허용 | 없음 | 무관 | **가능** | 확인함 (B2) |
| 2 | 같은 계정 사용자 | 없음 | 그 사용자를 지정 | 무관 | **가능** | 확인함 (B3b) |
| 3 | 같은 계정 사용자 | 없음 | 없음 | 무관 | **불가** | 확인함 (B1, B3a) |
| 4 | 다른 계정 사용자 | 허용 | 없음 | 무관 | **불가** | 확인함 (C-R4) |
| 5 | 다른 계정 사용자 | 없음 | 그 계정을 지정 | 무관 | **불가** | 확인함 (C-R5) |
| 6 | 다른 계정 사용자 | 허용 | 그 계정을 지정 | 없음 | **가능** | 확인함 (C-R6) |
| 7 | 로그인하지 않은 누구나 | 해당 없음 | `Principal: "*"` 허용 | 없음 | **가능** | 확인함 (A4) |
| 8 | 로그인하지 않은 누구나 | 해당 없음 | `Principal: "*"` 허용 | 있음 | **불가** | 확인함 (A6) |
| 9 | 다른 계정 사용자 | 허용 | 그 계정만 지정 | 있음 | **가능** | 확인함 (C-R9). 같은 계정 버전도 확인함 (B3b) |
| 10 | 다른 계정 사용자 | 허용 | 같은 정책에 그 계정 지정 **그리고** `"*"` | 있음 | **불가** | 확인함 (C-R10a~f) |

7번과 8번은 정책이 같고 차단 장치만 다르다. 이 쌍이 BPA의 핵심이다. 10번은 9번에 숨은 함정이다.

## 먼저 예측한다

다음 절을 읽기 전에 본인의 답을 먼저 적는다.

| 질문 | 내 예측 |
|---|---|
| 1. 다른 계정의 사용자가 자기 계정에서 `s3:GetObject` 권한을 받았다. 내 버킷 정책에는 아무 말도 없다. 읽을 수 있는가? | |
| 2. 그 계정을 지정하는 버킷 정책을 추가했다. BPA를 켜면 그 사용자의 접근이 깨지는가? | |
| 3. BPA가 꺼진 상태에서 `Principal: "*"` 정책이 저장되었고, 이후 BPA를 켰다. 정책은 삭제되는가? 여전히 작동하는가? | |
| 4. 집 네트워크에서 로그인한 IAM 사용자가 BPA가 켜진 상태에서 버킷을 읽는다. 허용되는가? | |
| 5. `BlockPublicPolicy`가 켜져 있고 퍼블릭 정책이 이미 저장되어 있다. 익명 호출자는 여전히 읽을 수 있는가? | |

문서 기준의 답: 1 불가(4번 행). 2 아니오(9번 행). 다만 같은 정책에 `"*"` 문장이 함께 있으면 깨진다(10번 행). 3 삭제되지
않지만 무효가 된다(8번 행). 4 가능하다. BPA는 위치를 보지 않는다. 5 가능하다. 그 플래그는 *저장*만 막는다. 3번과 5번이 가장
직관에 어긋나고, 실습에서 둘 다 확인했다(A6, A5). 4번은 계정 자체의 주체로 확인했다(A6).

## 이것을 배우며 나왔던 오해들

모두 실제로 한 번씩 잘못 든 길이다. 다음 학습자도 같은 길로 들어설 가능성이 커서 적어 둔다.

1. **"BPA는 공개 인터넷을 막는다."** 막는 것은 *모든 주체*에게 주는 허용이지 인터넷 트래픽이 아니다. 어느 네트워크에서든
   로그인한 사용자는 평소처럼 자기 정책으로 판단된다.
2. **"다른 계정은 절대 버킷에 접근할 수 없다."** 계정 하나를 지정한 허용은 퍼블릭이 아니다(9번 행).
3. **"다른 계정의 IAM 권한이면 충분하다."** 절반일 뿐이다. 버킷 소유자도 허용해야 한다(4번 행).
4. **"`Principal: "*"` 허용인데 BPA가 '꺼짐'이라니 모순이다."** '꺼짐'은 허용이 아니라 *차단 장치*를 가리켰다. "차단 장치
   없음" 또는 "차단 장치 있음"으로 말하면 모순이 사라진다. "BPA 꺼짐"은 이중 부정이라 읽기 어렵다.
5. **"계정을 지정한 허용은 BPA에서 항상 살아남는다."** 같은 정책에 퍼블릭 문장이 함께 있으면 아니다(10번 행). 이 페이지의
   바탕이 된 학습에서 너무 단정적으로 말했다가 문서를 읽고 바로잡았고, 이후 C-R10에서 사실임을 확인했다.

## 실습

A는 현재 자격 증명만 있으면 되고, 계정 설정이 아니라 테스트 버킷 하나만 건드린다. B는 같은 계정 안의 루트가 아닌 신원이 필요하다. C는
두 번째 계정이 필요하다. 계정 A가 버킷을 소유하고 계정 B가 테스트 사용자를 가진다. 테스트 파일의 내용은 `hello` 한 단어다. A4와
A5에서 약 1분, C-R10e에서 몇 초 동안 공개되었다. 계정 A에는 실습 전에 버킷도 IAM 사용자도 없었고 실습 후에도 없다. 계정 B에는
원래 있던 IAM 사용자 하나가 있었고 건드리지 않았다. 테스트 사용자는 삭제했다.

### A부 — 버킷 하나의 차단 장치 (루트 자격 증명으로 충분했다)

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

관찰한 결과(계정 ID는 가림):

| 단계 | 관찰 | 해석 |
|---|---|---|
| A1 새 버킷의 `get-public-access-block` | 계정 전체 설정이 없는데도 네 플래그 모두 `true` | 새 버킷은 기본으로 보호된다. 이 계정에서 확인했다 |
| A2 정책 없음, 차단 장치 있음, 익명 GET | `403` | **이것만으로는 아무것도 증명하지 못한다.** 존재하지 않는 키도 `403`이었다(아래 참조) |
| A3 네 플래그를 모두 켠 채 퍼블릭 정책 저장 | `AccessDenied ... because public policies are prevented by the BlockPublicPolicy setting`. 거부된 주체는 **루트 사용자**였다 | 차단 장치가 자신의 플래그 이름을 말해 주고, 루트도 예외가 아니다 |
| A4 버킷 차단 장치를 지우고 같은 정책 저장, 익명 GET | 저장됨, 이어서 `200` | 7번 행: 퍼블릭 정책, 차단 장치 없음 |
| A5 `BlockPublicPolicy`만 켜고 다시 저장, 이어서 익명 GET | 같은 메시지로 저장 거부. 이미 저장된 정책은 그대로 있었고 익명 GET은 여전히 `200` | 그 플래그는 *저장*을 막을 뿐, 저장된 것을 무력화하지 않는다 |
| A6 `RestrictPublicBuckets`만 켜고 익명 GET, 이어서 서명된 GET | 익명 `403`. 서명된 GET은 `hello`를 반환. 퍼블릭 정책은 여전히 저장됨 | 8번 행: 같은 정책이 이제 효력이 없다. 삭제된 것은 아니다 |

### B부 — 한 계정 안에서 신원 정책과 버킷 정책 비교

루트 사용자는 `AssumeRole`을 호출할 수 없고 신원 정책은 루트 사용자를 제한하지도 않는다. 그래서 이 부분은 실제 루트가 아닌
신원이 필요하다. 권한이 없고, 콘솔 비밀번호가 없고, 액세스 키가 하나인 IAM 사용자다. 키의 비밀 값은 화면에 출력하지 않고
권한 600 파일로 바로 저장한다.

```bash
aws iam create-user --user-name handson-lab-reader
umask 077
aws iam create-access-key --user-name handson-lab-reader --query 'AccessKey.[AccessKeyId,SecretAccessKey]' --output text | awk '{print "export AWS_ACCESS_KEY_ID=" $1 "\nexport AWS_SECRET_ACCESS_KEY=" $2}' > lab.env
```

스크립트는 각 경우를 그 사용자로 실행하고 **기대한 결과가 나올 때까지 재시도한다.** IAM 변경이 적용되는 데 몇 초가
걸리기 때문이다. 버킷 이름이 든 `bucket.txt`와 `lab.env`를 읽는다.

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

2026-12-18 출력:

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

| 단계 | 관찰 | 행 |
|---|---|---|
| B1 신원 정책 없음, 버킷 정책 없음 | `AccessDenied` | 3 |
| B2 신원 정책 허용, 버킷 정책 없음 | `OK`, 3번째 시도에서 | 1 |
| B3b 신원 정책 없음, 버킷 정책이 사용자를 지정, 차단 장치 전부 켬 | `OK` | 2. 그리고 이름을 지정한 주체는 차단 장치를 통과한다 |
| B4a 버킷 정책은 허용, 신원 정책에 명시적 `Deny` | `AccessDenied` | 명시적 `Deny`가 이긴다 |
| B4b 신원 정책은 허용, 버킷 정책에 명시적 `Deny` | `AccessDenied` | 어느 쪽에서든 명시적 `Deny`가 이긴다 |

### 정리, 그리고 정리가 끝났다는 증거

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

| 확인 | 관찰 |
|---|---|
| 삭제한 키가 더는 작동하지 않는다 | `InvalidClientTokenId`, **2번째** 시도에서, 약 4초 뒤 |
| 삭제 후 `head-bucket` | `404 Not Found` |
| 실습 후 계정 | IAM 사용자 0명, 버킷 0개, 계정 전체 차단 장치 없음. 실습 전과 같다 |

### C부 — 계정 두 개 사이

계정 B의 관리자 사용자(루트가 아님)가 권한 없고 액세스 키 하나인 테스트 사용자를 하나 더 만들었다. 계정 A의 버킷 정책은 B의
**계정**(`arn:aws:iam::<B_ID>:root`)을 지정했다. 다른 계정의 신원을 들이는 일반적인 방법이다. 6번 행과 9번 행은 차단 장치만
다르다. 10번 행은 `Principal: "*"`와 지정한 계정을 **한 정책에** 넣은 것이다.

스크립트가 일부러 하는 두 가지가 있다. `AccessDenied`는 연속 세 번 나와야 인정한다(제거가 늦게 반영될 수 있기 때문이다).
그리고 `EXIT` trap이 중간에 실패해도 모든 것을 지운다.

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

2026-12-18 출력(계정 ID는 스크립트가 가림):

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

| 단계 | 관찰 | 행 |
|---|---|---|
| R4 B의 신원 정책 허용, 버킷 정책 없음, 차단 장치 있음 | `AccessDenied` x3 | 4 |
| R5 B에 신원 정책 없음, 버킷 정책이 B 계정을 지정, 차단 장치 있음 | `AccessDenied` x3. 정책은 차단 장치를 전부 켠 채로도 저장됨 | 5 |
| R9 신원 정책 허용 **그리고** 버킷 정책이 B 계정 지정, 차단 장치 있음 | `OK` | 9 |
| R6 같은 조건, 버킷 차단 장치 제거 | `OK` | 6 |
| R10a `"*"` **그리고** B 계정이 든 정책 하나, `RestrictPublicBuckets` 켬, B가 읽음 | `AccessDenied` x3 | 10 |
| R10b 같은 순간 계정 A의 루트 | `6` 바이트 읽음 | 차단 장치는 버킷 소유자를 막지 않는다 |
| R10c 같은 순간 익명 GET | `403` | 퍼블릭 부분이 무력화된다 |
| R10d 같은 정책, 차단 장치 끔, B가 읽음 | `OK` | R10a의 원인은 정책이 아니라 차단 장치였다 |
| R10e 같은 정책, 차단 장치 끔, 익명 GET | `200` | 대조군: 실제로 퍼블릭이었다 |
| R10f `"*"` 문장만 제거, 차단 장치 켬, B가 읽음 | `OK` | 퍼블릭 문장을 빼면 B의 접근이 돌아온다 |

R10d와 R10f가 있어야 R10a가 의미를 갖는다. 거부 하나만으로는 정책 오타일 수도 있고 반영 지연일 수도 있다. 같은 정책이
차단 장치를 끄면 통하고, 퍼블릭 문장만 빼면 다시 통한다는 것이 원인을 차단 장치로 좁혀 준다.

정리도 같은 출력에서 확인됐다. 버킷은 `404`, B에는 원래 사용자만 남았고, 비밀 파일은 지워졌다. B 테스트 키는 사용자와 함께
사라졌고, 그 뒤에 따로 호출해 보지는 않았다.

## 검증 체크리스트

- [x] 새 버킷은 아무것도 설정하기 전에 네 플래그가 모두 `true`로 보고된다 (A1)
- [x] 같은 퍼블릭 정책이 차단 장치가 있으면 거부되고, 지우면 `200`을 반환한다 (A3, A4)
- [x] `BlockPublicPolicy`는 새 저장을 거부하지만 저장된 정책은 계속 작동한다 (A5)
- [x] `RestrictPublicBuckets`는 저장된 정책을 익명 호출자에게 무효로 만들지만, 계정 자체의 주체는 여전히 읽는다 (A6)
- [x] 신원 정책만, 또는 버킷 정책만으로도 같은 계정 사용자는 접근할 수 있고, 둘 다 없으면 접근할 수 없다 (B1~B3)
- [x] 어느 쪽 정책이든 명시적 `Deny`는 다른 쪽의 `Allow`를 이긴다 (B4)
- [x] 아무것도 남지 않았다. 키는 거부되고, 버킷은 `404`, 사용자 0명, 버킷 0개
- [x] 두 번째 계정에서 계정 사이 4, 5, 6, 9, 10번 행을 관찰했다 (C)
- [x] 퍼블릭 문장 하나가 정책 전체를 퍼블릭으로 만든다. `RestrictPublicBuckets`가 켜져 있으면 B는 거부되고, 그 문장을 빼면 B가 돌아온다 (R10a, R10f)

## 실제로 겪은 함정

- **익명 요청의 `403`은 거의 아무것도 증명하지 못한다.** 차단 장치가 있고 정책이 없을 때 **존재하지 않는** 키도 `403`을
  반환했다. 익명 호출자에게는 목록 권한이 없고, S3는 어느 쪽인지 알려 주지 않기 때문이다. 이 페이지의 초기 초안은 `404`면
  키가 틀린 것이라고 적었다. 이 결과는 키가 존재함을 보여 주는 서명된 요청(A2), 그리고 나중에 같은 URL에서 나온 `200`(A4)과
  짝지어야만 의미가 있다.
- **내가 처음 쓴 결과 판정 코드는 모든 거부를 빈 문자열로 보고했다.** AWS CLI는 오류를 빈 줄로 시작하는데, 판정 코드가 첫 줄만
  읽었다. 그래서 거부 단계 네 개는 "실패"했고 허용 단계는 통과했다. 거부만 실패하는 실행은 정책 문제처럼 보이지만 실제로는
  판정 코드의 문제였다. 실패가 한 방향에만 몰려 있어서 잡았다. 이제 판정 코드는 출력 전체를 읽고, 알려진 거부 한 건으로
  자체 시험을 한다.
- **IAM 변경은 양방향 모두 즉시 반영되지 않는다.** 허용을 붙인 뒤 두 번 실패하고 세 번째에 통과했다(B2). 더 곤란한 것은
  허용을 지운 뒤에도 사용자가 두 번 더 파일을 읽었다는 점이다(B3a). 지운 직후의 확인 한 번은 거짓으로 통과할 수 있다. 그래서
  기대한 결과가 나올 때까지 재시도하고 시도 횟수를 기록한다.
- **삭제한 키가 잠깐 동안은 작동했다.** 삭제 약 4초 뒤인 2번째 시도에서 거부되었다.
- **루트도 차단 장치에서 예외가 아니다.** A3의 거부는 루트 사용자를 지목했다. 루트로 실행한 스크립트가 정책을 저장하지 못한다면
  권한보다 먼저 퍼블릭 액세스 차단을 의심한다.
- **기본 차단 장치가 10번 행의 함정을 가린다.** `"*"`가 든 정책은 새 버킷에는 저장조차 안 된다. `BlockPublicPolicy`가
  거부하기 때문이다. 섞인 정책을 만들려고 스크립트가 먼저 `BlockPublicPolicy`를 **껐다.** 현실에서 10번 행은 퍼블릭 문장이 전에
  저장되었거나 차단 장치를 켜기 전에 있던 버킷에서 나타난다. 누군가 그 옆에 특정 계정 문장을 추가하고, 왜 아무 효과가 없는지
  의아해한다.
- **거부에는 증인이 필요하다.** R10a만으로는 "거부됨"일 뿐이다. 같은 정책이 차단 장치를 끄거나 퍼블릭 문장을 빼면 B를 통과시킨다는
  R10d와 R10f가 있어야 의미가 생긴다.

## 후속 조치

- [ ] 다음 수업을 쓴다: 버킷 단위 차단 장치와 계정 단위 차단 장치가 서로 다르면 어떻게 되는가
- [ ] 두 계정을 한 Organization에 넣고 C부를 다시 실행해 `aws:PrincipalOrgID` 문장을 추가하고, 조직 소속이 어느 행을 바꾸는지 본다
- [ ] 1단계에서 계정 전체 차단 장치를 켠 뒤 실습을 다시 실행하고, 새 버킷이 달라지는지 기록한다

## 출처

2026-12-18에 검색 결과로 읽은 AWS 문서:
[단일 계정 내 정책 평가](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-basics.html),
[계정 사이 정책 평가](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html),
[S3 스토리지에 대한 퍼블릭 액세스 차단](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html),
[새 버킷의 S3 기본 보안 설정](https://aws.amazon.com/about-aws/whats-new/2023/04/amazon-s3-security-best-practices-buckets-default/),
[IAM 역할로 전환(API)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-api.html).
정책의 문장 하나만 퍼블릭이어도 정책 전체가 퍼블릭이 된다는 예시는 퍼블릭 액세스 차단 가이드의 스페인어판에서 읽었고,
영문판은 다시 읽지 않았다. 그 동작 자체는 이후 C-R10에서 관찰했다.

## 관련 문서

[[aws-landing-zone-handson-ladder]] — 이 문서가 속한 시리즈.
[[aws-account-baseline-audit]] — 0단계. 계정 전체 차단 장치가 설정되어 있지 않다고 보고한다.
[[aws-account-level-guardrails]] — 1단계, 다음 문서. 계정 전체에 차단 장치를 켠다.
