---
name: springboot-security
description: Spring Boot 安全模式 — 认证、授权、入参校验、CSRF、安全头、限流、依赖安全。用于 Java Spring Boot 安全配置。
origin: FZBC
version: 1.0.0
tags: [java, spring-boot, security, authentication]
related_skills: [springboot-patterns, rules-java, rules-common]
---

# Spring Boot 安全模式

## 何时加载

- 添加认证（JWT、OAuth2、Session）
- 实现授权（@PreAuthorize、角色权限）
- 校验用户输入
- 配置 CORS、CSRF、安全头
- 添加限流或防暴力破解

## 认证（JWT Filters）

使用 Shiro 2.1 的 `AccessControlFilter`。注意 javax.servlet 兼容。

```java
public class JwtAuthFilter extends AccessControlFilter {
    
    @Override
    protected boolean isAccessAllowed(ServletRequest request, ServletResponse response, Object mappedValue) {
        return false;  // 全部走 onAccessDenied
    }
    
    @Override
    protected boolean onAccessDenied(ServletRequest servletRequest, ServletResponse servletResponse) {
        HttpServletRequest request = (HttpServletRequest) servletRequest;
        HttpServletResponse response = (HttpServletResponse) servletResponse;
        
        String token = request.getHeader("Authorization");
        if (token == null || !token.startsWith("Bearer ")) {
            throw new BusinessException(BaseResponseCode.TOKEN_ERROR);
        }
        // 验证 token
        return true;
    }
}
```

## 授权（Shiro + @RequiresRoles）

```java
// Service 层
@RequiresRoles("admin")
public void deleteUser(String id) {
    userMapper.deleteById(id);
}

// 或代码级
Subject subject = SecurityUtils.getSubject();
if (!subject.hasRole("admin")) {
    throw new BusinessException(BaseResponseCode.UNAUTHORIZED_ERROR);
}
```

## 入参校验

```java
@PostMapping("/user")
public ResponseEntity<DataResult> create(@Valid @RequestBody CreateUserReq req) {
    return DataResult.success(userService.create(req));
}
```

## CORS 配置

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins("*")
            .allowedMethods("GET", "POST", "PUT", "DELETE")
            .allowedHeaders("*");
    }
}
```

## CSRF（Shiro 自带）

Shiro 默认启用 CSRF。在 `shiroFilterFactoryBean` 中配置：

```java
Map<String, String> filterChainDefinitionMap = new LinkedHashMap<>();
filterChainDefinitionMap.put("/api/**", "anon");    // API 接口不拦截
filterChainDefinitionMap.put("/**", "token,authc");  // 其他需认证
```

## 安全头

```java
// Spring Security 未启用时，通过 Filter 添加
@Component
public class SecurityHeadersFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
            FilterChain chain) throws ServletException, IOException {
        response.setHeader("X-Content-Type-Options", "nosniff");
        response.setHeader("X-Frame-Options", "DENY");
        response.setHeader("X-XSS-Protection", "1; mode=block");
        response.setHeader("Strict-Transport-Security", "max-age=31536000; includeSubDomains");
        chain.doFilter(request, response);
    }
}
```

## 限流

```java
@Component
public class RateLimitFilter extends OncePerRequestFilter {
    private final Map<String, AtomicInteger> counters = new ConcurrentHashMap<>();
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
            FilterChain chain) throws ServletException, IOException {
        String ip = request.getRemoteAddr();
        AtomicInteger counter = counters.computeIfAbsent(ip, k -> new AtomicInteger(0));
        
        if (counter.incrementAndGet() > 100) {
            response.setStatus(429);
            return;
        }
        chain.doFilter(request, response);
    }
}
```

## 12FZ 特有注意

- 12FZ 中台使用 **Shiro 2.1.0**，不是 Spring Security
- javax/jakarta 共存模式：方法签名用 `javax.servlet.*`，实际实现用 `jakarta.servlet.http.*`
- `ShiroConfig` 中 `setFilters()` 期望 `Map<String, javax.servlet.Filter>`
- 商户隔离通过 `org_id` 实现，数据级权限在 Service 层控制
