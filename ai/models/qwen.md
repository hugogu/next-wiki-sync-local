---
title: "Qwen 系列：从通义千问到开源最强"
path: "ai/models/qwen"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:36.854Z"
---
# Qwen 系列：从通义千问到开源最强

## 概述

Qwen（通义千问）是阿里巴巴集团旗下阿里云智能推出的开源大语言模型系列。自 2023 年首次发布以来，Qwen 系列经历了 Qwen → Qwen1.5 → Qwen2 → Qwen2.5 的快速迭代，在数学推理、代码生成、多模态理解等多项能力上达到甚至超越同规模闭源模型的水平，是目前开源社区活跃度最高、生态最完善的中文大模型系列之一。

Qwen 系列的核心定位是**开源且全能**——阿里云坚持 Qwen 全系列开源（包括模型权重、推理代码和训练框架），同时覆盖语言、视觉、代码、音频、数学等多个领域，形成了完整的模型矩阵。

### 关键里程碑

| 时间 | 版本 | 关键特性 |
|------|------|---------|
| 2023-08 | Qwen (v1) | 7B/14B 双尺寸，首个开源版本 |
| 2023-09 | Qwen-VL / Qwen-Audio | 多模态扩展，视觉和音频理解 |
| 2024-02 | Qwen1.5 | 改进的 tokenizer、ChatML 格式、支持更多尺寸（0.5B~72B） |
| 2024-04 | Qwen2-72B | 首个 MoE 架构，扩展上下文到 128K tokens |
| 2024-06 | Qwen2.5 | 全面升级，支持 32K/128K 上下文，改进数学和代码能力 |
| 2024-09 | Qwen2.5-Coder | 专用代码模型，CodeQwen1.5 的大幅升级 |
| 2024-11 | QwQ-32B-Preview | 首个开源推理模型，展示深度思考能力 |
| 2025-01 | Qwen2.5-Max | MoE 架构旗舰，Qwen 系列性能天花板 |
| 2025-03 | QwQ-32B | 开源推理模型的里程碑，强于同尺寸 DeepSeek-R1-Distill，逼近满血版 R1 |
| 2025-04 | Qwen3 | 全新一代，235B MoE 旗舰，深度思考与快速响应双模式 |

## 架构设计

### 基础架构

Qwen 系列整体采用经典的 Decoder-only Transformer 架构，但在多个关键组件上做了优化改进：

1. **RoPE（旋转位置编码）**：使用改进版的 Rotary Position Embedding，支持外推到更长的序列长度
2. **SwiGLU 激活函数**：相比 ReLU 或 GELU，SwiGLU 在 Transformer 的 Feed-Forward Network (FFN) 中表现更优，已被证明是大规模语言模型的标准选择
3. **RMSNorm（均方根层归一化）**：使用 Pre-norm 架构，在每个子层前应用 RMSNorm，相比传统 LayerNorm 计算更高效且训练更稳定
4. **Grouped Query Attention (GQA)**：多分组查询注意力机制，在不显著降低质量的前提下减少 KV 缓存大小，提升推理速度

### MoE 混合专家架构（Qwen2 MoE 及之后）

Qwen2-MoE 引入混合专家架构，关键设计如下：

- **激活专家数**：每个 token 激活 4 个专家（总计 16 个），降低计算成本
- **负载均衡损失**：引入辅助损失函数，确保专家间的 token 分配均衡，防止"富者愈富"问题
- **细粒度专家**：每个 Feed-Forward Network (FFN) 层被拆分为多个小专家，提高参数利用效率
- **共享专家**：部分专家被所有 token 共享，捕获通用知识

MoE 架构的数学表示：

对于每个输入 token $x$，MoE 层的输出为：

$$y = \sum_{i=1}^{N} g_i(x) \cdot \text{FFN}_i(x)$$

其中 $g_i(x)$ 是路由门控输出，通过 Top-K 选择激活的专家：

$$g_i(x) = \text{Softmax}(\text{TopK}(W_r \cdot x))_i$$

### Qwen2.5-Max 与 Qwen3 架构创新

Qwen2.5-Max 和 Qwen3 在 MoE 架构基础上进一步改进：

1. **Dynamic Gating（动态门控）**：根据输入难度动态调整专家激活数，简单 token 激活更少专家，复杂 token 激活更多专家，实现计算效率与推理质量的 Pareto 最优
2. **Dual-mode Attention（Qwen3）**：支持标准注意力计算和 Flash Attention 两种模式，在不同硬件上自动选择最优实现
3. **Thinker 模式（Qwen3）**：通过在训练中引入思考 token，使模型在推理时自动决定是快速响应还是深入思考，实现了 Deep Thinking 能力的光滑集成

## 模型矩阵

### 语言模型系列

| 模型 | 参数量 | 上下文长度 | 架构 | 亮点 |
|------|--------|-----------|------|------|
| Qwen-7B | 7B | 8K | Dense | 首个开源版本，支持中英文双语 |
| Qwen-14B | 14B | 8K | Dense | 更大容量，性能更强 |
| Qwen1.5-0.5B~72B | 0.5B~72B | 32K | Dense | 多尺寸覆盖，ChatML 格式 |
| Qwen2-0.5B~72B | 0.5B~72B | 32K/128K | Dense/MoE | 首次引入 MoE (72B) |
| Qwen2.5-0.5B~72B | 0.5B~72B | 32K/128K | Dense/MoE | 全面增强数学、代码和指令遵循能力 |
| Qwen2.5-Max | ~240B MoE | 128K | MoE | Qwen 2.5 系列旗舰 |
| Qwen3-235B | 235B MoE | 128K | MoE | 全新一代，深度思考模式 |

### 专用模型

除了通用语言模型，Qwen 系列还推出了多个专用变体：

**Qwen-VL（视觉语言模型）：**
- 基于 Qwen 语言模型，通过 Qwen-VL 视觉编码器（基于 ViT + Cross-Attention 架构）融合图像理解能力
- 支持图像描述、视觉问答、文档 OCR、图表理解等多种任务
- Qwen2.5-VL 在 MMMU、MathVista 等视觉推理基准上达到开源最强水平
- 支持多图像对比分析和视频理解

**Qwen-Audio（音频模型）：**
- 支持语音识别（ASR）、语音指令跟随、音频事件检测
- 采用 Q-Former 架构桥接音频和文本

**Qwen-Coder（代码模型）：**
- 基于 Qwen2.5 代码增强训练，规模从 1.5B 到 32B
- 在 HumanEval、MBPP 等代码基准上超越 GPT-4o 同尺寸水平
- 支持数十种编程语言的代码生成、理解和调试
- 特别优化的 Fill-in-the-Middle (FIM) 能力，适合 IDE 自动补全场景

**QwQ（推理模型）：**
- QwQ-32B-Preview（2024-11）：首个开源推理模型，展示长链推理能力
- QwQ-32B（2025-03）：正式版，在 AIME、MATH 等数学基准上匹敌 DeepSeek-R1-67B 且远强于 R1-Distill
- 采用强化学习训练（类似 DeepSeek-R1 的 Group Relative Policy Optimization, GRPO），激活深度思考能力
- 支持逐步推理、自我验证和错误修正

## 技术特性与创新

### Tokenizer 设计

Qwen 系列使用基于 BPE（Byte Pair Encoding）的 tokenizer，关键设计决策：

- **词汇表大小**：Qwen2 使用 151,936 的词汇表（较 Qwen1 的 151,936 微调），Qwen2.5 调整为 152,064
- **多语言优化**：通过精心选择的中文语料训练 tokenizer，对中文字符的编码效率远高于 LLaMA 系列（平均每个中文字符 1.5 个 token vs LLaMA 的 2.2 个 token）
- **特殊 token**：使用 `<|im_start|>` 和 `<|im_end|>` 标记对话轮次（ChatML 格式），支持 `<|fim_begin|>` 等代码补全标记

ChatML 格式格式示例：

```
<|im_start|>system
你是通义千问，由阿里云开发的人工智能助手。
<|im_end|>
<|im_start|>user
请解释 Attention 机制。
<|im_end|>
<|im_start|>assistant
Attention 机制的核心思想是...
<|im_end|>
```

### 训练数据与策略

Qwen 系列的训练数据经历了从 2T 到 18T tokens 的跨越式增长：

1. **Qwen (v1)**：约 2T tokens，以中文和英文为主
2. **Qwen1.5**：约 3T tokens，引入更多高质量代码和数学数据
3. **Qwen2**：约 6T tokens，强化多语言支持（29 种语言）
4. **Qwen2.5**：约 18T tokens，大幅扩充高质量领域数据
5. **Qwen3**：约 36T tokens，持续扩展数据规模和质量

训练策略的演进：

- **数据质量优先**：从 Qwen2 开始，团队投资大量资源进行数据清洗、去重和质量过滤，引入基于模型的数据质量标准（使用 Reward Model 评分筛选）
- **合成数据**：使用 GPT-4 等强模型生成高质量的数学、代码和指令跟随训练数据
- **阶段式训练**：先在海量通用数据上预训练，再在精选的高质量数据上继续训练
- **长上下文扩展**：在训练的后阶段引入长文本数据（书籍、论文、长文档），配合 YaRN（Yet another RoPE extensioN）方法扩展上下文窗口

### 对齐优化

**监督微调（SFT）：**
- 使用数百万条高质量指令跟随数据（包括自生成和人工标注）
- 覆盖数学推理、代码生成、创意写作、角色扮演等广泛场景
- 引入多轮对话能力（Qwen2+）

**人类反馈强化学习（RLHF）：**
- 采用 PPO（Proximal Policy Optimization）或 DPO（Direct Preference Optimization）进行偏好对齐
- 训练专门的 Reward Model 评估回复质量
- 对齐维度包括：有用性（Helpfulness）、诚实性（Honesty）、无害性（Harmlessness）

**Distillation：**
- 使用 Qwen-Max（闭源旗舰）作为教师模型，将高级推理能力蒸馏到 Qwen2.5-72B 等中尺寸模型
- 在代码和数学任务上效果显著

### 推理优化技术

Qwen 系列在推理效率方面做了大量优化：

**KV Cache 优化：**
- 支持 GQA 分组查询注意力，减少 KV Cache 约 50%
- 在长上下文推理中效果显著

**Flash Attention：**
- 原生支持 Flash Attention 2/3，在支持 Ampere 及以上架构的 GPU（A100、H100、H800、B200）上获得 2-4 倍推理加速
- Qwen3 支持 Flash Attention 3 的 FP8 计算

**vLLM/tgi/SGLang 完善支持：**
- Qwen 系列模型与主流推理框架完全兼容
- 支持 PagedAttention、Continuous Batching 等优化

**量化方案：**
- 原生支持 AWQ（Activation-aware Weight Quantization）和 GPTQ 量化
- 支持 BitsAndBytes 的 4/8-bit 量化
- Qwen2.5 在 INT4 量化后质量损失极小（数学推理能力仅下降 1-2%）

## 开源策略与社区生态

Qwen 的开源策略是其成功的关键因素之一，与 DeepSeek 一起被视为中文大模型开源的两面旗帜。

### 开源范围

Qwen 全系列开源内容包括：

1. **模型权重**：以 Apache 2.0 许可发布（Qwen2.5 起使用自定义许可，允许商业使用）
2. **推理代码**：提供完整的 Python/C++ 推理实现
3. **训练代码**：基于 Megatron-LM 的高效训练脚本
4. **Benchmark 评测**：Arena1.0 等多个评测基准
5. **Demo 和微调示例**：在 HuggingFace 和 ModelScope 上提供完整部署指南

### HuggingFace 生态

Qwen 在 HuggingFace 上的影响力：

- 模型下载量累计超过 2000 万次（截至 2025 年 4 月）
- Qwen2.5-7B-Instruct 成为 HuggingFace Chat UI 中部署量最大的中文模型
- 在 Open LLM Leaderboard 中，Qwen 系列长期占据多个尺寸的榜首位置
- 社区衍生模型（LoRA 适配器、量化版本、领域微调版本）超过 5000 个

### ModelScope 平台

作为阿里云旗下的模型平台，ModelScope 是 Qwen 在中国大陆地区的核心分发渠道：

- 提供免翻墙的模型下载服务
- 提供在线 API 免费体验（Qwen-Max 和 Qwen2.5-72B）
- 集成阿里云 PAI（Platform for AI）的模型部署方案
- 提供 Notebook 环境用于模型微调和实验

### 商业许可政策

| 版本 | 许可类型 | 商业使用 | 注意事项 |
|------|---------|---------|---------|
| Qwen v1 | Apache 2.0 | ✅ 免费 | |
| Qwen1.5 | Apache 2.0 | ✅ 免费 | |
| Qwen2 | 自定义（Qwen License） | ✅ 免费 | 月活低于 1 亿免费，超过需申请 |
| Qwen2.5 | 自定义（Qwen License） | ✅ 免费 | 同上 |
| Qwen3 | 自定义（Qwen License） | ✅ 免费 | 同上 |

> **注意**：虽然 Qwen License 有月活 1 亿的门槛，但这对于绝大多数企业应用来说不会构成限制。DeepSeek 和 Qwen 的开源策略共同推动了 2024-2025 年中国大模型开源生态的繁荣。

## 性能基准评测

### 语言理解与推理

以下是在关键基准上的 Qwen2.5 系列表现（带"✅"的为同尺寸开源最佳）：

| 模型 | MMLU (5-shot) | GSM8K | HumanEval | BBH |
|------|:------------:|:-----:|:---------:|:---:|
| Qwen2.5-0.5B | 50.1 | 42.5 | 17.1 | 20.3 |
| Qwen2.5-1.5B | 62.5 | 72.4 | 51.8 | 38.5 |
| Qwen2.5-7B | 73.8 | 86.7 | 80.5 | 63.4 |
| Qwen2.5-14B | 78.2 | 91.4 | 85.4 | 71.3 |
| Qwen2.5-32B | 82.1 | 93.5 | 88.7 | 76.8 |
| Qwen2.5-72B | ✅ 85.4 | ✅ 95.2 | 91.0 | ✅ 84.5 |
| Qwen2.5-Max | ~87 | ~96.1 | ✅ 92.5 | ~86.2 |

### 视觉语言能力（Qwen2.5-VL）

| 基准 | Qwen2.5-VL-7B | Qwen2.5-VL-72B |
|------|:------------:|:--------------:|
| MMMU (val) | 64.3 | 72.7 |
| MathVista | 68.1 | 76.3 |
| DocVQA | 90.2 | 93.8 |
| ChartQA | 83.5 | 87.1 |

### 推理模型（QwQ-32B）

| 基准 | QwQ-32B | DeepSeek-R1-Distill-Qwen-32B | DeepSeek-R1 (671B) |
|------|:-------:|:----------------------------:|:------------------:|
| AIME 2024 | 79.5 | 72.6 | 79.8 |
| MATH-500 | 96.3 | 94.3 | 97.3 |
| GPQA | 65.1 | 61.3 | 71.5 |
| LiveCodeBench | 51.3 | 45.2 | 55.7 |

QwQ-32B 在 AIME 上仅以 0.3 分差距落后于 DeepSeek-R1 满血版，但参数规模仅为后者的 1/20，充分体现了 Qwen 系列在强化学习训练推理能力方面的技术突破。

## 实际部署与使用

### Ollama 快速部署

Qwen2.5 系列是 Ollama 生态中部署最广泛的中文模型之一：

```bash
# 安装后直接拉取
ollama pull qwen2.5:7b
ollama pull qwen2.5:32b

# 代码专用模型
ollama pull qwen2.5-coder:7b
ollama pull qwen2.5-coder:14b

# 推理模型
ollama pull qwq:32b
```

### HuggingFace Transformers

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "Qwen/Qwen2.5-7B-Instruct"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype="auto",
    device_map="auto"
)

messages = [
    {"role": "system", "content": "你是通义千问，一个有用且无害的AI助手。"},
    {"role": "user", "content": "解释一下 Transformer 架构的核心创新。"},
]

text = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True
)
inputs = tokenizer([text], return_tensors="pt").to(model.device)

output = model.generate(
    **inputs, max_new_tokens=512, temperature=0.7
)
response = tokenizer.decode(output[0][len(inputs[0]):], skip_special_tokens=True)
print(response)
```

### vLLM 生产部署

```python
from vllm import LLM, SamplingParams

llm = LLM(model="Qwen/Qwen2.5-7B-Instruct", max_model_len=8192)
sampling_params = SamplingParams(temperature=0.7, max_tokens=512)

prompts = [
    "请解释 Transformer 的注意力机制。",
    "用 Python 实现快速排序算法。",
]
outputs = llm.generate(prompts, sampling_params)
for output in outputs:
    print(output.outputs[0].text)
```

### 微调实践

Qwen 模型微调的推荐方案：

**LoRA（Low-Rank Adaptation）：**

```python
from peft import LoraConfig, get_peft_model

lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)

model = get_peft_model(model, lora_config)
```

推荐的微调参数：
- **Rank**：8-16 适用于一般任务，32-64 适用于复杂任务
- **学习率**：2e-4 到 5e-5（LoRA），1e-5 到 5e-6（全量微调）
- **Batch Size**：根据显存调整，建议 ≥ 16
- **Epoch**：2-3 轮通常足够
- **优化器**：AdamW（推荐），支持 paged_adamw_8bit 节省显存

## 与竞品对比

### Qwen vs LLaMA

| 维度 | Qwen 系列 | LLaMA 系列 |
|------|----------|-----------|
| **中文能力** | ⭐⭐⭐⭐⭐ 原生中文优化 | ⭐⭐⭐ 需中文微调 |
| **多语言支持** | ⭐⭐⭐⭐⭐ 29 种语言 | ⭐⭐⭐⭐ 主要支持英语 |
| **推理效率** | ⭐⭐⭐⭐ GQA 优化 | ⭐⭐⭐⭐ GQA (LLaMA 2/3) |
| **社区生态** | ⭐⭐⭐⭐ HuggingFace + ModelScope | ⭐⭐⭐⭐⭐ 全球最大 |
| **许可友好** | ⭐⭐⭐⭐ 商业可用 | ⭐⭐⭐ LLaMA 2/3 许可限制 |
| **代码能力** | ⭐⭐⭐⭐⭐ 专用 Coder 模型 | ⭐⭐⭐⭐ Code LLaMA |

### Qwen vs DeepSeek

| 维度 | Qwen | DeepSeek |
|------|------|---------|
| **推理能力** | ⭐⭐⭐⭐ QwQ 系列强 | ⭐⭐⭐⭐⭐ R1 系深远领先 |
| **多模态** | ⭐⭐⭐⭐⭐ Qwen-VL 系最完善 | ⭐⭐⭐ DeepSeek-VL2 较弱 |
| **模型尺寸备选** | ⭐⭐⭐⭐⭐ 0.5B~235B 全覆盖 | ⭐⭐⭐ 以 7B/67B 为主 |
| **社区活跃度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **代码能力** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **API 价格** | ⭐⭐⭐ 万字 ¥0.02 (Qwen-Max) | ⭐⭐⭐⭐⭐ 极致性价比 |

### Qwen vs GPT-4o / Claude 3.5

在开源与闭源的对比中，Qwen2.5-72B-Instruct (开源免费) vs GPT-4o (闭源收费)：

| 维度 | Qwen2.5-72B | GPT-4o |
|------|:----------:|:------:|
| 中文理解 | 接近平手 | 略优 |
| 英文推理 | 约 90% | 基准 |
| 代码生成 | 约 92% | 基准 |
| 数学推理 | 约 93% | 基准 |
| 多模态 | 约 85% | 基准 |
| 推理速度 | ✅ 可私有部署 | API 延迟 |
| 成本 | ✅ 免费开源 | 按量计费 |
| 隐私安全 | ✅ 完全私有化 | 数据上传 |

## Qwen 生态工具链

### 阿里云百炼平台

阿里云百炼（Bailian）是 Qwen 的唯一官方 API 服务，提供：

- **Qwen-Max**：闭源旗舰模型，性能最强，适合复杂推理任务
- **Qwen2.5-72B-Instruct**：开源版最大尺寸的 API 部署
- **Qwen2.5-7B-Instruct**：轻量级精调模型 API
- **Qwen2.5-Coder-32B-Instruct**：代码专用模型 API
- **Qwen2.5-VL**：视觉语言模型 API

价格参考（2025 年）：

| 模型 | 输入 (per 1K tokens) | 输出 (per 1K tokens) |
|------|:-------------------:|:-------------------:|
| Qwen-Max | ¥0.02 | ¥0.02 |
| Qwen2.5-72B | ¥0.008 | ¥0.008 |
| Qwen2.5-7B | ¥0.001 | ¥0.001 |

### Modelscope Agent 框架

阿里云还推出了 ModelScope Agent 框架，基于 Qwen 构建智能体应用：

- **Function Calling**：原生支持工具调用
- **RAG（检索增强生成）**：与阿里云 OpenSearch/Elasticsearch 集成
- **Agent 编排**：支持多 Agent 协作和任务分解
- **Code Interpreter**：集成 Python 执行沙箱

### 社区工具

- **llama.cpp**：支持 Qwen2.5 量化后的 CPU/GPU 混合推理
- **Ollama**：一键本地部署（推荐配置：7B 需要 8GB 显存，32B 需要 24GB 显存）
- **Dify**：开源 LLM 应用平台，支持 Qwen 作为大模型后端
- **LangChain**：完全兼容，支持作为 LangChain 的 LLM 后端

## 未来展望

1. **更强的推理能力**：Qwen 持续在强化学习推理路径上投入，QwQ-32B 证明小模型也能在推理基准上匹敌超大模型，未来 Qwen3/Qwen4 将在 Agent、Tool Use 和多步推理上进一步突破
2. **全模态统一**：Qwen 的目标是实现语言、视觉、音频、视频的一体化理解和生成
3. **端侧部署**：Qwen2.5-0.5B 和 1.5B 证明了小尺寸模型在手机上运行的可能性，未来将推出更高效的端侧模型
4. **企业级产品**：借助阿里云百炼平台，Qwen 的 MaaS（Model as a Service）将继续降低企业落地的门槛
5. **中文社区生态**：Qwen 的开源策略将持续赋能中国 AI 开发者，降低大模型研究和应用的门槛

## 总结

Qwen 系列是当今开源大模型生态中最重要的玩家之一。从参数规模 0.5B 到 235B 的完整模型矩阵、从纯语言到视觉语言再到推理模型的全面能力覆盖、从 Apache 2.0 到商业友好的许可策略，Qwen 已经建立了完整的开源大模型生态。

对于中文开发者而言，Qwen 是最值得关注的开源模型系列之一——它既有媲美闭源模型的能力（Qwen2.5-72B、Qwen2.5-Max），又有开箱即用的友好体验，还有阿里云生态的完整工具链支持。随着 QwQ 推理模型的推出，Qwen 系列在推理能力上迈出了重要一步，预示着下一代开源模型的正面对决将从通用能力转向推理和 Agent 能力。

