---
title: AWS 계정·랜딩 존 거버넌스 — 쉬운 것부터 어려운 것까지 올라가는 핸즈온 사다리
date: 2026-12-18
domain: reference
tags: [aws, governance, landing-zone, learning-path]
stack: [aws, aws-cli, organizations, control-tower]
summary: 읽기 전용 점검에서 Control Tower, 드리프트, GCP/Azure 대응까지 12단계. 각 단계는 실제 계정에서 실행하도록 쓰인 문서이고, 영향 범위가 작은 순서로 배치해서 처음 다섯 단계는 이 계정 하나만 건드리며 각각 되돌릴 수 있다.
source: handson
env: 단독 AWS 계정 1개를 기준으로 계획함 (CLI, 홈 리전 us-east-1). 지금까지 실행한 것은 0단계뿐이다.
duration: 12단계, 단계당 15–90분
risk: low
---

범위: AWS 멀티 계정 구조(Organizations, OU, Control Tower, 계정 발급과 기준선), 같은 표준을 GCP와 Azure로 확장하는 일,
가드레일(SCP, 권한 경계, 조직 정책, 태깅, 네트워크 분리), 그리고 계정 온보딩·폐기·드리프트 복구.

## 모든 단계는 이렇게 구성한다

1. **예측.** "내 예측" 칸이 비어 있는 질문 표. 명령을 실행하기 *전에* 채운다.
2. **실행.** 실제로 입력한 명령 그대로, ID는 자리표시자로.
3. **일부러 깨뜨려 본다.** 가드레일은 막아야 할 것이 실제로 막히는 것을 보기 전에는 증명된 것이 아니다. 각 단계에
   반드시 실패해야 하는 시도와 그 정확한 오류를 넣는다.
4. **0단계를 다시 실행한다.** [[aws-account-baseline-audit]]를 전후로 돌린다. 사라진 지적 사항이 증거다.
5. **차이.** 예측이 틀렸던 행을 짚는 짧은 절. 이것이 메타인지다.

## 사다리

주제 순서가 아니라 영향 범위 순서로 배치했다. 어느 단계도 앞 단계가 남기지 않은 것을 필요로 하지 않는다.

| # | 문서 | 배우는 것 | 건드리는 것 | 되돌리기 | 상태 |
|---|---|---|---|---|---|
| 0 | [[aws-account-baseline-audit]] | 계정 상태를 읽는다. 각 점검이 어디서 거짓말을 하는가 | 없음 | 해당 없음 | 작성됨, 2026-12-18 실행 |
| 0b | [[aws-s3-access-model-identity-vs-resource-policy]] | "허용"을 쓰는 두 곳, 그리고 퍼블릭 액세스 차단이 무엇을 보고 무엇을 보지 않는가 | 테스트 버킷 1개, 테스트 IAM 사용자 1개 | 둘 다 삭제 | 작성됨, 2026-12-18 실행 (계정 사이 행은 문서 기준) |
| 1 | [[aws-account-level-guardrails]] | 퍼블릭 액세스 차단, EBS 기본 암호화, 비밀번호 정책, 그리고 루트 키에서 벗어나기 | 이 계정 하나 | 항목마다 명령 하나 | 시작 전 |
| 2 | [[aws-iam-permission-boundary]] | 권한 경계가 위임받은 관리자가 만들 수 있는 것의 상한을 정한다 | 테스트 역할 1개 | 역할 삭제 | 시작 전 |
| 3 | [[aws-tag-guardrail-iam-conditions]] | 조건 키로 생성 시점에 태그를 강제하고 거부되는 것을 본다 | 테스트 역할 1개 | 정책 삭제 | 시작 전 |
| 4 | [[aws-default-vpc-cleanup]] | 네트워크 분리는 설계하지 않은 것을 없애는 데서 시작한다 | 기본 VPC 16개 | `create-default-vpc` | 시작 전 |
| 5 | [[aws-detective-baseline]] | CloudTrail, Access Analyzer, 예산 알림. 각각 얼마가 드는가 | 트레일 버킷, 분석기, 예산 | 각각 삭제 | 시작 전 |
| 6 | [[aws-organizations-first-ou]] | 조직과 OU를 만든다. 이 계정이 관리 계정이 된다 | 이 계정이 세상에서 맡는 역할 | 비어 있을 때만 조직 삭제 가능 | **결정 필요** |
| 7 | [[aws-scp-deny-region]] | 리전을 거부하는 SCP. 그리고 SCP가 관리 계정에는 적용되지 않는다는 사실 | **두 번째** 계정 | 정책 분리 | **두 번째 계정 필요** |
| 8 | [[aws-control-tower-landing-zone]] | 랜딩 존, 로그 아카이브·감사 계정, 기준선 | 많은 리소스, 상시 비용 | 어렵다. 자체 폐기 절차가 있다 | **결정 필요** |
| 9 | [[aws-account-vending-and-decommission]] | 계정을 온보딩하고 닫는다. 닫으면 무엇이 지워지고 무엇이 남는가 | 계정들 | 계정 닫기는 느리고 횟수 제한이 있다 | **결정 필요** |
| 10 | [[aws-drift-detect-and-remediate]] | 손으로 바꾸고, 감지하고, 되돌린다 | 관리되는 계정 1개 | 다시 적용 | 시작 전 |
| 11 | [[gcp-azure-governance-parity]] | 같은 표준을 GCP 조직 정책, Azure 관리 그룹·정책으로 옮긴다 | 여기서는 없음 | 해당 없음 | **이 머신에 GCP/Azure 계정과 CLI 없음** |

1~5단계는 이 계정 하나만 바꾸고 각각 되돌릴 수 있다. 5단계는 작은 상시 비용(로그 저장, 예산)이 생길 수 있는데, 이는 문서상의
주장이고 아직 측정하지 않았다. 6~9단계는 이 계정이 세상에서 맡는 위치를 바꾸거나 계정을 새로 만들기 때문에 각각 명시적인
승인을 기다린다. 11단계는 GCP와 Azure 계정이 생기기 전까지는 `field` 문서로밖에 쓸 수 없다.

## 증명된 것과 증명되지 않은 것

0단계는 실행했다. 표의 나머지는 모두 결과가 아니라 계획이고, "필요" 열은 시도해 본 것이 아니라 계획의 주장이다. SCP가 관리
계정에는 적용되지 않는다는 말은 AWS 문서에서 온 것이고, 7단계가 가장 먼저 가정하지 말고 확인해야 할 것이다.

## 후속 조치

- [ ] 이 계정에 AWS Organization을 만들어도 되는지 결정한다 (6단계)
- [ ] 두 번째 계정과 그 계정용 메일 주소를 마련할지 결정한다 (7단계, 9단계)
- [ ] 상시 비용을 감안해 Control Tower를 범위에 넣을지 결정한다 (8단계)
- [ ] GCP 프로젝트와 Azure 구독을 마련하거나, 11단계를 영구히 `field`로 표시한다

## 관련 문서

[[aws-account-baseline-audit]] — 0단계.
[LocalStack — a local AWS that accepts any credentials and ignores your IAM policy](https://handson.metacog.co.kr/#/note/01-install~localstack-local-aws-and-its-limits) (영문) — 이 단계들이 에뮬레이터가 아닌 실제 계정에서 실행되는 이유.
