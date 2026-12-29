# Conventional Commits 형식

커밋 메시지의 제목은 `type(scope): description` 형식으로 구성합니다.

- **type**: [커밋 Type 선택](commit-type-selection.md)의 타입 중 하나 (feat, fix, docs 등)
- **scope**: 선택 사항. 변경 영역을 나타냄 (예: auth, ui, api)
- **description**: 명령형으로 작성된 간단한 요약
- **`!`**: 호환성을 깨는 변경이면 `:` 바로 앞에 붙이고, 본문에 `BREAKING CHANGE:` 푸터로 내용을 적음

예시:

```
feat(auth): Add Google OAuth provider
fix(api): Handle null response from /me endpoint
refactor: Extract shared OAuth callback logic
feat(api)!: Remove v1 endpoints
```
