---
name: python-patterns
description: Python 开发模式 — 项目结构、API 服务、错误处理、异步、类型标注、测试。用于 Python 后端开发。
origin: FZBC
version: 1.0.0
tags: [python, patterns, backend]
related_skills: [error-handling, python-service-deploy, rules-common]
---

# Python 开发模式

## 何时加载

- 编写 Python API 服务（FastAPI/Flask）
- 设计项目结构
- 处理异步操作
- 编写类型标注
- 数据处理或脚本编写

## 项目结构

```
project/
├── app/
│   ├── __init__.py
│   ├── main.py          ← 入口
│   ├── api/             ← API 路由
│   │   ├── __init__.py
│   │   └── users.py
│   ├── core/            ← 配置、数据库、依赖
│   │   ├── config.py
│   │   └── database.py
│   ├── models/          ← 数据模型
│   ├── schemas/         ← Pydantic 模型（请求/响应）
│   ├── services/        ← 业务逻辑
│   └── utils/           ← 工具
├── tests/
├── requirements.txt
└── pyproject.toml
```

## FastAPI 模式

```python
# app/api/users.py
from fastapi import APIRouter, Depends, HTTPException
from app.schemas.user import UserResponse, UserCreate
from app.services.user import UserService

router = APIRouter(prefix="/api/users", tags=["users"])

@router.get("/{user_id}", response_model=UserResponse)
async def get_user(user_id: str, svc: UserService = Depends()):
    user = await svc.get_by_id(user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@router.post("/", response_model=UserResponse, status_code=201)
async def create_user(data: UserCreate, svc: UserService = Depends()):
    return await svc.create(data)
```

## Pydantic 模型

```python
from pydantic import BaseModel, EmailStr, Field

class UserCreate(BaseModel):
    username: str = Field(..., min_length=2, max_length=50)
    email: EmailStr
    org_id: str = Field(default="")

class UserResponse(BaseModel):
    id: str
    username: str
    email: str
    org_id: str

    model_config = {"from_attributes": True}
```

## 异步模式

```python
import asyncio
import aiohttp

# ✅ 并发请求用 asyncio.gather
async def fetch_users(org_ids: list[str]) -> list[dict]:
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_user(session, oid) for oid in org_ids]
        return await asyncio.gather(*tasks)

# ✅ 信号量限制并发
sem = asyncio.Semaphore(10)

async def bounded_fetch(org_id: str):
    async with sem:
        return await fetch_user(org_id)
```

## 错误处理

```python
from fastapi import Request
from fastapi.responses import JSONResponse

# 统一异常处理
class AppError(Exception):
    def __init__(self, code: int, message: str):
        self.code = code
        self.message = message

@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(
        status_code=exc.code,
        content={"code": exc.code, "msg": exc.message}
    )

@app.exception_handler(Exception)
async def generic_error_handler(request: Request, exc: Exception):
    logger.error(f"unhandled error: {exc}", exc_info=True)
    return JSONResponse(
        status_code=500,
        content={"code": 500, "msg": "服务器内部错误"}
    )
```

## 类型标注

```python
from typing import Optional, List, Dict, Any
from datetime import datetime

# ✅ 函数签名标注
def process_users(
    users: List[dict],
    org_id: str,
    since: Optional[datetime] = None
) -> Dict[str, Any]:
    """处理用户数据"""
    ...
```

## 测试

```python
import pytest
from httpx import AsyncClient
from app.main import app

@pytest.mark.anyio
async def test_create_user():
    async with AsyncClient(app=app, base_url="http://test") as client:
        resp = await client.post("/api/users/", json={
            "username": "test",
            "email": "test@example.com"
        })
    assert resp.status_code == 201
    assert resp.json()["username"] == "test"
```
