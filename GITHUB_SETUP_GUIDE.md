# GitHub 仓库创建指南

## 📋 当前状态

✅ **本地 Git 仓库已初始化**
- 位置: `/root/.openclaw/workspace/projects/openclaw-learning-agent`
- 分支: `main`
- 提交: `0b061cc` - feat: Initial commit - Shuyuan OpenClaw Learning Agent

✅ **文件已提交**
- README.md
- docs/PRD.md
- docs/TECHNICAL_SOLUTION.md
- requirements.txt
- .gitignore

⚠️ **待完成**: 推送到 GitHub 远程仓库

---

## 🚀 方法一：使用 Personal Access Token（推荐）

### 步骤 1: 创建 GitHub Token

1. 访问 https://github.com/settings/tokens
2. 点击 "Generate new token (classic)"
3. 填写信息：
   - Note: `Shuyuan Project`
   - Expiration: `90 days` 或更长
   - Scopes: 勾选 `repo`（完整仓库权限）
4. 点击 "Generate token"
5. **复制 Token**（只显示一次，务必保存）

### 步骤 2: 配置 Git 凭证

```bash
# 方法 A: 使用 Token 直接推送
cd /root/.openclaw/workspace/projects/openclaw-learning-agent
git remote set-url origin https://<TOKEN>@github.com/DaimaRuge/Shuyuan.git
git push -u origin main

# 方法 B: 使用 Git Credential Helper
git config --global credential.helper store
git push -u origin main
# 输入 Username: DaimaRuge
# 输入 Password: <TOKEN>
```

---

## 🔐 方法二：使用 SSH 密钥

### 步骤 1: 生成 SSH 密钥

```bash
# 生成 SSH 密钥
ssh-keygen -t ed25519 -C "dulie@foxmail.com"
# 按 Enter 使用默认路径，设置密码（可选）

# 查看公钥
cat ~/.ssh/id_ed25519.pub
```

### 步骤 2: 添加到 GitHub

1. 访问 https://github.com/settings/ssh/new
2. Title: `VM-0-7-opencloudos`
3. Key: 粘贴公钥内容
4. 点击 "Add SSH key"

### 步骤 3: 测试连接

```bash
# 测试 SSH 连接
ssh -T git@github.com

# 如果成功，会看到：
# Hi DaimaRuge! You've successfully authenticated...
```

### 步骤 4: 推送代码

```bash
cd /root/.openclaw/workspace/projects/openclaw-learning-agent
git remote set-url origin git@github.com:DaimaRuge/Shuyuan.git
git push -u origin main
```

---

## 🌐 方法三：手动创建仓库

### 步骤 1: 在 GitHub 上创建仓库

1. 访问 https://github.com/new
2. 填写信息：
   - Repository name: `Shuyuan`
   - Description: `OpenClaw 智能学习管家 - 基于 Agent 的个性化学习系统`
   - Visibility: `Public`
   - ⚠️ **不要**勾选 "Initialize this repository with a README"（我们已经有了）
3. 点击 "Create repository"

### 步骤 2: 推送代码

```bash
cd /root/.openclaw/workspace/projects/openclaw-learning-agent

# 方法 A: 使用 Token
git remote set-url origin https://<TOKEN>@github.com/DaimaRuge/Shuyuan.git
git push -u origin main

# 方法 B: 使用 SSH
git remote set-url origin git@github.com:DaimaRuge/Shuyuan.git
git push -u origin main
```

---

## 📊 验证推送成功

推送成功后，访问以下链接验证：

- **仓库主页**: https://github.com/DaimaRuge/Shuyuan
- **README**: https://github.com/DaimaRuge/Shuyuan#readme
- **PRD 文档**: https://github.com/DaimaRuge/Shuyuan/blob/main/docs/PRD.md
- **技术方案**: https://github.com/DaimaRuge/Shuyuan/blob/main/docs/TECHNICAL_SOLUTION.md

---

## 🔧 快速命令（复制粘贴）

### 如果使用 Token

```bash
cd /root/.openclaw/workspace/projects/openclaw-learning-agent
# 替换 <YOUR_TOKEN> 为你的 GitHub Token
git remote set-url origin https://<YOUR_TOKEN>@github.com/DaimaRuge/Shuyuan.git
git push -u origin main
```

### 如果使用 SSH

```bash
cd /root/.openclaw/workspace/projects/openclaw-learning-agent
git remote set-url origin git@github.com:DaimaRuge/Shuyuan.git
git push -u origin main
```

---

## 📝 后续操作

推送成功后，建议执行：

```bash
# 添加 Topics（标签）
# 在 GitHub 仓库页面点击 "Add topics"
# 添加: openclaw, agent, education, ai, feishu

# 启用 GitHub Pages（可选）
# Settings → Pages → Source: main branch → Save

# 添加仓库描述和网址
# 在仓库主页点击 "Add description"
# Website: https://openclaw.ai
```

---

## ❓ 常见问题

### Q1: fatal: could not read Username
**解决**: 使用 Token 方式，或配置 SSH 密钥

### Q2: Host key verification failed
**解决**:
```bash
ssh-keyscan github.com >> ~/.ssh/known_hosts
```

### Q3: Permission denied (publickey)
**解决**: 检查 SSH 密钥是否添加到 GitHub

### Q4: remote: Repository not found
**解决**: 先在 GitHub 上手动创建仓库

---

## 📞 需要帮助？

如果遇到问题，请提供以下信息：
1. 使用的认证方式（Token / SSH）
2. 完整的错误信息
3. `git remote -v` 的输出

---

**创建时间**: 2026-03-09
**最后更新**: 2026-03-09
