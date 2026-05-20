# 테스트 레이어 격리 — 실행 순서 종속성 준수

테스트는 **자신의 실행 순서까지 로드된 스키마 객체에만 의존**해야 한다. 자기보다 뒤에 로드되는 레이어의 객체(테이블·함수·RPC·뷰)를 setup/seeding 단계에서 호출하면 안 된다.

`pg_prove` 와 일반적인 스키마 부트스트랩 스크립트는 디렉토리·파일명 알파벳 순으로 SQL 을 적용한다. 따라서 디렉토리 prefix(예: `10-`, `70-`, `80-`)는 단순한 정렬용이 아니라 **레이어 경계**다. 뒤 레이어의 객체를 앞 레이어 테스트가 호출하는 것은 layering 위반이며, 다음과 같은 문제를 일으킨다.

- 뒤 레이어를 단독으로 빠르게 테스트할 수 없게 된다 (`pg_prove ./postgres/70-views/` 가 80-apis 의 RPC 가 미적용된 환경에서 실패).
- 뒤 레이어의 RPC 시그니처·동작이 바뀌면 앞 레이어 테스트가 무관해 보이는 곳에서 깨진다.
- "이 테이블/뷰의 단위 테스트가 어디서 끝나고 통합 테스트가 어디서 시작하는지" 경계가 흐려진다.

## 적용 기준

- 테스트 파일이 자기 레이어 prefix 보다 큰 prefix 의 객체를 직접 호출하면 위반.
- 호출 형태는 `SELECT public.<rpc>(...)`, `INSERT ... SELECT ... FROM <view>`, 트리거를 거치는 INSERT 등 어떤 형태든 동일.
- 헬퍼 스키마(`test_helpers.*` 등) 호출은 layering 과 무관하다 — 헬퍼는 전 레이어에서 공유되는 부트스트랩이므로 예외.

## 회피 방법

1. **직접 시딩**: setup 에서 RPC 를 거치지 말고, `INSERT` 로 테이블에 직접 행을 넣는다 (필요하면 superuser 권한으로). 시드의 의미는 "지금 검증 대상의 입력 상태를 만든다"이지 "다른 RPC 의 동작을 거친 결과를 만든다"가 아니다.
2. **헬퍼로 추출**: 시딩이 복잡하면 `test_helpers` 스키마의 헬퍼로 추출해 앞 레이어와 공유한다. 헬퍼 자체는 layering 의 일부가 아니다.
3. **테스트를 뒤 레이어로 이동**: 정말로 뒤 레이어 RPC 의 통합 동작을 검증해야 한다면, 그 테스트는 뒤 레이어(또는 별도의 통합 테스트 디렉토리)에 두고 앞 레이어에는 두지 않는다.

## 예시

### ❌ Bad — 70-views 테스트가 80-apis RPC 로 시딩

```sql
-- postgres/70-views/admins/admin_audit_log_with_actor/90-tests.sql
SELECT test_helpers.set_auth_user('admin@test.com');

-- add_admin / delete_sysconf 은 80-apis/admins 에 정의된다.
-- 70-views 테스트가 이걸 호출하면 layering 위반.
SELECT public.add_admin(public.text_to_uuid('target@test.com'));
SELECT public.delete_sysconf('test.view_seed');
```

### ✅ Good — superuser 권한으로 backing 테이블에 직접 INSERT

```sql
-- postgres/70-views/admins/admin_audit_log_with_actor/90-tests.sql
-- 70-views 테스트는 80-apis 의 RPC 에 의존해선 안 된다.
-- 시드는 backing 테이블에 superuser 권한으로 직접 INSERT.
INSERT INTO public.admin_audit_log (actor_id, action, details, created_at)
VALUES (
    public.text_to_uuid('admin@test.com'),
    'admin.add'::public.admin_audit_action,
    jsonb_build_object('user_id', public.text_to_uuid('target@test.com')),
    '2025-01-01 00:00:00+00'::TIMESTAMPTZ
);
```

## 자체 점검

테스트 파일을 작성·리뷰할 때 다음을 확인한다.

- [ ] 이 테스트가 호출하는 모든 `public.<fn>(...)` 가 자기 레이어 prefix 이하에서 정의되는가?
- [ ] 시드 데이터를 만들 때 RPC 를 거치고 있다면, 그 RPC 의 부수 효과(감사 로그, 트리거 등)에 의도적으로 의존하는가? 그렇지 않다면 직접 INSERT 로 바꾼다.
- [ ] 통합 동작 검증이 필요하면 해당 테스트를 뒤 레이어 또는 통합 테스트 디렉토리로 옮긴다.
