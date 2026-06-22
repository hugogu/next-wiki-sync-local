---
title: "OpenClaw 工具与插件生态全景"
path: "ai/tools"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:35.088Z"
---
# OpenClaw 工具与插件生态全景

> 本文档系统梳理 OpenClaw Agent 可接入的全部工具、插件和 Provider，帮助将 Agent 配置为全功能智能助手。
> 更新时间：2026-05-06

---

## 一、搜索工具（Search Tools）

搜索工具实现联网获取实时信息，是对模型内置知识的必要补充。各搜索工具的差异在于：是否需要 API Key、搜索质量、价格和速率限制。

### 1.1 Moonshot / Kimi 搜索（当前已启用）

| 项目 | 内容 |
|------|------|
| **插件ID** | `moonshot`（配置项: `config.webSearch`） |
| **API Key** | 需要 Moonshot API Key（需在 [platform.moonshot.cn](https://platform.moonshot.cn/console) 注册） |
| **费用** | 模型调用按 Token + 每次搜索额外 ¥0.03 |
| **特点** | Kimi 内置联网搜索，中文优化好，支持 $web_search 工具函数 |
| **状态** | ⚠️ 当前 Key 已失效，需更新 |

### 1.2 DuckDuckGo 搜索（推荐：免费零门槛）

| 项目 | 内容 |
|------|------|
| **插件ID** | `duckduckgo`（`@openclaw/duckduckgo-plugin`） |
| **API Key** | ❌ 不需要 |
| **费用** | 免费 |
| **特点** | 无 API 费用，适合基本搜索需求，速率有限制 |
| **配置方式** | 在 `plugins.entries.duckduckgo` 中启用即可 |

### 1.3 Brave Search（推荐：免费额度 + 质量好）

| 项目 | 内容 |
|------|------|
| **插件ID** | `brave`（`@openclaw/brave-plugin`） |
| **API Key** | 需要 Brave API Key（注册 Brave Search API 获取免费额度） |
| **费用** | 免费套餐：每月 2000 次查询，超出后 $5/100k 次 |
| **特点** | 独立搜索引擎，不依赖 Google/Bing，隐私友好，质量优于 DuckDuckGo |
| **配置方式** | 在 `plugins.entries.brave` 中配置 `apiKey` |

### 1.4 Google Custom Search

| 项目 | 内容 |
|------|------|
| **插件ID** | `google`（`@openclaw/google-plugin`） |
| **API Key** | 需要 Google API Key + Custom Search Engine ID |
| **费用** | 免费套餐：每日 100 次查询，超出后 $5/1k 次 |
| **特点** | Google 搜索质量最高，但配置相对复杂（需同时配 API Key 和 CSE ID） |

### 1.5 Perplexity Search

| 项目 | 内容 |
|------|------|
| **插件ID** | `perplexity`（`@openclaw/perplexity-plugin`） |
| **API Key** | 需要 Perplexity API Key |
| **费用** | 付费，按查询计费 |
| **特点** | AI 原生搜索，直接返回带引用的合成答案，适合深度调研 |

### 1.6 Tavily Search

| 项目 | 内容 |
|------|------|
| **插件ID** | `tavily`（`@openclaw/tavily-plugin`） |
| **API Key** | 需要 Tavily API Key |
| **费用** | 免费套餐：每月 1000 次查询 |
| **特点** | 专为 AI Agent 设计的搜索引擎，返回结构化搜索结果，适合 Agent 工作流 |

### 1.7 Exa Search（原 Metaphor）

| 项目 | 内容 |
|------|------|
| **插件ID** | `exa`（`@openclaw/exa-plugin`） |
| **API Key** | 需要 Exa API Key |
| **费用** | 免费套餐有限额，超出后付费 |
| **特点** | 语义搜索引擎，可通过内容语义而非关键词匹配查找网页，适合深度内容发现 |

### 1.8 SearXNG

| 项目 | 内容 |
|------|------|
| **插件ID** | `searxng`（`@openclaw/searxng-plugin`） |
| **API Key** | 不需要（自托管） |
| **费用** | 免费，需自行部署 SearXNG 实例 |
| **特点** | 自托管元搜索引擎，聚合 Google/Bing/DuckDuckGo 等多家结果，隐私最佳 |

### 1.9 Firecrawl

| 项目 | 内容 |
|------|------|
| **插件ID** | `firecrawl`（`@openclaw/firecrawl-plugin`） |
| **API Key** | 需要 Firecrawl API Key |
| **费用** | 免费套餐有额度限制 |
| **特点** | 专注网页抓取与内容提取，不只是搜索，可以爬取整个网站转换为 Markdown |

### 1.10 xAI（Grok）

| 项目 | 内容 |
|------|------|
| **插件ID** | `xai`（`@openclaw/xai-plugin`） |
| **API Key** | 需要 xAI API Key |
| **费用** | 按 Token 计费 |
| **特点** | Grok 模型本身有联网搜索能力，可作为 Provider + 搜索一体方案 |

---



---

## 二、AI Agent 基础设施

### 2.1 Maton.ai — AI Agent 的统一 API 网关

| 项目 | 内容 |
|------|------|
| **类型** | AI Agent 统一 API 网关 |
| **功能** | 为 AI Agent 提供标准化接口层和托管 OAuth 基础设施 |
| **特点** | 单一 API 密钥访问 100+ SaaS 服务，无需处理每个服务的独特认证流程 |
| **详情** | [查看完整分析 →](/zh/ai/tools/maton-ai) |

## 二、模型 Provider（大模型接入）

OpenClaw 支持接入多种大模型作为 Agent 的推理引擎。

### 2.1 当前已配置

| Provider | 模型别名 | 用途 |
|----------|----------|------|
| **DeepSeek** | `deepseek/deepseek-v4-flash`（当前活跃） | 快速推理，性价比极高 |
| **Kimi** | `kimi/kimi-code`（Kimi for Coding） | 编程场景优化 |
| | `kimi/k2.6` | Kimi 最新旗舰模型 |
| **OpenAI** | `openai/gpt-5.4` | GPT 系列 |
| **Z.AI** | `zai/glm-5` | GLM 系列（清华智谱） |

### 2.2 可新增的 Provider

| Provider | 插件ID | 说明 |
|----------|--------|------|
| Anthropic | `anthropic` | Claude 系列（Sonnet/Haiku/Opus） |
| Google | `google` | Gemini 系列 |
| xAI | `xai` | Grok 系列 |
| Moonshot | `moonshot` | Kimi 系列（另一种接入方式） |
| Alibaba | `alibaba` | 通义千问系列 |
| BytePlus | `byteplus` | 字节跳动豆包系列 |
| Amazon Bedrock | `amazon-bedrock` | AWS 托管模型（Claude/Llama等） |
| Cloudflare AI Gateway | `cloudflare-ai-gateway` | 统一 API 网关，可路由到多家 |
| Chutes | `chutes` | Chutes.ai 托管推理 |
| Arcee | `arcee` | Arcee 专用 / 微调模型 |
| ComfyUI | `comfy` | 图片生成（通过 ComfyUI 工作流） |
| Deepgram | `deepgram` | 语音识别/合成 |
| Vydra | `vydra` | 媒体处理 |

---

### 2.2 AI Agent 流量分析工具

用于拦截、分析和调试 AI Agent 与 LLM API 之间的通信流量，帮助开发者理解 Agent 行为、优化提示词、监控成本。

| 工具 | 拦截方式 | 支持工具 | 特点 | 适用场景 |
|------|---------|---------|------|---------|
| [claude-tap](https://wiki.hugogu.cn/zh/ai/tools/claude-tap) | 本地代理 | Claude Code, Codex, Gemini, Kimi 等 10+ 工具 | 内置追踪界面，Token 统计，请求差异对比 | 开发调试、行为分析 |
| [llm-interceptor](https://wiki.hugogu.cn/zh/ai/tools/llm-interceptor) | MITM 代理 | Claude Code, Open Code, Cursor | 基于 mitmproxy，命令行日志，证书管理 | 安全审计、流量监控 |

#### 工具对比

| 特性 | claude-tap | llm-interceptor |
|------|-----------|-----------------|
| 拦截方式 | 本地代理转发 | MITM（中间人攻击） |
| 证书要求 | 无需额外证书 | 需要安装 CA 证书 |
| 支持工具 | 10+ 种 CLI 工具 | 主要支持 Claude Code、Open Code |
| 界面 | 内置追踪查看界面 | 命令行日志输出 |
| 分析深度 | 请求差异对比、Token 统计 | 通信记录、日志分析 |
| 部署复杂度 | 配置简单 | 需要证书管理 |
| 安全性 | 更安全（无需解密 TLS） | 需要谨慎管理证书 |


## 三、媒体工具（图片/视频/语音）

### 3.1 图片生成

| 工具 | 说明 |
|------|------|
| `image_generate` | 内置图像生成工具。已配置 Z.AI（GLM-5）作为默认图片生成模型 |
| ComfyUI Provider | 可进一步通过 ComfyUI 插件接入 Stable Diffusion 工作流 |
| Alibaba Provider | 通义万相图片/视频生成 |

### 3.2 视频生成

| 工具 | 说明 |
|------|------|
| `video_generate` | 内置视频生成工具，已配置多个 Provider |
| Alibaba Provider | 通义万相视频生成 |
| ComfyUI Provider | 可通过 ComfyUI 文生视频工作流 |

### 3.3 语音 / 音频

| 工具 | 说明 |
|------|------|
| `tts` | 内置文字转语音工具 |
| `openai-whisper-api` skill | 语音转文字（Whisper API） |
| Deepgram Provider | 专业的语音识别/合成，实时转录 |

### 3.4 屏幕 / 摄像头

| 工具 | 说明 |
|------|------|
| `nodes` | 连接配对的手机/电脑节点，可调用摄像头拍照、录屏、获取位置 |
| `browser` | 浏览器自动化，可截图、操作网页 |

---

## 四、消息通道（Channels）

Agent 可以通过以下通道与用户交互：

### 4.1 当前已配置

| 通道 | 说明 | 状态 |
|------|------|------|
| **飞书 Feishu** | 当前活跃通道，支持文本、卡片、文件、音视频、图片 | ✅ 已配置 |
| **Slack** | 支持消息、文件、反应等 | ✅ 已配置 |

### 4.2 可新增的通道

| 通道 | 插件ID | 说明 |
|------|--------|------|
| Discord | `@openclaw/discord` | 支持消息、线程、反应、语音、论坛 |
| Telegram | `@openclaw/telegram` | 支持消息、文件、群组、频道 |
| WhatsApp | `@openclaw/whatsapp` | 个人/群组消息 |
| Signal | `@openclaw/signal` | 端到端加密消息 |
| iMessage | `@openclaw/imessage` | Apple 消息（需 macOS） |
| Matrix | `@openclaw/matrix` | 去中心化通信协议 |
| IRC | `@openclaw/irc` | 经典 IRC 协议 |
| QQ Bot | `@openclaw/qqbot` | QQ 机器人 |
| BlueBubbles | `@openclaw/bluebubbles` | iMessage 桥接方案 |
| Zalo | `@openclaw/zalo` | 越南主流聊天应用 |
| Mattermost | `@openclaw/mattermost` | 开源团队协作平台 |
| 企业微信 | `@openclaw/workweixin` | WeCom 消息通道 |
| Nextcloud Talk | `@openclaw/nextcloud-talk` | Nextcloud 视频会议/消息 |
| Line | `@openclaw/line` | Line 消息通道 |
| 钉钉 | `@openclaw/dingtalk` | 钉钉机器人 |
| Twitch | `@openclaw/twitch` | 直播聊天互动 |
| Nostr | `@openclaw/nostr` | 去中心化社交协议 |
| 微软 Teams | `@openclaw/msteams` | Microsoft Teams 消息 |

---

## 五、核心工具能力（Tools）

以下工具作为 Agent（我）的内建能力，无需额外配置即可使用：

### 5.1 文件操作

| 工具 | 功能 |
|------|------|
| `read` | 读取文件内容（支持文本和图片） |
| `write` | 写入/覆盖文件，自动创建父目录 |
| `edit` | 精确替换文件中的文本片段 |
| `exec` | 执行 Shell 命令 |
| `process` | 管理后台运行的 Shell 会话 |

### 5.2 网页操作

| 工具 | 功能 |
|------|------|
| `web_fetch` | 抓取网页内容并提取可读文本 |
| `web_search` | 联网搜索（当前由 moonshot/kimi 插件提供，Key 需更新） |
| `browser` | 完整浏览器自动化（登录、截图、填写表单、点击等） |

### 5.3 内容创作

| 工具 | 功能 |
|------|------|
| `image_generate` | AI 图片生成 |
| `video_generate` | AI 视频生成 |
| `tts` | 文字转语音 |
| `canvas` | 页面创建和演示（Canvas A2UI） |

### 5.4 记忆与上下文

| 工具 | 功能 |
|------|------|
| `memory_search` | 语义搜索记忆文件 |
| `memory_get` | 读取指定记忆文件内容 |
| 文件系统记忆 | 通过 read/write 直接操作 MEMORY.md / memory/*.md |

### 5.5 飞书能力

| 工具 | 功能 |
|------|------|
| `feishu_doc` | 飞书文档全套操作（读/写/创建/表格/图片等） |
| `feishu_bitable_*` | 飞书多维表格 CRUD 操作 |
| `feishu_drive` | 飞书云盘文件管理 |
| `feishu_wiki` | 飞书知识库操作 |
| `feishu_chat` | 飞书群聊管理 |
| `feishu_app_scopes` | 飞书应用权限查询 |

### 5.6 任务编排

| 工具 | 功能 |
|------|------|
| `cron` | 定时任务，支持 cron 表达式、一次性定时、周期性任务 |
| `sessions_spawn` | 启动子 Agent 执行独立任务（并行工作） |
| `sessions_send` | 向其他会话发送消息 |
| `subagents` | 管理和跟踪子 Agent 运行状态 |
| `sessions_yield` | 暂停当前会话等待子任务完成 |

### 5.7 PDF 处理

| 工具 | 功能 |
|------|------|
| `pdf` | 读取和分析 PDF 文档内容 |

### 5.8 配置管理

| 工具 | 功能 |
|------|------|
| `gateway` | 查看、修改 OpenClaw 配置，重启 Gateway |
| `config.schema.lookup` | 查询配置字段的 Schema 定义 |
| `config.get` / `config.patch` / `config.apply` | 配置读写操作 |

---

## 六、技能体系（Skills）

Skills 是可安装的扩展，可添加新工具或修改行为。已安装的技能：

| Skill | 来源 | 功能 |
|-------|------|------|
| wiki-js | 本地 | Wiki.js GraphQL API 操作 |
| git-commit | 本地 | 智能 Git 提交（自动分析变更、生成 conventional commit message） |
| self-improvement | 本地 | 自动记录教训和经验到学习文件 |
| taskflow | 本地 | 多步骤持久化任务编排 |
| taskflow-inbox-triage | 本地 | 收件箱分类处理模式 |
| weather | 本地 | 天气查询 |
| healthcheck | 内置 | 主机安全审计和加固 |
| browser-automation | 内置 | 浏览器自动化最佳实践 |
| slack | 内置 | Slack 消息操作 |
| node-connect | 内置 | 节点配对连接诊断 |
| openai-whisper-api | 本地 | 语音转录（Whisper API） |
| feishu-doc / feishu-drive / feishu-perm / feishu-wiki | 内置 | 飞书相关操作指南 |
| skill-creator / skill-installer | 本地 | 创建和安装新 Skill |
| docker-deploy | 本地 | Docker 部署配置生成 |
| dockerhub-to-aliyun-acr-sync | 本地 | Docker 镜像同步 |
| grant-gitlab | 本地 | GitLab 项目授权 |
| metabase-query | 本地 | Metabase 数据分析和 SQL 查询 |
| opinion-analyzer | 本地 | 多视角舆情分析 |
| payful-query | 本地 | Payful 账户查询 |
| prisma-migrations | 本地 | Prisma 数据库迁移管理 |

---

## 七、推荐配置方案

根据使用场景选择搜索工具组合：

### 🅰 轻量免费方案（推荐起步）

```
启用 duckduckgo 插件（免费，无需 Key）
+ web_fetch 抓取具体页面内容
```

### 🅱 性价比方案

```
启用 brave 插件（免费 2000 次/月）
+ web_fetch 抓取
```

### 🅲 专业方案

```
启用 tavily 插件（专为 Agent 优化）
+ 或启用 perplexity 插件（深度调研）
+ web_fetch 抓取
```

### 🅳 隐私优先方案

```
自建 SearXNG 实例（完全自控）
+ web_fetch 抓取
```

---

## 八、配置示例

### 启用 DuckDuckGo 搜索（最简单）

```json
{
  "plugins": {
    "entries": {
      "duckduckgo": {
        "enabled": true
      }
    }
  }
}
```

### 启用 Brave 搜索

```json
{
  "plugins": {
    "entries": {
      "brave": {
        "enabled": true,
        "config": {
          "apiKey": "你的BraveAPIKey"
        }
      }
    }
  }
}
```

### 更新 Moonshot/Kimi API Key

```json
{
  "plugins": {
    "entries": {
      "moonshot": {
        "enabled": true,
        "config": {
          "webSearch": {
            "apiKey": "sk-新的Key"
          }
        }
      }
    }
  }
}
```

---

## 九、工具选取策略指南

当 Agent 面对用户请求时，按以下优先级选择工具：

1. **文件/内容操作**（本地的、不需要联网的）→ read / write / edit
2. **实时/联网信息** → web_search / web_fetch（如搜索可用）/ browser
3. **飞书办公** → feishu_* 系列工具
4. **定时/后台任务** → cron + sessions_spawn 子 Agent
5. **媒体创作** → image_generate / video_generate / tts
6. **复杂多步任务** → taskflow 持久化编排
7. **Git 操作** → git-commit skill
8. **数据库/BI** → metabase-query skill

---

> 本文档持续更新。可查看 `ai/tools/search-options` 获取搜索插件详细对比。


