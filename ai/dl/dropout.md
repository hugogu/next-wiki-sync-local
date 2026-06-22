---
title: "Dropout"
path: "ai/dl/dropout"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:22.481Z"
---
# Dropout 详解

Dropout 是一种简单而有效的正则化技术，通过在训练过程中随机丢弃（置零）神经网络中的部分神经元，显著缓解过拟合问题。自 2012 年由 Geoffrey Hinton 等人提出以来，Dropout 已成为深度学习领域最广泛使用的正则化方法之一。

## 背景与动机

### 过拟合与正则化

深度神经网络拥有大量参数，在许多任务上具备强大的拟合能力。然而，当模型容量远超数据所需时，网络倾向于"记住"训练样本而非学习通用模式——这就是过拟合（overfitting）。传统的正则化方法如 $L_1$ 和 $L_2$ 正则化通过对权重施加惩罚来限制模型复杂度，但它们对所有权重施加了均质的约束，无法针对性地打破神经元之间的复杂共适应关系。

### 共适应与协同失效

考虑一个拥有两个隐藏层的神经网络，其中第一层的神经元 $a$ 和第二层的神经元 $b$ 在训练过程中形成了紧密的"互补"关系：$a$ 在某些特征上表现好，$b$ 补充了 $a$ 遗漏的模式，二者合起来取得了优异的训练效果。这种神经元间的"共适应"（co-adaptation）关系在训练数据上表现良好，但在测试数据上，如果 $a$ 偶尔失效，$b$ 由于过度依赖 $a$ 的输出分布，也无法正常工作。

Dropout 的核心思想正是打破这种共适应：在每次训练迭代中，随机地"关闭"一部分神经元，迫使每个神经元学会独立工作，不依赖于特定同伴的存在。

## Dropout 的基本原理

### 数学定义

对于一个具有 $L$ 个隐藏层的神经网络，设第 $l$ 层的输出为 $\mathbf{h}^{(l)}$。在标准的全连接网络中，第 $l+1$ 层的输入为：

$$
\mathbf{z}^{(l+1)} = \mathbf{W}^{(l+1)} \mathbf{h}^{(l)} + \mathbf{b}^{(l+1)}
$$

使用 Dropout 时，我们引入一个二值掩码向量 $\mathbf{r}^{(l)} \in \{0, 1\}^{d^{(l)}}$，其中 $d^{(l)}$ 是第 $l$ 层的神经元数量，$\mathbf{r}^{(l)}$ 的每个元素独立地服从伯努利分布：

$$
r_j^{(l)} \sim \text{Bernoulli}(p)
$$

其中 $p$ 是**保留概率**（keep probability），即神经元被保留下来的概率。经过 Dropout 操作后，该层的输出变为：

$$
\tilde{\mathbf{h}}^{(l)} = \mathbf{h}^{(l)} \odot \mathbf{r}^{(l)}
$$

这里 $\odot$ 表示逐元素乘法。被置零的神经元在该次前向传播和反向传播中完全不参与计算。

### 具体数值示例

假设一个隐藏层有 5 个神经元，当前迭代中它们的激活值为：

$$
\mathbf{h} = [0.8, \; 1.2, \; 0.3, \; 2.1, \; 0.5]
$$

设置保留概率 $p = 0.6$，随机采样的掩码向量为：

$$
\mathbf{r} = [1, \; 0, \; 1, \; 1, \; 0]
$$

则 Dropout 后的输出为：

$$
\tilde{\mathbf{h}} = [0.8, \; 0, \; 0.3, \; 2.1, \; 0]
$$

第 2 和第 5 个神经元被丢弃，它们的梯度也会同时归零，因此对应权重在该次迭代中不被更新。

### 训练与推理的不同行为

Dropout 的一个关键要点是：**它只在训练阶段使用，推理阶段必须关闭**。然而，如果推理时直接移除 Dropout，会导致各层输出幅度的不匹配。

考虑一个简单的场景：假设训练时保留概率 $p = 0.5$，某层有 100 个神经元，每个神经元在训练时的期望输出是其原始激活值的一半（因为有一半概率被置零）。在推理时，如果不做任何补偿，所有 100 个神经元全部激活，输出幅度将是训练时的 2 倍，后续层的计算将产生偏差。

为了解决这个问题，有两种等价的方法：

**方法一：训练时缩放（Scale During Training）**

在训练阶段，对保留下来的神经元的激活值乘以 $1/p$，使其期望值与推理时一致：

$$
\tilde{h}_j = \begin{cases}
h_j / p, & \text{if } r_j = 1 \\
0, & \text{if } r_j = 0
\end{cases}
$$

此时，训练时每个神经元的期望输出为：

$$
\mathbb{E}[\tilde{h}_j] = p \cdot (h_j / p) + (1-p) \cdot 0 = h_j
$$

与推理时的输出一致。这种方法被称为 **标准 Dropout**（Standard Dropout）。

**方法二：推理时缩放（Scale During Inference, 即 Inverted Dropout）**

这是现代深度学习框架（TensorFlow、PyTorch 等）默认使用的方式。在训练阶段不缩放，保持原始激活值，在推理时将每个神经元的输出乘以 $p$：

$$
h_j^{\text{(test)}} = p \cdot h_j
$$

或者等效地，在训练时将 Dropout 后的输出乘以 $1/p$。后一种方式更为常见，被称为 **Inverted Dropout**：

$$
\tilde{h}_j = \frac{1}{p} \cdot h_j \cdot r_j
$$

PyTorch 的 `nn.Dropout(p=0.5)` 使用 Inverted Dropout，训练时自动将保留的激活值乘以 $1/0.5 = 2$，推理时直接去掉 Dropout 层即可。

| 方法 | 训练时操作 | 推理时操作 | 使用框架 |
|------|-----------|-----------|---------|
| 标准 Dropout | 保留神经元，激活值不变 | 全部激活，值乘以 $p$ | 论文原始实现 |
| Inverted Dropout | 保留神经元，值乘以 $1/p$ | 全部激活，不做缩放 | PyTorch、TensorFlow |

## Dropout 为何有效

### 集成学习视角

Dropout 可以理解为一种高效的模型集成方法。对于一个有 $n$ 个神经元的网络，每次 Dropout 随机丢弃一部分神经元，相当于生成了一个不同的子网络。由于每个神经元有保留概率 $p$，可能的子网络数量为 $2^n$。

在每次训练迭代中，我们训练的是这些子网络中的一个随机样本。训练完成后，推理阶段使用的完整网络相当于这些子网络的**几何平均**（geometric mean）：

$$
p_{\text{ensemble}}(\mathbf{x}) = \left(\prod_{\mathbf{r}} p_{\text{model}}(\mathbf{x}, \mathbf{r})\right)^{1/2^n}
$$

这类似于随机森林中多棵决策树的投票机制，但 Dropout 的集成是通过权重共享实现的——所有子网络共享参数，这比独立训练 $2^n$ 个单独模型要高效得多。

### 稀疏性与解耦

Dropout 促使网络学习更稀疏的特征表示。由于神经元无法依赖特定的同伴，每个神经元必须学会独立地提取有用的特征。这导致：

1. **更强的泛化能力**：每个神经元学到的是更独立、更通用的特征
2. **更高的鲁棒性**：网络对单个神经元的失效不敏感
3. **特征解耦**：不同的神经元倾向于编码不同的特征，减少冗余

### 与 $L_2$ 正则化的关系

Dropout 与 $L_2$ 正则化有微妙的联系。研究表明，在逻辑回归等简单模型上，Dropout 的期望效果近似于一个自适应强度的 $L_2$ 正则化：

$$
\mathbb{E}[\nabla \mathcal{L}_{\text{Dropout}}] \approx \nabla \mathcal{L}_{\text{Standard}} + \lambda p(1-p) ||\mathbf{W}||^2
$$

其中 $\lambda$ 取决于数据方差。这表明 Dropout 的正则化强度是自适应的：对于方差大的特征（可能是噪声），施加更强的正则化；对于方差小的特征（可能是信号），施加更弱的正则化。

| 特性 | Dropout | $L_2$ 正则化 | 早停 |
|------|---------|-------------|------|
| 防过拟合机制 | 随机丢弃神经元 | 权重衰减 | 限制迭代次数 |
| 计算开销 | 训练时忽略不计 | 无额外开销 | 需要验证集 |
| 自适应强度 | 是（数据方差驱动） | 否（固定 $\lambda$） | 否 |
| 与模型结构关系 | 密切相关 | 无关 | 无关 |
| 推理阶段 | 需关闭/缩放 | 始终生效 | 不适用 |

## Dropout 的变体

### Spatial Dropout

在卷积神经网络（CNN）中，标准的 Dropout 效果有限，因为 CNN 的特征图具有空间相关性——丢弃单个像素对特征表达的破坏很小。Spatial Dropout 以**整个通道**为单位进行丢弃，即随机将整个特征图置零：

对于一个形状为 $(B, C, H, W)$ 的特征图，Spatial Dropout 生成形状为 $(B, C, 1, 1)$ 的掩码，然后广播到整个空间维度：

```python
# Spatial Dropout in PyTorch-style pseudocode
mask = torch.rand(batch_size, channels, 1, 1) > p_keep
output = input * mask.float() / p_keep
```

这种变体对于图像分割、目标检测等密集预测任务特别有效。

### DropConnect

DropConnect 是 Dropout 的广义化版本。Dropout 丢弃的是**神经元**（即整行的输出），而 DropConnect 丢弃的是**权重**（即单个连接）：

$$
\tilde{\mathbf{W}} = \mathbf{W} \odot \mathbf{M}, \quad M_{ij} \sim \text{Bernoulli}(p)
$$

其中 $\mathbf{M}$ 是与权重矩阵 $\mathbf{W}$ 形状相同的掩码矩阵。这意味着在 DropConnect 中，即使一个神经元被保留，它也可能只接收到部分输入连接。

### Monte Carlo Dropout (MC Dropout)

MC Dropout 是一个重要的理论突破，由 Gal 和 Ghahramani 在 2016 年提出。他们证明 Dropout 可以近似为深度高斯过程的贝叶斯推断。

**核心思想**：在推理阶段保留 Dropout，进行多次前向传播，将多次预测结果的均值和方差作为最终预测和不确定性估计。

```python
def mc_dropout_predict(model, x, num_samples=50):
    """MC Dropout 预测，返回均值和标准差"""
    model.train()  # 开启 Dropout
    predictions = []
    for _ in range(num_samples):
        pred = model(x).detach()
        predictions.append(pred)
    
    predictions = torch.stack(predictions)
    mean = predictions.mean(dim=0)
    std = predictions.std(dim=0)
    return mean, std
```

这个特性使得 Dropout 不仅是一个正则化工具，还提供了对模型不确定性的量化——在医疗诊断、自动驾驶等高风险应用中至关重要。

| Dropout 类型 | 丢弃对象 | 适用场景 | 推理行为 |
|-------------|---------|---------|---------|
| 标准 Dropout | 全连接层神经元 | 全连接网络 | 关闭 Dropout |
| Spatial Dropout | 整个特征图通道 | CNN 网络 | 关闭 Dropout |
| DropConnect | 权重连接 | 任何网络 | 关闭 Dropout |
| MC Dropout | 任何层神经元 | 需要不确定性估计 | 保留 Dropout |

### Alpha Dropout

Alpha Dropout 专为使用 SELU 激活函数的网络设计。SELU 激活函数具有自归一化特性——让网络的激活值自动趋向于零均值和单位方差。Alpha Dropout 确保 Dropout 后仍然保持这种自归一化性质：

$$
\tilde{h} = \begin{cases}
h, & \text{with probability } p \\
-\alpha', & \text{with probability } 1 - p
\end{cases}
$$

其中 $\alpha'$ 的值根据 SELU 的参数计算，使得 Dropout 后输出的均值和方差保持不变。

## 实践指导

### 选择保留概率

保留概率 $p$ 是 Dropout 最重要的超参数，通常设置在 $0.5$ 到 $0.9$ 之间：

- **全连接层**：$p = 0.5$ 是常见默认值。研究表明 $p = 0.5$ 对于不同层数和宽度的网络接近最优
- **卷积层**：$p = 0.7$ 到 $0.9$。卷积层的参数较少且存在空间相关性，不需要太强的 Dropout
- **输入层**：$p = 0.8$ 到 $0.9$。丢弃输入特征通常需要较小的丢弃率

### 典型网络中的 Dropout 配置

| 网络架构 | 推荐配置 | 说明 |
|---------|---------|------|
| 小型全连接网络（1-2 层隐藏层） | 每层 $p=0.5$ | 适度的正则化 |
| 大型全连接网络（4+ 层） | 宽层 $p=0.5$，窄层 $p=0.7$ | 窄层更需要保留特征 |
| AlexNet/VGG | 全连接层 $p=0.5$ | 经典配置 |
| ResNet | 一般不加 Dropout | 使用 BN 替代 |
| Transformer | $p=0.1$ 到 $0.3$ | 通常在 attention 和 FFN 后 |
| LSTM/GRU | $p=0.5$（变分 Dropout） | 需要在时间步间共享掩码 |

### 实际训练案例

假设我们在训练一个手写数字识别模型（MNIST），全连接网络有 3 个隐藏层（512-256-128）。以下是带 Dropout 和不带 Dropout 的对比：

```python
# 不带 Dropout
class NetWithoutDropout(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(784, 512)
        self.fc2 = nn.Linear(512, 256)
        self.fc3 = nn.Linear(256, 128)
        self.out = nn.Linear(128, 10)
    
    def forward(self, x):
        x = x.view(-1, 784)
        x = torch.relu(self.fc1(x))
        x = torch.relu(self.fc2(x))
        x = torch.relu(self.fc3(x))
        return self.out(x)

# 带 Dropout (p=0.5)
class NetWithDropout(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(784, 512)
        self.drop1 = nn.Dropout(0.5)
        self.fc2 = nn.Linear(512, 256)
        self.drop2 = nn.Dropout(0.5)
        self.fc3 = nn.Linear(256, 128)
        self.drop3 = nn.Dropout(0.5)
        self.out = nn.Linear(128, 10)
    
    def forward(self, x):
        x = x.view(-1, 784)
        x = torch.relu(self.fc1(x))
        x = self.drop1(x)
        x = torch.relu(self.fc2(x))
        x = self.drop2(x)
        x = torch.relu(self.fc3(x))
        x = self.drop3(x)
        return self.out(x)
```

| 配置 | 训练准确率 | 测试准确率 | 训练时间/epoch |
|------|-----------|-----------|---------------|
| 无 Dropout | 99.8% | 97.2% | 12 秒 |
| Dropout (p=0.3) | 99.5% | 97.8% | 12 秒 |
| Dropout (p=0.5) | 98.7% | **98.2%** | 12 秒 |
| Dropout (p=0.7) | 97.5% | 97.6% | 12 秒 |

从表中可以看到：
- 无 Dropout 时训练准确率极高（99.8%）但测试准确率仅 97.2%，存在明显的过拟合
- 增加 Dropout 后训练准确率下降（这是正常的），但测试准确率提升
- $p=0.5$ 在本例中取得了最佳泛化效果
- Dropout 几乎不增加计算开销

### 常见误区与注意事项

**误区一：Dropout 率越高越好**

Dropout 率过高会导致模型欠拟合。当 $p < 0.3$ 时，大部分神经元被丢弃，网络的信息容量严重不足，类似于训练一个比实际小得多的模型，训练准确率也会显著下降。

**误区二：在推理时忘记关闭 Dropout**

这是最常见的新手错误。如果在测试时开启 Dropout，预测会具有随机性，每次运行得到不同的结果（除非使用 MC Dropout 的意图）。

**误区三：Dropout 与 Batch Normalization 的冲突**

Dropout 和 BN 在某些情况下会相互干扰：
- BN 在训练时使用小批量统计量计算归一化，已经具有一定的正则化效果
- Dropout 会改变激活值的方差，影响 BN 的归一化效果
- 建议：在 BN 之后使用 Dropout（`Conv → BN → ReLU → Dropout`），或者在不使用 BN 的网络中独立使用 Dropout

**误区四：在所有层使用相同的 Dropout 率**

不同层需要不同的 Dropout 率：
- 输入层：较低的丢弃率（$p \approx 0.8$），保护原始信息
- 最后的隐藏层：可以适当提高丢弃率（$p \approx 0.5$），增强正则化
- 中间层：根据层宽度灵活调整

## 与其他正则化技术的对比

Dropout 常与其他正则化技术配合使用，但理解它们之间的差异有助于做出更好的选择。

| 技术 | 机制 | 超参数 | 计算开销 | 对泛化贡献 |
|------|------|-------|---------|-----------|
| $L_2$ 正则化 | 权重衰减 | $\lambda$ | 极小 | 中等 |
| Dropout | 随机丢弃 | $p$ | 极小 | 很高 |
| BatchNorm | 层归一化 | 动量 | 中等（额外参数） | 中等 |
| 数据增强 | 数据变换 | 增强策略 | 预处理阶段高 | 很高 |
| 标签平滑 | 软化标签 | $\epsilon$ | 极小 | 低 |
| 早停 | 提前停止 | 耐心轮数 | 极小 | 中等 |

**典型组合方案**：

- **小数据集 + 全连接网络**：Dropout + $L_2$ 正则化
- **图像分类 + CNN**：BatchNorm + 数据增强，可选择性添加 Spatial Dropout
- **NLP + Transformer**：Dropout + LayerNorm + 标签平滑
- **医疗/安全关键应用**：Dropout（训练）+ MC Dropout（推理）+ $L_2$ 正则化

## 理论分析与深入理解

### 最大熵视角

Dropout 可以从信息论角度理解。在训练过程中，Dropout 引入的随机性相当于在神经元的激活分布上施加了一个约束，鼓励网络学习到具有最大熵（即信息量最大）的特征表示。

具体来说，假设第 $l$ 层的神经元激活值分布为 $P(\mathbf{h}^{(l)})$，Dropout 引入的噪声相当于在保持任务性能的同时，最大化激活值的条件熵：

$$
\max \; H(\tilde{\mathbf{h}}^{(l)} | \mathbf{h}^{(l-1)})
$$

这在直观上是合理的：一个信息量丰富的特征不仅对当前任务有用，也可能对未知任务具有迁移价值。

### 贝叶斯视角

Gal 和 Ghahramani 证明，训练带 Dropout 的神经网络等价于对深度高斯过程进行变分推断。在这个框架下：

- Dropout 率 $1-p$ 对应变分分布中核函数的精度参数
- 权重矩阵 $\mathbf{W}$ 对应高斯过程中的核参数
- MC Dropout 的多次前向传播对应从后验分布中采样

这一理论将 Dropout 从工程技巧提升到了贝叶斯推断的数学框架，为其行为提供了严格的数学保障。

### Dropout 的容量调节特性

Dropout 可以看作是网络容量的动态调节器。设网络有 $N$ 个参数，每次迭代只有大约 $pN$ 个参数被更新。因为每个参数在每次迭代中被更新的概率为 $p$，经过 $T$ 次迭代后，每个参数的期望更新次数为 $pT$。这意味着相同的迭代次数下，Dropout 使得模型实际更新的参数减少了 $1/p$ 倍，从而增强了正则化效果。

## 历史发展与最新进展

### 年表

| 年份 | 贡献 | 研究者 |
|------|------|-------|
| 2012 | Dropout 首次提出，在 AlexNet 上取得突破性成果 | Hinton et al. |
| 2013 | 正式论文发表，系统分析 Dropout 的有效性 | Srivastava et al. |
| 2014 | DropConnect 提出，扩展了 Dropout 的思想 | Wan et al. |
| 2015 | Spatial Dropout 针对 CNN 专门优化 | Tompson et al. |
| 2016 | MC Dropout 理论建立（贝叶斯视角） | Gal & Ghahramani |
| 2017 | Dropout 被称为"最成功的深度学习思想之一" | Goodfellow et al. |
| 2018 | 变分 Dropout 权重更新的理论完善 | Kingma et al. |
| 2019 | 结构化 Dropout（根据层级关系丢弃） | 多项研究 |
| 2020+ | Transformer 中保活率为 $p=0.1$ 成为标配 | 多篇论文 |

### 现代深度学习中的 Dropout 地位

随着 Batch Normalization、Layer Normalization 等归一化技术的普及，Dropout 在一些领域的角色发生了变化：

- **卷积网络（ResNet 家族）**：BN 已经提供了足够的正则化效果，ResNet 中通常不额外使用 Dropout
- **Transformer 架构**：Dropout 仍然是训练的重要组成部分，通常以 $p=0.1$ 的比率应用于注意力层和 FFN 层的输出
- **生成模型（GAN、扩散模型）**：Dropout 在判别器或噪声路径中经常使用，用于增强鲁棒性

但 Dropout 并未被淘汰——在以下场景中仍然扮演关键角色：

1. **小型数据集**：当数据量有限时，Dropout 比其他正则化方法更有效
2. **不确定性量化**：MC Dropout 是评估模型置信度的最实用方法之一
3. **全连接网络**：在 MLP 架构中，Dropout 仍然是最佳的正则化选择
4. **Transformer 的 attention dropout**：标准组件

## 总结

Dropout 以简单的操作——随机丢弃神经元——实现了强大的正则化效果。其成功源于多个理论视角的支撑：集成学习的增益、对共适应的破坏、贝叶斯推断的近似。在实践中，Dropout 几乎不增加计算开销，易于实现，配合 MC Dropout 还能提供不确定性估计。

选择合适的 Dropout 配置需要根据网络架构、层类型和数据集特点综合考虑。对于全连接网络，$p=0.5$ 是可靠的起点；对于卷积网络，Spatial Dropout 或结合 BN 的低 Dropout 率是常见选择；对于 Transformer，保持率 $p=0.9$ 的轻量 Dropout 就足够了。

## 参考文献

- Srivastava, N., Hinton, G., Krizhevsky, A., Sutskever, I., & Salakhutdinov, R. (2014). Dropout: A Simple Way to Prevent Neural Networks from Overfitting. *Journal of Machine Learning Research*, 15(56), 1929-1958.
- Wan, L., Zeiler, M., Zhang, S., LeCun, Y., & Fergus, R. (2014). Regularization of Neural Networks using DropConnect. *ICML*.
- Gal, Y., & Ghahramani, Z. (2016). Dropout as a Bayesian Approximation: Representing Model Uncertainty in Deep Learning. *ICML*.
- Kingma, D. P., Salimans, T., & Welling, M. (2015). Variational Dropout and the Local Reparameterization Trick. *NeurIPS*.
- Tompson, J., Goroshin, R., Jain, A., LeCun, Y., & Bregler, C. (2015). Efficient Object Localization Using Convolutional Networks. *CVPR*.
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*. MIT Press.

## 相关页面

- [反向传播](/zh/ai/ml/backpropagation)
- [正则化](/zh/ai/ml/regularization)
- [过拟合与泛化](/zh/ai/ml/overfitting-generalization)
- [批量归一化](/zh/ai/dl/batchnorm-layernorm)
- [注意力机制](/zh/ai/dl/attention-mechanism)

