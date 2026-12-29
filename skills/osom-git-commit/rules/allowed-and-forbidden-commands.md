# 허용·금지 명령어

이 스킬은 **`git add`로 스테이징된 변경 사항만** 커밋합니다. 스테이징되지 않은 파일은 무시합니다.

## 허용된 명령어

- `git diff --cached` — 스테이징된 변경 사항 보기 (`--name-status`, `--name-only`, `-G` 등 조회 옵션 포함)
- `git log --oneline -10` — 최근 커밋 히스토리 보기
- `git commit -F -` — 표준 입력으로 메시지를 전달하여 커밋 생성
- `git log -1` — 직전 커밋 메시지 확인
- `git commit --amend --only -F -` — 이 스킬이 **방금 생성했고 아직 push되지 않은 커밋**에 영문 외 메시지가 검출된 경우에 한해 메시지만 수정

## 커밋 메시지 전달 방식

메시지는 구분자를 작은따옴표로 감싼 heredoc으로 전달합니다. `-m "..."`는 메시지에 포함된 백틱이나 `$(...)`를 셸이 실행할 수 있으므로 사용하지 않습니다.

```bash
git commit -F - <<'COMMIT_MESSAGE'
fix(api): Handle null response from /me endpoint
COMMIT_MESSAGE
```

메시지 본문에 구분자와 똑같은 줄이 있으면 다른 구분자를 사용합니다.

## 금지된 명령어

- `git add *`, `git add .`, `git add -A` — 파일 스테이징은 사용자 책임
- `git commit -a`, `git commit <path>` — 스테이징되지 않은 변경이 포함됨
- `git commit --no-verify`, `git commit -n` — 보안 검사 등의 커밋 훅을 우회하지 않음. 훅이 실패하면 원인을 보고하고 중단
- `git push` 계열 — push는 절대 자동 수행하지 않음
