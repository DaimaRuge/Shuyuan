# Shuyuan - OpenClaw 智能学习管家

**基于 OpenClaw Agent 框架的个性化学习系统**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/Powered%20by-OpenClaw-green.svg)](https://openclaw.ai)

---

## 📖 项目简介

Shuyuan（书苑）是一个基于 OpenClaw Agent 框架的智能学习管家系统，专为 8-12 岁小学生设计。它不是传统的"刷题工具"，而是一个**主动式学习管家**，能够：

- ✅ **自动化复习节奏管理** - 在对的时间练对的内容
- ✅ **个性化题目推送** - 根据掌握情况智能推荐
- ✅ **即时反馈与纠错** - 做完立刻评分，马上改进
- ✅ **学习数据可视化** - 家长随时查看进度
- ✅ **积分激励系统** - 让努力"被看见"

> **核心理念**: 高效学习不是刷更多题，而是在对的时间练对的内容。

---

## 🎯 核心功能

### 1. 英语单词造句
- 每次推送一个单词，要求造 8-12 词的完整句子
- 三维评分：内容相关性、词汇丰富度、语法正确性
- 即时指出问题，给出改进版句子
- 错误自动归档，3 天后重新推送

**示例**:
```
Agent: 请用 "disappointed" 造句
Student: My teacher is disappointed to a classmate.
Agent: 
  评分: 8/10
  问题: 介词搭配错误，应该是 disappointed with/in
  改进版: My teacher is disappointed with a classmate.
  积分: +5 分 | 累计 156 分 | 连续学习第 3 天
```

### 2. 数学单题模式
- 每次只出一题，降低心理负担
- 难度自适应（正确率 > 80% 提升难度）
- 错题自动进入复习池

### 3. IELTS 口语问答（儿童版）
- 主问题 + 追问模式
- 鼓励完整句子回答

### 4. 积分激励系统
- 完成练习 +5 分
- 全对额外 +3 分
- 连续学习 +N 分（上限 +7）
- **永不扣分**（保护学习动力）

### 5. 数据沉淀
- 学习记录自动同步到飞书云文档
- 数据看板（飞书多维表格）
- 错题统计分析
- 周报/月报自动生成

---

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────┐
│                      用户层 (User Layer)                 │
│  👧 Grace 的 iPad (飞书 App)  │  👨 家长的手机 (飞书 App)  │
└─────────────────────────────────────────────────────────┘
                              ↓↑
                    飞书开放平台 (Feishu API)
                              ↓↑
┌─────────────────────────────────────────────────────────┐
│                   OpenClaw Agent 层                      │
│  workspace-grace/                                        │
│  ├── SOUL.md (性格定义)                                 │
│  ├── USER.md (用户画像)                                 │
│  ├── MEMORY.md (学习记录)                               │
│  └── skills/                                            │
│      ├── primary-homework-coach/ (核心技能)             │
│      └── feishu-integration/ (飞书集成)                 │
└─────────────────────────────────────────────────────────┘
                              ↓↑
┌─────────────────────────────────────────────────────────┐
│                   数据层 (Data Layer)                    │
│  飞书云文档  │  飞书多维表格  │  Redis 缓存              │
└─────────────────────────────────────────────────────────┘
```

---

## 🚀 快速开始

### 前置要求

- Node.js 18+
- Python 3.9+
- OpenClaw CLI (`npm install -g openclaw`)
- 飞书开发者账号
- Redis (可选，用于缓存)

### 安装步骤

1. **克隆仓库**
```bash
git clone https://github.com/DaimaRuge/Shuyuan.git
cd Shuyuan
```

2. **安装依赖**
```bash
npm install
pip install -r requirements.txt
```

3. **配置飞书凭证**
```bash
export FEISHU_APP_ID="your_app_id"
export FEISHU_APP_SECRET="your_app_secret"
```

4. **初始化 OpenClaw 工作区**
```bash
openclaw init workspace-grace
cd workspace-grace
```

5. **启动服务**
```bash
openclaw gateway start
```

---

## 📚 文档

- [产品需求文档 (PRD)](./docs/PRD.md) - 产品功能、用户画像、版本规划
- [技术方案](./docs/TECHNICAL_SOLUTION.md) - 系统架构、核心算法、部署方案
- [部署指南](./docs/DEPLOYMENT.md) - Docker 部署、PM2 进程管理
- [API 文档](./docs/API.md) - 接口说明（开发中）

---

## 🎯 版本规划

### v1.0 - MVP (当前)
- [x] 英语单词造句
- [x] 数学单题模式
- [x] 积分系统
- [x] 飞书消息集成
- [ ] 飞书文档同步

### v1.1 - 数据增强
- [ ] 学习数据看板
- [ ] 错题分析报告
- [ ] 每日学习邮件推送

### v1.2 - 智能化
- [ ] 难度自适应算法
- [ ] 学习曲线预测
- [ ] 个性化学习计划

### v2.0 - 平台化
- [ ] 多孩子支持（家庭版）
- [ ] 班级版（教师管理）
- [ ] 题库市场（共享题库）

---

## 💡 核心设计理念

### 1. 单题模式
> 每次只出一题，降低心理负担，激发"再来一个"的主动性

### 2. 积分系统
> 积分的核心不是物质激励，是让努力"被看见"

### 3. 永不扣分
> 惩罚机制对小孩的学习动力是毁灭性的

### 4. 数据透明
> 以前辅导孩子最让人焦虑的就是"不确定"——现在这些数据都在表格里，打开就能看

---

## 🔧 技术栈

- **Agent 框架**: OpenClaw
- **LLM**: Claude 3.5 Sonnet / GLM-5
- **消息平台**: 飞书
- **数据存储**: 飞书云文档 + Redis
- **编程语言**: Python + Node.js
- **部署**: Docker + PM2

---

## 📊 性能优化

### 飞书工具 Schema 精简
```json
{
  "channels": {
    "feishu": {
      "tools": {
        "feishu_doc": false,      // ❌ 关闭
        "feishu_chat": true,      // ✅ 保留
        "feishu_bitable": true,   // ✅ 保留
        "feishu_drive": false     // ❌ 关闭
      }
    }
  }
}
```

**效果**: 响应时间从 5-10 秒降低到 1-3 秒，Token 消耗减少 60%

---

## 🤝 贡献指南

欢迎贡献代码、题库、或提出建议！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

- **灵感来源**: [金马的实战分享](https://mp.weixin.qq.com/s/4YpV7jQT...)
- **技术支持**: [OpenClaw](https://openclaw.ai) 团队
- **平台支持**: 飞书开放平台

---

## 📮 联系方式

- **项目维护者**: 杜群
- **Email**: dulie@foxmail.com
- **GitHub**: [@DaimaRuge](https://github.com/DaimaRuge)

---

**Star ⭐ 本项目，让更多孩子享受智能学习！**
