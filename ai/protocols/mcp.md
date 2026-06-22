---
title: "MCP 模型上下文协议"
path: "ai/protocols/mcp"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:18.228Z"
---
# MCP 模型上下文协议完全指南

> Model Context Protocol，由 Anthropic 于 2024 年 11 月提出的一种开放协议，用于标准化大语言模型（LLM）与外部工具、数据源之间的交互方式。它被誉为 "AI 时代的 USB-C 接口"，旨在解决 LLM 生态中工具集成碎片化的问题。

---

## 1. 为什么需要 MCP

### 1.1 问题背景：工具集成的碎片化困境

在使用 LLM 构建实际应用时，开发者面临一个核心挑战：如何让模型与外部世界交互。无论是查询数据库、调用 API、读取本地文件，还是访问企业内部系统，都需要为每个场景编写特定的集成代码。

**传统集成方式的问题**：

- **重复造轮子**：每个工具/数据源都需要单独的集成代码。比如接入 Slack、Jira、GitHub 三个系统，就要写三套完全不同的适配层
- **格式不统一**：OpenAI 的 Function Calling、Google 的 Tool Use、Anthropic 的 Computer Use，各家格式互不兼容
- **生态封闭**：新工具想要被 LLM 使用，必须等待 LLM 厂商逐一集成。一个小众的数据库可能永远等不到官方支持
- **上下文割裂**：每次调用都是独立的，LLM 无法持续感知外部系统的状态变化

**一个具体的痛点场景**：

假设你在开发一个 AI 编程助手，它需要：
1. 读取项目代码（文件系统）
2. 查询技术文档（向量数据库）
3. 执行测试（Shell 命令）
4. 提交代码（Git 操作）
5. 创建 PR（GitHub API）

在传统模式下，你需要为每个能力写适配代码，处理不同的认证方式、错误格式、返回结构。而且如果你想换个模型（从 GPT-4 换到 Claude），可能适配层都要重写。

### 1.2 MCP 的解决思路

> "像 USB-C 统一了电子设备接口一样，MCP 统一了 LLM 与外部世界的连接方式。" —— Anthropic

**核心设计思想**：

| 设计原则 | 说明 |
|---------|------|
| **标准化接口** | 任何工具只要实现 MCP 协议，就能被任何支持 MCP 的 Host 使用 |
| **去中心化** | 工具提供者独立维护，不需要 LLM 厂商逐一集成 |
| **双向通信** | 不仅 LLM 可以调用工具，工具也可以主动推送上下文给 LLM |
| **语言无关** | Server 可以用任何语言实现，通过标准协议通信 |

**类比理解**：

| 类比对象 | MCP 中的角色 | 说明 |
|---------|-------------|------|
| USB-C 接口 | MCP 协议 | 统一标准，任何设备都能连接 |
| 电脑/手机 | Host（如 Claude Desktop） | 使用接口的设备 |
| 外接硬盘/U盘 | MCP Server | 提供具体功能的设备 |
| USB 数据线 | 传输层（stdio/SSE） | 连接 Host 和 Server 的通道 |

---

## 2. MCP 架构详解

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                         Host                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Client 1  │  │   Client 2  │  │   Client N  │         │
│  │  (文件系统)  │  │  (数据库)    │  │  (浏览器)    │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
│         │                │                │                │
│         └────────────────┴────────────────┘                │
│                          │                                 │
│                    ┌─────┴─────┐                           │
│                    │   LLM    │                             │
│                    │ (Claude) │                             │
│                    └─────────┘                             │
└─────────────────────────────────────────────────────────────┘
         │                │                │
         ▼                ▼                ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Server 1   │  │  Server 2   │  │  Server N   │
│ (本地文件)   │  │ (PostgreSQL)│  │ (Puppeteer) │
└─────────────┘  └─────────────┘  └─────────────┘
```

### 2.2 核心组件

#### Host（宿主应用）

运行 LLM 的应用程序，负责协调 LLM 与 MCP Client 之间的交互。

**常见 Host 实现**：

| Host | 说明 | MCP 支持状态 |
|------|------|-------------|
| Claude Desktop | Anthropic 官方客户端 | ✅ 原生支持 |
| Cursor | AI 代码编辑器 | ✅ 支持 |
| OpenClaw | 开源 AI Agent 框架 | ✅ 支持 |
| Zed | 高性能代码编辑器 | ✅ 支持 |
| Continue | VS Code 插件 | ✅ 支持 |
| Cline | VS Code AI 助手 | ✅ 支持 |

Host 的关键职责：
- 管理 MCP Client 的生命周期（连接、断开、重连）
- 将 LLM 的意图路由到正确的 MCP Server
- 聚合多个 Server 的结果返回给 LLM
- 处理权限和安全策略

#### Client（客户端）

Host 中的 MCP 客户端实例，每个 Server 对应一个 Client。Client 是 Host 与 Server 之间的桥梁。

Client 的核心功能：
- 与 Server 建立和维护连接
- 发送 Tool 调用请求
- 接收 Resource 更新推送
- 处理协议级别的消息（初始化、心跳、错误）

#### Server（服务端）

提供具体功能的工具服务。这是 MCP 生态中最活跃的部分，任何人都可以开发并发布 MCP Server。

**官方示例 Server**：

| Server | 功能 | 使用场景 |
|--------|------|---------|
| `server-filesystem` | 文件系统操作 | 读写本地文件 |
| `server-postgres` | PostgreSQL 数据库 | SQL 查询 |
| `server-github` | GitHub API | 代码仓库管理 |
| `server-puppeteer` | 浏览器自动化 | 网页抓取、测试 |
| `server-slack` | Slack API | 消息发送、频道管理 |
| `server-sqlite` | SQLite 数据库 | 本地数据查询 |

### 2.3 通信方式

MCP 支持多种传输层，适应不同部署场景：

| 传输方式 | 适用场景 | 特点 |
|---------|---------|------|
| **Stdio** | 本地进程间通信 | 最安全，Server 作为子进程启动 |
| **SSE** | Server-Sent Events | 适合远程服务，单向推送 |
| **HTTP** | RESTful 风格 | 最通用，支持负载均衡 |
| **WebSocket** | 双向实时通信 | 低延迟，适合高频交互 |

**Stdio 模式详解（最常用）**：

```
Host 启动 Server 作为子进程
        │
        ▼
┌──────────────┐         ┌──────────────┐
│    Host      │ ──stdin─▶│   Server     │
│  (Parent)    │◀─stdout─│  (Child)     │
│              │         │  Process     │
└──────────────┘         └──────────────┘
```

Stdio 模式的优势：
- **安全隔离**：Server 作为子进程运行，受操作系统权限控制
- **零网络暴露**：不监听任何端口，避免网络攻击面
- **自动生命周期**：Host 关闭时 Server 自动终止
- **简单部署**：不需要配置网络、端口、TLS

### 2.4 生命周期

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│ 初始化   │───▶│  发现   │───▶│  调用   │───▶│  关闭   │
│ Initialize│    │ Discover│    │  Invoke │    │  Close  │
└─────────┘    └─────────┘    └─────────┘    └─────────┘
     │              │              │              │
     ▼              ▼              ▼              ▼
  Server 声明    Host 了解      LLM 调用       清理资源
  能力清单      可用工具        Server 工具      断开连接
```

**详细生命周期**：

1. **初始化（Initialize）**
   - Host 启动 Server 进程
   - 发送 `initialize` 请求，交换协议版本和能力
   - Server 返回支持的 Tools、Resources、Prompts 列表

2. **发现（Discover）**
   - Host 向 LLM 提供可用 Tool 的 schema
   - LLM 了解每个 Tool 的功能和参数格式
   - Host 可以订阅感兴趣的 Resource

3. **调用（Invoke）**
   - LLM 决定使用某个 Tool，生成调用参数
   - Host 通过 Client 向 Server 发送 `tools/call` 请求
   - Server 执行操作，返回结果
   - Host 将结果注入 LLM 上下文

4. **上下文更新（Context Update）**
   - Server 检测到 Resource 变化
   - 主动推送更新给 Host
   - Host 通知 LLM 上下文已更新

5. **关闭（Close）**
   - Host 发送关闭信号
   - Server 清理资源、关闭连接
   - 进程终止

---

## 3. MCP 的核心概念

### 3.1 Tool（工具）

Tool 是 LLM 可以调用的函数，是 MCP 最常用的功能。它类似于传统 Function Calling，但通过标准化协议暴露。

**Tool 的定义示例**：

```json
{
  "name": "search_files",
  "description": "在指定目录中递归搜索匹配模式的文件",
  "inputSchema": {
    "type": "object",
    "properties": {
      "directory": {
        "type": "string",
        "description": "要搜索的根目录路径"
      },
      "pattern": {
        "type": "string",
        "description": "文件名匹配模式，支持 glob 语法"
      },
      "maxResults": {
        "type": "integer",
        "description": "最大返回结果数",
        "default": 100
      }
    },
    "required": ["directory", "pattern"]
  }
}
```

**Tool 调用的完整流程**：

```
User: "帮我找到项目中所有的测试文件"
  │
  ▼
LLM: 分析意图 → 决定调用 search_files
  │
  ▼
生成调用参数:
{
  "directory": "/project",
  "pattern": "**/*test*.py"
}
  │
  ▼
Host → Client → Server: 发送 tools/call
  │
  ▼
Server: 执行文件搜索
  │
  ▼
返回结果:
[
  "/project/tests/unit/test_auth.py",
  "/project/tests/integration/test_api.py",
  ...
]
  │
  ▼
Host: 将结果注入 LLM 上下文
  │
  ▼
LLM: "我找到了以下测试文件：
      - tests/unit/test_auth.py
      - tests/integration/test_api.py
      ..."
```

**Tool 设计最佳实践**：

| 原则 | 说明 | 示例 |
|------|------|------|
| 描述清晰 | description 要准确说明功能 | ❌ "查询数据" → ✅ "查询用户订单表，返回最近30天的订单" |
| 参数明确 | 每个参数都要有描述 | 说明参数类型、取值范围、默认值 |
| 错误处理 | 返回结构化错误信息 | 区分权限错误、参数错误、系统错误 |
| 幂等性 | 相同输入产生相同输出 | 查询类 Tool 天然幂等 |
| 安全性 | 敏感操作需要确认 | 删除文件前要求二次确认 |

### 3.2 Resource（资源）

Resource 是 Server 可以主动提供的上下文数据。与 Tool 不同，Resource 是被动推送的，LLM 可以订阅这些资源的变化。

**Resource 的典型类型**：

| 类型 | 示例 | 使用场景 |
|------|------|---------|
| 文件内容 | 代码文件、配置文件 | 实时代码审查 |
| 数据库 Schema | 表结构、索引信息 | 辅助 SQL 生成 |
| API 文档 | OpenAPI 规范 | 辅助 API 调用 |
| 系统状态 | CPU、内存、日志 | 运维诊断 |
| 业务数据 | 实时报表、指标 | 数据分析 |

**Resource 订阅机制**：

```
┌─────────┐                    ┌─────────┐
│  Server │───Resource 变化────▶│  Client │
│         │   (主动推送)         │         │
│  (数据库)│◀───订阅请求────────│  (Host) │
└─────────┘                    └─────────┘
```

Resource 的优势：
- **实时性**：Server 主动推送，LLM 始终拥有最新上下文
- **效率**：避免重复查询，只在数据变化时更新
- **解耦**：LLM 不需要知道数据何时变化，由 Server 管理

### 3.3 Prompt（提示模板）

Prompt 是预定义的提示模板，Server 可以提供标准化的交互模式。这是 MCP 较新的功能，用于封装复杂的交互流程。

**Prompt 定义示例**：

```json
{
  "name": "code_review",
  "description": "执行标准化的代码审查流程",
  "arguments": [
    {
      "name": "file_path",
      "description": "要审查的文件路径",
      "required": true
    },
    {
      "name": "focus_areas",
      "description": "重点关注领域",
      "required": false
    }
  ]
}
```

**Prompt 的使用场景**：

| 场景 | 说明 |
|------|------|
| 代码审查 | 标准化的审查清单和流程 |
| 故障诊断 | 预定义的排查步骤 |
| 数据分析 | 标准化的报表模板 |
| 文档生成 | 统一的文档结构和格式 |

### 3.4 Sampling（采样）

Sampling 是 MCP 的高级功能，允许 Server 请求 Host 中的 LLM 进行推理。这实现了真正的双向通信。

**使用场景**：

```
Server (日志分析工具) 发现异常日志
        │
        ▼
请求 Host: "请分析这条日志的含义"
        │
        ▼
Host 调用 LLM 进行推理
        │
        ▼
返回分析结果给 Server
        │
        ▼
Server 基于分析结果决定下一步操作
```

Sampling 使得 MCP Server 不再是单纯的工具，而是可以自主决策的智能代理。

---

## 4. MCP vs Function Calling：深度对比

### 4.1 核心差异

| 维度 | MCP | Function Calling |
|------|-----|------------------|
| **标准化程度** | 协议级标准，跨厂商通用 | 各厂商自有实现（OpenAI、Google、Anthropic 格式不同） |
| **生态开放性** | 任何工具都可接入，去中心化 | 需 LLM 厂商逐一集成，中心化 |
| **上下文管理** | 支持 Resource 订阅和主动推送 | 单次调用，无状态，每次都要重新提供上下文 |
| **双向通信** | 支持 Server 主动推送和 Sampling | 仅 LLM 发起调用，单向 |
| **发现机制** | 自动发现可用 Tools，动态加载 | 需预先定义，静态配置 |
| **部署模式** | 独立进程，可本地/远程 | 通常内嵌在应用中 |
| **语言支持** | 任何语言都可实现 Server | 依赖 LLM SDK 的语言支持 |
| **复杂度** | 需要实现协议，初始成本高 | 简单直接，快速上手 |
| **适用场景** | 工具生态、企业集成、复杂工作流 | 简单 API 调用、快速原型 |

### 4.2 关系定位

**MCP 不是替代 Function Calling，而是在其上增加了一层标准化协议。**

```
┌─────────────────────────────────────────┐
│              MCP 协议层                  │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │  Tool   │ │ Resource│ │  Prompt │   │
│  │ 定义    │ │ 订阅    │ │ 模板    │   │
│  └────┬────┘ └────┬────┘ └────┬────┘   │
│       └─────────────┴─────────────┘       │
│              标准化接口                  │
└─────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────┐
│           Function Calling               │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │  OpenAI │ │  Google │ │Anthropic│   │
│  │ 格式    │ │ 格式    │ │ 格式    │   │
│  └─────────┘ └─────────┘ └─────────┘   │
│              厂商实现层                  │
└─────────────────────────────────────────┘
```

**实际使用中的关系**：

- MCP Server 内部可以用 Function Calling 实现具体工具调用
- Host 将 MCP Tool 转换为 LLM 特定的 Function Calling 格式
- 对 LLM 来说，它看到的仍然是 Function Calling 格式的工具定义
- MCP 的价值在于统一了 Tool 的定义、发现、调用流程

### 4.3 选择建议

| 场景 | 推荐方案 | 理由 |
|------|---------|------|
| 快速原型开发 | Function Calling | 简单直接，无需额外组件 |
| 构建工具生态 | MCP | 标准化，可复用，可共享 |
| 企业内部集成 | MCP | 安全隔离，权限可控，可审计 |
| 多模型支持 | MCP | 一次集成，多模型复用 |
| 复杂工作流 | MCP | 支持 Resource 订阅和 Sampling |
| 简单 API 调用 | Function Calling | 轻量级，无部署负担 |

---

## 5. 实际应用：从开发到部署

### 5.1 开发一个 MCP Server（Python）

使用官方 Python SDK 开发 MCP Server 是最快的方式。

**环境准备**：

```bash
pip install mcp
```

**简单 Server 示例**：

```python
from mcp.server import Server
from mcp.types import TextContent, Tool
import json

# 创建 Server 实例
server = Server("code-search")

# 定义 Tool
@server.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="search_code",
            description="在代码库中搜索匹配查询的代码片段",
            inputSchema={
                "type": "object",
                "properties": {
                    "query": {
                        "type": "string",
                        "description": "搜索关键词或正则表达式"
                    },
                    "language": {
                        "type": "string",
                        "description": "编程语言过滤器",
                        "enum": ["python", "javascript", "java", "go"]
                    }
                },
                "required": ["query"]
            }
        )
    ]

# 实现 Tool 逻辑
@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "search_code":
        query = arguments["query"]
        language = arguments.get("language")
        
        # 执行搜索逻辑
        results = await perform_code_search(query, language)
        
        return [
            TextContent(
                type="text",
                text=json.dumps(results, indent=2, ensure_ascii=False)
            )
        ]
    
    raise ValueError(f"Unknown tool: {name}")

# 启动 Server（stdio 模式）
if __name__ == "__main__":
    server.run(transport="stdio")
```

**配置文件（Claude Desktop）**：

```json
{
  "mcpServers": {
    "code-search": {
      "command": "python",
      "args": ["/path/to/code_search_server.py"]
    }
  }
}
```

### 5.2 在 OpenClaw 中使用 MCP

OpenClaw 是一个支持 MCP 的开源 AI Agent 框架，它的配置方式更加灵活。

**配置文件示例**：

```yaml
# tools.yaml
mcp_servers:
  - name: filesystem
    command: npx
    args:
      - "-y"
      - "@modelcontextprotocol/server-filesystem"
      - "/home/user/workspace"
    
  - name: web_search
    command: python
    args:
      - "/path/to/web_search_server.py"
    env:
      SEARCH_API_KEY: "${SEARCH_API_KEY}"
  
  - name: database
    command: node
    args:
      - "/path/to/db_server.js"
    transport: sse
    url: "http://localhost:3001/sse"
```

**OpenClaw 的 MCP 集成特点**：

| 特性 | 说明 |
|------|------|
| 动态加载 | 运行时添加/移除 MCP Server |
| 权限控制 | 细粒度的 Tool 级别权限 |
| 错误处理 | 自动重试、降级策略 |
| 日志审计 | 完整的 Tool 调用链路追踪 |
| 多 Host 支持 | 同时连接多个 LLM Provider |

### 5.3 企业级应用场景

#### 场景一：智能代码审查助手

**架构**：

```
┌─────────────┐     ┌─────────────────────────────────────┐
│  Developer  │────▶│           Claude Desktop              │
│  (提交 PR)   │     │  ┌─────────┐ ┌─────────┐ ┌────────┐ │
└─────────────┘     │  │Git Server│ │Lint Tool│ │Test Run│ │
                    │  └────┬────┘ └────┬────┘ └───┬────┘ │
                    └───────┼───────────┼──────────┼──────┘
                            ▼           ▼          ▼
                    ┌─────────────────────────────────────┐
                    │              GitHub API               │
                    │  (自动评论、标签、审查状态)             │
                    └─────────────────────────────────────┘
```

**MCP Server 清单**：

| Server | 功能 | 价值 |
|--------|------|------|
| Git MCP | 读取 PR 差异、提交历史 | 获取代码变更上下文 |
| Lint MCP | 运行静态分析工具 | 发现代码风格问题 |
| Test MCP | 执行测试套件 | 验证代码正确性 |
| GitHub MCP | 发布评论、设置标签 | 自动化审查流程 |

**工作流程**：

1. Developer 提交 PR
2. Git MCP 获取 PR 的代码差异
3. Lint MCP 运行 ESLint/Prettier 检查
4. Test MCP 执行相关测试用例
5. Claude 综合分析代码质量、潜在问题
6. GitHub MCP 自动发布审查评论
7. 根据问题严重程度设置标签（bug、enhancement、refactor）

#### 场景二：自然语言数据分析

**架构**：

```
┌─────────────┐     ┌─────────────────────────────────────┐
│  Analyst    │────▶│           AI Assistant                │
│  "Q3销售额?" │     │  ┌─────────┐ ┌─────────┐ ┌────────┐ │
└─────────────┘     │  │ DB Schema│ │ SQL Exec│ │ Viz Tool│ │
                    │  │  MCP    │ │  MCP    │ │  MCP   │ │
                    │  └────┬────┘ └────┬────┘ └───┬────┘ │
                    └───────┼───────────┼──────────┼──────┘
                            ▼           ▼          ▼
                    ┌─────────────────────────────────────┐
                    │           Data Warehouse              │
                    └─────────────────────────────────────┘
```

**工作流程**：

1. Analyst 用自然语言提问："Q3 各地区的销售额对比"
2. DB Schema MCP 提供表结构和字段说明
3. AI 生成 SQL 查询
4. SQL Exec MCP 执行查询
5. Viz Tool MCP 生成图表
6. 返回自然语言总结 + 可视化图表

#### 场景三：智能运维助手

**架构**：

```
┌─────────────┐     ┌─────────────────────────────────────┐
│  On-call    │────▶│           AI Assistant                │
│  "服务挂了"   │     │  ┌─────────┐ ┌─────────┐ ┌────────┐ │
└─────────────┘     │  │Monitor  │ │ Log    │ │Deploy  │ │
                    │  │  MCP    │ │  MCP   │ │  MCP   │ │
                    │  └────┬────┘ └────┬────┘ └───┬────┘ │
                    └───────┼───────────┼──────────┼──────┘
                            ▼           ▼          ▼
                    ┌─────────────────────────────────────┐
                    │         Infrastructure               │
                    │    (Prometheus / ELK / Kubernetes)    │
                    └─────────────────────────────────────┘
```

**工作流程**：

1. On-call 工程师报告："支付服务响应缓慢"
2. Monitor MCP 查询 Prometheus 指标
3. 发现 CPU 使用率异常升高
4. Log MCP 检索相关错误日志
5. 发现数据库连接池耗尽
6. Deploy MCP 检查最近部署记录
7. 发现新版本的连接池配置变更
8. AI 建议回滚或调整连接池大小
9. 工程师确认后，Deploy MCP 执行回滚

---

## 6. MCP 生态与工具推荐

### 6.1 官方工具生态

**Anthropic 官方维护**：

| 工具 | 仓库 | 说明 |
|------|------|------|
| server-filesystem | @modelcontextprotocol/server-filesystem | 安全的文件系统访问 |
| server-postgres | @modelcontextprotocol/server-postgres | PostgreSQL 数据库查询 |
| server-sqlite | @modelcontextprotocol/server-sqlite | SQLite 数据库操作 |
| server-github | @modelcontextprotocol/server-github | GitHub API 集成 |
| server-gitlab | @modelcontextprotocol/server-gitlab | GitLab API 集成 |
| server-slack | @modelcontextprotocol/server-slack | Slack 工作区管理 |
| server-puppeteer | @modelcontextprotocol/server-puppeteer | 浏览器自动化 |
| server-google-drive | @modelcontextprotocol/server-google-drive | Google Drive 文件访问 |

**社区热门工具**：

| 工具 | 作者 | 功能 | Stars |
|------|------|------|-------|
| mcp-server-fetch | @zhengkai | 增强版 HTTP 请求 | 1.2k |
| mcp-server-brave-search | @brave | Brave 搜索引擎 | 800+ |
| mcp-server-memory | @modelcontextprotocol | 知识图谱记忆 | 2k+ |
| mcp-server-time | @modelcontextprotocol | 时间和时区处理 | 500+ |
| mcp-server-everything | @modelcontextprotocol | 测试/示例工具集 | 300+ |

### 6.2 SDK 和框架

| 语言 | SDK/框架 | 说明 |
|------|---------|------|
| Python | `mcp` (官方) | 最成熟的 SDK，支持 Server 和 Client |
| TypeScript | `@modelcontextprotocol/sdk` (官方) | 官方 SDK，与 Claude Desktop 同源 |
| Java | `mcp-java-sdk` | 社区维护，Spring Boot 集成 |
| Go | `mcp-go` | 社区维护，高性能 |
| Rust | `mcp-rs` | 社区维护，内存安全 |

### 6.3 开发工具

| 工具 | 用途 |
|------|------|
| MCP Inspector | 调试 MCP Server 的交互式工具 |
| Claude Desktop | 原生支持 MCP 的客户端 |
| OpenClaw | 开源 MCP Host 框架 |
| Zed Editor | 内置 MCP 支持的代码编辑器 |

---

## 7. 安全与权限管理

### 7.1 安全模型

MCP 的安全设计遵循最小权限原则：

```
┌─────────────────────────────────────────┐
│              安全边界                     │
│                                         │
│  ┌─────────┐    ┌─────────┐    ┌─────┐ │
│  │  User   │───▶│  Host   │───▶│ LLM │ │
│  │ (人类)   │    │ (受信任) │    │     │ │
│  └─────────┘    └────┬────┘    └──┬──┘ │
│                      │            │    │
│                      ▼            ▼    │
│                   ┌─────────────────┐  │
│                   │   MCP Client    │  │
│                   │  (Host 控制)     │  │
│                   └────────┬────────┘  │
│                            │           │
│                            ▼           │
│                   ┌─────────────────┐    │
│                   │   MCP Server    │    │
│                   │  (不可信/沙箱)  │    │
│                   └─────────────────┘    │
│                                         │
└─────────────────────────────────────────┘
```

**安全层级**：

| 层级 | 信任级别 | 控制方式 |
|------|---------|---------|
| User | 最高 | 人类决策 |
| Host | 高 | 应用代码，可审计 |
| LLM | 中 | 模型行为，需监控 |
| MCP Client | 中 | Host 控制 |
| MCP Server | 低 | 沙箱隔离 |

### 7.2 权限控制策略

**1. 进程隔离（Stdio 模式）**

```python
# Server 作为独立进程运行，受 OS 权限控制
{
    "command": "python",
    "args": ["server.py"],
    "env": {
        # 只暴露必要的文件路径
        "ALLOWED_PATHS": "/project/src:/project/docs"
    }
}
```

**2. 文件系统沙箱**

官方 `server-filesystem` 的权限控制：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        // 只允许访问指定目录
        "/home/user/workspace",
        "/home/user/documents"
      ]
    }
  }
}
```

**3. 网络隔离**

- Stdio 模式：Server 不监听端口，零网络暴露
- SSE/HTTP 模式：通过反向代理控制访问
- 防火墙规则限制 Server 的出站连接

**4. Tool 级别权限**

```python
# Server 内部实现权限检查
@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "delete_file":
        # 敏感操作需要额外确认
        if not await confirm_deletion(arguments["path"]):
            return ErrorContent(
                type="error",
                text="Deletion requires explicit confirmation"
            )
    # ...
```

### 7.3 安全最佳实践

| 实践 | 说明 |
|------|------|
| 只读优先 | 默认只提供读取工具，写入操作需要显式启用 |
| 路径白名单 | 文件系统 Server 严格限制可访问目录 |
| 审计日志 | 记录所有 Tool 调用，包括参数和结果 |
| 超时控制 | 设置 Tool 调用的最大执行时间 |
| 资源限制 | 限制 CPU、内存、网络使用量 |
| 输入验证 | 严格校验所有参数，防止注入攻击 |
| 错误隐藏 | 向 LLM 返回友好的错误信息，不暴露系统细节 |

---

## 8. 当前局限与未来展望

### 8.1 当前局限

**1. 生态成熟度**

- 相比 Function Calling，MCP 工具生态仍在建设中
- 高质量的企业级 Server 相对较少
- 文档和示例还在完善中

**2. 部署复杂度**

- 需要额外运行 MCP Server 进程
- 进程管理、监控、日志增加了运维负担
- 多 Server 的协调和配置较复杂

**3. 标准演进**

- 协议仍在快速发展中，版本兼容性需要注意
- 部分高级功能（如 Sampling）支持还不完善
- 不同 Host 的实现存在差异

**4. 性能开销**

- 进程间通信（stdio）有一定性能开销
- JSON-RPC 序列化/反序列化成本
- 不适合超高频、低延迟的场景

### 8.2 未来发展趋势

**1. 协议标准化**

- MCP 有望成为 LLM 工具集成的行业标准
- 更多 LLM 厂商加入支持（OpenAI、Google、Meta）
- 标准化组织可能介入（如 ISO、W3C）

**2. 生态繁荣**

- MCP Server 市场/仓库的出现（类似 VS Code 插件市场）
- 企业级 Server 的开发和商业化
- 开源社区贡献大量高质量 Server

**3. 技术演进**

| 方向 | 预期发展 |
|------|---------|
| 传输优化 | 更高效的二进制协议（如 gRPC） |
| 安全增强 | 内置认证、加密、审计 |
| 性能提升 | 连接池、批量调用、流式传输 |
| 智能发现 | AI 自动匹配最合适的 Tool |
| 多模态 | 支持图像、音频、视频资源 |

**4. 企业采用**

- 成为企业 AI 集成的标准方案
- 与现有 IAM、SSO、审计系统集成
- 云厂商提供托管 MCP Server 服务

---

## 9. 快速入门指南

### 9.1 5 分钟体验 MCP

**步骤 1：安装 Claude Desktop**

下载并安装 Claude Desktop（支持 MCP 的版本）。

**步骤 2：配置文件系统 Server**

编辑 Claude Desktop 配置：

```bash
# macOS
~/Library/Application\ Support/Claude/claude_desktop_config.json

# Windows
%APPDATA%\Claude\claude_desktop_config.json
```

添加配置：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/yourname/Documents"
      ]
    }
  }
}
```

**步骤 3：重启 Claude Desktop**

重启后，Claude 会自动连接 filesystem Server。

**步骤 4：开始使用**

在对话中尝试：

```
你: "帮我读取 Documents 文件夹下的所有 PDF 文件名"

Claude: 调用 filesystem Server 的 list_directory Tool
       返回文件列表
       
       "我找到了以下 PDF 文件：
        - report.pdf
        - presentation.pdf
        - manual.pdf"
```

### 9.2 开发你的第一个 Server

**完整示例：待办事项 Server**

```python
from mcp.server import Server
from mcp.types import TextContent, Tool
import json

server = Server("todo-manager")

# 内存存储（实际应用应使用数据库）
todos = []

@server.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="add_todo",
            description="添加新的待办事项",
            inputSchema={
                "type": "object",
                "properties": {
                    "title": {"type": "string", "description": "待办事项标题"},
                    "priority": {
                        "type": "string",
                        "enum": ["low", "medium", "high"],
                        "default": "medium"
                    }
                },
                "required": ["title"]
            }
        ),
        Tool(
            name="list_todos",
            description="列出所有待办事项",
            inputSchema={
                "type": "object",
                "properties": {
                    "filter": {
                        "type": "string",
                        "enum": ["all", "pending", "completed"],
                        "default": "all"
                    }
                }
            }
        ),
        Tool(
            name="complete_todo",
            description="标记待办事项为已完成",
            inputSchema={
                "type": "object",
                "properties": {
                    "id": {"type": "integer", "description": "待办事项 ID"}
                },
                "required": ["id"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "add_todo":
        todo = {
            "id": len(todos) + 1,
            "title": arguments["title"],
            "priority": arguments.get("priority", "medium"),
            "completed": False
        }
        todos.append(todo)
        return [TextContent(type="text", text=f"已添加待办事项：{todo['title']} (ID: {todo['id']})")]
    
    elif name == "list_todos":
        filter_status = arguments.get("filter", "all")
        filtered = todos
        if filter_status == "pending":
            filtered = [t for t in todos if not t["completed"]]
        elif filter_status == "completed":
            filtered = [t for t in todos if t["completed"]]
        
        return [TextContent(type="text", text=json.dumps(filtered, indent=2, ensure_ascii=False))]
    
    elif name == "complete_todo":
        todo_id = arguments["id"]
        for todo in todos:
            if todo["id"] == todo_id:
                todo["completed"] = True
                return [TextContent(type="text", text=f"已完成：{todo['title']}")]
        return [TextContent(type="text", text=f"未找到 ID 为 {todo_id} 的待办事项")]
    
    raise ValueError(f"Unknown tool: {name}")

if __name__ == "__main__":
    server.run(transport="stdio")
```

**配置到 Claude Desktop**：

```json
{
  "mcpServers": {
    "todo": {
      "command": "python",
      "args": ["/path/to/todo_server.py"]
    }
  }
}
```

---

## 10. 延伸阅读与资源

### 官方资源

| 资源 | 链接 | 说明 |
|------|------|------|
| MCP 官方文档 | https://modelcontextprotocol.io | 协议规范、快速入门 |
| MCP GitHub | https://github.com/modelcontextprotocol | 官方仓库、SDK、示例 |
| Anthropic 博客 | https://www.anthropic.com/news | MCP 发布公告 |
| SDK 文档 | https://github.com/modelcontextprotocol/python-sdk | Python SDK 详细文档 |

### 相关概念

- [[Function Calling]] — LLM 调用外部函数的基础机制
- [[OpenClaw]] — 支持 MCP 的开源 AI Agent 框架
- [[LLM 大语言模型]] — MCP 协议服务的核心模型
- [[AI 知识体系]] — 人工智能技术的完整知识图谱

### 社区资源

| 资源 | 说明 |
|------|------|
| MCP Community Servers | 社区维护的 Server 集合 |
| Awesome MCP | 精选 MCP 资源列表 |
| MCP Discord | 官方社区讨论 |

---

## 11. 总结

MCP（Model Context Protocol）代表了 LLM 工具集成的一个重要演进方向。它通过标准化协议解决了传统 Function Calling 的碎片化问题，为构建开放、可扩展的 AI 工具生态奠定了基础。

**核心价值**：

1. **一次集成，到处使用**：开发一个 MCP Server，所有支持 MCP 的 Host 都能使用
2. **去中心化生态**：工具提供者独立维护，不需要等待 LLM 厂商集成
3. **双向通信能力**：不仅 LLM 调用工具，工具也能主动推送上下文
4. **安全隔离**：进程级隔离，最小权限原则

**适用场景总结**：

| 场景 | 是否适合 MCP | 说明 |
|------|-------------|------|
| 构建可复用的工具库 | ✅ 强烈推荐 | 标准化接口，多项目复用 |
| 企业内部系统集成 | ✅ 强烈推荐 | 安全隔离，权限可控 |
| 多模型支持 | ✅ 推荐 | 一次集成，多模型复用 |
| 简单原型开发 | ⚠️ 视情况 | 初期成本较高 |
| 超高频低延迟场景 | ❌ 不推荐 | 进程通信开销 |

MCP 仍处于快速发展阶段，但随着生态的成熟和更多厂商的加入，它有望成为 LLM 工具集成的行业标准。对于正在构建 AI 应用的企业和开发者来说，现在正是了解和采用 MCP 的好时机。

---

*参考资料：Anthropic MCP 规范文档、MCP Python SDK 文档、MCP GitHub 仓库*
*更新日期：2026-05-02*
