---
title: 아무것도 바꾸지 않고 AWS 계정의 거버넌스 기준선을 점검한다
date: 2026-12-18
domain: runbook
tags: [aws, governance, landing-zone, audit]
stack: [aws, aws-cli, iam, organizations]
summary: 읽기 전용 스크립트 하나로 AWS 계정 하나의 거버넌스 항목 16개를 약 50초 만에 출력한다. 한 번도 보안 설정을 하지 않은 단독 계정에서 7개가 지적되었고, 그중에는 점검 자체가 루트 사용자의 액세스 키로 실행되고 있다는 사실도 있었다.
source: handson
env: AWS CLI 2.35.11 (macOS, arm64) · 단독 AWS 계정 1개, 루트 사용자 액세스 키로 호출 · 홈 리전 us-east-1 · 활성 리전 17개
verified: 2026-12-18
verifiability: partial
verifiability-note: 보안 설정을 한 적 없는 단독 계정 한 곳, 한 가지 상태에서만 실행했다. 그래서 통과 분기는 루트 MFA에서만 관찰했고, 멤버 계정·조직·Control Tower 상태와 루트가 아닌 읽기 전용 신원은 점검하지 못했다.
duration: 작성 15분, 실행 50초
risk: low
---

[[aws-landing-zone-handson-ladder]]의 0단계다. 이후 모든 단계의 앞뒤로 실행한다. 사라진 지적 사항이 그 단계가 실제로
무언가를 했다는 증거가 된다. 호출하는 것은 `Describe*`, `List*`, `Get*`뿐이라 언제든, 몇 개의 계정에든 안전하게 실행할 수
있다. 다만 한 번에 계정 하나씩만 점검한다.

## 먼저 예측한다 (메타인지는 여기서 시작된다)

1단계를 하기 전에 각 행에 본인의 예측을 적는다. 점수를 매기려는 것이 아니라, 계정에 대한 내 그림이 틀렸던 행을 찾으려는
것이다. 그 행들이 실제 점검에서 놓쳤을 항목이기 때문이다.

| 질문 | 내 예측 | 이 계정 (2026-12-18) |
|---|---|---|
| CLI는 어느 신원을 쓰고 있나? | | **루트 사용자** |
| 계정이 AWS Organization에 속해 있나? | | 아니오 |
| 루트 사용자에게 액세스 키가 있나? | | 예, 1개 |
| 루트 MFA가 켜져 있나? | | 예 |
| IAM 사용자 / 역할은 몇 개인가? | | 사용자 0, 역할 5 (모두 서비스 연결 역할) |
| S3 퍼블릭 액세스 차단이 계정 전체에 설정돼 있나? | | 아니오 |
| EBS 기본 암호화가 켜져 있나? | | 아니오 |
| CloudTrail 트레일, GuardDuty, AWS Config, Access Analyzer가 있나? | | 홈 리전에서 넷 다 없음 |
| 기본 VPC가 있는 리전은 몇 곳인가? | | 17곳 중 16곳 (한 곳은 응답 없음, 아래 참조) |
| 예산 알림이 있나? | | 아니오 |

## 사전 점검

### 1. 지금 읽으려는 계정이 어느 계정인지 확인한다

```bash
aws sts get-caller-identity
```

통과 조건: `Arn`이 의도한 신원이고, 12자리 `Account`가 의도한 계정이다. 프로필이 여러 개라면 오래 남은 `AWS_PROFILE`이
엉뚱한 계정을 점검하게 되는 가장 흔한 원인이다. 스크립트도 첫 줄에 이것을 출력하지만, 읽기 전용이 아닌 작업을 하기 *전에*
먼저 확인한다.

### 2. 스크립트가 읽기 작업만 호출하는지 확인한다

```bash
grep -oE '\$A [a-z0-9-]+ [a-z0-9-]+' aws-baseline-audit.sh | awk '{print $3}' | grep -vE '^(describe|get|list)-'
```

통과 조건: **출력 없음** (그리고 종료 코드 1. `grep -v`가 출력할 줄을 찾지 못했다는 뜻이다). 한 줄이라도 출력되면 `describe-`,
`get-`, `list-`로 시작하지 않는 API 작업이 있다는 뜻이다. 실패하는 모습도 확인했다. 복사본에서
`get-ebs-encryption-by-default`를 `enable-ebs-encryption-by-default`로 바꾸자 그 작업이 출력됐다. 이 점검은 단어가 아니라
*호출*을 본다. 흔히 떠올리는 `grep -E 'create|put|delete|enable'`는 `output`과 `enabled regions`에 걸려서 수정하지 않은
스크립트에서도 14줄을 출력한다.

## 실행

### 1단계 — 스크립트를 저장한다 (되돌릴 수 있음: 파일 하나)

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

### 2단계 — 실행한다

```bash
chmod +x aws-baseline-audit.sh && ./aws-baseline-audit.sh
```

2026-12-18 실행 결과다. 계정 ID는 스크립트가 직접 가린다.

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

오류처럼 보이지만 오류가 아닌 줄이 둘 있다. `budgets none`은 이 계정에 AWS Budgets가 아예 없다는 뜻이다.
`password policy none (IAM default)`는 지적 사항이긴 하지만 여기서는 영향이 거의 없다. 이 계정에는 IAM 사용자가 0명이고,
비밀번호 정책은 IAM 사용자의 콘솔 비밀번호에만 적용되기 때문이다.

롤백: 되돌릴 것이 없다. 실행은 어떤 상태도 바꾸지 않는다.

## 각 줄을 읽는 법 (그리고 줄이 거짓말을 하는 지점)

| 줄 | 뒤에서 실행되는 명령 | 통과로 보는 값 | 알려진 거짓 통과 또는 사각지대 |
|---|---|---|---|
| caller | `sts get-caller-identity` | `:root`가 아닌 ARN | 없음. 다만 이 점검은 어떤 신원으로도 돌아가므로, 절반의 줄을 읽지 못하는 신원으로도 실행된다 |
| in an organization | `organizations describe-organization` | `o-…` 형태의 ID | 그 밖의 오류는 `no`가 아니라 `UNKNOWN`으로 출력된다. 접근 거부는 "조직 없음"이 아니다 |
| root MFA | `iam get-account-summary` → `AccountMFAEnabled` | `1` | *어떤* MFA인지는 알려 주지 않는다. 가상 인증 앱과 하드웨어 키 모두 `1`로 읽힌다 |
| root access keys | 같은 요약 → `AccountAccessKeysPresent` | `0` | 없음 |
| password policy | `iam get-account-password-policy` | 호출이 성공함 | 정책이 있어도 약할 수 있다. 이 점검은 정책이 있다는 사실만 본다 |
| S3 Block Public Access | `s3control get-public-access-block` | 호출이 성공함 | 네 가지 플래그 중 일부가 꺼진 설정도 성공한다. 스크립트는 플래그를 읽지 않는다 |
| EBS encryption by default | `ec2 get-ebs-encryption-by-default` | `True` | **리전별** 설정이다. 홈 리전만 읽는다 |
| default VPC per region | 활성 리전마다 `ec2 describe-vpcs --filters isDefault` | 정책에 따라 다름 | 응답 없는 리전은 `0`이 아니라 `UNKNOWN`으로 출력된다 |
| CloudTrail, GuardDuty, Config, Access Analyzer | `describe-trails`, `list-detectors`, `describe-configuration-recorders`, `list-analyzers` | 0보다 큰 개수 | GuardDuty, Config, Access Analyzer는 리전별이다. 홈 리전의 `0`은 나머지 16개 리전에 대해 아무것도 말해 주지 않는다. `describe-trails`가 다른 리전에서 만든 트레일도 나열하는지는 시험하지 않았다 |
| budgets | `budgets describe-budgets` | 이름이 하나 이상 | 없음 |

점검이 실제로 실패하는 모습을 본 곳은 이렇다. 위에서 `<- finding`이 붙은 줄은 모두 실제 계정에서 출력된 실패다. 보지
못한 곳도 있다. 통과가 출력된 것은 루트 MFA 하나뿐이다. 나머지 점검의 통과 분기는 코드를 읽어서 안 것이지 관찰한 것이
아니며, 이후 단계에서 지적 사항을 고치고 다시 실행해야 비로소 관찰된다.

## 중단 기준 (하나라도 해당하면 멈춘다)

- 첫 줄에 의도한 것과 다른 ARN이나 계정이 나온다.
- 표에 값 대신 `aws: [ERROR]` 원문이 섞여 있다. 이 스크립트의 첫 버전이 예산 줄에서 정확히 그랬다. 표 한가운데의 원문 오류는
  그 줄을 믿을 수 없다는 뜻이지 계정이 괜찮다는 뜻이 아니다.
- `unknown-region detail:`에 설명할 수 없는 리전이 나온다. 이때 "17곳 중 16곳"이라는 수치는 응답한 리전만 센 것이다.

## 검증 체크리스트

- [x] 첫 줄이 의도한 신원과 계정이고, 계정 ID가 `<ACCOUNT_ID>`로 표시된다.
- [x] 모든 행에 값이나 명시적인 `UNKNOWN: …`이 있다. 빈 행이 없고 `aws: [ERROR]` 원문도 없다.
- [x] `enabled regions`가 `aws account list-regions --region-opt-status-contains ENABLED ENABLED_BY_DEFAULT`의 개수와 같다.
- [x] `regions with a default VPC`에 `unknown-region detail` 줄의 리전 수를 더하면 `enabled regions`와 같다.
- [x] 아무것도 바뀌지 않았다. `aws iam get-account-summary`의 `Roles`와 `Users`가 실행 전후 같다.
- [ ] 출력을 보기 *전에* 위 표에 예측을 적었고, 틀린 행을 짚을 수 있다.

## 이 절차에서 실제로 겪은 함정

- **예산이 없는 계정에서는 `length(Budgets)`가 오류를 낸다.** `--query 'length(Budgets)'`가 표 한가운데에
  `invalid type for value`를 출력했다. 응답에 빈 목록이 아니라 `Budgets` 키 자체가 없기 때문이다. 지금 스크립트는
  `Budgets[].BudgetName`을 나열하고 종료 코드를 확인한다.
- **활성 리전 하나가 끝내 응답하지 않았다.** `ec2.ap-southeast-1.amazonaws.com`은 첫 번째 반복문, 별도 확인, 스크립트 두 번의
  실행에서 모두 CLI 연결 시간 초과가 났다. 원인은 진단하지 못했다(이 머신의 네트워크 경로인지 리전 자체인지 둘 다 시험하지
  않았다). `--cli-connect-timeout 5` 없이는 리전별 반복문이 180초를 넘겨 셸이 점검 전체를 백그라운드로 보냈다. 스크립트가
  이 리전을 일부러 `UNKNOWN`으로 출력하는 이유는, `0`으로 보고하면 합계가 완전한 것처럼 보이기 때문이다.
- **macOS에는 `timeout` 명령이 없다.** 확인 작업을 `timeout 30 aws …`로 제한하려던 첫 시도가 `command not found`로
  실패했다. CLI 자체의 `--cli-connect-timeout`과 `--cli-read-timeout`이 그 역할을 한다.
- **내가 처음 쓴 읽기 전용 점검 자체가 틀렸다.** `grep -E 'create|put|delete|update|enable|attach'`는 읽기 전용 스크립트에서
  출력이 없어야 했는데, `output`에 `put`이, `enabled`에 `enable`이 들어 있어서 14줄이 출력됐다. 통과할 수 없는 점검은
  실패할 수 없는 점검만큼 쓸모없고, 이 점검은 문서에 쓰기 전에 실행해 본 덕분에 잡혔다. 사전 점검 2는 이제 API 동사를 본다.
- **점검 자체가 첫 번째 지적 사항이었다.** 이 머신의 유일한 자격 증명이 루트 사용자의 액세스 키라서, 이 문서의 모든 호출이
  루트로 실행됐다. 첫 줄들이 경고처럼 읽히는 이유가 그것이고, 이를 고치는 일은 대충 넘길 것이 아니라
  [[aws-account-level-guardrails]]의 첫 번째 일이다.

## 후속 조치

- [ ] 이 머신에서 `ap-southeast-1`이 응답하지 않는 이유를 찾아 리전 수를 닫는다
- [ ] 스크립트가 홈 리전만이 아니라 모든 리전의 EBS 기본값과 퍼블릭 액세스 차단 플래그 네 가지를 읽도록 확장한다
- [ ] 이후 각 단계의 앞뒤로 이 스크립트를 다시 실행하고 그 차이를 해당 단계 문서에 붙인다
- [ ] 루트가 아닌 읽기 전용 신원으로 스크립트를 돌려 보고 어느 줄이 `UNKNOWN`이 되는지 기록한다

## 관련 문서

[[aws-landing-zone-handson-ladder]] — 이 문서가 0단계인 시리즈.
[LocalStack — a local AWS that accepts any credentials and ignores your IAM policy](https://handson.metacog.co.kr/#/note/01-install~localstack-local-aws-and-its-limits) (영문) — 이 시리즈가 에뮬레이터가 아닌 실제 계정을 쓰는 이유. LocalStack은 어떤 자격 증명도 받아들였고 명시적 Deny도 무시했으므로, 가드레일이 무언가를 거부하는 모습을 보여 줄 수 없다.
