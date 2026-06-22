---
title: "微调"
path: "ai/dl/fine-tuning"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:22.697Z"
---
# 微调

**微调（Fine-tuning）** 是指在预训练模型（Pre-trained Model）的基础上，使用特定领域或任务的数据对模型参数进行进一步训练，使其适应特定下游任务的技术。微调是迁移学习（Transfer Learning）的核心实践，它使得大规模预训练的知识能够高效迁移到具体应用中，大幅降低了对标注数据和计算资源的需求。

## 背景与动机

### 为什么需要微调？

在大模型时代之前，训练一个高性能的深度学习模型通常需要：
- 大量标注数据（数十万至数百万样本）
- 强大的计算资源（多GPU训练数天至数周）
- 专业的调参经验

这使得许多中小团队和个人开发者难以训练出高质量的模型。预训练 + 微调范式的出现彻底改变了这一局面：

1. **知识迁移**：预训练模型已在海量数据上学习了通用特征表示，微调只需少量数据就能适配新任务
2. **计算效率**：微调的计算成本通常只有预训练的 1%～10%
3. **数据效率**：相比从零训练，微调所需的数据量可降低 90% 以上
4. **泛化能力**：预训练模型学到的是通用知识，在小数据集上微调也不容易过拟合

**一个具体的数据对比**：以 BERT-base 在 SST-2 情感分类任务为例——从零训练需 67K 标注样本达到 90% 准确率，而微调仅需 500 样本即可达到 88%，5K 样本达到 92.5%（接近全量 93% 的上限）。

### 与特征提取的区别

在深度学习领域，另一种利用预训练模型的方式是**特征提取（Feature Extraction / Frozen Backbone）**：

| 维度 | 特征提取 | 全量微调 |
|------|---------|---------|
| 预训练参数 | 冻结（不更新） | 全部更新 |
| 新增加模块 | 分类头/任务头 | 可选 |
| 计算成本 | 较低 | 较高 |
| 任务适配度 | 一般 | 高 |
| 数据需求 | 可更少 | 较多 |
| 典型场景 | 视觉特征提取 | LLM指令微调 |

实践中两者可以组合：先用特征提取快速验证任务可行性（数分钟级别），若性能不足再切换到全量微调。

## 微调的核心原理

### 学习过程的形式化描述

给定一个在源任务上预训练的模型，参数为 $\theta_{\text{pre}}$。对于一个目标任务，我们有一个标注数据集 $\mathcal{D} = \{(x_i, y_i)\}_{i=1}^{N}$。微调的目标是找到新的参数 $\theta$，使得在目标任务上的损失最小化：

$$
\theta_{\text{ft}} = \arg\min_{\theta} \frac{1}{N} \sum_{i=1}^{N} \mathcal{L}(f(x_i; \theta), y_i) + \lambda \| \theta - \theta_{\text{pre}} \|_2^2
$$

其中第二项是一个可选的**参数距离正则项**（类似弹性权重巩固 EWC），防止参数偏离预训练初始点过远导致灾难性遗忘。

**具体数值例子**：假设我们在 ImageNet 上预训练了一个 ResNet-50，想用它来分类医疗影像中的肺炎类型（3类）。从零训练的收敛速度约需 200 epoch（Top-1 准确率从 15% → 78%），但用微调方式只需要 20～30 epoch（从 78% → 92%），且最终准确率高出 14 个百分点。

### 特征空间对齐

微调之所以有效，是因为预训练模型已经学到了通用的特征层次。以 CNN 为例：
- **浅层（Layer 1-3）**：学到边缘、纹理、颜色等低级特征（几乎不用改变，学习率可设为 0.1x）
- **中层（Layer 4-7）**：学到形状、图案等中级语义（部分改变，学习率设为 0.5x）
- **深层（Layer 8+）**：学到任务相关的抽象概念（需要较大调整，学习率设为 1.0x）

这解释了为什么在微调时，通常对浅层使用较小的学习率，而对深层使用较大的学习率——一种称为**分层学习率（Layer-wise Learning Rate Decay, LLDR）** 的技术。

### 微调过程中的损失景观

微调时模型参数从预训练点 $\theta_{\text{pre}}$ 开始更新。研究发现，预训练点处于一个相对平坦的局部极小值附近，这使得微调更加稳定。从随机初始化开始则很可能落入不同的、更尖锐的极小值：

| 初始化方式 | 收敛速度 | 最终性能 | 对学习率敏感度 |
|-----------|---------|---------|--------------|
| 随机初始化 | 慢（200+ epoch） | 低 | 高（易发散） |
| 预训练权重 | 快（20-30 epoch） | 高 | 低（较鲁棒） |
| 预训练 + 渐进解冻 | 适中（40-50 epoch） | 更高 | 很低 |

## 微调的主要范式

### 全量微调（Full Fine-tuning）

全量微调是指对预训练模型的所有参数都进行更新。这是最直接的微调方式，也是表达能力最强的方式。

**优点**：
- 模型可以完全适应目标任务的分布
- 理论上可以达到最优性能
- 没有额外的结构开销

**缺点**：
- 每个任务需要保存一份完整的模型副本（对于 LLM，这意味着数百 GB 存储）
- 计算成本高（反向传播需要计算所有参数的梯度）
- 在小数据集上容易过拟合
- 可能导致灾难性遗忘（Catastrophic Forgetting）

**典型应用**：
- BERT 在 GLUE 基准上的微调
- ResNet 在特定图像分类任务上的微调
- 早期的 GPT 模型微调

### 参数高效微调（Parameter-Efficient Fine-Tuning, PEFT）

PEFT 是近年来发展迅速的微调范式，旨在仅更新少量参数（通常占总参数的 0.1%～2%）就能达到接近全量微调的性能。

PEFT 的核心思想是：预训练模型的参数空间是高度冗余的，任务特定的知识可以"注入"到一个低维子空间中。

**所有主流 PEFT 方法概览**：

| 方法 | 提出时间 | 更新参数占比 | 推理额外开销 | 与全量性能差距 | 适用场景 |
|------|---------|-------------|-------------|--------------|---------|
| Adapter | 2019 | 0.5%～5% | 10%～30% 延迟 | 0.5%～2% | 中小模型 |
| Prefix Tuning | 2021 | 0.01%～0.1% | 无（改计算图） | 1%～3% | 生成任务 |
| Prompt Tuning | 2021 | <0.01% | 无 | 1%～5%（大模型收敛） | LLM |
| LoRA | 2021 | 0.01%～1% | 零（可合并） | 0.1%～1% | 信息量任务 |
| P-Tuning v2 | 2022 | 0.01%～0.1% | 无 | 0%～1% | NLU |
| IA3 | 2022 | <0.01% | 零（可合并） | 0.5%～2% | 极大模型 |
| QLoRA | 2023 | 0.01%～1% | 零（可合并） | 0.5%～2% | 资源受限 |
| DoRA | 2024 | 0.01%～1% | 零（可合并） | 优于 LoRA ~1.5% | 追求极致 |

## LoRA（Low-Rank Adaptation）

LoRA 是目前最流行的 PEFT 方法之一，由 Hu 等人于 2021 年提出。

### 核心思想

LoRA 假设预训练权重的更新量具有低秩性质。对于预训练权重矩阵 $W \in \mathbb{R}^{d \times k}$，其更新量 $\Delta W$ 可以分解为两个低秩矩阵的乘积：

$$
W' = W + \Delta W = W + BA, \quad B \in \mathbb{R}^{d \times r}, A \in \mathbb{R}^{r \times k}
$$

其中秩 $r \ll \min(d, k)$（通常取 4、8 或 16）。在训练过程中，$W$ 被冻结，只更新 $A$ 和 $B$ 中的参数。

### 参数量计算

以 LLaMA-7B 的注意力层为例：
- 原始 $W_Q$ 维度：$4096 \times 4096$，参数量约 16.8M
- 使用 LoRA（$r=8$）：$A$ 为 $8 \times 4096$，$B$ 为 $4096 \times 8$，总参数量约 65K
- 参数缩减比：约 0.39%

这意味着原来需要微调约 16.8M 参数，现在只需要调整约 65K 参数。扩展到整个模型的注意力层（32 层 × 4 个权重矩阵），总更新参数比例约 0.06%。

**具体数值例子**：
假设我们微调一个 LLaMA-7B 模型到法律问答任务：
- 全量微调：更新 7B 参数，每 epoch 需要约 112 GB GPU 显存（使用 AdamW + 梯度检查点）
- LoRA（r=8，仅注意力的 $W_Q, W_K, W_V, W_O$）：更新约 4.2M 参数，仅需约 24 GB GPU 显存
- 训练速度：全量微调约 0.5 samples/sec/GPU，LoRA 约 2.5 samples/sec/GPU（5x 加速）

### LoRA 的训练与推理

**训练阶段**：
```python
# 伪代码：LoRA 前向传播
def forward(x, W, A, B, scale=1.0):
    # W: frozen pretrained weight
    # A, B: trainable low-rank matrices
    h = x @ W.T          # 原始路径（冻结）
    h += (x @ A.T) @ B.T * scale  # LoRA 路径（可训练）
    return h
```

**推理阶段**：
```python
# 推理时合并：W_merged = W + B @ A * scale
W_merged = W + (B @ A) * scale
# 之后就是普通的前向传播，零额外延迟
h = x @ W_merged.T
```

这意味着 LoRA 在推理阶段**零额外开销**——这是它相比 Adapter 的一大优势。对于生产部署，可以在微调完成后一次性合并权重，然后就像使用原始模型一样进行推理。

### 秩的选择

| 秩 $r$ | 训练参数量（LLaMA-7B 全部注意力层） | 相对全量微调性能 | 典型应用场景 |
|--------|-------------------------------------|-----------------|-------------|
| 1      | ~0.5M                               | 85%～90%        | 资源极度受限 |
| 4      | ~2.1M                               | 93%～96%        | 通用推荐 |
| 8      | ~4.2M                               | 96%～98%        | 大多数任务 |
| 16     | ~8.4M                               | 97%～99%        | 需要高精度 |
| 32     | ~16.8M                              | 98%～99.5%      | 分布偏移大的任务 |

实验表明，$r=8$ 是性价比最高的选择，继续增大 $r$ 带来的收益递减。

### lora_alpha 的选择

`lora_alpha` 控制 LoRA 更新量的缩放比例。其效果取决于实际的缩放公式：

$$
\text{scale} = \frac{\text{lora\_alpha}}{r}
$$

建议值：`lora_alpha = 2 × r`（即 scale = 2）。实践中常用的组合：

| r | lora_alpha | scale | 典型模型 |
|---|-----------|-------|---------|
| 8 | 16 | 2 | LLaMA, Mistral |
| 8 | 32 | 4 | 需更大更新量 |
| 16 | 32 | 2 | GPT-2, BERT |
| 64 | 128 | 2 | 视觉模型 |

### LoRA 的目标模块选择

对于 Transformer 架构，不同注意力模块对微调的重要性不同：

| 目标模块组合 | 参数量（LLaMA-7B） | 相对性能 | 说明 |
|-------------|-------------------|---------|------|
| 仅 $W_Q$ | 约 1M | 89% | 最基础配置 |
| $W_Q + W_V$ | 约 2M | 94% | 原始论文默认 |
| $W_Q + W_K + W_V + W_O$ | 约 4.2M | 97% | 常见最佳选择 |
| 全部（含 FFN） | 约 16.8M | 98% | 接近全量 |

近年来的研究（如 LLaMA-Factory 的实验）表明，在 $W_Q$ 和 $W_V$ 的基础上额外添加 $W_O$ 和 **FFN 的 gate_proj / up_proj** 可获得更好的效果。

## LoRA 的变体与改进

### QLoRA（Quantized LoRA）

QLoRA 是 LoRA 的量化变体，由 Dettmers 等人于 2023 年提出，进一步降低了微调大模型的内存需求。

**技术要点**：
1. **4-bit NormalFloat 量化**：将预训练模型权重量化为 4-bit，比 8-bit 节省一倍显存
2. **双重量化**：对量化常数再进行一次量化，进一步减少内存占用
3. **分页优化器**：利用 CPU 内存交换，处理 GPU 显存溢出

QLoRA 的显存占用对比（以 LLaMA-7B 为例）：

| 方法 | 训练显存 | 相对全量微调 | 单卡可行性 |
|------|---------|-------------|-----------|
| 全量微调（FP16） | ~112 GB | 100% | 需 8x A100 |
| LoRA（FP16） | ~24 GB | 21% | RTX 4090 |
| QLoRA（4-bit NF4） | ~8 GB | 7% | RTX 3090/4090 |
| QLoRA（4-bit + 分页优化器） | ~6 GB | 5% | RTX 3060 |

**实际案例**：使用 QLoRA 在单张 RTX 4090（24GB）上微调 LLaMA-13B 模型：
- 基础模型大小：约 26 GB（FP16）
- QLoRA 后：约 9 GB（4-bit）
- 可用的训练批量大小：8～16（取决于序列长度）
- 训练时间：约 2～3 天完成一个领域适配（10K 样本，3 epoch）

### DoRA（Weight-Decomposed Low-Rank Adaptation）

DoRA (Liu et al., 2024) 将预训练权重分解为幅度和方向两部分，仅对方向部分应用低秩更新：

$$
W' = m \cdot \frac{W + \Delta W}{\|W + \Delta W\|_c}, \quad m \in \mathbb{R}^{1 \times k}
$$

其中 $m$ 是可学习的幅度向量，$\|\cdot\|_c$ 是列向量范数。相比 LoRA，DoRA 在 LLaMA/Llama-2 上的平均性能提升约 1.5%，且不增加推理延迟。

**为什么有效**：研究发现，预训练权重的幅度和方向对任务适配的影响是不同的。DoRA 通过分离两者，允许更细粒度的控制。

### AdaLoRA（Adaptive Budget Allocation）

AdaLoRA (Zhang et al., 2023) 不是手动为所有层分配相同的秩，而是**自动根据每层的重要性分配不同的秩**：

- 对重要层分配更大的秩（更多参数预算）
- 对不重要层分配更小的秩（甚至降为 0）

核心机制：使用 SVD 分解 $\Delta W = P \Lambda Q$，其中 $\Lambda$ 是奇异值对角矩阵，通过惩罚不重要奇异值来实现自动剪枝。

**实验对比**（在 GLUE 基准上）：

| 方法 | 总参数量 | 平均 GLUE 得分 | 相比全量 |
|------|---------|---------------|---------|
| 全量微调 | 100% | 86.4 | 基准 |
| LoRA (r=8, 所有层) | 0.13% | 85.8 | -0.6 |
| AdaLoRA (平均 r=6) | 0.10% | 86.1 | -0.3 |
| AdaLoRA (平均 r=4) | 0.07% | 85.7 | -0.7 |

AdaLoRA 用更少的参数达到了比均匀 LoRA 更好的效果。

### VeRA（Vector-based Random Adaptation）

VeRA (Kopiczko et al., 2023) 进一步压缩 LoRA 的参数量，通过共享随机投影 + 可训练的**缩放向量**实现：

$$
\Delta W = \Lambda_a A \Lambda_b B
$$

其中 $\Lambda_a, \Lambda_b$ 是**对角缩放矩阵**（仅含对角元素，可训练），$A, B$ 是固定的随机矩阵。

相比 LoRA 的参数压缩：

| 方法 | 可训练参数（LLaMA-7B） | 推理可合并 |
|------|----------------------|-----------|
| LoRA (r=8) | ~4.2M | ✅ |
| VeRA | ~0.13M | ✅ |
| 压缩比 | 32x | - |

VeRA 在参数量仅为 LoRA 的 1/32 的情况下，在多项任务上达到 LoRA 90%～95% 的性能，特别适合部署到边缘设备。

## Adapter 方法

Adapter 是在 Transformer 层中插入小型瓶颈网络（Bottleneck）的方法。

### 结构设计

每个 Transformer 层中插入两个 Adapter 模块：
1. **Adapter after Multi-Head Attention**：在注意力层之后
2. **Adapter after FFN**：在前馈网络之后

每个 Adapter 的结构：
$$
\text{Adapter}(x) = \text{GeLU}(x W_{\text{down}} + b_{\text{down}}) W_{\text{up}} + b_{\text{up}} + x
$$

其中 $W_{\text{down}} \in \mathbb{R}^{d \times m}$，$W_{\text{up}} \in \mathbb{R}^{m \times d}$，瓶颈维度 $m \ll d$（通常取 64～256）。残差连接确保训练稳定性。

### Adapter vs LoRA

| 维度 | Adapter | LoRA |
|------|---------|------|
| 参数量 | 约 0.5%～5% | 约 0.01%～1% |
| 推理延迟 | 增加约 10%～30%（串行结构） | 无额外延迟（可合并） |
| 插入位置 | Attention + FFN 后 | Attention 权重矩阵 |
| 表达能力 | 非线性（含激活函数） | 线性低秩变换 |
| 训练稳定性 | 较高 | 对学习率敏感 |

**实验对比**（GLUE 基准平均分，RoBERTa-base）：

| 方法 | 参数量 | GLUE 平均 | 推理延迟 |
|------|--------|----------|---------|
| Full Fine-tuning | 100% | 86.4 | 1.0x |
| Adapter (m=64) | 0.8% | 85.7 | 1.15x |
| Adapter (m=256) | 3.2% | 86.1 | 1.28x |
| LoRA (r=8) | 0.1% | 85.8 | 1.0x |
| LoRA (r=16) | 0.2% | 86.0 | 1.0x |

### Adapter 的变体：AdapterFusion 与 AdapterDrop

**AdapterFusion**（Pfeiffer et al., 2021）允许在推理时组合多个任务的 Adapter，实现多任务学习中的知识共享，而不需要重新训练：

```
h = LayerNorm(Adapter_A(h) + Adapter_B(h) + ... + Adapter_N(h))
```

**AdapterDrop**（Rücklé et al., 2021）在推理时随机丢弃低层 Adapter，以换取更快的推理速度：

| 丢弃策略 | 推理加速 | 性能损失 |
|---------|---------|---------|
| 不丢弃 | 1.0x | 0% |
| 丢弃前 6 层 | 1.35x | -0.3% |
| 丢弃前 12 层 | 1.70x | -1.2% |

## Prefix Tuning 与 Prompt Tuning

这两类方法通过在输入前缀或模型内部添加可学习的"软提示"（Soft Prompts）来实现微调。

### Prefix Tuning

Prefix Tuning 在每一层 Transformer 的 Key 和 Value 之前添加可学习的前缀向量。具体来说，对于第 $i$ 层，在 $K$ 和 $V$ 矩阵前拼接前缀 $P_i \in \mathbb{R}^{l \times d}$：

$$
K' = [P_i^{(k)}; K], \quad V' = [P_i^{(v)}; V]
$$

其中 $l$ 是前缀长度（通常取 10～200），$d$ 是隐藏维度。

**前缀长度的选择**：

| 前缀长度 $l$ | 参数增量 | 性能（E2E 基准） | 备注 |
|-------------|---------|-----------------|------|
| 10 | 0.01% | 68.3 | 小任务尚可 |
| 50 | 0.05% | 69.8 | 大多数任务够用 |
| 100 | 0.1% | 70.2 | 推荐值 |
| 200 | 0.2% | 70.3 | 边际收益递减 |

**一个直观理解**：前缀相当于给模型提供了一组"隐式 task-specific 上下文"，让每一层的自注意力机制在处理输入时，能"看到"这些任务特定的隐式指令。

### Prompt Tuning

Prompt Tuning 是在输入层添加可学习的软提示 token，特点是**更简单**——只在输入层添加：

```
Input = [soft_prompt_1, soft_prompt_2, ..., soft_prompt_l, actual_input]
```

优势对比 Prefix Tuning：
- 参数更少（只有输入层的 prompt embedding）
- 输出空间的自由度更小，不容易过拟合
- 在不同任务间迁移更简单（只需替换 prompt embedding）

**一个关键的观察**：Prompt Tuning 在模型规模增大时性能显著提升。Lester et al. (2021) 发现当模型参数超过 10B 时，Prompt Tuning 的性能收敛到全量微调——这意味着对于大规模 LLM，仅调整输入层的 soft prompt 就足够了。

| 模型规模 | Prompt Tuning vs 全量微调 | 参数量 |
|---------|------------------------|-------|
| T5-Small (60M) | -10% | 2K |
| T5-Base (220M) | -6% | 4K |
| T5-Large (770M) | -3% | 10K |
| T5-XL (3B) | -1% | 20K |
| T5-XXL (11B) | ≈ 持平 | 40K |

### P-Tuning

P-Tuning 是清华大学提出的方法，通过引入 LSTM 或 MLP 来生成更有表达力的 soft prompt：

$$
h_i = \text{LSTM}_{\phi}(h_{i-1}, [\text{CLS}; p_{i-1}])
$$

其中 $p_i$ 是第 $i$ 个 soft prompt token 的 embedding，$\phi$ 是可训练参数。

P-Tuning v2 进一步将 soft prompt 扩展到所有 Transformer 层（与 Prefix Tuning 类似），在自然语言理解任务上表现出色。在 SuperGLUE 基准上，P-Tuning v2 以仅 0.1% 的参数量达到了全量微调 99% 的性能。

## IA3（Infused Adapter by Inhibiting and Amplifying Inner Activations）

IA3 (Liu et al., 2022) 是极简的 PEFT 方法——它只在每一层的 Key、Value 和 FFN 输出上引入可学习的**缩放向量**：

$$
K' = l_k \odot K, \quad V' = l_v \odot V, \quad \text{FFN}_{\text{out}}' = l_{\text{ff}} \odot \text{FFN}_{\text{out}}
$$

其中 $l_k, l_v, l_{\text{ff}} \in \mathbb{R}^d$ 是逐元素缩放向量，$\odot$ 表示逐元素乘法。

**IA3 的极致参数效率**：

| 模型 | 全量参数量 | IA3 可训练参数 | 占比 |
|------|-----------|---------------|------|
| T5-base | 220M | 2.1K | 0.001% |
| T5-large | 770M | 4.6K | 0.0006% |
| T5-XXL | 11B | 20.5K | 0.0002% |

在推理时 $\{l_k, l_v, l_{\text{ff}}\}$ 可以合并到原始权重中，**零额外开销**。IA3 特别适合超大规模模型（50B+）的场景，其中即使 LoRA 的数百 MB 参数也显得过多。

## 微调超参数选择

| 超参数 | 推荐范围 | 说明 |
|--------|---------|------|
| 学习率 | 1e-5～5e-5（全量）/ 1e-4～1e-3（LoRA） | 全量微调用较小学习率，PEFT 用较大 |
| 批量大小 | 8～128 | 受显存限制，梯度累积可模拟大批量 |
| 训练轮数 | 2～5（对话）/ 5～20（分类） | 对话任务 2～3 epoch 即可，易过拟合 |
| 权重衰减 | 0.01～0.1 | 防止过拟合的关键正则化项 |
| 学习率调度 | Cosine Decay / Linear Warmup | Warmup 比例 3%～10% 的总步数 |
| 最大梯度范数 | 1.0 | 梯度裁剪防止梯度爆炸 |

**学习率选择经验法则**：
- 全量微调 BERT 系列：$2 \times 10^{-5}$（Batch=16）
- 全量微调 GPT 系列：$1 \times 10^{-5}$（Batch=32）
- LoRA 微调 LLaMA 系列：$2 \times 10^{-4}$（r=8）
- Adapter 微调：$1 \times 10^{-4}$（m=64）

**一个具体的调参案例**：使用 LoRA 微调 LLaMA-2-7B 到医疗问答任务：

| 学习率 | 批量大小 | Epoch 2 准确率 | Epoch 5 准确率 | 是否过拟合 |
|--------|---------|--------------|--------------|-----------|
| 5e-5 | 16 | 76.3% | 79.1% | 否 |
| 1e-4 | 16 | 78.5% | 81.2% | 轻微 |
| 2e-4 | 16 | **80.1%** | 82.0% | 适当 |
| 5e-4 | 16 | 76.8% | 73.5% | ✅ 严重过拟合 |
| 2e-4 | 8 | 78.9% | 81.0% | 正常 |
| 2e-4 | 32 | **80.3%** | 82.2% | 最佳 |

最佳配置为 lr=2e-4, batch_size=32（通过梯度累积实现）。

## 灾难性遗忘

灾难性遗忘（Catastrophic Forgetting）是微调中最大的挑战之一。当模型在目标数据集上训练过多轮次时，会逐渐丢失在预训练阶段学到的通用知识。

**经典案例**：
微调 GPT-3 到医疗问答任务：
- Epoch 1：医疗准确率 82%，通用问答能力保留 91%
- Epoch 3：医疗准确率 89%，通用问答能力保留 78%
- Epoch 5：医疗准确率 91%，通用问答能力保留 62%
- Epoch 10：医疗准确率 90%，通用问答能力保留 43%

**缓解策略**：

1. **EWC（Elastic Weight Consolidation）**：
   $$
   \mathcal{L}_{\text{total}} = \mathcal{L}_{\text{task}} + \lambda \sum_i F_i (\theta_i - \theta_i^{\text{pre}})^2
   $$
   其中 $F_i$ 是 Fisher 信息矩阵的对角线元素，衡量每个参数对旧任务的重要性。

2. **混合训练（Replay / Experience Replay）**：
   每隔一定步数混入通用语料数据，比例通常为 10%～30%。

   ```python
   # 混合训练伪代码
   for batch in task_dataloader:
       if random.random() < 0.3:  # 30% 概率用通用数据
           batch = get_generic_data_batch()
       loss = model_train_step(batch)
   ```

3. **学习率退火（Learning Rate Annealing）**：
   使用学习率衰减或提前停止，避免模型在目标分布上"过度适应"。

4. **多任务微调（Multi-task Fine-tuning）**：
   同时用多个相关任务的数据进行微调，强制模型保持泛化能力。

**防止遗忘的实用策略对比**：

| 策略 | 实现复杂度 | 记忆保留 | 任务性能 | 训练成本增加 |
|------|-----------|---------|---------|------------|
| 提前停止（3 epoch） | 低 | 70% | 85% | 0% |
| EWC ($\lambda$=1000) | 中 | 85% | 88% | 5% |
| 混合训练（20% 通用数据） | 低 | 92% | 86% | 25% |
| EWC + 混合训练 | 中高 | 95% | 87% | 30% |
| 多任务微调 | 高 | 88% | 90% | 50% |
| L2 正则化（$\lambda$=0.01） | 低 | 75% | 87% | 0% |

## 微调数据准备指南

高质量微调数据集的关键原则：

```
数据质量检查清单：
✅ 每条数据的目标输出是正确的、无噪声的
✅ 数据覆盖了目标任务的多样化场景
✅ 输入-输出映射关系是明确且一致的
✅ 去除与目标任务无关的冗余信息
✅ 每个类别的样本量均衡（不均衡比不超过 10:1）
⚠️ 如果使用 LLM 生成数据，人工审核至少 50% 的样本
❌ 避免 GPT-4 → GPT-3.5 → 开源模型的多级蒸馏带来的错误传播
```

**数据增强策略**：

| 方法 | 适用场景 | 效果提升 | 实现复杂度 |
|------|---------|---------|-----------|
| 回译（Back Translation） | 文本分类 | +2%～5% | 中 |
| EDA（Easy Data Augmentation） | 短文本分类 | +1%～3% | 低 |
| Mixup / CutMix | 图像分类 | +2%～4% | 低 |
| LLM 生成变体 | 任意 NLP 任务 | +3%～8%（需质量控制） | 高 |

**数据量对微调效果的影响**（以 BERT 在 SST-2 上的实验）：

| 训练样本数 | 全量微调准确率 | LoRA (r=8) 准确率 |
|-----------|--------------|------------------|
| 500 | 88.2% | 87.5% |
| 2K | 90.1% | 89.3% |
| 5K | 91.5% | 90.8% |
| 10K | 92.3% | 91.7% |
| 67K（全部） | 93.0% | 92.4% |

即使在只有 500 样本的极端情况下，LoRA 仍能达到 87.5% 的准确率，体现了 PEFT 在小数据场景下的价值。

## 微调评估体系

### 评估维度

1. **任务性能**：目标任务的准确率、F1、BLEU、Rouge-L 等指标
2. **泛化能力**：模型在保留的验证集上的表现
3. **遗忘程度**：在预训练基准上的性能下降程度
4. **鲁棒性**：对对抗样本、噪声输入的处理能力
5. **效率**：训练时间、推理延迟、显存占用

### 基准测试

| 基准 | 适用场景 | 评估内容 | 典型模型 |
|------|---------|---------|---------|
| GLUE / SuperGLUE | NLU | 文本分类、推理 | RoBERTa, DeBERTa |
| MMLU | LLM | 多学科知识（57门课） | LLaMA, GPT |
| HumanEval | 代码 | 代码生成（164题） | CodeLlama, StarCoder |
| MT-Bench | 对话 | 多轮对话质量（80问） | GPT-4, Vicuna |
| AlpacaEval | 指令 | 指令遵循 | LLaMA-2-chat |

### 微调评估的常见陷阱

| 陷阱 | 错误做法 | 正确做法 |
|------|---------|---------|
| 数据泄露 | 训练集和验证集来自同一来源但未去重 | 用 Exact Match 或 n-gram 去重 |
| 过度的早停 | 在验证集上早停后报告验证集性能 | 保留独立的测试集 |
| 指标误用 | 在不平衡数据集上使用准确率 | 使用 Macro F1 或 ROC-AUC |
| 遗忘忽略 | 只报告目标任务性能 | 同时报告通用基准性能 |
| 超参数过拟合 | 为每个任务单独调参并报告最佳结果 | 报告固定超参数下的平均性能 |

## LLM 微调实践

### 指令微调（Instruction Fine-tuning）

指令微调是使 LLM 能够遵循人类指令的关键技术。其核心是将各种任务统一为"指令-输入-输出"格式：

```
### 指令：
总结以下文本的主要内容。

### 输入：
人工智能是一门研究、开发用于模拟、延伸和扩展人类智能的理论...

### 输出：
本文介绍人工智能的定义、研究范围和应用领域。
```

**数据规模**：指令微调通常需要 1K～50K 条指令数据，远超传统微调所需的数据量。

**数据质量的重要性**：

| 数据集 | 数据量 | 质量 | 微调后性能（AlpacaEval） |
|--------|-------|------|------------------------|
| Alpaca (GPT-3.5 生成) | 52K | 中等 | 35.6% |
| Self-Instruct (GPT-3.5 生成) | 52K | 中等 | 32.5% |
| LIMA | 1K（人工精选） | 高 | 43.8% |
| ShareGPT | 58K（用户对话） | 高 | 48.2% |

可见，**数据质量比数据量更重要**。LIMA 只用 1K 条精选数据就超越了 52K 的 Alpaca 数据集。这被称为"Less Is More for Alignment"现象。

### 在线微调（Online / Continual Fine-tuning）

在大模型部署场景中，模型需要持续从用户反馈中学习。在线微调的关键挑战：
- 数据流中的分布偏移
- 防止遗忘的 replay buffer 管理
- 避免从对抗性输入中学习

### 代理微调（Proxy Fine-tuning）

代理微调使用一个小模型（"代理"）在目标数据上微调，然后将更新量迁移到大模型，避免了大模型直接微调的计算开销。这在大模型 API 微调场景中尤其有价值。数学上：

$$
\theta_{\text{target}} = \theta_{\text{base}} + \alpha \cdot (\theta_{\text{proxy\_ft}} - \theta_{\text{proxy\_base}})
$$

其中 $\alpha$ 是迁移强度系数，控制小模型更新量对大模型的映射幅度。

### 分布式微调策略

不同规模的模型推荐的分布式策略：

| 模型规模 | 推荐策略 | GPU 配置 | 预期训练速度 |
|---------|---------|---------|------------|
| <1B | 单卡 DDP | 1-4 GPU | 快速 |
| 1B-7B | DeepSpeed ZeRO Stage 2 + LoRA | 1-4 GPU | 数小时 |
| 7B-13B | DeepSpeed ZeRO Stage 3 + QLoRA | 1-4 GPU | 数小时至天 |
| 13B-70B | FSDP + QLoRA | 4-8 GPU | 数天 |
| 70B+ | Megatron-LM + TP + PP | 8+ GPU | 数周 |

**实际配置示例**（微调 LLaMA-2-7B，100K 样本，3 epoch）：

| 配置 | GPU | 训练时间 | 显存/GPU |
|------|-----|---------|---------|
| DDP + LoRA (r=8) | 4x A100-80G | ~1.5h | 32 GB |
| ZeRO-3 + LoRA (r=16) | 2x A100-80G | ~3h | 48 GB |
| QLoRA (4-bit, r=16) | 1x A100-80G | ~4h | 18 GB |
| QLoRA (4-bit, r=16) | 1x RTX 4090 | ~6h | 16 GB |

## 主流微调框架

### Hugging Face PEFT

[Hugging Face PEFT](https://github.com/huggingface/peft) 是最流行的 PEFT 框架，支持 LoRA、QLoRA、Adapter、Prefix Tuning 等多种方法。

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import LoraConfig, get_peft_model, TaskType

# 1. 加载基础模型
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf",
    torch_dtype="auto",
    device_map="auto"
)

# 2. 配置 LoRA
lora_config = LoraConfig(
    r=8,
    lora_alpha=32,        # 缩放参数，通常 r 的 2～4 倍
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj", "gate_proj", "up_proj", "down_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type=TaskType.CAUSAL_LM
)

# 3. 应用 LoRA
model = get_peft_model(model, lora_config)
print(f"可训练参数：{model.num_parameters(only_trainable=True):,}")
print(f"总参数：{model.num_parameters():,}")
print(f"可训练比例：{model.num_parameters(only_trainable=True) / model.num_parameters() * 100:.2f}%")
```

### Unsloth

[Unsloth](https://github.com/unslothai/unsloth) 是一个专门优化 LoRA 和 QLoRA 训练速度的框架，通过手动优化的 CUDA 内核实现 2x 速度提升。

性能对比（LLaMA-7B QLoRA 训练）：

| 框架 | 训练速度 | 显存占用 |
|------|---------|---------|
| Hugging Face PEFT | 基准 | 基准 |
| Unsloth | **2.1x** | 减少约 20% |
| Axolotl | 1.3x | 基准 |

### OpenAI Fine-tuning API

OpenAI 提供了商用模型的微调 API，适用于 GPT-3.5、GPT-4 等：

```json
// 训练数据格式（JSONL）
{"messages": [{"role": "system", "content": "你是一个医疗助手"}, 
               {"role": "user", "content": "感冒了应该吃什么药？"},
               {"role": "assistant", "content": "建议先休息、多喝水。如症状严重..."}]}
```

OpenAI 微调的成本结构（2024 年）：

| 模型 | 训练费（/1K token） | 推理费（/1K token） |
|------|-------------------|-------------------|
| GPT-3.5 Turbo | $0.0080 | $0.0030 |
| gpt-4o-mini | $0.0030 | $0.0015 |
| gpt-4o | $0.0250 | $0.0100 |

## 微调的挑战与限制

### 领域漂移（Distribution Shift）

当目标任务与预训练数据的分布差异过大时，微调的效果会显著下降。例如：
- 预训练于英文新闻语料，微调于中文法律文本
- 预训练于 ImageNet，微调于医学 X 光图像

**一个具体的数据**：将 ViT-L/16（ImageNet-21K 预训练）微调至 ChestX-ray14 医疗影像任务，相比在 ImageNet 上微调，准确率从 91% 降至 83%（下降 8 个百分点）。

**缓解方案**：
- 从领域更接近的基础模型开始（如 PubMedBERT 用于医疗，BioBERT 用于生物医学）
- 逐步解冻策略（先解冻高层，稳定后再解冻中层）
- 增量预训练（先对目标领域数据进行预训练，再微调）

### 微调与对齐的平衡

在 LLM 场景中，指令微调需要在以下目标之间取得平衡：

$$
\max_{\theta} [\text{TaskPerformance}(f_{\theta}) + \alpha \times \text{InstructionFollowing}(f_{\theta}) - \beta \times \text{CatastrophicForgetting}(f_{\theta}) - \gamma \times \text{SafetyDegradation}(f_{\theta})]
$$

实际操作中，典型的工作流是：
1. **基础预训练**：在大规模通用语料上训练
2. **指令微调**：在指令数据上微调（1K～50K 样本）
3. **RLHF 对齐**：基于人类反馈的强化学习
4. **测试时遗忘评估**：在通用基准上验证能力保留程度

### 计算资源需求

不同规模和方法的微调资源需求：

| 方法 | 模型规模 | GPU 数量 | 显存/GPU | 训练时间（1K 样本, 3 epoch） |
|------|---------|---------|---------|---------------------------|
| 全量微调 | BERT-base (110M) | 1 | 16 GB | ~30 min |
| 全量微调 | GPT-3 (175B) | 64 | 80 GB | ~数周 |
| LoRA | LLaMA-7B | 1 | 24 GB | ~2 hours |
| QLoRA | LLaMA-13B | 1 | 24 GB | ~4 hours |
| QLoRA | LLaMA-70B | 4 | 24 GB | ~20 hours |

## 微调在不同领域的典型应用

### 计算机视觉

| 应用场景 | 基础模型 | 微调方法 | 数据量 | 效果提升 |
|---------|---------|---------|-------|---------|
| 医学图像分类 | ResNet-50 (ImageNet) | 全量微调 | 5K | 78% → 92% |
| 目标检测 | ViT (ImageNet-21K) | 全量微调 | 10K | mAP 42 → 56 |
| 语义分割 | SAM (SA-1B) | Adapter | 1K | mIoU 38 → 45 |
| 人脸识别 | ArcFace (百万级) | 部分微调 | 2K/人 | 95% → 97% |

### 自然语言处理

| 应用场景 | 基础模型 | 微调方法 | 数据量 | 效果提升 |
|---------|---------|---------|-------|---------|
| 情感分类 | BERT-base | 全量微调 | 10K | 85% → 93% |
| 命名实体识别 | RoBERTa | LoRA | 5K | F1 82 → 90 |
| 机器翻译 | mT5 | Adapter | 50K | BLEU 28 → 34 |
| 代码生成 | CodeLlama | LoRA | 10K | Pass@1 22% → 31% |

### 多模态

| 模型 | 微调方法 | 典型任务 |
|------|---------|---------|
| CLIP | Prompt Tuning | 零样本分类适配 |
| LLaVA | LoRA | 视觉问答微调 |
| BLIP-2 | Q-Former 微调 | 图像描述生成 |
| Flamingo | Frozen + GATED attention | 少样本视觉推理 |

## 前沿趋势

### 微调的理论基础

近期研究试图从理论上解释 PEFT 为何有效。关键发现包括：

1. **内在维度（Intrinsic Dimension）**：Li et al. (2018) 发现神经网络可以在保持性能的同时被投影到远低维的子空间中训练
2. **与 NTK 的联系**：微调过程可以看作是在 Neural Tangent Kernel 框架下的局部线性化，解释了为什么低秩更新就足够了
3. **信息瓶颈视角**：微调主要调整模型中与任务信息最相关的一小部分参数

### 微调的安全性

随着大模型微调的普及，安全性成为一个日益重要的议题：

- **数据投毒**：训练数据中的恶意样本可能让模型产生不当行为
- **后门攻击**：特定触发词激活的隐藏"后门"行为
- **遗忘攻击**：通过特定训练数据让模型"忘记"安全训练

### 微调的自动化

AutoML 与 NAS 技术在微调中的应用：
- 自动选择 PEFT 方法（AutoPEFT）
- 自动搜索最优秩配置
- 自动数据筛选以最大化微调收益

## 总结

微调是连接通用预训练与特定任务应用的关键桥梁。近年来，以 LoRA 为代表的参数高效微调方法使大模型的适配变得经济可行，推动了 AI 应用的广泛落地。

**关键要点**：
- 微调的核心优势在于知识迁移效率，大幅降低数据与计算需求。一个预训练模型经过微调，仅需 0.1%～1% 的训练数据就可达从零训练 90% 以上的性能
- LoRA 和 QLoRA 使消费级 GPU 上微调大模型成为可能——单张 RTX 4090 即可微调 13B 参数模型
- 数据质量远重要于数据数量——1K 条高质量数据胜过 50K 条低质量数据（LIMA 实验）
- 灾难性遗忘是微调中最需警惕的问题，需通过混合训练、EWC 等策略缓解
- PEFT 方法百花齐放：LoRA 适合通用场景、AdaLoRA 适合自动化、IA3 适合极致压缩、DoRA 适合追求性能
- 微调是将通用 AI 模型转化为专用解决方案的核心技术路径，是连接"可用"和"好用"的桥梁

## 参考资源

- [LoRA: Low-Rank Adaptation of Large Language Models (ICLR 2022)](https://arxiv.org/abs/2106.09685)
- [QLoRA: Efficient Finetuning of Quantized Language Models (NeurIPS 2023)](https://arxiv.org/abs/2305.14314)
- [PEFT: State-of-the-art Parameter-Efficient Fine-Tuning](https://github.com/huggingface/peft)
- [LIMA: Less Is More for Alignment (NeurIPS 2023)](https://arxiv.org/abs/2305.11206)
- [Scaling Down to Scale Up: A Guide to Parameter-Efficient Fine-Tuning (2023)](https://arxiv.org/abs/2303.15647)
- [DoRA: Weight-Decomposed Low-Rank Adaptation (2024)](https://arxiv.org/abs/2402.09353)
- [AdaLoRA: Adaptive Budget Allocation for Parameter-Efficient Fine-Tuning (ICLR 2023)](https://arxiv.org/abs/2303.10512)
- [VeRA: Vector-based Random Adaptation (2023)](https://arxiv.org/abs/2310.11454)
- [IA3: Infused Adapter by Inhibiting and Amplifying Inner Activations (ACL 2022)](https://arxiv.org/abs/2205.05638)
- [LLaMA: Open and Efficient Foundation Language Models (2023)](https://arxiv.org/abs/2302.13971)
- [Prefix-Tuning: Optimizing Continuous Prompts for Generation (ACL 2021)](https://arxiv.org/abs/2101.00190)
- [The Power of Scale for Parameter-Efficient Prompt Tuning (EMNLP 2021)](https://arxiv.org/abs/2104.08691)

