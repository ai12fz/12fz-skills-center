---
name: api-design
description: API 设计规范 — RESTful 命名、版本策略、分页、错误码设计、文档规范。用于后端 API 设计。
origin: FZBC
version: 1.0.0
tags: [api, rest, design, backend, patterns]
related_skills: [springboot-patterns, python-patterns, error-handling]
---

# API 设计规范

## 何时加载

- 设计新的 API 端点
- 评审 API 接口设计
- 统一团队 API 风格
- 编写 API 文档

## URL 命名

```
GET    /api/users              ← 列表
GET    /api/users/{id}         ← 详情
POST   /api/users              ← 创建
PUT    /api/users/{id}         ← 全量更新
PATCH  /api/users/{id}         ← 部分更新
DELETE /api/users/{id}         ← 删除

GET    /api/users/{id}/orders  ← 子资源列表
GET    /api/orders?userId={id} ← 查询方式
```

### 命名规则
- 名词复数（`/users` 不是 `/user`）
- 小写+中划线（`/order-items` 不是 `/orderItems`）
- 版本前缀（`/api/v1/users`）
- 嵌套不超过 2 层（`/orgs/{id}/users` 可以，`/orgs/{id}/users/{uid}/orders` 太多）

## 统一响应格式

```json
// 成功
{"code": 200, "msg": "success", "data": {...}}

// 列表
{"code": 200, "msg": "success", "data": [...], "total": 100, "page": 1, "limit": 20}

// 错误
{"code": 400, "msg": "参数错误", "data": null}
```

### 错误码规范（12FZ）

| 范围 | 含义 |
|------|------|
| 200 | 成功 |
| 400 | 参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 409 | 冲突（如重复数据） |
| 429 | 请求过频 |
| 500 | 服务端内部错误 |

## 分页规范

```java
// 请求参数
page  ← 第几页（从1开始）
limit ← 每页条数（默认20，最大100）

// 响应
{"code":200, "data":[...], "total":100, "page":1, "limit":20}

// Service 层（MyBatis-Plus）
Page<User> page = userMapper.selectPage(
    new Page<>(req.getPage(), req.getLimit()),
    new QueryWrapper<User>().eq("org_id", req.getOrgId())
);
```

## API 版本策略

```
// URL 路径版本（推荐）
/api/v1/users
/api/v2/users

// 不推荐 Header 版本 — 不易调试
Accept: application/vnd.12fz.v1+json
```

## 安全要求

- 所有非公开 API 需要鉴权（Token / JWT）
- 敏感操作（删除、修改权限）记录操作日志
- 批量操作限制数量（默认一次 ≤ 100 条）
- 文件上传限制大小（配置中设置）
