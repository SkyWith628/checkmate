# 개발 가이드

README에서 옮겨 온 실행 정보입니다. 모든 명령은 `web/`에서 실행합니다.

## 환경변수

`.env.local.example`을 `.env.local`로 복사하고 Supabase 대시보드(Settings → API)의 값을 넣습니다.

- `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`: 서버 전용. 클라이언트 코드에 쓰지 않습니다.
- `NEXT_PUBLIC_SITE_URL`: 로컬은 `http://localhost:3000`

## DB 스키마

`supabase/migrations/*.sql`을 순서대로 SQL Editor에서 실행하거나, `supabase/APPLY_ALL.sql`을 한 번에 실행합니다.

## 시드와 관리자 계정

```bash
node --env-file=.env.local scripts/seed-products.mjs                       # 테스트 상품
node --env-file=.env.local scripts/create-admin.mjs <email> <password> [name]  # 관리자 계정
```

관리자 계정으로 로그인하면 우상단 사용자 메뉴에 `/admin`이 나타납니다.

## 명령

| 명령 | 설명 |
| --- | --- |
| `npm run dev` | 개발 서버 |
| `npm run build` | 프로덕션 빌드 |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | eslint |
| `npm run test:e2e` | Playwright E2E (dev 서버 자동 기동) |

## 폴더 구조

```
checkmate/
├─ web/
│  ├─ src/app/                # App Router: (shop) / (auth) / admin
│  ├─ src/components/         # shop · admin · auth · ui
│  ├─ src/lib/                # actions · queries · supabase 클라이언트 · types · validations
│  ├─ src/proxy.ts            # 인증·관리자 라우트 가드
│  ├─ supabase/migrations/    # 스키마 · RLS · RPC · 트리거
│  ├─ scripts/                # seed-products.mjs · create-admin.mjs
│  └─ e2e/                    # Playwright
└─ docs/ARCHITECTURE.md
```
