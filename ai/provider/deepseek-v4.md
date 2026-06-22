---
title: "DeepSeek V4 API 详解"
path: "ai/provider/deepseek-v4"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:35.729Z"
---
# DeepSeek V4 API 详解

> DeepSeek 于 2026 年 4 月 24 日正式发布 **DeepSeek-V4** 系列模型，包含 **DeepSeek-V4-Pro**（1.6T 总参 / 49B 激活）和 **DeepSeek-V4-Flash**（284B 总参 / 13B 激活）两个版本。V4 系列在推理能力、Agent 能力、超长上下文（1M）和成本效率方面均有重大突破，且完全开源（MIT 许可证）。
>
> 本文档基于 DeepSeek 官方 API 文档（2026-04-24 发布）整理，涵盖 V4 系列的新特性、API 变更、定价策略和迁移指南。

---

## 版本速览

| 特性 | V3 / R1 时代 | V4 时代（2026-04-24 起） |
|------|-------------|------------------------|
| 核心模型 | `deepseek-chat` (V3) / `deepseek-reasoner` (R1) | `deepseek-v4-pro` / `deepseek-v4-flash` |
| 上下文长度 | 64K | **1M（100 万 token）** |
| 总参数量 | 671B (V3) / 671B (R1) | **1.6T (Pro)** / **284B (Flash)** |
| 激活参数 | 37B | **49B (Pro)** / **13B (Flash)** |
| 推理模式 | R1 单独模型 | **双模型均支持 Thinking / Non-Thinking** |
| 价格（输入/输出） | ¥2–4 / ¥8–16 | **$0.14–1.74 / $0.28–3.48**（见定价章节） |
| 开源许可 | MIT | MIT |
| 旧模型状态 | 活跃 | `deepseek-chat` / `deepseek-reasoner` **2026-07-24 废弃** |

---

## 新模型架构

### DeepSeek-V4-Pro

- **总参数量**：1.6T（1.6 万亿）
- **激活参数**：49B（每次推理仅激活 49B，效率极高）
- **上下文窗口**：1M token（标准配置，非扩展模式）
- **定位**：对标 GPT-5.4、Claude Opus 4.7 等顶级闭源模型

**核心能力：**

- **Agentic Coding 开源 SOTA**：在代码 Agent 基准测试中领先所有开源模型
- **世界知识丰富**：在所有开源模型中领先，仅次于 Gemini-3.1-Pro
- **顶级推理能力**：数学/STEM/代码领域超越所有当前开源模型，与顶级闭源模型持平

### DeepSeek-V4-Flash

- **总参数量**：284B
- **激活参数**：13B
- **上下文窗口**：1M token
- **定位**：快速、高效、经济的日常选择

**核心能力：**

- **推理能力接近 Pro**：在简单任务上推理质量与 Pro 相当
- **Agent 任务持平**：简单 Agent 任务表现与 Pro 一致
- **响应更快、价格更低**：小激活参数量带来显著的速度和成本优势

### 架构创新：超长上下文效率

V4 系列引入了两大注意力机制创新，使 1M 上下文成为标准配置：

1. **Token-wise 压缩**：对注意力权重进行逐 token 压缩，减少显存占用
2. **DSA（DeepSeek Sparse Attention）**：DeepSeek 自研的稀疏注意力机制，在保持性能的同时大幅降低计算和内存成本

**效率对比**：V4 系列的长上下文推理效率达到世界领先水平，1M 上下文的计算和内存成本远低于同类模型。

---

## API 格式与迁移

### 基础 URL

| API 格式 | 基础 URL |
|---------|---------|
| OpenAI ChatCompletions | `https://api.deepseek.com` |
| Anthropic Messages | `https://api.deepseek.com/anthropic` |

### 模型名称映射

| 新模型名 | 旧模型别名 | 说明 |
|---------|----------|------|
| `deepseek-v4-pro` | — | 旗舰模型，最强推理 |
| `deepseek-v4-flash` | `deepseek-chat`（非思考模式）<br>`deepseek-reasoner`（思考模式） | 高效模型，默认启用思考模式 |

> ⚠️ **重要**：`deepseek-chat` 和 `deepseek-reasoner` 将于 **2026-07-24 15:59 UTC** 正式废弃。目前它们分别映射到 `deepseek-v4-flash` 的非思考模式和思考模式。

### 迁移指南

**旧代码（V3/R1 时代）：**

```python
from openai import OpenAI

client = OpenAI(
    api_key="your-api-key",
    base_url="https://api.deepseek.com/v1"
)

# 通用对话
response = client.chat.completions.create(
    model="deepseek-chat",  # ❌ 即将废弃
    messages=[{"role": "user", "content": "Hello"}]
)

# 推理任务
response = client.chat.completions.create(
    model="deepseek-reasoner",  # ❌ 即将废弃
    messages=[{"role": "user", "content": "解方程"}]
)
```

**新代码（V4 时代）：**

```python
from openai import OpenAI

client = OpenAI(
    api_key="your-api-key",
    base_url="https://api.deepseek.com"  # ✅ 保持不变
)

# 通用对话（非思考模式）
response = client.chat.completions.create(
    model="deepseek-v4-flash",
    messages=[{"role": "user", "content": "Hello"}],
    extra_body={"thinking": {"type": "disabled"}}  # 显式关闭思考
)

# 推理任务（思考模式，默认开启）
response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": "解方程"}],
    reasoning_effort="high",
    extra_body={"thinking": {"type": "enabled"}}
)
```

**迁移要点：**

1. **base_url 不变**：继续使用 `https://api.deepseek.com`
2. **模型名更新**：`deepseek-chat` → `deepseek-v4-flash`（非思考）/ `deepseek-v4-pro`
3. **思考模式统一**：不再区分 "chat" 和 "reasoner" 模型，通过 `thinking` 参数控制
4. **R1 思维链标签变更**：V4 使用 `reasoning_content` 字段返回思维链，不再使用 `\n<think>...\n</think>` 标签

---

## 思考模式（Thinking Mode）

V4 系列的两个模型均支持思考模式，且默认启用。在思考模式下，模型会在输出最终答案前先输出推理过程（Chain-of-Thought）。

### 控制参数

| 控制项 | OpenAI 格式 | Anthropic 格式 | 默认值 |
|-------|------------|---------------|--------|
| 思考开关 | `extra_body={"thinking": {"type": "enabled/disabled"}}` | `thinking: {type: "enabled"}` | **enabled** |
| 思考强度 | `reasoning_effort: "high/max"` | `output_config: {effort: "high/max"}` | high |

> 注意：`low` 和 `medium` 映射为 `high`，`xhigh` 映射为 `max`。

### 思考模式下的输出结构

在思考模式下，API 返回的 `message` 对象包含两个同级字段：

- **`content`**：最终答案
- **`reasoning_content`**：思维链内容（推理过程）

```python
response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": "9.11 和 9.8 哪个大？"}],
    reasoning_effort="high",
    extra_body={"thinking": {"type": "enabled"}}
)

reasoning = response.choices[0].message.reasoning_content  # 思维链
answer = response.choices[0].message.content               # 最终答案
```

### 多轮对话中的思维链处理

**无工具调用的对话：**

- 中间轮次的 `reasoning_content` **不需要**参与上下文拼接
- 如果传给 API，会被自动忽略

```python
# Turn 1
messages = [{"role": "user", "content": "9.11 和 9.8 哪个大？"}]
response = client.chat.completions.create(...)

# Turn 2
messages.append(response.choices[0].message)  # 包含 reasoning_content，但 API 会忽略
messages.append({"role": "user", "content": "strawberry 里有几个 r？"})
response = client.chat.completions.create(...)
```

**有工具调用的对话：**

- 中间轮次的 `reasoning_content` **必须**完整传回 API
- 否则返回 **400 错误**

```python
# 工具调用场景下，必须保留 reasoning_content
messages.append({
    "role": "assistant",
    "content": response.choices[0].message.content,
    "reasoning_content": response.choices[0].message.reasoning_content,
    "tool_calls": response.choices[0].message.tool_calls,
})
```

### 思考模式的限制

思考模式下不支持以下参数（设置后不会报错，但无效果）：

- `temperature`
- `top_p`
- `presence_penalty`
- `frequency_penalty`

---

## 工具调用（Tool Calls）

### 基础用法（非思考模式）

```python
from openai import OpenAI

client = OpenAI(api_key="<your api key>", base_url="https://api.deepseek.com")

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的天气",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {"type": "string", "description": "城市名称"}
                },
                "required": ["location"]
            }
        }
    }
]

messages = [{"role": "user", "content": "杭州天气怎么样？"}]
response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=messages,
    tools=tools
)
```

### 思考模式下的工具调用

从 V3.2 开始，API 支持在思考模式下进行工具调用。模型会在输出最终答案前进行多轮推理和工具调用。

**关键规则：**

- 工具调用轮次的 `reasoning_content` 必须在后续所有请求中完整传回
- 可以直接追加 `response.choices[0].message` 到 messages 列表（包含所有必要字段）

```python
def run_turn(messages):
    while True:
        response = client.chat.completions.create(
            model="deepseek-v4-pro",
            messages=messages,
            tools=tools,
            reasoning_effort="high",
            extra_body={"thinking": {"type": "enabled"}}
        )
        messages.append(response.choices[0].message)
        
        if not response.choices[0].message.tool_calls:
            break  # 无工具调用，得到最终答案
        
        # 执行工具并传回结果
        for tool in response.choices[0].message.tool_calls:
            result = execute_tool(tool.function.name, json.loads(tool.function.arguments))
            messages.append({
                "role": "tool",
                "tool_call_id": tool.id,
                "content": result
            })
```

### Strict 模式（Beta）

Strict 模式下，模型严格遵循 Function 的 JSON Schema 格式输出工具调用参数。

**启用方式：**

1. 使用 `base_url="https://api.deepseek.com/beta"`
2. 所有 function 设置 `"strict": true`
3. 设置 `"additionalProperties": false`

**支持的 JSON Schema 类型：**

- `object`、`string`、`number`、`integer`、`boolean`、`array`
- `enum`、`anyOf`
- `$ref` / `$def`（模块化定义）

**支持的 string 格式：**

- `email`、`hostname`、`ipv4`、`ipv6`、`uuid`
- `pattern`（正则表达式约束）

**不支持的参数：**

- `minLength`、`maxLength`（string）
- `minItems`、`maxItems`（array）

---

## JSON 输出

V4 系列支持结构化 JSON 输出，通过 `response_format` 控制：

```python
import json
from openai import OpenAI

client = OpenAI(api_key="<your api key>", base_url="https://api.deepseek.com")

response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[
        {"role": "system", "content": "解析用户提供的考试文本，提取 question 和 answer，以 JSON 格式输出。"},
        {"role": "user", "content": "世界上最长的河流是什么？尼罗河。"}
    ],
    response_format={"type": "json_object"}
)

result = json.loads(response.choices[0].message.content)
# {"question": "世界上最长的河流是什么？", "answer": "尼罗河"}
```

---

## 上下文缓存（Context Caching）

DeepSeek API 的上下文缓存技术对所有用户**默认启用**，无需修改代码即可受益。

### 工作原理

- 每个请求会自动构建磁盘缓存
- 后续请求如果与之前请求有重叠前缀，重叠部分从缓存读取（"cache hit"）
- 缓存命中价格仅为原价的 **1/10**

### 缓存持久化规则

1. **请求边界持久化**：每个请求在用户输入末尾和模型输出末尾产生两个缓存前缀单元
2. **公共前缀检测**：系统检测到多个请求的公共前缀后，将其持久化为独立缓存单元
3. **固定间隔持久化**：长输入/长输出在固定 token 间隔处切分缓存单元

### 缓存命中示例

**示例 1：多轮对话**

```
Round 1: [system] + [user: "中国首都是哪里？"]
Round 2: [system] + [user: "中国首都是哪里？"] + [assistant: "北京"] + [user: "美国首都是哪里？"]
         └────────────────────────────────────┘
                        缓存命中
```

**示例 2：长文本问答**

```
Request 1: [system: "你是金融分析师..."] + [user: "<财报内容>\n总结关键信息"]
Request 2: [system: "你是金融分析师..."] + [user: "<财报内容>\n分析盈利能力"]
            └────────────────────────────────────┘
                        首次不命中，但系统会识别公共前缀并持久化

Request 3: [system: "你是金融分析师..."] + [user: "<财报内容>\n分析营收费用比"]
            └────────────────────────────────────┘
                        缓存命中（已持久化）
```

### 检查缓存状态

API 响应的 `usage` 字段包含缓存信息：

```json
{
  "usage": {
    "prompt_tokens": 1000,
    "completion_tokens": 200,
    "prompt_cache_hit_tokens": 800,
    "prompt_cache_miss_tokens": 200
  }
}
```

---

## 定价策略

### 当前价格（2026-04-26 起）

| 项目 | deepseek-v4-flash | deepseek-v4-pro |
|------|-------------------|-----------------|
| **1M 输入 token（缓存命中）** | $0.0028 | $0.003625 |
| **1M 输入 token（缓存未命中）** | $0.14 | $0.435 |
| **1M 输出 token** | $0.28 | $0.87 |
| **上下文长度** | 1M | 1M |
| **最大输出长度** | 384K | 384K |
| **并发限制** | 2500 | 500 |

> 注：
> 1. 缓存命中价格为发布价的 1/10（2026-04-26 12:15 UTC 生效）
> 2. `deepseek-v4-pro` 当前享受 75% 折扣，折扣期至 **2026-05-31 15:59 UTC**，之后恢复原价（输入 $1.74/M，输出 $3.48/M）
> 3. 价格单位为美元

### 功能支持对比

| 功能 | deepseek-v4-flash | deepseek-v4-pro |
|------|-------------------|-----------------|
| JSON 输出 | ✅ | ✅ |
| 工具调用 | ✅ | ✅ |
| Chat Prefix Completion（Beta） | ✅ | ✅ |
| FIM Completion（Beta） | ✅（仅非思考模式） | ✅（仅非思考模式） |
| 思考模式 | ✅ | ✅ |
| 上下文缓存 | ✅ | ✅ |

### 与其他模型的成本对比

假设一个典型任务：2000 输入 token + 500 输出 token：

| 模型 | 单次成本 | 100 万次调用成本 |
|------|---------|-----------------|
| DeepSeek-V4-Flash | ~$0.00021 | ~$210 |
| DeepSeek-V4-Pro（折扣期） | ~$0.00065 | ~$650 |
| DeepSeek-V4-Pro（原价） | ~$2.61 | ~$2,610 |
| GPT-5.4 | ~$5.00 | ~$5,000 |
| Claude Opus 4.7 | ~$8.00 | ~$8,000 |

**结论**：即使在 Pro 原价下，DeepSeek-V4 的成本仍显著低于同级别的闭源模型。

---

## Agent 集成

DeepSeek-V4 针对 Agent 能力进行了专门优化，已与主流 AI 工具无缝集成。

### Claude Code

```bash
# 配置环境变量
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=<your DeepSeek API Key>
export ANTHROPIC_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-v4-flash
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash
export CLAUDE_CODE_EFFORT_LEVEL=max

# 启动
cd /path/to/project
claude
```

### OpenCode

1. 执行 `opencode` 命令
2. 输入 `/connect`，选择 `deepseek`
3. 输入 DeepSeek API Key
4. 选择 `DeepSeek-V4-Pro` 模型

### OpenClaw

```bash
# 安装
curl -fsSL https://openclaw.ai/install.sh | bash

# 配置
openclaw onboard --install-daemon
# → 选择 QuickStart → 选择 DeepSeek → 输入 API Key → 输入模型名 deepseek-v4-pro
```

---

## Anthropic API 兼容

DeepSeek API 新增 Anthropic API 格式支持，base_url 为 `https://api.deepseek.com/anthropic`。

### 模型映射

| Anthropic 模型前缀 | 映射到 DeepSeek |
|-------------------|----------------|
| `claude-opus-*` | `deepseek-v4-pro` |
| `claude-haiku-*` / `claude-sonnet-*` | `deepseek-v4-flash` |

> 传入不支持的模型名时，后端自动映射到 `deepseek-v4-flash`。

### 兼容性详情

**完全支持的字段：**

- `max_tokens`、`stop_sequences`、`stream`、`system`、`temperature`（范围 [0.0, 2.0]）
- `top_p`、`thinking`（`budget_tokens` 被忽略）
- `tools`（`name`、`input_schema`、`description`）
- `tool_choice`（`none`、`auto`、`any`、`tool`）
- 消息 `content`（string / text array / thinking / tool_use / tool_result）

**不支持的字段：**

- `anthropic-beta`、`anthropic-version`、`top_k`、`container`、`mcp_servers`
- `cache_control`、`citations`、`image`、`document`、`search_result`
- `redacted_thinking`、`code_execution_tool_result`、`mcp_tool_use` / `mcp_tool_result`
- `container_upload`

---

## 速率限制

| 层级 | 并发数 | 说明 |
|------|--------|------|
| deepseek-v4-flash | 2500 | 高并发，适合大规模应用 |
| deepseek-v4-pro | 500 | 旗舰模型，并发相对较低 |

更多速率限制详情参考 [Rate Limit & Isolation](https://api-docs.deepseek.com/quick_start/rate_limit)。

---

## 关键变更总结

### 从 V3/R1 迁移到 V4 的检查清单

- [ ] 将 `model="deepseek-chat"` 改为 `model="deepseek-v4-flash"`（非思考模式）
- [ ] 将 `model="deepseek-reasoner"` 改为 `model="deepseek-v4-pro"` 或 `deepseek-v4-flash`（思考模式）
- [ ] 使用 `thinking` 参数控制思考模式，不再区分 chat/reasoner 模型
- [ ] 使用 `reasoning_content` 字段获取思维链（替代 `\n<think>...\n</think>`）
- [ ] 检查多轮对话中 `reasoning_content` 的传递规则（工具调用场景必须传回）
- [ ] 确认 `base_url` 无需变更（仍为 `https://api.deepseek.com`）
- [ ] 更新价格估算（美元计价，注意折扣期截止日期 2026-05-31）
- [ ] 利用上下文缓存降低长文本场景成本

---

## 参考链接

- [DeepSeek V4 官方发布公告](https://api-docs.deepseek.com/news/news260424)
- [DeepSeek API 文档首页](https://api-docs.deepseek.com/)
- [思考模式指南](https://api-docs.deepseek.com/guides/thinking_mode)
- [工具调用指南](https://api-docs.deepseek.com/guides/tool_calls)
- [JSON 输出指南](https://api-docs.deepseek.com/guides/json_mode)
- [上下文缓存指南](https://api-docs.deepseek.com/guides/kv_cache)
- [定价页面](https://api-docs.deepseek.com/quick_start/pricing)
- [Agent 集成指南](https://api-docs.deepseek.com/guides/coding_agents)
- [Anthropic API 兼容指南](https://api-docs.deepseek.com/guides/anthropic_api)
- [V4 技术报告](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/main/DeepSeek_V4.pdf)
- [Hugging Face 开源权重](https://huggingface.co/collections/deepseek-ai/deepseek-v4)

---

> 本文档最后更新：2026-05-27
>
> 参见：[AI Provider 生态全景](/zh/ai/provider/index) | [DeepSeek 系列模型](/zh/ai/models/deepseek)

