---
title: "神经网络架构"
path: "ai/ml/neural-network-architecture"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:20.433Z"
---
# 神经网络架构

> 从 MLP 到 Transformer：主流的神经网络架构类型、结构特点、工作原理及其适用场景。

## 概述

神经网络是深度学习的基础，其核心思想是通过多层非线性变换来学习数据的表示和模式。自 1980 年代以来，研究者根据不同的任务需求和数据特性，发展出了多种神经网络架构。每一种架构都针对特定类型的数据结构或计算需求进行了专门设计：多层感知机（MLP）适合通用特征学习，卷积神经网络（CNN）擅长度量空间中的局部模式识别，循环神经网络（RNN）擅长序列建模，而 Transformer 则通过自注意力机制解决了长距离依赖问题。

本文系统梳理了主流神经网络架构的设计思想、数学原理、典型结构以及应用场景，并辅以具体的数据对比和实例说明。

## 多层感知机

多层感知机是最早的神经网络架构，也是所有后续架构的基础构件。

### 结构定义

一个 $L$ 层的 MLP 由输入层、$L-2$ 个隐藏层和输出层组成。每层包含若干神经元，相邻层之间全连接。第 $l$ 层的输出为：

$$
\mathbf{h}^{(l)} = \sigma^{(l)}\left( \mathbf{W}^{(l)} \mathbf{h}^{(l-1)} + \mathbf{b}^{(l)} \right)
$$

其中 $\mathbf{W}^{(l)} \in \mathbb{R}^{d_l \times d_{l-1}}$ 为权重矩阵，$\mathbf{b}^{(l)} \in \mathbb{R}^{d_l}$ 为偏置向量，$\sigma^{(l)}$ 为逐元素激活函数。

### 数值示例

考虑一个三分类问题，输入维度为 4，隐藏层为 5 个神经元，输出为 3 类：

- 输入 $\mathbf{x} = [0.5, -0.2, 0.8, 0.1]$
- 隐藏层权重 $\mathbf{W}^{(1)} \in \mathbb{R}^{5 \times 4}$，偏置 $\mathbf{b}^{(1)} \in \mathbb{R}^5$
- 计算隐藏层激活：$\mathbf{h} = \text{ReLU}(\mathbf{W}^{(1)}\mathbf{x} + \mathbf{b}^{(1)})$
- 假设 $\mathbf{W}^{(1)}\mathbf{x} + \mathbf{b}^{(1)} = [0.3, -0.1, 0.7, 0.0, 0.5]$，经过 ReLU 后得到 $[0.3, 0.0, 0.7, 0.0, 0.5]$
- 输出层 $\mathbf{o} = \mathbf{W}^{(2)}\mathbf{h} + \mathbf{b}^{(2)} = [1.2, -0.5, 0.8]$
- 经 Softmax 归一化：$\text{Softmax}([1.2, -0.5, 0.8]) \approx [0.55, 0.10, 0.35]$

预测结果即为第 0 类（概率 0.55）。

### 局限性

MLP 缺乏对空间或时序结构的归纳偏置。对于图像分类，以 CIFAR-10 为例，一个 3 层 MLP（$1024 \to 512 \to 256 \to 10$）的测试准确率约为 55%，而同等参数量的 CNN 可达到 85% 以上，因为 MLP 无法利用图像的空间局部性。

| 网络类型 | 参数量 | CIFAR-10 准确率 | 训练时间（单 epoch） |
|----------|--------|-----------------|---------------------|
| MLP (1024-512-256-10) | ~1.4M | 55.2% | 2.1s |
| CNN (3 conv layers) | ~1.5M | 86.7% | 3.8s |
| ResNet-20 | ~0.27M | 91.3% | 5.2s |

## 卷积神经网络

CNN 通过卷积操作引入局部连接和权重共享，极大减少了参数数量，特别适合处理具有网格结构的数据（如图像）。

### 卷积运算

二维卷积操作定义为：

$$
(\mathbf{I} * \mathbf{K})(i, j) = \sum_{m=1}^{M} \sum_{n=1}^{N} \mathbf{I}(i+m, j+n) \cdot \mathbf{K}(m, n)
$$

其中 $\mathbf{I}$ 为输入图像，$\mathbf{K} \in \mathbb{R}^{M \times N}$ 为卷积核（滤波器）。

### 参数计数对比

以输入 $224 \times 224 \times 3$ 的图像为例：

- **全连接层**：若第一个隐藏层有 1024 个神经元，则参数量为 $224 \times 224 \times 3 \times 1024 \approx 154M$，不可接受
- **卷积层**：使用 $3 \times 3$ 卷积核、64 个通道，参数量仅为 $3 \times 3 \times 3 \times 64 = 1,728$，约为全连接的万分之一

### 典型结构演进

CNN 架构的发展主要体现在深度和连接方式上：

| 架构 | 提出年份 | 深度（层数） | 参数量 | ImageNet Top-1 错误率 |
|------|----------|-------------|--------|----------------------|
| AlexNet | 2012 | 8 | 60M | 43.5% |
| VGG-16 | 2014 | 16 | 138M | 28.5% |
| GoogLeNet (Inception v1) | 2014 | 22 | 6.8M | 26.7% |
| ResNet-50 | 2015 | 50 | 25.6M | 22.9% |
| EfficientNet-B7 | 2019 | 813 | 66M | 19.0% |

### 关键组件

**池化层**（Pooling）是 CNN 的重要组成，其作用是下采样和增强平移不变性。以最大池化为例，在一个 $2 \times 2$ 窗口内取最大值：

$$
\text{MaxPool}(\mathbf{I})_{i,j} = \max_{m=0,1} \max_{n=0,1} \mathbf{I}(2i+m, 2j+n)
$$

池化操作的步长为 2，将空间尺寸减半。例如 $64 \times 64$ 的特征图池化后变为 $32 \times 32$，参数量减少 75%。

## 循环神经网络

RNN 通过隐藏状态传递来处理变长序列数据，适用于时间序列、自然语言等任务。

### 数学形式

标准 RNN 的隐藏状态更新公式为：

$$
\mathbf{h}_t = \tanh\left( \mathbf{W}_{hh} \mathbf{h}_{t-1} + \mathbf{W}_{xh} \mathbf{x}_t + \mathbf{b}_h \right)
$$

$$
\mathbf{y}_t = \mathbf{W}_{hy} \mathbf{h}_t + \mathbf{b}_y
$$

其中 $\mathbf{x}_t$ 为 $t$ 时刻输入，$\mathbf{h}_t$ 为隐藏状态，$\mathbf{W}_{hh}, \mathbf{W}_{xh}, \mathbf{W}_{hy}$ 为权重矩阵。

### 梯度消失问题

考虑一个长度为 $T$ 的序列，损失对 $\mathbf{W}_{hh}$ 的梯度包含连乘项：

$$
\frac{\partial \mathcal{L}}{\partial \mathbf{W}_{hh}} = \sum_{t=1}^{T} \prod_{k=t+1}^{T} \frac{\partial \mathbf{h}_k}{\partial \mathbf{h}_{k-1}} \cdot \text{(其余项)}
$$

其中每个 $\partial \mathbf{h}_k/\partial \mathbf{h}_{k-1} = \text{diag}(\tanh'(\cdot)) \cdot \mathbf{W}_{hh}$。若 $\mathbf{W}_{hh}$ 的最大奇异值小于 1，梯度将指数级衰减至 0。具体而言，当 $\|\mathbf{W}_{hh}\|_2 < 1$ 时，经过 20 步传播后梯度衰减到初始值的 $10^{-9}$ 量级，模型完全无法学习长距离依赖。

### 数值示例

以语言建模为例，句子 "The cat that chased the mouse **was** tired" 中，动词 "was" 必须与主语 "cat" 保持单数一致。RNN 在传播 5 步后，隐状态中 "cat" 的信号几乎消失，导致输出混淆。

| 序列位置 | 输入词 | 隐藏状态中"cat"的梯度 | 预测结果 |
|----------|--------|---------------------|----------|
| 1 | The | - | - |
| 2 | cat | 1.0 | - |
| 3 | that | 0.25 | - |
| 4 | chased | 0.06 | - |
| 5 | the | 0.015 | - |
| 6 | mouse | 0.004 | - |
| 7 | was/were | < 0.001 | 倾向 "were"（错误） |

### LSTM 的门控机制

LSTM 通过遗忘门（forget gate）和输入门（input gate）控制信息流：

$$
\mathbf{f}_t = \sigma(\mathbf{W}_f [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_f)
$$

$$
\mathbf{i}_t = \sigma(\mathbf{W}_i [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_i)
$$

$$
\tilde{\mathbf{c}}_t = \tanh(\mathbf{W}_c [\mathbf{h}_{t-1}, \mathbf{x}_t] + \mathbf{b}_c)
$$

$$
\mathbf{c}_t = \mathbf{f}_t \odot \mathbf{c}_{t-1} + \mathbf{i}_t \odot \tilde{\mathbf{c}}_t
$$

遗忘门 $\mathbf{f}_t$ 的值在 0 到 1 之间，决定了上一个记忆单元 $\mathbf{c}_{t-1}$ 的保留比例。当 $\mathbf{f}_t \approx 1$ 时，信息可以无损传递数百步。

## Transformer

Transformer 完全摒弃了循环结构，仅依赖自注意力机制（Self-Attention）实现序列建模，解决了 RNN 无法并行计算的问题。

### Scaled Dot-Product Attention

自注意力的核心计算为：

$$
\text{Attention}(\mathbf{Q}, \mathbf{K}, \mathbf{V}) = \text{Softmax}\left( \frac{\mathbf{Q}\mathbf{K}^T}{\sqrt{d_k}} \right) \mathbf{V}
$$

其中 $\mathbf{Q}, \mathbf{K}, \mathbf{V}$ 分别由输入经线性变换得到，$d_k$ 为查询向量的维度。

**数值示例**：假设序列长度为 4，每个词的 embedding 维度为 3：

- 输入序列：["I", "love", "neural", "networks"]
- 假设 $\mathbf{Q}\mathbf{K}^T$ 计算出的未归一化注意力分数矩阵为：

$$
\begin{bmatrix}
2.0 & 0.5 & -0.3 & 0.1 \\
0.5 & 3.0 & 0.2 & -0.1 \\
-0.3 & 0.2 & 2.5 & 0.8 \\
0.1 & -0.1 & 0.8 & 1.5
\end{bmatrix}
$$

- 除以 $\sqrt{d_k} = \sqrt{3} \approx 1.73$，应用 Softmax 后得到注意力权重：

$$
\begin{bmatrix}
0.52 & 0.25 & 0.11 & 0.12 \\
0.20 & 0.62 & 0.10 & 0.08 \\
0.11 & 0.15 & 0.48 & 0.26 \\
0.17 & 0.13 & 0.32 & 0.38
\end{bmatrix}
$$

可见每个位置的注意力权重分布不同——第 2 个词（"love"）有 62% 的注意力集中在自身，而第 3 个词（"neural"）分别关注自身（48%）和第 4 个词（38%）。

### 多头注意力

多头注意力将 $\mathbf{Q}, \mathbf{K}, \mathbf{V}$ 投影到 $h$ 个子空间，并行计算注意力后拼接：

$$
\text{MultiHead}(\mathbf{Q}, \mathbf{K}, \mathbf{V}) = \text{Concat}(\text{head}_1, \dots, \text{head}_h) \mathbf{W}_O
$$

其中 $\text{head}_i = \text{Attention}(\mathbf{Q}\mathbf{W}_i^Q, \mathbf{K}\mathbf{W}_i^K, \mathbf{V}\mathbf{W}_i^V)$。

例如，BERT-base 使用 12 头注意力，每头维度为 64。这意味着模型可以同时捕捉语法结构、语义角色、指代关系等不同层面的信息。

### 位置编码

由于自注意力不具备顺序感知能力，Transformer 通过位置编码注入位置信息：

$$
\text{PE}(pos, 2i) = \sin\left( \frac{pos}{10000^{2i/d_{\text{model}}}} \right)
$$

$$
\text{PE}(pos, 2i+1) = \cos\left( \frac{pos}{10000^{2i/d_{\text{model}}}} \right)
$$

其中 $pos$ 为位置索引，$i$ 为维度索引。这种设计使得模型可以学习到相对位置关系，因为 $\text{PE}(pos+k)$ 可以表示为 $\text{PE}(pos)$ 的线性函数。

### 重要模型对比

| 模型 | 参数规模 | 层数 | 隐藏维度 | 注意力头数 | 训练数据量 | 关键创新 |
|------|---------|------|---------|-----------|----------|---------|
| Transformer-base | 65M | 6 | 512 | 8 | 4.5M 句子对 | 提出自注意力架构 |
| BERT-base | 110M | 12 | 768 | 12 | 3.3B 词 | 双向预训练 + MLM |
| GPT-3 | 175B | 96 | 12288 | 96 | 570GB 文本 | 大规模语言模型 |
| LLaMA-2 | 70B | 80 | 8192 | 64 | 2T tokens | RMSNorm + RoPE |

## 残差网络

ResNet 通过引入跳跃连接（Skip Connection）解决了深层网络的退化问题。

### 残差块

残差块的核心公式为：

$$
\mathbf{y} = \mathcal{F}(\mathbf{x}, \{\mathbf{W}_i\}) + \mathbf{x}
$$

其中 $\mathcal{F}$ 为残差映射（通常包含 2-3 个卷积层），$\mathbf{x}$ 为输入恒等映射。当 $\mathcal{F}$ 为零时，残差块退化为恒等函数，这使得网络深度可以任意增加而不退化。

### 梯度传播优势

在反向传播中，设损失为 $\mathcal{L}$，第 $l$ 个残差块的输出为 $\mathbf{x}_{l+1} = \mathbf{x}_l + \mathcal{F}(\mathbf{x}_l, \mathbf{W}_l)$，则：

$$
\frac{\partial \mathcal{L}}{\partial \mathbf{x}_l} = \frac{\partial \mathcal{L}}{\partial \mathbf{x}_L} \left( 1 + \frac{\partial}{\partial \mathbf{x}_l} \sum_{i=l}^{L-1} \mathcal{F}(\mathbf{x}_i, \mathbf{W}_i) \right)
$$

梯度可以被拆分为两项之和，其中第一项 $\partial \mathcal{L}/\partial \mathbf{x}_L$ 通过恒等路径直接回传，不受层数影响。这意味着即使在 100 层的网络中，梯度也能直接传播到浅层。

### 实际效果

| 网络 | 层数 | ImageNet Top-1 错误率 | GPU 训练时间 |
|------|------|----------------------|-------------|
| VGG-16 | 16 | 28.5% | ~4 天 |
| VGG-19 | 19 | 28.7% | ~5 天 |
| ResNet-34 | 34 | 26.7% | ~3 天 |
| ResNet-50 | 50 | 22.9% | ~4 天 |
| ResNet-152 | 152 | 21.4% | ~7 天 |

注意 VGG 从 16 层加深到 19 层后精度反而下降（28.5% → 28.7%），而 ResNet 从 34 层加深到 152 层后精度持续提升（26.7% → 21.4%），证明了残差连接的有效性。

## 架构选择指南

在实际项目中，选择合适的架构需要考虑数据类型、任务特性和资源约束：

| 数据类型 | 推荐架构 | 核心理由 | 典型任务 |
|----------|---------|---------|---------|
| 图像/视频 | CNN 或 ViT | 空间局部性 + 平移不变性 | 分类、检测、分割 |
| 文本/序列 | Transformer | 并行计算 + 长距离依赖 | 翻译、摘要、问答 |
| 时间序列 | LSTM/TCN/Transformer | 时序因果性 + 多尺度模式 | 预测、异常检测 |
| 图数据 | GNN | 非欧几里得结构 | 分子预测、推荐 |
| 多模态 | Transformer 变体 | 统一注意力机制 | VQA、图文生成 |

**工程实践原则**：
- 优先选择有预训练权重的架构，如 ResNet、BERT、ViT，通常可以降低 50-80% 的训练成本
- 使用消融实验验证每个模块的贡献，而不是盲目堆叠
- 对于推理时延敏感的场景（如移动端），优先选择 EfficientNet 或 MobileNet 等轻量架构

## 参考文献

- LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. *Nature*, 521(7553), 436-444.
- He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition. *CVPR*.
- Vaswani, A., et al. (2017). Attention is all you need. *NeurIPS*.
- Hochreiter, S., & Schmidhuber, J. (1997). Long short-term memory. *Neural Computation*, 9(8), 1735-1780.
- Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). ImageNet classification with deep convolutional neural networks. *NeurIPS*.
- Devlin, J., et al. (2019). BERT: Pre-training of deep bidirectional transformers for language understanding. *NAACL*.
- Tan, M., & Le, Q. V. (2019). EfficientNet: Rethinking model scaling for convolutional neural networks. *ICML*.
- Brown, T., et al. (2020). Language models are few-shot learners. *NeurIPS*.

