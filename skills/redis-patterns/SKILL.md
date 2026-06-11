---
name: redis-patterns
description: Redis 开发模式 — 缓存策略、数据结构选型、原子操作、分布式锁、Session 管理、性能调优。
origin: FZBC
version: 1.0.0
tags: [redis, cache, database, patterns]
related_skills: [database-patterns, springboot-patterns]
---

# Redis 开发模式

## 何时加载

- 设计缓存策略
- 选择 Redis 数据结构
- 实现分布式锁
- 管理 Session
- 排查缓存问题

## 数据结构选型

```redis
# String — 缓存简单值
SET user:u001 '{"id":"u001","name":"张三"}' EX 3600
GET user:u001
DEL user:u001

# Hash — 对象字段（可单独更新）
HSET user:u001 name "张三" email "zhang@example.com"
HGET user:u001 name
HGETALL user:u001

# List — 消息队列/时间线
LPUSH notifications:u001 "msg1"
RPOP notifications:u001

# Set — 去重集合/标签
SADD user:u001:roles "admin" "editor"
SMEMBERS user:u001:roles
SISMEMBER user:u001:roles "admin"

# ZSet — 排行榜/排序
ZADD leaderboard 100 "user001" 85 "user002"
ZREVRANGE leaderboard 0 9 WITHSCORES  # TOP 10

# 选择原则：用最合适的数据结构，不要只用 String
```

## 缓存模式

```java
// Cache-Aside（最常用）
public UserVO getById(String id) {
    // 1. 先查缓存
    UserVO cached = redisService.get("user:" + id);
    if (cached != null) return cached;
    
    // 2. 缓存 miss → 查 DB
    UserVO user = userService.getById(id);
    
    // 3. 回写缓存（设 TTL 防脏数据堆积）
    redisService.set("user:" + id, user, 3600);
    return user;
}

// 更新数据后失效缓存
public void update(String id, UpdateUserReq req) {
    userService.update(id, req);
    redisService.del("user:" + id);  // 主动失效
}
```

## 分布式锁

```java
// 基于 Redis 的分布式锁（SET NX EX）
public boolean tryLock(String key, String requestId, int expireSec) {
    String result = redisService.setIfAbsent("lock:" + key, requestId, expireSec);
    return Boolean.TRUE.equals(result);
}

public void unlock(String key, String requestId) {
    // Lua 脚本：只释放自己的锁
    String script = "if redis.call('get', KEYS[1]) == ARGV[1] then " +
                    "return redis.call('del', KEYS[1]) else return 0 end";
    redisService.eval(script, List.of("lock:" + key), List.of(requestId));
}

// 使用
String reqId = UUID.randomUUID().toString();
if (tryLock("order:123", reqId, 10)) {
    try {
        // 业务逻辑
    } finally {
        unlock("order:123", reqId);
    }
}
```

## Session 管理（Spring Session Redis）

```yaml
spring:
  session:
    store-type: redis
    redis:
      namespace: suzao:session
      flush-mode: on_save
```

## 性能

```redis
# 生产推荐配置
maxmemory 2gb                     # 最大内存
maxmemory-policy allkeys-lru      # 淘汰策略
save 900 1                        # RDB 持久化
save 300 10
appendonly yes                    # AOF 持久化

# 监控
INFO stats                        # 命中率等统计
SLOWLOG GET 10                    # 慢查询
MONITOR                           # 实时命令监控（慎用/仅调试）
CLIENT LIST                       # 连接数
```

## 注意

- 缓存 Key 要加命名空间前缀（`suzao:user:u001`），避免冲突
- TTL 要有上限（永远不要永不过期的缓存）
- 批量操作用 Pipeline（减少网络往返）
- Redis 是单线程，大 Key（>1MB）会阻塞其他操作
