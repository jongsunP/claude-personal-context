---
name: 기공소 가입 주소 검색 DL-17594
description: 기공소 웹 주소 검색 스크립트의 도메인 조사와 전용 작업본
type: project
---

2026-12-03 기공소 웹 일반 가입의 주소 검색 CDN 변경을 `feat/DL-17594`의 `a4a45228d`로 푸시했다. 실제 카카오에서 서울시청 주소를 선택해 폼의 한글 값과 화면의 영문·우편번호를 확인했다. PR·배포 대기. [Git 체크포인트](/Users/parkjongsun/Repository/codex-personal-context/projects/dentlink-lab-signup-postcode-dl-17594.md)

같은 가입 화면에서 정부서울청사 주소도 선택해 영문과 우편번호 `03171` 반영을 확인했다. 가입 제출 전까지 검증했고 사용자 요청으로 대기한다.

이후 기공소 웹 [Draft PR #5004](https://github.com/Innvoaid/dentlink-client/pull/5004)를 master 대상으로 열었다. CodeRabbit이 `a4a45228d`의 전체 리뷰를 마쳤고 수정 요청·미해결 스레드는 0건이었다. 앱 수정 대상은 없다.

본인 담당 하위 작업 DL-17594를 Ready for Deploy로 전환하고 검증 및 미배포 상태를 [댓글 45462](https://innovaid.atlassian.net/browse/DL-17594?focusedCommentId=45462)에 기록했다.

PR #5004가 `release/v1.96.0`에 병합됐다. 같은 작업본에서 릴리즈 `e6c1de077` 기준 새 후속 브랜치 `feat/DL-17594-certification-postcode`를 만들고 Lab의 `react-daum-postcode`를 4.0.0으로 갱신했다. 사용하지 않는 정보 수정 모달을 포함한 모든 주소 검색 호출이 새 CDN을 쓰고 설치된 실행 번들에 구 CDN은 없다. 타입 검사와 실제 가입 화면의 서울시청 주소 선택·영문 표시·우편번호 04524를 확인했다. 가입 제출 전 종료했으며 후속 커밋 `2e67399ef`를 푸시하고 릴리즈 대상 일반 [PR #5008](https://github.com/Innvoaid/dentlink-client/pull/5008)을 열었다. [CodeRabbit 자동 리뷰](https://github.com/Innvoaid/dentlink-client/pull/5008#issuecomment-7368932651)는 패키지 선언에 수정 요청 0건이며 잠금 파일은 필터에서 제외됐다. 본인 하위 카드 [댓글 45472](https://innovaid.atlassian.net/browse/DL-17594?focusedCommentId=45472)에 검증 결과와 PR을 남겼으며 병합 대기 중이다.
