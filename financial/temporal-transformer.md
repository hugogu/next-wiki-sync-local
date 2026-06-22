---
title: "Temporal Transformer"
path: "financial/temporal-transformer"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:19.216Z"
---
# Temporal Transformer

**时序 Transformer**（Temporal Transformer）是 Transformer 架构在时间序列数据上的应用变体，专门用于建模序列数据的时序依赖关系。

## 核心思想

标准 Transformer 的自注意力机制：

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

时序 Transformer 的关键改进：

1. **位置编码**：显式编码时间信息
2. **因果掩码**：确保只关注过去信息（防止信息泄露）
3. **时间感知注意力**：考虑时间间隔的注意力权重

## 位置编码变体

### 1. 正弦位置编码（标准 Transformer）

$$PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d_{model}}}\right)$$

$$PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)$$

### 2. 可学习位置编码

$$PE = \text{Embedding}(pos)$$

### 3. 相对位置编码（T5/RoPE）

$$\text{RoPE}(x, m) = x \cdot e^{i m \theta}$$

更适合长序列建模。

### 4. 时间戳编码（金融专用）

将实际时间戳（年/月/日/时/分）编码为向量：

$$\text{TimeEmbed}(t) = \text{Embed}_{year}(t_y) + \text{Embed}_{month}(t_m) + \text{Embed}_{hour}(t_h)$$

## 金融量化中的应用

### 1. 价格序列预测

输入：历史价格序列 $\{p_1, p_2, \ldots, p_T\}$

输出：未来价格或收益率预测

### 2. 多变量时间序列

输入：多个市场变量的联合序列

$$X = \begin{bmatrix} p_1^{(1)} & p_1^{(2)} & \cdots & p_1^{(M)} \\ p_2^{(1)} & p_2^{(2)} & \cdots & p_2^{(M)} \\ \vdots & \vdots & \ddots & \vdots \\ p_T^{(1)} & p_T^{(2)} & \cdots & p_T^{(M)} \end{bmatrix}$$

### 3. 事件驱动建模

结合新闻、财报等事件的时间戳：

$$\text{Attention}(Q, K, V, T) = \text{softmax}\left(\frac{QK^T + f(T)}{\sqrt{d_k}}\right)V$$

其中 $f(T)$ 编码时间间隔信息。

## 挑战与问题

### 1. 计算复杂度

自注意力复杂度：$O(T^2 \cdot d)$

对于高频数据（毫秒级），序列长度 $T$ 极大，计算成本高昂。

### 2. 长序列建模

金融市场存在长期依赖（如季节性、周期），但标准 Transformer 难以捕捉。

解决方案：
- **Longformer**：稀疏注意力
- **Reformer**：LSH 注意力
- **Informer**：ProbSparse 注意力

### 3. 非平稳性

金融时间序列的统计特性随时间变化（[Regime Shift](/zh/financial/regime-shift)），Transformer 需要在线适应。

## 与标准 Transformer 的对比

| 维度 | 标准 Transformer（NLP） | 时序 Transformer（金融） |
|------|------------------------|------------------------|
| 序列长度 | 512-2048 tokens | 10^4-10^6 时间步 |
| 位置编码 | 正弦/可学习 | 时间戳/相对时间 |
| 掩码 | 因果掩码 | 因果 + 时间窗口 |
| 数据特性 | 离散、符号化 | 连续、噪声大 |
| 非平稳性 | 低 | 高（[Regime Shift](/zh/financial/regime-shift)） |
| 计算优化 | 标准 | 稀疏注意力、在线计算 |

## 相关概念

- [NTK (Neural Tangent Kernel)](/zh/financial/ntk)
- [Regime Shift](/zh/financial/regime-shift)
- [Online Estimation](/zh/financial/online-estimation)
- [SNR (Signal-to-Noise Ratio)](/zh/financial/snr)

---

*创建于：2026-06-11*
*来源：栀染《量化交易的深度学习困境》
