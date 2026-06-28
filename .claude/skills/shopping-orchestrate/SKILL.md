---
name: shopping-orchestrate
description: |
  쇼핑몰(Next.js + FastAPI) 구축을 오케스트레이션한다. 시스템 설계 → 백엔드/프론트엔드 병렬 개발 → QA 검증의 전체 워크플로우를 조율한다.
  다음 표현이 포함된 요청에서 반드시 이 스킬을 트리거한다:
  - "쇼핑몰 만들어줘", "쇼핑몰 개발해줘", "쇼핑몰 구현해줘"
  - "상품/장바구니/주문/결제/회원 기능 만들어줘"
  - "쇼핑몰 다시 실행", "쇼핑몰 업데이트", "이전 결과 기반으로 수정"
  - "백엔드/프론트엔드 수정해줘", "API 추가해줘", "페이지 추가해줘"
---

# 쇼핑몰 오케스트레이터

**실행 모드: 하이브리드**
- Phase 1 (설계): 서브 에이전트 — architect 단독 작업
- Phase 2 (개발): 에이전트 팀 — backend-dev + frontend-dev 병렬 협업
- Phase 3 (QA): 서브 에이전트 — qa-engineer 독립 검증

## Phase 0: 컨텍스트 확인

워크플로우 시작 전 기존 작업물을 확인하여 실행 모드를 결정한다.

```
_workspace/ 미존재 → 초기 실행 (Phase 1부터 전체 실행)
_workspace/ 존재 + 부분 수정 요청 → 부분 재실행 (해당 Phase만 재호출)
_workspace/ 존재 + 새 입력 → 새 실행 (기존 _workspace를 _workspace_prev/로 이동 후 재시작)
```

## Phase 1: 시스템 설계 (서브 에이전트)

**실행 모드:** 서브 에이전트 (architect 단독)

architect 에이전트를 호출하여 시스템 설계를 진행한다.

```
Agent(
  agent_file: ".claude/agents/architect.md",
  model: "opus",
  prompt: """
  쇼핑몰 시스템을 설계하라. 기술 스택: Next.js 14(프론트) + FastAPI(백엔드) + PostgreSQL.
  기능 범위: 상품 목록/상세, 장바구니/주문, 회원/인증.

  다음 4개 문서를 _workspace/01_design/ 에 생성하라:
  1. architecture.md — 전체 구조, 디렉토리 레이아웃
  2. db_schema.md — 테이블 정의 (users, products, categories, cart_items, orders, order_items)
  3. api_contract.md — 모든 엔드포인트 (메서드, 경로, 요청/응답 스키마, 인증 여부)
  4. frontend_spec.md — 페이지 목록, 컴포넌트 구조, Zustand 스토어 설계

  완료 후 "설계 완료: _workspace/01_design/" 메시지를 반환하라.
  """
)
```

설계 문서 생성 후 Phase 2로 진행한다.

## Phase 2: 병렬 개발 (에이전트 팀)

**실행 모드:** 에이전트 팀 (backend-dev + frontend-dev)

두 개발자를 팀으로 구성하여 병렬 개발을 진행한다. 팀원들은 SendMessage로 직접 통신한다.

### 팀 구성

```
TeamCreate(
  team_name: "dev-team",
  members: ["backend-dev", "frontend-dev"]
)
```

### 작업 할당

```
TaskCreate([
  {
    id: "backend-setup",
    assignee: "backend-dev",
    title: "FastAPI 프로젝트 초기 설정 및 핵심 모델 구현",
    description: """
    1. _workspace/01_design/db_schema.md, api_contract.md 를 읽는다
    2. backend/ 디렉토리 구조 생성
    3. SQLAlchemy 모델 구현 (users, products, categories, cart_items, orders, order_items)
    4. Alembic 마이그레이션 설정
    5. JWT 인증 (회원가입, 로그인, 토큰 갱신)
    완료 시 frontend-dev에게 "백엔드 인증 API 준비됨: POST /auth/register, POST /auth/login" 통보
    """,
    dependencies: []
  },
  {
    id: "backend-products",
    assignee: "backend-dev",
    title: "상품 API 구현",
    description: """
    상품 목록(GET /products), 상품 상세(GET /products/{id}), 카테고리 목록(GET /categories) API 구현
    완료 시 frontend-dev에게 "상품 API 준비됨" 통보
    """,
    dependencies: ["backend-setup"]
  },
  {
    id: "backend-cart-order",
    assignee: "backend-dev",
    title: "장바구니/주문 API 구현",
    description: """
    장바구니 CRUD, 주문 생성, 주문 조회 API 구현
    완료 시 frontend-dev에게 "장바구니/주문 API 준비됨" 통보
    """,
    dependencies: ["backend-products"]
  },
  {
    id: "frontend-setup",
    assignee: "frontend-dev",
    title: "Next.js 프로젝트 초기 설정",
    description: """
    1. _workspace/01_design/frontend_spec.md, api_contract.md 를 읽는다
    2. frontend/ 디렉토리 구조 생성
    3. Tailwind CSS, Zustand, TanStack Query 설정
    4. lib/api/ 클라이언트 기반 설정 (baseURL, 인증 헤더, 에러 처리)
    5. 공통 UI 컴포넌트 (Button, Input, Loading, ErrorBoundary)
    """,
    dependencies: []
  },
  {
    id: "frontend-auth",
    assignee: "frontend-dev",
    title: "인증 UI 구현 (로그인, 회원가입)",
    description: """
    app/auth/ 페이지, 폼 컴포넌트, JWT 토큰 저장/갱신 로직 구현
    백엔드 인증 API 미완성 시 목 데이터 사용
    """,
    dependencies: ["frontend-setup"]
  },
  {
    id: "frontend-products",
    assignee: "frontend-dev",
    title: "상품 목록/상세 페이지 구현",
    description: """
    app/(shop)/ 상품 목록, 상품 상세 페이지, ProductCard 컴포넌트 구현
    """,
    dependencies: ["frontend-auth"]
  },
  {
    id: "frontend-cart-order",
    assignee: "frontend-dev",
    title: "장바구니/주문 페이지 구현",
    description: """
    app/cart/, app/checkout/ 페이지, Zustand 장바구니 스토어, 주문 흐름 구현
    """,
    dependencies: ["frontend-products"]
  }
])
```

### 팀 실행 및 모니터링

팀원들이 작업을 수행하는 동안:
- backend-dev와 frontend-dev가 SendMessage로 API 변경 사항을 실시간 공유한다
- 의존 관계에 따라 작업이 순차적으로 진행된다
- 개발 완료 후 산출물이 `backend/`, `frontend/` 디렉토리에 저장된다

## Phase 3: QA 검증 (서브 에이전트)

**실행 모드:** 서브 에이전트 (qa-engineer 단독)

팀 해체 후 qa-engineer를 호출한다.

```
Agent(
  agent_file: ".claude/agents/qa-engineer.md",
  model: "opus",
  prompt: """
  쇼핑몰 백엔드(backend/)와 프론트엔드(frontend/)의 통합 정합성을 검증하라.

  검증 항목:
  1. FastAPI Pydantic 스키마 ↔ TypeScript 타입 필드 비교 (snake_case/camelCase 포함)
  2. 인증 흐름: JWT 발급 → Authorization 헤더 설정 → 보호 엔드포인트 접근
  3. 장바구니 총액 계산 로직 (백엔드 vs 프론트엔드)
  4. 주문 상태 enum 값 일치 여부
  5. 에러 응답(400/401/404/422)의 프론트엔드 처리

  결과를 _workspace/03_qa/qa_report.md 에 저장하라.
  버그 발견 시 심각도(High/Medium/Low)와 재현 단계를 명시하라.
  """
)
```

## Phase 4: 결과 보고

사용자에게 다음을 요약 보고한다:
1. 생성된 파일 목록 (backend/, frontend/ 주요 파일)
2. 실행 방법 (`backend/` uvicorn 명령, `frontend/` npm dev 명령)
3. QA 결과 요약 (`_workspace/03_qa/qa_report.md` 주요 내용)
4. 남은 작업 (미구현 항목, 권장 다음 단계)

피드백을 요청한다: "결과에서 개선할 부분이 있나요?"

## 에러 핸들링

| 상황 | 처리 방식 |
|------|----------|
| architect 설계 실패 | 기본 쇼핑몰 구조로 대체하고 사용자에게 알림 |
| backend-dev 작업 중단 | 완성된 부분까지 저장하고 frontend-dev는 목 데이터로 계속 진행 |
| frontend-dev 작업 중단 | backend-dev 결과물만 최종 보고, 프론트엔드 미완성 명시 |
| API 스펙 충돌 | architect에게 중재 요청, 최신 합의 내용으로 양쪽 수정 |

## 데이터 전달 경로

```
architect → _workspace/01_design/ → backend-dev, frontend-dev (파일 기반)
backend-dev ↔ frontend-dev (SendMessage — 실시간 API 변경 통보)
backend/ + frontend/ → qa-engineer (파일 기반)
qa-engineer → _workspace/03_qa/ → 사용자 (파일 기반)
```

## 테스트 시나리오

### 정상 흐름
1. "쇼핑몰 만들어줘" → Phase 0 확인(_workspace 없음) → Phase 1 설계 → Phase 2 개발 → Phase 3 QA → 결과 보고

### 부분 재실행
1. "장바구니 API에 수량 변경 기능 추가해줘" → Phase 0 확인(_workspace 있음, 부분 수정) → backend-dev만 재호출 → qa-engineer 재검증

### 에러 흐름
1. architect가 api_contract.md 생성 실패 → 기본 REST 패턴으로 대체 템플릿 사용 → 개발 계속
