---
title: "OpenClaw"
path: "tech/opensource/openclaw"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:19.368Z"
---
# OpenClaw 深度分析

> **项目定位**: 个人 AI 助手框架 —— 在你自己的设备上运行，连接你已经在使用的通讯渠道，用你自己的规则工作。
> **核心口号**: "The AI that actually does things."
> **吉祥物**: 🦞 龙虾 (The lobster way)

---

## 目录

1. [项目概述与演进历史](#1-项目概述与演进历史)
2. [核心架构设计](#2-核心架构设计)
3. [通讯渠道生态](#3-通讯渠道生态)
4. [Agent 执行模型](#4-agent-执行模型)
5. [技能系统 (Skills)](#5-技能系统-skills)
6. [插件体系](#6-插件体系)
7. [安全模型](#7-安全模型)
8. [代码库分析](#8-代码库分析)
9. [竞品对比与定位](#9-竞品对比与定位)
10. [发展前景与挑战](#10-发展前景与挑战)

---

## 1. 项目概述与演进历史

### 1.1 项目起源

OpenClaw 诞生于作者对个人 AI 助手的探索需求。项目经历了多次迭代和更名：

**演进路线**: Warelay → Clawdbot → Moltbot → **OpenClaw**

这个演进过程反映了项目定位的逐步清晰：
- **Warelay**: 早期实验阶段，探索 AI 与日常工具的结合
- **Clawdbot / Moltbot**: 聚焦机器人形态，强调自动化能力
- **OpenClaw**: 成熟的开源框架定位，强调开放性和可扩展性

### 1.2 核心定位

OpenClaw 不是又一个 ChatGPT 客户端，而是一个**本地优先的个人 AI 助手基础设施**：

| 维度 | 传统 AI 应用 | OpenClaw |
|------|-------------|----------|
| **运行位置** | 云端 SaaS | 你的设备（本地优先） |
| **交互渠道** | 专用 App/网页 | 你已在使用的通讯工具 |
| **数据隐私** | 上传至服务商 | 本地处理，不上传 |
| **定制化** | 有限配置 | 深度定制（规则、技能、插件） |
| **执行能力** | 文本回复 | 执行命令、控制设备、自动化 |

### 1.3 技术栈概览

- **运行时**: Node.js 24（推荐）或 22.14+
- **核心语言**: TypeScript
- **架构模式**: Gateway（网关）+ WebSocket 长连接
- **包管理**: npm / pnpm / bun
- **部署方式**: 全局安装、Docker、Nix

---

## 2. 核心架构设计

### 2.1 Gateway 架构（网关中心模式）

OpenClaw 采用**单一网关控制平面**架构，所有功能围绕 Gateway 展开：

```
┌─────────────────────────────────────────────────────────────┐
│                      Gateway (控制平面)                        │
│                    127.0.0.1:18789 (默认)                     │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  通讯渠道    │  │   Agent     │  │      工具层         │  │
│  │  · WhatsApp │  │   运行时     │  │  · Browser         │  │
│  │  · Telegram│  │   · 推理     │  │  · Canvas          │  │
│  │  · Slack   │  │   · 工具调用 │  │  · Nodes           │  │
│  │  · Discord │  │   · 流式输出 │  │  · Cron            │  │
│  │  · ...     │  │              │  │  · Sessions        │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  WebSocket 协议 · JSON Schema 验证 · 事件驱动 · 会话管理       │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   ┌─────────┐          ┌─────────┐          ┌─────────┐
   │ macOS   │          │  CLI    │          │ Nodes   │
   │ App     │          │ 工具    │          │ 设备    │
   │(控制端)  │          │         │          │(iOS/And)│
   └─────────┘          └─────────┘          └─────────┘
```

### 2.2 关键设计决策

**单一 Gateway 原则**:
- 一个主机上只运行一个 Gateway 实例
- 所有通讯渠道连接（如 WhatsApp）由 Gateway 统一管理
- 避免多实例竞争和状态不一致

**WebSocket 长连接**:
- 控制平面客户端（macOS App、CLI、Web UI）通过 WebSocket 连接 Gateway
- 节点（iOS/Android）也以 WebSocket 连接，但声明 `role: node`
- 协议包含：请求-响应、服务器推送事件、心跳检测

**Canvas 宿主**:
- Gateway HTTP 服务器同时提供 Canvas 服务
- 路径: `/__openclaw__/canvas/` (Agent 可编辑的 HTML/CSS/JS)
- A2UI 路径: `/__openclaw__/a2ui/` (Agent 驱动的 UI)

### 2.3 连接与认证流程

```
Client → Gateway: WebSocket connect
Gateway → Client: hello-ok (presence + health)
Client → Gateway: req:agent (发送消息)
Gateway → Client: res:agent ack {runId, status: "accepted"}
Gateway → Client: event:agent (流式输出)
Gateway → Client: res:agent final {runId, status, summary}
```

**认证机制**:
- **共享密钥**: `connect.params.auth.token` 或 `auth.password`
- **Tailscale**: 身份承载模式，从请求头获取认证
- **设备配对**: 新设备需配对批准，Gateway 颁发设备令牌
- **签名验证**: 所有连接必须签名 `connect.challenge` nonce

---

## 3. 通讯渠道生态

### 3.1 渠道覆盖范围

OpenClaw 支持 **20+ 种通讯渠道**，覆盖主流 IM 和协作工具：

**即时通讯**: WhatsApp、Telegram、Signal、iMessage (BlueBubbles)、LINE、Zalo、Zalo Personal、WeChat、QQ、IRC

**团队协作**: Slack、Discord、Microsoft Teams、Matrix、Mattermost、Nextcloud Talk、Tlon、Synology Chat

**其他**: Google Chat、Feishu (飞书)、Nostr、Twitch、WebChat

### 3.2 渠道接入方式

| 渠道 | 接入库/协议 | 特点 |
|------|-----------|------|
| WhatsApp | Baileys (WS) | 官方 Web 协议逆向，需手机在线 |
| Telegram | grammY | Bot API，官方支持 |
| Slack | Bolt | 官方 SDK，事件驱动 |
| Discord | discord.js | 官方 API，支持 DM/群组 |
| Signal | signald/libsignal | 独立协议，端到端加密 |
| iMessage | BlueBubbles | macOS 桥接方案 |

### 3.3 安全策略

**DM（私信）配对策略**:
- 默认: `dmPolicy="pairing"` — 未知发送者收到配对码，消息不处理
- 批准: `openclaw pairing approve` 将发送者加入本地白名单
- 开放: `dmPolicy="open"` + 白名单包含 `"*"` — 显式开放（高风险）

**群组安全**:
- 默认仅处理提及 (`@bot`) 或命令前缀的消息
- 可配置 `activation` 模式: `mention`（提及触发）或 `always`（所有消息）

---

## 4. Agent 执行模型

### 4.1 Agent Loop 生命周期

Agent Loop 是 OpenClaw 的核心执行单元，将消息转化为行动：

```
Intake（接收） → Context Assembly（上下文组装） → Model Inference（模型推理）
      → Tool Execution（工具执行） → Streaming Replies（流式回复） → Persistence（持久化）
```

**关键阶段**:

1. **接收与验证**: Gateway RPC (`agent` / `agent.wait`) 接收请求，验证参数，解析 session
2. **模型解析**: 解析模型配置、思考级别、详细程度等默认设置
3. **技能加载**: 加载技能快照，注入环境和提示词
4. **引导文件**: 解析并注入 bootstrap/context 文件到系统提示词
5. **会话锁定**: 获取会话写锁，保证序列化执行
6. **系统提示词构建**: 组合基础提示词 + 技能提示词 + 引导上下文
7. **模型调用**: 调用 pi-agent-core 运行时，流式返回结果
8. **生命周期事件**: 发射 `start` → `end` / `error` 事件

### 4.2 队列与并发控制

**会话车道 (Session Lane)**:
- 同一 sessionKey 的 runs 串行执行
- 防止工具/会话竞争，保持会话历史一致性

**全局车道 (Global Lane)**:
- 可选的全局序列化
- 控制整体并发度

**写锁保护**:
- 会话文件写锁是进程感知 + 文件级别的
- 捕获绕过内存队列的写入者或跨进程写入
- 默认不可重入，需显式启用 `allowReentrant: true`

### 4.3 流式事件模型

| 事件类型 | 说明 |
|---------|------|
| `stream: "tool"` | 工具调用事件 |
| `stream: "assistant"` | 助手输出增量 |
| `stream: "lifecycle"` | 生命周期事件 (start/end/error) |

---

## 5. 技能系统 (Skills)

### 5.1 技能是什么

Skills 是 OpenClaw 的**模块化知识单元**，采用 [AgentSkills](https://agentskills.io) 兼容格式：

- 每个 skill 是一个目录，包含 `SKILL.md`（YAML frontmatter + 使用说明）
- OpenClaw 加载捆绑技能 + 本地覆盖，根据环境、配置、二进制存在性过滤

### 5.2 技能加载优先级

| 优先级 | 来源 | 路径 | 说明 |
|--------|------|------|------|
| 1 | Workspace skills | `<workspace>/skills` | 最高优先级，项目特定 |
| 2 | Project agent skills | `<workspace>/.agents/skills` | 项目代理专用 |
| 3 | Personal agent skills | `~/.agents/skills` | 个人代理 |
| 4 | Managed/local skills | `~/.openclaw/skills` | 本地管理 |
| 5 | Bundled skills | 随安装包附带 | 基础功能 |
| 6 | Extra skill folders | `skills.load.extraDirs` | 配置指定 |

**冲突解决**: 同名技能，高优先级来源覆盖低优先级

### 5.3 技能使用范围

```yaml
agents:
  defaults:
    skills: ["github", "weather"]  # 默认技能集
  list:
    - id: "writer"              # 继承默认技能
    - id: "docs"
      skills: ["docs-search"]   # 替换默认技能
    - id: "locked-down"
      skills: []                 # 无技能
```

- 省略 `agents.defaults.skills` → 默认无限制
- 省略 `agents.list[].skills` → 继承 defaults
- 设置 `agents.list[].skills: []` → 该代理无技能
- 非空列表是**最终集合**，不与 defaults 合并

### 5.4 技能市场 (ClawHub)

[ClawHub](https://clawhub.ai) 是 OpenClaw 的公共技能注册中心：
- 技能发现、官方发布者状态、来源验证、安全审查
- 新技能应先发布到 ClawHub，而非默认加入核心

**Skill Workshop 插件**（实验性）:
- 从代理工作中观察到的可复用流程自动创建/更新技能
- 仅写入 `<workspace>/skills`
- 支持待审批或自动安全写入
- 隔离不安全的提案

---

## 6. 插件体系

### 6.1 插件类型

OpenClaw 有两种插件风格：

**Code Plugins（代码插件）**:
- 运行 OpenClaw 插件代码
- 适合深度运行时扩展（hooks、providers、channels、tools）
- 更大的接口，更灵活的能力

**Bundle-style Plugins（捆绑插件）**:
- 打包稳定的外部表面（skills、MCP servers、配置）
- 更小、更稳定的接口，更好的安全边界
- **优先推荐**的插件形式

### 6.2 插件分发与发现

- **分发**: npm 包 + 本地扩展加载（开发时）
- **发现**: [ClawHub](https://clawhub.ai/) 提供插件发现、官方发布者状态、来源验证
- **核心原则**: 核心保持精简，可选能力应作为插件发布
- **准入门槛**: 加入核心的可选插件门槛故意设得很高

### 6.3 MCP 支持

OpenClaw 支持 MCP（Model Context Protocol）作为：
- **Server**: 对外提供 MCP 服务
- **Runtime Integration**: 运行时集成表面

目标: 务实的 MCP 支持，不重复现有的 agent、tool、ACPX、plugin 或 ClawHub 路径

---

## 7. 安全模型

### 7.1 安全哲学

> "Security in OpenClaw is a deliberate tradeoff: strong defaults without killing capability."

OpenClaw 的安全是**有意为之的权衡**: 强默认安全，同时保留能力。目标是：
- 对实际工作保持强大
- 让风险路径显式且由操作者控制

### 7.2 默认安全机制

**沙箱隔离**:
- 默认: 主会话在主机上运行（单人使用时）
- 非主会话: 可配置 `sandbox.mode: "non-main"` 在沙箱中运行
- 默认沙箱后端: Docker，也支持 SSH 和 OpenShell

**典型沙箱默认策略**:
```
允许: bash, process, read, write, edit, sessions_list, sessions_history, sessions_send, sessions_spawn
拒绝: browser, canvas, nodes, cron, discord, gateway
```

**设备配对**:
- 新设备 ID 需要配对批准
- Gateway 颁发设备令牌用于后续连接
- 本地回环连接可自动批准（同主机 UX 流畅）
- Tailnet/LAN 连接仍需显式批准

**签名验证**:
- 所有连接必须签名 `connect.challenge` nonce
- 签名负载 v3 绑定 platform + deviceFamily
- Gateway 固定配对元数据，元数据变化需重新配对

### 7.3 配置安全建议

- 暴露到远程前，阅读 [Security](https://docs.openclaw.ai/gateway/security)、[Sandboxing](https://docs.openclaw.ai/gateway/sandboxing)、[Configuration](https://docs.openclaw.ai/gateway/configuration)
- 运行 `openclaw doctor` 检查风险/配置错误的 DM 策略
- 优先使用 Tailscale 或 VPN 进行远程访问
- 替代方案: SSH 隧道 `ssh -N -L 18789:127.0.0.1:18789 user@host`

---

## 8. 代码库分析

### 8.1 仓库结构

```
openclaw/openclaw/
├── gateway/              # Gateway 核心（WebSocket、协议、会话管理）
├── channels/             # 通讯渠道实现
├── tools/                # 内置工具（browser、canvas、cron 等）
├── plugins/              # 插件系统
├── skills/               # 捆绑技能
├── docs/                 # 文档
│   ├── concepts/         # 架构概念
│   ├── tools/            # 工具文档
│   ├── channels/         # 渠道配置
│   └── ...
├── cli/                  # CLI 实现
├── nodes/                # 节点协议（iOS/Android/macOS）
├── canvas/               # Canvas 宿主实现
└── protocol/             # Gateway 协议定义
```

### 8.2 关键模块分析

**Gateway 核心 (`gateway/`)**:
- WebSocket 服务器实现
- 请求-响应协议处理
- 事件发射器（agent、chat、presence、health、heartbeat、cron）
- 会话管理和队列控制
- JSON Schema 验证（TypeBox 定义）

**Agent 运行时 (`pi-agent-core`)**:
- 嵌入在 Gateway 中的 Agent 执行引擎
- 序列化执行控制
- 模型推理桥接
- 工具调用编排

**渠道适配层 (`channels/`)**:
- 每个渠道的独立适配器
- 统一的消息抽象接口
- 渠道特定的安全策略实现

### 8.3 技术债务与优化点

**当前焦点（来自 VISION.md）**:
1. **安全与稳定默认** — 最高优先级
2. **Bug 修复和稳定性**
3. **设置可靠性和首次运行 UX**

**下一阶段**:
1. 支持所有主流模型提供商
2. 改进主要通讯渠道支持
3. 性能和测试基础设施
4. 更好的 computer-use 和 agent harness 能力
5. CLI 和 Web 前端的 ergonomics
6. 跨平台 companion apps（macOS、iOS、Android、Windows、Linux）

### 8.4 贡献规范

- **One PR = one issue/topic**，不捆绑多个无关修复
- PR 超过 ~5000 行变更仅在特殊情况下审查
- 不要一次性提交大量微小 PR，每个 PR 有审查成本
- 非常小的相关修复，鼓励分组到一个聚焦的 PR

---

## 9. 竞品对比与定位

### 9.1 与类似项目对比

| 维度 | OpenClaw | Home Assistant | Bot Framework | LangChain |
|------|----------|---------------|---------------|-----------|
| **定位** | 个人 AI 助手 | 智能家居中枢 | 企业聊天机器人 | LLM 应用框架 |
| **运行方式** | 本地 Node.js | 本地/容器 | 云端服务 | 库/框架 |
| **交互渠道** | 20+ IM 渠道 | 设备协议 | 企业通讯 | 代码集成 |
| **AI 能力** | 原生 Agent | 规则引擎 | 简单对话 | 复杂链式调用 |
| **隐私** | 本地优先 | 本地优先 | 云端处理 | 依赖部署 |
| **扩展性** | 插件+技能 | 组件生态 | SDK | 模块化 |

### 9.2 独特优势

**渠道原生集成**:
- 不是 "又一个 AI App"，而是融入现有通讯习惯
- 在 WhatsApp、Slack、Telegram 中像聊天一样使用 AI

**本地优先**:
- 数据不离开设备（除非显式配置）
- 适合隐私敏感场景

**执行能力**:
- 不只是对话，能执行命令、控制设备、自动化工作流
- "The AI that actually does things"

**开放生态**:
- 插件 + 技能 + MCP 的多层扩展体系
- ClawHub 社区市场

---

## 10. 发展前景与挑战

### 10.1 发展机遇

**AI 助手平民化**:
- 个人和小团队需要低成本、高隐私的 AI 助手
- OpenClaw 填补了 "企业级能力 + 消费级易用性" 的空白

**通讯渠道碎片化**:
- 人们使用多种 IM 工具，统一 AI 入口有价值
- 20+ 渠道覆盖是强大护城河

**本地 AI 趋势**:
- 随着本地模型（Ollama、llama.cpp）能力提升
- 本地优先架构将获得更大优势

### 10.2 面临挑战

**设置复杂度**:
- 需要 Node.js、Gateway 配置、渠道认证
- 对非技术用户门槛较高
- 官方已投入改善首次运行 UX

**渠道维护成本**:
- 20+ 渠道，每个都有独立 API 和变更节奏
- WhatsApp 等渠道的逆向工程有法律风险
- 需要持续跟进渠道 API 变更

**模型兼容性**:
- 不同模型提供商的 API 差异
- 需要抽象层和 fallback 机制
- 当前已支持多种提供商，但完美兼容仍需工作

**竞争压力**:
- 大型平台（OpenAI、Google）推出官方客户端
- 其他开源项目（如 LibreChat）也在竞争
- 差异化在于本地优先 + 渠道原生 + 执行能力

### 10.3 战略建议

**短期（0-6个月）**:
- 稳定核心架构，修复关键 bug
- 改善 onboarding 体验（`openclaw onboard` 已推出）
- 完善文档和示例

**中期（6-12个月）**:
- 扩展 companion apps（特别是 iOS/Android）
- 建立技能市场生态（ClawHub 推广）
- 优化性能和资源占用

**长期（12个月+）**:
- 支持本地模型作为默认选项
- 构建自动化工作流市场
- 探索企业级功能（多用户、审计、SSO）

---

## 参考资源

- **官网**: https://openclaw.ai
- **文档**: https://docs.openclaw.ai
- **GitHub**: https://github.com/openclaw/openclaw
- **愿景文档**: https://github.com/openclaw/openclaw/blob/main/VISION.md
- **架构文档**: https://docs.openclaw.ai/concepts/architecture
- **技能市场**: https://clawhub.ai
- **Discord 社区**: https://discord.gg/clawd
- **Nix 包**: https://github.com/openclaw/nix-openclaw
- **Docker 部署**: https://docs.openclaw.ai/install/docker

---

*分析时间: 2026-04-28*
*内容基于 OpenClaw 官方文档、GitHub 仓库和 VISION.md*

