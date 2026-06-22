---
title: "Vision Transformer"
path: "ai/papers/vision-transformer"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:40.934Z"
---
# Vision Transformer

## 概述

Vision Transformer（ViT）是由 Google Research 团队于 2020 年提出的一种将 Transformer 架构直接应用于图像分类的模型架构。与传统的卷积神经网络（CNN）不同，ViT 将图像分割为固定大小的补丁（patch），将每个补丁视为一个"词符"（token），然后使用标准的 Transformer Encoder 进行特征提取和分类。

ViT 的研究论文 *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale*（Dosovitskiy et al., 2020）首次证明了纯 Transformer 架构在图像识别任务上可以达到甚至超越最先进的 CNN，前提是在足够大规模的数据集上进行预训练。

## 核心思想

### 从 NLP 到 CV 的范式迁移

在 ViT 出现之前，卷积神经网络（CNN）是计算机视觉领域的事实标准。CNN 通过卷积核在图像上滑动来提取局部特征，并通过堆叠卷积层和池化层来逐步扩大感受野。而 Transformer 在 NLP 领域的巨大成功（如 BERT、GPT 系列）引发了一个自然的问题：能否将 Transformer 这种基于自注意力机制的架构直接应用于视觉任务？

ViT 的关键洞见在于：**图像可以被视为一个词符序列**。将图像切分为 $P \times P$ 的补丁，每个补丁展开为一个向量，这些向量就构成了 Transformer 的输入序列。这种设计完全舍弃了 CNN 中的卷积和池化操作，仅依赖自注意力机制来捕获图像中不同区域之间的长距离依赖关系。

### 图像补丁化

ViT 将输入图像 $x \in \mathbb{R}^{H \times W \times C}$（高度 $H$、宽度 $W$、通道数 $C$）分割为 $N$ 个大小为 $P \times P$ 的补丁：

$$N = \frac{H \times W}{P^2}$$

每个补丁被展平为一个 $P^2 \times C$ 维的向量。例如，标准 ImageNet 图像为 $224 \times 224 \times 3$，补丁大小为 $16 \times 16$（即每张图像 196 个补丁），每个补丁展平后为 $16 \times 16 \times 3 = 768$ 维向量。

这种补丁化操作可以视为一种极其粗粒度的"卷积"——步长等于补丁大小，且每个卷积核独立工作，不进行卷积核之间的融合运算。

## 模型架构

### 整体结构

ViT 的整体架构由以下几个关键组件组成：

1. **Patch Embedding**：将图像补丁映射为词符嵌入
2. **位置编码（Positional Encoding）**：为每个补丁添加位置信息
3. **类别词符（Class Token）**：用于分类的特殊词符
4. **Transformer Encoder**：多层自注意力与 MLP 的堆叠
5. **分类头（Classification Head）**：将类别词符的输出映射为类别概率

### Patch Embedding

Patch Embedding 通过一个线性投影层将每个展平的补丁向量映射到 $D$ 维的嵌入空间。数学上表示为：

$$\text{Embedding}(x_i) = x_i E, \quad E \in \mathbb{R}^{(P^2 \cdot C) \times D}$$

在实际实现中，由于展平操作破坏了空间结构，通常会使用一个 $P \times P$ 的卷积层（步长 $= P$、输出通道 $= D$）来实现 Patch Embedding。这一卷积层的权重矩阵等价于线性投影 $E$ 的转置，但计算效率更高。

### 类别词符（Class Token）

受 BERT 中 `[CLS]` 词符的启发，ViT 在输入序列的开头插入一个可学习的类别词符（class token）$x_{\text{class}}$。该词符与图像补丁词符一起输入 Transformer Encoder，经过多层编码后，其对应位置的输出向量 $y_{\text{class}}^L$ 被用于分类预测。

为什么需要类别词符？因为 Transformer 是序列到序列的模型，其输出序列长度与输入序列相同。为了从序列中提取全局分类信息，需要一个"汇总"词符来聚合来自所有图像补丁的信息。在训练过程中，类别词符通过自注意力机制与其他补丁交互，逐步学习到能够代表整张图像的全局特征表示。

### 位置编码

由于 Transformer 的自注意力机制本身是**置换等变**（permutation equivariant）的——即改变输入顺序会同等改变输出顺序，但**不改变输出值**——模型本身无法感知词符之间的位置关系。对于图像而言，补丁之间的空间位置关系至关重要，必须引入位置编码来提供位置信息。

ViT 使用**可学习的一维位置编码**（learnable 1D positional encoding）。每个位置 $i$（$0 \leq i \leq N$，$N$ 为补丁数量，包含类别词符）对应一个可学习的 $D$ 维向量 $p_i$。嵌入序列加上位置编码后作为 Transformer 的输入：

$$z_0 = [x_{\text{class}}; x_1 E; x_2 E; \cdots; x_N E] + E_{\text{pos}}$$

其中 $E_{\text{pos}} \in \mathbb{R}^{(N+1) \times D}$ 为位置编码矩阵。

选择一维位置编码而非二维编码的原因有二：一是参数量更少；二是实验结果表明一维编码的效果与二维编码相当。这一简化也与 Transformer 的序列建模范式一致——图像补丁被线性化为一个序列，位置编码只需要标识每个补丁在序列中的序号。

### Transformer Encoder

ViT 使用的 Transformer Encoder 与 Vaswani et al. (2017) 原版 Transformer 中的编码器结构相同，由 $L$ 层组成。每一层包含两个子层：

1. **多头自注意力（Multi-Head Self-Attention, MSA）**
2. **前馈神经网络（MLP）**

每个子层前使用**层归一化**（LayerNorm，LN），每个子层后使用**残差连接**（residual connection）：

$$z'_\ell = \text{MSA}(\text{LN}(z_{\ell-1})) + z_{\ell-1}$$

$$z_\ell = \text{MLP}(\text{LN}(z'_\ell)) + z'_\ell$$

其中 $\ell = 1, 2, \ldots, L$ 表示第 $\ell$ 层。

#### 多头自注意力

自注意力机制计算序列中每个词符与其他所有词符的注意力权重。对于第 $\ell$ 层，输入 $z_{\ell-1} \in \mathbb{R}^{(N+1) \times D}$：

1. 计算查询（Query）、键（Key）、值（Value）矩阵：

$$Q = z_{\ell-1} W_Q, \quad K = z_{\ell-1} W_K, \quad V = z_{\ell-1} W_V$$

其中 $W_Q, W_K, W_V \in \mathbb{R}^{D \times D}$ 为可学习的投影矩阵。

2. 计算注意力权重：

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{D}}\right)V$$

3. 多头注意力将 $D$ 维隐状态分割为 $h$ 个头，每个头独立计算注意力，然后将输出拼接：

$$\text{MSA}(z) = [\text{head}_1; \text{head}_2; \cdots; \text{head}_h] W_O$$

其中每个 $\text{head}_i = \text{Attention}(zW_Q^i, zW_K^i, zW_V^i)$，$W_O \in \mathbb{R}^{D \times D}$ 为输出投影矩阵，$W_Q^i, W_K^i, W_V^i \in \mathbb{R}^{D \times (D/h)}$。

#### MLP 层

MLP 层由两个全连接层和一个 GELU（Gaussian Error Linear Unit）激活函数组成：

$$\text{MLP}(x) = \text{GELU}(x W_1 + b_1) W_2 + b_2$$

其中 $W_1 \in \mathbb{R}^{D \times D_{\text{ff}}}$，$W_2 \in \mathbb{R}^{D_{\text{ff}} \times D}$。通常 $D_{\text{ff}} = 4D$。

### 分类头

经过 $L$ 层 Transformer Encoder 后，取类别词符位置的输出向量 $y_{\text{class}}^L$，通过一个全连接分类头进行类别预测：

$$\hat{y} = \text{softmax}(y_{\text{class}}^L W_{\text{cls}} + b_{\text{cls}})$$

其中 $W_{\text{cls}} \in \mathbb{R}^{D \times K}$，$K$ 为类别总数。训练时使用交叉熵损失函数。

另一种替代方案是使用**全局平均池化**（global average pooling）聚合所有词符的输出，但实验表明类别词符的效果更好。

## 模型配置

ViT 论文提供了三种不同规模的模型配置：

| 模型 | 层数 $L$ | 隐层维度 $D$ | 头数 $h$ | MLP 维度 $D_{\text{ff}}$ | 参数量 |
|------|----------|-------------|---------|-------------------------|--------|
| ViT-Base | 12 | 768 | 12 | 3072 | 86M |
| ViT-Large | 24 | 1024 | 16 | 4096 | 307M |
| ViT-Huge | 32 | 1280 | 16 | 5120 | 632M |

ViT-Base 的参数量与 BERT-Base 相同，ViT-Large 与 BERT-Large 相同，体现了架构层面的高度统一。在补丁大小方面，大多数实验使用 $16 \times 16$，部分实验使用 $32 \times 32$ 或 $14 \times 14$。

## 训练策略

### 预训练

ViT 的训练分为两个阶段：大规模预训练和下游任务微调。

**预训练数据：**

ViT 的核心发现之一是**预训练数据规模至关重要**。论文在以下数据集上进行了对比实验：

- **ImageNet-21k**：约 1400 万张图像，21841 个类别
- **JFT-300M**：Google 内部数据集，约 3 亿张图像，18291 个类别

当在 ImageNet-1k（100 万张图像，1000 个类别）上直接预训练时，ViT 的性能低于同等规模的 CNN（如 ResNet）。但当在 JFT-300M 上预训练后，ViT 在多个下游任务上超越了最先进的 CNN 模型。这表明：**Transformer 在大数据场景下的扩展性优于 CNN**，其缺少的归纳偏置（如平移不变性、局部性）可以通过大规模数据学得。

**预训练超参数：**

- 优化器：Adam（$\beta_1 = 0.9, \beta_2 = 0.999$）
- 学习率调度：余弦退火（cosine decay）
- 批量大小：4096
- 权重衰减：0.1
- 训练步数：约 50 万步（ViT-Large 在 TPUv3 上约 2.5 天）

### 微调

在预训练后，ViT 在目标数据集上进行微调。微调时：

1. **替换分类头**：移除预训练的分类头，替换为与目标类别数匹配的新线性层
2. **分辨率调整**：如果目标分辨率与预训练分辨率不同，需要通过插值调整位置编码。具体地，如果预训练时 $14 \times 14$ 的补丁网格位置编码需要适配 $16 \times 16$ 的网格，则使用二维插值（如 bicubic 插值）将位置编码从 $14 \times 14$ 插值到 $16 \times 16$
3. **优化器切换**：从 Adam 切换到 SGD with momentum（0.9），因为 SGD 在大规模微调时通常更稳定
4. **学习率**：使用余弦退火或阶梯式衰减，初始学习率对最终性能影响显著

## 实验结果

### ImageNet 分类

在 ImageNet-1k 验证集上的 Top-1 准确率（JFT-300M 预训练后微调）：

| 模型 | Top-1 准确率 |
|------|-------------|
| ViT-Base/16 | 79.8% |
| ViT-Large/16 | 85.8% |
| ViT-Huge/14 | 88.6% |
| BiT-L (ResNet 变体) | 87.5% |
| Noisy Student (EfficientNet) | 87.4% |

ViT-Huge/14 在 ImageNet 上达到了当时最先进的 88.55% Top-1 准确率，超越了所有 CNN 模型。其中 "/14" 表示补丁大小为 $14 \times 14$。

### 迁移学习

ViT 在超过 20 个公开图像分类数据集上进行了迁移学习评估，涵盖了不同类型的数据集：

- **自然图像**：CIFAR-10/100、Oxford Flowers、Stanford Cars
- **细粒度分类**：CUB-200-2011、NABirds
- **遥感图像**：PatchCamelyon
- **医疗图像**：KITTI、DeepCam

在大多数数据集上，在大规模数据上预训练的 ViT 达到了与 BiT-L（最优 CNN 基线）相当或更优的性能。特别是在数据量较大的下游数据集上，ViT 的优势更为明显。

### 计算效率分析

ViT 在训练计算效率方面具有显著优势。相比 CNN（尤其是 EfficientNet），ViT 在达到相同性能水平时所需计算量更少：

- ViT-Large 在 JFT-300M 上预训练约需 **2.5k TPUv3-core-days**
- BiT-L（ResNet）在相同数据上预训练约需 **9.9k TPUv3-core-days**
- ViT 的训练速度约为同性能 CNN 的 **2-4 倍**

这一效率优势来源于 Transformer 的高效矩阵运算和并行计算能力。CNN 需要大量的深度可分离卷积和通道混合操作，而 Transformer 的绝大部分计算集中在矩阵乘法上，更适配 TPU 等加速器。

## 注意力可视化与可解释性

ViT 的自注意力机制带来了天然的可解释性。论文中展示了类别词符的多头注意力图，揭示了模型关注的不同区域：

1. **早期层**：低层注意力主要关注局部区域，与 CNN 早期层的局部感受野类似
2. **中层**：注意力开始覆盖更大的区域，捕获语义相关的远距离依赖
3. **深层**：注意力图更集中于与分类任务最相关的图像区域，类似于 CNN 的注意力热图（CAM）

有趣的是，ViT 即使在较低的层中也显示出了对图像结构的理解——一些注意力头学会了关注整张图像的轮廓，另一些头则关注内部纹理。这种自动学到的长距离依赖关系是 CNN 在相当深（需要很多层）后才能具备的能力。

此外，论文还发现：

- 类别词符的注意力具有明显的数据依赖性：不同输入图像激活不同的注意力模式
- 某些注意力头表现出对特定语义概念的敏感性，如颜色、纹理、形状等
- 与 CNN 不同，ViT 不需要专门的可视化工具（Grad-CAM）即可展示注意力分布

## 与 CNN 的对比分析

### 归纳偏置

ViT 与 CNN 最根本的区别在于**归纳偏置**的差异：

**CNN 的内置归纳偏置：**
- **局部性**（Locality）：卷积核只作用于局部区域
- **平移不变性**（Translation Equivariance）：特征在图像中平移后结果也相应平移
- **层次化特征**（Hierarchical Features）：浅层感受野小，深层感受野大

**ViT 的弱归纳偏置：**
- **无平移不变性**：需要数据学习
- **无局部性假设**：所有词符全局交互
- **MLP 层提供局部性**：每个位置的 MLP 独立作用于对应词符，与 CNN 的全卷积模式不同

ViT 的设计哲学是：**模型越灵活，对数据的依赖越强，但数据量足够时性能上限也越高**。

### 性能对比

| 维度 | CNN（ResNet/EfficientNet） | ViT |
|------|--------------------------|-----|
| 小数据 (<10M 图像) | ✅ 更强（归纳偏置有效） | ❌ 弱（需要数据学习） |
| 大数据 (>100M 图像) | 性能受限（扩展性瓶颈） | ✅ 更强（扩展性优越） |
| 计算效率 | 中等 | ✅ 更高（2-4x） |
| 长距离依赖 | ❌ 需要深层堆叠 | ✅ 天然具备 |
| 可解释性 | 需要 Grad-CAM 等工具 | ✅ 注意力权重天然可解释 |
| 推理速度 | ✅ 更快（优化成熟） | 中等等待 |
| 参数量效率 | ✅ 更高 | 需要更多参数/数据 |
| 硬件适配 | 通用 | ✅ TPU 高效 |

### 扩展性

ViT 论文中最重要的发现之一是 Transformer 在视觉任务上的**优越扩展性**。随着预训练数据的增加，ViT 的性能呈对数线性增长，且增长速度远快于 CNN。当数据量足够时，ViT 的性能曲线尚未饱和，而 CNN 已趋于平稳。这一发现预示了后续大规模视觉模型的发展方向。

ViT 扩展性的理论解释：Transformer 的自注意力机制允许模型灵活地学习数据中的任意模式，而 CNN 的固定卷积核结构对表达能力施加了约束。在大数据场景下，约束成为瓶颈；在小数据场景下，约束成为有效的正则化项。

## 变体与改进

### DeiT（Data-efficient Image Transformers）

DeiT（Touvron et al., 2021）解决了 ViT 需要巨量预训练数据的问题。核心创新包括：

1. **知识蒸馏**：引入蒸馏词符（distillation token），与类别词符并行工作。蒸馏词符的输出拟合教师 CNN（如 RegNet）的预测，使小 ViT 模型能够从大 CNN 的知识中学习
2. **强数据增强**：使用 Color Jitter、RandAugment、Mixup、CutMix、Random Erasing 等增强策略
3. **正则化**：Stochastic Depth（随机深度）、Repeated Augmentation、EMA

DeiT 在 ImageNet 上仅用 300 个 epoch（无外部数据）就达到了 83.1%（DeiT-B）的 Top-1 准确率，而相同设置下 ViT-Base 仅约 78%。

### Swin Transformer

Swin Transformer（Liu et al., 2021）引入了**层次化特征金字塔**和**移动窗口注意力**（shifted window attention）：

1. **窗口自注意力**：将注意力计算限制在局部窗口内，将计算复杂度从 $O(N^2)$ 降低到 $O(N \times M^2)$（$M$ 为窗口大小）
2. **窗口移动**：相邻层之间移动窗口边界，实现跨窗口信息交互
3. **层次化结构**：通过 Patch Merging 逐步合并相邻补丁，构建特征金字塔，适配密集预测任务（目标检测、语义分割）

Swin Transformer 在 ImageNet 上达到 87.3% Top-1（Swin-B），在 COCO 目标检测和 ADE20K 语义分割上大幅超越之前的 SOTA。

### ViT 的其他重要变体

| 变体 | 核心创新 | 代表性论文 |
|------|---------|-----------|
| **CaiT** | LayerScale（各层独立缩放因子）；Class Attention（将自注意力分离为自注意力与跨注意力两阶段） | Touvron et al., 2021 |
| **TNT** | 内外层 Transformer：内层处理像素级细节，外层处理补丁间关系 | Han et al., 2021 |
| **PVT** | 金字塔结构，多阶段下采样，适配密集预测任务 | Wang et al., 2021 |
| **CrossViT** | 双分辨率路径（大补丁/小补丁），跨注意力融合 | Chen et al., 2021 |
| **LeViT** | 混合 CNN-Transformer 架构，为快速推理优化 | Graham et al., 2021 |
| **MaxViT** | 多轴注意力（窗口+全局）+ CNN，在全任务上高效 | Tu et al., 2022 |
| **ConvNeXt** | 纯 CNN 架构，借鉴 Transformer 设计原则，达到 Swin 性能 | Liu et al., 2022 |
| **EfficientViT** | 级联分组注意力，为高分辨率推理优化 | Cai et al., 2023 |

### 混合架构（CNN + Transformer）

在 ViT 论文中，作者也探索了混合架构：

1. 使用 CNN（如 ResNet 的早期层）提取特征图，然后将特征图上的"补丁"输入 Transformer
2. 混合模型在中等数据规模（如 ImageNet-1k）上比纯 ViT 略优
3. 在大数据规模下，纯 ViT 与混合模型性能接近

这一发现说明：混合架构在数据不足时可以提供有益的归纳偏置，但在数据充足时，纯 Transformer 架构已经能够通过数据学到 CNN 天然具备的视觉处理能力。

## 实际应用

### 图像分类

ViT 最直接的应用是图像分类。作为一种通用的视觉架构，ViT 在所有主流分类基准上均达到了顶尖水平。实际部署时，需要根据数据量和计算资源选择合适的变体：

- **小数据（<1M 图像）**：使用 DeiT 或混合架构
- **中等数据（1M-100M 图像）**：使用 ViT 微调
- **大数据（>100M 图像）**：使用 ViT-Huge 或 ViT-G 从头预训练

### 迁移到其他视觉任务

ViT 的架构可以迁移到更广泛的视觉任务：

1. **目标检测**：Swin Transformer 是 DETR 系列检测器的主流骨干
2. **语义分割**：SETR（Segmentation Transformer）使用纯 ViT 编码 + 解码器
3. **视频理解**：TimeSformer、VideoMAE 扩展 ViT 到时间维度
4. **多模态**：CLIP 使用 ViT 作为视觉编码器，与文本编码器对齐

### 实际部署注意事项

在生产环境部署 ViT 时需考虑：

1. **输入分辨率**：高分辨率输入会平方级增加注意力计算成本：$O((HW/P^2)^2 \times D)$。对于高分辨率任务，推荐使用 Swin Transformer 或 EfficientViT 的窗口注意力
2. **位置编码插值**：当推理分辨率与预训练不一致时，需要对位置编码进行插值（bicubic 插值效果最佳），插值后通常有轻微性能下降
3. **推理优化**：可以使用 Flash Attention（Dao et al., 2022）和算子融合（如 `nn.Linear` + `nn.LayerNorm` 融合）加速推理
4. **模型量化**：ViT 对量化比 CNN 更敏感（自注意力中的 softmax 对精度要求高），需要量化感知训练或在 8-bit 精度下进行后训练量化校准

## 代码示例

### 使用 PyTorch 实现 ViT

```python
import torch
import torch.nn as nn

class PatchEmbed(nn.Module):
    """图像补丁嵌入层"""
    def __init__(self, img_size=224, patch_size=16, in_chans=3, embed_dim=768):
        super().__init__()
        self.img_size = img_size
        self.patch_size = patch_size
        self.num_patches = (img_size // patch_size) ** 2
        
        # 使用卷积实现补丁化 + 线性投影
        self.proj = nn.Conv2d(in_chans, embed_dim, 
                              kernel_size=patch_size, stride=patch_size)

    def forward(self, x):
        B, C, H, W = x.shape
        assert H == self.img_size and W == self.img_size
        x = self.proj(x)  # [B, embed_dim, H/patch, W/patch]
        x = x.flatten(2)  # [B, embed_dim, num_patches]
        x = x.transpose(1, 2)  # [B, num_patches, embed_dim]
        return x

class MultiHeadAttention(nn.Module):
    """多头自注意力"""
    def __init__(self, embed_dim, num_heads):
        super().__init__()
        self.num_heads = num_heads
        self.head_dim = embed_dim // num_heads
        self.scale = self.head_dim ** -0.5
        
        self.qkv = nn.Linear(embed_dim, embed_dim * 3)
        self.proj = nn.Linear(embed_dim, embed_dim)

    def forward(self, x):
        B, N, C = x.shape
        qkv = self.qkv(x).reshape(B, N, 3, self.num_heads, self.head_dim)
        qkv = qkv.permute(2, 0, 3, 1, 4)
        q, k, v = qkv[0], qkv[1], qkv[2]
        
        attn = (q @ k.transpose(-2, -1)) * self.scale
        attn = attn.softmax(dim=-1)
        
        x = (attn @ v).transpose(1, 2).reshape(B, N, C)
        x = self.proj(x)
        return x

class MLP(nn.Module):
    """两层 MLP 使用 GELU 激活"""
    def __init__(self, in_dim, hidden_dim, out_dim):
        super().__init__()
        self.fc1 = nn.Linear(in_dim, hidden_dim)
        self.act = nn.GELU()
        self.fc2 = nn.Linear(hidden_dim, out_dim)

    def forward(self, x):
        return self.fc2(self.act(self.fc1(x)))

class TransformerBlock(nn.Module):
    """单层 Transformer Encoder"""
    def __init__(self, embed_dim, num_heads, mlp_ratio=4.0, dropout=0.1):
        super().__init__()
        self.norm1 = nn.LayerNorm(embed_dim)
        self.attn = MultiHeadAttention(embed_dim, num_heads)
        self.drop1 = nn.Dropout(dropout)
        self.norm2 = nn.LayerNorm(embed_dim)
        self.mlp = MLP(embed_dim, int(embed_dim * mlp_ratio), embed_dim)
        self.drop2 = nn.Dropout(dropout)

    def forward(self, x):
        x = x + self.drop1(self.attn(self.norm1(x)))
        x = x + self.drop2(self.mlp(self.norm2(x)))
        return x

class VisionTransformer(nn.Module):
    """完整的 ViT 模型"""
    def __init__(self, img_size=224, patch_size=16, in_chans=3, 
                 num_classes=1000, embed_dim=768, depth=12,
                 num_heads=12, mlp_ratio=4.0, dropout=0.1):
        super().__init__()
        
        # Patch Embedding
        self.patch_embed = PatchEmbed(img_size, patch_size, in_chans, embed_dim)
        num_patches = self.patch_embed.num_patches
        
        # 类别词符 + 位置编码
        self.cls_token = nn.Parameter(torch.zeros(1, 1, embed_dim))
        self.pos_embed = nn.Parameter(torch.zeros(1, num_patches + 1, embed_dim))
        self.pos_drop = nn.Dropout(dropout)
        
        # Transformer Encoder 堆叠
        self.blocks = nn.ModuleList([
            TransformerBlock(embed_dim, num_heads, mlp_ratio, dropout)
            for _ in range(depth)
        ])
        self.norm = nn.LayerNorm(embed_dim)
        
        # 分类头
        self.head = nn.Linear(embed_dim, num_classes)
        
        # 初始化
        nn.init.trunc_normal_(self.cls_token, std=0.02)
        nn.init.trunc_normal_(self.pos_embed, std=0.02)

    def forward(self, x):
        B = x.shape[0]
        x = self.patch_embed(x)  # [B, N, D]
        
        # 插入类别词符
        cls_token = self.cls_token.expand(B, -1, -1)
        x = torch.cat([cls_token, x], dim=1)  # [B, N+1, D]
        
        # 添加位置编码
        x = x + self.pos_embed
        x = self.pos_drop(x)
        
        # Transformer Encoder
        for block in self.blocks:
            x = block(x)
        x = self.norm(x)
        
        # 取类别词符用于分类
        x = x[:, 0]
        x = self.head(x)
        return x
```

### 使用 Hugging Face Transformers 加载预训练 ViT

```python
from transformers import ViTImageProcessor, ViTForImageClassification
from PIL import Image
import requests

# 加载预训练模型和处理器
model_name = "google/vit-base-patch16-224"
processor = ViTImageProcessor.from_pretrained(model_name)
model = ViTForImageClassification.from_pretrained(model_name)

# 准备图像
url = "http://images.cocodataset.org/val2017/000000039769.jpg"
image = Image.open(requests.get(url, stream=True).raw)

# 预处理
inputs = processor(images=image, return_tensors="pt")

# 推理
with torch.no_grad():
    outputs = model(**inputs)
    logits = outputs.logits
    predicted_class_id = logits.argmax(-1).item()

# 打印预测结果
print(f"预测类别: {model.config.id2label[predicted_class_id]}")
```

### DeiT 训练脚本示例（简化）

```python
# 使用 timm 库中的 DeiT 实现
import timm
import torch.optim as optim
from torch.cuda.amp import autocast, GradScaler

# 创建 DeiT 模型（使用蒸馏）
model = timm.create_model('deit_base_distilled_patch16_224', pretrained=False)
teacher_model = timm.create_model('regnety_160', pretrained=True)

# 冻结教师模型
for param in teacher_model.parameters():
    param.requires_grad = False

# 优化器
optimizer = optim.AdamW(model.parameters(), lr=0.0005, weight_decay=0.05)
scaler = GradScaler()

# 蒸馏损失函数
def distillation_loss(student_logits, teacher_logits, labels, alpha=0.5, temp=3.0):
    """
    alpha: 真实标签与蒸馏标签的权重平衡系数
    temp: 蒸馏温度
    """
    ce_loss = nn.CrossEntropyLoss()(student_logits, labels)
    
    # KL 散度蒸馏损失
    soft_student = nn.functional.log_softmax(student_logits / temp, dim=-1)
    soft_teacher = nn.functional.softmax(teacher_logits / temp, dim=-1)
    kd_loss = nn.KLDivLoss(reduction='batchmean')(soft_student, soft_teacher) * (temp ** 2)
    
    return (1 - alpha) * ce_loss + alpha * kd_loss

# 训练循环
for images, labels in dataloader:
    optimizer.zero_grad()
    
    with autocast():
        # 前向传播
        student_output = model(images)
        
        with torch.no_grad():
            teacher_output = teacher_model(images)
        
        loss = distillation_loss(student_output, teacher_output, labels)
    
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
```

## 影响与展望

### 对计算机视觉领域的影响

ViT 的提出是计算机视觉领域的**范式转变**事件。在此之前，CNN 占据绝对主导地位；之后，基于 Transformer 的视觉模型成为主流方向。具体影响包括：

1. **架构统一**：ViT 证明了 NLP 和 CV 可以使用相同的基础架构，推动了多模态基础模型（如 CLIP、Florence）的发展
2. **预训练范式**：推动了大规模预训练在视觉领域的发展，ViT 的扩展性研究直接催生了 ViT-G（2B 参数）等超大规模模型
3. **新研究方向的开启**：注意力机制、位置编码、混合架构等成为计算机视觉研究的热点

### 未来方向

1. **掩码图像建模（Masked Image Modeling, MIM）**：MAE（Masked Autoencoder，He et al., 2022）将 NLP 中的掩码语言建模迁移到视觉，随机遮盖大量补丁并重建，大幅提升了 ViT 在小数据下的表征学习能力
2. **高效架构**：线性注意力和门控注意力（如 Mamba 状态空间模型）正在挑战 ViT 的 $O(N^2)$ 复杂度问题
3. **3D 视觉**：ViT 被扩展到视频理解（ViViT）、点云分析（Point Transformer）等 3D 任务
4. **端侧部署**：轻量级 ViT（MobileViT、EfficientFormer）使得 Transformer 架构在移动设备上成为可能

## 总结

ViT 的核心贡献在于证明了一个简单的直觉：**当数据足够时，纯 Transformer 架构可以直接处理像素级别的图像输入，无需卷积层的特殊设计**。这一发现不仅带来了性能上的突破，更重要的是推动了计算机视觉与自然语言处理的架构统一，为多模态大模型时代的到来奠定了基础。

ViT 的关键启示：

- **归纳偏置可以替代**：传统认知中 CNN 的归纳偏置（局部性、平移不变性）在足够数据下可以被 Transformer 自动学得
- **扩展性是 Transformer 的核心优势**：相比 CNN，ViT 的性能随数据和模型规模的增长更为持久
- **简单即强大**：ViT 的架构设计极为简洁——没有复杂的特殊设计，几乎是对 NLP Transformer 的直接迁移
- **混合与改进持续演进**：DeiT、Swin、ConvNeXt 等后续工作分别在降低数据需求、适配密集任务、统一架构等方面取得了重要进展

从历史视角看，ViT 是计算机视觉从"手工设计特征"到"学习特征"再到"通用架构统一"这一漫长演进中的关键里程碑。它证明了在不同模态之间共享架构的可能性，这一思想正在深刻影响着整个深度学习领域的发展方向。

## 参考文献

1. Dosovitskiy, A., Beyer, L., Kolesnikov, A., et al. (2020). An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale. *ICLR 2021*.
2. Touvron, H., Cord, M., Douze, M., et al. (2021). Training data-efficient image transformers & distillation through attention. *ICML 2021*.
3. Liu, Z., Lin, Y., Cao, Y., et al. (2021). Swin Transformer: Hierarchical Vision Transformer using Shifted Windows. *ICCV 2021*.
4. Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention Is All You Need. *NeurIPS 2017*.
5. He, K., Chen, X., Xie, S., et al. (2022). Masked Autoencoders Are Scalable Vision Learners. *CVPR 2022*.
6. Han, K., Wang, Y., Chen, H., et al. (2021). A Survey on Vision Transformer. *IEEE TPAMI 2022*.
7. Caron, M., Touvron, H., Misra, I., et al. (2021). Emerging Properties in Self-Supervised Vision Transformers. *ICCV 2021*.
8. Dosovitskiy, A., et al. (2021). ViT-G: Scaling Vision Transformers to 2 Billion Parameters. *Google Research Technical Report*.
9. Liu, Z., et al. (2022). ConvNeXt: A ConvNet for the 2020s. *CVPR 2022*.
10. Dao, T., et al. (2022). FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness. *NeurIPS 2022*.

---

> 此页面为 [AI 知识体系](/ai/index) 的一部分，内容持续更新中。

