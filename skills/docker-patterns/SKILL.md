---
name: docker-patterns
description: Docker 容器化模式 — Dockerfile 编写、多阶段构建、Compose 编排、最佳实践。用于服务部署和开发环境。
origin: FZBC
version: 1.0.0
tags: [docker, container, devops, deployment]
related_skills: [rules-common, server-tech]
---

# Docker 容器化模式

## 何时加载

- 编写 Dockerfile 容器化应用
- 多阶段构建优化镜像大小
- 使用 docker-compose 编排多服务
- 调试容器运行问题
- CI/CD 中构建镜像

## Dockerfile 最佳实践

```dockerfile
# ✅ 多阶段构建
# Stage 1: 编译
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: 运行（镜像只含 JRE，不含 JDK 和依赖源码）
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```dockerfile
# ✅ Go 服务（更小镜像）
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server ./cmd/server

FROM alpine:3.20
RUN apk --no-cache add ca-certificates
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

## 镜像瘦身技巧

```dockerfile
# ❌ 不要：一层安装不清理依赖（镜像大）
RUN apt-get update && apt-get install -y curl vim

# ✅ 正确：同层安装 + 清理
RUN apt-get update && apt-get install -y curl \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# ❌ 不要：每步 COPY 产生新层
COPY package.json .
RUN npm install
COPY . .

# ✅ 正确：利用缓存，依赖不变就不重装
COPY package.json package-lock.json ./
RUN npm ci --only=production
COPY . .
```

## docker-compose 编排

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=dev
      - DB_URL=jdbc:postgresql://db:5432/suzao
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: suzao
      POSTGRES_USER: suzao
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped

volumes:
  pgdata:
```

## 健康检查

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -f http://localhost:8080/actuator/health || exit 1
```

## 安全注意

- ❌ 不要用 `root` 用户运行应用（加 `USER appuser`）
- ❌ 不要硬编码密码在 Dockerfile（用环境变量或 Docker Secrets）
- ❌ 不要暴露不必要的端口
- ✅ 使用 `COPY` 而非 `ADD`（除非需要自动解压）
- ✅ 固定基础镜像版本标签（不用 `latest`）

## 调试

```bash
# 进入运行中的容器
docker exec -it <container> sh

# 查看日志
docker logs -f <container>

# 查看资源占用
docker stats

# 清理无用资源
docker system prune -f
```
