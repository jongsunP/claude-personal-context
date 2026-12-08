---
name: DL-17588 관리자 기공소 리메이크 통계
description: 12/3 관리자 웹의 회차별 리메이크 이력 구현·웹 및 CSV 검증·커밋 푸시 완료. master 대상 Draft PR #5005 생성 및 CodeRabbit 리뷰 시작.
type: project
---

12/3 구현 완료. `feat/DL-17588@aa5d092d34` 원격 푸시·clean 확인. PVS 단독은 PVS, 둘 다 없으면 스캐너 미입력, 동시 선택은 두 값 모두 표시한다. 모의 API 7행으로 실제 관리자 페이지와 내려받은 CSV를 대조했고 읽기 권한이 없는 역할도 확인했다. 웹 3서비스 타입·lint, DLOS 및 공통 테스트·커버리지 비교 통과. 실제 DEV 주문·배포 검증은 별도다.

## 2026-12-03 master 대상 Draft PR

- CodeRabbit의 표시명 우선 제안 1건은 Jira의 플랫폼 코드 미입력 규칙과 충돌해 기존 동작을 유지했다. 표에 전달되는 이력 값과 CSV 직렬화·재파싱 결과를 입력 8건에서 대조했다. [판정 근거와 답변](https://github.com/Innvoaid/dentlink-client/pull/5005#discussion_r4780006857)을 남겨 해결했고 최종 미해결 0건을 확인했다. 추가 제품 커밋 없이 Draft 상태다.

- 담당 하위 카드 DL-17588을 개발 완료 상태인 Ready for Deploy로 전환했다. [Jira 댓글 45460](https://innovaid.atlassian.net/browse/DL-17588?focusedCommentId=45460)에 회차별 표시 예시, 모의 주문 7건의 표·CSV 일치, 실제 DEV 검증과 PR 병합·배포가 남았음을 기록했다.

- 관리자 웹 [Draft PR #5005](https://github.com/Innvoaid/dentlink-client/pull/5005)를 `feat/DL-17588@aa5d092d34`에서 `master`로 열었다. GitHub Draft 상태·`DRAFT` 라벨·`[WIP] ` 제목을 확인했다. [CodeRabbit 리뷰 시작 응답](https://github.com/Innvoaid/dentlink-client/pull/5005#issuecomment-7366374538)을 확인했다.
- 기존 웹 E2E는 관리자 통계 표나 Export를 사용하지 않아 영향 없음으로 판정했고 PR 생성 전 가드를 통과했다. 모의 응답 7행의 표·CSV 대조는 통과했다. 실제 DEV 주문은 로그인한 탭에 다시 연결하지 못해 대조가 남아 있다.

**초기 조사 기록**

별도 시연 요청으로 같은 커밋의 로컬 브라우저를 실시간 공유해 재검증했다. 2차·3차 행 확인 후 Export CSV 7행 모두 표와 일치했다.

상위 DL-17205(v1.96.0), FE DL-17588 해야 할 일, BE DL-17587 Ready for Deploy. 12/3 상위 댓글 11개·첨부 2개, BE PR #2782, DEV Swagger와 웹 master를 대조했다. N차 행의 히스토리는 원주문부터 N−1까지의 회차·스캐너/PVS·해당 회차 선택 사유이며 삭제된 회차는 건너뛴다. 현행 사유 열은 이번 요청 사유다. 요청 주체는 제외한다. BE는 원본 이력 배열, FE는 표와 CSV 동일 셀 문자열을 담당한다. PVS만 있을 때 표시 문구는 시안·PR과 Jira 문구 차이를 확인할 것. DEV 스키마 확인, STG 스키마 404, 실제 응답·운영 미확인. 제품 코드·Jira·PR 변경 없음.

채팅 `01a2399f-b342-7011-ba0e-ce5e3ba6b2a5`의 실제 웹 워크트리는 `/Users/parkjongsun/Repository/dentlink-client-dl-17588/dentlink-client`다. 채팅 cwd와 Git 경로 일치, detached `023057ab61`, env 6개 상속. 정본은 `codex-personal-context/projects/dentlink-admin-remake-statistics-dl-17588.md`다.
