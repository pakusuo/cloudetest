---
name: shopping-backend
description: |
  FastAPI 기반 쇼핑몰 백엔드를 구현한다. SQLAlchemy 모델, Pydantic 스키마, JWT 인증, CRUD API를 작성한다.
  다음 요청에서 트리거된다:
  - "백엔드 만들어줘", "API 서버 구현해줘", "FastAPI 개발해줘"
  - "회원가입/로그인 API", "상품 API", "장바구니 API", "주문 API"
  - "백엔드 수정해줘", "API 추가해줘", "엔드포인트 수정해줘"
  단, 전체 쇼핑몰 구축 요청은 shopping-orchestrate가 담당한다.
---

# FastAPI 백엔드 개발 스킬

## 시작 전 필수 확인

`_workspace/01_design/api_contract.md`와 `db_schema.md`가 존재하면 반드시 읽고 시작한다.
없으면 shopping-architect 스킬의 기준을 참고하여 자체적으로 스키마를 정의한다.

## 프로젝트 초기 설정

### requirements.txt
```
fastapi>=0.110.0
uvicorn[standard]>=0.27.0
sqlalchemy[asyncio]>=2.0.0
alembic>=1.13.0
asyncpg>=0.29.0
python-jose[cryptography]>=3.3.0
passlib[bcrypt]>=1.7.4
pydantic-settings>=2.0.0
pydantic[email]>=2.5.0
python-multipart>=0.0.9
```

### 디렉토리 구조
```
backend/
├── app/
│   ├── main.py              (FastAPI 앱 인스턴스, CORS, 라우터 등록)
│   ├── core/
│   │   ├── config.py        (Pydantic Settings)
│   │   ├── security.py      (JWT 생성/검증, 비밀번호 해싱)
│   │   └── database.py      (async engine, session)
│   ├── models/              (SQLAlchemy 모델 — 테이블당 1파일)
│   ├── schemas/             (Pydantic 스키마 — 도메인당 1파일)
│   ├── routes/              (라우터 — 도메인당 1파일)
│   └── services/            (비즈니스 로직 — 도메인당 1파일)
├── alembic/
│   ├── env.py
│   └── versions/
├── alembic.ini
├── requirements.txt
└── .env.example
```

## 레이어 구현 순서

각 기능을 models → schemas → services → routes 순서로 구현한다.
이 순서는 의존성 방향을 따른다: 라우터가 서비스를 호출하고, 서비스가 모델을 사용한다.

### models/ 패턴
```python
# models/product.py
from sqlalchemy import Column, Integer, String, Numeric, ForeignKey, Boolean
from app.core.database import Base

class Product(Base):
    __tablename__ = "products"
    id = Column(Integer, primary_key=True)
    category_id = Column(Integer, ForeignKey("categories.id"))
    name = Column(String(255), nullable=False)
    price = Column(Numeric(10, 2), nullable=False)
    stock = Column(Integer, default=0)
    is_active = Column(Boolean, default=True)
```

### schemas/ 패턴
```python
# schemas/product.py
from pydantic import BaseModel
from decimal import Decimal

class ProductBase(BaseModel):
    name: str
    price: Decimal
    stock: int

class ProductCreate(ProductBase):
    category_id: int

class ProductResponse(ProductBase):
    id: int
    is_active: bool

    model_config = {"from_attributes": True}  # ORM 모드 (Pydantic v2)
```

### services/ 패턴
```python
# services/product_service.py
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from app.models.product import Product

async def get_products(db: AsyncSession, skip: int = 0, limit: int = 20):
    result = await db.execute(select(Product).where(Product.is_active == True).offset(skip).limit(limit))
    return result.scalars().all()
```

### routes/ 패턴
```python
# routes/products.py
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from app.core.database import get_db
from app.schemas.product import ProductResponse
from app.services import product_service

router = APIRouter(prefix="/products", tags=["products"])

@router.get("/", response_model=list[ProductResponse])
async def list_products(skip: int = 0, limit: int = 20, db: AsyncSession = Depends(get_db)):
    return await product_service.get_products(db, skip, limit)
```

## JWT 인증 구현

```python
# core/security.py 핵심 함수
def create_access_token(data: dict) -> str: ...  # jose.jwt.encode
def verify_token(token: str) -> dict: ...         # jose.jwt.decode
def get_password_hash(password: str) -> str: ...  # passlib bcrypt
def verify_password(plain: str, hashed: str) -> bool: ...

# 보호 엔드포인트에서 사용하는 의존성
async def get_current_user(token: str = Depends(oauth2_scheme), db = Depends(get_db)) -> User:
    ...
```

## CORS 설정 (main.py)

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,  # ["http://localhost:3000"]
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

## 에러 응답 규칙

FastAPI 기본 에러 형식을 유지한다: `{"detail": "메시지"}`
커스텀 예외는 `HTTPException(status_code=..., detail="...")` 사용.
422 Validation Error는 FastAPI가 자동 처리하므로 별도 처리 불필요.

## .env.example

```
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/shopdb
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
CORS_ORIGINS=["http://localhost:3000"]
```
