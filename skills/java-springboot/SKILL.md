---
name: java-springboot
description: '⚠️ 已废弃 — 已拆分为 springboot-patterns + springboot-security。新项目请加载那两个技能。'
deprecated: true
replaced_by: [springboot-patterns, springboot-security]
---

# Spring Boot Best Practices（已废弃）

> ⚠️ 此技能已拆分为更专注的技能，请改用：
> - `springboot-patterns` — REST API、分层、缓存、异步等模式
> - `springboot-security` — 认证、授权、安全配置
> - `rules-java` — Java 专有编码规范
> - `java-build-resolver` — 编译错误诊断修复
>
> 本技能保留仅用于旧兼容引用，不再更新。

## Project Setup & Structure

- **Build Tool:** Use Maven (`pom.xml`) or Gradle (`build.gradle`) for dependency management.
- **Starters:** Use Spring Boot starters (e.g., `spring-boot-starter-web`, `spring-boot-starter-data-jpa`) to simplify dependency management.
- **Package Structure:** Organize code by feature/domain (e.g., `com.example.app.order`, `com.example.app.user`) rather than by layer.

## Dependency Injection & Components

- **Constructor Injection:** Always use constructor-based injection for required dependencies.
- **Immutability:** Declare dependency fields as `private final`.
- **Component Stereotypes:** Use `@Component`, `@Service`, `@Repository`, `@Controller`/`@RestController` appropriately.

## Configuration

- **Externalized Configuration:** Use `application.yml` for configuration (preferred over properties for readability).
- **Type-Safe Properties:** Use `@ConfigurationProperties` to bind configuration to strongly-typed Java objects.
- **Profiles:** Use Spring Profiles (`application-dev.yml`, `application-prod.yml`) for environment-specific config.
- **Secrets Management:** Never hardcode. Use environment variables or vault tools.

## Web Layer (Controllers)

- **RESTful APIs:** Design clear, consistent RESTful endpoints.
- **DTOs:** Use DTOs for API layer — never expose JPA entities directly.
- **Validation:** Use Java Bean Validation (`@Valid`, `@NotNull`, `@Size`) on DTOs.
- **Error Handling:** Use `@ControllerAdvice` + `@ExceptionHandler` for consistent error responses.

## Service & Data Layer

- **Business Logic:** Encapsulate in `@Service` classes. Keep stateless.
- **Transactions:** Use `@Transactional` on service methods at the most granular level.
- **Repository:** Extend `JpaRepository` or `CrudRepository`. Use `@Query` for complex queries.

---

## ⚠️ JDK & Lombok Version Compatibility (Critical)

### JDK Compatibility with Spring Boot

| Spring Boot | Min JDK | Recommended JDK | Notes |
|---|---|---|---|
| 2.7.x (SB3 pre) | 8 | 11 or 17 | Oldest, but still functional |
| 3.0.x – 3.3.x | 17 | 17 or 21 | Jakarta EE 10 (javax→jakarta) |
| 3.4.x+ | 17 | 21 | Virtual Threads support |
| 4.0.x (latest) | 17 | 21 or 25 | AOT/GraalVM improvements |

### 🚨 Lombok Version Pitfalls

Lombok uses internal javac APIs that change between JDK versions. **Incompatible Lombok = compile failure.**

| JDK | Lombok min version | Common error without fix |
|---|---|---|
| ≤ 17 | 1.18.24 | — |
| 18–20 | 1.18.28+ | `JCTree$JCImport qualid` |
| 21 | 1.18.32+ | `JCTree$JCImport does not have member field 'qualid'` |
| 22–23 | 1.18.34+ | `TypeTag` reflection errors |
| 24+ | **1.18.38+** | `TypeTag.UNKNOWN` removed from javac |

**Fix:** Always upgrade Lombok in `<properties>`:
```xml
<lombok.version>1.18.38</lombok.version>
```
Don't rely on the version inherited from Spring Boot parent POM — it's usually outdated.

### JDK Management Strategy

- **Keep exactly one JDK per machine** (the target LTS version). Having 3 JDKs (11/21/25) causes confusion and accidental use of the wrong one.
- **Use the same JDK for compile and runtime.** Compiling with JDK 11 and running with JDK 25 works but adds complexity.
- **Set `JAVA_HOME` explicitly** in Maven build when multiple JDKs exist:
  ```bash
  JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 mvn clean package -DskipTests
  ```

---

## 🔄 Spring Boot Version Upgrade Strategy

### Guiding Principle: Prefer Incremental, But Direct Is Possible

Going from SB 2.7.0 → 4.0.x directly is a **massive change** involving:
- javax → jakarta namespace (543+ import changes in a typical mid-size project)
- Shiro 1.x → 2.x or Spring Security migration (164+ files)
- MyBatis-Plus, Quartz, Thymeleaf, Knife4j, Druid — all need compatible versions
- Spring Security config completely rewritten

### Recommended Path

**Step 1: SB 2.7.0 → SB 3.x (1-2 days)**
- Upgrade Lombok first (see compatibility table above)
- Use OpenRewrite for automated javax→jakarta migration (~543 changes)
- Upgrade Shiro 1.4.0 → 2.0.0+
- Upgrade MyBatis-Plus 3.3.0 → 3.5.x
- Upgrade Quartz, Druid, Knife4j, Thymeleaf to compatible versions
- Update `pom.xml` parent: `spring-boot-starter-parent` → `3.x.x`

**Step 2: SB 3.x → SB 4.0.x (future, when ecosystem matures)**
- Simpler migration — only Spring Framework 7 API changes
- Already on Jakarta namespace, no repeat of Step 1 pain
- AOT/GraalVM native image benefits

### Direct SB 2.7.0 → 4.1.0 Upgrade (已验证可行但更痛)

实际项目中已验证 SB 2.7.0 → 4.1.0 直达升级通过编译。与分步相比：
- 优点：少一次中间部署验证，总编译错误数更多但集中在一次修复
- 缺点：排查链更长（无法区分是 SB 3 的问题还是 SB 4 的问题），javax→jakarta 和 Shiro 升级必须同时搞定
- 如果团队熟悉 Spring Boot 生态，直达可行；新手建议分步

详见 `references/sb-4-direct-upgrade-pitfalls.md`。

### Key Dependencies to Check Per Upgrade

| Dependency | SB 2.7.x | SB 3.x required | SB 4.x required |
|---|---|---|---|
| Spring Boot | 2.7.0 | 3.x | 4.x |
| Lombok | 1.18.24 (parent) | 1.18.32+ | 1.18.38+ |
| MyBatis-Plus | 3.3.0 | 3.5.x | 3.5.x+ |
| Shiro | 1.4.0 | 2.0.0+ | 2.0.0+ |
| Quartz | 2.3.2 | 2.3.2+ | 2.4+ |
| Druid | (parent managed) | 1.2.20+ | 1.2.20+ |
| Knife4j | 3.x | 4.x | 4.x+ |
| Thymeleaf | (parent managed) | 5.x | 6.x |

### Migration Commands Reference

```bash
# 1. Upgrade parent POM version
sed -i 's|<version>2.7.0</version>|<version>3.4.0</version>|' pom.xml

# 2. Upgrade Lombok in properties
#    (add if not present):
#    <lombok.version>1.18.38</lombok.version>

# 3. Run OpenRewrite for javax→jakarta migration (SB 3.x only)
mvn -U org.openrewrite.maven:rewrite-maven-plugin:run \
  -Drewrite.activeRecipes=org.openrewrite.java.migrate.jakarta.JavaxToJakarta

# 4. Compile and fix errors
mvn compile -q 2>&1 | grep ERROR

# 5. Package and deploy
mvn package -DskipTests
```

### Quoting Pitfall: Remote File Editing

When files to edit are on a **remote machine accessed via nested SSH** (e.g., chaogu-ai → jumpbox → target), complex multi-line edits via `sed` or `patch` tool often fail due to shell quoting. **Preferred approach:**

1. Write a Python fix script locally
2. SCP to intermediate jumpbox (`qiuming@10.0.0.2`)
3. From jumpbox, SCP + SSH to target (`qiuming@10.10.10.202`)
4. Execute on target

Example:
```bash
scp /tmp/fix_base.py qiuming@10.0.0.2:/tmp/
ssh qiuming@10.0.0.2 "scp /tmp/fix_base.py qiuming@10.10.10.202:/tmp/ && \
  ssh qiuming@10.10.10.202 'python3 /tmp/fix_base.py'"
```

Alternatively, use `execute_code` on chaogu-ai with `from hermes_tools import terminal` to compose simpler single-step SSH commands using Python string formatting to avoid shell quoting hell.
