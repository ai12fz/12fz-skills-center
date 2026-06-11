---
name: error-handling
description: 错误处理模式 — 适用于 Java、Python、Go。包含结构化错误、重试策略、熔断、用户端错误消息。
origin: FZBC
version: 1.0.0
tags: [patterns, error-handling, best-practice]
related_skills: [springboot-patterns, rules-common]
---

# 错误处理模式

## 何时加载

- 设计新模块/服务的错误类型层次
- 添加重试逻辑或熔断器
- 审核 API 端点是否缺少错误处理
- 实现用户端错误消息和反馈
- 调试级联故障或 silent 异常吞噬

## 核心原则

1. **快速失败、明确报错** — 在错误发生处处理，不层层包裹
2. **结构化错误** — 使用错误码而非字符串消息
3. **用户消息 ≠ 开发者消息** — 用户看友好提示，服务端记全量日志
4. **绝不 silent 吞异常** — 每个 catch 要么处理、要么重新抛出、要么记录日志
5. **错误是 API 契约的一部分** — 记录客户端可能收到的每个错误码

## Java 错误模式

### 异常层次

```java
// 业务异常
public class BusinessException extends RuntimeException {
    private final int code;
    private final String message;
    
    public BusinessException(BaseResponseCode responseCode) {
        this.code = responseCode.getCode();
        this.message = responseCode.getMsg();
    }
}

// 统一响应
@Data
public class DataResult<T> {
    private int code;
    private String msg;
    private T data;
    
    public static <T> DataResult<T> success(T data) {
        DataResult<T> result = new DataResult<>();
        result.setCode(200);
        result.setMsg("success");
        result.setData(data);
        return result;
    }
    
    public static <T> DataResult<T> error(int code, String msg) {
        DataResult<T> result = new DataResult<>();
        result.setCode(code);
        result.setMsg(msg);
        return result;
    }
}
```

### 重试

```java
public <T> T withRetry(Supplier<T> supplier, int maxRetries) {
    Exception lastEx = null;
    for (int i = 0; i < maxRetries; i++) {
        try {
            return supplier.get();
        } catch (Exception ex) {
            lastEx = ex;
            if (i < maxRetries - 1) {
                try {
                    Thread.sleep((long) Math.pow(2, i) * 100L);
                } catch (InterruptedException ie) {
                    Thread.currentThread().interrupt();
                    throw new BusinessException(BaseResponseCode.SYSTEM_BUSY);
                }
            }
        }
    }
    throw new BusinessException(BaseResponseCode.SYSTEM_BUSY);
}
```

## Python 错误模式

```python
# 结构化业务异常
class BusinessError(Exception):
    def __init__(self, code: int, message: str):
        self.code = code
        self.message = message
        super().__init__(f"[{code}] {message}")

# 统一 API 响应
def api_response(data=None, code=200, msg="success"):
    return {"code": code, "msg": msg, "data": data}

def api_error(code: int, msg: str):
    return api_response(code=code, msg=msg)

# 带重试
import time
def with_retry(fn, max_retries=3):
    for i in range(max_retries):
        try:
            return fn()
        except Exception as e:
            if i == max_retries - 1:
                raise
            time.sleep(2 ** i * 0.1)
```

## Go 错误模式

```go
// 业务错误码
type BusinessError struct {
    Code    int
    Message string
}

func (e *BusinessError) Error() string {
    return fmt.Sprintf("[%d] %s", e.Code, e.Message)
}

// 统一 API 响应
type APIResponse struct {
    Code int         `json:"code"`
    Msg  string      `json:"msg"`
    Data interface{} `json:"data"`
}

// 带重试
func WithRetry(fn func() error, maxRetries int) error {
    var lastErr error
    for i := 0; i < maxRetries; i++ {
        if err := fn(); err != nil {
            lastErr = err
            time.Sleep(time.Duration(math.Pow(2, float64(i))) * 100 * time.Millisecond)
            continue
        }
        return nil
    }
    return lastErr
}
```

## 日志规范

```java
// ✅ 正确：打印关键参数 + 异常
log.error("order_pay_failed orderId={} amount={}", orderId, amount, exception);

// ❌ 不要：无上下文信息
log.error("处理失败");

// ❌ 不要：打印敏感信息
log.error("用户密码={}", password);
```
