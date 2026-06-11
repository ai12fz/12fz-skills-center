---
name: database-patterns
description: 数据库通用模式 — PostgreSQL/MySQL/Redis 查询优化、索引设计、迁移策略、连接管理。用于数据层设计。
origin: FZBC
version: 1.0.0
tags: [database, postgresql, mysql, redis, sql, patterns]
related_skills: [rules-common, error-handling]
---

# 数据库开发模式

## 何时加载

- 设计数据库表结构和索引
- 编写或优化 SQL 查询
- 处理数据迁移
- 配置连接池和缓存
- 排查慢查询

## SQL 编写规范

```sql
-- ✅ 显式列名，不用 SELECT *
SELECT id, username, email FROM sys_user WHERE org_id = ?

-- ✅ 参数化查询，避免 SQL 注入
-- MyBatis: #{orgId} 而不是 ${orgId}
-- JDBC: PreparedStatement 而不是 Statement

-- ✅ 分页查询带 ORDER BY
SELECT id, username FROM sys_user
WHERE org_id = ?
ORDER BY create_time DESC
LIMIT ? OFFSET ?
```

## 索引设计

```sql
-- ✅ 条件列加索引
CREATE INDEX idx_user_org ON sys_user(org_id);

-- ✅ 多条件覆盖索引（索引顺序 = 查询顺序）
CREATE INDEX idx_user_org_status ON sys_user(org_id, status);

-- ✅ 查询频率高且唯一的加唯一索引
CREATE UNIQUE INDEX idx_user_username ON sys_user(username);

-- ❌ 不要加过多索引（影响写入性能）
-- ❌ 不要在低区分度列上建索引（如 gender）
-- ❌ 索引列不要参与函数运算（WHERE DATE(create_time) = ? → 改为范围查询）
```

## 连接池配置

```yaml
# Spring Boot (HikariCP)
spring:
  datasource:
    hikari:
      maximum-pool-size: 20       # 最大连接数
      minimum-idle: 5              # 最小空闲
      connection-timeout: 30000    # 连接超时(ms)
      idle-timeout: 600000         # 空闲超时(ms)
      max-lifetime: 1800000        # 最大生命(ms)
```

## 数据迁移

```sql
-- 安全迁移 3 步法：
-- 1. 备份（在 PG 中）
CREATE TABLE sys_user_bak_20260611 AS SELECT * FROM sys_user;

-- 2. 结构变更
ALTER TABLE sys_user ADD COLUMN new_field VARCHAR(100);

-- 3. 数据回填
UPDATE sys_user SET new_field = old_field WHERE new_field IS NULL;
```

## 缓存策略

```redis
# Redis 缓存模式
# 1. Cache-Aside: 先查缓存，miss 则查 DB 后回写
# 2. 设置 TTL 避免脏数据堆积

# 示例：用户缓存
SET user:u001 '{"id":"u001","name":"张三"}' EX 3600
GET user:u001
DEL user:u001    # 数据更新后主动失效
```

## 慢查询排查

```sql
-- PostgreSQL
SELECT query, calls, total_time, mean_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- MySQL
SHOW FULL PROCESSLIST;
EXPLAIN SELECT * FROM sys_user WHERE org_id = 'xxx';
```

## 12FZ 特有注意

- 12FZ 使用 **PostgreSQL**（已从 Oracle 完全迁移，2026-06-08 完成）
- 所有业务表必须带 `org_id` 字段（商户租户隔离）
- 字段命名统一小写+下划线（PG 标准）
- **MyBatis-Plus 表名用大写+下划线**：`@TableName("SYS_USER")` `@TableName("PRODUCT_CRAFTWORK")`
- MyBatis-Plus 3.5.9 的 `.count()` 返回 `long`
