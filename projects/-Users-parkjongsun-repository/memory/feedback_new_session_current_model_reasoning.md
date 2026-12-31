---
name: 새 세션 모델과 추론은 현재 메인 선택과 동일하게
description: 2026-11-24 최고값 fallback 폐기, 매 생성 시 현재 설정 확인·동일 적용, 기존 세션 유지
type: feedback
---

사용자는 메인 세션의 추론 정도를 직접 변경했다. 앞으로 새 작업 세션 생성 직전에 현재 선택된 모델·추론 정도를 확인하고 둘 다 동일하게 맞춘다.

- 특정 모델/ultra 등 고정값, 앱 전역 기본값, 이전 생성 때 기록, 확인 불가 시 최고값 대체를 사용하지 않는다.
- 이전 turn metadata는 UI 변경 이전일 수 있다. 현재 선택 확인 또는 동일 적용이 불가능하면 그 제한을 설명하고 생성 전에 사용자에게 묻는다.
- 생성 후 실제 적용값을 확인한다. Claude의 지원되는 상속 방식도 현재 메인 설정 확인 후 사용한다.
- 이번 DL-17604 기존 세션은 유지한다. 앞으로 만드는 세션에 적용하며 기존 세션/전역 설정 변경은 하지 않는다.
- 정본: `/Users/parkjongsun/Repository-personal/codex-personal-context/AI_WORKFLOW.md`의 New Session Model And Reasoning Default.
