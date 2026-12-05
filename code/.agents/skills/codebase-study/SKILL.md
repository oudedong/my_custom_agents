---
name: codebase-study
description: >-
  Use this skill when the user wants to understand, study, or review the current
  codebase structure, module relationships, data models, or execution flows.
---

# Codebase Study

현재 프로젝트의 구조와 동작 원리를 사용자가 체계적으로 학습할 수 있도록 정리한다.

## 학습 문서 작성 절차

1. **범위 파악**: 사용자가 요청한 대상(전체 프로젝트 또는 특정 앱/모듈/기능)을 확인한다.
2. **실제 코드 확인**: 디렉터리 구조, 설정, 모델(스키마), 라우팅(URL), 핵심 로직(뷰·서비스) 파일을 직접 읽고 정확한 파일 경로와 심볼명만 사용한다. (추측 금지)
3. **학습 문서 작성 및 저장**: 아래 양식으로 정리해 `docs/study/YYYY-MM-DD_<주제>.md` 파일로 저장한다.
4. **안내**: 저장한 파일 경로와 함께 핵심 요약 및 학습 포인트를 사용자에게 전달한다.

## 학습 문서 양식 (`docs/study/YYYY-MM-DD_<주제>.md`)

```markdown
# 학습 가이드: <주제 / 범위>

- **작성일**: YYYY-MM-DD
- **대상 범위**: <전체 프로젝트 또는 특정 모듈/기능>

## 1. 한눈에 보는 구조 (Big Picture)
- 이 영역이 해결하려는 문제와 핵심 역할
- 디렉터리 및 모듈 구성 (필요 시 `mermaid` `flowchart`로 의존 관계 시각화)

## 2. 데이터 모델 및 관계
- 주요 모델/테이블, 핵심 필드, 모델 간 관계 (`1:N`, `N:M` 등)
- 필요 시 `mermaid` `erDiagram` 활용

## 3. 핵심 동작 흐름 (End-to-End Flow)
- 대표적인 요청이나 기능이 어떤 파일과 함수를 거쳐 처리되는지 단계별 추적
  1. 진입점 (URL / 엔드포인트)
  2. 처리 로직 (View / Service / Model)
  3. 응답 / 결과 (Template / JSON / DB 반영)

## 4. 핵심 파일 & 심볼 맵
| 파일 경로 | 역할 | 꼭 봐야 할 클래스·함수 |
| :--- | :--- | :--- |
| `...` | ... | `...` |

## 5. 설계 포인트 & 이해 점검 질문
- **설계 포인트**: 현재 구조에서 눈여겨볼 패턴, 장점, 또는 주의할 점(트레이드오프)
- **자가 점검 질문**:
  1. <구조를 이해했는지 스스로 확인해볼 질문 1>
  2. <데이터 흐름이나 예외 처리를 짚어보는 질문 2>
```
