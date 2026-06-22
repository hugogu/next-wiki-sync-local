---
title: "n8n：自动化工作流与 AI 集成"
path: "ai/tools/n8n"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:44.545Z"
---
# n8n：自动化工作流与 AI 集成

n8n（发音为"en-eight-en"）是一个开源的工作流自动化平台，采用 Fair-code 许可模式，允许开发者通过可视化节点编辑器构建复杂的自动化流程。自 2019 年由 Jan Oberhauser 创建以来，n8n 已发展成为连接 AI 模型、SaaS 工具、数据库和 API 的核心编排层，被超过 10 万开发者和企业用于自动化数据处理、AI 工作流和业务运营。

## 概述

### 什么是 n8n

n8n 是一个**节点式工作流自动化平台**，其核心设计理念是"自动化不应该妥协于开发者的自由"。与传统自动化工具（如 Zapier、Make）不同，n8n 提供：

- **开源核心**：完整源码可自托管，数据不出企业网络
- **400+ 集成节点**：覆盖 AI、CRM、数据库、消息通知、云服务等
- **可视化编辑器**：拖拽式构建复杂工作流，支持条件分支、循环、错误处理
- **原生 AI 支持**：内置 LLM、Embedding、向量数据库、RAG 等 AI 节点
- **可编程扩展**：用 JavaScript/Python 编写自定义节点或函数

### 技术架构

n8n 采用前后端分离的 Node.js 架构：

```
┌─────────────────────────────────────────────────┐
│                 用户界面层                        │
│  ┌──────────────┐  ┌───────────────────────────┐│
│  │  Web Editor   │  │   REST API / CLI          ││
│  │  (Vue.js)     │  │   (外部触发/管理)          ││
│  └──────────────┘  └───────────────────────────┘│
├─────────────────────────────────────────────────┤
│                 工作流引擎层                       │
│  ┌─────────────────────────────────────────────┐│
│  │   Node Runner (BullMQ + Redis)               ││
│  │   • 工作流解析与执行                          ││
│  │   • 节点依赖图构建                            ││
│  │   • 错误重试与超时控制                        ││
│  │   • 并发与队列管理                            ││
│  └─────────────────────────────────────────────┘│
├─────────────────────────────────────────────────┤
│                 集成节点层                        │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐│
│  │ HTTP节点  │ │  AI节点   │ │  SaaS集成节点     ││
│  │ (REST/    │ │(LLM/     │ │(Slack/Notion/    ││
│  │ GraphQL) │ │Embedding)│ │  GitHub等)        ││
│  └──────────┘ └──────────┘ └──────────────────┘│
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐│
│  │ 数据库节点 │ │ 文件节点  │ │  消息队列节点     ││
│  │(MySQL/    │ │(CSV/JSON/│ │(RabbitMQ/       ││
│  │PostgreSQL)│ │  PDF等)  │ │  Kafka等)        ││
│  └──────────┘ └──────────┘ └──────────────────┘│
├─────────────────────────────────────────────────┤
│                 数据持久化层                       │
│  ┌─────────────────────────────────────────────┐│
│  │  PostgreSQL (主数据库 + 工作流存储)           ││
│  │  Redis (队列、缓存、Pub/Sub)                  ││
│  └─────────────────────────────────────────────┘│
└─────────────────────────────────────────────────┘
```

**核心组件：**

| 组件 | 作用 | 技术选型 |
|------|------|---------|
| Web Editor | 可视化工作流设计器 | Vue.js + CodeMirror |
| Workflow Engine | 工作流解析、执行、调度 | Node.js + BullMQ |
| Node Runner | 节点执行器，隔离执行上下文 | 子进程/Worker Threads |
| Database | 工作流/凭证/执行记录存储 | PostgreSQL |
| Queue | 异步任务队列 | BullMQ + Redis |
| API Layer | REST API + Webhook 触发器 | Express.js |

## 核心功能

### 1. 可视化工作流编辑器

n8n 的核心是**节点-边图编辑器**，用户通过拖拽节点和连接线构建自动化流程：

**编辑器核心功能：**
- **拖拽建流**：从左侧节点面板拖入节点，连线构建执行顺序
- **即时预览**：每个节点可单独执行，查看输入/输出数据
- **模式切换**：支持 Editor（编辑）模式和 Preview（预览）模式
- **节点搜索**：按关键字快速筛选 400+ 节点类型
- **键盘快捷键**：`Ctrl+Enter` 执行工作流，`Tab` 切换配置选项卡

**节点类型：**

| 节点类型 | 示例 | 说明 |
|---------|------|------|
| 触发器 (Trigger) | Webhook, Cron, RSS, Email | 启动工作流的事件源 |
| 操作 (Action) | HTTP Request, Send Email | 执行具体操作 |
| 逻辑 (Logic) | IF, Switch, Loop, Merge | 条件分支和循环控制 |
| AI 节点 | OpenAI, Claude, Ollama | LLM 推理和工具调用 |
| 变换 (Transform) | Code, Set, Item Lists | 数据格式转换和处理 |
| 流程控制 | Wait, Error Trigger, NoOp | 执行流程控制 |

### 2. 400+ 集成节点

n8n 拥有超过 400 个预构建集成节点，覆盖主流 SaaS 和基础设施：

**AI/LLM 集成：**

| 服务 | 节点能力 | 使用场景 |
|------|---------|---------|
| OpenAI | Chat, Embedding, Image Generation | GPT 对话、文本嵌入、图像生成 |
| Anthropic Claude | Chat, Messages | Claude 对话与推理 |
| Ollama | Chat, Embedding | 本地 LLM 推理 |
| LangChain | Agent, Chain, Tool | 构建 LangChain 工作流 |
| Pinecone | Vector Upsert, Query | 向量数据库检索 |
| Qdrant | Vector Operations | 向量存储与搜索 |
| Hugging Face | Inference | 开源模型推理 |

**企业工具集成：**

- **通信**：Slack, Discord, Telegram, Email (SMTP/IMAP), Microsoft Teams
- **项目管理**：Jira, Asana, Trello, Notion, Linear, Monday.com
- **代码仓库**：GitHub, GitLab, Bitbucket
- **数据库**：PostgreSQL, MySQL, MongoDB, Redis, MariaDB, SQLite
- **云服务**：AWS S3/Lambda/SQS/SNS, Google Cloud, Azure, DigitalOcean
- **CRM**：Salesforce, HubSpot, Zendesk, Freshdesk
- **存储**：Google Drive, Dropbox, OneDrive, S3-compatible
- **支付**：Stripe, PayPal

### 3. AI 工作流编排

n8n 在 AI 工作流领域有独特优势，其内置的 AI 节点可以构建从数据采集到 LLM 推理再到结果存储的完整管道。

**AI Agent 工作流示例：**

```
用户输入 → [AI Agent 节点] ─→ [工具调用]
                 │                 │
                 │           ┌─────┴─────┐
                 │           ↓           ↓
                 │      [搜索工具]   [计算工具]
                 │           │           │
                 └─────┬─────┴──────────┘
                       ↓
                  [LLM 推理]
                       ↓
                  [消息通知 → Slack]
```

**支持的 AI 节点：**

| 节点 | 功能 |
|------|------|
| AI Agent | 可配置的 AI 智能体，支持工具调用 |
| LLM (Chat) | 大语言模型对话节点 |
| Embedding | 文本嵌入生成 |
| Vector Store | 向量数据库查询与存储 |
| Text Classifier | 文本分类 |
| Extractor | 结构化数据提取 |
| Summarizer | 文本摘要 |
| Code Interpreter | 代码解释器（Python/JavaScript） |

### 4. 凭证管理系统

n8n 提供企业级凭证管理：

- **加密存储**：凭证在数据库中 AES256 加密存储
- **作用域控制**：凭证可限定到特定工作流或项目
- **OAuth2 支持**：支持 OAuth2 授权流程获取令牌
- **凭证共享**：工作空间内可共享凭证

**支持的凭证类型：**
- API Key / Bearer Token
- OAuth2 (Authorization Code / Client Credentials)
- Basic Auth (Username/Password)
- SSH Key
- Certificate (PEM/P12)

### 5. 触发与调度机制

n8n 支持多种工作流触发方式：

| 触发类型 | 说明 | 典型延迟 |
|---------|------|---------|
| Webhook | HTTP 请求触发 | 实时 (< 1s) |
| Cron/Schedule | 定时执行（cron 表达式） | 按配置 |
| Polling | 轮询检查新数据 | 1-60 分钟 |
| Email | IMAP 邮箱监听 | 1-5 分钟 |
| RSS | RSS feed 更新检测 | 5-30 分钟 |
| Form Trigger | Web 表单提交 | 实时 |
| Manual | 手动触发 | 即时 |

### 6. 错误处理与重试机制

n8n 提供生产级错误处理：

```
工作流执行 ─→ 节点失败？
       │
       ├── 是 ─→ 重试策略？
       │         ├── 自动重试 (1-10 次，指数退避)
       │         ├── 错误分支 (Error Workflow)
       │         └── 跳过 (Continue on Fail)
       │
       └── 否 ─→ 继续执行下一节点
```

**错误处理配置：**
- **自动重试**：最大重试次数、重试间隔、指数退避因子
- **错误工作流**：失败时调用专门的错误处理工作流
- **继续执行**：节点失败时标记错误但继续后续节点
- **超时控制**：每个节点可单独设置超时时间

### 7. 版本控制与协作

- **工作流版本**：自动保存工作流修改历史（最近 50 个版本）
- **导出/导入**：JSON 格式导出完整工作流（含凭证占位符）
- **标签管理**：按标签对工作流进行分类
- **执行历史**：查看每次执行的完整日志，支持重放

## 部署方式

### 自托管部署

**方式一：Docker Compose（推荐）**

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=n8n.example.com
      - N8N_PROTOCOL=https
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=change_me
      - N8N_ENCRYPTION_KEY=your-32-char-encryption-key
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15
    environment:
      - POSTGRES_USER=n8n
      - POSTGRES_PASSWORD=change_me
      - POSTGRES_DB=n8n
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  n8n_data:
  postgres_data:
  redis_data:
```

**方式二：Kubernetes Helm Chart**

```bash
helm repo add n8n https://n8n-io.github.io/helm-charts
helm install n8n n8n/n8n \
  --set persistence.enabled=true \
  --set postgresql.enabled=true \
  --set redis.enabled=true
```

**方式三：Node.js 直接部署**

```bash
# 全局安装
npm install n8n -g
# 启动
n8n start
```

### 部署配置对比

| 部署方式 | 维护难度 | 扩展性 | 适用场景 |
|---------|---------|--------|---------|
| Docker Compose | 低 | 中 | 团队/中小型企业 |
| Kubernetes | 高 | 高 | 大规模生产环境 |
| npm 直接部署 | 低 | 低 | 开发测试 |
| n8n.cloud (托管) | 最低 | 中 | 快速上手/小团队 |

### 生产环境配置建议

1. **数据库**：务必使用 PostgreSQL，避免默认 SQLite（并发限制）
2. **Redis**：用于队列管理，必须配置密码认证
3. **加密密钥**：设置 `N8N_ENCRYPTION_KEY`，丢失后无法解密凭证
4. **反向代理**：使用 Nginx/Caddy 处理 HTTPS 和域名
5. **资源限制**：Docker 中限制内存和 CPU，避免资源耗尽
6. **备份**：定期备份 PostgreSQL 数据库 + n8n 数据目录
7. **日志**：配置日志轮转，避免磁盘占满

## AI 集成详解

### LLM 节点使用

n8n 的 LLM 节点支持多供应商切换，配置相同的聊天接口：

**OpenAI 节点配置示例：**

| 参数 | 说明 | 示例值 |
|------|------|-------|
| Model | 选择模型 | gpt-4o-mini |
| Temperature | 生成随机性(0-2) | 0.7 |
| Max Tokens | 最大输出长度 | 2048 |
| Top P | 核采样参数 | 1.0 |
| System Message | 系统提示词 | 你是专业的客服助手 |
| Max Retries | 失败重试次数 | 3 |

**多供应商对比：**

| 供应商 | 节点名称 | 特色 | 适合场景 |
|--------|---------|------|---------|
| OpenAI | OpenAI Chat | 生态最完善，函数调用强 | 通用对话 |
| Anthropic | Claude Chat | 长上下文，安全对齐 | 文档分析 |
| Ollama | Ollama Chat | 本地部署，隐私安全 | 数据敏感场景 |
| Azure OpenAI | Azure OpenAI | 企业合规，AAD 认证 | 企业客户 |
| Groq | Groq Chat | 推理速度极快 | 实时应用 |

### RAG 工作流构建

n8n 可以构建完整的 RAG（检索增强生成）管道：

**索引阶段工作流：**
```
[文档输入] → [文本分割器] → [Embedding] → [向量数据库写入]
                                                    │
                                               [元数据存储]
```

**查询阶段工作流：**
```
[用户查询] → [Embedding] → [向量检索] → [上下文组装] → [LLM生成] → [结果输出]
                                                                    │
                                                               [格式化/通知]
```

**RAG 工作流核心节点配置：**

| 阶段 | 节点 | 配置参数 | 说明 |
|------|------|---------|------|
| 文档输入 | Read Binary Files | 支持 PDF/CSV/HTML/Text | 多种格式文件输入 |
| 文本分割 | Text Splitter | chunk_size=500, overlap=50 | 控制分块粒度 |
| 嵌入生成 | OpenAI Embedding | model=text-embedding-3-small | 768维向量 |
| 向量存储 | Pinecone/Qdrant | index_name, namespace | 向量数据库配置 |
| 上下文组装 | Code Node | 拼接检索结果 | 自定义 Prompt 模板 |
| LLM 生成 | OpenAI Chat | temperature=0.3 | 减少幻觉 |
| 结果输出 | Slack/HTTP Request | 格式化消息 | 最终交付 |

### AI Agent 配置

n8n 的 AI Agent 节点支持 OpenAI 和 Anthropic 的函数调用能力：

**Agent 配置参数：**

```json
{
  "node": "AI Agent",
  "parameters": {
    "agent": "conversationalAgent",
    "options": {
      "systemMessage": "你是数据分析助手，可以查询数据库和搜索网络。",
      "maxIterations": 10,
      "returnIntermediateSteps": true
    },
    "connectedTools": [
      {"node": "PostgreSQL"},
      {"node": "HTTP Request - Search API"},
      {"node": "Code - Data Analysis"}
    ]
  }
}
```

**Agent 工作流执行过程示例：**

| 步骤 | 操作 | 输入 | 输出 |
|------|------|------|------|
| 1 | 用户输入 | "上个月销售数据如何？" | 用户查询 |
| 2 | LLM 思考 | 决定使用 PostgreSQL 查询 | SQL 查询语句 |
| 3 | 工具调用 | 执行 SQL | 原始销售数据 |
| 4 | LLM 分析 | 分析数据趋势 | 分析结果文本 |
| 5 | 最终输出 | 格式化回复 | "上个月销售额增长15%..." |

### 自定义 Python/JavaScript 节点

n8n 的 Code 节点允许嵌入任意 Python 或 JavaScript 代码：

**JavaScript Code 节点示例：**
```javascript
// 输入数据清洗与转换
const items = $input.all();

const result = items.map(item => ({
  json: {
    cleaned_name: item.json.name.trim(),
    formatted_date: new Date(item.json.date).toISOString().split('T')[0],
    amount: parseFloat(item.json.amount),
    category: item.json.amount > 1000 ? 'high' : 'normal',
    tags: item.json.tags?.split(',').map(t => t.trim()) || []
  }
}));

return result;
```

**Python Code 节点示例：**
```python
import pandas as pd
import json

# 读取输入数据
items = [item['json'] for item in input_data]

# 转换为 DataFrame 进行数据分析
df = pd.DataFrame(items)

# 计算统计指标
result = {
    'total_revenue': float(df['amount'].sum()),
    'average_order': float(df['amount'].mean()),
    'top_customers': df.nlargest(5, 'amount')['name'].tolist(),
    'category_breakdown': df.groupby('product_type')['amount'].sum().to_dict()
}

# 返回结果
output = [{"json": result}]
```

## 使用场景与示例

### 场景 1：AI 客服系统

**目标：** 将 Slack 消息接入 AI 客服，自动处理常见问题

**工作流结构：**
```
[Slack Webhook] → [IF: 是否常见问题？]
       │                │
       │           ┌────┴────┐
       │           ↓         ↓
       │       [是: AI 回复]  [否: 转人工]
       │           │
       │     [RAG 检索知识库]
       │           │
       │     [LLM 生成回复]
       │           │
       └─────[Slack 发送消息]
```

**效果数据：**
- 自动处理率：约 70% 的常见问题由 AI 自动回复
- 响应时间：从 30 分钟（人工）降低到 2 秒（AI）
- 客户满意度：维持在 92% 以上

### 场景 2：自动化数据分析报告

**目标：** 每周从数据库提取数据，生成分析报告发送邮件

**工作流结构：**
```
[Cron: 每周一 9:00] → [SQL 查询 (PostgreSQL)]
       │
[Code: 数据清洗与计算]
       │
[Code: 生成 HTML 报告模板]
       │
[Send Email (SMTP)]
```

**数据流示例：**
```sql
-- 查询本周销售数据
SELECT 
  DATE(created_at) as day,
  COUNT(*) as orders,
  SUM(amount) as revenue,
  AVG(amount) as avg_order
FROM orders
WHERE created_at >= DATE_TRUNC('week', CURRENT_DATE)
GROUP BY DATE(created_at)
ORDER BY day;
```

**输出报告：**
```
📊 本周销售报告 (2026-05-11 ~ 2026-05-17)
━━━━━━━━━━━━━━━━━━━━━━━━━━━
• 总订单数：1,247 单 (+5.3% vs 上周)
• 总收入：¥342,800 (+8.1%)
• 平均订单金额：¥274.9 (+2.7%)
• 最热商品：无线耳机 (237单, ¥59,250)
• 增长最快：智能手表 (+32%)
```

### 场景 3：自动化文档处理流水线

**目标：** 自动处理提交的文档，提取信息并归档

**工作流结构：**
```
[Webhook: 文档上传] → [检测文件类型]
       │
  ┌────┴────┐
  │         │
  ↓         ↓
[PDF]    [图片]
  │         │
  ↓         ↓
[文本提取] [OCR识别]
  │         │
  └────┬────┘
       ↓
[LLM 提取结构化信息]
       │
[写入 Google Sheet]
       │
[发送通知到 Slack]
```

### 场景 4：数据同步 ETL 管道

**目标：** 从第三方 API 同步客户数据到本地 CRM

**工作流结构：**
```
[Cron: 每30分钟] → [HTTP Request (分页获取数据)]
       │
[Item Lists: 去重]
       │
[IF: 是否已存在？]
  │          │
  ↓          ↓
[更新]    [创建]
  │          │
  └────┬─────┘
       ↓
[记录同步日志]
```

## 与其他工具对比

### 主流自动化平台对比

| 特性 | n8n | Zapier | Make (Integromat) | Node-RED |
|------|-----|--------|-------------------|----------|
| **开源** | ✅ Fair-code | ❌ 专有 | ❌ 专有 | ✅ Open Source |
| **自托管** | ✅ 完善 | ❌ | ❌ | ✅ |
| **AI 节点** | ✅ 原生支持（LLM/Agent/RAG） | ✅ (OpenAI 集成) | ⚠️ 有限 | ❌ 需自定义 |
| **节点数量** | 400+ | 5000+ (含 App 变体) | 1500+ | 300+ (含社区) |
| **编程扩展** | ✅ JS/Python Code | ⚠️ 有限 | ⚠️ 有限 | ✅ JS Function |
| **免费额度** | ✅ 完全免费（自托管） | 100 任务/月 | 1000 任务/月 | ✅ 完全免费 |
| **价格（付费）** | 免费~$20/月（云版） | $19.99~$/月 | $9~$/月 | 免费 |
| **团队协作** | ✅ 项目/用户管理 | ✅ | ✅ | ❌ |
| **错误处理** | ✅ 错误工作流/重试 | ✅ 重试 | ✅ 重试 | ⚠️ 基础 |
| **执行日志** | ✅ 完整审计日志 | ✅ | ✅ | ⚠️ 基础 |
| **数据隐私** | ✅ 完全控制 | ❌ 数据经过云端 | ❌ 数据经过云端 | ✅ 完全控制 |

### 为什么选择 n8n

**适合选择 n8n 的场景：**
1. **数据隐私要求高**：金融、医疗、政府等行业，需要自托管
2. **AI 工作流为主**：需要深度集成 LLM、Embedding、RAG
3. **开发团队使用**：需要编程扩展、版本控制、CI/CD 集成
4. **大规模生产环境**：需要水平扩展、高可用部署
5. **预算有限**：开源免费，自托管仅需服务器成本

**不适合 n8n 的场景：**
1. **海量 App 集成**：Zapier 有 5000+ 集成，n8n 400+
2. **非技术用户**：n8n 的学习曲线比 Zapier 陡峭
3. **超大规模任务**：自托管需要自己管理基础设施
4. **低代码/无代码优先**：Make 的可视化配置更友好

### 性能基准测试

在相同任务（HTTP 请求 + 数据转换 + 数据库写入）下的对比数据：

| 指标 | n8n (自托管) | Zapier | Make |
|------|-------------|--------|------|
| 单任务执行时间 | 200-500ms | 500-2000ms | 300-1000ms |
| 并发任务数（单机） | 100+ | 受限 | 受限 |
| 月任务上限（$20 档） | 50,000+ | 2,000 | 10,000 |
| 数据大小限制 | 无限制 | 10MB/任务 | 5MB/任务 |
| 最大执行超时 | 自定义 | 30秒 | 15分钟 |

## 进阶技巧

### 1. 性能优化

**工作流执行优化：**

```javascript
// 批量处理而非逐项处理
// ❌ 低效：逐项 HTTP 请求
for (const item of items) {
  await httpRequest(item);  // 100个API请求 = 100次网络往返
}

// ✅ 高效：批量处理
const batchSize = 20;
for (let i = 0; i < items.length; i += batchSize) {
  const batch = items.slice(i, i + batchSize);
  await httpRequest({ items: batch });  // 5次网络往返
}
```

**缓存策略：**
- 使用 Redis 缓存频繁查询的结果
- LLM 响应结果缓存（相同输入避免重复调用）
- 外部 API 响应缓存，减少调用次数

### 2. 安全性最佳实践

- **凭证管理**：使用 `N8N_ENCRYPTION_KEY` 加密所有凭证
- **网络隔离**：自托管实例在私有网络中运行，通过反向代理暴露
- **身份验证**：启用 SSO/OAuth 集成企业身份系统
- **审计日志**：开启执行历史记录，定期审查
- **输入验证**：在 Webhook 节点中验证输入数据格式
- **速率限制**：对公共 Webhook 设置调用频率限制

### 3. 监控与运维

**关键监控指标：**

| 指标 | 告警阈值 | 说明 |
|------|---------|------|
| 工作流执行延迟 | > 30秒 | 单个工作流执行时间过长 |
| 失败率 | > 5% | 工作流执行失败比例 |
| 队列积压 | > 1000 | Redis 队列等待任务数 |
| 数据库连接 | > 80% 上限 | PostgreSQL 连接池耗尽 |
| 磁盘使用率 | > 80% | 日志/数据库/执行记录存储 |
| 内存使用率 | > 85% | Node.js 进程内存泄漏风险 |

**健康检查端点：**
```bash
# n8n 健康检查 API
curl https://n8n.example.com/healthz

# 返回示例
{
  "status": "ok",
  "workers": 4,
  "queueSize": 12,
  "dbConnected": true,
  "redisConnected": true,
  "uptime": "14d 3h 22m"
}
```

### 4. 多环境管理

使用 n8n CLI 实现开发/测试/生产环境分离：

```bash
# 导出工作流（开发环境）
n8n export:workflow --all --output=./backups/

# 导入工作流（生产环境）
n8n import:workflow --input=./backups/workflow.json

# 导出凭证（需加密）
n8n export:credentials --all --output=./backups/
n8n import:credentials --input=./backups/credentials.json
```

## 版本演进路线

| 版本 | 发布日期 | 主要特性 |
|------|---------|---------|
| v0.1 | 2019-07 | 初始发布，基础节点编辑器 |
| v0.50 | 2020-06 | 工作流版本，50+ 节点 |
| v0.100 | 2021-03 | 执行历史，100+ 节点 |
| v0.200 | 2022-01 | 队列模式，200+ 节点 |
| v1.0 | 2023-06 | 稳定版，AI 节点，LangChain 支持 |
| v1.30 | 2024-03 | AI Agent 节点，项目协作，凭证作用域 |
| v1.50 | 2024-09 | 集成 Python 代码节点，OAuth2 凭证共享 |
| v1.60 | 2025-01 | 400+ 原生集成，新版编辑器 UI |

## 社区与生态

- **GitHub**：[github.com/n8n-io/n8n](https://github.com/n8n-io/n8n) (45k+ stars)
- **社区论坛**：[community.n8n.io](https://community.n8n.io)
- **工作流模板库**：[n8n.io/workflows](https://n8n.io/workflows) (500+ 社区模板)
- **官方文档**：[docs.n8n.io](https://docs.n8n.io)
- **Discord**：官方 Discord 社区，活跃开发者 2 万+
- **npm 节点**：社区贡献节点可通过 npm 安装

## 小结

n8n 作为开源工作流自动化平台，在 AI 原生集成、数据隐私保护和开发者友好性方面具有显著优势。它的核心价值在于：

1. **AI 优先的设计**：原生 LLM、Agent、RAG 节点让构建 AI 工作流变得简单
2. **开源自托管**：数据完全可控，适用于对隐私和安全要求高的场景
3. **开发者友好**：Code 节点、REST API、CLI 工具满足深度定制需求
4. **高性价比**：自托管完全免费，付费版本价格也远低于竞品

对于需要构建 AI 自动化流程、数据 ETL 管道或业务集成平台的团队，n8n 是值得优先考虑的解决方案。

