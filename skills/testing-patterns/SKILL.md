---
name: testing-patterns
description: 通用测试模式 — 单元测试、集成测试、测试策略、Mock 模式。跨语言（Java/Python/Go/TS）适用。
origin: FZBC
version: 1.0.0
tags: [testing, patterns, quality]
related_skills: [rules-common, rules-java, java-build-resolver]
---

# 通用测试模式

## 何时加载

- 为新功能编写测试
- 设计测试策略
- 选择测试框架和工具
- 重构代码时确保测试覆盖

## 测试金字塔

```
      /\          E2E 测试（少量）
     /  \         关键业务流程
    /    \
   /______\
  / 集成测试 \    中等数量
 /    (API)   \    Service 层
/______________\
/   单元测试    \  大量
/   (函数/类)    \  快速执行
/________________\
```

## 测试命名规范

```java
// Java: test{Method}_{Scenario}_should{Expected}
@Test
void findById_UserExists_shouldReturnUser() { }

@Test
void create_DuplicateEmail_shouldThrowException() { }

# Python: test_{function}_{scenario}
def test_find_by_id_user_exists_returns_user():
    pass

def test_create_duplicate_email_raises_error():
    pass
```

## Mock 模式

```java
// Java (Mockito)
@Mock
private UserMapper userMapper;

@InjectMocks
private UserServiceImpl userService;

@Test
void findById_shouldCallMapper() {
    when(userMapper.selectById("u001")).thenReturn(mockUser);
    UserVO result = userService.getById("u001");
    verify(userMapper).selectById("u001");
    assertNotNull(result);
}
```

```python
# Python (pytest + unittest.mock)
from unittest.mock import Mock, patch

def test_get_user():
    mock_repo = Mock()
    mock_repo.get_by_id.return_value = {"id": "u001", "name": "test"}
    svc = UserService(repo=mock_repo)
    result = svc.get_by_id("u001")
    mock_repo.get_by_id.assert_called_once_with("u001")
    assert result["name"] == "test"
```

## 测试数据管理

```java
// Java: 用测试 fixture 工厂
public class TestDataFactory {
    public static User createTestUser() {
        User user = new User();
        user.setId("test-id");
        user.setUsername("test-user");
        user.setOrgId("test-org");
        return user;
    }
}
```

```python
# Python: 用 pytest fixture
@pytest.fixture
def test_user():
    return User(id="test-id", username="test-user", org_id="test-org")

@pytest.fixture
def mock_db():
    db = Mock()
    db.users = {"test-id": User(id="test-id", username="test-user")}
    return db
```

## 覆盖策略

- 业务核心逻辑：覆盖率 ≥ 90%
- Service 层：覆盖率 ≥ 80%
- Controller 层：覆盖率 ≥ 70%
- 工具/配置：覆盖率 ≥ 50%
- **关键路径必须测试**：登录、支付、数据写入、权限检查
