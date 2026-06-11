---
name: golang-patterns
description: Go 开发模式 — 项目结构、HTTP 服务、错误处理、并发、测试。用于 Go 后端开发。
origin: FZBC
version: 1.0.0
tags: [go, golang, patterns, backend]
related_skills: [error-handling, rules-common]
---

# Go 开发模式

## 何时加载

- 编写 Go HTTP 服务或 API
- 处理并发或 goroutine
- 使用标准库或 gin/echo 框架
- 编写 Go 测试
- 错误处理设计

## 项目结构

```
project/
├── cmd/            ← 入口 main.go
├── internal/       ← 私有包
│   ├── handler/    ← HTTP handler
│   ├── service/    ← 业务逻辑
│   ├── repository/ ← 数据访问
│   └── model/      ← 数据模型
├── pkg/            ← 可导出公共包
├── config/         ← 配置
└── go.mod
```

## HTTP Handler（标准库）

```go
// handler/user.go
type UserHandler struct {
    service *service.UserService
}

func NewUserHandler(svc *service.UserService) *UserHandler {
    return &UserHandler{service: svc}
}

func (h *UserHandler) List(w http.ResponseWriter, r *http.Request) {
    users, err := h.service.List(r.Context())
    if err != nil {
        respondError(w, http.StatusInternalServerError, err.Error())
        return
    }
    respondJSON(w, http.StatusOK, users)
}
```

## HTTP Handler（gin）

```go
func (h *UserHandler) List(c *gin.Context) {
    users, err := h.service.List(c.Request.Context())
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
        return
    }
    c.JSON(http.StatusOK, users)
}
```

## 错误处理

```go
// 自定义错误类型
type AppError struct {
    Code    int    `json:"code"`
    Message string `json:"message"`
}

func (e *AppError) Error() string {
    return fmt.Sprintf("[%d] %s", e.Code, e.Message)
}

var (
    ErrNotFound    = &AppError{Code: 404, Message: "resource not found"}
    ErrBadRequest  = &AppError{Code: 400, Message: "bad request"}
    ErrInternal    = &AppError{Code: 500, Message: "internal error"}
)
```

## 并发模式

```go
// 错误组 + 超时
func batchProcess(ctx context.Context, items []Item) error {
    g, ctx := errgroup.WithContext(ctx)
    sem := make(chan struct{}, 10) // 限制并发为 10
    
    for _, item := range items {
        item := item
        g.Go(func() error {
            sem <- struct{}{}
            defer func() { <-sem }()
            
            select {
            case <-ctx.Done():
                return ctx.Err()
            default:
                return process(item)
            }
        })
    }
    return g.Wait()
}
```

## 测试

```go
func TestUserService_Create(t *testing.T) {
    mockRepo := new(MockUserRepository)
    svc := NewUserService(mockRepo)
    
    mockRepo.On("Save", mock.Anything).Return(nil)
    
    user, err := svc.Create(context.Background(), "test@example.com")
    assert.NoError(t, err)
    assert.NotEmpty(t, user.ID)
    mockRepo.AssertExpectations(t)
}
```

## 配置最佳实践

```go
type Config struct {
    Port    int    `env:"PORT" envDefault:"8080"`
    DBPath  string `env:"DB_PATH" envDefault:"./data.db"`
    Debug   bool   `env:"DEBUG"`
}

func LoadConfig() (*Config, error) {
    var cfg Config
    if err := env.Parse(&cfg); err != nil {
        return nil, fmt.Errorf("load config: %w", err)
    }
    return &cfg, nil
}
```
