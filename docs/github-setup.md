# GraftGuard GitHub仓库设置指南

## 第一步：在GitHub上创建仓库

### 方式1：通过GitHub网页界面

1. 访问 https://github.com/new
2. 填写以下信息：
   - **Repository name**: `graftguard`
   - **Description**: `肾移植术后康复监测Web应用`
   - **Visibility**: 选择 `Public` 或 `Private`
   - **Important**: ❌ 不要勾选 "Initialize this repository with a README"
   - **Important**: ❌ 不要勾选 "Add .gitignore"
   - **Important**: ❌ 不要勾选 "Choose a license"

3. 点击 "Create repository" 按钮

### 方式2：使用GitHub CLI（如果已安装gh）

```bash
gh repo create graftguard \
  --public \
  --description "肾移植术后康复监测Web应用" \
  --source=. \
  --remote=origin
```

## 第二步：连接本地仓库到GitHub

仓库创建完成后，在本地项目目录执行以下命令：

```bash
# 添加远程仓库
git remote add origin https://github.com/shiqi4712/graftguard.git

# 重命名当前分支为main
git branch -M main

# 推送到GitHub
git push -u origin main
```

## 第三步：设置GitHub Flow分支

```bash
# 创建dev分支
git checkout -b dev

# 推送dev分支到GitHub
git push -u origin dev
```

## 第四步：设置分支保护规则（可选但推荐）

### main分支保护设置

1. 访问 https://github.com/shiqi4712/graftguard/settings/branches
2. 点击 "Add rule"
3. Branch pattern: `main`
4. 启用以下选项：
   - ✅ Require pull request reviews before merging
   - ✅ Require approvals: 1
   - ✅ Dismiss stale PR approvals when new commits are pushed
   - ✅ Require status checks to pass before merging
   - ✅ Require branches to be up to date before merging
5. 点击 "Create"

### dev分支保护设置

重复上述步骤，Branch pattern设置为 `dev`

## 验证设置

### 检查远程连接
```bash
git remote -v
```

应该显示：
```
origin	https://github.com/shiqi4712/graftguard.git (fetch)
origin	https://github.com/shiqi4712/graftguard.git (push)
```

### 检查分支
```bash
git branch -a
```

应该显示main和dev分支。

### 检查GitHub仓库
访问 https://github.com/shiqi4712/graftguard 确认文件已正确上传。

## 下一步

设置完成后，其他团队成员可以按照以下方式加入：

```bash
# 克隆仓库
git clone https://github.com/shiqi4712/graftguard.git
cd graftguard

# 切换到dev分支
git checkout dev

# 创建功能分支
git checkout -b feature/your-feature-name
```

详细协作流程请参考 [docs/git-collaboration-guide.md](docs/git-collaboration-guide.md)
