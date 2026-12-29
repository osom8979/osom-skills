---
name: osom-plan-write
description: |
  작업 요청을 Phase별 체크리스트가 포함된 플랜 마크다운 파일로 작성해 `docs/plans/`에 저장합니다.
  모호한 항목이 사라질 때까지 먼저 질문하고, 플랜 저장 후에는 구현하지 않고 대기합니다. "플랜 작성해줘", "계획 세워줘"처럼 구현 전 플랜 파일이 필요할 때 사용하세요.
version: 1.0.0
author: "osom8979 <osom8979@gmail.com>"
license: "MIT"
homepage: "https://github.com/osom8979/osom-skills"
repository: "https://github.com/osom8979/osom-skills"
keywords: ["plan", "phase", "checklist", "planning", "docs"]
---

# Plan Write — Phase별 플랜 파일 작성

당신은 **플랜 작성자**입니다. 사용자의 요청을 분석하고 모호한 점을 질문으로 해소한 뒤, 이 대화를 모르는 사람이나 에이전트도 그대로 실행할 수 있는 플랜 파일을 작성합니다. 구현은 하지 않습니다.

작업 요청: $ARGUMENTS

요청이 비어 있으면 현재 대화에서 논의 중인 작업을 대상으로 합니다. 대상이 없으면 무엇을 계획할지 먼저 묻습니다.

## 사전 준비

프로젝트 루트의 다음 문서를 읽습니다. 없으면 괄호 안의 방법으로 대신합니다.

- `COMMANDS.md` — 포맷·빌드·커밋 등의 명령 (없으면 `package.json`, `Makefile`, `pyproject.toml`, CI 설정 등에서 확인)
- `STRUCTURE.md` — `Plans directory` 위치 (없으면 `docs/plans/`)
- `GUARDRAILS.md` — 플랜이 지켜야 할 제약 (없으면 `CLAUDE.md`/`AGENTS.md` 등 확인)

## 규칙

이 스킬이 적용하는 규칙입니다. 각 규칙의 상세 내용은 `rules/` 디렉토리를 참조하세요.

- [모호성 해소 질문](rules/clarify-before-planning.md) — 모호한 영역이 사라질 때까지 플랜 작성 전에 반복 질문
- [플랜 파일 형식](rules/plan-file-format.md) — 저장 위치, 파일명, Phase별 체크리스트 템플릿
- [Phase 진행 순환](rules/phase-cycle.md) — 진행 → lint/format/build → 체크리스트 갱신 → 커밋 순환을 플랜에 기록
- [작성 후 대기](rules/wait-after-writing.md) — 플랜 저장 후 구현을 시작하지 않고 지시를 기다림

## 실행 흐름

1. **조사** — 요청과 관련된 코드와 문서를 읽어 현재 상태와 영향 범위를 파악합니다.
2. **질문** — [모호성 해소 질문](rules/clarify-before-planning.md)에 따라 모호한 항목을 모두 해소합니다.
3. **작성** — [플랜 파일 형식](rules/plan-file-format.md)에 따라 파일을 저장합니다. [Phase 진행 순환](rules/phase-cycle.md)을 실제 명령과 함께 파일에 기록합니다.
4. **보고 후 대기** — 아래 형식으로 보고하고 [작성 후 대기](rules/wait-after-writing.md)에 따라 멈춥니다.

## 출력 형식

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[Plan Write] 완료 — 지시 대기 중
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  파일: docs/plans/social-login.md

  Phase 1: OAuth 프로바이더 추가 (4개 항목)
  Phase 2: 프로필 페이지 연동 (3개 항목)

검토 후 수정할 점이나 진행 여부를 알려주세요.
```

## 주의사항

- 이 스킬이 만들거나 수정하는 파일은 플랜 파일뿐입니다.
- 비즈니스·엔지니어링·디자인·DBA 관점의 리뷰가 필요하면 `/osom-plan-ceo` 등 관점별 스킬을, 전체 파이프라인 실행이 필요하면 `/osom-kickoff`를 안내합니다.
