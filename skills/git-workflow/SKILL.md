---
name: git-workflow
description: Git 工作流模式 — 分支策略、提交规范、PR 流程、冲突解决、版本管理。用于团队协作。
origin: FZBC
version: 1.0.0
tags: [git, workflow, version-control, collaboration]
related_skills: [rules-common, conventional-commit, github-pr-workflow]
---

# Git 工作流

## 何时加载

- 创建新分支
- 提交代码
- 处理合并冲突
- 发起或审查 PR
- 版本发布

## 分支策略

```
main          ← 生产分支（只通过 PR 合入）
  └── dev     ← 开发分支
       ├── feat/xxx      ← 新功能
       ├── fix/xxx       ← Bug 修复
       ├── refactor/xxx  ← 重构
       └── docs/xxx      ← 文档
```

## 提交规范

```
格式: [类型] 简短描述（50字内）

类型:
feat     新功能
fix      Bug 修复
refactor 重构
docs     文档
test     测试
chore    工具/配置变更
style    格式变更（不涉及逻辑）

示例:
[feat] 用户列表支持分页查询
[fix] 修复 org_id 为空时查询异常
[refactor] 将 UserController 拆分为多文件
```

## 12FZ 附加规则

```bash
# 1. 每次修改必须加版本号（老板规矩 2026-06-03）
# 改出问题可精确回退到指定版本

# 2. 改完后必须自查
bash ~/code-review.sh
# 执行：安全扫描 + SQL注入检查 + CRG影响半径分析 + 拼音变量名检查

# 3. 确认无误后提交
git add -A && git commit -m '[verified] 你的说明'

# 4. 删除文件后必须立即 push
# 本地删不算完——老板规矩
```

## PR 流程

```markdown
## PR 标题: [类型] 简短描述

### 变更内容
- 新增了什么
- 修改了什么
- 删除了什么

### 影响范围
<!-- CRG 影响半径分析结果 -->
- 影响文件: ...
- 风险等级: 低/中/高

### 自测结果
- [ ] 编译通过
- [ ] 单元测试通过
- [ ] code-review.sh 通过
- [ ] CRG 影响半径分析确认无意外影响

### 相关 Issue
Closes #123
```

## 冲突解决

```bash
# 1. 拉取最新代码
git checkout dev
git pull

# 2. Rebase 到最新
git checkout feat/my-feature
git rebase dev

# 3. 解决冲突（手动编辑冲突文件）
# 冲突标记：
# <<<<<<< HEAD
# 当前分支的内容
# =======
# 被合并分支的内容
# >>>>>>> dev

# 4. 继续 rebase
git add <resolved-file>
git rebase --continue

# 5. 如果不想 rebase 了
git rebase --abort
```

## 版本发布

```bash
# 1. 创建 tag
git tag -a v10.15.0 -m "v10.15.0: 新增权限管理模块"

# 2. 推送 tag
git push origin v10.15.0

# 3. 生成变更日志
git log --oneline v10.14.0..v10.15.0 --no-merges
```
