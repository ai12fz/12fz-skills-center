---
name: performance-optimizer
description: 性能优化模式 — 跨语言（Java/Python/Go/TS）的查询优化、缓存策略、并发控制、资源管理。用于性能调优。
origin: FZBC
version: 1.0.0
tags: [performance, optimization, patterns]
related_skills: [database-patterns, redis-patterns, docker-patterns]
---

# 性能优化模式

## 何时加载

- 排查慢查询或响应延迟
- 优化 API 响应时间
- 减少资源消耗（CPU/内存）
- 设计高并发场景

## 数据库层

```sql
-- 1. 加索引（最常见的优化手段）
CREATE INDEX idx_user_org ON sys_user(org_id);

-- 2. 避免 SELECT *
-- ❌ 查所有列
SELECT * FROM sys_user;

-- ✅ 只查需要的列
SELECT id, username FROM sys_user;

-- 3. 分页查不是全量查
-- ❌ 全量加载
List<User> all = userMapper.selectList(null);

-- ✅ 分页
Page<User> page = userMapper.selectPage(new Page<>(1, 20), queryWrapper);
```

## 缓存层

```java
// 缓存适用场景：
// ✅ 读多写少的数据（配置、用户信息）
// ✅ 计算代价高的结果（聚合统计）
// ✅ 外部 API 响应（天气、汇率）

// 缓存不适用场景：
// ❌ 频繁更新的数据（实时库存）
// ❌ 敏感数据（密码、支付密钥）
// ❌ 大量独有数据（每个用户不同的内容）
```

## 代码层

```java
// Java: 避免在循环中查数据库
// ❌ N+1
for (String id : ids) {
    User user = userMapper.selectById(id);
}

// ✅ 批量查询
List<User> users = userMapper.selectBatchIds(ids);
```

```python
# Python: 使用列表推导式
# ❌
result = []
for x in range(1000):
    result.append(x * 2)

# ✅（快 2-3 倍）
result = [x * 2 for x in range(1000)]
```

## 并发层

```java
// Java: 合理配置线程池
@Bean
public Executor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(10);
    executor.setMaxPoolSize(50);
    executor.setQueueCapacity(200);
    executor.setThreadNamePrefix("async-");
    executor.setRejectedExecutionHandler(new CallerRunsPolicy());
    return executor;
}
```

```go
// Go: 信号量控制并发 goroutine
sem := make(chan struct{}, 10)
for _, item := range items {
    sem <- struct{}{}
    go func(i Item) {
        defer func() { <-sem }()
        process(i)
    }(item)
}
```

## 资源层

```dockerfile
# JVM 参数优化
java -Xms512m -Xmx2g \
     -XX:+UseG1GC \
     -XX:MaxGCPauseMillis=200 \
     -jar app.jar
```

## 性能排查清单

```bash
# 1. 慢查询
-- PG: 查看 pg_stat_statements
SELECT query, calls, mean_time FROM pg_stat_statements ORDER BY mean_time DESC LIMIT 10;

# 2. 慢 API
-- 在日志中筛选响应时间 > 1s 的请求
grep "durationMs=1[0-9][0-9][0-9]" app.log

# 3. CPU 高
top -H -p $(pgrep java)
# 或
pidstat -p $(pgrep java) 1

# 4. 内存
free -h
jstat -gcutil $(pgrep java) 1000

# 5. 连接数
ss -s | grep estab
```
