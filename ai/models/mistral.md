---
title: "Mistral 系列"
path: "ai/models/mistral"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:36.933Z"
---
# Mistral 系列

Mistral AI 是来自法国巴黎的 AI 创业公司，由前 DeepMind 和 Meta 的研究人员于 2023 年创立。Mistral 以高效、开源可定制的 LLM 著称，是欧洲最受关注的 AI 公司之一，其模型以 Mixture of Experts（MoE）架构和开源策略闻名，估值超过 60 亿美元。

## 公司背景与使命

### 创始团队

Mistral AI 由三位法国 AI 科学家联合创立：

- **Arthur Mensch**（CEO）：前 DeepMind 高级研究员，专注大规模语言模型训练
- **Timothée Lacroix**（CTO）：前 Meta AI 研究员，LLM 训练基础设施专家
- **Guillaume Lample**（首席科学家）：前 Meta AI 研究科学家，在语言建模领域有突出贡献

三人之前在 DeepMind 和 Meta 共同推动了大语言模型的研究进展，2023 年决定独立创业，试图打破头部 AI 公司对 AI 技术的垄断。

### 融资历程

| 轮次 | 时间 | 金额 | 主要投资者 |
|------|------|------|-----------|
| 种子轮 | 2023 年 6 月 | €1.05 亿 | Lightspeed Venture Partners |
| A 轮 | 2023 年 12 月 | €3.85 亿 | Andreessen Horowitz |
| B 轮 | 2024 年 6 月 | €6 亿 | General Catalyst, 微软 |
| 战略投资 | 2024 年 2 月 | €1500 万 | 微软（额外投资 + Azure 合作） |

Mistral AI 在短短两年内完成了从种子轮到估值 60 亿美元以上的增长，是欧洲估值最高的 AI 创业公司之一。

### 核心理念

Mistral 的公司使命围绕三条原则展开：

1. **开放**：通过开源模型让 AI 技术更透明和可访问
2. **高效**：用更少的计算资源达到顶尖性能（Small, Efficient, Powerful）
3. **欧洲独立**：建立欧洲自己的 AI 尖端能力，减少对美国科技巨头的依赖

Mistral 公开表示："通过训练我们自己的模型、开放发布并促进社区贡献，我们可以建造一个可信的替代方案来应对正在形成的 AI 寡头垄断。"

---

## 模型架构创新

### Mixture of Experts（MoE）

Mistral 的多个核心模型采用 **MoE（混合专家）架构**，这是其最具标志性的技术特征。

MoE 的核心思想：将一个大模型拆分为多个"专家"子网络，每次推理时只激活其中一部分专家。这带来两大好处：

- **保持大模型的容量**：总参数量可以是数千亿，存储海量知识
- **降低推理成本**：每次只使用部分专家，计算量远小于总参数量

假设一个 MoE 层有 $n$ 个专家，前 $k$ 个专家被激活，则：

$$\text{Effective params} \approx \frac{k}{n} \times \text{Total params}$$

实际计算中，MoE 模型的推理速度接近同等"激活参数"的稠密模型。

**Mixtral 8x7B** 有 8 个专家（7B 参数/专家），但每个 token 只激活 2 个专家，激活参数量约 12.9B。这意味着它的推理速度接近 12B 的稠密模型，但综合能力媲美 70B+ 级别的大模型。

```text
Mixtral 8x7B: 总参数量 46.7B / 每 token 激活 ~12.9B
Mixtral 8x22B: 总参数量 141B / 每 token 激活 ~39B
```

### 门控网络（Router/Gating）

MoE 架构的关键组件是**门控网络（Router）**，它决定每个输入 token 应该路由到哪些专家：

$$\text{Router}(x) = \text{Softmax}(W_g \cdot x)$$

其中 $W_g$ 是门控权重矩阵，输出 $n$ 维的概率分布。Mistral 使用 **Top-2 路由**，即每个 token 激活概率最高的 2 个专家。

门控网络需要解决**负载均衡**问题，防止所有 token 都涌向同一个专家。Mistral 在训练时添加辅助损失函数来鼓励均匀路由：

$$\mathcal{L}_{\text{balance}} = \alpha \cdot n \sum_{i=1}^n f_i \cdot P_i$$

其中 $f_i$ 是专家 $i$ 被选中的频率，$P_i$ 是平均门控概率，$\alpha$ 是平衡系数。

### 滑动窗口注意力（Sliding Window Attention）

Mistral 7B 引入的 **滑动窗口注意力** 是其核心创新之一，解决了传统 Transformer 中长序列计算量随序列长度平方增长的问题。

传统自注意力中，每个 token 关注序列中所有之前的 token，复杂度为 $O(n^2)$。滑动窗口注意力限制每个 token 只能关注最近的 $W$ 个 token，将复杂度降为 $O(n \cdot W)$。

但滑动窗口的局限是信息不能跨窗口传播。Mistral 的解决方案是**堆叠多层**，让信息通过层级间传递，实现长距离依赖。如果窗口大小为 $W$，层数为 $L$，则有效感受野可达 $W \times L$。

对于 32 层模型若窗口大小为 4096，有效感受野可达 $4096 \times 32 = 131072$ 个 token。

### 滚动缓冲区缓存（Rolling Buffer Cache）

为了进一步优化推理效率，Mistral 实现了**滚动缓冲区缓存**。该机制在缓存键值对（KV Cache）时只保留最近的 $W$ 个 token 的键值，最早的部分被新的覆盖。这使得缓存大小固定为 $O(W)$，而不是随序列长度增长。

这意味着即使在处理 32K token 的长序列时，KV Cache 也不会无限制增长，显著降低了长序列推理中的显存开销。

---

## 开源模型系列

Mistral 的所有开源模型均采用 **Apache 2.0 许可证**，允许任何人自由使用、修改和商用，没有任何限制。

### Mistral 7B（2023 年 9 月）

Mistral 的首个模型，一经发布就震惊业界。73 亿参数的模型在各种基准测试中超越了 Llama 2 13B，并与 Llama 1 30B 相当。

**核心规格：**
- 参数量：7.3B
- 上下文窗口：8K（后扩展至 32K）
- 架构：纯稠密 Transformer
- 注意力机制：滑动窗口注意力
- 许可证：Apache 2.0

**关键创新：**
- 滑动窗口注意力（SWA）
- 滚动缓冲区 KV 缓存
- 没有 YARN 或 Position Interpolation 就能处理 32K 上下文
- 分组查询注意力（GQA）提高推理效率

Mistral 7B 在推出时在多项基准上超越了参数量数倍于它的模型，证明了"小模型 + 高效架构"路线的可行性。

### Mixtral 8x7B（2023 年 12 月）

Mistral 的第一个 MoE 模型。以 46.7B 的总参数量、12.9B 的激活参数实现了接近 GPT-3.5 的性能。

**核心规格：**
- 总参数量：46.7B | 激活参数量：12.9B
- 专家数：8（Top-2 路由）
- 上下文窗口：32K
- 多语言：英语、法语、德语、西班牙语、意大利语
- 许可证：Apache 2.0

**基准表现：**
- MMLU：70.6%（超越 Llama 2 70B 的 68.9%）
- 在所有评估基准中超越 Llama 2 70B，而推理计算量仅为后者的 4 倍小
- 在大多数基准上匹配或超越 GPT-3.5

Mixtral 8x7B 证明了 MoE 架构在小规模模型中的巨大潜力，使"小模型击败大模型"成为现实。

### Mixtral 8x22B（2024 年 4 月）

Mixtral 8x7B 的升级版，大幅增加参数量同时保持 MoE 架构，是当时最强的开源 MoE 模型。

**核心规格：**
- 总参数量：141B | 激活参数量：39B
- 专家数：8（Top-2 路由）
- 上下文窗口：64K
- 多语言：与 8x7B 相同的五国语言
- 许可证：Apache 2.0

**基准表现：**
- MMLU：77.8%
- HumanEval 代码生成表现突出
- 在多语言推理、数学和代码任务上表现接近 GPT-3.5 Turbo

Mixtral 8x22B 在当时是开源模型的标杆，许多团队将其部署为本地推理的主力模型，在 2x 消费级 GPU（如双 A6000）上即可运行。

### Mistral NeMo（2024 年 7 月）

与 NVIDIA 合作开发的 12B 参数模型，以高效推理和长上下文为特色。

**核心规格：**
- 参数量：12B
- 上下文窗口：128K
- 架构：稠密 Transformer（融合 NVIDIA 技术）
- 许可证：Apache 2.0

**特点：**
- 与 NVIDIA 联合开发，使用 Megatron-LM 训练
- 长上下文处理能力（128K tokens）
- 强大的多语言支持（11 种语言）
- 支持函数调用（Function Calling）
- 在多项基准上超越同规模竞争模型

### Codestral（2024 年 5 月）

专为代码生成设计的模型系列。

**Codestral 22B（v1）：**
- 参数量：22B
- 上下文窗口：32K
- 在 80+ 种编程语言上训练
- 在 HumanEval 上达到 81.1% 的 pass@1

**Codestral Mamba（2024 年 7 月）：**
- 采用 Mamba 架构（状态空间模型）
- 上下文窗口：256K
- 可以处理任意长度的输入
- 在多项编程语言上超越同规模 Transformer 模型

### Mathstral（2024 年 7 月）

专为数学推理优化的模型，以 Mistral 7B 为基座微调。

**核心规格：**
- 参数量：7B
- 上下文窗口：32K
- 专注数学推理与逻辑推理

Mathstral 在 MATH 和 GSM8K 等数学基准上表现优异，适合需要复杂数学推理的场景。

### Ministral 3（2025 年）

Mistral 发布的最具性价比的小模型系列，包含 9 个开放权重模型，按 14B、8B、3B 三个参数量级分为 Base、Instruct、Reasoning 变体。

**核心规格：**
- 参数量级：3B / 8B / 14B
- 上下文窗口：128K - 256K
- 优化为单 GPU 可运行
- 许可证：Apache 2.0

**特点：**
- 面向边缘设备和低成本部署
- 在单 GPU 上即可运行
- 适合批量推理和简单任务
- 极具竞争力的性能/成本比

### Mistral Small 3 / 3.1（2025 年）

轻量级高效模型系列的换代升级，标志着 Mistral 在中小规模模型领域的持续投入。

**Mistral Small 3（24B/2025 年 1 月）：**
- 24B 参数稠密模型
- 上下文窗口：32K
- 在多项基准上超越 Llama 3.1 8B，接近 70B 级别模型
- Apache 2.0 开源

**Mistral Small 3.1（24B/2025 年 3 月）：**
- 在 Small 3 基础上增加视觉能力
- 支持图像输入
- 保持 text-only 推理效率

---

## 商业模型系列

### Mistral Large（2024 年起持续更新）

Mistral 的旗舰商业模型，面向最复杂的推理任务。

**Mistral Large 1（2024 年 2 月）：**
- Mistral 首个商业旗舰模型
- 在多项基准上接近 GPT-4
- 原生多语言（英/法/西/德/意）

**Mistral Large 2（2024 年 7 月）：**
- 显著提升推理、代码和多语言能力
- 上下文窗口：128K
- 支持 80+ 编程语言
- 支持函数调用
- 多语言扩展至韩语、中文、日语、阿拉伯语、印地语
- 在多项基准上与 GPT-4、Claude 3.5 直接竞争

**Mistral Large 3（2025 年）：**
- Mistral 迄今最先进的模型
- 支持文本和视觉多模态输入
- 上下文窗口：256K
- 复杂推理、多语言理解、多模态任务
- 支持 Agent 工作流（工具使用、函数调用、多步推理）
- 开放权重（open-weight）发布

### Mistral Medium / Medium 3（2025 年）

面向中等复杂度任务的高性价比商业模型。

**Mistral Medium 3：**
- 在编码、数学、多模态推理和指令遵循方面超越同尺寸模型
- 成本低于旗舰模型
- 支持混合部署和本地部署
- 在英语、法语、西班牙语和阿拉伯语上表现出色

### Mistral Small 4（2026 年 3 月）

Mistral 于 2026 年 3 月发布的最新一代高效通用模型，是真正的**"一个模型替代三者"**的产品。

**核心规格：**
- 总参数量：119B
- 有效激活参数量：约 6B（通过 MoE + 推理时路由优化）
- 上下文窗口：262K
- 多模态：支持文本和图像输入

**标志性创新：**

Mistral Small 4 被称为**"三合一"模型**，因为它将之前三个独立产品的功能合并到了单一模型中：

| 之前的产品 | 功能 | Small 4 统一方案 |
|-----------|------|-----------------|
| Magistral | 深度推理 | 内置推理模式，自动切换 |
| Pixtral | 多模态视觉 | 原生视觉理解能力 |
| Devstral | Agent 编码 | 原生代码 Agent 能力 |

小型企业不再需要为了不同任务订阅不同的 API，一个模型即可覆盖 90% 以上的场景。

**定价：**
- 输入：$0.15/百万 token
- 输出：$0.60/百万 token
- 相比之前分开使用三个模型，成本降低 60-80%

### Mistral Medium 3.5（2025-2026）

Mistral 于 2025-2026 年推出的前沿级多模态模型。

**核心规格：**
- 参数量：128B
- 上下文窗口：128K+
- 多模态：文本 + 视觉
- 优化方向：Agent 和编码场景

**特点：**
- 128B 参数的高效推理架构
- 在 SWE-bench 等编码基准上表现优异
- 支持复杂的 Agent 工作流
- 专为生产级编码任务设计

---

## 特殊功能模型

### Devstral 2（123B）

开源代码 Agent 模型，专为生产级软件开发流程设计。

- 123B 参数稠密 Transformer
- 上下文窗口：256K
- SWE-bench Verified：72.2%
- 可以探索整个代码仓库并跨文件编排修改
- 相比 Claude Sonnet 实现 7 倍成本效益

### Devstral Small 2（24B）

Devstral 2 的小型版本，可在消费级硬件上本地部署。

- 24B 参数
- SWE-bench Verified：68%（接近 5 倍参数规模的模型）
- 支持图像输入，可用于多模态 Agent
- 适合开发者日常使用

### Magistral Medium 1.2（2025 年 12 月）

Mistral 的前沿多模态推理模型，区别于传统 LLM 的"快速思考"模式，Magistral 在回答复杂问题时会进行更深入的推理（类似于 OpenAI o1/o3 的"思考"模式）。

### Voxtral TTS（2026 年 3 月）

Mistral 的首个音频模型，文本转语音系统，直接对标 ElevenLabs。

**核心规格：**
- 4B 参数
- 支持实时 WebGPU 浏览器推理
- 多语言语音合成
- 多种声音和情感控制

Voxtral 是 Mistral 从纯文本/视觉模型向多模态 AI 转型的重要一步。

---

## 产品与生态

### Le Chat

Mistral AI 的消费者 AI 助手应用，类似 ChatGPT / Claude，提供对话式 AI 体验。

**关键里程碑：**
- 2024 年 2 月上线
- 第一个 14 天获得 100 万下载量
- 提供免费和付费两个版本
- 支持网页端和移动端

**核心功能：**
- 使用 Mistral 最新模型（Large/Small 系列）
- 支持联网搜索（可选）
- 文件上传和分析（PDF, 图片等）
- Markdown / 代码渲染
- 多语言对话

### Mistral API 平台

Mistral 提供企业级 API 服务，开发者可以通过 API 调用所有商业模型。

**API 特点：**
- 兼容 OpenAI API 格式，迁移成本低
- 支持流式输出（Streaming）
- 支持函数调用（Function Calling）
- 提供 Python / JavaScript / Go 等 SDK
- 在 la Plateforme（platform.mistral.ai）上自助接入

**主要合作伙伴：**

| 平台 | 路由 | 支持的模型 |
|------|------|-----------|
| **Microsoft Azure** | Microsoft Azure AI 目录 | Mistral Large, Mistral Small, Codestral |
| **Amazon Bedrock** | AWS 托管平台 | Mistral Large, Mixtral 8x7B, Mistral 7B |
| **Hugging Face** | 开源模型分发 | 所有开源模型 |
| **Google Cloud** | Vertex AI | 部分商业模型 |
| **Snowflake** | Cortex AI | Mistral 系列 |

### Mistral Forge（2025-2026）

Mistral 面向企业的定制化模型训练和部署平台。

- 支持私有数据微调
- 混合部署（云端 + 本地）
- 按需定制模型规格
- 企业级安全与合规

---

## 开源策略与社区影响

### 许可证选择

Mistral 是极少数同时提供**开源模型**和**商业模型**的主流 AI 公司之一。其开源战略对更广泛的 AI 生态产生了深远影响：

1. **Apache 2.0 许可证**：所有开源模型均采用该许可，没有任何限制
2. **推动可复现研究**：社区可以复现、审计和改进模型
3. **降低准入门槛**：小团队和个人开发者也能使用顶级模型
4. **促进竞争**：打破了少数巨头对顶尖 AI 能力的垄断

### 对开源社区的影响

- Mistral 7B 发布后，各种社区微调版本迅速涌现
- Mixtral 8x7B 成为 moe 领域的参考实现
- 许多 Hugging Face 排行榜上的模型以 Mistral 为基座
- Mistral 模型在 Ollama、vLLM 等推理框架中得到广泛支持

### 开源 vs 商业的平衡

Mistral 采取的是**分层策略**：

| 层级 | 类型 | 代表模型 | 目标用户 |
|------|------|---------|---------|
| 完全开源 | Apache 2.0 | Mistral 7B, Mixtral 8x7B/8x22B, NeMo | 研究社区、自部署用户 |
| 开放权重 | 可下载但有限制 | Mistral Large 3, Mistral Small 4 | 企业自部署 |
| 商业 API | 闭源 API | Mistral Large 最新版 | 企业云用户 |

这种策略既保持了对开源社区的吸引力，也为商业变现保留了空间，形成了良性循环。

---

## 与其他模型系列对比

### 对比 Llama 系列

| 维度 | Mistral | Llama（Meta） |
|------|---------|--------------|
| 首发时间 | 2023 年 9 月 | 2023 年 2 月 |
| 核心架构 | MoE（8 专家） | 稠密 Transformer |
| 目标 | 高效推理 | 通用全栈 |
| 开源程度 | Apache 2.0（部分模型） | Llama 社区许可 |
| 欧洲特色 | 强多语言能力 | 主要为英文 |
| 最小模型 | 3B（Ministral） | 8B（Llama 3.2） |
| 最大模型 | 141B（MoE） | 405B（稠密）|

### 对比 GPT 系列

| 维度 | Mistral | GPT（OpenAI） |
|------|---------|--------------|
| 开源 | 部分开源 | 完全闭源 |
| 架构 | MoE + 稠密混合 | 稠密（GPT-4 传闻为 MoE） |
| 多语言 | 欧洲语言优先 | 全面覆盖 |
| 成本 | 显著更低 | 行业最高 |
| 可定制 | 本地微调/部署 | API 定制 |
| 上下文 | 32K - 262K | 128K（GPT-4 Turbo）|

### 对比 Claude 系列

| 维度 | Mistral | Claude（Anthropic） |
|------|---------|-------------------|
| 地域 | 欧洲（法国） | 美国 |
| 安全性 | 标准 | 高度注重安全对齐 |
| 推理 | 优秀（MoE 收益） | 极其优秀（Constitutional AI）|
| 长上下文 | 256K 窗口 | 100K - 200K |
| 开源 | 部分开源 | 完全闭源 |
| 代码能力 | 优秀（Codestral） | 极强（Claude Code）|

---

## 应用场景与最佳实践

### 商业应用

**大规模文本处理（Mistral Large 系列）：**
- 文档摘要与翻译
- 多语言客户支持
- 法律文书分析
- 金融报告生成

**代码生成与辅助（Codestral / Devstral）：**
- 代码补全与建议
- 代码审查
- 代码库探索与重构
- 自动化测试生成

**中等复杂度推理（Mistral Medium / Small 系列）：**
- 内容分类与情感分析
- 邮件智能回复
- 知识库问答
- 自动化工作流

### 开源部署场景

**自部署推理（Mixtral 8x7B / 8x22B）：**
- 数据隐私敏感场景（医疗、金融、政务）
- 离线环境部署
- 按需微调定制

**边缘部署（Ministral 3 / Mistral 7B）：**
- 手机端本地推理
- IoT 设备
- 嵌入式系统

### 开发集成示例

**Python 调用 Mistral API：**

```python
from mistralai import Mistral

client = Mistral(api_key="YOUR_API_KEY")

response = client.chat.complete(
    model="mistral-large-latest",
    messages=[
        {"role": "system", "content": "你是一个专业的 AI 助手。"},
        {"role": "user", "content": "解释 Mixture of Experts 的工作原理。"}
    ]
)

print(response.choices[0].message.content)
```

**使用 Ollama 运行本地 Mistral 模型：**

```bash
# 安装 Ollama 后
ollama run mistral        # Mistral 7B
ollama run mixtral:8x7b   # Mixtral 8x7B
ollama run mixtral:8x22b  # Mixtral 8x22B
```

**使用 vLLM 部署 Mixtral：**

```bash
# 启动 vLLM 推理服务器
vllm serve mistralai/Mixtral-8x22B-Instruct-v0.1 \
    --tensor-parallel-size 2 \
    --max-model-len 32768
```

---

## 模型演进时间线

```text
2023-09: Mistral 7B 发布 → 开源震撼业界
2023-12: Mixtral 8x7B 发布 → 首个 MoE 模型，超越 Llama 2 70B
2024-02: Mistral Large 发布 → 首个商业旗舰模型
2024-04: Mixtral 8x22B 发布 → 最强开源 MoE 模型
2024-05: Codestral 22B 发布 → 代码生成专用模型
2024-06: 完成 €6 亿 B 轮融资
2024-07: Mistral Large 2 / NeMo / Mathstral 发布
2024-07: Codestral Mamba 发布 → 首个 Mamba 架构模型
2025-01: Mistral Small 3 发布 → 24B 高效模型
2025-03: Mistral Small 3.1 发布 → 增加视觉能力
2025-06: Ministral 3 系列发布 → 小模型全家桶
2025-12: Magistral Medium 1.2 发布 → 推理增强模型
2025-: Mistral Large 3 发布 → 旗舰开放权重
2025-: Mistral Medium 3.5 发布 → Agent 优化模型
2026-03: Mistral Small 4 发布 → 119B 三合一模型
2026-03: Voxtral TTS 发布 → 首个音频模型
```

---

## 竞争格局与市场定位

### 优势

1. **效率优先**：MoE 架构使 Mistral 在同等算力下提供更强的模型能力
2. **开源承诺**：Apache 2.0 许可证赢得开发者信任
3. **欧洲血统**：满足欧洲企业和政府对数据主权的要求
4. **多语言强项**：天然支持欧洲多语言，在非英语场景表现出色
5. **定价竞争力**：API 定价通常低于 GPT-4 和 Claude 3 系列

### 劣势

1. **生态系统规模**：不如 OpenAI 和 Meta 的生态丰富
2. **品牌认知度**：在消费者端知名度较低
3. **多模态能力**：视觉和音频能力起步较晚（2025-2026 年追上）
4. **最新能力追赶**：在推理链（Chain-of-Thought）等前沿方向仍需追赶

### 2026 年市场地位

截至 2026 年，Mistral AI 已建立起清晰的市场定位：

- **开源领域**：与 Meta Llama、阿里巴巴 Qwen 并列最强开源模型系列
- **商业 API**：欧洲市场首选，全球市场与 OpenAI / Anthropic 竞争
- **特定场景**：在代码生成、多语言 AI 和企业私有部署场景具有差异化优势
- **欧洲 AI 基础设施**：成为欧洲 AI 生态的核心组成部分，获得欧盟政策支持

---

## 参考资源

- [Mistral AI 官方网站](https://mistral.ai)
- [Mistral 官方文档](https://docs.mistral.ai)
- [Mistral AI Hugging Face 组织](https://huggingface.co/mistralai)
- [la Plateforme（API 平台）](https://console.mistral.ai)
- [Mistral AI Blog](https://mistral.ai/news/)

