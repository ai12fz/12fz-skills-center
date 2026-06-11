---
name: java-build-resolver
description: Java 编译错误自动诊断与修复 — 覆盖 Maven/Lombok/Shiro/SB 升级等常见编译失败场景。检测到 mvn compile 报错时加载。
origin: FZBC
version: 1.0.0
tags: [java, build, compilation, maven, troubleshooting]
related_skills: [rules-java, springboot-patterns]
---

# Java 编译错误自动修复

## 检测到编译失败时执行

```bash
cd /home/qiuming/develop/javaweb/source
mvn clean compile 2>&1 | grep "ERROR" | head -20
```

## 错误类型速查

### 1. Lombok @Data/@Getter 生成失败 → cannot find symbol

**症状：** 大量 `cannot find symbol: getXxx()` / `setXxx()` / `log`
**根因：** 注解处理未正确配置

**修复：**
```bash
# 确认 maven-compiler-plugin 版本
grep -A5 "maven-compiler-plugin" pom.xml
# 必须 < 3.12.0（推荐 3.11.0）

# 确认 annotationProcessorPaths + proc=full
grep -A10 "annotationProcessorPaths" pom.xml | head -15
```

正确配置：
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.11.0</version>
    <configuration>
        <source>21</source>
        <target>21</target>
        <proc>full</proc>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

### 2. javax.servlet 编译错误 → Shiro 2.1 javax/jakarta 冲突

**症状：**
```
incompatible types: jakarta.servlet.ServletRequest cannot be converted to javax.servlet.ServletRequest
method does not override or implement a method from a supertype
```

**根因：** Shiro 2.1.0 的 `AccessControlFilter` 仍用 `javax.servlet.ServletRequest/ServletResponse`

**修复：**
```java
// CustomAccessControlFilter.java 中
// 方法签名用 javax (匹配 Shiro 父类):
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.ServletException;

// 方法体内用 jakarta (实际使用):
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
```

### 3. ShiroConfig 类型不匹配

**症状：**
```
LinkedHashMap<String,jakarta.servlet.Filter> cannot be converted to Map<String,javax.servlet.Filter>
```

**修复：** `ShiroConfig.java` 中把 `import jakarta.servlet.Filter` 改为 `import javax.servlet.Filter`

### 4. count() 返回 long 而非 int

**症状：**
```
incompatible types: long cannot be converted to int
```

**修复：**
```bash
# 批量替换接收类型
find src/ -name "*.java" -exec sed -i 's/Integer \([a-z]*\) = .*\.count(/long \1 = \1\.count(/g' {} \;
```
或手动：把 `int count = xxx.count()` 改成 `long count = xxx.count()`

### 5. APPLICATION_JSON_UTF8 找不到

**症状：**
```
cannot find symbol: variable APPLICATION_JSON_UTF8
```

**修复：** Spring 6+ 已移除 `APPLICATION_JSON_UTF8`。替换为 `MediaType.APPLICATION_JSON`（Spring 5+ 默认 UTF-8）

### 6. 父类字段 private → 子类无法访问

**症状：**
```
orgId has private access in PageReqVO
```

**修复：** 把 `private String orgId` 改为 `protected String orgId`（在父类中）

### 7. MyBatis-Plus IService 找不到

**症状：**
```
cannot find symbol: class IService
```

**修复：** 在 pom.xml 添加：
```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring</artifactId>
    <version>${mybatis-plus.version}</version>
</dependency>
```

### 8. MCOMPILER-576（注解处理不传给 javac）

**诊断：**
```bash
mvn compile -X 2>&1 | grep -i "processor\|lombok\|annotation"
# 有 annotationProcessorPaths 但无 -processorpath → MCOMPILER-576
```

**修复：** 降级到 maven-compiler-plugin 3.11.0

## 完整诊断流程

```bash
cd /home/qiuming/develop/javaweb/source

# 1. 看错误总数
echo "错误数:" && mvn clean compile 2>&1 | grep -c "ERROR"

# 2. 看唯一错误类型
mvn clean compile 2>&1 | grep "ERROR" | grep "symbol:" | sort -u

# 3. 看具体文件
mvn clean compile 2>&1 | grep "\.java:"

# 4. 检查 pom.xml 关键配置
echo "--- compiler plugin ---"
grep -A15 "maven-compiler-plugin" pom.xml | head -20
echo "--- Lombok ---"
grep "lombok" pom.xml
echo "--- parent ---"
grep -A1 "parent>" pom.xml | head -4
```

## 12FZ 特有场景（SB 2.7→4.1.0 升级陷阱）

参见 `team-member-senioreng` 技能中的 `references/sb-4-upgrade-attempt.md`
