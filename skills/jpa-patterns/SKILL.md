---
name: jpa-patterns
description: JPA/Hibernate 模式 — 实体设计、关联映射、查询优化、事务管理、懒加载陷阱。用于 Spring Data JPA 项目。
origin: FZBC
version: 1.0.0
tags: [java, jpa, hibernate, database, patterns]
related_skills: [springboot-patterns, database-patterns, rules-java]
---

# JPA 开发模式

## 何时加载

- 设计 JPA 实体类
- 配置实体关联关系
- 优化 JPA 查询性能
- 排查 N+1 问题
- 管理事务边界

## 实体设计

```java
@Entity
@Table(name = "sys_user")
public class UserEntity {
    @Id
    private String id;
    
    @Column(nullable = false, length = 50)
    private String username;
    
    @Column(name = "org_id", nullable = false)
    private String orgId;
    
    @CreatedDate
    private LocalDateTime createTime;
    
    // getter/setter...
}
```

## 关联映射

```java
// ✅ 明确指定 fetch 策略
// 一对多：默认 LAZY（推荐）
@OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
private List<OrderEntity> orders;

// 多对一：默认 EAGER → 改为 LAZY
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "org_id", insertable = false, updatable = false)
private OrgEntity org;

// ❌ 不要使用 @ManyToMany（难维护）
// ✅ 改为中间实体 + @OneToMany + @ManyToOne
```

## N+1 问题

```java
// ❌ N+1：循环中逐个查询
List<UserEntity> users = userRepo.findAll();
for (UserEntity user : users) {
    log.info("{}", user.getOrders().size());  // 每个 user 触发一次查询
}

// ✅ 解决 1：JOIN FETCH
@Query("SELECT u FROM UserEntity u JOIN FETCH u.orders")
List<UserEntity> findAllWithOrders();

// ✅ 解决 2：@EntityGraph
@EntityGraph(attributePaths = {"orders"})
@Query("SELECT u FROM UserEntity u")
List<UserEntity> findAllWithOrders();

// ✅ 解决 3：批量抓取
@BatchSize(size = 20)
@OneToMany(mappedBy = "user")
private List<OrderEntity> orders;
```

## 查询优化

```java
// ✅ 只查需要的字段（用 Projection）
public interface UserSummary {
    String getId();
    String getUsername();
}

@Query("SELECT u.id AS id, u.username AS username FROM UserEntity u")
List<UserSummary> findSummaries();

// ✅ 分页查询
Page<UserEntity> findByOrgId(String orgId, Pageable pageable);

// ✅ 使用 Specification 做动态查询
public class UserSpecs {
    public static Specification<UserEntity> byOrgId(String orgId) {
        return (root, query, cb) -> cb.equal(root.get("orgId"), orgId);
    }
}
```

## 事务管理

```java
// ✅ Service 层事务
@Service
public class UserService {
    @Transactional(readOnly = true)
    public UserVO getById(String id) {
        // 只读查询
    }
    
    @Transactional
    public void create(User user) {
        // 写入操作
    }
    
    // 注意：同一个类中 @Transactional 方法互相调用不生效
    // 因为 Spring AOP 代理机制
}
```

## 常见陷阱

```java
// ❌ 陷阱 1：在事务外访问 LAZY 属性
// 报错：LazyInitializationException
UserEntity user = userRepo.findById("u001").get();
user.getOrders().size();  // ❌ 事务已关闭

// ✅ 在事务内访问，或用 JOIN FETCH 提前加载

// ❌ 陷阱 2：修改持久化实体未察觉
UserEntity user = userRepo.findById("u001").get();
user.setUsername("new");  // 事务提交时自动 flush 到 DB
// 如果要避免：使用 DTO 而不是直接操作实体

// ❌ 陷阱 3：大量数据一次性加载
// 用分页 + Stream 处理
@QueryHints(@QueryHint(name = HINT_FETCH_SIZE, value = "100"))
Stream<UserEntity> streamAll();
```
