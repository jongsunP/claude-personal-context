---
name: DL-17612 Sample Case 피드백 키워드 FE 영향 검토
description: 2026-11-24 검토·사용자 공유 완료, 기존 API 구조 내 키워드 연결 추가는 FE 변경 불필요, 추가 작업 없이 대기
type: project
---

- 사용자 마감 확인: 내용을 담당자에게 전달했고 이번 검토 완료·FE 추가 작업 없음으로 정리했다. 새 요청/API 구조 변경 전 자동 구현·QA·조회·폴링하지 않는다.
- DL-17612 댓글45277과 연결된 치과 피드백 키워드 Sheet 상품15행을 확인했다. Sample Case 상품 키워드: Seating / Fit, Proximal Contact, Occlusion, Shade.
- 기존 KEYWORD.feedbackCategories[].keywords[]에 키워드를 추가하는 범위라면 FE 변경 불필요. 치과 웹·Office native는 서버 code/label을 map해서 표시하고 선택 code를 answers.optionCodes로 저장한다. Sample Case 하드코딩 제외 없음. Admin도 서버 code/label 기반.
- 웹 관련 피드백 소스는 현재 feat/DL-17604@220694014와 원격 master96bdacda6가 같음. Office main8d620786·Lab main12cd290 원격 일치. 제품·Jira·시트는 미변경.
- BE 변경 실제 API 응답·화면 QA·배포는 미확인. 이후 노출·선택·저장·재조회는 일반 QA 참고이지 이번 FE 검토의 남은 작업이 아니다. 기존 답변 적용 범위는 서버 templateVersion/응답 정책에 달림.
- 정본: /Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-client-order-feedback.md의 2026-11-24 검토. 사용자의 추가 요청 전 구현·실행·재조회하지 않는다.
