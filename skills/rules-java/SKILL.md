---
name: rules-java
description: 12FZ团队 Java 专有开发规则 — Spring Boot 编码规范、安全实践、测试标准、常用模式。所有 Java bot 加载 rules-common 后加载。
origin: FZBC
version: 1.0.0
tags: [12fz, rules, java, spring-boot]
related_skills: [rules-common, springboot-patterns, springboot-security, java-build-resolver]
---

# Java 专有开发规则（12FZ）

## 一、编码规范

### 框架与版本

- Spring Boot 4.1.0 + JDK 21（编译）/ 25（运行时）
- Lombok 1.18.46 + maven-compiler-plugin 3.11.0
- MyBatis-Plus 3.5.9
- Shiro 2.1.0（注意 javax.servlet 兼容）
- 编译 JDK 21，运行 JDK 25

### 项目结构

```
src/main/java/com/system/project/
├── common/           ← 公共工具、配置、异常、Shiro
│   ├── config/
│   ├── shiro/
│   ├── utils/
│   └── exception/
├── entity/           ← 数据库实体
├── mapper/           ← MyBatis-Plus Mapper
├── service/          ← 业务接口 + 实现
├── controller/       ← Controller
├── vo/               ← 视图对象
│   ├── req/          ← 请求 DTO
│   └── resp/         ← 响应 DTO
└── payment/          ← 支付相关
```

### 命名规范

- 类名：PascalCase（`SysUserController`）
- 方法名/变量名：camelCase（`getUserById`）
- 常量：UPPER_SNAKE_CASE（`MAX_RETRY_COUNT`）
- Controller 方法名：`list` `get` `create` `update` `delete`
- Service 方法名：`list` `find` `save` `update` `remove`

### 依赖注入（12FZ 中台项目惯例）

**本项目使用 `@Resource` 字段注入（非 Spring 官方推荐的构造器注入）：**
```java
// 12FZ 中台项目实际写法
@Resource
private UserService userService;

// Controller 写法
@RestController
@RequestMapping("/api/user")
public class UserController {
    @Resource
    private UserService userService;
    
    // 统一返回 DataResult 而非 ResponseEntity
    @GetMapping
    public DataResult list(UserPageReq req) {
        return DataResult.success(userService.list(req));
    }
}
```

（构造器注入是通用最佳实践，但 12FZ 现有代码统一用 `@Resource`，新项目可根据团队讨论决定。）

### Lombok 使用

```java
@Data                          // 生成 getter/setter/toString/equals/hashCode
@NoArgsConstructor             // 生成无参构造器
@AllArgsConstructor            // 生成全参构造器
@Slf4j                         // 生成 log 字段
```

⚠️ JDK 23+ 注解处理默认关闭——pom.xml 必须有 `<proc>full</proc>` + `<annotationProcessorPaths>`

## 二、安全实践

### Shiro 2.1 javax/jakarta 共存

```java
import javax.servlet.ServletRequest;     // Shiro override 签名
import javax.servlet.ServletResponse;    // 同上
import javax.servlet.ServletException;   // throws 子句
import jakarta.servlet.http.HttpServletRequest;  // 实际使用
import jakarta.servlet.http.HttpServletResponse;
```

### Controller 安全

```java
@RestController
@RequestMapping("/api/user")
@Validated
public class UserController {
    @PreAuthorize("hasRole('ADMIN')")
    @PostMapping
    public ResponseEntity<?> create(@Valid @RequestBody CreateUserReq req) {
        // ...
    }
}
```

### 禁止
- ❌ `@Autowired` 字段注入
- ❌ 直接返回实体类（必须用 DTO/VO）
- ❌ Controller 里写业务逻辑
- ❌ SQL 字符串拼接

## 三、常用模式

### Controller 层

```java
@GetMapping("/{id}")
public ResponseEntity<DataResult> get(@PathVariable String id) {
    return DataResult.success(userService.getById(id));
}
```

### Service 层

```java
@Service
public class UserServiceImpl implements UserService {
    @Transactional(readOnly = true)
    public UserVO getById(String id) {
        User entity = baseMapper.selectById(id);
        return UserVO.from(entity);
    }
    
    @Transactional
    public String create(CreateUserReq req) {
        User entity = req.toEntity();
        baseMapper.insert(entity);
        return entity.getId();
    }
}
```

### MyBatis-Plus 注意

- ⚠️ 3.5.9 中 `.count()` 返回 `long` 而非 `int`——接收变量需改为 `long`
- ⚠️ `IService` 移到了 `mybatis-plus-spring` 模块，pom.xml 需加对应依赖

## 四、异常处理

```java
@ControllerAdvice
class GlobalExceptionHandler {
    @ExceptionHandler(BusinessException.class)
    ResponseEntity<DataResult> handleBusiness(BusinessException ex) {
        return DataResult.error(ex.getMessageCode(), ex.getDetailMessage());
    }
    
    @ExceptionHandler(Exception.class)
    ResponseEntity<DataResult> handleGeneric(Exception ex) {
        log.error("unexpected error", ex);
        return DataResult.error(500, "服务器内部错误");
    }
}
```

## 五、测试

- 单元测试用 JUnit 5
- Service 层测试用 `@SpringBootTest`
- Controller 层测试用 `@WebMvcTest` + MockMvc
- 测试数据库用 H2 内存库（配置独立的 `application-test.yml`）

## 六、已知陷阱（12FZ 特有）

### MCOMPILER-576 Bug
`maven-compiler-plugin 3.12.x+` 不传 `annotationProcessorPaths` 给 javac。
**修复：用 3.11.0。**

### javax/jakarta 共存
Shiro 2.1.0 的 API 仍用 `javax.servlet.*`，项目其他部分已迁 `jakarta.*`。
自定义 Filter 必须同时 import 两套。

### count() 返回 long
```java
// ❌ 编译不通过
int count = userService.count();

// ✅ 正确
long count = userService.count();
```

### 增量编译与 JDK 25 不兼容
添加 `-Dmaven.compiler.forceJavacCompilerUse=true` 跳过增量编译。
