---
name: deployment-patterns
description: 部署模式 — 环境管理、发布策略、回滚流程、健康检查、日志收集。用于后端服务部署。
origin: FZBC
version: 1.0.0
tags: [deployment, devops, release, patterns]
related_skills: [docker-patterns, server-tech, rules-common]
---

# 部署模式

## 何时加载

- 部署新服务
- 设计发布流程
- 处理部署故障
- 配置监控和日志

## 环境管理

```
环境       用途               配置方式
dev        开发调试            application-dev.yml
staging    预发布验证          用生产配置子集
production 线上运行            独立配置，加密敏感信息
```

## 发布策略（12FZ）

```bash
# 12FZ Java 服务部署流程
cd /home/qiuming/develop/javaweb/source

# 1. 编译打包
mvn clean package -DskipTests -q

# 2. 备份旧版本
cp target/manager.jar target/manager.jar.bak.$(date +%Y%m%d_%H%M%S)

# 3. 停旧进程
PID=$(ps aux | grep "manager.jar" | grep -v grep | awk '{print $2}')
kill $PID
sleep 3
kill -0 $PID 2>/dev/null && kill -9 $PID

# 4. 启动新版本
nohup java -jar target/manager.jar \
  --spring.config.additional-location=file:./application-dev.yml \
  >> /tmp/erp-dev.log 2>&1 &

# 5. 验证启动
sleep 10
tail -5 /tmp/erp-dev.log
curl -s http://localhost:8080/actuator/health
```

## 回滚流程

```bash
# 回滚步骤
# 1. 确认要回滚到的版本
ls -t target/manager.jar.bak.* | head -5

# 2. 用备份 jar 替换
cp target/manager.jar.bak.20260611_143000 target/manager.jar

# 3. 重新启动
kill $PID && sleep 3
nohup java -jar target/manager.jar ... >> /tmp/erp-dev.log 2>&1 &

# 4. 验证
tail -5 /tmp/erp-dev.log
```

## 健康检查

```yaml
# Spring Boot Actuator
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

## 日志

```yaml
# 日志配置
logging:
  level:
    com.system.project: DEBUG
  file:
    path: /var/log/app/
    name: /var/log/app/manager.log
  logback:
    rollingpolicy:
      max-history: 30         # 保留30天
      max-file-size: 100MB    # 每个文件100MB
```

## 监控检查项

```bash
# 部署后必查
# 1. 进程是否运行
ps aux | grep java | grep -v grep

# 2. 端口是否监听
ss -tlnp | grep 8080

# 3. 日志是否有异常
tail -20 /var/log/app/manager.log | grep -i "error\|exception\|failed"

# 4. API 是否正常
curl -s http://localhost:8080/api/health

# 5. 数据库连接
curl -s http://localhost:8080/actuator/health | python3 -c "import json,sys; print(json.load(sys.stdin))"
```
