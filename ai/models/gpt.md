---
title: "GPT 系列"
path: "ai/models/gpt"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:36.285Z"
---
# GPT 系列

> OpenAI GPT 系列模型全景：从 GPT-1 到 GPT-5.5 的技术演进、架构设计、训练方法、能力对比与工程实践。涵盖整个 GPT 谱系——GPT-1、GPT-2、GPT-3、GPT-3.5、GPT-4、GPT-4o、GPT-4.1、o 系列推理模型、GPT-5 及 GPT-5.5。

## 概述

GPT（Generative Pre-trained Transformer，生成式预训练 Transformer）系列是 OpenAI 开发的大语言模型（LLM）家族，是当前生成式 AI 领域最具影响力的技术路线之一。自 2018 年 GPT-1 以 1.17 亿参数的实验规模问世以来，GPT 系列在七年间完成了十余次重大迭代，参数规模扩展至万亿级，能力从基础文本生成拓展到多模态理解、深度推理、代码生成和自主 Agent，驱动了 ChatGPT 等全球数亿用户使用的 AI 产品。

GPT 的技术路线选择——Decoder-Only Transformer + 自回归预训练 + 强化学习对齐——已成为整个行业的事实标准，深刻影响了 Claude、Gemini、Llama、DeepSeek 等竞品模型的设计方向。

## 核心技术架构

### Decoder-Only Transformer

GPT 系列采用 **Decoder-Only Transformer** 架构，仅使用原始 Transformer（Vaswani et al., 2017）的 Decoder 部分，舍弃了 Encoder。与 Encoder-Decoder 架构（如 T5）或 Encoder-Only 架构（如 BERT）不同，GPT 将编码和解码合并为单一 Decoder 堆栈。这一选择的核心考量是：生成式任务需要从左到右逐 token 生成，而 Decoder 的因果注意力天然支持这一模式。

每个 Decoder 层包含两个核心子模块：

1. **Masked Multi-Head Self-Attention（掩码多头自注意力）**：通过上三角掩码保证每个 token 只能看到其左侧的上下文，实现自回归性质。每个注意力头独立计算 Query、Key、Value 投影，并行捕捉不同粒度的语义关系
2. **Position-wise Feed-Forward Network（逐位前馈网络）**：通常由两层线性变换 + ReLU/GELU 激活函数组成，对每个位置的表示做独立非线性变换。GPT-2 之后使用 GELU 激活函数

每个子模块外都包裹 **Layer Normalization + Residual Connection**。架构演进中一个关键的细节改进是 Normalization 的位置：

- **GPT-1**：Post-normalization（LayerNorm 放在残差连接之后），训练大模型时不稳定
- **GPT-2 及之后所有版本**：Pre-normalization（LayerNorm 放在子模块之前），显著稳定了训练过程，这被称为 Pre-LN Transformer，后续被几乎所有大模型采纳

### 因果自注意力的数学原理

因果自注意力的核心计算如下。给定输入序列 $X \in \mathbb{R}^{n \times d}$，首先通过线性投影得到 Q、K、V：

$$
Q = XW_Q, \quad K = XW_K, \quad V = XW_V
$$

其中 $W_Q, W_K \in \mathbb{R}^{d \times d_k}$，$W_V \in \mathbb{R}^{d \times d_v}$。注意力计算为：

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V
$$

其中 $M$ 是因果掩码矩阵，元素 $M_{ij}$ 定义如下：

$$
M_{ij} = \begin{cases} 0, & i \geq j \quad (\text{允许位置}) \\ -\infty, & i < j \quad (\text{未来位置}) \end{cases}
$$

$\sqrt{d_k}$ 为缩放因子，防止内积过大导致 softmax 梯度消失。

多头注意力并行计算 $h$ 个注意力头，拼接后投影回 $d$ 维：

$$
\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \ldots, \text{head}_h)W_O
$$

GPT-3 每层使用 $h=96$ 个注意力头，每个头 $d_k = 128$，总隐藏维度 $d = 12288$。

### 自回归生成过程

GPT 的训练目标为**自回归语言建模**：最大化给定前文条件下预测下一个 token 的概率。序列概率的链式分解为：

$$
P(x_1, x_2, \ldots, x_T) = \prod_{t=1}^{T} P(x_t \mid x_1, x_2, \ldots, x_{t-1})
$$

训练时使用**标准交叉熵损失**：对每个位置 $t$，计算模型预测分布与真实 token 之间的交叉熵。

推理时采用**自回归生成**：模型每次只生成一个 token，将其追加到输入序列末尾，再预测下一个。这解释了为什么 ChatGPT 生成回答时逐字出现——模型不是在"思考"整个回复后输出，而是一边生成一边依赖已生成的内容。

### 采样与解码策略

模型输出的是一个概率分布 $P(\text{token}_t \mid \text{context})$，如何从中选择具体 token 直接影响生成质量：

- **Greedy Decoding（贪婪解码）**：始终选择概率最高的 token。确定性高但缺乏多样性
- **Beam Search（束搜索）**：维护 k 个候选序列，选择整体概率最高的序列。适用于翻译、摘要等对准确性要求高的任务
- **Temperature Sampling**：用温度参数 $T$ 调整 softmax 分布的尖锐程度。$T \to 0$ 接近贪婪解码，$T$ 越大分布越均匀、输出越多样。典型值 $T \in [0.1, 1.5]$
- **Top-k Sampling**：只保留概率最高的 k 个 token 重新归一化后采样。典型值 $k \in [10, 50]$
- **Top-p (Nucleus) Sampling**：累积概率超过阈值 $p$ 的最小 token 集合中采样。典型值 $p \in [0.8, 0.95]$

实际生产中（ChatGPT 等产品），通常组合使用：Top-p 采样为主，配合温度控制多样性。

## 模型演进史（完整编年）

### GPT-1：开创预训练+微调范式（2018 年 6 月）

**论文**：[Improving Language Understanding by Generative Pre-Training](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

| 维度 | 参数值 |
|------|--------|
| 发布 | 2018 年 6 月 11 日 |
| 参数量 | 1.17 亿（117M） |
| Transformer 层数 | 12 |
| 隐藏维度 | 768 |
| 注意力头数 | 12（每层） |
| 上下文窗口 | 512 tokens |
| 训练数据 | BookCorpus（约 7,000 本未出版书籍，~1B tokens） |
| 损失函数 | 交叉熵 + 辅助语言建模损失 |
| 优化器 | Adam（$\beta_1=0.9, \beta_2=0.999$） |
| 学习率调度 | 余弦退火 + warmup |
| 微调 | 各任务附加线性分类层 |

**核心创新**：GPT-1 首次系统性地证明了**两阶段范式**的有效性：先在无标签大规模文本上做语言建模预训练（第一阶段），再在特定下游任务上做有监督微调（第二阶段）。这在当时 NLP 领域以 Bi-LSTM + ELMo 和早期 BERT 为背景的时代具有开创性意义。

**技术细节**：GPT-1 使用了标准的 12 层 Decoder-Only Transformer，采用 Post-normalization。输入流程为：tokenization（基于 BPE，字节对编码）→ token embedding → 位置编码（学习的绝对位置编码）→ 12 层 Decoder → 输出投影到词汇表大小。

**局限性**：参数量级较小（117M），上下文窗口短（512），且需要为每个下游任务设计专门的输出头并做微调，无法零样本迁移。

### GPT-2：零样本能力显现（2019 年 2 月）

**论文**：[Language Models are Unsupervised Multitask Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)

| 维度 | 参数值 |
|------|--------|
| 发布 | 2019 年 2 月 14 日 |
| 参数量 | 15 亿（1.5B，最大版本） |
| 层数 | 48 |
| 隐藏维度 | 1,600 |
| 注意力头数 | 25（每层） |
| 上下文窗口 | 1,024 tokens |
| 训练数据 | WebText（约 800 万网页，40GB 纯文本） |
| 词汇表大小 | 50,257（BPE） |
| 归一化方式 | Pre-normalization（关键改进） |

**关键创新**：

1. **Pre-normalization（前置层归一化）**：将 LayerNorm 移到注意力/FFN 子模块之前而非之后。这一看似微小的改动极大稳定了深层 Transformer 的训练过程，被后续所有大规模 Transformer 模型采纳
2. **Zero-shot 任务迁移**：GPT-2 首次展示了**零样本任务迁移**能力——无需微调，只需将任务描述编码为文本补全的形式（例如在 prompt 后接"TL;DR:"即可执行摘要），模型就能正确执行
3. **规模是能力的放大器**：GPT-2 提供了四档不同大小的模型（124M / 355M / 774M / 1.5B 参数），并发现更大的模型在更多任务上展现出零样本能力。这一发现为后续 Scaling Laws 研究奠定了基础
4. **WebText 数据集**：OpenAI 爬取了 Reddit 上获得至少 3 个 karma 的网页链接，构建了质量更高、更多样化的训练数据集，避免了 Common Crawl 的低质量噪声问题

**争议事件**：GPT-2 因其强大的文本生成能力引发了广泛的滥用担忧。OpenAI 最初仅发布了 124M 的最小版本，并发布了一份关于"恶意使用风险"的报告。经过数月的安全评估和社区征求意见，才逐步公开更大规模的模型。这一"分阶段发布"策略引发了 AI 社区关于"负责任发布"与"开源透明"之间权衡的长期辩论。

**实际表现**：GPT-2 1.5B 在零样本设置下，在 LAMBADA（文本理解）、WMT-14 翻译（法英翻译）、CNN/Daily Mail（摘要）等基准测试中达到了当时最优或接近最优的性能，证明了语言模型作为多任务学习器的潜力。

### GPT-3：缩放定律与上下文学习（2020 年 6 月）

**论文**：[Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165)

| 维度 | 参数值 |
|------|--------|
| 发布 | 2020 年 6 月 11 日 |
| 参数量 | 1,750 亿（175B） |
| 层数 | 96 |
| 隐藏维度 | 12,288 |
| 注意力头数 | 96（每层） |
| 前馈网络 | 两层隐藏维度 49,152（4× 放大因子） |
| 上下文窗口 | 2,048 tokens |
| 词汇表 | 50,257（BPE，与 GPT-2 一致） |
| 训练数据 | Common Crawl + WebText2 + Books1/2 + Wikipedia（约 300B tokens 未去重，570GB） |
| 训练成本 | 约 460 万美元（3.14E23 FLOPS） |
| GPU | 约 10,000 块 V100 GPU |
| 训练耗时 | 约 34 天连续训练 |
| 批大小（batch size） | 3.2M tokens |
| 最大学习率 | $2.5 \times 10^{-4}$ |
| 权重衰减 | 0.1 |
| 梯度裁剪 | 1.0 |

**四个规模的 GPT-3 变体**：

| 模型名 | 参数量 | 层数 | 隐藏维度 | 注意力头数 |
|--------|--------|------|---------|-----------|
| Ada | 350M | 12 | 768 | 12 |
| Babbage | 1.3B | 24 | 2,048 | 16 |
| Curie | 6.7B | 32 | 4,096 | 32 |
| Davinci | 175B | 96 | 12,288 | 96 |

**核心创新**：

1. **In-Context Learning（上下文学习）**：GPT-3 最具影响力的发现。在 prompt 中提供 k 个示例（few-shot），无需更新任何参数，模型即可执行新任务。零样本（0-shot）下仅凭任务描述也能运行。这一发现表明足够的模型规模可以直接"学会学习"，这是 emergent ability（涌现能力）的经典例子
2. **Scaling Laws 验证**：GPT-3 是 Kaplan et al.（2020）Scaling Laws 理论的实际验证。其关键发现是：模型性能与参数量、数据量和计算量之间存在幂律关系。具体而言，模型在下游任务的负对数似然损失 $L$ 与计算量 $C$ 之间满足 $L(C) \propto C^{-\alpha}$，其中 $\alpha \sim 0.05-0.07$。这意味着要提升性能，需要同比例增大模型、数据和计算
3. **2048 上下文窗口**：相比 GPT-2 扩大一倍，但仍限制了少数样本示例的输入长度

**实际影响**：GPT-3 是真正让 AI 社区意识到"规模就是能力"的转折点。它展示了传统 NLP 范式中"为每个任务训练专用模型"的路线已过时，通用语言模型通过 prompt 即可适配海量任务。OpenAI 基于 GPT-3 推出了付费 API（2020 年 6 月起内测，2021 年 11 月全面开放），奠定了后续商业化的基础。

**局限性**：尽管能力惊人，GPT-3 也存在明显的短板——缺乏对齐（会生成有害/偏见内容），推理步骤不可控，以及在新任务上的表现高度依赖 prompt 的设计质量。

### GPT-3.5 与 ChatGPT 引爆全球（2022 年 3 月 — 11 月）

GPT-3.5 实际上是一个模型家族，代表 GPT-3 基座模型经过**代码训练**和**指令微调**后的改进版本。

**关键版本**：

| 版本 | 发布时间 | 特点 |
|------|---------|------|
| code-davinci-001 | 2022 年 3 月 | Codex 代码模型 |
| code-davinci-002 | 2022 年 8 月 | 改进版，在 GitHub 代码上额外预训练 |
| text-davinci-002 | 2022 年 5 月 | 基于 code-davinci-002 做 SFT 指令微调 |
| text-davinci-003 | 2022 年 11 月 | 加入 RLHF 对齐，大幅提升质量和安全性 |
| gpt-3.5-turbo | 2023 年 3 月 | ChatGPT 专用模型，优化推理效率 |

**三个训练阶段**：

1. **代码预训练（Code Training）**：在 GitHub 公共代码库上进行额外预训练，使模型学习代码的语法结构、逻辑思维和函数调用模式。这显著提升了模型的逻辑推理和结构化输出能力
2. **Supervised Fine-Tuning（SFT）**：使用 OpenAI 雇佣的标注团队编写的高质量指令-回答对（约 12,000-15,000 条），训练模型遵循指令回答问题。这一阶段将模型从"文本续写引擎"转变为"指令跟随助手"
3. **RLHF（Reinforcement Learning from Human Feedback）**：将 InstructGPT 论文中的 RLHF 方法应用到生产部署中。具体步骤：标注员对多个模型输出排序 → 训练奖励模型 → 用 PPO 优化语言模型最大化奖励，同时加入 KL 散度正则化防止偏离 SFT 模型

**ChatGPT 发布（2022 年 11 月 30 日）**：

ChatGPT 基于 `gpt-3.5-turbo`，以对话界面包装了 GPT-3.5 的能力。其爆发速度史无前例：
- 5 天：100 万用户（对比 Netflix 3.5 年，Twitter 2 年，Facebook 10 个月）
- 2 个月：月活突破 1 亿，成为史上增长最快的消费级应用
- 2023 年 1 月：月活达 1 亿，日均 1,300 万独立访客

ChatGPT 的成功不仅来自底层的技术突破，还来自优秀的产品设计——对话式界面降低了使用门槛、多轮对话保持了交互的连贯性、免费策略让任何人都能零成本体验最前沿的 AI。

### GPT-4：多模态与 MoE 架构（2023 年 3 月）

**论文**：[GPT-4 Technical Report](https://arxiv.org/abs/2303.08774)

| 维度 | 参数值 |
|------|--------|
| 发布 | 2023 年 3 月 14 日 |
| 参数量（非官方） | ~1.8T（谣传为 MoE 架构） |
| 层数 | 120 |
| 专家网络 | ~16 个（每次前向激活 2 个） |
| 每专家参数量 | ~111B |
| 上下文窗口 | 初始 8K → 32K（2023 年 6 月）→ 128K（GPT-4 Turbo） |
| 训练数据 | 未公开，据悉包含互联网文本 + 许可数据 + 合成数据 |
| 成本 | 训练成本超 1 亿美元 |
| 多模态 | 支持图像输入（视觉理解）→ 文本输出 |
| 知识截止 | 2021 年 9 月（初始）→ 2023 年 4 月（Turbo）|

**架构推测**：虽然 OpenAI 从未官方确认，但多方线索（包括一份泄露的规范文档和 SemiAnalysis 的分析）强烈暗示 GPT-4 采用了 **MoE（Mixture of Experts）架构**。具体推测为：约 1.8T 总参数、120 层、约 16 组 Expert（每组约 111B 参数），每次推理仅路由到其中 2 个 Expert，因此有效推理参数约为 ~280B。这使得 GPT-4 在推理成本上远比同等规模的稠密模型高效。

**核心创新**：

1. **Mixture of Experts**：首次在大规模生产级 LLM 中使用稀疏 MoE 架构。与稠密模型相比，MoE 在保持总参数量巨大（更多知识容量）的同时，每次推理仅激活部分参数（更低计算和内存成本）。这种"不患寡而患不均"的设计是 GPT-4 兼顾能力与成本的关键
2. **视觉理解（Vision）**：支持多模态输入，可以理解图像内容并据此回答问题和推理。但当时 GPT-4 的输出仅为文本——图像是输入通道而非输出通道
3. **推理能力飞跃**：GPT-4 在各类专业考试上表现惊人——BAR 考试（律师资格）位列前 10%，SAT 接近满分，USMLE（医师执照）得分超过 90%
4. **更长的上下文**：初始 8K → 持续扩展至 128K（GPT-4 Turbo），可处理约 300 页文本

**GPT-4 系列完整图谱**：

| 名称 | 发布时间 | 特点 |
|------|---------|------|
| GPT-4（初始） | 2023-03-14 | 8K 上下文，ChatGPT Plus 可用 |
| GPT-4（32K） | 2023-06-13 | 上下文扩展至 32K tokens |
| GPT-4 Turbo | 2023-11-06 | 128K 上下文，3× 更低价格，知识截止更新至 2023 年 4 月 |
| GPT-4 Turbo（Vision）| 2024-04-09 | 融合视觉理解到 Turbo 中 |
| GPT-4o | 2024-05-13 | 原生多模态，大幅降低延迟 |

### GPT-4o：原生多模态，实时语音（2024 年 5 月）

GPT-4o 的 "o" 代表 "omni"（全能），标志着 GPT 从文本模型跃升为**原生多模态模型**。

**核心能力**：

1. **统一多模态架构**：文本、图像、音频在同一个神经网络中处理，而非像 GPT-4 那样将图像编码器接到文本模型上。这意味着多模态推理是端到端学习的，跨模态的信息交互更深入
2. **实时语音对话**：最受关注的创新。GPT-4o 可以在 232 毫秒内响应音频输入（对标人类对话的反应时间~200ms），支持情感识别、语气变化、打断等自然对话行为。其质量远超早期将"语音转文本 + GPT + 文本转语音"流水线组合的方案
3. **速度重大提升**：推理速度相比 GPT-4 Turbo 提升 2 倍，API 价格降低 50%
4. **跨语言能力**：非英语语言的表现大幅提升，对中文、日语、阿拉伯语等多种语言的支持质量接近英语水平

**GPT-4o Mini**（2024 年 7 月）：轻量级低成本模型，在接近 GPT-4o 的水平下提供极低延迟和约 1/20 的价格。迅速成为高性价比部署的首选模型。

### GPT-4.1：编程旗舰与百万上下文（2025 年 4 月）

GPT-4.1 系列是 OpenAI 为**编程和长上下文**场景专门优化的模型家族，包含三个规模等级：

| 模型 | 上下文窗口 | 特点 | 每百万输入 | 每百万输出 | 定位 |
|------|-----------|------|-----------|-----------|------|
| GPT-4.1 | 1M tokens | 旗舰模型 | $2.00 | $8.00 | 复杂编程与全代码库分析 |
| GPT-4.1 Mini | 1M tokens | 中端轻量 | $0.40 | $1.60 | 日常编程辅助与中等复杂度任务 |
| GPT-4.1 Nano | 1M tokens | 极致轻量 | $0.10 | $0.40 | 高吞吐、延迟敏感场景 |

**关键改进**：

1. **1M token 上下文窗口**：可以一次性输入整个大型代码库（如一个中小型项目全部源文件），进行全库分析、重构和审查。相比 GPT-4o 的 128K 上下文扩大了约 8 倍
2. **SWE-bench Verified 54.6%**：比 GPT-4o（33.2%）提升了 21.4 个百分点，是当时 SWE-bench 上表现最强的模型之一。这一基准要求模型自行定位 bug、理解代码仓库并生成修复
3. **指令遵循大幅提升**：在 MMLU、HellaSwag 等核心基准上精度更高，在多轮对话中不易偏离用户意图
4. **相比 GPT-4o 便宜 83%**（GPT-4.1 Mini vs GPT-4o），极致性价比

**GPT-4.5**（2025 年 4 月）：在 GPT-4.1 稍早发布的一个过渡版本，OpenAI 称之为"内部最大的模型"，后来被 GPT-4.1 和 GPT-5 快速取代。标志着 GPT-4 时代到 GPT-5 时代的过渡。

### o 系列推理模型（2024 年 9 月 — 2025 年）

从 GPT-4 开始，OpenAI 推出了专门为**深度链式推理**优化的一系列模型：

| 模型 | 发布时间 | 定位 |
|------|---------|------|
| o1-preview | 2024-09-12 | 首次引入 CoT 推理，数学和编程基准大幅领先 GPT-4o |
| o1-mini | 2024-09-12 | 轻量化推理模型，代码和数学任务为主，价格更低 |
| o1 | 2024-12-05 | 完整版推理模型 |
| o3 | 2025年初 | 最强推理模型，AIME 2025 数学竞赛得分超 90% |
| o4-mini | 2025年 | 轻量化推理 |

**o1 的核心创新**："thinking token"——模型在最终输出之前会生成内部的思路链 tokens，这些 tokens 不对用户可见，但用于探索多种推理路径、自我纠错和回溯。这种方法类似于人类的"思考过程"，而非直接跳到结论。

**o1 与 GPT-4o 的协作模式**：在 GPT-5 之前，用户需要手动选择使用哪个模型——GPT-4o（快速回答日常问题）或 o1（深入思考复杂数学、科学和编程问题）。这种"二元选择"用户体验较差，是 GPT-5 重点解决的问题。

### GPT-5：统一智能的范式转变（2025 年 8 月）

GPT-5 于 2025 年 8 月 7 日通过直播发布，是 GPT 系列发展中的**最重要的范式转变之一**——从多个分立模型走向统一智能系统。

**核心创新：实时智能路由**

GPT-5 最关键的改进是**实时路由器**（Real-time Router）——一个内建的小型分类器，根据查询复杂度自动选择两种模式之一：

- **快速模式（Fast Mode）**：类似 GPT-4o 的高效即时回答，适用于日常问题、简单的信息检索和常规任务
- **思考模式（Thinking Mode）**：类似 o3 的深度推理，适用于复杂数学、编程、科学分析和多步逻辑推理

用户不再需要手动判断"该用哪个模型"。这是 OpenAI 统一 GPT（通用）和 o（推理）两条产品线的最终一步。

**关键改进**：

1. **减少幻觉**：联网搜索模式下事实错误比 GPT-4o 减少 45%；思考模式下事实错误比 o3 减少 80%。但仍约每 10 次回答中发生 1 次幻觉
2. **Agent 能力**：集成 Google 生态（Gmail、Google Calendar），可自动执行日程管理、邮件跟进和提醒设置等复杂工作流任务。这在 Pro 订阅中提供
3. **人格选择**：四种预设人格——Cynic（讽刺）、Robot（机器风格）、Listener（倾听型）、Nerd（书呆子/技术风），让对话风格更自然
4. **Vibe Coding**：一句话 prompt 即可生成美观的响应式网站、应用和游戏
5. **文学级写作**：在 wedding toasts、诗歌等创意写作上，GPT-5 的输出被评审为"更引人入胜、更有文学深度和韵律感"
6. **HealthBench 最高分**：在健康/医学信息问答上的历史最佳表现

**基准测试表现**：

| 基准 | 分数 | 说明 |
|------|------|------|
| AIME 2025 | 94.6% | 美国数学邀请赛（高难度竞赛） |
| SWE-bench Verified | 74.9% | 真实 GitHub Issue 修复 |
| MMLU | >90% | 多任务语言理解 |
| HealthBench | 最高 | 医学问答准确率 |

**GPT-OSS（开源系列）**：伴随 GPT-5 发布，OpenAI 同时推出 GPT-OSS 系列——一系列开源权重的模型。这标志着 OpenAI 策略的重大转变，回应了开源社区对封闭 API 的商业模式的长期批评。

**定价层级**：
- **Free tier**：免费使用基础 GPT-5 能力（无 Agent、有限速率）
- **Plus**（$20/月）：更快速度、Agent 访问
- **Pro**（$200/月）：完整 Agent 能力、优先访问、无限使用

### GPT-5.5 Instant（2026 年 4-5 月）

GPT-5.5 Instant 是 GPT-5 的改进版本，于 2026 年 4-5 月发布，成为 ChatGPT 的新默认模型：

- 在法律、医学、金融等敏感领域大幅减少幻觉
- 编程和复杂知识工作进一步提升
- 保持低延迟，用户体验与 GPT-5 相似
- 延续免费 + Plus + Pro 定价结构

## 训练管线详解

GPT 的训练分为明确的三个阶段，每阶段解决不同的问题：

### 阶段一：预训练（Pre-training）

在庞大规模的无标签文本语料上进行自监督学习。模型通过"预测下一个词"学习语言的统计规律、语法结构、世界知识和基本推理能力。

**关键参数**：
- 训练目标：标准交叉熵损失
- 数据规模：GPT-3 使用了约 300B tokens，现代前沿模型如 GPT-4/GPT-5 推测使用了 10T+ tokens
- 学习率调度：余弦衰减 + warmup 阶段（通常是前几千步线性增长到最大学习率）
- 批大小（batch size）：对于 GPT-3 是 3.2M tokens，更大的模型使用更大的批次
- 优化器：AdamW（Adam + 权重衰减）

**预训练数据构成**（以 GPT-3 为例）：

| 数据源 | 权重 | tokens | 特点 |
|--------|------|--------|------|
| Common Crawl | 60% | 410B（原始） | 互联网抓取，噪声较大 |
| WebText2 | 22% | 19B | Reddit 高评分链接，质量较高 |
| Books1 | 8% | 12B | 电子书语料 |
| Books2 | 8% | 55B | 更大规模的书籍语料 |
| Wikipedia | 3% | 3B | 百科全书式知识 |

预训练阶段产生了 GPT 模型的基础能力——语法、知识、推理种子。

### 阶段二：监督微调（SFT）

预训练后的模型"知道如何续写文本"，但还不知道"如何回答问题"。SFT（Supervised Fine-Tuning）通过在高质量的**指令-回答对**上训练来弥合这个差距。

**操作流程**：
1. 雇佣标注团队编写指令-回答对（例如 prompt: "用通俗易懂的方式解释什么是量子计算" → response: "量子计算是利用量子力学原理..."）
2. 对预训练模型进行标准的有监督学习，输入是指令，标签是人工编写的回答
3. 学习率调低（通常为预训练的 1/10），训练步数较少（数千步级）

**关键影响**：SFT 使模型从"文本补全引擎"转变为"有用的助手"。ChatGPT 的对话能力很大程度上归功于高质量的 SFT 数据。

### 阶段三：对齐——RLHF 与 RLAIF

**RLHF（基于人类反馈的强化学习）** 是 GPT-3.5 及之后版本的关键对齐技术，由 InstructGPT 论文（Ouyang et al., 2022）提出。

**三步流程**：

1. **收集偏好数据**：对同一个 prompt，模型生成多个回答（通常 4-9 个），人类标注员对这些回答按质量排序
2. **训练奖励模型（Reward Model, RM）**：训练一个独立的模型来预测人类偏好。RM 的输入是 prompt 和回答，输出是一个标量分数。训练损失基于 Elo 评分或 Bradley-Terry 模型
3. **PPO 优化**：使用 Proximal Policy Optimization（PPO）算法优化语言模型，目标是最大化奖励模型的评分，同时加入 KL 散度正则化防止模型偏离 SFT 基线太远

PPO 的目标函数：

$$
R_{\text{PPO}} = \mathbb{E}[r_{\theta}(x, y) - \beta \cdot D_{\text{KL}}(\pi_{\text{PPO}} \parallel \pi_{\text{SFT}})]
$$

其中 $r_{\theta}$ 是奖励模型给出的分数，$\beta$ 是 KL 惩罚系数，$D_{\text{KL}}$ 衡量 PPO 模型输出分布与 SFT 模型之间的 KL 散度。

**RLAIF（基于 AI 反馈的强化学习）**：由 Anthropic 的 Constitutional AI 论文开创，用 AI 评审替代人类排序。AI 评审者基于一套明确的原则（Constitution，如"回答不能包含有害内容"）对模型输出进行评判。优势在于成本极大降低（从 ~$1 每偏好标签降至 <$0.01），且可以全天候运行。

**对齐的重要性**：未对齐的 GPT-3 可能产生冒犯性、有害或不准确的内容。RLHF 将对齐后的模型（GPT-3.5 及以上）与原始 GPT-3 区分开来，使其成为实际可用的产品。

## 模型能力全景对比

### 各代模型能力演进

| 能力维度 | GPT-1 | GPT-2 | GPT-3 | GPT-4 | GPT-4o | GPT-5 |
|---------|-------|-------|-------|-------|--------|-------|
| 文本生成质量 | 基础连贯 | 流畅自然 | 优秀 | 极佳 | 极佳 | 文学级 |
| 代码编写 | 无 | 基础 | 一般 | 良好 | 优秀 | 专业级 |
| 逻辑推理 | 无 | 极弱 | 弱 | 较强 | 较强 | 深度思维链 |
| 数学能力 | 无 | 无 | 弱（~30% MATH） | 良好（~70% MATH） | 良好 | 优秀（94.6% AIME） |
| 多模态 | 仅文本 | 仅文本 | 仅文本 | 文本+图像输入 | 文本+图像+音频 | 文本+图像+音频+视频 |
| 上下文长度 | 512 | 1,024 | 2,048 | 128K | 128K | 1M+ |
| 工具使用 | 无 | 无 | 基础 | 函数调用 | Agent 能力 | 深度 Agent |
| 安全对齐 | 无 | 无 | 基础 | 强 | 很强 | 极强 |
| 价格（相对） | — | — | 高 | 很高 | 中 | 中高 |

### 各模型 API 价格对比（2026 年参考）

| 模型 | 输入（每百万 tokens） | 输出（每百万 tokens） | 上下文 | 峰值速率（RPM/RPD） |
|------|---------------------|---------------------|--------|-------------------|
| GPT-4o | $2.50 | $10.00 | 128K | 10K / 不限 |
| GPT-4o Mini | $0.15 | $0.60 | 128K | 30K / 不限 |
| GPT-4.1 | $2.00 | $8.00 | 1M | 5K / 不限 |
| GPT-4.1 Mini | $0.40 | $1.60 | 1M | 10K / 不限 |
| GPT-4.1 Nano | $0.10 | $0.40 | 1M | 30K / 不限 |
| GPT-5 | 未公开 | 未公开 | 1M+ | 按 tier 分级 |
| o3 | — | — | — | Pro only |

### 与其他模型系列对比

| 维度 | GPT 系列 | Claude 系列 | Gemini 系列 | DeepSeek 系列 |
|------|---------|------------|------------|--------------|
| 开发公司 | OpenAI | Anthropic | Google | 深度求索 |
| 基础架构 | Decoder-Only Transformer | Decoder-Only Transformer | 原生多模态 Transformer | MoE Decoder-Only |
| 核心优势 | 通用能力最均衡，API 生态最成熟 | 长上下文（200K），安全对齐最严格 | 原生多模态，Google 搜索生态深度集成 | 极致性价比（低 10-100 倍），完全开源 |
| 推理模型 | o-series | Opus / Extended Thinking | Gemini 2.0 Thinking | DeepSeek-R1（开源） |
| 最大上下文 | 1M（GPT-4.1）| 200K（Claude 3.5/4）| 2M（Gemini 2.0 Pro）| 128K |
| 开源策略 | 闭源为主（GPT-OSS 例外）| 闭源 | 闭源 | 完全开源 |
| API 生态 | 最成熟，工具链完善 | 成熟 | 逐步改善 | 持续改善 |
| 性价比 | 中 | 中高 | 中低 | 最低 |

## 工程实践指南

### 模型选型决策树

```
用户需求是什么？
├── 日常对话/创意写作 → GPT-4o（快速、便宜、泛用）
├── 编程开发
│   ├── 全代码库分析 → GPT-4.1（1M 上下文）
│   ├── 日常编码辅助 → GPT-4.1 Mini（极致性价比）
│   └── 代码审查/文档 → GPT-4o（够用，更快）
├── 深度研究/复杂推理
│   └── GPT-5（自动路由，无需手动切换）
├── 长文档分析（>100K tokens）
│   └── GPT-4.1（1M 上下文窗口）
├── 实时语音应用
│   └── GPT-4o（原生多模态，低延迟）
├── 大规模高吞吐部署
│   └── GPT-4.1 Mini / Nano（极致性价比）
└── 复杂数学/科学推理
    └── GPT-5 思考模式（或 o3）
```

### Prompt 工程最佳实践

1. **明确角色设定**：`你是一名资深 Python 后端架构师，专精于分布式系统和高性能 API 设计。`
2. **提供充分上下文**：GPT-4.1 的 1M 上下文大幅降低了对上下文裁剪的需求，可以输入整个代码库或完整文档
3. **使用思维链（Chain of Thought）**：对于需要推理的任务，加入 `请一步一步分析` 或 `think step by step`，即使 GPT-5 内建了思维链，明确要求仍可提升质量
4. **指定输出格式**：JSON、Markdown 表格、分点陈述——明确定义结构
5. **Few-shot 示例**：对复杂任务提供 2-5 个示例，GPT-4+ 对示例的利用效率远高于 GPT-3
6. **系统性提示**：使用结构化 template，如系统提示（system prompt）+ 用户输入（user message）+ 格式要求
7. **迭代优化**：多轮对话调整，而非一次性 prompt

### API 集成关键技巧

- **Streaming**：使用 SSE（Server-Sent Events）实现流式输出，显著改善用户体验
- **Function Calling**：GPT-4+ 原生支持，模型自动决定调用哪些函数并解析参数。适用于构建工具使用型 Agent
- **Structured Outputs**：GPT-4o+ 支持 JSON Schema 约束的结构化输出，确保格式正确性
- **Assistants API**：管理线程（Thread）、文件（File）和运行状态（Run）的高级 API，适合构建复杂的多轮对话应用
- **缓存（Prompt Caching）**：GPT-4.1 和 GPT-4o 支持系统提示的自动缓存，重复使用相同系统 prompt 可降低延迟和成本

```python
# GPT-4+ 函数调用 Python 示例
import openai

response = openai.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "上海的天气怎么样？下星期有雨吗？"}],
    tools=[{
        "type": "function",
        "function": {
            "name": "get_weather_forecast",
            "description": "获取指定城市的天气预报",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "城市名称（中文）"
                    },
                    "days": {
                        "type": "integer",
                        "description": "预报天数（1-7）",
                        "minimum": 1,
                        "maximum": 7
                    }
                },
                "required": ["city", "days"]
            }
        }
    }],
    tool_choice="auto"  # 模型自动决定是否调用
)
```

```python
# Structured Outputs 示例（确保 JSON 格式输出）
response = openai.chat.completions.create(
    model="gpt-4o-2024-08-06",  # 需要支持 structured outputs 的版本
    messages=[{"role": "user", "content": "提取这段文本中的实体"}],
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "entity_extraction",
            "schema": {
                "type": "object",
                "properties": {
                    "entities": {
                        "type": "array",
                        "items": {
                            "type": "object",
                            "properties": {
                                "name": {"type": "string"},
                                "type": {"type": "string"},
                                "description": {"type": "string"}
                            },
                            "required": ["name", "type"]
                        }
                    }
                },
                "required": ["entities"]
            }
        }
    }
)
```

## 局限、挑战与应对策略

### 已知局限

1. **幻觉（Hallucination）**：即使 GPT-5 将幻觉降低了 45-80%，仍在约 10% 的场景下产生事实错误。模型没有"知道"与"不知道"的区分能力，对所有问题都会自信回答
2. **计算成本**：GPT-5 等前沿模型的推理成本虽已大幅降低，但对中小团队的大规模部署仍构成经济门槛
3. **知识截止**：模型知识存在截止日期。GPT-4o 的知识截止于 2023-2024 年，GPT-5 虽然更新但仍有滞后。需配合搜索工具（如 GPT-4 的 Browse with Bing）保持时效性
4. **缺乏真实理解**：GPT 系列虽然能生成语法完美、逻辑自洽的文本，但对物理世界、因果关系和真实常识缺乏本质理解。它在"模拟理解"而非"真正理解"
5. **安全与偏见**：模型可能复现训练数据中的偏见和刻板印象。OpenAI 通过持续的 RLHF 对齐、红队测试和内容过滤缓解这些问题，但无法完全消除
6. **上下文遗忘**：在处理超长上下文时（如 1M tokens），模型可能在对话早期细节上"迷失"，这种"lost in the middle"现象是所有 LLM 的固有局限

### 工程应对策略

| 问题 | 应对策略 | 效果评级 |
|------|---------|---------|
| 事实错误 | RAG（检索增强生成）：将模型输出基于可验证的外部知识库 | ⭐⭐⭐⭐⭐ |
| 知识过时 | 联网搜索：GPT-4+ 原生支持 Browse with Bing / 自定义搜索 API | ⭐⭐⭐⭐ |
| 偏见/安全 | System Prompt 约束 + 输出过滤 + 人工审核环节 | ⭐⭐⭐⭐ |
| 长上下文遗忘 | 重新注入关键上下文 + 摘要压缩历史对话 | ⭐⭐⭐ |
| 推理不可控 | Chain of Thought 提示 + 结构化输出约束 | ⭐⭐⭐⭐ |
| 高成本 | 模型分级（GPT-4.1 Mini 处理简单任务，GPT-5 处理复杂任务）| ⭐⭐⭐⭐⭐ |

### 系统架构最佳实践

生产环境中使用 GPT 系列的推荐架构：

```mermaid
flowchart LR
    A[用户输入] --> B[输入检查/分类器]
    B -->|简单查询| C[GPT-4.1 Mini]
    B -->|复杂推理| D[GPT-5]
    B -->|多模态| E[GPT-4o]
    C --> F[RAG 检索]
    D --> F
    E --> F
    F --> G[向量数据库]
    F --> H[联网搜索]
    C --> I[输出验证]
    D --> I
    E --> I
    I --> J[质量过滤器]
    J --> K[返回用户]
```

**关键设计原则**：
- **分层路由**：根据任务复杂度选择不同成本的模型
- **RAG 优先**：重要事实性任务总先检索外部知识库，再让模型基于检索结果回答
- **输出验证**：关键场景（法律、医疗、金融）增加后验证环节，确保输出合规
- **Human-in-the-loop**：最终决策保留人工审核

## 关键论文与学习资源

### 必读论文

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)（Vaswani et al., 2017）——Transformer 架构的原始论文，所有现代 LLM 的基石
- [Improving Language Understanding by Generative Pre-Training](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)（Radford et al., 2018）——GPT-1，两阶段训练范式的提出
- [Language Models are Unsupervised Multitask Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)（Radford et al., 2019）——GPT-2，零样本任务迁移的发现
- [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165)（Brown et al., 2020）——GPT-3，上下文学习与 Scaling Laws 的验证
- [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361)（Kaplan et al., 2020）——揭示 compute、data、parameters 与 loss 之间的幂律关系
- [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155)（Ouyang et al., 2022）——InstructGPT / RLHF 流程的完整描述
- [GPT-4 Technical Report](https://arxiv.org/abs/2303.08774)（OpenAI, 2023）——GPT-4 的能力评估
- [Introducing GPT-5](https://openai.com/index/introducing-gpt-5/)（OpenAI, 2025）——GPT-5 的官方发布

### 推荐阅读

- [The Annotated Transformer](http://nlp.seas.harvard.edu/2018/04/03/attention.html)（Harvard NLP）——带代码的 Transformer 教程
- [What is ChatGPT Doing and Why Does It Work?](https://writings.stephenwolfram.com/2023/02/what-is-chatgpt-doing-and-why-does-it-work/)（Stephen Wolfram）——面向大众的通俗解释
- [State of GPT](https://karpathy.ai/stateofgpt.pdf)（Andrej Karpathy）——GPT 训练的完整技术概述

## 相关页面

- [Transformer 架构详解](/ai/tech/transformer)
- [Attention 机制演进](/ai/tech/attention)
- [RLHF 与人类反馈强化学习](/ai/tech/rlhf)
- [AI Agent 架构](/ai/tech/agent)
- [模型微调技术](/ai/tech/fine-tuning)
- [提示工程（Prompt Engineering）](/ai/tech/prompt-engineering)
- [模型评估方法](/ai/tech/evaluation)
- [Claude 系列](/ai/models/claude)
- [DeepSeek 系列](/ai/models/deepseek)
- [Gemini 系列](/ai/models/gemini)
- [AI 知识体系](/ai/index)

---

> 此页面为 [AI 知识体系](/ai/index) 的一部分，内容持续更新中。最后更新：2026 年 5 月。

