---
name: dev-result
description: >-
  Use this skill after implementation to run planned tests and write a verification report
  for future design iterations.
---

# Verify Workflow

## 검증 및 리포트 작성 (구현 완료 후)

1. 계획서에 명시한 **모듈별 테스트**와 프로젝트 기본 검증(린트, 타입체크, 빌드 등)을 모두 실행한다.
2. 아키텍처·모듈·API·데이터 모델에 변경이 있으면 `docs/architecture.md`를 최신 상태로 갱신한다.
3. 아래 양식으로 `docs/dev-reports/YYYY-MM-DD_<작업명>.md` 파일을 생성한다.
4. 생성한 파일 경로를 안내하며 사용자에게 최종 검토를 요청한다.

### 리포트 양식 (`docs/dev-reports/YYYY-MM-DD_<작업명>.md`)

```markdown
# 검증 리포트: <작업명>

- **일자**: YYYY-MM-DD
- **목표**: <계획서의 목표 요약>

## 1. 구현 결과 요약
- 변경/추가된 모듈과 실제 구현 내용

## 2. 모듈별 테스트 결과
| 모듈 | 테스트 항목 | 실행 명령어 | 결과 (Pass/Fail) | 비고 |
| :--- | :--- | :--- | :--- | :--- |
| ... | ... | ... | ... | ... |

## 3. 발견된 이슈 및 트레이드오프
- 구현/테스트 과정에서 확인된 제약사항이나 설계 변경점

## 4. 다음 설계에 반영할 사항
- 다음 작업 시 참고할 개선 포인트, 기술 부채, 재사용 가능한 패턴
```