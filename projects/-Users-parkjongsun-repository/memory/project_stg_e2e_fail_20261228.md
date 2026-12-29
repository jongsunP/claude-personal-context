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
