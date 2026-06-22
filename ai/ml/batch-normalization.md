---
title: "批量归一化"
path: "ai/ml/batch-normalization"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:20.222Z"
---
# 批量归一化

批量归一化（Batch Normalization，简称 BN）是深度学习中最重要的技术突破之一。由 Sergey Ioffe 和 Christian Szegedy 在 2015 年提出，BN 通过在每个 mini-batch 上对层输入进行标准化，使得深层神经网络的训练更加稳定和快速。如今，BN 已是几乎所有现代卷积网络的标准组件，在 ResNet、Inception、EfficientNet 等架构中发挥着关键作用。

## 背景与动机

### 深层网络训练的困难

训练深层神经网络时，每一层的输入分布会随着前面层参数的更新而不断变化。这种变化迫使每一层网络持续适应新的输入分布，导致训练效率低下。例如，在一个 50 层的网络中，第 40 层的输入分布可能在训练过程中发生剧烈变化，使得该层需要不断调整其参数来适应。

### 内部协变量偏移

原始论文将上述现象定义为**内部协变量偏移（Internal Covariate Shift, ICS）**：在深层网络训练过程中，由于网络中参数变化而引起内部结点数据分布发生变化的过程。

具体来说，假设第 $l$ 层的输出为 $a^{[l]} = g(z^{[l]})$，其中 $z^{[l]} = W^{[l]} a^{[l-1]} + b^{[l]}$。随着梯度下降更新 $W^{[l]}$ 和 $b^{[l]}$，$z^{[l]}$ 的分布会不断变化，进而导致下一层 $l+1$ 需要适应这些变化。这种连锁反应在深层网络中会被逐层放大。

**数值示例**：考虑一个简单两层网络，第一层权重 $W_1$ 从 0.5 更新到 0.6（变化 20%）。如果输入特征 $x$ 的平均值为 10，则输出 $z_1 = 0.5 \times 10 = 5$ 变为 $z_1 = 0.6 \times 10 = 6$，变化了 20%。而在一个 10 层网络中，这种微小变化经过逐层放大后，可能导致最终输出变化超过 500%。

### ICS 带来的问题

| 问题 | 描述 | 影响 |
|------|------|------|
| **学习速度降低** | 上层网络需要不断调整以适应输入分布变化 | 收敛速度变慢，需要更多训练轮次 |
| **梯度饱和** | 使用 sigmoid/tanh 时，输入分布变化可能使激活函数进入饱和区 | 梯度趋近于零，参数几乎不更新 |
| **对初始化敏感** | 参数初始化的微小差异在深层网络中会被放大 | 需要精心设计初始化策略 |
| **学习率受限** | 过大的学习率会导致分布剧烈变化，网络无法收敛 | 只能使用较小的学习率 |

以 sigmoid 激活函数为例：sigmoid 在 $|z| > 4$ 时梯度接近 0。如果某一层的输出 $z$ 由于前面层的更新从 0 附近偏移到 $z=5$，则该层神经元将进入饱和区，梯度几乎为 0，参数更新停滞。

## Batch Normalization 算法

### 基本思想

BN 的核心思想是：对每一层的输入进行标准化，使其均值为 0、方差为 1，然后再通过可学习的仿射变换恢复其表达能力。

### 前向传播算法

对于输入 mini-batch $\mathcal{B} = \{x_1, x_2, \dots, x_m\}$，包含 $m$ 个样本，BN 的计算步骤如下：

**Step 1：计算 mini-batch 的均值**

$$
\mu_{\mathcal{B}} = \frac{1}{m} \sum_{i=1}^{m} x_i
$$

**Step 2：计算 mini-batch 的方差**

$$
\sigma_{\mathcal{B}}^2 = \frac{1}{m} \sum_{i=1}^{m} (x_i - \mu_{\mathcal{B}})^2
$$

**Step 3：标准化**

$$
\hat{x}_i = \frac{x_i - \mu_{\mathcal{B}}}{\sqrt{\sigma_{\mathcal{B}}^2 + \epsilon}}
$$

其中 $\epsilon$ 是一个很小的常数（通常取 $10^{-5}$），防止除零错误。

**Step 4：缩放和平移（可学习参数）**

$$
y_i = \gamma \hat{x}_i + \beta
$$

其中 $\gamma$ 和 $\beta$ 是可学习的参数，维度与 $x$ 相同。

**数值示例**：假设 mini-batch 包含 4 个样本，$x = [2.0, 3.5, 4.0, 6.5]$

1. 计算均值：$\mu_{\mathcal{B}} = (2.0 + 3.5 + 4.0 + 6.5) / 4 = 4.0$
2. 计算方差：$\sigma_{\mathcal{B}}^2 = [(2.0 - 4.0)^2 + (3.5 - 4.0)^2 + (4.0 - 4.0)^2 + (6.5 - 4.0)^2] / 4 = 2.625$
3. 标准差：$\sigma_{\mathcal{B}} = \sqrt{2.625} \approx 1.620$
4. 标准化（设 $\epsilon = 10^{-5}$）：
   - $\hat{x}_1 = (2.0 - 4.0) / 1.620 \approx -1.235$
   - $\hat{x}_2 = (3.5 - 4.0) / 1.620 \approx -0.309$
   - $\hat{x}_3 = (4.0 - 4.0) / 1.620 \approx 0.0$
   - $\hat{x}_4 = (6.5 - 4.0) / 1.620 \approx 1.543$
5. 假设 $\gamma = 1.5$，$\beta = 0.5$：
   - $y_1 = 1.5 \times (-1.235) + 0.5 = -1.353$
   - $y_2 = 1.5 \times (-0.309) + 0.5 = 0.037$
   - $y_3 = 1.5 \times 0.0 + 0.5 = 0.5$
   - $y_4 = 1.5 \times 1.543 + 0.5 = 2.815$

可以看到，经过 BN 后，输入被重新分布到激活函数的非饱和区域，同时通过 $\gamma$ 和 $\beta$ 保留了必要的表达能力。

### 可学习参数的意义

$\gamma$ 和 $\beta$ 的存在至关重要：如果标准化后的分布不适合当前任务，网络可以通过学习 $\gamma$ 和 $\beta$ 恢复原始的分布。特别地，当 $\gamma = \sigma$ 且 $\beta = \mu$ 时，BN 可以完全还原原始分布，即 $y_i = \sigma \cdot \hat{x}_i + \mu = x_i$。

### 反向传播

BN 是可微的，因此可以正常参与梯度反向传播。$\gamma$ 和 $\beta$ 的梯度计算如下：

$$
\frac{\partial \mathcal{L}}{\partial \gamma} = \sum_{i=1}^{m} \frac{\partial \mathcal{L}}{\partial y_i} \cdot \hat{x}_i
$$

$$
\frac{\partial \mathcal{L}}{\partial \beta} = \sum_{i=1}^{m} \frac{\partial \mathcal{L}}{\partial y_i}
$$

其中 $\mathcal{L}$ 是损失函数。

## 训练阶段与推理阶段的区别

### 训练阶段

训练时，BN 使用当前 mini-batch 的统计量（均值和方差）进行标准化。这引入了 mini-batch 间的随机性，起到了正则化作用。

### 推理阶段

推理时，我们不再使用 mini-batch 统计量，而是使用训练过程中累积的**全局统计量**（running mean 和 running variance）：

$$
\mu_{\text{test}} = \text{RunningMean}(\mu_{\mathcal{B}})
$$

$$
\sigma_{\text{test}}^2 = \text{RunningVar}(\sigma_{\mathcal{B}}^2)
$$

通常使用滑动平均（moving average）更新：

$$
\mu_{\text{running}} = \alpha \cdot \mu_{\text{running}} + (1 - \alpha) \cdot \mu_{\mathcal{B}}
$$

$$
\sigma_{\text{running}}^2 = \alpha \cdot \sigma_{\text{running}}^2 + (1 - \alpha) \cdot \sigma_{\mathcal{B}}^2
$$

其中 $\alpha$ 通常取 0.9（动量系数）。

推理时的 BN 变换为固定的线性变换：

$$
y = \frac{\gamma}{\sqrt{\sigma_{\text{test}}^2 + \epsilon}} \cdot x + \left( \beta - \frac{\gamma \cdot \mu_{\text{test}}}{\sqrt{\sigma_{\text{test}}^2 + \epsilon}} \right)
$$

这意味着推理时 BN 完全退化为一个简单的线性变换，没有随机性，保证了推理结果的确定性。

## BN 在不同层类型中的应用

### 全连接层

在全连接层中，BN 作用于每个神经元的激活值：对 batch 中所有样本的同一神经元输出进行标准化。

```
z = Wx + b           # 线性变换
z_norm = BN(z)       # 批量归一化
a = activation(z_norm)  # 激活函数
```

注意：BN 层会包含 $\beta$ 参数，因此线性变换中的偏置 $b$ 可以省略（或者设为 0），因为其效果会被 $\beta$ 吸收。

### 卷积层

在卷积层中，BN 的标准化维度略有不同。对于形状为 $(N, C, H, W)$ 的特征图（$N$ 为 batch size，$C$ 为通道数，$H$ 和 $W$ 为空间维度），BN 对每个**通道**分别计算均值和方差：

- 均值/方差在 $N \times H \times W$ 维度上计算
- 每个通道有独立的 $\gamma_c$ 和 $\beta_c$

### BN 在不同架构中的位置对比

| 架构 | BN 放置位置 | 特点 |
|------|------------|------|
| 原始 BN 论文 | 激活函数之前：`BN(Conv(x)) → ReLU` | 标准化后再激活 |
| 实践惯例 | 激活函数之后：`Conv(x) → ReLU → BN` | 兼容性更好 |
| ResNet | `Conv → BN → ReLU` | 瓶颈结构中的标准配置 |
| Pre-activation ResNet | `BN → ReLU → Conv` | 改善梯度流动 |

## BN 为什么有效

### 原始解释：减少内部协变量偏移

原始论文认为 BN 通过减少内部协变量偏移来加速训练。但这一解释在后来受到了挑战。

### 2018 年新发现：平滑优化景观

Santurkar 等人（2018）在论文"How Does Batch Normalization Help Optimization?"中证明：

1. **内部协变量偏移并非 BN 有效的主要原因**：实验表明，即使引入了人为的协变量偏移，BN 网络仍能正常训练。相反，没有 BN 的网络即使 ICS 很小，训练仍然困难。

2. **BN 使优化景观更加平滑**：这是 BN 有效性的核心机制。具体来说，BN 改善了损失函数的 Lipschitz 性质（Lipschitzness）和 $\beta$-平滑性，使得：
   - 损失函数随参数变化更缓慢
   - 梯度更具预测性
   - 可以使用更大的学习率

**平滑效果数值示例**：假设损失函数 $L(w)$ 在没有 BN 时是 $L(w) = |w - 10|^3$，梯度为 $\nabla L = 3|w - 10|^2 \cdot \text{sign}(w - 10)$。在 $w=9.9$ 处的梯度为 0.003，在 $w=10.1$ 处为 0.003，梯度的 Lipschitz 常数为 60。加上 BN 后，函数变为 $L_{\text{BN}}(w) = |w - 10|^2$，梯度为 $\nabla L_{\text{BN}} = 2|w - 10| \cdot \text{sign}(w - 10)$，梯度的 Lipschitz 常数降为 2。这意味着梯度变化更加温和，优化更加稳定。

### BN 的其他有益效果

| 效果 | 说明 | 影响程度 |
|------|------|---------|
| **允许更大学习率** | 平滑的损失景观允许使用 5-10 倍更大的学习率 | 显著 |
| **降低对初始化的敏感度** | 参数的初始值对训练影响减小 | 显著 |
| **正则化效果** | mini-batch 统计量的随机性类似于 Dropout | 中等（约等于 Dropout 0.5） |
| **缓解梯度消失** | 将输入保持在激活函数的非饱和区域 | 显著 |
| **加速收敛** | 通常减少 10-14 倍的训练步数 | 显著 |

### 正则化效果的量化分析

BN 的正则化效果来自 mini-batch 统计量的随机性。每个 mini-batch 的均值和方差都是总体统计量的有偏估计，这种估计的随机性相当于在训练过程中引入了噪声。研究表明，当 batch size 为 32 时，BN 的正则化效果约相当于 Dropout rate 为 0.3-0.5。因此，在使用 BN 的网络中，通常可以降低或完全去除 Dropout。

## 实际应用中的技巧与注意事项

### Batch Size 的选择

BN 对 batch size 敏感。过小的 batch size 会导致统计量估计不准确，影响性能。

| Batch Size | BN 性能 | 说明 |
|------------|---------|------|
| $\geq 32$ | 优秀 | 统计量估计准确 |
| 16 | 良好 | 稍有波动，但可接受 |
| 8 | 一般 | 方差估计不稳定 |
| 4 | 较差 | 需要配合其他技巧 |
| 2 | 很差 | 不推荐使用 BN |
| 1 | 不可用 | 无法计算方差（分母为 0） |

**直观理解**：batch size = 32 时，均值和方差的估计误差约为 $\sigma / \sqrt{32} \approx 0.18\sigma$；batch size = 4 时，误差约为 $0.5\sigma$。过大的统计噪声会干扰训练。

### 与学习率的关系

使用 BN 后，可以显著提高学习率。一般建议：
- 无 BN：学习率设为 $10^{-3}$ 或更小
- 有 BN：学习率可设为 $10^{-2}$ 到 $10^{-1}$
- 配合学习率预热（learning rate warmup）效果更佳

### 与 Dropout 的关系

BN 本身具有正则化效果，因此：
- 使用 BN 后可以移除或降低 Dropout rate
- 同时使用 BN 和 Dropout 可能导致过强的随机化，反而降低性能
- 建议：先尝试去掉 Dropout，仅靠 BN 的正则化效果

### 训练技巧总结

| 技巧 | 建议 | 原因 |
|------|------|------|
| 学习率 | 增大 3-10 倍 | BN 使优化景观更平滑 |
| 初始化 | 使用更大的标准差 | BN 会自动调整分布 |
| Dropout | 降低或移除 | BN 自带正则化 |
| L2 正则化 | 适当降低 weight decay | 与 BN 正则化叠加 |
| Batch Size | 保持 $\geq 32$ | 过小会导致统计量不可靠 |
| 学习率预热 | 前几个 epoch 逐步增大学习率 | 避免早期训练不稳定 |

## 与其他归一化方法的对比

BN 不是唯一的归一化技术。随着应用场景的多样化，研究者提出了多种替代方案。

### 归一化方法家族

不同的归一化方法在归一化的**维度**上有所不同。设输入张量为 $(N, C, H, W)$：

| 方法 | 归一化维度 | 提出时间 | 代表作 |
|------|-----------|---------|--------|
| BatchNorm (BN) | $N \times H \times W$ | 2015 | Ioffe & Szegedy |
| LayerNorm (LN) | $C \times H \times W$ | 2016 | Ba et al. |
| InstanceNorm (IN) | $H \times W$ | 2016 | Ulyanov et al. |
| GroupNorm (GN) | $G \times H \times W$ | 2018 | Wu & He |
| Batch Renorm | $N \times H \times W$（改进） | 2017 | Ioffe |

### 各方法的工作原理对比

假设 batch size $N=4$，$C=6$ 个通道，$H=W=4$：

- **BN**：对每个通道，在所有 $4 \times 4 \times 4 = 64$ 个元素上计算均值和方差
- **LN**：对每个样本，在所有 $6 \times 4 \times 4 = 96$ 个元素上计算均值和方差
- **IN**：对每个样本的每个通道，在 $4 \times 4 = 16$ 个元素上计算均值和方差
- **GN**：将 6 个通道分为 $G=3$ 组，每组 2 个通道，在 $2 \times 4 \times 4 = 32$ 个元素上计算均值和方差

### 各方法的应用场景

| 方法 | 适用场景 | 优势 | 劣势 |
|------|---------|------|------|
| BN | CV（图像分类、检测） | 收敛快，效果好 | 对 batch size 敏感 |
| LN | NLP（Transformer、RNN） | 不依赖 batch | 在 CV 任务中效果不如 BN |
| IN | 风格迁移、图像生成 | 适合单样本处理 | 丢弃了样本间信息 |
| GN | 小 batch CV 任务 | batch size 鲁棒 | 需要选择分组数 |

### ImageNet 上的性能对比

下表展示了不同 batch size 下 ResNet-50 在 ImageNet 验证集上的错误率（%）（Wu & He, 2018）：

| 方法 | batch=32 | batch=16 | batch=8 | batch=4 | batch=2 |
|------|----------|----------|---------|---------|---------|
| BN | 23.6 | 23.7 | 24.8 | 27.3 | 34.7 |
| GN | 24.1 | 24.2 | 24.0 | 24.2 | 24.1 |
| LN | — | — | 25.3 | — | — |
| IN | — | — | 28.4 | — | — |

关键发现：
- 当 batch size $\geq 32$ 时，BN 略优于 GN（23.6% vs 24.1%）
- 当 batch size $\leq 8$ 时，BN 性能急剧下降，而 GN 保持稳定
- BN 在 batch size = 2 时错误率高达 34.7%，而 GN 仅 24.1%

### 为什么 Transformer 使用 LayerNorm 而不是 BN

Transformer 使用 LayerNorm 而非 BN 的原因：

1. **序列变长**：NLP 任务中序列长度动态变化，BN 在不同长度的序列上无法稳定计算
2. **小 batch**：训练 Transformer 时受显存限制，batch size 通常较小
3. **数据相关**：NLP 数据的统计特性在 batch 维度上变化大，不适宜在 batch 维度归一化

## PyTorch 实现参考

### 手动实现 BN

```python
import torch
import torch.nn as nn

class BatchNormManual(nn.Module):
    def __init__(self, num_features, eps=1e-5, momentum=0.9):
        super().__init__()
        self.num_features = num_features
        self.eps = eps
        self.momentum = momentum
        
        # 可学习参数
        self.gamma = nn.Parameter(torch.ones(num_features))
        self.beta = nn.Parameter(torch.zeros(num_features))
        
        # 全局统计量（推理时使用）
        self.register_buffer('running_mean', torch.zeros(num_features))
        self.register_buffer('running_var', torch.ones(num_features))
        
        self.training = True
    
    def forward(self, x):
        # x: (batch, num_features) 或 (batch, channels, height, width)
        if x.dim() == 2:
            # 全连接层
            if self.training:
                mean = x.mean(dim=0)
                var = x.var(dim=0, unbiased=False)
                
                # 更新全局统计量
                self.running_mean = self.momentum * self.running_mean + \
                                    (1 - self.momentum) * mean
                self.running_var = self.momentum * self.running_var + \
                                   (1 - self.momentum) * var
            else:
                mean = self.running_mean
                var = self.running_var
            
            x_norm = (x - mean) / torch.sqrt(var + self.eps)
            return self.gamma * x_norm + self.beta
        
        elif x.dim() == 4:
            # 卷积层：每个通道独立归一化
            b, c, h, w = x.shape
            if self.training:
                mean = x.mean(dim=(0, 2, 3))
                var = x.var(dim=(0, 2, 3), unbiased=False)
                
                self.running_mean = self.momentum * self.running_mean + \
                                    (1 - self.momentum) * mean
                self.running_var = self.momentum * self.running_var + \
                                   (1 - self.momentum) * var
            else:
                mean = self.running_mean
                var = self.running_var
            
            x_norm = (x - mean.view(1, c, 1, 1)) / \
                     torch.sqrt(var.view(1, c, 1, 1) + self.eps)
            return self.gamma.view(1, c, 1, 1) * x_norm + \
                   self.beta.view(1, c, 1, 1)
```

### 使用 PyTorch 内置 BN

```python
import torch.nn as nn

# 全连接层：num_features 是特征数
bn_fc = nn.BatchNorm1d(num_features=128)

# 卷积层：num_features 是通道数
bn_conv = nn.BatchNorm2d(num_features=64)
```

### 在 ResNet 中使用 BN 的典型模式

```python
class Bottleneck(nn.Module):
    def __init__(self, in_channels, out_channels, stride=1):
        super().__init__()
        self.conv1 = nn.Conv2d(in_channels, out_channels, kernel_size=1)
        self.bn1 = nn.BatchNorm2d(out_channels)
        self.conv2 = nn.Conv2d(out_channels, out_channels, kernel_size=3, 
                               stride=stride, padding=1)
        self.bn2 = nn.BatchNorm2d(out_channels)
        self.conv3 = nn.Conv2d(out_channels, out_channels * 4, kernel_size=1)
        self.bn3 = nn.BatchNorm2d(out_channels * 4)
        self.relu = nn.ReLU(inplace=True)
    
    def forward(self, x):
        identity = x
        
        out = self.conv1(x)
        out = self.bn1(out)
        out = self.relu(out)
        
        out = self.conv2(out)
        out = self.bn2(out)
        out = self.relu(out)
        
        out = self.conv3(out)
        out = self.bn3(out)
        
        out += identity  # 残差连接
        out = self.relu(out)
        
        return out
```

## 常见问题与陷阱

### BN 在小 batch 场景下的替代方案

当 batch size 必须很小时（如视频理解、3D 医学图像），可以考虑：

1. **GroupNorm**：最直接的替代，不依赖 batch size，效果稳定
2. **Batch Renorm**：BN 的改进版，引入额外参数增强小 batch 稳定性
3. **SyncBN**：跨 GPU 同步计算 BN 统计量，等价于扩大 batch size

### BN 与分布式训练

在分布式训练中，每个 GPU 处理不同的数据子集。标准的 BN 在每个 GPU 上独立计算统计量，这相当于使用了更小的 batch size。解决方案：

- **SyncBatchNorm**：跨 GPU 同步均值和方差的计算
- PyTorch 中通过 `nn.SyncBatchNorm` 替代 `nn.BatchNorm2d`

```python
# 将模型中的 BN 替换为 SyncBN
model = nn.SyncBatchNorm.convert_sync_batchnorm(model)
```

### BN 在微调时的注意事项

1. **冻结 BN 层**：迁移学习中，如果目标数据集很小，建议冻结预训练模型的 BN 参数
2. **BN 的 running stats**：冻结时需同时固定 running_mean 和 running_var
3. **小数据集**：在目标数据集上重新估计 running stats 可能导致性能下降

```python
def freeze_bn(model):
    for module in model.modules():
        if isinstance(module, (nn.BatchNorm1d, nn.BatchNorm2d, nn.BatchNorm3d)):
            module.eval()  # 固定 running stats
            module.requires_grad_(False)  # 不更新 gamma, beta
```

### 训练与推理模式切换

BN 在训练和推理时行为不同。**务必**正确切换模型模式：

```python
model.train()  # 训练模式：使用 batch 统计量
# ... 训练代码 ...

model.eval()   # 推理模式：使用全局 running stats
# ... 推理代码 ...
```

忘记切换 `model.eval()` 是使用 BN 时最常见的错误，会导致推理结果不稳定甚至错误。

## 历史与展望

### 时间线

| 年份 | 里程碑 | 贡献者 |
|------|--------|--------|
| 2015 | BN 论文发表，提出 ICS 解释 | Ioffe & Szegedy |
| 2016 | LayerNorm 提出，用于 RNN | Ba et al. |
| 2017 | Batch Renorm 改进小 batch 场景 | Ioffe |
| 2018 | "How Does BN Help?" 推翻 ICS 解释 | Santurkar et al. |
| 2018 | GroupNorm 提出，解决小 batch 问题 | Wu & He |
| 2020 | Normalization-Free 网络尝试 | Brock et al. |
| 2022 | 归一化替代研究趋于成熟 | 多个方向 |

### 争议与反思

2017 年 NeurIPS 大会上，Ali Rahimi 在接受"Test of Time Award"时，将现代深度学习实践比作**炼金术**，以 BN 的内部协变量偏移解释作为典型案例，指出许多流行的技术缺乏严格的理论基础。这场演讲引发了深度学习社区对"工程实践 vs 科学理解"之间差距的广泛讨论。

Santurkar 等人（2018）随后证明，BN 的成功与内部协变量偏移关系不大，其真正作用是**平滑优化景观**。这一发现说明，深度学习中的许多"直觉解释"可能并不准确，技术的有效性有时在发现其真正原因之前就已经被实践经验证实。

尽管如此，BN 在实践中仍是不可或缺的技术。即使我们对它的理解在不断深化，它在图像分类器中的有效性已被数万次引用和无数实验证明。

## 延伸阅读

- 原始论文：[Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift](https://arxiv.org/abs/1502.03167) (Ioffe & Szegedy, 2015)
- 平滑优化解释：[How Does Batch Normalization Help Optimization?](https://arxiv.org/abs/1805.11604) (Santurkar et al., 2018)
- GroupNorm：[Group Normalization](https://arxiv.org/abs/1803.08494) (Wu & He, 2018)
- LayerNorm：[Layer Normalization](https://arxiv.org/abs/1607.06450) (Ba et al., 2016)
- [动手学深度学习 - 批量规范化](https://zh.d2l.ai/chapter_convolutional-modern/batch-norm.html)

参见： [激活函数](/zh/ai/ml/activation-function)、[正则化](/zh/ai/ml/regularization)、[过拟合与泛化](/zh/ai/ml/overfitting-generalization)

