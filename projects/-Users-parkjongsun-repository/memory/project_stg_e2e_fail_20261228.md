---
name: project-stg-e2e-fail-20261228
description: 12/28 STG E2E 실패 5건 원인(STG 카테고리 이름 변경)과 E2E 수정 — PR #5160 release/v1.98.0 병합·정리 완료
metadata:
  type: project
---

2026-12-28 stage `02be42530`(v1.98.0) 자동 E2E 실패 5·미실행 20(run 52256695799)은 STG 카탈로그 카테고리 이름 변경 때문이다. id 1203 Restorations→Crown & Bridge, 1204 Cosmetic Solutions→Veneers. DEV는 옛 이름 그대로. 미실행 20건은 serial 후속.

**Why:** FE는 API 이름을 그대로 쓰고, E2E가 이름으로 카테고리를 고른다(crown.ts의 "Restoration" 부분 일치가 Implant Restorations를 누름).

**How to apply:** 수정은 `e2e/clinic/steps/order/order-cases/crown.ts`·`veneer.ts`·`steps/feedback/create-feedback-order.ts`의 카테고리 이름을 환경 차이 대응 + 정확 일치로. 브랜치·수정·STG/DEV 순차 재실행은 사용자 승인 후. 정본 codex-personal-context projects/dentlink-client-e2e.md.

추가(같은 날): STG는 12/24부터 같은 5건 실패. DEV 마지막 12/24 run은 별개 2건 — denture `Co-Cr Frame` 옵션 삭제(DEV 데이터), labShipment 픽업 DHL 실패(12/25 휴일·외부). 수정·검증은 DEV·STG 둘 다.

수정 완료(같은 날, Jira 없음): 워크트리 `worktrees/dentlink-client-stg-e2e-20261228`의 로컬 브랜치 `feat/e2e-catalog-sync`. catalog.ts 환경별 카테고리 상수 + lifecycle 회귀 보강. STG focused 30/30, 로컬+DEV focused 34/34(denture 포함). 미커밋, PR 대상(release/v1.98.0·develop 등)은 사용자 결정.

PR: ab7e2b454 커밋, PR #5160 → release/v1.98.0 리뷰 대기. 새 워크트리는 Git 무시 파일 `coverage-baseline.json`이 없어 pre-push가 '커버리지 하락'으로 막힘 — shared가 base와 같으면 `pnpm coverage:baseline` 후 푸시.

12/29 사용자가 로컬에서 DEV·STG E2E를 직접 돌려 정상 확인(사용자 보고). 남은 것: PR #5160 리뷰·병합, develop 반영.

마감(12/29): 사용자가 #5160 병합(a5699ed32). 워크트리·로컬/원격 브랜치·임시 파일 정리. STG 배포는 사용자 담당. 자동 E2E는 yml·Slack=master, 테스트·runner=배포된 stage 커밋. e2e/·scripts/만 바뀌면 STG Clinic 배포(clinic/** 경로)가 안 돌아 E2E도 안 돎 — 다음 clinic 배포 또는 수동 Office Stage E2E Workflow로 반영.

## 12/31 1.98.0 코드 기준 전체 재확인
- STG(배포본, 로컬 러너): 101 통과·1 실패·2 미실행. 바뀐 상품 구조가 쓰이는 주문 생성은 전부 통과. 실패는 04_labShipment 3 픽업 생성. 달력의 두 번째 유효 날짜가 2027/01/01(신정)로 잡혀 DHL이 "Failed to schedule a pickup"을 반환했고, 후속 4·5는 미실행.
- 로컬 서버+DEV API: 98 통과·3 실패. 픽업은 STG와 같은 신정 문제. 00_signup_step4(/office/find 첫 컴파일 19.3s → 30s 테스트 초과)와 07_billing 4(unpaid 페이지 첫 컴파일 중 20s 이동 대기 초과)는 로컬 next dev 첫 컴파일 지연으로 판단. 재실행으로 확인하지는 않음.
- 자동 DEV E2E는 develop(1.97.1) 코드로 돌아 denture "Co-Cr Frame" 실패가 남는다. develop에 1.98이 들어가면 해소. 12/29 STG 자동 실행(1.98 stage)은 104/104 통과.
- 상품 구조 관련 추가 수정 불필요. 픽업 휴일 처리(제품 달력이 휴일 허용 vs E2E 날짜 선택)는 사용자 결정 사항이며 미조치.
- 12/31 사용자 결정: 확인용 작업본 삭제 완료. 휴일 픽업은 기존 문제라 제품·E2E 모두 그대로 둔다. 카테고리 이름 대응은 #5160(E2E 코드)으로 끝났고, 제품 FE 코드는 API 이름을 그대로 표시하므로 수정할 것이 없다.
- 12/31 12:25 STG 자동 실행(stage 9af782d67, run 52891480875)은 101 통과·1 실패·2 미실행이었다. 실패는 04_labShipment 3번 픽업 생성으로, 리포트상 픽업 날짜가 2027/01/01(신정)이다. 위와 같은 기존 휴일 문제라 사용자와 "현재 FE 조치 없음"으로 확인했다. 1/1 이후에도 같은 실패가 계속되면 다시 본다.
