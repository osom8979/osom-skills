# 스테이징된 시크릿 검사

커밋 전에 스테이징된 변경에 시크릿이 있는지 검사합니다. 값이 대화나 로그에 노출되지 않도록 **diff 본문을 읽기 전에** 파일명만 출력하는 명령으로 먼저 확인합니다.

## 1. 파일명 검사

```bash
git diff --cached --name-status
```

다음 파일이 추가·수정·이름 변경되었으면 의심 파일로 분류합니다 (삭제는 제외).

- 로컬 환경 변수 파일: dotenv 계열 파일과 환경별 변형, Wrangler 로컬 변수 파일 (단, `example`, `sample`, `template` 접미사가 붙은 예시 파일은 제외)
- 개인 키·인증서 저장소: `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, SSH 개인 키 (단, `*.pub`은 제외)
- 인증 정보 파일: 패키지 매니저 인증 설정, 클라우드 서비스 계정 JSON 등

## 2. 내용 검사

매칭된 값이 아니라 **파일명만** 출력합니다.

```bash
git diff --cached --name-only --diff-filter=d -G'-----BEGIN [A-Z ]*PRIVATE KEY|(AKIA|ASIA)[0-9A-Z]{16}|gh[pousr]_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{22}|xox[abprs]-[A-Za-z0-9-]{10}|sk-[A-Za-z0-9_-]{20}|[sr]k_live_[A-Za-z0-9]{16}|AIza[A-Za-z0-9_-]{35}'
git diff --cached --name-only --diff-filter=d -i -G'(password|passwd|secret|token|api_?key|private_?key)["'\'']?[[:space:]]*[:=][[:space:]]*["'\''][^"'\'']{8,}["'\'']'
```

이 패턴은 모든 시크릿을 찾아내지 못합니다. 이후 diff를 읽다가 시크릿으로 보이는 값을 발견해도 똑같이 처리합니다.

## 의심 항목이 있을 때

- **커밋을 중단**하고 파일 경로와 의심 유형을 보고합니다. 해당 파일의 diff는 출력하지 않으며, 시크릿 값은 응답이나 커밋 메시지에 옮기지 않습니다.
- 사용자가 해당 파일을 확인하고 커밋을 명시적으로 승인한 경우에만 계속합니다. 승인 후에도 그 파일의 diff 본문은 [diff 읽기 범위](diff-reading-scope.md)에 따라 제외하고 읽습니다. 테스트용 더미 값 같은 오탐도 사용자가 판단합니다.
- 스테이징 해제는 사용자가 직접 합니다. 필요하면 `git restore --staged <file>`을 안내합니다.
- 이미 커밋되거나 외부에 노출된 시크릿이라면 키 폐기·재발급을 권고합니다.
