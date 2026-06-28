---
name: shopping-architect
description: |
  쇼핑몰 시스템 아키텍처를 설계한다. DB 스키마, API 계약, 프론트엔드 스펙 문서를 생성한다.
  다음 요청에서 트리거된다:
  - "쇼핑몰 설계해줘", "API 설계해줘", "DB 스키마 설계해줘"
  - "아키텍처 문서 만들어줘", "시스템 설계 문서 작성해줘"
  단, 실제 코드 구현 요청("만들어줘", "개발해줘")은 shopping-orchestrate가 담당한다.
---

# 쇼핑몰 시스템 설계 스킬

## 설계 순서

DB 스키마 → API 계약 → 프론트엔드 스펙 순으로 설계한다. 순서를 지키는 이유: 데이터 모델이 확정되어야 API 응답 shape을 결정할 수 있고, API가 확정되어야 UI 상태를 설계할 수 있다.

## DB 스키마 설계 기준

쇼핑몰에서 반드시 포함할 테이블:

```sql
users          -- 회원 (id, email, hashed_password, created_at)
categories     -- 카테고리 (id, name, slug, parent_id)
products       -- 상품 (id, category_id, name, description, price, stock, image_url, is_active)
cart_items     -- 장바구니 (id, user_id, product_id, quantity)
orders         -- 주문 (id, user_id, status, total_amount, shipping_address, created_at)
order_items    -- 주문 상세 (id, order_id, product_id, quantity, unit_price)
```

**설계 원칙:**
- `order_items.unit_price`는 주문 시점 가격을 고정 저장한다 (상품 가격 변동 대응)
- `orders.status` enum: `pending → confirmed → shipped → delivered → cancelled`
- 소프트 삭제: `products.is_active = false` (실제 삭제 금지, 주문 이력 보존)

## API 계약 설계 기준

FastAPI 친화적 형식으로 작성한다:

```
인증 관련:
POST /auth/register    — 회원가입 (이메일/비밀번호)
POST /auth/login       — 로그인 → access_token 반환
POST /auth/refresh     — 토큰 갱신

상품:
GET  /products         — 목록 (페이지네이션, 카테고리 필터)
GET  /products/{id}    — 상세
GET  /categories       — 카테고리 목록

장바구니 (인증 필요):
GET    /cart           — 장바구니 조회
POST   /cart/items     — 상품 추가
PATCH  /cart/items/{id} — 수량 변경
DELETE /cart/items/{id} — 항목 삭제

주문 (인증 필요):
POST /orders          — 주문 생성 (장바구니 → 주문 변환)
GET  /orders          — 내 주문 목록
GET  /orders/{id}     — 주문 상세
```

**응답 규칙:**
- 목록 응답: `{"items": [...], "total": N, "page": N, "size": N}`
- 에러 응답: `{"detail": "error message"}` (FastAPI 기본 형식 유지)
- 날짜: ISO 8601 형식 (`2024-01-15T09:30:00Z`)

## 프론트엔드 스펙 설계 기준

**페이지 목록:**
```
/ (홈)                   → 추천 상품, 카테고리 네비게이션
/products                → 상품 목록 (필터, 정렬, 페이지네이션)
/products/[id]           → 상품 상세 (이미지, 설명, 장바구니 담기)
/cart                    → 장바구니 (수량 조절, 삭제, 합계)
/checkout                → 주문 (배송지 입력, 주문 확인)
/orders                  → 내 주문 목록
/orders/[id]             → 주문 상세
/auth/login              → 로그인
/auth/register           → 회원가입
```

**Zustand 스토어 설계:**
```typescript
// 장바구니: 클라이언트 상태 (서버와 동기화)
cartStore: {
  items: CartItem[],
  addItem, removeItem, updateQuantity, clearCart, syncWithServer
}

// 인증: 토큰 + 유저 정보
authStore: {
  user: User | null,
  accessToken: string | null,
  login, logout, refreshToken
}
```

## 산출물 파일 템플릿

각 문서를 아래 구조로 작성한다:

### architecture.md
- 기술 스택 표 (프론트/백/DB/인증)
- 시스템 다이어그램 (텍스트 기반)
- 디렉토리 구조 (backend/, frontend/)
- 환경변수 목록 (.env 키 목록)

### db_schema.md
- 각 테이블별: 컬럼명, 타입, 제약조건, 설명
- 관계 다이어그램 (ERD 텍스트)
- 주요 인덱스 목록

### api_contract.md
- 인증 방식 (Bearer JWT)
- 엔드포인트별: HTTP 메서드, 경로, 인증 여부, 요청 body, 응답 schema, 에러 코드

### frontend_spec.md
- 페이지별: 경로, 컴포넌트 트리, 데이터 소스(서버/클라이언트)
- Zustand 스토어 인터페이스
- TypeScript 핵심 타입 정의
