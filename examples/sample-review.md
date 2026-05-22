# Sample Review Output / 샘플 리뷰 출력

Below is an actual review output from `/agy-review` on a Next.js + Supabase landing page project.

다음은 Next.js + Supabase 랜딩 페이지 프로젝트에 `/agy-review`를 실행한 실제 출력입니다.

---

```
═══════════════════════════════════════════════
GEMINI 3.1 PRO 검수 결과
═══════════════════════════════════════════════

전반적으로 잘 작성된 코드입니다. 다만 보안 및 성능 측면에서 몇 가지
짚어야 할 점이 있습니다.

## 🔴 Critical Issues / 심각한 이슈

### 1. Service role key 클라이언트 노출 위험
**파일**: `lib/supabase.ts:12`

```ts
export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY!  // ⚠️
);
```

→ `NEXT_PUBLIC_` prefix가 붙으면 클라이언트 번들에 포함됩니다.
서비스 롤 키는 절대 클라이언트에 노출되면 안 됩니다. RLS를 우회할 수
있어 전체 DB 접근 가능.

**수정**:
```ts
// Server-only client (API routes에서만 사용)
import { createClient } from '@supabase/supabase-js';

export const supabaseAdmin = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!  // NEXT_PUBLIC_ 제거
);
```

### 2. SQL Injection 가능성
**파일**: `app/api/leads/route.ts:34`

```ts
const result = await db.query(
  `SELECT * FROM leads WHERE email = '${email}'`
);
```

→ 파라미터화된 쿼리로 변경 필요.

**수정**:
```ts
const result = await db.query(
  'SELECT * FROM leads WHERE email = $1',
  [email]
);
```

## 🟡 Performance / 성능

### 3. N+1 쿼리
**파일**: `app/dashboard/page.tsx:67-72`

```tsx
{users.map(user => {
  const stats = await fetchUserStats(user.id);  // ⚠️ N+1
  return <UserCard user={user} stats={stats} />;
})}
```

→ Promise.all 또는 단일 JOIN 쿼리로 통합 권장.

**수정**:
```tsx
const stats = await Promise.all(
  users.map(u => fetchUserStats(u.id))
);
return users.map((user, i) => (
  <UserCard user={user} stats={stats[i]} />
));
```

### 4. 이미지 최적화 누락
**파일**: `components/Hero.tsx:8`

```tsx
<img src="/hero.jpg" alt="hero" />
```

→ Next.js의 `<Image>` 컴포넌트 사용 권장 (자동 lazy load + 포맷 변환).

## 🟢 Style & Maintainability / 스타일

### 5. Magic numbers
**파일**: `components/Pagination.tsx:23`

```tsx
const totalPages = Math.ceil(total / 20);  // 20?
```

→ 상수로 추출:
```tsx
const ITEMS_PER_PAGE = 20;
const totalPages = Math.ceil(total / ITEMS_PER_PAGE);
```

### 6. Type assertion 남용
**파일**: `utils/parse.ts:14, 19, 31, 47`

`as any` 4곳 발견. unknown + 타입 가드 권장:

```ts
// Before
const data = JSON.parse(raw) as any;
data.userId;  // 타입 체크 없음

// After
const data: unknown = JSON.parse(raw);
if (typeof data === 'object' && data && 'userId' in data) {
  // data.userId 안전하게 사용 가능
}
```

## 📋 요약

| 우선순위 | 항목 | 위치 |
|---------|------|------|
| 🔴 즉시 | Service role key 노출 | `lib/supabase.ts:12` |
| 🔴 즉시 | SQL Injection | `app/api/leads/route.ts:34` |
| 🟡 권장 | N+1 쿼리 | `app/dashboard/page.tsx:67` |
| 🟡 권장 | next/image 사용 | `components/Hero.tsx:8` |
| 🟢 선택 | Magic numbers | `components/Pagination.tsx:23` |
| 🟢 선택 | Type assertion | `utils/parse.ts` (4곳) |

🔴 항목은 배포 전 반드시 수정 필요. 🟡 항목은 다음 스프린트에서 처리
권장. 🟢 항목은 리팩토링 시 함께 정리.

═══════════════════════════════════════════════

CLAUDE 의견 추가:
- Gemini가 지적한 service role key 노출은 **명백한 보안 이슈**. 즉시 수정.
- SQL Injection은 ORM(Prisma, Drizzle) 사용 중이라면 해당 없음. raw query
  사용 시에만 적용됨. 확인 필요.
- N+1 쿼리는 users 배열 크기에 따라 우선순위 결정. 100건 이하면 무시 가능.
- Type assertion 남용은 동의. 다만 외부 API 응답처럼 진짜 타입 불명인
  경우는 `unknown` + Zod 검증이 더 좋은 패턴.
```

---

## How to interpret review output / 리뷰 출력 해석 방법

Gemini's reviews are structured by severity:

Gemini의 리뷰는 심각도별로 구조화됩니다:

| Severity | Symbol | Meaning |
|----------|--------|---------|
| Critical | 🔴 | Security, data loss, or correctness — fix before merge |
| Performance | 🟡 | Slow but functional — fix when prioritized |
| Style | 🟢 | Maintainability — fix during refactor |

Claude then adds its own opinion at the end, where it may:

이후 Claude가 자체 의견을 추가합니다:

- **Agree** with Gemini's findings / Gemini 지적에 동의
- **Disagree** with framing or priority / 프레이밍이나 우선순위에 이견
- **Add context** Gemini missed / Gemini가 놓친 맥락 추가
- **Suggest fixes** more aligned with your stack / 스택에 더 맞는 수정 제안

This dual-review pattern catches more issues than either model alone.

이 이중 리뷰 패턴은 어느 한 모델만 사용할 때보다 더 많은 이슈를 잡아냅니다.
