---
name: frontend-patterns
description: 前端通用模式 — 布局、CSS、浏览器兼容、可访问性、性能。适用于 Vue 2 / React 前端开发。
origin: FZBC
version: 1.0.0
tags: [frontend, css, html, vue, react, patterns]
related_skills: [react-patterns, rules-common]
---

# 前端通用模式

## 何时加载

- 设计页面布局
- 编写 CSS 样式
- 处理浏览器兼容问题
- 优化前端性能
- 确保可访问性

## 布局模式

```html
<!-- 12FZ 聊天系统三栏布局（v_main.html 模式）-->
<div class="app-layout">
  <aside class="sidebar-left">   <!-- 好友/消息列表，260px -->
    <sz-chatside></sz-chatside>
  </aside>
  <main class="main-content">     <!-- 聊天内容，自适应 -->
    <sz-chatcontent></sz-chatcontent>
  </main>
  <aside class="sidebar-right">  <!-- 详情面板，320px -->
  </aside>
</div>
```

```css
.app-layout {
  display: flex;
  height: 100vh;
}
.sidebar-left {
  width: 260px;
  flex-shrink: 0;
}
.main-content {
  flex: 1;
  min-width: 0;  /* 防止 flex 溢出 */
}
.sidebar-right {
  width: 320px;
  flex-shrink: 0;
}
```

## CSS 规范

```css
/* ✅ BEM 命名 */
.block {}
.block__element {}
.block__element--modifier {}

/* ✅ 变量统一管理 */
:root {
  --color-primary: #1890ff;
  --color-success: #52c41a;
  --color-warning: #faad14;
  --color-error: #f5222d;
  --sidebar-width: 260px;
  --header-height: 56px;
}

/* ❌ 不要行内样式 */
/* ✅ 用 class 代替 */
```

## 响应式（12FZ 聊天系统）

```css
/* 桌面优先设计，移动端做适配 */
@media (max-width: 768px) {
  .sidebar-right {
    display: none;  /* 移动端隐藏右侧面板 */
  }
  .sidebar-left {
    width: 100%;     /* 移动端全屏 */
  }
}
```

## 性能

```html
<!-- ✅ 图片懒加载 -->
<img loading="lazy" src="avatar.jpg" alt="头像">

<!-- ✅ 资源预加载 -->
<link rel="preload" href="font.woff2" as="font" crossorigin>

<!-- ❌ 不要加载未使用的 CSS/JS -->
<!-- 移除：<link rel="stylesheet" href="old-theme.css"> -->
```

```javascript
// ✅ 防抖（搜索框输入）
function debounce(fn, delay = 300) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

// ✅ 节流（滚动事件）
function throttle(fn, interval = 200) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= interval) {
      last = now;
      fn(...args);
    }
  };
}
```

## 可访问性

```html
<!-- ✅ 图片加 alt -->
<img src="icon.png" alt="搜索">

<!-- ✅ 表单 label -->
<label for="username">用户名</label>
<input id="username" type="text">

<!-- ✅ 语义化 HTML -->
<nav>导航</nav>
<main>主要</main>
<aside>侧栏</aside>
```
