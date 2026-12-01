# CHECKMATE

[![CI](https://github.com/SkyWith628/checkmate/actions/workflows/deploy.yml/badge.svg)](https://github.com/SkyWith628/checkmate/actions/workflows/deploy.yml)

주얼리 쇼핑몰을 Firebase 정적 사이트에서 Next.js + Supabase로 다시 만들면서, 가격·재고·권한 판단을 브라우저에서 데이터베이스로 옮긴 프로젝트입니다. React 웹 프론트엔드 과정 최종 프로젝트 우수상을 받았습니다.

## Overview

처음 사이트는 Firebase에 올린 정적 페이지라서 가격, 할인, 재고 계산을 브라우저가 했습니다. 쇼핑몰에서는 이것이 그대로 구멍이 됩니다. 개발자 도구로 결제 금액을 바꿀 수 있고, 주문이 동시에 들어오면 재고가 음수가 되고, 사지 않은 상품에 "구매 인증" 리뷰를 달 수 있습니다. 그래서 돈과 권한에 관한 판단은 전부 Postgres가 하도록 다시 설계했습니다. 앱 코드에 버그가 있어도 DB가 마지막에 막습니다.

| | |
| --- | --- |
| 기간 | 2026.03 ~ 05 |
| 팀 | 2인 (아래 Team 참고) |
| 결과 | 2026 1학기 React 웹 프론트엔드 과정 최종 프로젝트 우수상, RLS 정책 53개(테이블 24개), Playwright E2E 3종 |

## Features

- **카탈로그**: 카테고리, 컬렉션, 옵션별 이미지, 상품 상세. 정적 생성(SSG/ISR)과 JSON-LD, sitemap.
- **회원**: 이메일 또는 Google 로그인, 마이페이지(주문 내역, 쿠폰, 찜, 구매 인증 리뷰).
- **주문**: 장바구니는 비로그인도 담을 수 있게 localStorage에 두고, 주문은 `place_order` RPC 한 곳에서만 만들어집니다.
- **관리자**: 상품·옵션·주문·회원·쿠폰·FAQ 관리, 운송장 입력과 주문 상태 변경.

실제 PG 결제는 연결하지 않았습니다. 결제 수단은 선택만 받고, 주문은 `pending`으로 생성됩니다.

## Tech Stack

| 영역 | 사용 기술 |
| --- | --- |
| Frontend | Next.js 16 (App Router, Server Components, Server Actions), React 19, TypeScript strict |
| Backend | Supabase (Postgres, Auth, RLS, RPC, 트리거) |
| 검증 | Zod (Server Action에서 다시 검증) |
| UI | Tailwind v4, shadcn/ui, TanStack Query (관리자 화면) |
| Test / CI | Playwright, GitHub Actions (typecheck, lint) |

## Getting Started

Supabase 프로젝트가 하나 필요합니다. 앱은 `web/` 폴더에 있습니다.

```bash
cd web
npm ci
cp .env.local.example .env.local   # Supabase URL, anon key, service role key 입력
```

Supabase SQL Editor에서 `web/supabase/APPLY_ALL.sql`을 실행해 스키마, 정책, 함수를 만든 뒤 개발 서버를 띄웁니다.

```bash
npm run dev          # http://localhost:3000
npm run typecheck && npm run lint
```

테스트 상품과 관리자 계정을 만드는 스크립트, E2E 실행법은 [docs/guides/dev.md](docs/guides/dev.md)에 있습니다.

## Architecture

```mermaid
flowchart LR
  B[브라우저<br/>장바구니 localStorage] -- 상품 조회 --> RSC[Server Components]
  B -- 주문 · 리뷰 · 찜 --> SA[Server Actions<br/>Zod 재검증]
  RSC --> DB
  SA --> RPC[place_order RPC<br/>한 트랜잭션]
  SA --> DB
  RPC -- 가격 확정 · 재고 차감 · 쿠폰 검증 --> DB[(Postgres<br/>RLS 53개 정책)]
  DB --> T[트리거<br/>권한 필드 보호 · 구매 인증 · 가입 시 프로필]
```

브라우저가 보내는 것은 "어떤 상품을 몇 개"뿐입니다. 금액은 `place_order`가 DB의 가격과 쿠폰으로 다시 계산하고, 주문과 주문 상품 테이블에는 INSERT 정책이 없어서 이 함수를 거치지 않고는 주문을 만들 수 없습니다. 스키마와 정책 전체는 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)에 있습니다.

## Design Decisions

**1. 주문은 RPC 하나로만 만들게 했습니다.**
가격과 쿠폰 계산을 Server Action에 두면 서버이긴 하지만, 다른 경로가 생길 때마다 같은 검사를 다시 넣어야 합니다. `place_order`를 `security definer` 함수로 만들고 주문 테이블의 직접 INSERT를 막아, 금액을 정하는 곳을 하나로 줄였습니다. 대신 주문 로직이 PL/pgSQL에 있어서 TypeScript 쪽 타입 검사와 디버깅 도구를 쓸 수 없습니다.

**2. 재고는 행 잠금과 한 트랜잭션으로 차감합니다.**
재고를 확인하고 빼는 사이에 다른 주문이 끼면 재고가 음수가 됩니다. RPC 안에서 상품 행을 `SELECT ... FOR UPDATE`로 잠그고, 재고가 모자라거나 쿠폰이 맞지 않으면 예외를 던져 주문 전체를 되돌립니다. 같은 상품 주문은 잠금 때문에 줄을 서므로, 인기 상품에 주문이 몰리면 그만큼 기다립니다.

**3. 권한은 앱 코드가 아니라 RLS와 트리거로 막았습니다.**
권한 검사를 코드에만 두면 한 경로만 빠뜨려도 뚫립니다. 일반 회원이 자기 등급이나 역할을 바꾸지 못하게 하는 트리거(`protect_profile_fields`), 주문 이력이 있을 때만 리뷰에 구매 인증을 붙이는 트리거(`set_review_verified`)를 두고, Server Action에서도 관리자 여부를 다시 확인합니다. 정책이 53개로 늘어서, 새 테이블을 만들 때마다 정책을 같이 써야 하는 부담이 생겼습니다.

## Testing

- Playwright E2E 3종: 로그인, 카탈로그, 관리자 화면 (`web/e2e/`). 실행하려면 Supabase 연결이 필요합니다.
- GitHub Actions가 push와 PR마다 `typecheck`, `lint`를 돌립니다.

## Team

| 역할 | 담당 |
| --- | --- |
| 본인 | Next.js + Supabase 재설계 전체: DB 스키마, RLS, 주문 RPC, 관리자 화면, CI, E2E |
| 팀원 (학과 후배) | 기존 Firebase 정적 사이트: 상품·컬렉션 페이지, 옵션별 이미지, SEO 정리 |

## Documentation

- [아키텍처](docs/ARCHITECTURE.md) · [개발 가이드](docs/guides/dev.md)

## License

[MIT](LICENSE)
