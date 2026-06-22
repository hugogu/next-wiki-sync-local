---
title: "残差网络"
path: "ai/dl/resnet"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:22.251Z"
---
# 残差网络

残差网络（Residual Network，简称 ResNet）是深度学习发展史上最具里程碑意义的架构之一。由何恺明（Kaiming He）等人在 2015 年提出的 ResNet，通过引入**跳跃连接**（Skip Connection / Shortcut Connection）从根本上解决了深层神经网络难以训练的问题，使得训练上百甚至上千层的网络成为可能。

## 核心问题：深度网络的退化现象

在 ResNet 提出之前，研究者们已经认识到网络深度对性能的重要性——更深的网络能够学习更复杂的特征表示。然而，简单地堆叠更多层并不总能带来性能提升。

**退化问题**（Degradation Problem）是指：随着网络深度增加，训练准确率出现饱和甚至下降的现象。这与过拟合不同，因为即使在训练集上，深层网络的误差也高于浅层网络。

| 网络深度 | 训练误差 | 测试误差 | 说明 |
|----------|---------|---------|------|
| 20 层 | 较低 | 较低 | 基础性能 |
| 56 层 | 更高 | 更高 | 出现退化 |
| 110 层 | 显著更高 | 显著更高 | 退化加剧 |

以 CIFAR-10 上的实验为例：一个 56 层的 plain 网络（无残差连接），其训练误差反而高于 20 层的 plain 网络。这一现象表明，问题不在于过拟合，而在于优化困难——深层网络难以直接通过反向传播学会恒等映射。

## 残差学习的基本思想

ResNet 的核心洞察是：与其让网络直接学习一个复杂的映射 $H(x)$，不如让网络学习残差映射 $F(x) = H(x) - x$，然后通过跳跃连接将输入 $x$ 与残差相加：

$$
y = F(x, \{W_i\}) + x
$$

其中 $F(x, \{W_i\})$ 代表要学习的残差映射（通常由 2-3 个卷积层组成）。

**为什么这样做有效？** 如果恒等映射（Identity Mapping）是最优解，那么网络只需要将残差 $F(x)$ 逼近为零即可，这比直接学习恒等映射 $H(x) \approx x$ 要容易得多。在数学上，如果最优映射接近恒等，残差项的梯度 $\partial F/\partial x$ 接近零，意味着网络可以轻松维持已有表征。

### 具体数值示例

假设一个网络层想要学习将输入 $x = [3, -1, 2, 5]$ 映射到输出 $H(x) = [3.1, -0.9, 2.0, 4.8]$：

- **Plain 网络**需要学习 $H(x) - 0 \approx [3.1, -0.9, 2.0, 4.8]$，所有参数都需要大幅调整
- **残差网络**需要学习 $F(x) = H(x) - x = [0.1, 0.1, 0.0, -0.2]$，只需微小的参数变化即可

当最优映射接近恒等时（深层网络中常见），残差学习的参数变化幅度小得多，优化更加容易。

## ResNet 架构设计

### 基本构建块

ResNet 的基本构建块有两种设计，取决于网络的深度：

**BasicBlock（用于 ResNet-18/34）：**

$$
y = \text{ReLU}(\text{BN}(\text{Conv}_{3\times3}(\text{ReLU}(\text{BN}(\text{Conv}_{3\times3}(x)))))) + x
$$

两个 $3\times3$ 卷积层，每个后接批归一化（Batch Normalization）和 ReLU 激活函数。

**BottleneckBlock（用于 ResNet-50/101/152）：**

$$
y = \text{ReLU}(\text{BN}(\text{Conv}_{1\times1}(\text{ReLU}(\text{BN}(\text{Conv}_{3\times3}(\text{ReLU}(\text{BN}(\text{Conv}_{1\times1}(x)))))))) + x
$$

三个卷积层的结构：$1\times1$ 降维 $\to$ $3\times3$ 卷积 $\to$ $1\times1$ 升维。这种 "bottleneck" 设计在保持表达力的同时大幅减少了计算量。

### 主网络变体

| 变体 | 构建块 | 层数分布 | 参数量 | Top-5 错误率 (ImageNet) |
|------|--------|---------|-------|----------------------|
| ResNet-18 | BasicBlock | [2,2,2,2] | 11.7M | 10.92% |
| ResNet-34 | BasicBlock | [3,4,6,3] | 21.8M | 8.87% |
| ResNet-50 | Bottleneck | [3,4,6,3] | 25.6M | 7.02% |
| ResNet-101 | Bottleneck | [3,4,23,3] | 44.5M | 6.44% |
| ResNet-152 | Bottleneck | [3,8,36,3] | 60.2M | 6.05% |

层数分布格式 `[conv2_x, conv3_x, conv4_x, conv5_x]`，每个数字表示该阶段中构建块的数量。

### 维度匹配与投影捷径

当残差块的输入和输出维度不同时（例如跨阶段的 $3\times3$ stride 下采样），需要投影捷径（Projection Shortcut）来匹配维度：

$$
y = F(x, \{W_i\}) + W_s x
$$

其中 $W_s$ 是一个 $1\times1$ 卷积，用于调整 $x$ 的通道数和空间尺寸。实践中，投影捷径只在维度变化时使用，其他情况使用恒等捷径。

### 维度变化示例

以 ResNet-50 为例，从 conv2_x 到 conv3_x 的过渡：

```
输入: 56×56×256 (来自 conv2_x)
                         ↓
        1×1 conv, 128 (降维) → stride 2
        3×3 conv, 128
        1×1 conv, 512 (升维)
                         ↓
        1×1 conv, 512, stride 2 (投影捷径)
                         ↓
        输出: 28×28×512
```

## 为什么残差连接有效？

### 梯度流动分析

从反向传播的角度来看，残差连接创建了一条梯度高速公路。考虑损失 $\mathcal{L}$ 对第 $l$ 层输入的梯度：

$$
\frac{\partial \mathcal{L}}{\partial x_l} = \frac{\partial \mathcal{L}}{\partial x_L} \left(1 + \frac{\partial}{\partial x_l} \sum_{i=l}^{L-1} F(x_i, W_i)\right)
$$

其中关键项 `1` 确保了梯度可以直接传播到任意浅层，而不会在多层变换中衰减。这正是残差网络能够训练数百层的根本原因。

### 具体梯度数值对比

假设一个 56 层网络，从第 56 层到第 1 层的梯度传播：

- **Plain 网络**：梯度需经过 55 个非线性层，每个层梯度可能衰减到 0.5-0.9 倍，最终梯度为 $0.9^{55} \approx 0.003$，几乎为 0
- **ResNet**：残差连接保证至少有一份完整梯度直接传播，最终梯度 $\geq 1.0$，即使在最深层的网络中也不会消失

### 集成学习视角

Veit 等人的研究发现，ResNet 可以被视为多个浅层网络的集成（Ensemble）。在删除某些层后，ResNet 的性能下降是平滑的，而非 catastrophic：

| 删除层数 | Plain 网络准确率下降 | ResNet 准确率下降 |
|---------|------------------|-----------------|
| 0 | 0% | 0% |
| 10 | 崩溃 (>50%) | ~3% |
| 20 | 崩溃 | ~8% |
| 30 | 崩溃 | ~18% |

这表明 ResNet 的各层并非紧密耦合，而是以相对独立的方式协作。

## 实验验证与性能

### ImageNet 上的表现

ResNet 在 2015 年 ILSVRC 分类任务中以 **3.57%** 的 Top-5 错误率夺冠，首次超越人类水平（约 5%）：

| 模型 | Top-1 错误率 | Top-5 错误率 | 发表年份 |
|------|------------|------------|---------|
| AlexNet | 43.5% | 17.0% | 2012 |
| VGG-16 | 27.0% | 8.8% | 2014 |
| GoogLeNet | - | 6.7% | 2014 |
| **ResNet-152** | **19.38%** | **4.49%** | **2015** |
| Inception-v3 | 17.9% | 3.6% | 2016 |

### CIFAR-10 上的深度实验

为了验证残差连接对极深网络的支持，何恺明团队在 CIFAR-10 上测试了 1202 层的 ResNet：

| 网络 | 参数量 | 测试误差 |
|------|-------|---------|
| ResNet-20 | 0.27M | 8.75% |
| ResNet-56 | 0.85M | 6.97% |
| ResNet-110 | 1.7M | 6.37% |
| ResNet-1202 | 19.4M | 7.93% |

1202 层网络的误差略高于 110 层（由于过拟合），但依然能够收敛——这在没有残差连接的网络中是不可能的。

## ResNet 的变体与演进

### ResNeXt

ResNeXt 引入了**分组卷积**（Grouped Convolution）的概念，在保持计算量的同时增加基数（Cardinality）：

```
ResNet:    3×3 conv, 64  filters (1 group)
ResNeXt:  3×3 conv, 4 filters × 32 groups (cardinality=32)
```

| 模型 | 参数量 | FLOPs | ImageNet Top-1 |
|------|-------|-------|---------------|
| ResNet-101 | 44.5M | 7.8G | 77.4% |
| ResNeXt-101 (32×4d) | 44.2M | 8.0G | 78.8% |

在参数量相近的情况下，ResNeXt 提升了约 1.4% 的准确率。

### Wide ResNet (WRN)

WRN 通过**加宽而非加深**来提升性能：

| 模型 | 深度 | 宽度因子 | 参数量 | CIFAR-10 误差 |
|------|------|---------|-------|-------------|
| ResNet-164 | 164 | 1 | 1.5M | 4.99% |
| WRN-28-10 | 28 | 10 | 36.5M | 3.89% |

WRN-28-10（28 层，宽度因子 10）在参数量更大的情况下，超越了深得多的 ResNet-164 的性能。

### ResNet v2 (Pre-activation)

何恺明在 2016 年进一步改进了残差块设计，提出了**预激活**残差块（Pre-activation ResNet）：

```
ResNet v1: conv → BN → ReLU → conv → BN → ReLU → add
ResNet v2: BN → ReLU → conv → BN → ReLU → conv → add
```

预激活的优势：
- 梯度流动更加顺畅（激活函数不在捷径路径上）
- 正则化效果更好
- 在 1001 层网络上表现更优（CIFAR-10 误差从 4.92% 降至 4.62%）

### DenseNet

DenseNet 可以看作 ResNet 的极端形式——每一层都与之前所有层相连：

$$
x_l = H_l([x_0, x_1, \dots, x_{l-1}])
$$

特征图的拼接（而非相加）带来了更强的特征复用，但显存占用也更高。

## ResNet 的实际应用

### 作为主干网络

ResNet 最常见的用途是作为各种视觉任务的主干网络（Backbone）：

| 任务 | 典型架构 | ResNet 的作用 |
|------|---------|-------------|
| 图像分类 | ResNet + FC | 特征提取器 |
| 目标检测 | Faster R-CNN + ResNet | 区域建议与特征提取 |
| 语义分割 | FPN + ResNet | 多尺度特征金字塔 |
| 姿态估计 | SimpleBaseline + ResNet | 关键点热图生成 |
| 人脸识别 | ArcFace + ResNet | 人脸特征嵌入 |

### 训练技巧

训练 ResNet 的关键参数与技巧：

1. **学习率策略**：初始学习率 0.1，在 30、60、80 epoch 时衰减 10 倍（对于 ImageNet 100 epoch 训练）
2. **权重衰减**：$10^{-4}$
3. **批归一化**：每个卷积层后立即使用
4. **数据增强**：随机裁剪 + 水平翻转 + 颜色抖动
5. **初始化**：He 初始化（针对 ReLU 网络）

```
# PyTorch 风格的 ResNet-50 优化器配置
optimizer = SGD(
    parameters, 
    lr=0.1,           # 初始学习率
    momentum=0.9, 
    weight_decay=1e-4  # 权重衰减
)

# 学习率调度
scheduler = MultiStepLR(
    optimizer, 
    milestones=[30, 60, 80],  # 衰减节点
    gamma=0.1                  # 衰减因子
)
```

## 理论分析与近期理解

### 展开视角

将残差网络沿着深度方向展开，每个残差块可以被视为一个函数求和的项：

$$
x_L = x_0 + \sum_{i=0}^{L-1} F(x_i, W_i)
$$

从动态系统的角度看，残差网络是在模拟欧拉方法（Euler Method）求解常微分方程（ODE）：

$$
\frac{dx}{dt} = F(x(t), t)
$$

这一视角启发了后续的神经 ODE（Neural ODE）工作。

### 信息瓶颈与流形假设

ResNet 的成功与信息瓶颈（Information Bottleneck）理论也有联系。在深层网络中，每一层都在执行信息的压缩与变换，残差连接确保了在压缩过程中关键信息不会被丢失。从流形学习的角度看，残差结构使得网络能够在保持低维流形结构的同时，逐步学习更抽象的特征表示。

## 局限性

1. **计算效率**：虽然残差块的 bottleneck 设计减少了计算量，但较深的 ResNet（如 ResNet-152）在推理时仍需要大量计算
2. **内存占用**：训练时需要保存所有中间激活值用于反向传播，对显存要求较高
3. **过度参数化**：部分层可能冗余，网络剪枝（Network Pruning）可以显著减少参数量而保持性能
4. **对数据量的依赖**：在小型数据集上容易过拟合（1202 层 ResNet 在 CIFAR-10 上即出现过拟合迹象）

## 后续影响

ResNet 的贡献远远超出了一个具体的网络架构：

1. **残差连接成为标配**：几乎所有后续的深度架构（Transformer、CNN、GNN）都采用了某种形式的跳跃连接
2. **训练超深网络成为可能**：直接催生了 1000+ 层网络的研究
3. **推动了图像识别的发展**：2015 年 ImageNet 比赛后，计算机视觉进入了一个新的阶段
4. **跨领域影响**：残差学习的思想被广泛应用于 NLP（Transformer 中的残差连接）、语音、强化学习等领域

截至 2024 年，原始 ResNet 论文被引用超过 20 万次（Google Scholar），是计算机视觉领域被引用最高的论文之一。

## 参见

- [卷积神经网络](/zh/ai/dl/cnn)
- [批量归一化](/zh/ai/dl/batchnorm-layernorm)
- [神经网络架构](/zh/ai/ml/neural-network-architecture)
- [Dropout](/zh/ai/dl/dropout)

## 参考文献

1. He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep Residual Learning for Image Recognition. CVPR 2016.
2. He, K., Zhang, X., Ren, S., & Sun, J. (2016). Identity Mappings in Deep Residual Networks. ECCV 2016.
3. Zagoruyko, S., & Komodakis, N. (2016). Wide Residual Networks. BMVC 2016.
4. Xie, S., Girshick, R., Dollar, P., Tu, Z., & He, K. (2017). Aggregated Residual Transformations for Deep Neural Networks. CVPR 2017.
5. Huang, G., Liu, Z., van der Maaten, L., & Weinberger, K. Q. (2017). Densely Connected Convolutional Networks. CVPR 2017.
6. Veit, A., Wilber, M. J., & Belongie, S. (2016). Residual Networks Behave Like Ensembles of Relatively Shallow Networks. NeurIPS 2016.
7. Chen, T. Q., Rubanova, Y., Bettencourt, J., & Duvenaud, D. K. (2018). Neural Ordinary Differential Equations. NeurIPS 2018.

