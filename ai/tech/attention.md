---
title: "Attention 机制演进"
path: "ai/tech/attention"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:37.247Z"
---
# Attention 机制演进

> 注意力机制（Attention Mechanism）是现代深度学习中最核心的突破之一。从早期在 Seq2Seq 模型中引入的简单对齐机制，到 Transformer 中的多头自注意力，再到近年来为了效率和长序列而生的各类变体——Attention 的演进史就是大语言模型（LLM）发展的缩影。

---

## 一、核心概念与起源

### 1.1 什么是注意力机制

注意力机制的核心思想源自认知科学中的"视觉注意力"——人类在处理视觉信息时，会有选择性地关注某些区域，而非平等处理全部信息。借鉴这一思路，Attention 让模型能够**动态地加权输入序列的不同部分**，从而聚焦于与当前任务最相关的信息。

从数学上，Attention 可以抽象为一个**查询（Query）在一组键值对（Key-Value pairs）上的加权求和**：

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

其中：
- **Q（Query）**：当前关注的查询向量
- **K（Key）**：输入序列中每个位置的代表向量
- **V（Value）**：输入序列中每个位置的实际信息向量
- **$d_k$**：Key 向量的维度，用于缩放防止 softmax 梯度消失

### 1.2 注意力机制要解决的核心问题

在 Attention 机制出现之前，Seq2Seq 模型使用 RNN/LSTM 的最后一个隐藏状态作为上下文向量，存在以下问题：

| 问题 | 描述 | 影响 |
|------|------|------|
| **信息瓶颈** | 固定长度的上下文向量无法容纳长序列信息 | 长序列翻译质量随长度急剧下降 |
| **梯度消失** | RNN 在反向传播时梯度随距离指数衰减 | 难以捕获长距离依赖关系 |
| **顺序约束** | 必须按时间步依次计算 | 无法并行化，训练速度慢 |

Attention 机制从根本上解决了这些问题：**不再依赖固定维度的向量压缩全部信息，而是让解码器在每一步都能"回看"编码器的全部输出**。

### 1.3 关键里程碑时间线

| 时间 | 论文/工作 | 核心贡献 |
|------|----------|----------|
| 2014 | Bahdanau et al. "Neural Machine Translation by Jointly Learning to Align and Translate" | 首次在 NMT 中加入注意力机制（Additive Attention） |
| 2015 | Luong et al. "Effective Approaches to Attention-based Neural Machine Translation" | 提出 Global/Local Attention 和多种评分函数 |
| 2016 | Xu et al. "Show, Attend and Tell" | 将注意力引入图像描述生成 |
| 2017 | Vaswani et al. "Attention Is All You Need" | **Transformer + Scaled Dot-Product + Multi-Head Attention** |
| 2019 | Transformer-XL / XLNet | 相对位置编码与分段循环 |
| 2019 | ALiBi (Press et al.) | 基于距离的线性偏置位置编码 |
| 2020 | Longformer / BigBird | 稀疏注意力机制（Sliding Window + Global） |
| 2020 | Reformer (Kitaev et al.) | LSH 哈希近似注意力 |
| 2022 | Multi-Query Attention (MQA) | 共享 KV 头，加速推理 |
| 2023 | Grouped-Query Attention (GQA) | 折中方案，MQA 与 MHA 的中间态 |
| 2023 | FlashAttention (Dao et al.) | IO-aware 注意力加速算法 |
| 2023-2024 | Linear Attention、Mamba | 线性复杂度替代方案，状态空间模型 |

---

## 二、Attention 的基础形式与变体

### 2.1 评分函数

Attention 的核心在于如何计算 Query 和 Key 之间的相关性分数。以下是主流评分函数：

#### Additive Attention（Bahdanau Attention）

使用一个前馈网络计算对齐分数：

$$ \text{score}(q, k) = v_a^T \tanh(W_q q + W_k k) $$

- **优点**：表达能力更强，不要求 Q 和 K 维度相同
- **缺点**：计算效率低（需要矩阵乘法 + 非线性激活）
- **历史地位**：首次将注意力引入 NMT 时使用的形式

#### Scaled Dot-Product Attention（Luong 风格/Transformer）

直接计算点积并进行缩放：

$$ \text{score}(q, k) = \frac{q^T k}{\sqrt{d_k}} $$

- **优点**：计算效率极高（现代硬件上矩阵乘法有专门优化）
- **优点**：公式简洁，便于实现和理解
- **为什么缩放**：当 $d_k$ 较大时，点积的方差也大（非零均值），使 softmax 梯度极窄，缩放 $\sqrt{d_k}$ 将方差控制为 1

#### 点积的数学直觉

假设 $q$ 和 $k$ 的元素来自均值为 0、方差为 1 的随机变量。那么：

$$ \text{Var}(q^T k) = \sum_{i=1}^{d_k} \text{Var}(q_i k_i) = d_k $$

标准差不缩放时，softmax 输入会因为方差大而进入饱和区（只有极少数位置有显著梯度）。缩放 $\sqrt{d_k}$ 后：

$$ \text{Var}\left(\frac{q^T k}{\sqrt{d_k}}\right) = 1 $$

#### 其他评分函数

| 函数 | 公式 | 特点 |
|------|------|------|
| 一般形式 | $q^T W_a k$ | 引入可学习矩阵实现非线性变换 |
| 拼接加性 | $v_a^T \tanh(W[q;k])$ | Bahdanau 的变体，将 Q 和 K 拼接 |
| Cosine | $\frac{q^T k}{\|q\|\|k\|}$ | 仅关注方向相似度，忽略长度 |

### 2.2 Soft Attention vs Hard Attention

**Soft Attention（确定性注意力）**

$$ \alpha_i = \text{softmax}(e_i), \quad c = \sum \alpha_i v_i $$

- 所有位置都被加权，梯度可直接传播
- 使用最广泛（Transformer 使用这种）

**Hard Attention（随机注意力）**

- 仅选择概率最大的一个（或采样选择）位置
- 不可微，需要使用 REINFORCE 等强化学习方法训练
- 实际应用中较少见

#### 注意力可视化

实践中通常将注意力权重矩阵 $\alpha$ 可视化（常见于机器翻译论文中），图中可以看到源语言和目标语言之间的词对齐关系。在高层次，注意力矩阵形成了一种隐式的"对齐"映射。

---

## 三、Self-Attention 与 Multi-Head Attention

### 3.1 Self-Attention（自注意力）

Self-Attention 中 Q、K、V 全部来自同一个输入序列：

$$ \text{Output} = \text{softmax}\left(\frac{XW_Q (XW_K)^T}{\sqrt{d_k}}\right) XW_V $$

其中 $X \in \mathbb{R}^{n \times d}$ 是输入序列，$W_Q, W_K, W_V$ 是可学习的投影矩阵。

Self-Attention 通过三个线性投影将输入映射到不同的表示空间。每个位置的输出是所有位置的 V 的加权和，权重由 Q 和 K 的相似度决定。

**Self-Attention 的信息流**：每个位置都能直接"看到"所有其他位置，形成**全连接图**。与 RNN 相比，Self-Attention 的路径长度为 1（任意两个位置之间只需一步），完美解决了长距离依赖问题。

### 3.2 Multi-Head Attention（多头注意力）

Multi-Head Attention 是 Transformer 的关键创新：

$$ \text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, ..., \text{head}_h) W_O $$

其中每个 head 独立计算：

$$ \text{head}_i = \text{Attention}(QW_Q^i, KW_K^i, VW_V^i) $$

**关于 head 数 $h$ 与维度 $d_k$**：通常 $h \cdot d_k = d_{\text{model}}$，即当 $h$ 增加时，每个 head 的维度相应减小，保持总计算量基本不变。例如 GPT-3 使用 96 个 head，每个 head 的维度为 128。

**为什么需要多头？**

- **不同的关注模式**：不同 head 学习不同的注意力模式（语法关系、语义关系、位置关系等）
- **集成效应**：多个 head 的预测做"模型集成"，提升稳定性和性能
- **表示子空间**：每个 head 可以特征化输入的不同子空间

有研究（Clark et al., 2019）通过对 BERT 的注意力分析发现：
- 某些 head 专门关注句法关系（如动词-宾语）
- 某些 head 关注位置邻近关系
- 某些 head 关注意义上更相关但不邻近的词

**实际配置参考**：

| 模型 | $d_{\text{model}}$ | Head 数 $h$ | 每 head 维度 |
|------|---------|----------|------------|
| BERT-Base | 768 | 12 | 64 |
| BERT-Large | 1024 | 16 | 64 |
| GPT-3 | 12288 | 96 | 128 |
| LLaMA-7B | 4096 | 32 | 128 |
| LLaMA-65B | 8192 | 64 | 128 |

### 3.3 Masked Self-Attention

在语言建模（自回归生成）中，模型不能看到未来的 token。因此引入 Mask：

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}} + M\right) V $$

其中 $M$ 是一个上三角矩阵，元素为 $-\infty$（或一个非常大的负数）：

$$
M_{ij} = \begin{cases}
0 & \text{if } i \geq j \\
-\infty & \text{if } i < j
\end{cases}
$$

这样在 softmax 后，未来位置的权重变为 0，模型只能关注当前及之前的位置。这种 Mask 在训练和推理时都使用。

### 3.4 交叉注意力（Cross-Attention）

Cross-Attention 在编码器-解码器结构中使用：**Q 来自一个序列（如解码器输出），K 和 V 来自另一个序列（如编码器输出）**。

典型应用：
- **机器翻译**：解码器查询编码器的隐藏状态
- **Image Captioning**：文本解码器查询图像编码器的 CNN 特征
- **多模态模型**：文本查询图像/音频表示

在 Transformer 解码器中，每个解码器层包含两层 Attention：
1. **Masked Self-Attention**：解码器对自己输出的注意力（带因果 mask）
2. **Cross-Attention**：解码器对编码器输出的注意力

---

## 四、位置编码与 Attention

Self-Attention 本身是**置换不变的**（permutation-invariant）——如果将输入序列打乱，输出的每个位置的表示也打乱。这意味着模型完全不知道词语的顺序。因此必须注入位置信息。

### 4.1 Absolute Positional Encoding（绝对位置编码）

**Sinusoidal Positional Encoding（Transformer 原始方案）**

$$ \text{PE}_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right) $$

$$ \text{PE}_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right) $$

**特点**：
- 不同频率对应不同维度：低频编码长距离，高频编码短距离
- 无需学习，可外推到训练时未见过的序列长度
- 每个维度都是连续频率的正/余弦波

**Learned Positional Encoding（BERT/ALBERT）**

- 位置编码作为可学习参数矩阵 $\in \mathbb{R}^{n_{\text{max}} \times d}$
- 优点：更灵活，可由下游任务自适应调整
- 缺点：**不能外推**到训练时的最大长度之外

### 4.2 旋转位置编码（RoPE）

RoPE（Rotary Position Embedding）是目前**最流行的位置编码方案**，被 LLaMA、Qwen、GLM 等多数主流模型采用。

**核心思想**：通过旋转矩阵将位置信息注入 Query 和 Key：

$$ f_q(x_m, m) = R_{\Theta, m} W_q x_m $$

$$ f_k(x_n, n) = R_{\Theta, n} W_k x_n $$

其中 $R_{\Theta, m}$ 是旋转矩阵，对向量实施与位置 $m$ 相关的旋转：

$$ R_{\Theta, m} = \begin{pmatrix}
\cos m\theta_1 & -\sin m\theta_1 & 0 & \cdots & 0 \\
\sin m\theta_1 & \cos m\theta_1 & 0 & \cdots & 0 \\
0 & 0 & \cos m\theta_2 & \cdots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & \cos m\theta_{d/2}
\end{pmatrix} $$

**RoPE 的核心性质**：$q_m^T k_n$ 的值仅依赖于**相对位置** $m - n$，而非绝对位置。这带来了很好的长度外推能力。

**实际使用时的实现技巧**：通过复数乘法高效实现，不需要显式构建大矩阵：

```python
def apply_rope(x, position_ids, theta=10000.0):
    """x: (batch, seq_len, num_heads, head_dim)"""
    seq_len = x.shape[1]
    head_dim = x.shape[-1]
    
    # 预计算频率
    freqs = 1.0 / (theta ** (torch.arange(0, head_dim, 2).float() / head_dim))
    
    # 计算每个位置的旋转角度
    positions = position_ids.float()
    angles = positions[:, None] * freqs[None, :]  # (batch, head_dim/2)
    
    # 复数旋转实现
    cos = torch.cos(angles).unsqueeze(-1).repeat(1, 1, 2)
    sin = torch.sin(angles).unsqueeze(-1).repeat(1, 1, 2)
    
    # 奇偶交错旋转
    x_rotated = torch.cat([
        -x[..., 1::2], x[..., ::2]
    ], dim=-1)
    
    return x * cos + x_rotated * sin
```

### 4.3 ALiBi（Attention with Linear Biases）

ALiBi 是另一种位置编码方案，简单高效：

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}} + m \cdot \text{slope} \cdot [-|i - j|]\right) V $$

**核心思想**：去掉位置编码，在注意力分数上直接加上基于距离的线性偏置。$m$ 是每个 head 的斜率（按几何级数递减），距离越远的 token 偏置越大。

**ALiBi 的优势**：
- 极好的长度外推能力（训练 2048，推理可达 4096+）
- 计算开销极小（仅加一个偏置矩阵）
- 不需要学习位置编码参数

ALiBi 被 BLOOM 等模型采用。

### 4.4 位置编码对比

| 方案 | 外推能力 | 计算开销 | 主流应用 |
|------|---------|---------|---------|
| Sinusoidal | 好 | 极低 | 原始 Transformer |
| Learned | 无 | 低 | BERT |
| RoPE | **优秀** | 中 | **LLaMA, Qwen, GLM, Mistral** |
| ALiBi | **优秀** | 极低 | BLOOM, MPT |
| XL/RoPE + NTK-aware | 极佳 | 中低 | 上下文扩展到 128K+ |

### 4.5 长度外推技术

由于训练序列长度有限，推理时需要处理更长的上下文。常见的长度外推方法：

1. **NTK-aware Scaling**：调整 RoPE 的频率，使角度在长序列时更"平滑"
2. **YaRN**（Yet another RoPE extensioN method）：结合 NTK 和温度缩放
3. **Linear Scaling**：均匀拉伸位置索引 $\text{pos}' = \frac{L_{\text{max}}}{T} \cdot \text{pos}$
4. **Dynamic NTK**：根据实际序列长度动态调整缩放因子

实践证明，**NTK-aware + YaRN 组合**能够将 4K 训练的模型外推到 128K 以上。

---

## 五、Attention 的效率优化

随着模型层数和上下文长度增长，标准 Attention 的 $O(n^2)$ 复杂度成为关键瓶颈。以下技术应对这一挑战。

### 5.1 Multi-Query Attention (MQA)

MQA 是 LLaMA 原始版本采用的高效方案之一，在推理场景下显著加速。

**标准 Multi-Head Attention**：每 head 有独立的 K 和 V 投影

$$ \text{head}_i = \text{Attention}(QW_Q^i, KW_K^i, VW_V^i) $$

**MQA**：所有 head 共享相同的 K 和 V

$$ K = XW_K, \quad V = XW_V, \quad \text{head}_i = \text{Attention}(QW_Q^i, K, V) $$

**为什么 MQA 节约推理内存？**
- 在自回归推理中，需要缓存每个 head、每层的 K,V（KV Cache）
- 标准 MHA 的 KV Cache 大小为 $2 \times n_{\text{layers}} \times n_{\text{heads}} \times \text{seq\_len} \times d_{\text{head}}$
- MQA 将 KV Cache 压缩为原来的 $1/n_{\text{heads}}$

**性能影响**：
- 训练质量轻微下降（约 0.5-1%）
- 推理速度提升 2-5 倍（取决于 batch size 和序列长度）
- 常用于"服务端推理优化"场景

### 5.2 Grouped-Query Attention (GQA)

GQA 是 MQA 与 MHA 的折中方案，由 Google 在 2023 年提出。

**核心思想**：将 $h$ 个 head 分成 $g$ 组，组内共享 KV：

$$ G = \frac{H}{g}, \quad K_j = XW_{K_j}, \quad V_j = XW_{V_j} \quad (j = 1, ..., g) $$

**GQA 的自由度**：
- $g = H$ → 标准 MHA
- $g = 1$ → MQA
- $g = 8$ 或 $g = 4$ → 常见折中方案

**实际配置对比**：

| 模型 | 参数量 | Attention 类型 | KV Head 数 |
|------|--------|---------------|-----------|
| LLaMA-7B | 7B | MHA | 32 |
| LLaMA-2-70B | 70B | GQA (8组) | 8 |
| LLaMA-3-8B | 8B | GQA (8组) | 8 |
| LLaMA-3-70B | 70B | GQA (8组) | 8 |
| Falcon-180B | 180B | MQA | 1 |
| Mistral-7B | 7B | GQA (8组) | 8 |

从 LLaMA-2 开始，**GQA 已成为大型 LLM 的默认选择**。

### 5.3 FlashAttention

FlashAttention（Dao et al., 2022, 2023, FlashAttention 2 & 3）是革命性的 Attention 加速算法，不改变数学结果但大幅加速计算。

**核心洞察**：标准 Attention 的计算瓶颈不在 GPU 算力（FLOPs），而在**显存带宽**（memory bandwidth）。Attention 计算分为两个步骤：

1. $S = QK^T$（矩阵乘法，计算密集）
2. $\text{softmax}(S)V$（softmax + 另一个矩阵乘法）

在标准实现中，$S$ 矩阵需要写入 HBM（高带宽显存），再读回来用于第二步。这浪费了大量带宽。

**FlashAttention 的做法**：
1. 将 $Q, K, V$ 分块（tiling）
2. 在 SRAM（更快的片上缓存）中完成软最大值计算
3. 无需在 HBM 中物化完整的 $S$ 矩阵

**FlashAttention 的数学技巧——安全 softmax**：

传统 softmax 计算：
$$ \text{softmax}(x_i) = \frac{e^{x_i}}{\sum_j e^{x_j}} $$

在线 softmax 分块计算：
1. 对每个块计算局部最大值和归一化和
2. 合并时重新调整：$\text{softmax} = e^{x_i - m} / \sum e^{x_j - m}$

```python
# FlashAttention 的在线 softmax 核心思想（简化版）
def online_softmax_attn(Q_block, K_block, V_block, prev_out, prev_max, prev_sum):
    """合并在线 softmax 的计算"""
    # 计算当前块
    S_block = Q_block @ K_block.T
    local_max = S_block.max(dim=-1, keepdim=True)  # 按行的最大值
    
    # 指数化
    exp_S = torch.exp(S_block - local_max)
    local_sum = exp_S.sum(dim=-1, keepdim=True)
    
    # 合并：调整 prev 的状态
    new_max = torch.max(prev_max, local_max)
    reweight = torch.exp(prev_max - new_max)
    
    # 计算当前块对输出的贡献
    output_block = exp_S @ V_block * (local_sum ** -1)
    
    # 合并 prev_out 和 output_block
    # … (实际实现更复杂，含递归合并)
```

**FlashAttention 版本演进**：

| 版本 | 改进 | 加速比（vs PyTorch） |
|------|------|------------------|
| v1 | 基本 tiling + online softmax | 2-4x |
| v2 | 减少非矩阵乘操作，优化 warp 调度 | 3-6x |
| v3 | 利用 Hopper GPU 新特性 | 6-9x |

**使用方式**：FlashAttention 已被集成到主流框架中。

```python
# PyTorch 2.0+ 原生支持（基于 FlashAttention）
import torch.nn.functional as F

# 自动使用 FlashAttention（满足条件时）
with torch.backends.cuda.sdp_kernel(enable_flash=True):
    output = F.scaled_dot_product_attention(q, k, v, is_causal=True)
```

FlashAttention 已成为现代 Attention 加速的标准工具，直接写 CUDA 的效率天花板。

### 5.4 KV Cache 优化

在自回归推理中，为每个新生成 token 重新计算所有历史位置的 K 和 V 是浪费的。KV Cache 通过存储已计算的 K,V 值来避免重复计算。

**KV Cache 工作原理**：

$$ K^{\text{cache}}_{t} = \text{Concat}(K^{\text{cache}}_{t-1}, K_t) $$

$$ V^{\text{cache}}_{t} = \text{Concat}(V^{\text{cache}}_{t-1}, V_t) $$

$$ \text{Attention}_t = \text{softmax}\left(\frac{q_t K^{\text{cache}}_t}{\sqrt{d_k}}\right) V^{\text{cache}}_t $$

**KV Cache 大小估算**：

$$ \text{Size}_{\text{KV Cache}} = 2 \times n_{\text{layers}} \times n_{\text{heads}} \times \text{seq\_len} \times d_{\text{head}} \times 2 \text{ bytes (FP16)} $$

以 LLaMA-3-70B 为例（FP16, 80层, 8 KV heads, 128 head_dim）：
- 4K 序列：$2 \times 80 \times 8 \times 4096 \times 128 \times 2 \approx \text{1.34 GB}$
- 128K 序列：约 42 GB

这就是为什么长上下文推理对显存需求极大。

**KV Cache 优化技术**：

1. **MQA/GQA**：减少 KV heads → Cache 成倍缩小
2. **KV Cache Quantization**：INT8/FP8 量化（损失少量精度，节省 50% 空间）
3. **Key-Value Eviction**：对长上下文有选择地丢弃不重要的 KV
4. **Page Attention (vLLM)**：非连续显存管理，消除内存碎片

### 5.5 Paged Attention / vLLM

PagedAttention 是 vLLM 推理框架的核心创新，灵感来自操作系统的虚拟内存分页。

**核心思想**：KV Cache 的内存管理与操作系统虚拟内存类似：
- 将 KV Cache 分成固定大小的"页"（block）
- 使用页表映射逻辑位置到物理显存位置
- 支持 Copy-on-Write 优化

**带来的好处**：
- **零碎片**：消除了 KV Cache 的显存碎片（传统实现中每个序列预分配最大长度）
- **更高的吞吐量**：可同时服务更多请求
- **动态内存分配**：按需分配，不浪费
- **高效的内存共享**：多个 beam search 候选可以共享部分 KV Cache

**性能提升**：vLLM 的 PagedAttention 相比 HuggingFace Transformers 的原始实现，吞吐量提升 **2-4 倍**，成为最流行的推理引擎之一。

---

## 六、稀疏 Attention 与线性复杂度 Attention

对于超长序列（如 100K+ tokens），即使是 FlashAttention 优化的 $O(n^2)$ 也难以为继。以下方法尝试降低复杂度。

### 6.1 稀疏 Attention

稀疏 Attention 的核心思想是：**一个 token 不需要关注所有其他 token**，可以选择性地关注。

#### Sliding Window Attention

只关注当前位置前后固定窗口内的 token：

$$ \text{Attn}(i) = \text{softmax}\left(\frac{q_i K_{[i-w, i+w]}^T}{\sqrt{d_k}}\right) V_{[i-w, i+w]} $$

- **复杂度**：$O(n \cdot w)$，其中 $w$ 为窗口大小
- **缺点**：信息只能通过多层窗口的一层层传播，类似 CNN 的感受野

**滑动窗口 Attention 的信息传播范围**：经过 L 层 Transformer，每个位置可以"看到"最远 $L \times w$ 距离内的信息。

#### Dilated Attention（膨胀注意力）

类似 CNN 的膨胀卷积，每层使用不同的步长：

- Layer 1: 窗口大小 w，步长 1
- Layer 2: 窗口大小 w，步长 2
- Layer 3: 窗口大小 w，步长 4

**效果**：以对数级代价覆盖全局感受野。

#### Global + Local Attention（Longformer）

混合两种模式：
- **局部注意力**：Sliding Window，处理邻近信息
- **全局注意力**：选定的 token（如 `[CLS]`）关注全序列

**BigBird** 进一步扩展为三种模式：
1. **Sliding Window**：局部邻居（Linear）
2. **Global Token**：部分特殊 token 关注全局
3. **Random Attention**：随机选取若干位置，增加信息连接

**BigBird 复杂度**：从 $O(n^2)$ 降至 $O(n)$，在长文本分类、QA 任务上效果接近 Full Attention。

### 6.2 线性 Attention

线性 Attention 尝试完全移除 softmax，从而允许改变计算顺序：

$$ \text{Attention}(Q, K, V) = \text{softmax}(QK^T / \sqrt{d_k}) V $$

如果去掉 softmax：

$$ \text{Attention}(Q, K, V) \approx \frac{(QK^T)V}{n} $$

关联三个矩阵乘法有结合律：

$$ QK^T V = Q(K^T V) $$

$(K^T V)$ 的复杂度为 $O(d^2)$ 而不是 $O(n^2)$！这就是线性 Attention 的核心。

**关键问题**：softmax 不能直接拆开。解决方案是用**核函数近似** softmax：

$$ \text{Attention}(Q, K, V) \approx \phi(Q) (\phi(K)^T V) $$

其中 $\phi$ 是特征映射函数（如 $\phi(x) = \text{elu}(x) + 1$）。

**Linear Transformer（Katharopoulos et al., 2020）** 使用：

$$ \phi(x) = \text{elu}(x) + 1 $$

**Performer（Choromanski et al., 2020）** 使用：

$$ \phi(x) = \frac{1}{\sqrt{m}} \cdot (\text{random projection}) $$

**线性 Attention 的局限**：

| 问题 | 说明 |
|------|------|
| 近似误差 | 核函数近似劣于精确 softmax |
| 训练不稳定 | 在大模型上训练容易发散 |
| 知识保留 | 在复杂的上下文理解任务上不如标准 Attention |
| 社区接受度 | 被 Mamba 等 SSM 替代方案超越 |

**结论**：纯粹的线性 Attention 在大模型时代并未成为主流，被状态空间模型（Mamba, Mamba-2）和混合架构取代。

### 6.3 状态空间模型（SSM）

严格来说 SSM 不是 Attention 的变体，但它是替代 Attention 解决长序列问题的重要方向。

**Mamba（Gu & Dao, 2023）** 的核心思路：
- 保持一个 **循环状态**（类似 RNN）
- 使用**选择性机制**（输入的线性投影控制状态更新）
- 并行训练（类似 CNN 的复杂度）
- 线性时间推理（$O(n)$）

**Mamba 与 Attention 的对比**：

| 特性 | Self-Attention | Mamba |
|------|---------------|-------|
| 训练复杂度 | $O(n^2)$ | $O(n)$ |
| 推理复杂度 | $O(n)$ (带 KV Cache) | **$O(1)$** |
| 长序列处理 | 需 KV Cache 管理 | 状态持续 |
| 记忆强度 | 可直接访问所有位置 | 间接通过隐藏状态 |
| SoTA 模型 | GPT-4, Claude 3, LLaMA 3 | Mamba-2, Jamba, Samba |

**混合架构**：最新趋势是**结合 Attention 和 SSM**，即在一个模型中交替使用两种层：
- **Jamba**：AI21 Labs，Transformer + Mamba 混合
- **Samba**：微软，交错 Attention + SSM 层
- **当前结论**：纯 Attention 仍然更强，但 SSM 在长上下文上有潜力

> **Hugo 的实践笔记**：在实际部署中，对于 8K 以内上下文，标准 FlashAttention 完全够用。128K+ 长上下文推理才需要关注稀疏或线性方案。混合架构（Attention + SSM）是趋势，但成熟度还不足。

---

## 七、推理阶段的 Attention 优化实践

### 7.1 Continuous Batching

传统推理中，batch 填充到最大序列长度会导致显著浪费。Continuous Batching 动态管理：

```python
# 传统的填充方式（浪费大）
max_len = 2048
batch = pad_sequences(sequences, max_len)  # 短序列被填充

# Continuous Batching（按实际长度）
batch = [seq1, seq2, ...]  # 每个序列独立处理，互不阻塞
```

**效果**：吞吐量提升 2-3 倍。

### 7.2 SplitFuse / Speculative Decoding

- **SplitFuse**：将长 prompt 拆分为多个阶段并行处理
- **Speculative Decoding**：用小模型生成草稿，大模型验证

两者都与 Attention 机制紧密相关：KV Cache 共享和注意力计算优化是这些技术的基础。

### 7.3 Streaming LLM

对极长序列推理的另一种思路：只保留"最近窗口 + 少数关键 token（Attention Sinks）"的 KV Cache：

```python
# Streaming LLM 简化的实现思路
class StreamingLLM:
    def __init__(self, window_size, sink_size=4):
        self.window = []  # 滑动窗口
        self.sink_tokens = []  # 最开始的 4 个 token（Attention Sink）
    
    def generate(self, tokens):
        for token in tokens:
            # 只在这两个集合上计算 Attention
            kv_subset = self.sink_tokens + self.window
            next_token = self.model.forward(kv_subset)
            self.window.append(token)
            if len(self.window) > window_size:
                self.window.pop(0)
```

**Attention Sink** 现象：语言模型的前几个 token（特别是 BOS token）会吸收大量未使用的注意力，即使它们在语义上不相关。保留这些 token 可以稳定长上下文推理。

---

## 八、实际工作流与工具链

### 8.1 Attention 调试工具

1. **Logit Lens**：观察中间层的 Attention 分布
2. **BertViz**（Vig, 2019）：可视化 BERT 的注意力模式
3. **TransformerLens**：用于 mechanistic interpretability 的库，可逐层分析 Attention

### 8.2 Hugo 的踩坑记录

> **以下内容来自实际项目经验，供团队参考**

1. **QK 维度匹配**：在做 Attention 改造（如 MHA→GQA）时，一定要注意 Q 和 K 最后一个维度的对齐。GQA 中 Q heads > K heads，需要将 Q 分组后分别与对应 K 做点积。

2. **MQA 训练陷阱**：直接用 MQA 从头训练大模型可能质量下降明显。**推荐的实践路径**：先用 MHA 训练（或者 MHA 预训练 + MQA fine-tune），再转换为 MQA 推理。

3. **FlashAttention 要求**：
   - 必须使用 PyTorch 2.0+ 或支持 Ampere 架构以上的 GPU
   - 要求 head_dim 为 8 的倍数
   - 不支持 head_dim > 256（v1 不支持，v2 放宽到 512）

4. **RoPE 实现细节**：
   - 千万不要直接将 float64 的 cos/sin 先算好存起来——显存和传输开销大。应在 forward 中即时计算
   - 对 ONNX 导出不友好（涉及复杂 reshape），建议写 symbolic 函数

5. **分支 Attention 测试**：在将 MHA 切换为 GQA 时，**务必逐层验证** KV 对齐，用数值验证（check_numerics 或对比 output）确认分组逻辑正确。一次群里就有同事因为分组维度没对齐，调了 3 天才找到 bug。

6. **推理显存估算公式**：

```
推理最小显存 = 模型权重 (FP16) + KV Cache + 激活值

模型权重 ≈ 参数量 × 2 bytes (FP16)
KV Cache ≈ 2 × L × H_kv × L_seq × d_head × 2 bytes

示例：LLaMA-3-8B (FP16, batch=1, seq=4096)
- 模型权重: 8B × 2 = 16 GB
- KV Cache: 2 × 32 × 8 × 4096 × 128 × 2 = 0.5 GB
- 合计: ~16.5 GB → 一张 24G 的 4090 刚好
```

### 8.3 代码速查

```python
# 简化版 Scaled Dot-Product Attention
import torch
import torch.nn.functional as F

def scaled_dot_product_attention(q, k, v, mask=None, causal=True):
    """Scaled Dot-Product Attention with optional causal mask
    
    Args:
        q: (batch, heads, seq_q, d_k)
        k: (batch, heads, seq_k, d_k)
        v: (batch, heads, seq_k, d_v)
        causal: whether to apply causal masking
    """
    d_k = q.size(-1)
    scores = torch.matmul(q, k.transpose(-2, -1)) / (d_k ** 0.5)
    
    if causal:
        seq_len = q.size(-2)
        mask = torch.triu(torch.full((seq_len, seq_len), float('-inf')), diagonal=1)
        scores = scores + mask.to(scores.device)
    
    if mask is not None:
        scores = scores + mask
    
    attn_weights = F.softmax(scores, dim=-1)
    return torch.matmul(attn_weights, v), attn_weights

# 使用 PyTorch 2.0 SDPA（自动启用 FlashAttention）
output = F.scaled_dot_product_attention(q, k, v, is_causal=True)
```

---

## 九、未来趋势

### 9.1 Attention 与 Mamba 的融合

2024-2025 年，混合架构成为主流：

- **Jamba**（AI21 Labs）：每隔一层使用 Attention，其余用 Mamba
- **Samba**（Microsoft）：同一层内交错 Attention 和 SSM
- **Transformer-Mamba Hybrid**（Together AI）：在最后几层保留 cross-attention

初步结果表明：**混合架构在保持 $O(n)$ 推理的同时，能接近纯 Transformer 的质量**。

### 9.2 多模态 Attention

- **Causal Attention + Cross-Attention**：图像、视频、音频等模态编码器提供 K/V，LLM 通过 cross-attention 读取
- **Qwen-VL / LLaVA** 等模型中广泛应用

### 9.3 Agentic Attention

随着 AI Agent 的发展，Attention 不再仅关注 token 级别的相关性：

- **工具调用 Attention**：计算与工具描述的语义相关性
- **记忆检索 Attention**：从长期记忆中检索相关内容
- **多步推理 Attention**：结合思维链的注意力分配

### 9.4 硬件协同设计

- **NVIDIA Hopper/Blackwell** 架构对 FP8/FP4 Attention 的原生支持
- **Groq LPU**：专用硬件加速 Attention 计算
- **Apple M系列**：统一内存下 Attention 无需 CPU-GPU 数据迁移

---

## 参考资源

- Vaswani et al. "Attention Is All You Need" (2017) - [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)
- Shazeer, Noam. "Fast Transformer Decoding: One Write-Head is All You Need" (MQA, 2019) - [arXiv:1911.02150](https://arxiv.org/abs/1911.02150)
- Ainslie et al. "GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints" (2023) - [arXiv:2305.13245](https://arxiv.org/abs/2305.13245)
- Dao et al. "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness" (2022) - [arXiv:2205.14135](https://arxiv.org/abs/2205.14135)
- Dao, Tri. "FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning" (2023) - [arXiv:2307.08691](https://arxiv.org/abs/2307.08691)
- Press et al. "Train Short, Test Long: Attention with Linear Biases Enables Input Length Extrapolation" (2021) - [arXiv:2108.12409](https://arxiv.org/abs/2108.12409)
- Vaswani et al. - [Transformer 官方实现 (GitHub)](https://github.com/tensorflow/tensor2tensor)
- Katharopoulos et al. "Transformers are RNNs: Fast Autoregressive Transformers with Linear Attention" (2020) - [arXiv:2006.16236](https://arxiv.org/abs/2006.16236)
- Beltagy et al. "Longformer: The Long-Document Transformer" (2020) - [arXiv:2004.05150](https://arxiv.org/abs/2004.05150)
- Zaheer et al. "Big Bird: Transformers for Longer Sequences" (2020) - [arXiv:2007.14062](https://arxiv.org/abs/2007.14062)
- Gu & Dao. "Mamba: Linear-Time Sequence Modeling with Selective State Spaces" (2023) - [arXiv:2312.00752](https://arxiv.org/abs/2312.00752)
- Kwon et al. "Efficient Memory Management for Large Language Model Serving with PagedAttention" (vLLM, 2023) - [arXiv:2309.06180](https://arxiv.org/abs/2309.06180)
- Su et al. "RoFormer: Enhanced Transformer with Rotary Position Embedding" (2021) - [arXiv:2104.09864](https://arxiv.org/abs/2104.09864)
- Clark et al. "What Does BERT Look At? An Analysis of BERT's Attention" (2019) - [arXiv:1906.04341](https://arxiv.org/abs/1906.04341)
- Xiao et al. "Efficient Streaming Language Models with Attention Sinks" (2023) - [arXiv:2309.17453](https://arxiv.org/abs/2309.17453)
- vLLM 项目主页 - [GitHub](https://github.com/vllm-project/vllm)
- FlashAttention 项目主页 - [GitHub](https://github.com/Dao-AILab/flash-attention)

---

> 此页面为 [AI 知识体系](/ai/index) 的一部分，内容持续更新中。

