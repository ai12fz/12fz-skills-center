---
name: postgres-patterns
description: PostgreSQL 专有模式 — 分区表、JSONB、全文搜索、窗口函数、性能调优。用于 PG 数据层开发。
origin: FZBC
version: 1.0.0
tags: [postgresql, database, sql, patterns]
related_skills: [database-patterns, rules-common]
---

# PostgreSQL 开发模式

## 何时加载

- 设计 PG 表结构
- 编写复杂查询
- 使用 PG 特有功能（JSONB、全文搜索）
- 性能调优和慢查询排查
- 数据迁移

## 分区表

```sql
-- 按时间分区（适合日志/聊天记录）
CREATE TABLE chat_message (
    id BIGSERIAL,
    org_id VARCHAR(20) NOT NULL,
    content TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

CREATE TABLE chat_message_202606 PARTITION OF chat_message
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

CREATE TABLE chat_message_202607 PARTITION OF chat_message
    FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');

-- 查询时自动只扫相关分区
EXPLAIN SELECT * FROM chat_message
WHERE created_at >= '2026-06-15' AND created_at < '2026-06-16';
```

## JSONB 使用

```sql
-- ✅ PG 的 JSONB 支持索引，适合灵活 Schema
ALTER TABLE sys_user ADD COLUMN extra JSONB DEFAULT '{}';

-- 创建 GIN 索引加速 JSONB 查询
CREATE INDEX idx_user_extra ON sys_user USING GIN (extra);

-- 查询 JSONB 字段
SELECT * FROM sys_user WHERE extra @> '{"vip": true}';
SELECT * FROM sys_user WHERE extra->>'nickname' = '张三';

-- 注意：JSONB 中的字段无类型检查，适合动态属性场景
```

## 全文搜索

```sql
-- 创建 tsvector 列
ALTER TABLE product ADD COLUMN search_vector tsvector
    GENERATED ALWAYS AS (
        to_tsvector('simple', coalesce(name, '') || ' ' || coalesce(description, ''))
    ) STORED;

-- 创建 GIN 索引
CREATE INDEX idx_product_search ON product USING GIN (search_vector);

-- 搜索
SELECT id, name FROM product
WHERE search_vector @@ plainto_tsquery('simple', '手机');
```

## 窗口函数

```sql
-- 分组取 TOP N
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY org_id ORDER BY total_amount DESC
    ) AS rn
    FROM orders
) t WHERE rn <= 10;

-- 累计求和
SELECT created_at, amount,
    SUM(amount) OVER (ORDER BY created_at) AS running_total
FROM orders
WHERE org_id = 'org001';
```

## 性能调优

```sql
-- 查看慢查询
SELECT query, calls, total_time, mean_time, rows
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- 分析查询计划
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM sys_user WHERE org_id = 'xxx';

-- 常见索引问题
-- 1. 缺少索引：Seq Scan on large table → 加索引
-- 2. 索引未被使用：检查数据类型是否匹配（VARCHAR vs TEXT）
-- 3. 多列索引顺序：最左前缀原则

-- VACUUM 维护
VACUUM ANALYZE sys_user;  -- 更新统计信息
```

## 12FZ 特有

- 数据库：PostgreSQL 16（已从 Oracle 完全迁移）
- Connection：`jdbc:postgresql://<host>:5432/suzao`
- 所有表带 `org_id` 字段（租户隔离）
- ORM：MyBatis-Plus 3.5.9
- 备份：pg_dump 定期执行
