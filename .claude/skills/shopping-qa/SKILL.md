---
name: shopping-qa
description: |
  쇼핑몰 백엔드(FastAPI)와 프론트엔드(Next.js)의 통합 정합성을 검증한다. API-타입 불일치, 인증 흐름, 비즈니스 로직 버그를 탐지한다.
  다음 요청에서 트리거된다:
  - "QA 해줘", "검증해줘", "테스트해줘", "버그 찾아줘"
  - "API 타입 맞는지 확인해줘", "백엔드-프론트 연동 확인해줘"
  - "쇼핑몰 QA", "통합 테스트 해줘"
  단, 전체 구축 워크플로우 중 QA는 shopping-orchestrate가 담당한다.
---

# 쇼핑몰 QA 검증 스킬

## 검증 철학

"존재 확인"이 아닌 "경계면 교차 비교"를 한다.
파일이 존재하는지 확인하는 것이 아니라, 백엔드 Pydantic 스키마와 프론트엔드 TypeScript 타입을 나란히 읽고 field-by-field 비교한다.

## 검증 순서

### 1단계: API-타입 정합성 검증

**검증 방법:** FastAPI `schemas/` 파일과 TypeScript `types/` 파일을 동시에 읽는다.

체크리스트:
```
[ ] Pydantic 필드 이름 → TypeScript interface 필드 이름 (snake_case ↔ camelCase)
[ ] 필드 타입 호환: Decimal/float(Python) ↔ number(TS), Optional(Python) ↔ | null(TS)
[ ] 중첩 스키마: ProductResponse.category ↔ Product.category 타입
[ ] 목록 응답: Pydantic `List[ProductResponse]` ↔ TS `ProductListResponse.items`
[ ] 날짜: datetime(Python) ↔ string(TS) — ISO 8601 파싱 처리 여부
```

**자주 발견되는 버그:**
- Python `snake_case`를 TypeScript에서 변환 없이 `snake_case`로 받는 경우
- `Optional[str]` (None 가능)을 TS에서 `string` (null 불가)으로 받는 경우
- `Decimal` 타입이 JSON 직렬화 시 문자열로 변환되어 `number` 타입 불일치

### 2단계: 인증 흐름 검증

```
백엔드: POST /auth/login 응답 → { access_token: string, token_type: "bearer" }
프론트: authStore.login() → accessToken 저장 → apiClient 인터셉터 → Authorization: Bearer {token}
보호 엔드포인트: GET /orders → 401 미인증 시 프론트 처리 확인
```

체크리스트:
```
[ ] 로그인 응답 필드명: access_token vs accessToken (변환 처리 여부)
[ ] 토큰 저장 위치: localStorage / sessionStorage / Zustand persist
[ ] 토큰 만료 시 자동 갱신 또는 로그인 페이지 리다이렉트
[ ] 401 응답 처리: apiClient 인터셉터에서 처리하는지 컴포넌트마다 처리하는지
```

### 3단계: 비즈니스 로직 검증

**장바구니 총액:**
```
백엔드: order_items.unit_price × quantity (주문 시점 가격 고정)
프론트: cartStore.totalAmount() = product.price × quantity (현재 가격)
검증: 동일 계산식인지, 소수점 처리 일치하는지 확인
```

**재고 처리:**
```
백엔드: 주문 생성 시 product.stock -= quantity (원자적 처리 여부)
프론트: stock <= 0 시 "품절" 표시, 장바구니 추가 버튼 비활성화
검증: 백엔드 재고 차감 로직과 프론트 UI 조건 일치 여부
```

**주문 상태 enum:**
```
백엔드: OrderStatus enum 정의 (pending/confirmed/shipped/delivered/cancelled)
프론트: 주문 상태 표시 한국어 매핑 (pending → "주문 접수" 등)
검증: 백엔드 enum 값이 프론트 매핑 객체에 모두 포함되는지
```

### 4단계: 에러 응답 처리 검증

체크리스트:
```
[ ] 400 Bad Request: 폼 에러 메시지를 UI에서 표시하는지
[ ] 401 Unauthorized: 인증 만료 시 로그인 페이지로 리다이렉트
[ ] 404 Not Found: 상품 미존재 시 "상품을 찾을 수 없습니다" 표시
[ ] 422 Validation Error: 필드별 에러를 폼에 매핑하는지
[ ] 재고 부족 에러: 장바구니 추가/주문 시 적절한 메시지 표시
```

## 버그 리포트 형식

`_workspace/03_qa/qa_report.md`에 다음 형식으로 작성한다:

```markdown
## QA 검증 보고서

### 검증 일시: {날짜}

### 요약
- 검증 항목: N개
- 통과: N개 / 실패: N개 / 미검증: N개

### 발견된 버그

#### [High] API 응답 타입 불일치 — 장바구니 price 필드
- **위치**: backend/app/schemas/cart.py L23, frontend/types/cart.ts L8
- **증상**: Pydantic이 price를 Decimal로 반환 시 JSON 직렬화 오류 또는 TS string 타입 불일치
- **재현**: GET /cart 호출 후 응답 items[].price 타입 확인
- **예상**: number
- **실제**: "10000.00" (문자열)
- **수정 제안**: Pydantic 모델에 `model_config = {"json_encoders": {Decimal: float}}` 추가

### 통과 항목
- [x] 회원가입/로그인 API 응답 형식
- [x] 상품 목록 페이지네이션

### 미검증 항목 (이유)
- 결제 API: 미구현
```

## 재검증

High 위험도 버그가 수정된 후 해당 항목만 재검증한다.
전체 재검증은 아키텍처 변경이나 대규모 리팩토링 시에만 수행한다.
