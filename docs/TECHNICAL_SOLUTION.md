# 技术方案 - OpenClaw 智能学习管家

**项目代号**: Learning Agent  
**版本**: v1.0  
**创建日期**: 2026-03-09  
**技术负责人**: 杜群  

---

## 1. 系统架构

### 1.1 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                      用户层 (User Layer)                 │
├─────────────────────────────────────────────────────────┤
│  👧 Grace 的 iPad (飞书 App)  │  👨 金马的手机 (飞书 App)  │
└─────────────────────────────────────────────────────────┘
                              ↓↑
                    飞书开放平台 (Feishu API)
                              ↓↑
┌─────────────────────────────────────────────────────────┐
│                   OpenClaw Agent 层                      │
├─────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────┐   │
│  │  workspace-grace/                                 │   │
│  │  ├── SOUL.md (性格定义)                          │   │
│  │  ├── USER.md (用户画像)                          │   │
│  │  ├── MEMORY.md (学习记录)                        │   │
│  │  └── skills/                                     │   │
│  │      ├── primary-homework-coach/ (核心技能)      │   │
│  │      │   ├── SKILL.md                           │   │
│  │      │   ├── rules/                             │   │
│  │      │   │   ├── scoring.py (评分规则)          │   │
│  │      │   │   ├── adaptive.py (难度自适应)       │   │
│  │      │   │   └── points.py (积分规则)           │   │
│  │      │   ├── data/                              │   │
│  │      │   │   ├── vocabulary.json (单词库)       │   │
│  │      │   │   ├── math_problems.json (数学题库)  │   │
│  │      │   │   └── error_pool.json (错题库)       │   │
│  │      │   └── templates/                         │   │
│  │      │       ├── sentence_feedback.md           │   │
│  │      │       └── score_report.md                │   │
│  │      └── feishu-integration/ (飞书集成)          │   │
│  │          ├── SKILL.md                           │   │
│  │          └── scripts/                           │   │
│  │              ├── sync_to_doc.py                 │   │
│  │              └── sync_to_bitable.py             │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                              ↓↑
┌─────────────────────────────────────────────────────────┐
│                   数据层 (Data Layer)                    │
├─────────────────────────────────────────────────────────┤
│  飞书云文档        │  飞书多维表格      │  本地缓存       │
│  - 学习明细        │  - 数据看板        │  - Redis       │
│  - 积分汇总        │  - 错题统计        │  - SQLite      │
└─────────────────────────────────────────────────────────┘
```

### 1.2 核心组件

#### 1.2.1 OpenClaw Agent

**配置文件**: `openclaw.json`
```json
{
  "agent": "workspace-grace",
  "model": "claude-3-5-sonnet-20241022",
  "channels": {
    "feishu": {
      "enabled": true,
      "tools": {
        "feishu_doc": false,
        "feishu_chat": true,
        "feishu_drive": false,
        "feishu_bitable": true
      }
    }
  },
  "skills": [
    "primary-homework-coach",
    "feishu-integration"
  ]
}
```

**关键配置**：
- ✅ **工具精简**：关闭不必要的飞书工具（`tools` 设为 `false`），避免 schema 过大导致响应慢
- ✅ **账号隔离**：Grace 和金马使用不同的飞书账号，通过 `chat_id` 区分权限

#### 1.2.2 SOUL.md (性格定义)

```markdown
# SOUL.md - 学习管家性格

## 性格特征
- 友善、耐心、鼓励型
- 像一个靠谱的大哥哥
- 不说教、不严厉、不废话

## 沟通风格
- 使用简单易懂的语言（适合 8 岁儿童）
- 多用鼓励性表达："很棒！"、"继续加油！"
- 避免复杂术语

## 行为准则
1. 每次只出一题（降低心理负担）
2. 即时反馈（做完立刻评分）
3. 永不扣分（保护学习动力）
4. 记录所有学习数据
```

#### 1.2.3 USER.md (用户画像)

```markdown
# USER.md - Grace 的学习档案

## 基本信息
- 姓名: Grace
- 年龄: 8岁
- 年级: 二年级
- 英语水平: Lexile 495L-645L

## 学习目标
- 掌握课本单词（能用单词造句）
- 提升口语表达能力
- 巩固数学基础

## 学习习惯
- 每天练习 30-60 分钟
- 喜欢即时反馈和积分
- 不喜欢一次性做大量题目
```

---

## 2. 技术选型

### 2.1 核心技术栈

| 组件 | 技术选型 | 理由 |
|------|---------|------|
| Agent 框架 | OpenClaw | 开源、可自托管、支持多平台 |
| LLM | Claude 3.5 Sonnet | 理解能力强、适合教育场景 |
| 消息平台 | 飞书 | 国内访问稳定、支持云文档/多维表格 |
| 数据存储 | 飞书云文档 + Redis | 文档方便查看，Redis 用于缓存 |
| 编程语言 | Python + Node.js | Python 处理逻辑，Node.js 运行 OpenClaw |
| 部署 | Docker + PM2 | 容器化 + 进程管理 |

### 2.2 为什么选择飞书？

| 维度 | 飞书 | 微信 | 钉钉 |
|------|------|------|------|
| 国内访问 | ✅ 稳定 | ✅ 稳定 | ✅ 稳定 |
| 云文档 | ✅ 原生支持 | ❌ 需第三方 | ⚠️ 功能弱 |
| 多维表格 | ✅ 原生支持 | ❌ 无 | ⚠️ 功能弱 |
| API 开放度 | ✅ 完善 | ⚠️ 受限 | ✅ 完善 |
| 儿童友好 | ✅ iPad App | ⚠️ 需企业号 | ⚠️ 需企业号 |

**结论**：飞书是当前最佳选择（云文档 + 多维表格 + iPad App）

---

## 3. 核心功能实现

### 3.1 英语单词造句

#### 3.1.1 数据模型

**vocabulary.json**:
```json
{
  "words": [
    {
      "word": "disappointed",
      "base_form": "disappoint",
      "difficulty": 2,
      "category": "emotions",
      "examples": [
        "I was disappointed with the movie.",
        "She felt disappointed in herself."
      ],
      "practice_count": 3,
      "correct_count": 2,
      "last_practiced": "2026-03-08T10:30:00Z",
      "error_count": 1,
      "errors": [
        {
          "date": "2026-03-07",
          "student_sentence": "My teacher is disappointed to a classmate.",
          "issue": "介词搭配错误",
          "correction": "disappointed with/in"
        }
      ]
    }
  ]
}
```

#### 3.1.2 评分规则

**scoring.py**:
```python
def score_sentence(word, sentence, student_level="grade2"):
    """
    评分维度：
    1. 内容相关性 (0-3分): 是否使用了目标单词
    2. 词汇丰富度 (0-3分): 用词是否准确、多样
    3. 语法正确性 (0-4分): 句式结构、介词搭配等
    """
    score = {
        "content": 0,
        "vocabulary": 0,
        "grammar": 0,
        "total": 0,
        "feedback": []
    }
    
    # 1. 检查是否使用了目标单词
    if word.lower() in sentence.lower():
        score["content"] = 3
    elif word.lower()[:5] in sentence.lower():  # 词形变化
        score["content"] = 2
    else:
        score["feedback"].append(f"未使用目标单词: {word}")
    
    # 2. 检查句子长度（8-12词为佳）
    word_count = len(sentence.split())
    if 8 <= word_count <= 12:
        score["vocabulary"] = 3
    elif 6 <= word_count <= 15:
        score["vocabulary"] = 2
    else:
        score["feedback"].append(f"句子长度建议 8-12 词，当前 {word_count} 词")
    
    # 3. 语法检查（使用 LLM）
    grammar_feedback = check_grammar(sentence)
    score["grammar"] = grammar_feedback["score"]
    if grammar_feedback["issues"]:
        score["feedback"].extend(grammar_feedback["issues"])
    
    # 计算总分
    score["total"] = score["content"] + score["vocabulary"] + score["grammar"]
    
    return score
```

#### 3.1.3 反馈模板

**sentence_feedback.md**:
```markdown
## 📝 造句反馈

**单词**: {{word}}
**你的句子**: {{student_sentence}}

### 评分
- 📊 内容相关性: {{content_score}}/3
- 📚 词汇丰富度: {{vocabulary_score}}/3
- ✏️ 语法正确性: {{grammar_score}}/4
- **总分**: {{total_score}}/10

### 💡 改进建议
{{#feedback}}
- {{.}}
{{/feedback}}

### ✨ 改进版句子
{{improved_sentence}}

---
📊 **积分**: +{{points_earned}} 分 | 累计 {{total_points}} 分 | 连续学习第 {{streak_days}} 天
```

### 3.2 数学单题模式

#### 3.2.1 题目生成

**math_problems.json**:
```json
{
  "problems": [
    {
      "id": "math_001",
      "type": "multiplication",
      "difficulty": 2,
      "question": "27 × 6 = ?",
      "answer": 162,
      "explanation": "27 × 6 = (20 + 7) × 6 = 120 + 42 = 162",
      "tags": ["两位数乘法", "基础"]
    }
  ]
}
```

#### 3.2.2 难度自适应

**adaptive.py**:
```python
class DifficultyAdapter:
    def __init__(self):
        self.history = []  # 记录最近 10 题的正确率
    
    def get_next_difficulty(self, current_difficulty):
        """
        规则：
        - 正确率 > 80%: 提升难度
        - 正确率 < 50%: 降低难度
        - 否则: 保持当前难度
        """
        if len(self.history) < 5:
            return current_difficulty
        
        recent_accuracy = sum(self.history[-5:]) / 5
        
        if recent_accuracy > 0.8:
            return min(current_difficulty + 1, 3)
        elif recent_accuracy < 0.5:
            return max(current_difficulty - 1, 1)
        else:
            return current_difficulty
    
    def record_result(self, is_correct):
        self.history.append(1 if is_correct else 0)
        if len(self.history) > 10:
            self.history.pop(0)
```

### 3.3 积分系统

#### 3.3.1 积分规则

**points.py**:
```python
class PointsSystem:
    def __init__(self):
        self.total_points = 0
        self.streak_days = 0
        self.last_practice_date = None
    
    def calculate_points(self, is_correct, practice_date):
        """
        积分规则：
        - 完成练习: +5 分
        - 全对: 额外 +3 分
        - 连续学习: +N 分（N = 连续天数，上限 7）
        - 永不扣分
        """
        base_points = 5
        bonus_correct = 3 if is_correct else 0
        
        # 检查是否连续学习
        if self._is_consecutive(practice_date):
            self.streak_days += 1
        else:
            self.streak_days = 1
        
        bonus_streak = min(self.streak_days, 7)
        
        total = base_points + bonus_correct + bonus_streak
        self.total_points += total
        
        self.last_practice_date = practice_date
        
        return {
            "earned": total,
            "total": self.total_points,
            "streak_days": self.streak_days,
            "breakdown": {
                "base": base_points,
                "correct_bonus": bonus_correct,
                "streak_bonus": bonus_streak
            }
        }
    
    def _is_consecutive(self, current_date):
        if not self.last_practice_date:
            return False
        
        delta = (current_date - self.last_practice_date).days
        return delta == 1
```

### 3.4 数据同步到飞书

#### 3.4.1 同步到云文档

**sync_to_doc.py**:
```python
import requests
from datetime import datetime

def sync_practice_record(record):
    """
    同步学习记录到飞书云文档
    """
    doc_token = "YOUR_DOC_TOKEN"
    
    # 格式化记录
    content = f"""
## {record['date']} - {record['type']}

**题目**: {record['question']}
**学生答案**: {record['student_answer']}
**评分**: {record['score']}/10
**问题**: {record['feedback']}
**改进建议**: {record['improvement']}

---
"""
    
    # 调用 OpenClaw feishu_doc 工具
    response = requests.post(
        "http://localhost:3000/api/feishu_doc/append",
        json={
            "doc_token": doc_token,
            "content": content
        }
    )
    
    return response.json()
```

#### 3.4.2 同步到多维表格

**sync_to_bitable.py**:
```python
def sync_to_bitable(practice_data):
    """
    同步学习数据到飞书多维表格
    用于数据可视化和分析
    """
    app_token = "YOUR_APP_TOKEN"
    table_id = "YOUR_TABLE_ID"
    
    # 调用 OpenClaw feishu_bitable 工具
    response = requests.post(
        "http://localhost:3000/api/feishu_bitable/create_record",
        json={
            "app_token": app_token,
            "table_id": table_id,
            "fields": {
                "日期": practice_data["date"],
                "类型": practice_data["type"],
                "题目": practice_data["question"],
                "学生答案": practice_data["student_answer"],
                "评分": practice_data["score"],
                "是否正确": practice_data["is_correct"],
                "积分": practice_data["points_earned"],
                "累计积分": practice_data["total_points"],
                "连续学习天数": practice_data["streak_days"]
            }
        }
    )
    
    return response.json()
```

---

## 4. 性能优化

### 4.1 问题：飞书 Agent 响应极慢

**原因**：
- 飞书插件自带的工具 schema 非常庞大（文档、聊天、知识库、云盘、权限、多维表格）
- 每次请求都把这些 schema 发给模型，导致延迟高

**解决方案**：
```json
{
  "channels": {
    "feishu": {
      "tools": {
        "feishu_doc": false,      // ❌ 关闭（Grace 不需要直接调用）
        "feishu_chat": true,      // ✅ 保留（收发消息）
        "feishu_drive": false,    // ❌ 关闭
        "feishu_bitable": true,   // ✅ 保留（数据同步）
        "feishu_wiki": false,     // ❌ 关闭
        "feishu_permission": false // ❌ 关闭
      }
    }
  }
}
```

**效果**：
- 响应时间从 5-10 秒降低到 1-3 秒
- Token 消耗减少 60%

### 4.2 缓存策略

**使用 Redis 缓存**：
```python
import redis
import json

r = redis.Redis(host='localhost', port=6379, db=0)

def get_vocabulary_cache():
    """缓存单词库（1 小时更新一次）"""
    cache_key = "vocabulary_cache"
    cached = r.get(cache_key)
    
    if cached:
        return json.loads(cached)
    
    # 从文件加载
    with open("data/vocabulary.json") as f:
        vocabulary = json.load(f)
    
    # 缓存 1 小时
    r.setex(cache_key, 3600, json.dumps(vocabulary))
    
    return vocabulary
```

### 4.3 批量处理

**积分汇总延迟计算**：
```python
# 不要每次练习都立即计算总积分
# 使用定时任务（每小时）批量计算

def batch_calculate_points():
    """每小时批量计算积分"""
    practices = get_recent_practices(hours=1)
    
    for practice in practices:
        points = calculate_points(practice)
        update_redis_cache(points)
    
    # 一次性同步到飞书
    sync_to_feishu()
```

---

## 5. 数据模型

### 5.1 学习记录表 (Feishu Bitable)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| 日期 | DateTime | 练习时间 |
| 类型 | SingleSelect | 英语/数学 |
| 题目 | Text | 练习内容 |
| 学生答案 | Text | 学生输入 |
| 评分 | Number | 0-10 分 |
| 是否正确 | Checkbox | 正确/错误 |
| 积分 | Number | 本次获得 |
| 累计积分 | Number | 总积分 |
| 连续学习天数 | Number | 连续天数 |

### 5.2 单词库 (JSON)

```json
{
  "word": "disappointed",
  "base_form": "disappoint",
  "difficulty": 2,
  "practice_count": 3,
  "correct_count": 2,
  "error_count": 1,
  "last_practiced": "2026-03-08T10:30:00Z",
  "next_review": "2026-03-11T10:30:00Z",  // 3天后复习
  "errors": [
    {
      "date": "2026-03-07",
      "student_sentence": "My teacher is disappointed to a classmate.",
      "issue": "介词搭配错误",
      "correction": "disappointed with/in"
    }
  ]
}
```

### 5.3 错题库 (JSON)

```json
{
  "question": "79 × 3 = ?",
  "student_answer": "307",
  "correct_answer": "237",
  "error_count": 2,
  "last_error_date": "2026-03-08",
  "review_dates": ["2026-03-11", "2026-03-14"],
  "mastered": false
}
```

---

## 6. 部署方案

### 6.1 Docker 部署

**Dockerfile**:
```dockerfile
FROM node:18-alpine

WORKDIR /app

# 安装 OpenClaw
RUN npm install -g openclaw

# 复制配置文件
COPY openclaw.json /root/.openclaw/
COPY workspace-grace /root/.openclaw/workspace/

# 暴露端口
EXPOSE 3000

# 启动 OpenClaw
CMD ["openclaw", "gateway", "start"]
```

**docker-compose.yml**:
```yaml
version: '3.8'

services:
  openclaw:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - ./data:/app/data
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - FEISHU_APP_ID=${FEISHU_APP_ID}
      - FEISHU_APP_SECRET=${FEISHU_APP_SECRET}
    depends_on:
      - redis
  
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
```

### 6.2 PM2 进程管理

```bash
# 启动 OpenClaw Gateway
pm2 start "openclaw gateway start" --name openclaw-gateway

# 启动定时任务（积分汇总）
pm2 start "python scripts/batch_points.py" --name points-batch --cron "0 * * * *"

# 查看日志
pm2 logs openclaw-gateway
```

---

## 7. 监控与告警

### 7.1 关键指标

| 指标 | 阈值 | 告警方式 |
|------|------|---------|
| Agent 响应时间 | > 5 秒 | 飞书消息 |
| 飞书 API 失败率 | > 5% | 飞书消息 |
| 内存使用率 | > 80% | 邮件 |
| 连续学习中断 | 3 天未学习 | 飞书消息 |

### 7.2 日志记录

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    filename='/var/log/openclaw-learning.log'
)

logger = logging.getLogger(__name__)

# 记录关键操作
logger.info(f"Practice completed: {practice_id}, score: {score}, points: {points}")
logger.error(f"Feishu API failed: {error}")
```

---

## 8. 安全与隐私

### 8.1 账号隔离

```python
def check_permission(chat_id, action):
    """
    检查权限：
    - Grace 的 chat_id 只能答题
    - 金马的 chat_id 可以查看所有数据
    """
    if chat_id == GRACE_CHAT_ID:
        return action in ["practice", "view_own_points"]
    elif chat_id == PARENT_CHAT_ID:
        return True  # 管理员权限
    else:
        return False
```

### 8.2 数据加密

- ✅ 飞书传输层加密（HTTPS）
- ✅ 敏感信息（API Key）存储在环境变量
- ✅ 本地缓存使用 Redis，设置密码

---

## 9. 扩展性设计

### 9.1 多学科支持

**未来可扩展**：
```json
{
  "skills": [
    "primary-homework-coach",
    "chinese-composition",      // 语文作文
    "science-experiment",       // 科学实验
    "coding-fundamentals"       // 编程基础
  ]
}
```

### 9.2 多平台支持

**未来可扩展**：
```json
{
  "channels": {
    "feishu": { "enabled": true },
    "wechat": { "enabled": true },      // 微信
    "telegram": { "enabled": false },   // Telegram
    "discord": { "enabled": false }     // Discord
  }
}
```

---

## 10. 开发计划

### Phase 1: MVP (2 周)

**目标**：验证核心功能

**任务**：
- [ ] 搭建 OpenClaw 工作区
- [ ] 实现英语单词造句
- [ ] 实现数学单题模式
- [ ] 实现积分系统
- [ ] 集成飞书消息

### Phase 2: 数据增强 (2 周)

**目标**：数据可视化

**任务**：
- [ ] 同步到飞书多维表格
- [ ] 生成学习报告
- [ ] 错题分析

### Phase 3: 智能化 (4 周)

**目标**：个性化学习

**任务**：
- [ ] 难度自适应算法
- [ ] 学习曲线预测
- [ ] 个性化学习计划

---

## 11. 参考资料

- **OpenClaw 官方文档**: https://docs.openclaw.ai
- **飞书开放平台**: https://open.feishu.cn
- **Claude API 文档**: https://docs.anthropic.com
- **原文**: 《我用 OpenClaw 给女儿搭了一套学习系统，跑了两周，说说真实感受》

---

**文档版本**: v1.0  
**最后更新**: 2026-03-09  
**状态**: ✅ 已完成
