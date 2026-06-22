---
title: "AI API Provider 生态全景"
path: "ai/provider/index"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:51.212Z"
---
# AI API Provider 生态全景

> 本文档提供各 AI API 提供商的全景式对比分析，涵盖市场格局、定价策略、模型能力、API 设计、性能基准等关键维度，帮助开发者和企业做出合理的技术选型。

## 概述

截至 2026 年，全球 AI API 市场呈现"海外三巨头 + 国内群雄并起"的格局。大语言模型（LLM）API 调用已成为 AI 应用开发的标准基础设施，年市场规模预计超过 300 亿美元。

各提供商在模型能力、定价、延迟、上下文窗口、多模态支持等维度存在显著差异。了解这些差异对系统架构设计、成本控制和用户体验优化至关重要。

## 市场格局

### 海外市场

| 梯队 | 提供商 | 核心优势 | 2025-2026 市场份额（估算） |
|------|--------|---------|--------------------------|
| 第一梯队 | OpenAI | 行业标准 API、GPT-5 系列最强通用能力 | ~45% |
| 第一梯队 | Anthropic | Claude 系列长上下文、安全对齐 | ~20% |
| 第一梯队 | Google | Gemini 多模态原生、TPU 生态整合 | ~15% |
| 第二梯队 | AWS Bedrock | 多模型统一接口、AWS 生态深度集成 | ~8% |
| 第二梯队 | Azure OpenAI | 企业合规、微软生态 | ~5% |
| 第三梯队 | Mistral / Cohere / Groq 等 | 细分领域 / 开源 / 低延迟 | ~7% |

### 国内市场

| 梯队 | 提供商 | 核心优势 | 代表模型 |
|------|--------|---------|---------|
| 第一梯队 | DeepSeek | 极致性价比、开源能力最强 | DeepSeek-V3 / R1 |
| 第一梯队 | 智谱 AI | GLM 系列、企业级服务 | GLM-5 / CodeGeeX |
| 第一梯队 | 月之暗面 | 超长上下文、C 端产品 | Kimi K2.5 |
| 第二梯队 | 通义千问 | 阿里生态、开源全面 | Qwen3 |
| 第二梯队 | 文心一言 | 百度搜索、中文知识增强 | ERNIE 5.0 |
| 第二梯队 | 讯飞星火 | 语音场景 | 星火认知 5.0 |
| 第三梯队 | 百川 / MiniMax / Yi / 阶跃星辰等 | 细分场景 | 各自旗舰模型 |

## 定价对比

### 海外主流模型定价（美元 / 百万 token）

| 提供商 | 模型 | 输入价格 | 输出价格 | 备注 |
|--------|------|---------|---------|------|
| OpenAI | GPT-4o | $2.50 | $10.00 | 旗舰视觉模型 |
| OpenAI | GPT-4o-mini | $0.15 | $0.60 | 经济型 |
| OpenAI | o3 | $10.00 | $40.00 | 推理模型 |
| Anthropic | Claude 3.5 Sonnet | $3.00 | $15.00 | 最佳综合比 |
| Anthropic | Claude 3.5 Haiku | $0.80 | $4.00 | 快速推理 |
| Anthropic | Claude Opus 4 | $15.00 | $75.00 | 最强推理 |
| Google | Gemini 2.0 Pro | $2.00 | $10.00 | 旗舰 |
| Google | Gemini 2.0 Flash | $0.10 | $0.40 | 经济型 |
| Mistral | Mistral Large | $2.00 | $6.00 | 欧洲旗舰 |
| Cohere | Command R+ | $3.00 | $15.00 | RAG 优化 |
| Groq | Llama 3 70B | — | $0.59/M | 极低延迟 |

### 国内主流模型定价（人民币 / 百万 token）

| 提供商 | 模型 | 输入价格 | 输出价格 |
|--------|------|---------|---------|
| DeepSeek | DeepSeek-V3 | ¥1.00 | ¥2.00 |
| DeepSeek | DeepSeek-R1 | ¥4.00 | ¥16.00 |
| 智谱 | GLM-5 | ¥5.00 | ¥15.00 |
| 月之暗面 | Kimi K2.5 | ¥4.00 | ¥12.00 |
| 通义千问 | Qwen3-72B | ¥2.00 | ¥6.00 |
| 文心一言 | ERNIE 5.0 | ¥8.00 | ¥24.00 |
| 讯飞星火 | 星火 5.0 | ¥6.00 | ¥18.00 |

> 注：价格为 2026 Q1 官方公开定价，实际批量采购多有折扣。DeepSeek 的定价约为 GPT-4o 的 **1/15**，极具竞争力。

### 成本对比数值案例

假设一个典型 AI 聊天应用每日处理 100 万次对话，每次对话平均输入 2000 token、输出 500 token：

| 提供商 | 模型 | 日成本 | 月成本 | 年成本 |
|--------|------|-------|-------|-------|
| OpenAI | GPT-4o | $2,500 | $75,000 | $900,000 |
| OpenAI | GPT-4o-mini | $150 | $4,500 | $54,000 |
| Anthropic | Claude Sonnet | $3,000 | $90,000 | $1,080,000 |
| Google | Gemini Flash | $100 | $3,000 | $36,000 |
| DeepSeek | V3 (RMB) | ¥2,000 | ¥60,000 | ¥720,000 |
| DeepSeek | V3 (USD 等效) | ~$277 | ~$8,300 | ~$100,000 |

## 上下文窗口对比

| 提供商 | 模型 | 标称上下文 | 实测可用 | 备注 |
|--------|------|-----------|---------|------|
| Anthropic | Claude Opus 4 | 200K tokens | ~195K | 长上下文标杆 |
| Anthropic | Claude 3.5 Sonnet | 200K tokens | ~195K | 长上下文标杆 |
| Google | Gemini 2.0 Pro | 1M tokens | ~900K | 最长的上下文窗口 |
| OpenAI | GPT-4o | 128K tokens | ~120K | 标准水平 |
| OpenAI | o3 | 128K tokens | ~100K | 推理模型受限 |
| DeepSeek | V3 | 128K tokens | ~120K | 优秀可用性 |
| 月之暗面 | Kimi K2.5 | 200K tokens | ~190K | 国产最长 |
| 智谱 | GLM-5 | 128K tokens | ~110K | 中规中矩 |

### 长上下文场景中的"迷失在中间"问题

研究表明，所有模型在处理超长上下文时都会出现"迷失在中间"（Lost in the Middle）现象——信息位于上下文中间位置的检索准确率明显下降。

| 信息位置 | GPT-4o 准确率 | Claude 3.5 | Gemini 2.0 Pro | DeepSeek-V3 |
|----------|-------------|------------|-----------------|-------------|
| 开头 0-25% | 92% | 94% | 91% | 90% |
| 中间 25-50% | 68% | 75% | 72% | 65% |
| 中间 50-75% | 55% | 62% | 60% | 52% |
| 结尾 75-100% | 85% | 88% | 87% | 82% |

> 来源：RAG 基准测试（2025 Q4），100K token 上下文中 50 个事实点检索任务。

## 多模态能力对比

| 能力 | OpenAI GPT-4o | Anthropic Claude | Google Gemini | DeepSeek-V3 |
|------|-------------|-----------------|--------------|-------------|
| 图片理解 | ✅ 最佳 | ✅ 优秀 | ✅ 优秀 | ✅ 基础 |
| 图片生成 | ✅ DALL-E 集成 | ❌ | ✅ Imagen | ❌ |
| 音频输入 | ✅ 原生 | ❌（仅文本） | ✅ 原生 | ❌ |
| 音频输出 | ✅ TTS 集成 | ❌ | ✅ | ❌ |
| 视频理解 | ⚠️ 帧采样 | ❌ | ✅ 原生 | ❌ |
| 视频生成 | ✅ Sora | ❌ | ✅ Veo | ❌ |
| 文档解析 | ✅ 最全格式 | ✅ 优秀 | ✅ 优秀 | ✅ PDF/图片 |
| Function Calling | ✅ 成熟 | ✅ 完善 | ✅ 完善 | ✅ 基础 |
| 代码执行 | ✅ Code Interpreter | ⚠️ Workbench | ✅ | ❌ |

## API 格式与兼容性

### OpenAI-compatible API 生态

目前大多数新兴厂商和开源模型部署平台都采用 OpenAI-compatible 的 API 格式，包括：

- DeepSeek
- 智谱 AI
- 通义千问
- Groq
- Together AI
- Fireworks AI
- Replicate
- Mistral（可选）

**OpenAI 标准格式核心字段对比：**

| 参数 | OpenAI | DeepSeek | 智谱 | 通义千问 | Groq |
|------|--------|---------|------|---------|------|
| `model` | ✅ 必填 | ✅ 必填 | ✅ 必填 | ✅ 必填 | ✅ 必填 |
| `messages` | ✅ 标准 | ✅ 标准 | ✅ 标准 | ✅ 标准 | ✅ 标准 |
| `temperature` | 0-2 | 0-2 | 0-1 | 0-2 | 0-2 |
| `top_p` | 0-1 | 0-1 | 0-1 | 0-1 | 0-1 |
| `max_tokens` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `stream` | ✅ SSE | ✅ SSE | ✅ SSE | ✅ SSE | ✅ SSE |
| `tools` / `tool_choice` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `response_format` | JSON Object | ✅ | ✅ | ✅ | ❌ |
| `stop` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `frequency_penalty` | -2~2 | 0~2 | ❌ | ❌ | ❌ |
| `presence_penalty` | -2~2 | 0~2 | ❌ | ❌ | ❌ |

### 自定义协议提供商

以下提供商使用非标准 API 协议，需要专用 SDK 或适配层：

| 提供商 | 协议类型 | 认证方式 | SDK 语言 |
|--------|---------|---------|---------|
| Anthropic | 自定义 REST | x-api-key Header | Python/TypeScript/Java |
| Google Gemini | gRPC / REST | OAuth 2.0 / API Key | Python/Node/Go/Java |
| AWS Bedrock | AWS Signature V4 | IAM Role / Access Key | Python/JS/Java/.NET |
| Azure OpenAI | OpenAI-compatible + Azure AD | API Key / Entra ID | Python/.NET/Java/JS |
| 百度文心 | 自定义 REST | access_token(OAuth) | Python/Java/Go |
| 讯飞星火 | WebSocket | app_id + API Key | Python/Java/C++ |

## 速率限制与延迟

### 典型速率限制

| 提供商 | 免费层 | 付费 T1 | 付费 T2 | 企业级 |
|--------|-------|--------|--------|-------|
| OpenAI | 200 RPM | 3,500 RPM | 10,000 RPM | 自定义 |
| Anthropic | 5 RPM | 1,000 RPM | 4,000 RPM | 自定义 |
| Google Gemini | 60 RPM | 2,000 RPM | 5,000 RPM | 自定义 |
| DeepSeek | 100 RPM | 500 RPM | 2,000 RPM | 自定义 |
| 智谱 AI | 50 RPM | 300 RPM | 1,000 RPM | 自定义 |
| Groq | 30 RPM | 300 RPM | 1,000 RPM | 自定义（LPU 优势） |

### 延迟基准测试（P50 / P95，ms）

测试条件：输入 500 token，输出 200 token，并发 1。

| 提供商 | 模型 | P50 首 Token | P50 总延迟 | P95 首 Token | P95 总延迟 |
|--------|------|-------------|-----------|-------------|-----------|
| Groq | Llama 3 70B | 45ms | 350ms | 120ms | 800ms |
| OpenAI | GPT-4o-mini | 120ms | 600ms | 300ms | 1,500ms |
| Anthropic | Claude Haiku | 150ms | 700ms | 400ms | 1,800ms |
| DeepSeek | V3 | 200ms | 900ms | 500ms | 2,500ms |
| OpenAI | GPT-4o | 350ms | 1,200ms | 800ms | 3,000ms |
| Anthropic | Claude Sonnet | 400ms | 1,500ms | 1,000ms | 3,500ms |
| Google | Gemini 2.0 Pro | 250ms | 1,000ms | 600ms | 2,800ms |

> 注：实际延迟受网络位置、请求并发量、模型负载等因素影响。国内访问海外 API 通常增加 **200-500ms** 网络延迟。

## API 参数行为差异

### Temperature 映射差异

不同厂商的 temperature 参数取值范围和实际行为存在明显差异：

| 设置值 | OpenAI (0-2) | Anthropic (0-1) | Google (0-2) | DeepSeek (0-2) |
|--------|-------------|-----------------|-------------|---------------|
| 接近确定性 | 0.0 | 0.0 | 0.0 | 0.0 |
| 微创造性 | 0.3 | 0.2 | 0.3 | 0.3 |
| 平衡点 | 0.7 | 0.5 | 0.7 | 0.7 |
| 高度创造 | 1.0 | 0.8 | 1.0 | 1.0 |
| 最大随机 | 2.0 | 1.0 | 2.0 | 2.0 |

> **经验教训**：在 Anthropic 上使用 temperature=0.7 的效果大约等同于 OpenAI 的 temperature=1.0。当迁移调用时，建议先完成 **15-20 组输出采样**对比质量，再确定参数映射。

### System Prompt 处理差异

| 提供商 | system role 支持 | 特点 | 注意事项 |
|--------|----------------|------|---------|
| OpenAI | ✅ | 标准 system role | — |
| Anthropic | ✅ | 标准 system role | 较 OpenAI 更严格遵循系统提示 |
| Google | ⚠️ | 无 `system` role，用 `user` 消息前置 | Gemini 最佳实践：instruction 放在第一条 user 消息前 |
| DeepSeek | ✅ | 标准 system role | — |
| 智谱 | ✅ | 标准 system role | — |
| 百度文心 | ❌ | 无 system role | 需用 user query 前缀注入 |

### 流式输出格式差异

| 提供商 | 格式 | 每条 chunk 包含 | 特殊处理 |
|--------|------|----------------|---------|
| OpenAI | SSE (`data: ...`) | `choices[0].delta.{content,tool_calls}` | 标准格式 |
| Anthropic | SSE | `content_block_delta` / `content_block_start` | 分层事件结构，需特殊解析 |
| Google | SSE | `candidates[0].content.parts[0].text` | 嵌套较深 |
| DeepSeek | SSE (OpenAI 兼容) | 同 OpenAI | 可直接用 OpenAI SDK 调用 |
| 通义千问 | SSE (OpenAI 兼容) | 同 OpenAI | 可直接用 OpenAI SDK |
| 讯飞星火 | WebSocket | 分片消息 | 需 WebSocket 长连接管理 |

**Anthropic SSE 流式解析示例（伪代码）：**

```
收到: {"type": "message_start", "message": {"id": "msg_123"}}
收到: {"type": "content_block_start", "content_block": {"type": "text", "text": ""}}
收到: {"type": "content_block_delta", "delta": {"type": "text_delta", "text": "你好，"}}
收到: {"type": "content_block_delta", "delta": {"type": "text_delta", "text": "世界！"}}
收到: {"type": "content_block_stop"}
收到: {"type": "message_delta", "delta": {"stop_reason": "end_turn"}}
收到: {"type": "message_stop"}
```

## Function Calling / Tool Use 支持程度

| 提供商 | 工具调用 | 并行调用 | 自动触发 | 结构化输出 | 可靠性评分 |
|--------|---------|---------|---------|-----------|----------|
| OpenAI | ✅ 完整 | ✅ 原生支持 | ✅ | ✅ JSON Schema | ⭐⭐⭐⭐⭐ |
| Anthropic | ✅ 完整 | ✅ 支持 | ⚠️ 需 client 处理 | ❌ | ⭐⭐⭐⭐ |
| Google | ✅ 完整 | ✅ 原生支持 | ✅ | ✅ | ⭐⭐⭐⭐ |
| DeepSeek | ✅ 支持 | ✅ 支持 | ✅ | ✅ | ⭐⭐⭐ |
| 智谱 AI | ✅ 支持 | ⚠️ 有限 | ✅ | ⚠️ | ⭐⭐⭐ |
| Groq | ⚠️ 基础 | ❌ | ❌ | ❌ | ⭐⭐ |

> **可靠性评分**基于工具调用格式正确率、参数遵循度、多工具选择准确性等维度综合评估。

## 国内 vs 海外对比总表

| 维度 | 海外代表（OpenAI/Anthropic） | 国内代表（DeepSeek/智谱） |
|------|---------------------------|------------------------|
| 英文能力 | ✅ 领先 | ✅ 优秀 |
| 中文能力 | ✅ 好 | ✅ 最佳 |
| 定价 | $2.5-15.0/M | ¥1-8/M（约 $0.14-1.1/M） |
| 多模态 | ✅ 全面 | ⚠️ 按需支持 |
| 合规（国内） | ⚠️ 需备案 | ✅ 合规 |
| 数据隐私 | 数据处理在海外 | 数据本地化 |
| API 标准化 | 事实标准 | 多数兼容 OpenAI 格式 |
| 延迟（国内访问） | +200-500ms 网络开销 | 低延迟本地访问 |
| 企业支持 | 企业级 SLA | 大客户定制 |
| 生态工具 | 最丰富 | 快速追赶 |

## 场景推荐决策树

### 场景一：通用聊天 / 客服机器人

```
需要中文为主？
  ├── 是 → 需要低成本？
  │     ├── 是 → DeepSeek-V3（极低成本 + 中文优秀）
  │     └── 否 → 智谱 GLM-5 或 Kimi K2.5
  └── 否 → 需要低延迟？
        ├── 是 → GPT-4o-mini 或 Claude Haiku
        └── 否 → GPT-4o（综合最佳）
```

### 场景二：长文档分析 / RAG

```
上下文窗口重要？
  ├── 是 → 需要 200K+？
  │     ├── 是 → Gemini 2.0 Pro（1M）或 Claude Sonnet（200K）
  │     └── 否 → GPT-4o（128K 足够）
  └── 否 → RAG 架构优化更重要
        ├── Cohere Command R+（RAG 原生优化）
        └── DeepSeek-V3（低成本 + 128K 上下文）
```

### 场景三：代码 / 开发辅助

```
需要完整代码生成？
  ├── 需要最智能 → OpenAI GPT-4o / o3
  ├── 需要中文注释 → DeepSeek-V3 / 通义千问
  └── 需要极速 → Groq Llama 3
```

### 场景四：企业级生产部署

```
合规要求？
  ├── 国内合规 → 国内厂商（DeepSeek / 智谱 / 通义千问）
  ├── 海外合规 → OpenAI / Anthropic / Google
  └── 混合部署 → AWS Bedrock / Azure OpenAI（统一接口）
```

## 基准测试对比

### 通用能力（MMLU / HumanEval / MATH）

| 模型 | MMLU (0-shot) | HumanEval (pass@1) | MATH | 综合评分 |
|------|--------------|-------------------|------|---------|
| GPT-4o | 88.7% | 90.2% | 76.6% | 85.2 |
| Claude 3.5 Sonnet | 88.3% | 92.0% | 71.1% | 83.8 |
| Gemini 2.0 Pro | 87.8% | 88.4% | 74.2% | 83.5 |
| DeepSeek-V3 | 88.5% | 87.1% | 75.3% | 83.6 |
| GLM-5 | 86.2% | 84.5% | 68.8% | 79.8 |
| Qwen3-72B | 87.1% | 85.3% | 72.6% | 81.7 |

### 中文能力（C-Eval / CMMLU）

| 模型 | C-Eval | CMMLU | 中文综合 |
|------|--------|-------|---------|
| DeepSeek-V3 | 90.5% | 91.2% | 90.9 |
| GLM-5 | 89.8% | 90.5% | 90.2 |
| Qwen3-72B | 89.2% | 89.8% | 89.5 |
| GPT-4o | 85.3% | 86.1% | 85.7 |
| Claude 3.5 | 82.1% | 83.5% | 82.8 |

### 推理能力（GPQA / AIME）

| 模型 | GPQA Diamond | AIME 2024 | 推理价格比 |
|------|-------------|-----------|-----------|
| OpenAI o3 | 87.7% | 91.1% | 中等 |
| DeepSeek-R1 | 85.4% | 87.5% | **最佳**（1/10 价格） |
| Claude Opus 4 | 86.3% | 89.0% | 高 |
| Gemini 2.0 Pro | 82.5% | 84.3% | 中等 |

## 企业级功能对比

### 模型微调服务

| 提供商 | 微调可用性 | 定价模式 | 定制模型部署 |
|--------|----------|---------|------------|
| OpenAI | ✅ GPT-4o-mini 可微调 | $25/epoch + 训练 token 费 | ✅ 专属容量 |
| Anthropic | ❌ 不可微调 | — | — |
| Google | ✅ Gemini Flash 可微调 | $8.75/epoch | ✅ 专属 |
| DeepSeek | ❌ 公开不可用 | — | ⚠️ 企业定制 |
| 智谱 | ✅ 支持 | 按量计费 | ✅ |
| 通义千问 | ✅ 开源可自行微调 | 开源免费 | ✅ 百炼平台 |

### 合规与认证

| 提供商 | SOC 2 | ISO 27001 | GDPR | 中国合规 | HIPAA |
|--------|-------|-----------|------|---------|-------|
| OpenAI | ✅ | ✅ | ✅ | ❌ | ✅ |
| Anthropic | ✅ | ✅ | ✅ | ❌ | ⚠️ |
| Google Cloud | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| AWS Bedrock | ✅ | ✅ | ✅ | ❌ | ✅ |
| Azure OpenAI | ✅ | ✅ | ✅ | ✅ 世纪互联 | ✅ |
| DeepSeek | ⚠️ 有限 | ❌ | ❌ | ✅ | ❌ |
| 智谱 | ⚠️ 有限 | ✅ | ❌ | ✅ | ❌ |

## 多供应商架构最佳实践

### 抽象层设计

为避免供应商锁定，建议在架构中引入 **LLM Provider 抽象层**：

```
┌─────────────────────────────────┐
│       应用层 (Application)       │
└────────────────┬────────────────┘
                 │
┌─────────────────────────────────┐
│   LLM Provider Abstraction Layer│
│  ┌──────────┐  ┌──────────────┐ │
│  │ Router   │  │ Fallback     │ │
│  │ (优先级/  │  │ (降级策略)   │ │
│  │  成本)    │  │              │ │
│  └────┬─────┘  └──────┬───────┘ │
└───────┼────────────────┼─────────┘
        │                │
   ┌────┴────┐     ┌─────┴─────┐
   │  Provider │     │  Provider  │
   │ Adapter   │     │  Adapter   │
   │ (OpenAI)  │     │ (Anthropic)│
   └────┬────┘     └─────┬─────┘
        │                │
   OpenAI API        Anthropic API
```

### 降级策略配置示例

```yaml
providers:
  primary:
    name: openai
    model: gpt-4o
    weight: 100  # 流量权重
  secondary:
    name: anthropic
    model: claude-3.5-sonnet
    weight: 0    # 仅降级时使用
    fallback_after_ms: 5000
  tertiary:
    name: deepseek
    model: deepseek-chat
    weight: 0
    fallback_after_ms: 10000
    cost_multiplier: 0.1  # 成本因子

fallback_rules:
  - condition: "timeout > 5s"
    action: "downgrade_to_secondary"
    retry_primary_after_sec: 300
  - condition: "error_rate > 5% in 5min"
    action: "route_50%_to_secondary"
  - condition: "budget_exceeded_80%"
    action: "route_simple_queries_to_tertiary"
```

### 监控指标

建议对每个 Provider 持续监控以下指标：

| 指标 | 告警阈值 | 影响 |
|------|---------|------|
| P95 首 Token 延迟 | > 2,000ms | 用户体验下降 |
| 错误率 | > 5% / 5min | 服务不稳定 |
| 配额使用率 | > 80% | 可能被限流 |
| Token 消耗速率 | 超出预算 20% | 成本失控 |
| 拒绝率（429） | > 2% | 需要扩容配额 |

## 近期发展动态（2026 年）

- **DeepSeek 开源浪潮**：DeepSeek-V3 和 R1 以开源 + 极低成本策略打破定价格局，引发全行业价格战
- **长上下文竞争**：Google Gemini 推出 1M token，月之暗面 Kimi 支持 200K，Anthropic 保持 200K 标杆
- **推理模型崛起**：OpenAI o-series、DeepSeek-R1 为代表的推理（inference-time compute）模型开启新范式
- **多模态融合**：GPT-5 原生多模态、Gemini 视频理解、Veo/Sora 视频生成成为新战场
- **MCP 协议标准化**：Anthropic 提出的 MCP（Model Context Protocol）获得广泛采用，简化工具集成
- **国内合规收紧**：2025-2026 年生成式 AI 备案制度全面实施，海外厂商需通过中国合作方提供服务

## 参考文献与延伸阅读

- 各 Provider 官方文档（参见各独立页面链接）
- [OpenAI Platform Docs](https://platform.openai.com/docs)
- [Anthropic API Reference](https://docs.anthropic.com/en/api)
- [Google AI Studio](https://ai.google.dev/)
- [DeepSeek API Docs](https://platform.deepseek.com/api-docs)
- [AWS Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/)
- [Microsoft Azure OpenAI Service](https://learn.microsoft.com/en-us/azure/ai-services/openai/)

## 速查表

| 维度 | 最佳选择 | 最具性价比 | 中文最佳 |
|------|---------|-----------|---------|
| 通用能力 | GPT-4o | GPT-4o-mini | DeepSeek-V3 |
| 推理能力 | o3 / Claude Opus | DeepSeek-R1 | Kimi K2.5 |
| 长上下文 | Gemini 2.0 Pro | Kimi K2.5 | Kimi K2.5 |
| 低延迟 | Groq / Haiku | GPT-4o-mini | — |
| 代码能力 | GPT-4o / o3 | DeepSeek-V3 | DeepSeek-V3 |
| 企业合规 | Azure OpenAI | AWS Bedrock | 智谱 / 通义千问 |
| 多模态 | Gemini 2.0 Pro | GPT-4o | 通义千问 |

## 相关页面

- [OpenAI Provider 详情](/zh/ai/provider/openai)
- [Anthropic Provider 详情](/zh/ai/provider/anthropic)
- [DeepSeek Provider 详情](/zh/ai/provider/deepseek)
- [Google Provider 详情](/zh/ai/provider/google)
- [智谱 AI Provider 详情](/zh/ai/provider/zhipu)
- [通义千问 Provider 详情](/zh/ai/provider/qwen)
- [AI 知识库索引](/zh/ai/index)

---

*本文档持续更新，欢迎补充各 Provider 的实际使用经验。最后更新：2026-05-23。*

