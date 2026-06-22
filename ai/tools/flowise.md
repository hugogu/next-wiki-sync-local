---
title: "Flowise：低代码 LLM 工作流构建器"
path: "ai/tools/flowise"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:44.460Z"
---
# Flowise：低代码 LLM 工作流构建器

> **一句话概括**：Flowise 是一个开源的低代码/无代码平台，通过拖拽式可视化界面构建 AI Agent 和 LLM 工作流，将 LangChain 的能力以节点图的形式呈现，让非开发者也能快速搭建生产级 AI 应用。

## 概述

### 什么是 Flowise？

Flowise 是一个基于 Node.js 的开源生成式 AI 开发平台，由开发者 Henry 和他的团队维护。它本质上是在 LangChain.js 之上构建的**可视化编排引擎**——所有 LangChain 的核心组件（模型、提示词、记忆、工具、数据加载器、向量存储等）都被封装为可视化的节点，用户通过拖拽和连线即可构建复杂的 AI 工作流。

| 属性 | 说明 |
|------|------|
| **开源协议** | Apache 2.0 |
| **技术栈** | Node.js + React + LangChain.js |
| **GitHub Stars** | 30,000+（截至2025年） |
| **首次发布** | 2023年4月 |
| **部署方式** | 自托管、Flowise Cloud（托管版） |
| **核心定位** | LLM应用的视觉化开发环境（Visual IDE） |

### 为什么需要 Flowise？

在 Flowise 出现之前，构建一个带 RAG 功能的聊天机器人通常需要：

1. 理解 LangChain、LlamaIndex 等框架的 API
2. 编写几十行 Python 代码处理文档加载、文本分割、向量化、检索、LLM 调用
3. 单独搭建前端聊天界面
4. 处理 API 路由、认证、部署等基础设施

Flowise 将这个过程压缩为：**拖拽 → 配置 → 部署**。一个产品经理可以在 10 分钟内搭建出一个可交互的原型。

### 核心哲学

Flowise 遵循几个关键设计原则：

- **可视化编程**：AI 工作流的逻辑不应隐藏在代码中，而应是团队成员都可理解的流程图
- **从原型到生产**：同一个工作流可以从实验阶段无缝过渡到生产部署
- **可组合性**：所有功能块都是可组合的，用户可以用基础块搭建无限复杂的工作流
- **扩展性**：当可视化不够用时，允许嵌入自定义代码节点

## 架构设计

### 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                     Flowise 前端 (React)                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │  节点面板     │  │  画布编辑器   │  │  Chat 界面    │   │
│  │  (组件库)     │  │  (拖拽/连线)  │  │  (测试交互)   │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
└─────────┼──────────────────┼─────────────────┼───────────┘
          │                  │                 │
          ▼                  ▼                 ▼
┌─────────────────────────────────────────────────────────┐
│                    Flowise 后端 (Express)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │  API 服务    │  │  工作流引擎   │  │  Chat 服务    │   │
│  │  /api/v1/*   │  │  (节点执行)   │  │  (流式响应)   │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
└─────────┼──────────────────┼─────────────────┼───────────┘
          │                  │                 │
          ▼                  ▼                 ▼
┌─────────────────────────────────────────────────────────┐
│                  LangChain.js 核心层                      │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐  │
│  │ LLMs │ │Chain │ │Agent │ │Memory│ │Doc   │ │Vector│  │
│  │      │ │      │ │      │ │      │ │Loader│ │Store │  │
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘  │
└─────────────────────────────────────────────────────────┘
          │                  │                 │
          ▼                  ▼                 ▼
┌─────────────────────────────────────────────────────────┐
│                  外部服务/基础设施                         │
│  LLM API    Vector DB     Document        External        │
│  (OpenAI    (Pinecone     Storage          API            │
│   Claude    Chroma       Local FS       REST/SOAP)       │
│   Local)    Qdrant)      S3/GCS)                         │
└─────────────────────────────────────────────────────────┘
```

### 节点体系

Flowise 的节点目前（2025年）支持以下分类，全部节点超过 200 个：

| 分类 | 典型节点 | 数量 |
|------|---------|------|
| **Chat Models** | ChatOpenAI, ChatAnthropic, ChatLocalAI, ChatOllama | 20+ |
| **LLMs** | OpenAI, HuggingFace, Replicate, Cohere | 15+ |
| **Agents** | Conversational Agent, Tool Agent, XML Agent, Function Agent | 10+ |
| **Chains** | LLM Chain, Retrieval QA Chain, Conversational Retrieval Chain | 15+ |
| **Prompts** | Prompt Template, Few Shot Prompt, Chat Prompt Template | 8+ |
| **Tools** | Calculator, Web Browser, Search API, Code Interpreter | 25+ |
| **Document Loaders** | PDF, CSV, JSON, Notion, Confluence, GitHub, S3 | 30+ |
| **Text Splitters** | Recursive Character, Token, Markdown, HTML, Code | 10+ |
| **Vector Stores** | Pinecone, Chroma, Qdrant, Weaviate, Milvus, Supabase | 15+ |
| **Memory** | Buffer Memory, Buffer Window, Summary, Zep, Redis | 10+ |
| **Embeddings** | OpenAI, HuggingFace, Cohere, Google PaLM | 12+ |
| **Output Parsers** | JSON, CSV, Structured Output, Auto Fix | 8+ |
| **Cache** | InMemory, Redis, Upstash | 5+ |
| **Utilities** | Custom JS Function, Set Variable, HTTP Request, Wait | 10+ |

## 核心功能详解

### 1. 三种应用模式

Flowise 提供三种构建模式，覆盖从简单到复杂的所有场景：

#### Chatflow（对话流）
- **适用场景**：对话式 AI 应用（客服机器人、文档问答）
- **特点**：包含对话循环，支持多轮对话的记忆管理
- **节点结构示例**：

```
用户输入 → Chat Model → Prompt Template → LLM Chain → 输出
               ↓
            Memory (Buffer)
```

#### Agent（代理）
- **适用场景**：需要工具调用和多步推理的任务（分析师助手、自动化工作流）
- **特点**：AI Agent 可自主决策调用哪些工具、按什么顺序调用
- **节点结构示例**（一个简单的数据分析 Agent）：

```
用户输入 → Agent (Tool Agent)
              │
              ├──→ 工具1: Python Code Executor
              ├──→ 工具2: CSV Query Engine  
              └──→ 工具3: Search API
              │
              ↓
           Memory → LLM Chain → 输出
```

#### Assistant（助手）
- **适用场景**：知识库型 Bot，可上传文件作为参考
- **特点**：内建 RAG 能力，支持文件和指令上传
- **节点结构示例**：

```
用户输入 → Assistant
              │
              ├── 指令: "你是专业的客服助手..."
              ├── 文件: product_manual.pdf
              └── 工具: [Vector Store Search, Web Search]
              ↓
           Chat Model → 输出
```

### 2. RAG（检索增强生成）

Flowise 的 RAG 实现是它的核心卖点之一。一个典型的 RAG 工作流：

**文档索引阶段**（单独 Flow 或自动处理）：

```
PDF Loader → Text Splitter (chunk_size=1000, overlap=200)
                ↓
         OpenAI Embeddings
                ↓
         Chroma Vector Store
```

**检索回答阶段**：

```
用户问题 → Embedding Query
              ↓
         相似度检索 (top_k=4)
              ↓
     ┌── Context ──┐
     │   Chunk 1    │
     │   Chunk 2    │──→ Prompt Template (含上下文+问题)
     │   Chunk 3    │           ↓
     │   Chunk 4    │       Chat Model → 回答
     └─────────────┘
```

**具体配置参数举例**：

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| Chunk Size | 1000 tokens | 大型文档可增至1500 |
| Chunk Overlap | 200 tokens | 保持语义连贯性 |
| Top-K | 4 | 检索返回的文档片段数 |
| Score Threshold | 0.7 | 低于此分数过滤不相关结果 |
| Search Type | similarity | 可选 mmr 增加多样性 |

### 3. 多 Agent 系统

Flowise 支持搭建多 Agent 协作系统。以下是一个客户服务场景的例子：

```
              ┌────────── 协调器 Agent ──────────┐
              │  分析用户意图，分配任务给子Agent   │
              └────┬──────┬──────┬──────┬──────┘
                   │      │      │      │
         ┌─────────┘      │      │      └──────────┐
         ▼                ▼      ▼                  ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐
   │ 订单Agent  │  │ 退换货Agent│  │ 投诉Agent  │  │ 知识库Agent│
   │ 查询订单状态│  │ 处理退货申请│  │ 升级问题   │  │ FAQ 检索   │
   └────────────┘  └────────────┘  └────────────┘  └────────────┘
```

实现方式：使用 Tool Agent，将每个子 Agent 暴露为外部工具。

### 4. 记忆管理

Flowise 支持多种记忆模式：

| 记忆类型 | 工作原理 | 适用场景 | 实现方式 |
|---------|---------|---------|---------|
| **Buffer Memory** | 保存整个对话历史 | 短会话（<10轮） | 内存存储 |
| **Buffer Window** | 只保留最近 K 轮对话 | 长时间对话 | 滑动窗口 |
| **Summary Memory** | 定期总结历史 | 超长对话 | LLM 自动摘要 |
| **Zep Memory** | 持久化 + 语义搜索记忆 | 企业级应用 | 外部 Zep 服务 |
| **Redis Memory** | 分布式缓存记忆 | 多实例部署 | Redis |
| **Postgres Memory** | 数据库持久化 | 需要日志审计 | PostgreSQL |

**记忆使用示例（Buffer Window，K=5）**：

```
用户: "我的快递到哪里了？"
AI: "让我查一下您的订单号..."

[对话进行15轮后，Memory只保留最近5轮]

Memory = [
  {"user": "订单号是123456", "assistant": "已查到..."},
  {"user": "什么时候能到？", "assistant": "预计明天..."},
  {"user": "能改地址吗？",   "assistant": "请提供新地址"},
  {"user": "xxx路xx号",     "assistant": "已更新"},
  {"user": "谢谢",          "assistant": "不客气"}
]
```

### 5. 人机协作（Human-in-the-Loop）

Flowise 的 HITL 允许 Agent 在执行某些步骤时暂停并请求人工确认：

**典型流程**：

```
用户请求 → Agent 执行步骤1 → Agent 执行步骤2
                                   ↓
                          ┌── 需要人工确认？──┐
                          │                  │
                          ▼                  ▼
                      等待批准 ← 发送批准请求到人工
                          │
                    ┌─────┴─────┐
                    ▼           ▼
                批准执行     拒绝/修改
                    │           │
                    ▼           ▼
                继续步骤3    返回修改建议
```

**使用场景**：
- Agent 将要发送邮件时，先请人工审阅内容
- Agent 将要执行数据库写操作时请求确认
- 高价值交易需要人工最终审核

### 6. 可观测性

Flowise 提供多级观测能力：

| 层级 | 工具/方式 | 监控内容 |
|------|----------|---------|
| **基本日志** | 内置 Log Viewer | 每个节点的输入输出、耗时、错误 |
| **指标采集** | Prometheus | 请求量、延迟、错误率、Token 消耗 |
| **分布式追踪** | OpenTelemetry | 完整请求链路、节点级耗时分析 |
| **外部集成** | LangFuse、LangSmith | Prompt 版本管理、A/B 测试、成本分析 |

**示例：Prometheus 暴露的指标**

```
# HELP flowise_request_duration_seconds Request duration in seconds
# TYPE flowise_request_duration_seconds histogram
flowise_request_duration_seconds_bucket{le="0.1"} 120
flowise_request_duration_seconds_bucket{le="0.5"} 340
flowise_request_duration_seconds_bucket{le="1.0"} 415
flowise_request_duration_seconds_bucket{le="5.0"} 430
flowise_request_duration_seconds_bucket{le="+Inf"} 432
flowise_request_duration_seconds_sum 156.7
flowise_request_duration_seconds_count 432

# HELP flowise_token_usage_total Token usage across all LLM calls
# TYPE flowise_token_usage_total counter
flowise_token_usage_total{model="gpt-4",type="prompt"} 250000
flowise_token_usage_total{model="gpt-4",type="completion"} 45000
```

## 安装与部署

### 方式一：NPM 快速安装（推荐开发者）

```bash
# 全局安装
npm install -g flowise

# 启动（默认端口 3000）
npx flowise start

# 设置认证
npx flowise start --FLOWISE_USERNAME=admin --FLOWISE_PASSWORD=myPassword
```

### 方式二：Docker 部署（推荐生产环境）

```bash
# 拉取镜像
docker pull flowiseai/flowise

# 运行
docker run -d --name flowise \
  -p 3000:3000 \
  -v ~/.flowise:/root/.flowise \
  -e DATABASE_PATH=/root/.flowise \
  -e APIKEY_PATH=/root/.flowise \
  -e SECRETKEY_PATH=/root/.flowise \
  -e LOG_PATH=/root/.flowise/logs \
  flowiseai/flowise
```

### 方式三：Docker Compose（完整环境）

```yaml
version: '3.8'
services:
  flowise:
    image: flowiseai/flowise
    ports:
      - "3000:3000"
    volumes:
      - ./flowise_data:/root/.flowise
    environment:
      - PORT=3000
      - FLOWISE_USERNAME=admin
      - FLOWISE_PASSWORD=your_password
      - DATABASE_TYPE=sqlite
    restart: unless-stopped
```

### 方式四：Kubernetes 部署（企业级）

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flowise
spec:
  replicas: 3
  selector:
    matchLabels:
      app: flowise
  template:
    metadata:
      labels:
        app: flowise
    spec:
      containers:
      - name: flowise
        image: flowiseai/flowise:latest
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_TYPE
          value: "postgres"
        - name: DATABASE_HOST
          value: "postgres-service"
        - name: DATABASE_PORT
          value: "5432"
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: flowise-service
spec:
  selector:
    app: flowise
  ports:
  - port: 3000
    targetPort: 3000
  type: LoadBalancer
```

### 部署对比

| 方式 | 适合人群 | 复杂度 | 可扩展性 | 持久化 |
|------|---------|--------|---------|--------|
| NPM | 个人开发者 | ⭐ | 低 | SQLite |
| Docker | 小团队 | ⭐⭐ | 中 | 卷挂载 |
| Docker Compose | 中型团队 | ⭐⭐ | 中 | 可选 PostgreSQL |
| Kubernetes | 企业 | ⭐⭐⭐⭐ | 高 | 外部数据库 |

## 实战示例

### 示例1：知识库聊天机器人

**目标**：构建一个能回答公司产品文档问题的聊天机器人。

**步骤**：

1. 添加 **PDF Document Loader**，指向产品手册 PDF
2. 添加 **Recursive Character Text Splitter**，chunk_size=1000, overlap=200
3. 添加 **OpenAI Embeddings** 节点
4. 添加 **Chroma Vector Store**，将分块存入
5. 添加 **ChatOpenAI** 节点（模型: gpt-3.5-turbo）
6. 添加 **Conversational Retrieval Chain**，连接 Vector Store
7. 添加 **Buffer Window Memory**（窗口大小=6）
8. 连接所有节点，保存并测试

```
[PDF] → [Text Splitter] → [Embeddings] → [Chroma]
                                              ↑
[用户输入] → [Memory (Window=6)] → [Retrieval Chain] → [输出]
                                       ↑
                                   [Chat Model]
```

### 示例2：SQL 查询助手

**目标**：用户用自然语言查询数据库，Flowise 自动生成 SQL 并返回结果。

**核心节点**：

1. **ChatOpenAI** - 用于生成 SQL
2. **Custom Tool** - 连接到 SQL 数据库
3. **Agent** - 协调生成和执行
4. **Prompt Template** - 包含数据库 Schema 信息

**关键配置**：

```
提示词模板:
"你是一个 SQL 专家。数据库表结构如下：
{table_info}
请将用户的自然语言问题转换为 SQL 查询。
只返回 SQL，不要解释。
注意：{safety_rules}"

实际对话示例:
用户: "上个月哪个产品的销售额最高？"
Agent 生成的 SQL: SELECT product_name, SUM(amount) 
                   FROM orders 
                   WHERE order_date >= '2024-01-01' 
                     AND order_date < '2024-02-01'
                   GROUP BY product_name
                   ORDER BY SUM(amount) DESC
                   LIMIT 1
```

### 示例3：客户支持 Agent（多代理）

**场景**：电商平台客服，需要处理订单查询、退换货、投诉升级。

**实现方式**：使用 Supervisor Agent 模式：

| 代理 | 职责 | 使用的工具 |
|------|------|----------|
| **Supervisor Agent** | 意图分类、任务路由 | LLM + 路由逻辑 |
| **Order Agent** | 订单状态查询 | 订单 API 工具 |
| **Return Agent** | 退货处理 | 退换货 API + PDF 生成 |
| **FAQ Agent** | 常见问题解答 | 向量搜索工具 |

## 与其他工具对比

### 横向对比

| 维度 | Flowise | LangFlow | Dify | n8n |
|------|---------|---------|------|-----|
| **底层框架** | LangChain.js | LangChain (Python) | 自研 | 通用工作流 |
| **语言** | Node.js | Python | Python | TypeScript |
| **构建方式** | 拖拽节点 | 拖拽节点 | 拖拽+表单 | 拖拽节点 |
| **AI 专注度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **通用自动化** | ⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **上手难度** | 低 | 中 | 低 | 中 |
| **扩展性** | 自定义节点 | 自定义组件 | 插件市场 | 大量社区节点 |
| **RAG 能力** | 强大 | 强大 | 强大 | 一般 |
| **多 Agent** | 支持 | 支持 | 支持 | 有限 |
| **嵌入/Widget** | 支持 | 支持 | 支持 | 不适用 |
| **托管服务** | Flowise Cloud | 无 | Dify Cloud | n8n Cloud |
| **价格（自托管）** | 免费 | 免费 | 免费（社区版） | 免费（社区版） |

### 选择指南

| 你的需求 | 推荐工具 |
|---------|---------|
| 快速构建 LLM 原型 | **Flowise** 或 **Dify** |
| Python 技术栈深度开发 | **LangFlow** |
| 需要通用工作流自动化（邮件、CRM） | **n8n** |
| 企业级 AI 应用平台（含 Prompt 管理） | **Dify** |
| 想要嵌入网页的聊天 Widget | **Flowise** |
| 需要完整的 DevOps 工作流 | **n8n** |

### 与 Dify 的详细对比

Dify 是目前 Flowise 最直接的竞品。两者定位相似，但设计哲学不同：

| 对比维度 | Flowise | Dify |
|---------|---------|------|
| **可视化风格** | 纯节点连线图（类似蓝图编辑器） | 表单+配置面板（类似低代码平台） |
| **RAG 能力** | 需要手动搭节点，灵活度高 | 内置 RAG 管道，开箱即用 |
| **Prompt 管理** | 通过 Prompt 节点配置 | 内置 Prompt 编辑器和版本管理 |
| **知识库** | 通过向量存储节点实现 | 内置知识库管理，支持文档导入和标注 |
| **插件系统** | 自定义节点（JS） | 插件市场（官方维护） |
| **多租户** | 企业版支持 | 付费版支持 |
| **社区规模** | GitHub 30K+ ⭐ | GitHub 70K+ ⭐ |
| **文档质量** | 良好 | 优秀 |

**何时选 Flowise**：你对 AI 工作流的逻辑有清晰理解，偏好完全的视觉自由度和可控性。

**何时选 Dify**：你希望开箱即用的 RAG 和知识库，偏好表单配置而非节点连线。

## API 与集成

### REST API

每个 Flowise Chatflow 自动暴露 REST API：

```bash
# 调用 Chatflow（POST 方式）
curl -X POST "http://localhost:3000/api/v1/prediction/<flow-id>" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your-api-key>" \
  -d '{
    "question": "Hello, how are you?",
    "overrideConfig": {
      "sessionId": "user-session-123",
      "temperature": 0.7
    }
  }'
```

### 嵌入 Chat Widget

```html
<script src="https://cdn.jsdelivr.net/npm/flowise-embed/dist/web.js"></script>

<flowise-fullchatbot
  chatflowid="<your-flow-id>"
  apiHost="https://your-flowise-instance.com"
></flowise-fullchatbot>
```

### JavaScript SDK

```javascript
import { PredictionService } from 'flowise-sdk';

const client = new PredictionService({
  baseUrl: 'http://localhost:3000',
  apiKey: 'your-api-key'
});

// Stream 模式
const stream = await client.predictStream('<flow-id>', {
  question: '分析这份数据'
});

for await (const chunk of stream) {
  process.stdout.write(chunk.data);
}
```

## 生产化指南

### 性能优化

| 优化项 | 方案 | 预期效果 |
|--------|------|---------|
| **LLM 调用缓存** | 启用 Cache 节点（Redis/Upstash） | 重复问题秒级响应 |
| **向量检索** | 使用专用向量数据库（非内存模式） | 检索延迟 <50ms |
| **并发处理** | 水平扩展（多副本 + Load Balancer） | 支撑 1000+ QPS |
| **内存管理** | 避免大文档全量加载，使用流式分块 | 稳定内存占用 |
| **数据库** | SQLite → PostgreSQL 迁移 | 多实例共享数据 |

### 安全最佳实践

- **API 密钥管理**：不将 API Key 硬编码在 Flow 中，使用环境变量
- **速率限制**：配置 Rate Limiter，防止滥用
- **输入过滤**：在 Custom Function 节点中添加提示词注入检测
- **审计日志**：启用完整请求日志，使用 PostgreSQL 持久化
- **网络隔离**：Flowise 实例不直接暴露公网，通过反向代理访问

### 监控告警

建议配置的 Prometheus 告警规则：

```yaml
groups:
- name: flowise-alerts
  rules:
  - alert: HighLatency
    expr: flowise_request_duration_seconds{quantile="0.99"} > 10
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Flowise P99 latency above 10s"

  - alert: HighErrorRate
    expr: rate(flowise_request_duration_seconds_count{status="5xx"}[5m]) > 0.05
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Flowise error rate above 5%"
```

## 社区与生态

- **GitHub**: [github.com/FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) — 30K+ ⭐
- **官方网站**: [flowiseai.com](https://flowiseai.com/)
- **文档**: [docs.flowiseai.com](https://docs.flowiseai.com/)
- **Discord**: 活跃社区，日均消息 1000+ 条
- **模板市场**: 预置 50+ 个常用工作流模板

## 总结

Flowise 作为 LLM 工作流的可视化构建平台，在以下几个场景特别有价值：

1. **快速原型验证**：10 分钟内验证一个 AI 想法，无需写一行代码
2. **赋能非技术团队**：产品经理、运营人员可直接构建 AI 工具
3. **降低 LangChain 门槛**：通过可视化理解 LangChain 组件的工作原理
4. **加速交付**：从原型到生产部署的路径最短

它的主要限制在于：复杂工作流中节点过多会导致画布难以管理，以及生态规模和社区成熟度仍不及 Python 生态的同类工具。但对于快速交付 AI 应用的需求，Flowise 是目前最有效的选择之一。

---

> **参考资料**
> - Flowise Official Documentation: https://docs.flowiseai.com/
> - Flowise GitHub: https://github.com/FlowiseAI/Flowise
> - LangChain Official: https://www.langchain.com/
> - "Drag. Drop. Deploy: Build an AI Assistant with Flowise" — Medium
> - "Prototyping LangChain Applications Visually Using Flowise" — CODE Magazine
> - "Not Another Workflow Builder" — LangChain Blog (Harrison Chase)
> - Codecademy: "How to Build No-Code AI Agents Using Flowise AI"

