---
name: shopping-frontend
description: |
  Next.js 14 App Router 기반 쇼핑몰 프론트엔드를 구현한다. TypeScript, Tailwind CSS, Zustand, TanStack Query를 사용한다.
  다음 요청에서 트리거된다:
  - "프론트엔드 만들어줘", "Next.js 개발해줘", "UI 구현해줘"
  - "상품 페이지 만들어줘", "장바구니 UI", "로그인 페이지", "주문 페이지"
  - "컴포넌트 추가해줘", "페이지 수정해줘", "UI 개선해줘"
  단, 전체 쇼핑몰 구축 요청은 shopping-orchestrate가 담당한다.
---

# Next.js 프론트엔드 개발 스킬

## 시작 전 필수 확인

`_workspace/01_design/frontend_spec.md`와 `api_contract.md`가 존재하면 반드시 읽고 시작한다.
없으면 shopping-architect 스킬의 기준을 참고하여 자체적으로 페이지 구조를 결정한다.

## 프로젝트 초기 설정

### package.json 핵심 의존성
```json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "typescript": "^5.0.0",
    "tailwindcss": "^3.4.0",
    "zustand": "^4.5.0",
    "@tanstack/react-query": "^5.0.0",
    "axios": "^1.6.0"
  }
}
```

### 디렉토리 구조
```
frontend/
├── app/
│   ├── layout.tsx           (루트 레이아웃 — Providers 포함)
│   ├── page.tsx             (홈 페이지)
│   ├── (shop)/
│   │   ├── products/
│   │   │   ├── page.tsx     (상품 목록)
│   │   │   └── [id]/page.tsx (상품 상세)
│   ├── cart/page.tsx
│   ├── checkout/page.tsx
│   ├── orders/
│   │   ├── page.tsx
│   │   └── [id]/page.tsx
│   └── auth/
│       ├── login/page.tsx
│       └── register/page.tsx
├── components/
│   ├── ui/                  (Button, Input, Badge, Spinner)
│   └── features/
│       ├── product/         (ProductCard, ProductList, ProductDetail)
│       ├── cart/            (CartItem, CartSummary)
│       └── auth/            (LoginForm, RegisterForm)
├── lib/
│   ├── api/
│   │   ├── client.ts        (axios 인스턴스 설정)
│   │   ├── auth.ts          (인증 API 함수)
│   │   ├── products.ts      (상품 API 함수)
│   │   └── orders.ts        (주문 API 함수)
│   └── store/
│       ├── cartStore.ts     (Zustand 장바구니)
│       └── authStore.ts     (Zustand 인증)
├── types/
│   ├── product.ts
│   ├── order.ts
│   └── auth.ts
└── next.config.ts
```

## API 클라이언트 패턴

컴포넌트에서 직접 fetch를 사용하지 않는다. 반드시 `lib/api/` 래퍼를 통한다.

```typescript
// lib/api/client.ts
import axios from 'axios'

export const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000',
})

// 요청 인터셉터: 토큰 자동 첨부
apiClient.interceptors.request.use((config) => {
  const token = useAuthStore.getState().accessToken
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

// lib/api/products.ts
export async function getProducts(params?: { category?: string; page?: number }) {
  const { data } = await apiClient.get<ProductListResponse>('/products', { params })
  return data
}
```

## 타입 정의 패턴

FastAPI Pydantic 스키마와 1:1 대응하는 TypeScript 타입을 정의한다.
snake_case → camelCase 변환은 API 클라이언트 레이어에서만 처리한다.

```typescript
// types/product.ts
export interface Product {
  id: number
  categoryId: number
  name: string
  price: number
  stock: number
  imageUrl: string | null
  isActive: boolean
}

export interface ProductListResponse {
  items: Product[]
  total: number
  page: number
  size: number
}
```

## Server vs Client Component 기준

| 컴포넌트 유형 | 기준 | 예시 |
|-------------|------|------|
| Server Component (기본) | 데이터 fetch만, 인터랙션 없음 | 상품 목록 페이지, 상품 상세 |
| Client Component (`'use client'`) | 클릭/입력/상태 변경 필요 | 장바구니 버튼, 로그인 폼, 수량 조절 |

Server Component에서 데이터 fetch 패턴:
```typescript
// app/(shop)/products/page.tsx
export default async function ProductsPage() {
  const products = await getProducts()  // 서버에서 직접 호출
  return <ProductList products={products} />
}
```

## Zustand 스토어 패턴

```typescript
// lib/store/cartStore.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface CartStore {
  items: CartItem[]
  addItem: (product: Product, quantity: number) => void
  removeItem: (productId: number) => void
  updateQuantity: (productId: number, quantity: number) => void
  clearCart: () => void
  totalAmount: () => number
}

export const useCartStore = create<CartStore>()(
  persist(
    (set, get) => ({
      items: [],
      addItem: (product, quantity) => set((state) => {
        const existing = state.items.find(i => i.productId === product.id)
        if (existing) {
          return { items: state.items.map(i =>
            i.productId === product.id ? { ...i, quantity: i.quantity + quantity } : i
          )}
        }
        return { items: [...state.items, { productId: product.id, product, quantity }] }
      }),
      totalAmount: () => get().items.reduce((sum, i) => sum + i.product.price * i.quantity, 0),
      // ... removeItem, updateQuantity, clearCart
    }),
    { name: 'cart-storage' }
  )
)
```

## 목 데이터 패턴

백엔드 API 미완성 시 `lib/api/mock.ts`에 목 데이터를 작성하고, API 함수에서 조건부로 사용한다.

```typescript
// lib/api/mock.ts
export const mockProducts: Product[] = [
  { id: 1, name: "테스트 상품", price: 10000, stock: 100, ... }
]

// lib/api/products.ts
export async function getProducts() {
  if (process.env.NEXT_PUBLIC_USE_MOCK === 'true') {
    return { items: mockProducts, total: mockProducts.length, page: 1, size: 20 }
  }
  const { data } = await apiClient.get<ProductListResponse>('/products')
  return data
}
```
