---
name: backend-patterns
description: 后端通用模式 — 分层架构、依赖注入、配置管理、健康检查、日志策略。跨语言（Java/Python/Go）适用。
origin: FZBC
version: 1.0.0
tags: [backend, architecture, patterns, design]
related_skills: [springboot-patterns, python-patterns, golang-patterns, rules-common]
---

# 后端通用模式

## 何时加载

- 设计新服务的架构
- 组织代码分层结构
- 配置管理和环境切换
- 实现健康检查和监控
- 日志策略设计

## 分层架构

```
请求 → Controller/Handler → Service → Repository/DAO → DB
          ↓                     ↓
        DTO/VO               Entity/Model
          ↓
       Response
```

```
Controller/Handler 职责：参数校验、路由分发、响应格式化
Service 职责：业务逻辑、事务管理
Repository/DAO 职责：数据访问（SQL/ORM）
```

## 依赖注入

```java
// Java: 构造器注入
public class UserService {
    private final UserRepository userRepo;
    private final EmailService emailService;
    
    public UserService(UserRepository userRepo, EmailService emailService) {
        this.userRepo = userRepo;
        this.emailService = emailService;
    }
}
```

```go
// Go: 显式依赖
type UserService struct {
    repo    UserRepository
    email   EmailService
}

func NewUserService(repo UserRepository, email EmailService) *UserService {
    return &UserService{repo: repo, email: email}
}
```

```python
# Python: 参数化依赖
class UserService:
    def __init__(self, repo: UserRepository, email: EmailService):
        self.repo = repo
        self.email = email
```

## 配置管理

```yaml
# 配置层级：默认值 < 环境变量 < 命令行参数
# Java Spring Boot
spring:
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}  # 默认 dev

# 敏感信息走环境变量，不写死
DB_PASSWORD=${DB_PASSWORD}
API_KEY=${API_KEY}
```

## 健康检查

```java
// Spring Boot Actuator
// GET /actuator/health
// 响应: {"status":"UP"}

// 自定义健康检查
@Component
public class DbHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        try {
            db.query("SELECT 1");
            return Health.up().build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

## 日志策略

```java
// 日志级别规范
// ERROR — 需要立即关注的故障（DB 连不上、支付失败）
// WARN  — 不影响业务但值得注意（重试成功、配置缺失）
// INFO  — 关键业务事件（用户注册、订单创建）
// DEBUG — 开发调试用（生产环境不开启）

// 示例
log.error("payment_failed orderId={} amount={}", orderId, amount, exception);
log.warn("retry_success attempt={} orderId={}", attempt, orderId);
log.info("order_created orderId={} userId={}", orderId, userId);
```

## 12FZ 特有

```yaml
# 12FZ 后端服务配置要点
# 1. 所有服务必须支持 org_id 租户隔离
# 2. 统一返回 DataResult（code/msg/data 结构）
# 3. 异常统一用 BusinessException
# 4. 日志路径 /var/log/app/
# 5. 端口 8080（Java）/ 9090+（Python API）/ 8080（Go 服务）
```
