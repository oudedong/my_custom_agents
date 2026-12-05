---
name: dev-planning
description: >-
  Use this skill whenever starting a feature or refactoring task to produce a
  structured plan (goals, module design, per-module test plan) for user approval
---

# Plan

## 계획서 작성 및 승인 절차 (구현 전 사용자 승인용)

1. 작업 시작 전 아래 양식으로 계획서를 작성하여 `docs/dev-plans/YYYY-MM-DD_<작업명>.md` 파일로 저장한다.
2. 사용자에게 승인을 요청한다. (아티팩트 작성 시 `RequestFeedback: true`로 설정하여 승인을 요청하고, 저장한 계획서 경로도 함께 안내한다.)
3. 사용자의 승인 전에는 코드나 설정 파일을 수정하지 않는다.

### 1. 목표 및 목표 기능
- **목표**: 이 작업으로 달성하려는 핵심 목적
- **목표 기능**:
  - [ ] 기능 1
  - [ ] 기능 2
- **제외 범위 (Out of Scope)**: 이번에 다루지 않는 항목

### 2. 모듈 설계
각 모듈별로 아래 항목을 정리한다.
- **모듈명** (`파일 경로`)
  - **역할**: 담당 책임
  - **인터페이스 / 입출력**: 주요 함수·타입·API 시그니처
  - **의존성**: 참조하거나 호출하는 다른 모듈

### 3. 모듈별 테스트 계획
- **모듈명**
  - 정상 케이스:
  - 예외 / 경계값 케이스:
  - 실행 명령어: