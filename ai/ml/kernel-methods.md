---
title: "核方法"
path: "ai/ml/kernel-methods"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:21.513Z"
---
# 核方法

核方法（Kernel Methods）是机器学习中一类强大的算法框架，其核心思想是通过**核技巧**（Kernel Trick）将低维空间中的线性模型隐式地扩展到高维特征空间，从而在不显式计算高维映射的情况下处理非线性问题。支持向量机（SVM）是核方法最著名的代表，此外核方法还广泛用于降维（Kernel PCA）、回归（Kernel Ridge Regression）、聚类等任务。

## 为什么需要核方法

现实世界中的数据往往不是线性可分的。例如，在二维平面上，如果两类数据呈同心圆分布，任何线性分类器都无法完美分割它们。

**一个具体例子：** 假设你在二维空间中有以下数据点：
- 类别 A：以原点为中心、半径 $1$ 以内的点
- 类别 B：半径 $1$ 到 $2$ 之间的环状区域

在原始二维空间中，找不到一条直线能分开这两类数据。但如果将每个点 $(x, y)$ 映射到三维空间 $(x, y, x^2 + y^2)$，那么类别 A 的点在新空间中 $z < 1$，类别 B 的点 $z \geq 1$，一个简单的平面 $z = 1$ 即可完美分割。

### 特征映射的维度灾难

直接进行特征映射会面临严重的**维度灾难**（Curse of Dimensionality）。考虑一个 $d$ 维输入和 $p$ 阶多项式映射：

- $d = 100$ 时，$2$ 阶多项式的特征空间维度约为 $O(d^2/2) \approx 5,000$
- $3$ 阶多项式约为 $O(d^3/6) \approx 166,667$

直接计算映射后的特征向量并求内积，计算复杂度为 $O(d^p)$，对于高维数据来说完全不切实际。

## 核技巧：数学原理

核技巧的核心思想是：**直接定义高维空间中的内积，而不显式计算映射函数**。

### 从特征映射到核函数

令 $\phi: \mathcal{X} \to \mathcal{F}$ 为从输入空间到特征空间的映射。核函数定义为：

$$
K(\mathbf{x}, \mathbf{z}) = \langle \phi(\mathbf{x}), \phi(\mathbf{z}) \rangle
$$

关键洞察是：许多机器学习算法（如 SVM）在求解过程中只依赖于数据点之间的内积，而非单个数据点的具体坐标。因此，如果能定义一个函数 $K$ 直接计算高维空间中的内积，就无需显式构造 $\phi$。

### 多项式核的数值示例

以下用具体数字说明核技巧的计算优势：

**输入数据：** $\mathbf{x} = (2, 3)$，$\mathbf{z} = (4, 5)$

**显式映射法（$2$ 阶多项式）：**
映射函数 $\phi(x_1, x_2) = (1, \sqrt{2}x_1, \sqrt{2}x_2, x_1^2, x_2^2, \sqrt{2}x_1x_2)$

计算映射：
- $\phi(\mathbf{x}) = (1, 2\sqrt{2}, 3\sqrt{2}, 4, 9, 6\sqrt{2})$
- $\phi(\mathbf{z}) = (1, 4\sqrt{2}, 5\sqrt{2}, 16, 25, 20\sqrt{2})$

内积 = $1 \cdot 1 + 8 \cdot 1 + 15 \cdot 1 + 4 \cdot 16 + 9 \cdot 25 + 120 \cdot 2 = 1 + 8 + 15 + 64 + 225 + 240 = 553$

**核函数法：**
使用多项式核 $K(\mathbf{x}, \mathbf{z}) = (\mathbf{x}^T \mathbf{z} + 1)^2$

先计算 $\mathbf{x}^T \mathbf{z} = 2 \cdot 4 + 3 \cdot 5 = 8 + 15 = 23$

再计算 $(23 + 1)^2 = 24^2 = 576$

**计算量对比：**

| 方法 | 乘法次数 | 加法次数 | 存储需求 |
|------|---------|---------|---------|
| 显式映射 | $\approx 12$（映射）+ $12$（内积） | $\approx 6$ + $5$ | $6$ 维向量 |
| 核函数 | $2$（内积）+ $1$（平方） | $1$ | $2$ 维向量 |

核方法将计算复杂度从 $O(d^p)$ 降到了 $O(d)$，内存需求也从 $O(d^p)$ 降到了 $O(d)$。

### Mercer 定理

并非任意二元函数都能成为核函数。Mercer 定理给出了一个函数成为有效核函数的充要条件：

**定理：** 对称函数 $K: \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ 是一个有效核函数，当且仅当对于任意有限数据集 ${\mathbf{x}_1, \dots, \mathbf{x}_n}$，其 Gram 矩阵 $\mathbf{K}$（其中 $K_{ij} = K(\mathbf{x}_i, \mathbf{x}_j)$）是**半正定矩阵**（Positive Semi-Definite, PSD）。

半正定的含义是：对于任意向量 $\mathbf{c} \in \mathbb{R}^n$，有 $\mathbf{c}^T \mathbf{K} \mathbf{c} \geq 0$。这一性质保证了映射到高维空间后内积结构的合理性。

常见的半正定核构造技巧包括：
- 核的线性组合：若 $K_1$ 和 $K_2$ 是核，则 $K_1 + K_2$ 和 $aK_1$（$a \geq 0$）也是核
- 核的乘积：$K_1 \cdot K_2$ 是核
- 多项式变换：若 $K$ 是核，则 $p(K)$ 也是核（$p$ 是系数非负的多项式）
- 指数族：$\exp(K)$ 是核

## 常用核函数

### 线性核

$$
K(\mathbf{x}, \mathbf{z}) = \mathbf{x}^T \mathbf{z}
$$

线性核实际上就是原始空间中的标准内积，使用线性核的 SVM 等价于线性 SVM。适用于数据本身已经线性可分或特征维度很高的场景（如文本分类）。

**适用场景：** 文本分类（如垃圾邮件检测，特征维度可达数十万）、特征维度远大于样本量的高维稀疏数据。

### 多项式核

$$
K(\mathbf{x}, \mathbf{z}) = (\gamma \mathbf{x}^T \mathbf{z} + r)^d
$$

其中 $d$ 是多项式次数，$\gamma$ 是缩放系数，$r$ 是偏置项。

- $d = 1$ 时退化为线性核（带有偏置项）
- $d = 2$ 时可捕捉特征间的两两交互（二阶特征组合）
- 更大的 $d$ 对应更复杂的决策边界，但容易过拟合

**参数影响示例：** 以 XOR 问题为例，$d = 1$ 无法分离，$d = 2$ 完美分离，$d = 3$ 效果更好但可能过拟合。

### RBF（高斯径向基）核

$$
K(\mathbf{x}, \mathbf{z}) = \exp(-\gamma \|\mathbf{x} - \mathbf{z}\|^2)
$$

这是最常用、最通用的核函数，其中 $\gamma > 0$ 控制核函数的宽度（$\gamma = \frac{1}{2\sigma^2}$）。

**数值示例：** 设 $\mathbf{x} = (1, 2)$，$\mathbf{z} = (3, 4)$，$\gamma = 0.1$

$$
\|\mathbf{x} - \mathbf{z}\|^2 = (1-3)^2 + (2-4)^2 = 4 + 4 = 8
$$

$$
K(\mathbf{x}, \mathbf{z}) = \exp(-0.1 \times 8) = \exp(-0.8) \approx 0.449
$$

**$\gamma$ 参数对模型的影响：**
- $\gamma$ 很小（如 $0.001$）：核函数很宽，每个样本影响范围大 → 模型过于平滑，可能欠拟合
- $\gamma$ 适中（如 $0.1$）：合理的决策边界复杂度
- $\gamma$ 很大（如 $10.0$）：核函数很窄，每个样本只影响自身附近 → 模型过于复杂，可能严重过拟合（退化为最近邻分类器）

RBF 核相当于将数据映射到了无穷维空间（通过泰勒展开可证明），但同时通过 $\gamma$ 参数控制了有效复杂度，因此具有很强的表达能力。

### Sigmoid 核

$$
K(\mathbf{x}, \mathbf{z}) = \tanh(\gamma \mathbf{x}^T \mathbf{z} + r)
$$

来源于神经网络中的激活函数。在某些参数设置下，Sigmoid 核不等价于任何 PSD 核，但在实际应用中仍可工作。使用 Sigmoid 核的两层 SVM 在数学上等价于一个两层神经网络。

### 拉普拉斯核

$$
K(\mathbf{x}, \mathbf{z}) = \exp(-\gamma \|\mathbf{x} - \mathbf{z}\|_1)
$$

与 RBF 核类似，但使用 $L_1$ 范数而非 $L_2$ 范数。对异常值更鲁棒，适用于高维稀疏数据。

### 核函数对比

| 核函数 | 公式 | 超参数 | 特征空间维度 | 适用场景 |
|--------|------|--------|-------------|---------|
| 线性 | $\mathbf{x}^T \mathbf{z}$ | 无 | 原始维度 | 高维稀疏数据 |
| 多项式 | $(\gamma \mathbf{x}^T \mathbf{z} + r)^d$ | $\gamma, r, d$ | 有限（组合数） | 特征交互重要 |
| RBF | $\exp(-\gamma \|\mathbf{x} - \mathbf{z}\|^2)$ | $\gamma$（或 $\sigma$） | 无穷维 | 默认首选，通用 |
| Sigmoid | $\tanh(\gamma \mathbf{x}^T \mathbf{z} + r)$ | $\gamma, r$ | 不一定 PSD | 神经网络的数学类比 |
| 拉普拉斯 | $\exp(-\gamma \|\mathbf{x} - \mathbf{z}\|_1)$ | $\gamma$ | 无穷维 | 高维稀疏，异常值存在 |

## 核方法的应用

### 核支持向量机（Kernel SVM）

SVM 的对偶形式完全由核函数表达。原始 SVM 的优化目标是：

$$
\min_{\mathbf{w}, b} \frac{1}{2} \|\mathbf{w}\|^2 \quad \text{s.t.} \quad y_i (\mathbf{w}^T \mathbf{x}_i + b) \geq 1, \; \forall i
$$

借助拉格朗日对偶性，转化为对偶问题：

$$
\max_{\alpha} \sum_{i=1}^n \alpha_i - \frac{1}{2} \sum_{i=1}^n \sum_{j=1}^n \alpha_i \alpha_j y_i y_j K(\mathbf{x}_i, \mathbf{x}_j)
$$

约束条件：$0 \leq \alpha_i \leq C$，$\sum_i \alpha_i y_i = 0$

决策函数：
$$
f(\mathbf{x}) = \text{sign} \left( \sum_{i=1}^n \alpha_i y_i K(\mathbf{x}_i, \mathbf{x}) + b \right)
$$

注意：只有 $\alpha_i > 0$ 的样本点（称为**支持向量**）才对决策边界有贡献。在 RBF 核 SVM 中，支持向量通常是决策边界附近的样本。

**数值示例：** 假设有 3 个支持向量 $(x_1, x_2, y)$：$(1, 0, +1)$，$(0, 1, +1)$，$(-1, 0, -1)$，且 $\alpha = [0.5, 0.5, 0.5]$。对于新样本 $\mathbf{x} = (0.5, 0.5)$，使用 RBF 核 $\gamma = 0.5$，只需计算与每个支持向量的核函数值并加权求和。

### 核主成分分析（Kernel PCA）

标准 PCA 寻找数据方差最大的方向，但只能发现线性结构。Kernel PCA 通过核技巧在特征空间中执行 PCA，能够发现非线性结构。

**算法步骤：**
1. 计算核矩阵 $\mathbf{K}$（$n \times n$），其中 $K_{ij} = K(\mathbf{x}_i, \mathbf{x}_j)$
2. 对核矩阵中心化：$\tilde{\mathbf{K}} = \mathbf{K} - \mathbf{1}_n \mathbf{K} - \mathbf{K} \mathbf{1}_n + \mathbf{1}_n \mathbf{K} \mathbf{1}_n$，其中 $\mathbf{1}_n$ 是 $n \times n$ 的全 $1/n$ 矩阵
3. 对 $\tilde{\mathbf{K}}$ 进行特征值分解
4. 取前 $k$ 个最大特征值对应的特征向量作为主成分方向

Kernel PCA 在降维后的可视化效果通常优于线性 PCA。例如，在瑞士卷数据集上，PCA 无法展开卷曲结构，而 Kernel PCA 配合 RBF 核可以成功展开。

### 核岭回归（Kernel Ridge Regression）

线性岭回归的目标是最小化 $\|\mathbf{X}\mathbf{w} - \mathbf{y}\|^2 + \lambda \|\mathbf{w}\|^2$，其解为 $\mathbf{w} = (\mathbf{X}^T \mathbf{X} + \lambda \mathbf{I})^{-1} \mathbf{X}^T \mathbf{y}$。

通过核技巧化为对偶形式（用表示定理）：

$$
f(\mathbf{x}) = \sum_{i=1}^n \alpha_i K(\mathbf{x}_i, \mathbf{x})
$$

其中 $\alpha = (\mathbf{K} + \lambda \mathbf{I})^{-1} \mathbf{y}$。

KRR 与 Gaussian Process Regression 在数学上等价（使用相同的核函数时），区别在于 GPR 提供了概率预测和不确定性估计。

### 核 K-Means 聚类

标准 K-Means 只能发现球状簇。核 K-Means 通过在特征空间中执行聚类，可以识别出任意形状的簇。其核心思想是将每个样本到聚类中心的距离用核函数表达：

$$
\|\phi(\mathbf{x}_i) - \mathbf{c}_k\|^2 = K(\mathbf{x}_i, \mathbf{x}_i) - \frac{2}{n_k} \sum_{j \in C_k} K(\mathbf{x}_i, \mathbf{x}_j) + \frac{1}{n_k^2} \sum_{j, l \in C_k} K(\mathbf{x}_j, \mathbf{x}_l)
$$

## 核方法的理论基础：RKHS

再生核希尔伯特空间（Reproducing Kernel Hilbert Space, RKHS）为核方法提供了坚实的数学基础。

**定义：** 希尔伯特空间 $\mathcal{H}$ 是再生核希尔伯特空间，如果存在一个核函数 $K: \mathcal{X} \times \mathcal{X} \to \mathbb{R}$，使得：
1. 对于任意 $\mathbf{x} \in \mathcal{X}$，$K(\cdot, \mathbf{x}) \in \mathcal{H}$
2. **再生性质**：对于任意 $f \in \mathcal{H}$ 和任意 $\mathbf{x} \in \mathcal{X}$，有 $\langle f, K(\cdot, \mathbf{x}) \rangle = f(\mathbf{x})$

再生性质意味着核函数 $K$ 的"切片" $K(\cdot, \mathbf{x})$ 在该空间中的作用类似于一个"求值函数"——计算 $f$ 在点 $\mathbf{x}$ 的值，等价于求 $f$ 与 $K(\cdot, \mathbf{x})$ 的内积。

**表示定理（Representer Theorem）：** 在 RKHS 上求解的经验风险最小化问题，其最优解可以表示为核函数的有限线性组合：

$$
f^*(\mathbf{x}) = \sum_{i=1}^n \alpha_i K(\mathbf{x}_i, \mathbf{x})
$$

这一结果至关重要：它说明任何 RKHS 上的学习问题，其解都可以用训练数据的核函数展开，而无需显式地探索无穷维空间。

## 核方法与大模型的联系：Neural Tangent Kernel

核方法在深度学习时代仍然保持重要地位，最显著的例子是**神经正切核**（Neural Tangent Kernel, NTK）。

NTK 揭示了无限宽度神经网络与核方法之间的深刻联系：当神经网络的宽度趋于无穷大时，网络的训练动态等价于一个 kernel regression 过程。

**核心思想：** 令 $f(\mathbf{x}; \theta)$ 为一个神经网络。在梯度下降训练过程中，参数的更新导致输出的变化。对于无限宽网络，在初始化时刻，网络的 Jacobian 矩阵 $\nabla_\theta f(\mathbf{x}; \theta)$ 的内积定义了一个核函数：

$$
\Theta(\mathbf{x}, \mathbf{x}') = \langle \nabla_\theta f(\mathbf{x}; \theta_0), \nabla_\theta f(\mathbf{x}'; \theta_0) \rangle
$$

在无限宽极限下，这个核在训练过程中保持不变，且网络的行为等价于使用该核的核回归。这意味着：
- 训练深度神经网络 ≈ 求解一个 kernel regression 问题
- 网络的泛化能力由 NTK 的特征值分布决定
- 这也解释了为什么某些架构比其他架构学习效果更好

## 实践指南与核选择

### 核选择的一般原则

| 数据特征 | 推荐核 | 理由 |
|---------|--------|------|
| 线性可分 | 线性核 | 计算最快，可解释性好 |
| 低维、数据量大 | RBF 核 | 表达能力强，适合复杂边界 |
| 高维、稀疏（如文本） | 线性核 | 已经是高维空间，核技巧收益小 |
| 图像/像素数据 | RBF 核 | 像素空间高度非线性 |
| 特征间交互重要 | 多项式核 | 显式建模特征组合 |

### 超参数调优

对于最常用的 RBF 核 SVM，有两个关键参数：

1. **$\gamma$（gamma）：** 控制单个样本的影响半径
   - 常用调优范围：$\{0.001, 0.01, 0.1, 1, 10\}$
   - 经验规则：$\gamma \approx 1 / (\text{特征维度} \times \text{特征方差})$ 作为起点

2. **$C$（惩罚系数）：** 控制对误分类的容忍度
   - 常用调优范围：$\{0.01, 0.1, 1, 10, 100\}$
   - $C$ 越大 → 对训练误差惩罚越大 → 决策边界更复杂 → 可能过拟合
   - $C$ 越小 → 对训练误差容忍度大 → 决策边界更平滑 → 可能欠拟合

**推荐调参方法：** 网格搜索（Grid Search）配合交叉验证。对于 RBF 核，通常在 $\log$ 尺度上搜索 $(\gamma, C)$ 的组合。

### 大规模数据的挑战

核方法的一个主要局限是**可扩展性**：

- 核矩阵 $\mathbf{K}$ 的大小为 $n \times n$，存储复杂度 $O(n^2)$
- 求解 SVM 对偶问题的时间复杂度 $O(n^2)$ 到 $O(n^3)$
- 对于 $n > 10,000$ 的数据集，标准的核方法变得计算昂贵

**应对策略：**
- **Nyström 近似：** 随机采样 $m \ll n$ 个锚点，用低秩近似 $K \approx \tilde{K}$，复杂度降为 $O(m^3 + m n)$
- **随机 Fourier 特征：** 利用 Bochner 定理，对平移不变核（如 RBF 核）用随机傅里叶特征显式近似 $\phi(\mathbf{x})$，将问题转化为线性模型
- **分块/迭代方法：** 如 LIBSVM 的 SMO 算法，使用 $O(n)$ 到 $O(n^2)$ 的迭代复杂度

## 核方法的优劣总结

### 优势

- **理论基础坚实：** RKHS 提供严格的数学框架，保证解的存在性和唯一性
- **非线性处理能力强：** 用线性方法解决非线性问题
- **对偶形式**：借助对偶表示，算法的复杂度取决于样本数而非特征维度
- **可解释性**：通过支持向量揭示对决策贡献最大的样本

### 劣势

- **可扩展性差：** 核矩阵的 $O(n^2)$ 存储和 $O(n^2)$ 到 $O(n^3)$ 计算复杂度限制了样本量
- **特征选择困难：** 映射后的特征空间抽象，难以解释特征重要性
- **核选择依赖经验：** 没有通用规则选择最佳核函数和超参数
- **概率输出缺失：** 标准 SVM 直接输出类别而非概率（可通过 Platt scaling 解决）

## 总结

核方法是机器学习历史上最具影响力的理论框架之一，它将线性模型的简洁性与非线性表达的能力以优雅的数学形式统一起来。核技巧的本质——通过隐式的高维映射代替显式特征工程——不仅在 SVM 中大放异彩，也渗透到了 PCA、回归、聚类等几乎所有的无监督和有监督学习范式中。

NTK 的发现进一步表明，核方法的思想在深度学习时代仍然具有基础性的解释力。理解核方法，不仅有助于掌握传统机器学习工具箱，也为深入理解现代深度学习的理论机制提供了重要视角。

## 参考文献

- Hofmann, T., Schölkopf, B., & Smola, A. J. (2008). *Kernel methods in machine learning*. The Annals of Statistics, 36(3), 1171-1220.
- Schölkopf, B., & Smola, A. J. (2002). *Learning with Kernels: Support Vector Machines, Regularization, Optimization, and Beyond*. MIT Press.
- Shawe-Taylor, J., & Cristianini, N. (2004). *Kernel Methods for Pattern Analysis*. Cambridge University Press.
- Jacot, A., Gabriel, F., & Hongler, C. (2018). *Neural Tangent Kernel: Convergence and Generalization in Neural Networks*. NeurIPS 2018.
- Rahimi, A., & Recht, B. (2007). *Random Features for Large-Scale Kernel Machines*. NeurIPS 2007.
- Williams, C. K. I., & Seeger, M. (2001). *Using the Nyström Method to Speed Up Kernel Machines*. NeurIPS 2001.

---

*本文基于原骨架页面进行扩展完善。原创建日期：2026-06-11*

