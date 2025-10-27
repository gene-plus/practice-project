# Git 操作指南 📖

## 基础命令

### 配置
```bash
# 设置用户名和邮箱
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# 查看配置
git config --list
```

### 初始化仓库
```bash
# 初始化新仓库
git init

# 克隆远程仓库
git clone https://github.com/username/repository.git
```

### 基本操作
```bash
# 查看状态
git status

# 添加文件到暂存区
git add filename.js
git add .  # 添加所有文件

# 提交更改
git commit -m "提交信息"

# 查看提交历史
git log
git log --oneline  # 简洁格式
```

## 分支操作

### 创建和切换分支
```bash
# 创建新分支
git branch feature-branch

# 切换分支
git checkout feature-branch

# 创建并切换到新分支
git checkout -b feature-branch
```

### 合并分支
```bash
# 切换到主分支
git checkout main

# 合并feature-branch到当前分支
git merge feature-branch

# 删除分支
git branch -d feature-branch
```

## 远程操作

### 远程仓库
```bash
# 添加远程仓库
git remote add origin https://github.com/username/repository.git

# 查看远程仓库
git remote -v

# 推送到远程仓库
git push -u origin main

# 拉取更新
git pull origin main
```

## 高级操作

### 变基
```bash
# 将当前分支变基到main分支
git rebase main
```

### 回退操作
```bash
# 回退到上一个提交
git reset --hard HEAD~1

# 回退到指定提交
git reset --hard commit-hash
```

### 标签
```bash
# 创建标签
git tag v1.0.0

# 推送标签到远程
git push origin v1.0.0

# 查看所有标签
git tag
```

## 练习任务

1. **创建功能分支**：为每个新功能创建独立的分支
2. **规范提交信息**：使用清晰的提交信息格式
3. **定期推送**：保持本地和远程仓库同步
4. **解决冲突**：学习处理合并冲突
5. **使用标签**：为重要版本打标签

## 最佳实践

- ✅ 经常提交小的更改
- ✅ 写清晰的提交信息
- ✅ 在功能分支上开发
- ✅ 推送前拉取最新更改
- ✅ 使用 .gitignore 忽略不需要的文件
