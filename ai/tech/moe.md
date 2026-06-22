---
title: "Mixture of Experts (MoE)"
path: "ai/tech/moe"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:36.071Z"
---
# Mixture of Experts (MoE)

> MoE（Mixture of Experts，专家混合模型）是一种通过稀疏激活实现模型容量扩展的神经网络架构设计范式。其核心思想是将模型分解为多个"专家"子网络，在每次推理时仅激活其中一部分，从而在不显著增加计算成本的前提下大幅提升模型的参数容量。这一架构在大语言模型时代得到了广泛应用，代表性工作包括 Switch Transformer、GLaM、Mixtral 8x7B 以及 DeepSeek 系列的 MoE 架构。

## 概述

传统的稠密（Dense）大语言模型在扩展时面临一个根本矛盾：模型参数量越大，表达能力越强，但计算成本也线性增长。MoE 通过条件计算（Conditional Computation）打破了这一瓶颈——模型总参数可以非常大（如万亿级别），但每次推理只使用其中的一小部分。

从概念上讲，MoE 层包含 $N$ 个独立的"专家"网络和一个门控（Gating/Router）网络。输入 token 经过门控网络，被路由到 $k$ 个专家（通常 $k=1$ 或 $k=2$），只有被选中的专家参与计算。这种"稀疏激活"机制使得 MoE 模型在计算效率上接近一个 $k \times$（单专家参数量）的小模型，而在表达能力上接近一个 $N \times$（单专家参数量）的大模型。

### 核心思想：稀疏激活与条件计算

稀疏激活是 MoE 区别于稠密模型的根本特征。设一个 MoE 层有 $N$ 个专家 $E_1, E_2, \ldots, E_N$，每个专家是一个前馈网络（通常是 MLP/FFN）。对于输入 token $x \in \mathbb{R}^d$，门控网络 $G$ 计算一个概率分布，选择 top-$k$ 个专家：

$$
G(x) = \text{softmax}(\text{topk}(W_g \cdot x, k))
$$

其中 $\text{topk}(v, k)$ 将向量 $v$ 中除了最大的 $k$ 个值外的所有值设为 $-\infty$，使 softmax 后这些位置为 0。该层的输出为被选专家的加权和：

$$
y = \sum_{i=1}^{N} G(x)_i \cdot E_i(x)
$$

由于 $G(x)_i$ 中只有 $k$ 个非零值，实际计算量仅为 $k$ 个专家的前向传播，而非 $N$ 个。

### 为何需要 MoE

MoE 的动机可以归纳为以下三点：

1. **突破计算瓶颈**：稠密模型的计算量与参数量成正比，MoE 允许参数量远超计算量，实现"大参数、小计算"。
2. **提升模型容量**：更多专家意味着更强的表达能力，可以记住和泛化更多模式。
3. **训练效率**：在相同 FLOPs 预算下，MoE 模型可以比稠密模型取得更好的性能——例如，Switch Transformer 在相同训练成本下比 T5 快 7 倍的训练速度并获得相当的或更好的质量。

## 技术原理

### 门控机制（Routing / Gating）

门控网络是 MoE 的核心组件，负责决定每个 token 应该由哪些专家处理。常见的门控策略包括：

#### Top-k 门控

经典 Shazeer 等人（2017）提出的 top-$k$ 门控：

$$
G(x) = \text{softmax}(\text{TopK}(x \cdot W_g, k))
$$

其中 $\text{TopK}(v, k)_i = v_i$ 如果 $v_i$ 在 top-$k$ 中，否则为 $-\infty$。

Switch Transformer（Fedus et al., 2021）使用了 $k=1$ 的简化版本，称为 Top-1 门控，也称为 Switch Routing。这一简化极大地简化了负载均衡和专家容量管理，同时保持了不错的性能。

#### Top-2 门控

GShard（Lepikhin et al., 2020）和早期的 MoE 论文通常使用 $k=2$：

- 主专家（primary expert）：权重最高的专家，接收完整的 $x$
- 辅助专家（auxiliary expert）：权重次高的专家，接收 $x$ 的简化版本或完整 $x$

Mixtral 8x7B 采用了 Top-2 门控，每个 token 激活 2 个专家。

#### Soft MoE

Ramachandran 等人（2023）提出的 Soft MoE 用"软"分配替代了离散的 token-to-expert 分配：每个专家维护 $k$ 个"槽位"（slot），token 以加权平均的方式分配到各槽位。这种方法避免了离散路由带来的负载均衡难题。

### 负载均衡（Load Balancing）

MoE 面临的核心工程挑战之一：门控网络可能倾向于将几乎所有 token 路由到少数几个专家，导致这些专家过载而其他专家闲置。负载均衡的目标是让 token 在各专家之间均匀分布。

#### 辅助损失（Auxiliary Loss）

最常用的方法是引入负载均衡辅助损失。Switch Transformer 的版本是：

$$
\mathcal{L}_{\text{aux}} = \alpha \cdot N \cdot \sum_{i=1}^{N} f_i \cdot P_i
$$

其中 $f_i$ 是被路由到专家 $i$ 的 token 占比，$P_i$ 是门控网络分配给专家 $i$ 的平均概率，$\alpha$ 是损失权重（通常取 $10^{-2}$ 量级）。该损失鼓励每个专家收到相似数量的 token。

#### DeepSeek 系列中的负载均衡

DeepSeek 在其 MoE 架构中引入了更精细的负载均衡策略：

- **DeepSeek-V2**: 引入了专家级和路由级两个层级的负载均衡损失
- **DeepSeek-V3**: 采用辅助 loss-free 策略，通过动态偏置（dynamic bias）来调节专家选择概率

#### 专家容量（Expert Capacity）

专家容量限制了每个专家最多能处理的 token 数量。设 $T$ 为 batch 中的总 token 数，$N$ 为专家数，$c$ 为容量因子（capacity factor），则每个专家的容量为：

$$
\text{capacity} = \left\lceil c \cdot \frac{T}{N} \right\rceil
$$

当 $c=1.0$ 时，理想均匀分布下每个专家恰好处理 $T/N$ 个 token。实际中 $c$ 通常设为 1.25 左右以允许一定的不均衡。超出容量的 token 会被丢弃或走残差连接（drop path）。较低的 $c$ 值减少计算浪费，但可能丢弃过多 token；较高的 $c$ 值保留更多信息但计算更昂贵。

### 专家类型

MoE 中的专家通常是以下两种类型之一：

1. **FFN 专家**：前馈网络（MLP），一般使用 SwiGLU 或 GEGLU 激活函数，扩展为 $d_{\text{ff}}$ 的隐藏维度。在 Transformer 中，MoE 替代了 FFN 子层，而 Attention 子层保持稠密。

2. **Attention 专家**：尝试将 MoE 应用于 Attention 的变体，但较为少见。

#### 细粒度专家（Fine-grained Experts）

DeepSeek-V2 提出了"细粒度专家"的概念——将专家数量增加到极大规模（如 DeepSeek-V2 有 160+ 专家），但每个专家的参数量减小。这种方法允许更灵活的路由和更高的激活稀疏度。

#### 共享专家（Shared Expert）

在 DeepSeek-V2/V3 的设计中，除了细粒度路由专家外，还包含独立的"共享专家"——所有 token 都会经过共享专家处理，确保基本表示能力的稳定。这种设计兼顾了共享知识和专业化知识。

## 关键论文与模型

### Shazeer et al. (2017): Outrageously Large Neural Networks

这是最早将 MoE 引入深度学习的重要工作。作者在 LSTM 中应用稀疏门控 MoE，展示了将模型容量扩展到数千亿参数的可能性。主要贡献包括：

- 正式提出稀疏门控 MoE 的数学框架
- 引入 noisy top-$k$ 门控和负载均衡损失
- 证明了训练时可以扩展到 137B 参数而计算量接近稠密模型

### GShard (Lepikhin et al., 2020)

Google 将 MoE 思想应用到 Transformer 架构中，提出 GShard 系统。主要贡献：

- 在机器翻译任务上使用 MoE Transformer，参数量达到 600B
- 引入了 Top-2 门控
- 设计了高效的分布式通信方案（All-to-All）
- 提出了随机路由、容量管理等工程技巧

```
GShard MoE 层的分布式计算流程：

输入 tokens → 门控网络 → 分组/路由 → All-to-All 通信
                                         ↓
                                  各设备上的专家计算
                                         ↓
                           All-to-All 通信 → 合并输出
```

### Switch Transformer (Fedus et al., 2021)

这是 MoE 领域最具影响力的工作之一，Google 将其扩展到万亿参数规模。

**核心创新**：
- **Switch Routing**：使用 top-1 门控（$k=1$），极大简化了计算和通信
- **简化负载均衡**：每个 token 只路由到一个专家，负载均衡更为直观
- **大规模验证**：成功训练了 1.6T 参数的 Switch Transformer-C

**关键成果**：

在相同 FLOPs 预算下，Switch Transformer 比 T5-Large 在训练速度上快 7 倍，同时在 SuperGLUE 等基准上取得相当的精度。在 30 种任务中有 29 种达到或超过 T5-Large 的性能。

### GLaM (Google, 2021)

GLaM（Generalist Language Model）是 Google 训练的包含 1.2T 参数（其中 64 个专家）的 MoE 模型。核心贡献在于：

- **高效率**：GLaM 使用 1/3 的 GPT-3 训练能耗，在 29 个基准上超过 GPT-3
- **稀疏激活**：每次推理仅激活 64 个专家中的 2 个，激活参数量约 96.6B
- **100% 可复用**：GLaM 的训练基础设施完全基于 TPU v4

### Mixtral 8x7B (Mistral AI, 2023)

这是将 MoE 落地到实际产品的里程碑式工作。Mixtral 8x7B 包含 8 个 7B 参数专家，但每次推理仅激活 2 个。

**关键特性**：
- 总参数：~47B，激活参数：~13B
- 推理速度接近 13B 稠密模型，性能接近或超过 Llama 2 70B
- 支持多语言，包含 32k 上下文窗口
- 作为开源模型发布，极大推动了 MoE 的普及

Mixtral 8x7B 证明了一个简洁的结论：MoE 架构在以稠密模型 1/4 的计算成本下，可以达到接近 5 倍参数稠密模型的性能。

### DeepSeek 系列 MoE 架构

DeepSeek 在 MoE 架构上做出了一系列重要创新：

#### DeepSeek-MoE (DeepSeek, 2023)

- 引入"细粒度专家"分割，将传统一个大型 FFN 拆分为多个小型专家
- 引入"共享专家"，所有 token 共享一个专家（处理通用知识）+ 路由专家（处理专用知识）
- 在同等计算预算下，DeepSeek-MoE 16B 在 2 倍速度下达到 DeepSeek 稠密版本的水平

#### DeepSeek-V2

- 延续细粒度专家设计，扩展到 236B 总参数（21B 激活参数）
- 引入 Multi-head Latent Attention (MLA) 优化 KV Cache
- 采用了两个层级的负载均衡机制

#### DeepSeek-V3

- 671B 总参数，37B 激活参数
- 使用 256 个细粒度路由专家 + 1 个共享专家
- 采用无辅助 loss 的负载均衡策略
- 配合 MoE 的高效训练策略，支持 FP8 混合精度训练
- 性能达到甚至超越 GPT-4 水平

```
DeepSeek-V3 MoE 架构概览：

输入 → [Transformer Layers × 67]
         │
         ├── Layer MHA (Multi-Head Attention)  ← 稠密
         │
         ├── MoE FFN Layer:
         │     输入 → 门控网络 → Top-2 选专家
         │         ├── 共享专家（所有 token 必过）
         │         └── 2/256 路由专家（按 token 选择）
         │
         └── RMS Norm + Residual
```

### Qwen 与 MoE

- **Qwen1.5-MoE-A2.7B**：阿里推出的 MoE 模型，2.7B 激活参数，总参数约 14.3B
- **Qwen2-MoE**：基于 Qwen2 的 MoE 变体
- 采用更小的 ranker router + 专家共享策略

### 其他值得关注的 MoE 模型

| 模型 | 组织 | 总参数 | 激活参数 | 专家数 | 激活专家数 |
|------|------|--------|----------|--------|-----------|
| Switch Transformer | Google | 1.6T | ~1.2B/1.5B | 2048 | 1 |
| GLaM | Google | 1.2T | 96.6B | 64 | 2 |
| Mixtral 8x7B | Mistral | 47B | 13B | 8 | 2 |
| Mixtral 8x22B | Mistral | 141B | 39B | 8 | 2 |
| DeepSeek-V2 | DeepSeek | 236B | 21B | ~160+ | 6-8 |
| DeepSeek-V3 | DeepSeek | 671B | 37B | 257 | 9 |
| Qwen2-MoE | Alibaba | ~14B | ~2.7B | - | - |
| DBRX | Databricks | 132B | 36B | 16 | 4 |
| JetMoE | MIT/CMU | 8B | 2B | - | - |

## 训练技术

### 分布式训练与通信

MoE 的分布式训练面临独特的挑战：门控后的 token 需要从原始 GPU 被发送到专家所在的 GPU，这一通信模式被称为 **All-to-All**。

#### 基于 All-to-All 的专家并行

在专家并行（Expert Parallelism）中，不同专家被放置在不同 GPU 上。token 分配流程如下：

```
Step 1: 每个 GPU 上的 token 经门控选择
Step 2: 根据选择结果，token 通过 All-to-All 发送到目标 GPU
Step 3: 目标 GPU 上的专家处理 token
Step 4: 处理结果通过 All-to-All 返回原始 GPU
```

这种方法的通信复杂度与 batch size 和专家数成正比，是大规模 MoE 训练的主要瓶颈之一。

#### DeepSeep-V3 的通信优化

DeepSeek-V3 对其分布式训练架构做了多项优化：

- **跨节点 All-to-All**：使用 IB（InfiniBand）实现高效的跨节点通信
- **计算-通信重叠**：将通信操作与 Attention 计算重叠，减少等待时间
- **分组路由**：减少通信颗粒度，降低通信开销

### 负载均衡训练策略

除了辅助损失外，还有多种策略用于改善 MoE 的负载均衡：

1. **随机路由（Random Routing）**：以一定概率随机替换 Top-2 中的次优专家，增加探索性
2. **专家正则化（Expert Regularization）**：对专家参数添加额外的正则化惩罚，鼓励每位专家学习不同的知识
3. **专家容量调度（Capacity Scheduling）**：训练早期使用更大的容量因子，后期逐步减小

### Token 丢弃策略

当某个专家接收的 tokens 超过其容量时，超额 tokens 的处理策略：

1. **丢弃并跳过**：残差连接直接绕过 MoE 层（Simple）
2. **丢弃但记录**：记录被丢弃的 token，但不影响最终 loss（会导致训练信号缺失）
3. **反弹路由**：将超容 tokens 重新路由到其他有容量的专家
4. **动态容量**：根据实际负载动态调整专家容量

## 推理优化

### 专家预加载与缓存

MoE 推理时，如果所有专家都需要加载到显存，对显存的要求会非常高。常用优化策略：

- **专家 LRU 缓存**：只在显存中保留最近使用的专家，其他专家从 CPU 内存或 SSD 换入
- **专家预取**：基于历史路由模式预测即将需要的专家，提前加载
- **动态加载**：根据当前推理任务仅加载可能用到的专家

### 批量推理优化

- **同质化批处理（Homogeneous Batching）**：将路由到同一专家的 tokens 合并处理，提高计算效率和矩阵利用率
- **异步流水线**：对不同 expert group 的计算进行流水线重叠

### 稀疏注意力结合

MoE 可以与其他稀疏机制组合使用：

- **Sparse Attention + MoE**：Attention 也使用稀疏模式（如 Longformer、BigBird 的局部注意力），结合 MoE 进一步降低计算量
- **Mixture of Attention Heads**：也有工作探索在 Attention head 层应用 MoE

## 优势与局限

### 核心优势

1. **计算效率高**：以远小于总参数量所对应计算成本获得大模型容量
2. **参数利用率**：不同专家可以专业化学习不同领域知识
3. **易于扩展**：增加专家数即可提升容量，无需重新设计架构
4. **任务适应性强**：不同任务可以激活不同专家，存在隐式的任务路由

### 主要局限

1. **通信瓶颈**：All-to-All 通信随着专家数和集群规模增长成为主要瓶颈
2. **负载不均衡**：训练中某些专家可能长时间得不到充分利用
3. **微调复杂**：全参数微调 MoE 模型需要管理专家间的协调；LoRA 微调也需要额外考虑专家适配器
4. **推理显存大**：虽然激活参数少，但全部专家仍需加载到显存中（除非使用动态卸载）
5. **微调不稳定**：MoE 在微调时可能发生"专家崩溃"——某些专家完全不被路由
6. **知识冲突**：不同专家学到的知识之间可能存在冲突，需要门控网络有效协调

## 与稠密模型的对比

| 维度 | 稠密模型 | MoE 模型 |
|------|---------|----------|
| 总参数 | $P_{\text{dense}}$ | $N \times P_{\text{expert}}$ |
| 激活参数 | $P_{\text{dense}}$ | $k \times P_{\text{expert}}$ |
| 前向 FLOPs | $O(P_{\text{dense}})$ | $O(k \times P_{\text{expert}})$ |
| 显存需求 | $O(P_{\text{dense}})$ | $O(N \times P_{\text{expert}})$（全加载时）|
| 训练速度 | 基准 | 2-7× 更快（相同质量目标）|
| 推理延迟 | 基准 | 相近激活参数大小 |
| 微调稳定性 | 稳定 | 需额外注意负载均衡 |
| 可解释性 | 一般 | 可通过专家路由 pattern 分析 |

从经验上看，在相同的训练 FLOPs 预算下，MoE 模型通常可以达到比稠密模型更高的质量；或者说，在达到相同质量的前提下，MoE 模型所需的训练成本仅为稠密模型的 1/3 到 1/7。

## 实际应用案例

### MoE 在工业界的部署

1. **OpenAI GPT-4**：据多方推测，GPT-4 采用 MoE 架构，包含 8 个 220B 专家，共计约 1.8T 参数
2. **Google Gemini**：据推测也使用了 MoE 架构
3. **Mistral 系列**：Mixtral 8x7B 和 8x22B 是开源的 MoE 模型代表
4. **DeepSeek-V2/V3**：目前中国最具代表性的 MoE 开源模型，DeepSeek-V3 已开源
5. **Databricks DBRX**：企业级 MoE 模型，强调可定制性

### 代码示例：简化的 MoE 实现

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class MoELayer(nn.Module):
    def __init__(self, d_model, d_ff, num_experts, top_k=2, capacity_factor=1.25):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.capacity_factor = capacity_factor

        # 门控网络
        self.gate = nn.Linear(d_model, num_experts, bias=False)

        # 专家网络（通常使用 SwiGLU FFN）
        self.experts = nn.ModuleList([
            nn.Sequential(
                nn.Linear(d_model, d_ff * 2, bias=False),  # SwiGLU 需要 2× 的中间维度
            ) for _ in range(num_experts)
        ])
        # 输出投影（每个专家一个）
        self.output_proj = nn.ModuleList([
            nn.Linear(d_ff, d_model, bias=False) for _ in range(num_experts)
        ])

    def forward(self, x):
        # x: (batch, seq_len, d_model)
        batch_size, seq_len, d_model = x.shape
        x_flat = x.view(-1, d_model)  # (batch*seq_len, d_model)

        # 门控计算
        gate_logits = self.gate(x_flat)  # (total_tokens, num_experts)
        gate_probs = F.softmax(gate_logits, dim=-1)

        # Top-k 专家选择
        top_k_vals, top_k_indices = torch.topk(gate_probs, self.top_k, dim=-1)

        # 简化：直接取 top-k 专家的加权和
        # 实际中需要处理专家容量、load balancing 等
        weighted_output = torch.zeros_like(x_flat)

        for expert_idx in range(self.num_experts):
            # 找到选择了该专家的 tokens
            mask = (top_k_indices == expert_idx).any(dim=-1)
            if not mask.any():
                continue

            selected_tokens = x_flat[mask]
            # 获取对应权重
            expert_mask = top_k_indices == expert_idx
            weights = top_k_vals[expert_mask]

            # 专家前向（SwiGLU 激活）
            hidden = self.experts[expert_idx](selected_tokens)
            # SwiGLU: hidden = activated × gate
            hidden_act = F.silu(hidden[:, :hidden.shape[-1]//2])
            hidden_gate = hidden[:, hidden.shape[-1]//2:]
            hidden_out = hidden_act * hidden_gate

            # 输出投影
            expert_out = self.output_proj[expert_idx](hidden_out)

            # 加权合并
            weighted_output[mask] += weights.unsqueeze(-1) * expert_out

        return weighted_output.view(batch_size, seq_len, d_model)
```

**注意**：以上是一个简化实现，省略了专家容量管理、负载均衡损失和分布式通信等关键工程组件。实际生产环境的 MoE 实现要复杂得多。

## 最新进展与趋势

### 2023-2025 年关键发展

1. **更细粒度的 MoE**：从大专家到小专家，专家数量不断增加（DeepSeek-V3 已有 256+ 个路由专家）
2. **共享专家的普及**：DeepSeek 系列的"共享专家"设计被多篇后续工作跟进
3. **MoE 与多模态融合**：MSRA 的 MoE-LLaVA 等将 MoE 应用于多模态大模型
4. **更高效的训练策略**：FP8 混合精度训练使 MoE 训练更为高效
5. **开源 MoE 生态**：Mixtral、DeepSeek 等开源 MoE 模型推动社区发展

### 未来方向

1. **动态专家分配**：根据输入复杂度动态调整专家数，而非固定的 top-k
2. **层级 MoE**：不仅能在 FFN 层使用 MoE，还扩展到 Attention 层和其他组件
3. **MoE 与检索增强**：结合 RAG 和 MoE，专家可以关联特定知识库
4. **端侧 MoE**：在移动端和设备端部署轻量 MoE 模型
5. **专家安全隔离**：不同专家承载不同领域知识，实现更可控的安全对齐

## 主要挑战与未来展望

MoE 架构从 Shazeer 2017 年的初步探索到 Switch Transformer 的突破，再到 DeepSeek-V3 展示的世界级能力，已经在理论和实践上都证明了其巨大价值。当前，MoE 面临的挑战正从"能否工作"转向"如何更好工作"：

- **通信优化**是硬件层面需要持续解决的瓶颈
- **微调与对齐**需要新的方法论
- **专家专业化程度**的可解释性分析仍处于早期

可以预见，在未来几年内，大多数顶级大语言模型都将采用某种形式的 MoE 或稀疏化设计。MoE 已被证明是通往超大规模 AI 模型最务实的技术路线之一。

---

> 此页面为 [AI 知识体系](/ai/index) 的一部分。
>
> 参考资料：
> - Shazeer et al. (2017). Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer
> - Lepikhin et al. (2020). GShard: Scaling Giant Models with Conditional Computation and Automatic Sharding
> - Fedus et al. (2021). Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity
> - Du et al. (2021). GLaM: Efficient Scaling of Language Models with Mixture-of-Experts
> - Jiang et al. (2024). Mixtral of Experts
> - DeepSeek-AI (2024). DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model
> - DeepSeek-AI (2024). DeepSeek-V3 Technical Report

