# GraftGuard Git 协作指南

## 概述

本文档定义了GraftGuard项目的Git协作流程和规范，确保团队成员能够高效协作。

## 分支策略：GitHub Flow

我们采用GitHub Flow分支策略，适合持续交付场景。

### 分支结构

| 分支 | 用途 | 来源 | 合并目标 |
|------|------|------|---------|
| `main` | 生产环境代码 | - | 只接受从dev的合并 |
| `dev` | 开发主分支 | main | 功能分支合并到这里 |
| `feature/xxx` | 功能开发分支 | dev | dev |
| `bugfix/xxx` | Bug修复分支 | dev | dev |
| `hotfix/xxx` | 紧急修复分支 | main | main & dev |

### 分支命名规范

- `feature/` 前缀：新功能开发
  - 示例：`feature/patient-dashboard`
  - 示例：`feature/medication-reminder`

- `bugfix/` 前缀：Bug修复
  - 示例：`bugfix/login-validation`
  - 示例：`bugfix/alert-notification`

- `hotfix/` 前缀：紧急修复（生产环境问题）
  - 示例：`hotfix/critical-alert-fix`

## 工作流程

### 1. 开始新功能/修复

```bash
# 确保本地代码最新
git checkout dev
git pull origin dev

# 创建功能分支
git checkout -b feature/your-feature-name
```

### 2. 开发与提交

```bash
# 查看更改
git status

# 暂存更改
git add .

# 提交更改（遵循提交信息规范）
git commit -m "feat: add patient dashboard widgets"
```

### 3. 推送到远程

```bash
git push -u origin feature/your-feature-name
```

### 4. 创建Pull Request

1. 访问GitHub仓库页面
2. 点击 "New Pull Request"
3. 选择 `feature/your-feature-name` → `dev`
4. 填写PR描述（使用提供的模板）
5. 申请代码审查
6. 等待CI通过和Review批准

### 5. 合并Pull Request

- 使用 "Squash and merge" 或 "Merge commit"
- 删除已合并的功能分支

### 6. 同步到main（发布时）

```bash
git checkout main
git pull origin main
git merge dev
git push origin main
```

## 提交信息规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

### 格式

```
<type>[optional scope]: <subject>

[optional body]

[optional footer(s)]
```

### Type 类型

- `feat`: 新功能
- `fix`: Bug修复
- `docs`: 文档更新
- `style`: 代码格式调整（不影响功能）
- `refactor`: 重构代码
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建/工具配置
- `ci`: CI/CD相关

### 示例

```bash
# 功能
feat(dashboard): add patient trend charts

# Bug修复
fix(auth): correct session timeout handling

# 文档
docs(api): update medication endpoints

# 重构
refactor(alert): extract alert engine logic
```

## 代码审查要求

### Pull Request 准则

- [ ] 代码已通过所有本地测试
- [ ] 新功能/修复已添加相应的测试用例
- [ ] 已更新相关文档（如有必要）
- [ ] 代码符合项目编码规范
- [ ] PR描述清晰说明变更内容
- [ ] 关联的Issue已标注

### 审查流程

1. **自审（Self-Review）**：开发者提交前自查
2. **同伴审查**：至少一名团队成员审查
3. **专业审查**：涉及医疗逻辑的需领域专家审查
4. **安全审查**：涉及数据安全的需安全合规官审查

## 冲突解决

### 发生冲突时

```bash
# 切换到dev分支
git checkout dev

# 获取最新代码
git pull origin dev

# 合并你的分支
git merge feature/your-feature-name

# 解决冲突（编辑冲突文件）

# 标记冲突已解决
git add <resolved-files>

# 完成合并
git commit

# 推送更新
git push origin dev
```

### 冲突解决最佳实践

- 优先沟通，了解其他开发者的意图
- 保留双方的有效更改
- 保留测试确保功能完整性
- 必要时进行三方通话讨论

## 团队成员入职指南

### 新成员首次设置

```bash
# 克隆仓库
git clone https://github.com/your-org/graftguard.git
cd graftguard

# 配置Git用户信息
git config user.name "Your Name"
git config user.email "your.email@example.com"

# 获取所有远程分支
git fetch --all

# 切换到dev分支开始开发
git checkout dev
git pull origin dev

# 创建功能分支
git checkout -b feature/your-feature-name

# 复制环境变量模板
cp .env.example .env
# 编辑 .env 配置本地环境
```

### 每日工作流

```bash
# 开始工作前同步代码
git checkout dev
git pull origin dev

# 创建新功能分支
git checkout -b feature/feature-name

# ... 开发和提交 ...

# 推送并创建PR
git push -u origin feature/feature-name
```

## 保护规则（需在GitHub设置）

### main 分支

- ✅ Require pull request reviews before merging
- ✅ Require approvals: 1
- ✅ Require status checks to pass before merging
- ✅ Require branches to be up to date before merging
- ❌ Allow auto-merge

### dev 分支

- ✅ Require pull request reviews before merging
- ✅ Require approvals: 1
- ✅ Require status checks to pass before merging

## 安全最佳实践

1. **环境变量**：`.env` 文件在 `.gitignore` 中，使用 `.env.example` 作为模板
2. **敏感数据**：永远不要提交密钥、密码等敏感信息
3. **分支权限**：生产分支有严格的合并权限控制
4. **代码审查**：所有代码必须经过审查才能合并
5. **CI/CD**：自动运行安全扫描（可选）

## 常用命令速查

```bash
# 查看状态
git status

# 查看分支
git branch -a

# 查看远程
git remote -v

# 查看提交历史
git log --oneline --graph

# 取消暂存
git reset HEAD <file>

# 撤销未提交的更改
git checkout -- <file>

# 查看差异
git diff

# 暂存当前工作
git stash

# 恢复暂存的工作
git stash pop
```

## 问题排查

### 常见问题

**Q: 推送被拒绝？**
A: 先拉取远程更改：`git pull origin dev --rebase`

**Q: 无法切换分支？**
A: 提交或暂存当前更改：`git stash` 或 `git commit`

**Q: 忘记添加文件到提交？**
A: 使用 `git commit --amend`（仅限本地未推送的提交）

## 联系方式

如有协作相关问题，请联系团队负责人或DevOps工程师。
