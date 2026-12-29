# osom-skills

이 저장소는 AI 에이전트 CLI 환경에서 생산성을 높여주는 유용한 에이전트 스킬(Agent Skills) 모음집입니다.

## 🚀 시작하기

`npx skills` 도구를 사용하여 이 저장소의 스킬을 간편하게 관리할 수 있습니다.

### 설치 및 추가

저장소 전체 또는 특정 스킬만 선택하여 설치할 수 있습니다.

```bash
# 모든 스킬 설치 (프로젝트 레벨)
npx skills add osom8979/osom-skills --all

# 전역(Global)으로 모든 스킬 설치 (프로젝트 레벨)
npx skills add osom8979/osom-skills --all -g

# 특정 스킬만 설치 (예: osom-git-commit)
npx skills add osom8979/osom-skills --skill osom-git-commit

# 전역(Global)으로 설치하고 싶은 경우 -g 옵션 추가
npx skills add osom8979/osom-skills --skill osom-git-commit -g
```

### 업데이트

설치된 스킬을 최신 버전으로 업데이트합니다.

```bash
# 프로젝트 스킬 업데이트
npx skills update

# 전역 스킬 업데이트
npx skills update -g
```

### 목록 확인 및 복원

```bash
# 설치된 스킬 목록 확인
npx skills list

# `skills-lock.json` 에서 스킬 복원 (프로젝트 단위)
npx skills experimental_install
```

### 삭제

```bash
# 스킬 삭제 (인터랙티브 모드)
npx skills remove
```

## ⚙️ 프로젝트 ROOT 문서 (선택)

`osom-plan-write`는 프로젝트 루트에 다음 문서가 있으면 읽어서 플랜에 반영합니다. 없으면 `package.json`, `CLAUDE.md` 등 프로젝트 설정에서 확인합니다.

| 파일 | 사용하는 값 |
| --- | --- |
| `COMMANDS.md`   | 포맷·빌드·커밋 등의 명령 (`Format`, `Build/Check`, `Commit` 섹션) |
| `STRUCTURE.md`  | 플랜 저장 위치 (`Plans directory`, 없으면 `docs/plans/`) |
| `GUARDRAILS.md` | 플랜이 지켜야 할 제약 |

## 🛠️ 제공하는 스킬 목록

| 스킬 이름 | 주요 기능 | 주요 키워드 |
| :--- | :--- | :--- |
| [`osom-git-commit`](./skills/osom-git-commit/SKILL.md) | Conventional Commits 명세를 따르는 전문적인 영문 커밋 메시지 자동 생성 및 한국어 번역 제공 | git, commit, conventional commits |
| [`osom-plan-write`](./skills/osom-plan-write/SKILL.md) | 모호한 점을 질문으로 해소한 뒤 Phase별 체크리스트 플랜 파일을 `docs/plans/`에 작성하고 대기 | plan, phase, checklist |

### 사용 중단된 스킬

더 이상 사용하지 않는 스킬은 [`.legacy/`](./.legacy/)에 보관합니다. 유지보수하지 않으며 `--all`로 설치되지 않습니다. 단, `--full-depth` 옵션을 쓰거나 `--skill`로 이름을 직접 지정하면 설치될 수 있습니다.

## 📄 라이선스

이 프로젝트는 [MIT](./LICENSE) 라이선스 하에 배포됩니다.
