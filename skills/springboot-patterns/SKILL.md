---
name: springboot-patterns
description: Spring Boot 架构模式 — REST API、分层服务、数据访问、缓存、异步处理、日志、异常处理。用于 Java Spring Boot 后端开发。
origin: FZBC
version: 1.0.0
tags: [java, spring-boot, patterns, backend]
related_skills: [springboot-security, rules-java, java-build-resolver]
---

# Spring Boot 开发模式

适用于 SB 4.1.0 + JDK 21/25 环境。基于 12FZ 中台项目实际代码风格。

## 何时加载

- 构建 REST API（Spring MVC）
- 分层 Controller → Service → Mapper 结构
- 配置 Spring Data JPA 或 MyBatis-Plus
- 添加校验、异常处理、分页
- 实现缓存或异步处理

## REST API 结构

```java
@RestController
@RequestMapping("/api/user")
@Validated
public class UserController {
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @GetMapping
    public ResponseEntity<DataResult> list(UserPageReq req) {
        return DataResult.success(userService.list(req));
    }
    
    @PostMapping
    public ResponseEntity<DataResult> create(@Valid @RequestBody CreateUserReq req) {
        return DataResult.success(userService.create(req));
    }
}
```

## Service 层 + 事务

```java
@Service
public class UserServiceImpl implements UserService {
    private final UserMapper userMapper;
    
    public UserServiceImpl(UserMapper userMapper) {
        this.userMapper = userMapper;
    }
    
    @Transactional
    public String create(CreateUserReq req) {
        User entity = req.toEntity();
        userMapper.insert(entity);
        return entity.getId();
    }
    
    @Transactional(readOnly = true)
    public PageResult<UserVO> list(UserPageReq req) {
        Page<User> page = userMapper.selectPage(
            new Page<>(req.getPage(), req.getLimit()),
            new QueryWrapper<User>().eq("org_id", req.getOrgId())
        );
        return PageResult.from(page, UserVO::from);
    }
}
```

## 异常处理

```java
@ControllerAdvice
public class GlobalExceptionHandler {
    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);
    
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<DataResult> handleBusiness(BusinessException ex) {
        log.warn("business exception code={} msg={}", ex.getMessageCode(), ex.getDetailMessage());
        return DataResult.error(ex.getMessageCode(), ex.getDetailMessage());
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<DataResult> handleValidation(MethodArgumentNotValidException ex) {
        String msg = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> e.getField() + ": " + e.getDefaultMessage())
            .collect(Collectors.joining("; "));
        return DataResult.error(400, msg);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<DataResult> handleGeneric(Exception ex) {
        log.error("unexpected error", ex);
        return DataResult.error(500, "服务器内部错误");
    }
}
```

## DTO 与校验

```java
@Data
public class CreateUserReq {
    @NotBlank(message = "用户名不能为空")
    @Size(max = 50)
    private String username;
    
    @NotBlank
    @Email
    private String email;
    
    private String orgId;
    
    public User toEntity() {
        User user = new User();
        user.setUsername(this.username);
        user.setEmail(this.email);
        return user;
    }
}
```

## 分页（MyBatis-Plus）

```java
Page<User> page = userMapper.selectPage(
    new Page<>(pageNum, pageSize),
    new QueryWrapper<User>().eq("status", 1).orderByDesc("create_time")
);

// PageResult 统一返回
@Data
public class PageResult<T> {
    private long total;
    private long page;
    private long limit;
    private List<T> list;
    
    public static <T, R> PageResult<R> from(Page<T> page, Function<T, R> converter) {
        PageResult<R> result = new PageResult<>();
        result.setTotal(page.getTotal());
        result.setPage(page.getCurrent());
        result.setLimit(page.getSize());
        result.setList(page.getRecords().stream().map(converter).collect(Collectors.toList()));
        return result;
    }
}
```

## 缓存

```java
@Cacheable(value = "user", key = "#id")
public UserVO getById(String id) {
    User user = userMapper.selectById(id);
    return UserVO.from(user);
}

@CacheEvict(value = "user", key = "#id")
public void update(String id, UpdateUserReq req) {
    // 更新逻辑
}
```

## 异步处理

```java
@Async
public CompletableFuture<Void> sendNotification(String userId, String msg) {
    // 发送通知
    return CompletableFuture.completedFuture(null);
}
```

## 日志

```java
private static final Logger log = LoggerFactory.getLogger(XxxService.class);

public void doSomething(String id) {
    log.info("do_something id={}", id);
    try {
        // 逻辑
    } catch (Exception ex) {
        log.error("do_something_failed id={}", id, ex);
        throw ex;
    }
}
```

## 生产默认配置

```yaml
# application.yml
spring:
  mvc:
    problemdetails:
      enabled: true           # RFC 7807 错误格式
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
server:
  forward-headers-strategy: native   # 代理环境下正确获取客户端 IP
```

## 12FZ 特有注意

- Controller 返回统一用 `DataResult`（见 `com.system.project.common.utils.DataResult`）
- 分页参数从 `PageReqVO` 继承（含 page/limit/orgId 等公共字段）
- 商户隔离通过 `org_id` 字段实现，每个查询必须加 `org_id` 条件
- 详细规范见 `rules-java` 技能
