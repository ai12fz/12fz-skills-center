---
name: react-patterns
description: React 开发模式 — 组件设计、Hooks、状态管理、性能优化、测试。用于 React 前端开发。
origin: FZBC
version: 1.0.0
tags: [react, frontend, typescript, patterns]
related_skills: [rules-common, testing-patterns]
---

# React 开发模式

## 何时加载

- 编写 React 组件（函数组件）
- 设计组件层级和 props
- 管理本地或全局状态
- 处理副作用（API 请求、订阅）
- 优化渲染性能
- 编写 React 测试

## 组件设计原则

```tsx
// ✅ 单一职责 — 一个组件只做一件事
// ✅ props 类型明确 — 用 interface 定义
// ✅ 组件小而专注 — 超过 200 行考虑拆分
// ✅ 避免副作用混合 — 数据获取和 UI 渲染分开

interface UserCardProps {
  user: User;
  onSelect: (id: string) => void;
}

const UserCard: React.FC<UserCardProps> = ({ user, onSelect }) => {
  return (
    <div className="user-card" onClick={() => onSelect(user.id)}>
      <Avatar src={user.avatar} name={user.name} />
      <span>{user.name}</span>
    </div>
  );
};
```

## Hooks 模式

```tsx
// ✅ 自定义 Hook 封装业务逻辑
function useUsers(orgId: string) {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (!orgId) return;
    setLoading(true);
    fetch(`/api/users?orgId=${orgId}`)
      .then(r => r.json())
      .then(data => setUsers(data.data))
      .finally(() => setLoading(false));
  }, [orgId]);

  return { users, loading };
}

// 在组件中使用
const UserList: React.FC<{ orgId: string }> = ({ orgId }) => {
  const { users, loading } = useUsers(orgId);
  if (loading) return <Loading />;
  return <div>{users.map(u => <UserCard key={u.id} user={u} />)}</div>;
};
```

## 状态管理

```tsx
// 小型状态用 useState + useContext
// 中型状态用 useReducer
// 大型状态用 Zustand / Jotai（轻量）

// Context 模式
const UserContext = createContext<UserContextType | null>(null);

export const UserProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [user, setUser] = useState<User | null>(null);
  return (
    <UserContext.Provider value={{ user, setUser }}>
      {children}
    </UserContext.Provider>
  );
};

export const useUser = () => {
  const ctx = useContext(UserContext);
  if (!ctx) throw new Error('useUser must be used within UserProvider');
  return ctx;
};
```

## 性能优化

```tsx
// ✅ React.memo — 避免不必要的重渲染
const ExpensiveItem = React.memo(({ data }: { data: Item }) => {
  return <div>{/* 渲染逻辑 */}</div>;
});

// ✅ useMemo — 缓存计算结果
const sorted = useMemo(() => {
  return [...items].sort((a, b) => b.priority - a.priority);
}, [items]);

// ✅ useCallback — 稳定回调引用
const handleSelect = useCallback((id: string) => {
  setSelected(id);
}, []);

// ❌ 不要过度优化 — 只在有性能问题时加 memo
```

## 错误边界

```tsx
class ErrorBoundary extends React.Component<
  { children: React.ReactNode; fallback?: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error('Component error:', error, info);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || <div>出错了，请刷新页面</div>;
    }
    return this.props.children;
  }
}
```

## 与后端 API 交互（12FZ 模式）

```tsx
// 中台前端统一使用 layui table + Vue 2
// React 组件（如聊天界面）通过 fetch 调用后端 API

// 统一响应处理
async function apiGet<T>(url: string): Promise<T> {
  const res = await fetch(url);
  const data = await res.json();
  if (data.code !== 200) {
    throw new Error(data.msg || '请求失败');
  }
  return data.data;
}
```

## 测试

```tsx
import { render, screen, fireEvent } from '@testing-library/react';

test('should render user card and handle click', () => {
  const onSelect = jest.fn();
  render(<UserCard user={mockUser} onSelect={onSelect} />);
  
  fireEvent.click(screen.getByText('张三'));
  expect(onSelect).toHaveBeenCalledWith('u001');
});
```
