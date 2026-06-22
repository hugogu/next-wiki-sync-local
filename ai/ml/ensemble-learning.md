---
title: "集成学习"
path: "ai/ml/ensemble-learning"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:21.257Z"
---
# 集成学习

集成学习（Ensemble Learning）是机器学习中一类通过组合多个基学习器（Base Learner）来提升预测性能的技术。其核心理念源于一个朴素但深刻的直觉：**群体的集体判断往往优于个体的单独决策**——这与"三个臭皮匠，顶个诸葛亮"的古谚不谋而合。

在机器学习实践中，集成学习几乎总是能在各种任务上带来显著的性能提升。Kaggle 竞赛的获胜方案中，绝大多数都采用了某种形式的集成方法。理解集成学习不仅需要掌握具体算法，更需要理解其背后的**偏差-方差分解**理论，以及不同集成策略在不同问题场景下的适用性。

## 集成学习的核心原理

### 偏差-方差权衡：为什么集成有效

要理解集成学习为什么有效，首先需要回顾**偏差-方差分解**（Bias-Variance Decomposition）。对于回归问题，模型在样本点 $x$ 上的期望测试误差可以分解为：

$$
\mathrm{Err}(x) = \mathrm{Bias}^2(x) + \mathrm{Variance}(x) + \text{不可约噪声}(x)
$$

其中：
- **偏差（Bias）**：模型预测的期望值与真实值之间的差距，反映模型的表达能力。高偏差意味着模型过于简单（欠拟合）。
- **方差（Variance）**：模型在不同训练集上的预测波动程度。高方差意味着模型对训练数据的细节过于敏感（过拟合）。
- **不可约噪声（Irreducible Error）**：数据本身固有的噪声，无法通过任何模型消除。

集成学习的核心价值在于它能够在不过度增加另一项的前提下，显著降低其中一项：

| 集成方法 | 主要作用 | 原理 |
|---------|---------|------|
| Bagging | 降低方差 | 对多个高方差模型取平均，平滑个体预测 |
| Boosting | 降低偏差 | 逐步修正前序模型的错误，提升整体表达能力 |
| Stacking | 同时降低偏差和方差 | 通过元学习器组合异构模型 |

### 多样性：集成的必要条件

如果所有基学习器完全相同，集成将毫无意义。**基学习器之间的多样性（Diversity）**是集成学习成功的必要条件。通过引入多样性的基学习器，集成系统才能在不同的误差模式上互补。

生成多样性的常见策略：

1. **数据扰动**（Bagging）：对训练集进行 Bootstrap 采样，每个基学习器在不同子集上训练
2. **特征扰动**（Random Subspace）：随机选择特征子集
3. **算法扰动**：使用不同的超参数或不同的模型架构
4. **目标扰动**：对标签进行变换或使用不同的损失函数

## Bagging：通过自举聚合降低方差

### 算法原理

**Bagging**（Bootstrap Aggregating）由 Leo Breiman 于 1996 年提出，是最早且最简洁的集成方法之一。其流程如下：

1. 从原始训练集中使用**有放回抽样**（Bootstrap Sampling）生成 $T$ 个大小相等的子数据集，每个子集约包含原始数据 63.2% 的独立样本
2. 在每个子数据集上独立训练一个基学习器
3. 对于回归任务，对所有预测取平均；对于分类任务，进行多数投票

**数值示例**：假设我们有一个包含 100 个样本的数据集，目标是预测房价。使用 Bagging 集成 20 棵决策树：

| 房子编号 | 真实价格（万元） | 单棵决策树预测 | Bagging 预测（20树平均） |
|---------|----------------|--------------|----------------------|
| 1 | 150 | 142、158、161、... | 152 |
| 2 | 280 | 265、291、278、... | 283 |
| 3 | 95 | 88、97、103、... | 94 |

单棵决策树的方差很大（会因训练数据细微变化而大幅波动），但 Bagging 通过平均将预测方差降低约 $T$ 倍（当树之间不相关时）。

### 随机森林：Bagging 的增强版

**随机森林**（Random Forest）在 Bagging 的基础上增加了**特征随机性**：在每个节点分裂时，仅从随机选择的 $m$ 个特征子集中寻找最佳切分点（通常 $m = \sqrt{p}$ 或 $p/3$，其中 $p$ 是总特征数）。这一小小的改动大大提升了树之间的多样性。

**关键超参数**：

| 参数 | 典型范围 | 对模型的影响 |
|------|---------|------------|
| 树的数量 `n_estimators` | 100-2000 | 越多越稳定，但收益递减 |
| 最大深度 `max_depth` | 10-50（或不限） | 不限深度时每棵树完全生长，偏差最低 |
| 特征抽样比例 `max_features` | $\sqrt{p}$（分类），$p/3$（回归） | 越小则树之间多样性越高 |
| 最小叶子样本数 `min_samples_leaf` | 1-5 | 控制树的复杂度 |

**实际效果对比**（以 UCI 数据集为例）：

| 数据集 | 单棵决策树 | 随机森林（100 棵树） |
|--------|----------|-------------------|
| Iris | 94.7% | 97.3% |
| Wine | 95.6% | 98.3% |
| Breast Cancer | 93.0% | 97.4% |
| Digits | 86.9% | 97.0% |

## Boosting：逐步降低偏差

### 从弱学习器到强学习器

Boosting 的核心思想是**序列式地训练基学习器**，每次迭代都聚焦于前序模型难以处理的样本。与 Bagging 的并行训练不同，Boosting 是顺序的——这一特性使得它既强大又容易过拟合。

### AdaBoost

**AdaBoost**（Adaptive Boosting）由 Freund & Schapire 于 1995 年提出，是第一个实用的 Boosting 算法。其工作流程如下：

1. 初始化每个训练样本的权重为 $w_i = 1/N$
2. 对于 $t = 1, 2, \dots, T$：
   - 使用当前样本权重训练弱学习器 $h_t$
   - 计算加权错误率 $\epsilon_t = \sum_{i} w_i \cdot I(y_i \neq h_t(x_i))$
   - 计算学习器权重 $\alpha_t = \frac{1}{2} \ln\left(\frac{1 - \epsilon_t}{\epsilon_t}\right)$
   - 更新样本权重：被误分类的样本权重增大，正确分类的减小：
     $$
     w_i \leftarrow w_i \cdot \exp(-\alpha_t \cdot y_i \cdot h_t(x_i))
     $$
   - 归一化权重使其总和为 1
3. 最终预测为所有基学习器的加权投票：
   $$
   H(x) = \mathrm{sign}\left(\sum_{t=1}^T \alpha_t \cdot h_t(x)\right)
   $$

**直观理解**：错误率低的分类器获得更高的投票权重，被误分类的样本在后续迭代中获得更多"关注"。

**数值示例**：在一个二维分类问题中，AdaBoost 使用深度为 1 的决策树桩（stump）作为基学习器：

| 迭代 | 错分类样本数 | 加权错误率 $\epsilon_t$ | 学习器权重 $\alpha_t$ |
|------|------------|----------------------|---------------------|
| 1 | 3/10 | 0.30 | 0.42 |
| 2 | 4/10 | 0.35（调整权重后） | 0.31 |
| 3 | 2/10 | 0.18 | 0.76 |
| 4 | 1/10 | 0.11 | 1.05 |

即使每个树桩只有略优于随机猜测（略高于 50%）的性能，组合后的强学习器可以达到很高的精度。

### Gradient Boosting

**Gradient Boosting Decision Tree**（GBDT）是更通用的框架，它将 Boosting 视为**函数空间中的梯度下降**。其关键洞察是：与其关注样本权重，不如让每棵新树去拟合**前序模型的负梯度**（即残差）。

对于回归问题，算法流程如下：

1. 初始化：$F_0(x) = \arg\min_\gamma \sum_{i=1}^N L(y_i, \gamma)$
2. 对于 $t = 1, 2, \dots, T$：
   - 计算伪残差：$r_{it} = -\left[\frac{\partial L(y_i, F(x_i))}{\partial F(x_i)}\right]_{F=F_{t-1}}$
   - 用决策树拟合 $r_{it}$，得到叶子区域 $R_{jt}$
   - 在每个叶子区域中计算最优值：$\gamma_{jt} = \arg\min_\gamma \sum_{x_i \in R_{jt}} L(y_i, F_{t-1}(x_i) + \gamma)$
   - 更新模型：$F_t(x) = F_{t-1}(x) + \nu \cdot \sum_j \gamma_{jt} \cdot I(x \in R_{jt})$
3. 其中 $\nu$ 是学习率（Shrinkage）

**MSE 损失函数示例**：当 $L(y, F) = \frac{1}{2}(y - F)^2$ 时，负梯度就是残差：
$$
r_{it} = y_i - F_{t-1}(x_i)
$$
此时 GBDT 每次迭代就是拟合当前残差。

### XGBoost：工程化的 GBDT

**XGBoost**（eXtreme Gradient Boosting）由陈天奇于 2014 年提出，是 GBDT 的工程化实现，通过多项创新成为 Kaggle 竞赛和工业界的标配：

**核心创新**：

1. **二阶泰勒展开**：目标函数使用一阶和二阶导数（即梯度和 Hessian 矩阵），收敛更快：
   $$
   \text{Obj}^{(t)} \approx \sum_{i=1}^N \left[g_i f_t(x_i) + \frac{1}{2} h_i f_t(x_i)^2\right] + \Omega(f_t)
   $$
   其中 $g_i = \partial_{F_{t-1}} L(y_i, F_{t-1}(x_i))$，$h_i = \partial^2_{F_{t-1}} L(y_i, F_{t-1}(x_i))$

2. **正则化目标函数**：在损失中显式加入树的复杂度惩罚：
   $$
   \Omega(f) = \gamma T + \frac{1}{2} \lambda \sum_{j=1}^T w_j^2
   $$
   其中 $T$ 是叶子数，$w_j$ 是叶子权重，$\gamma$ 和 $\lambda$ 是正则化参数

3. **列抽样**（Column Subsampling）：类似随机森林的特征抽样，增加多样性
4. **加权分位数 Sketch**：高效处理大规模数据的分位点查找
5. **缓存感知访问**：优化内存访问模式，利用 CPU 缓存行
6. **分块压缩与列块**：数据预排序后分块存储，支持并行计算

**性能对比**：

| 算法 | 训练时间（10万样本） | 预测 AUC | 内存使用 |
|------|-------------------|---------|---------|
| 标准 GBDT | 120s | 0.832 | 2.1 GB |
| XGBoost | 18s | 0.841 | 850 MB |
| XGBoost (hist) | 6s | 0.838 | 520 MB |

### LightGBM：聚焦效率

**LightGBM**（Light Gradient Boosting Machine）由微软于 2017 年推出，针对 XGBoost 在大规模数据下的效率痛点进行优化：

**关键创新**：

1. **GOSS（Gradient-based One-Side Sampling）**：保留梯度大的样本（训练不足），随机采样梯度小的样本（已充分训练），减少计算量
2. **EFB（Exclusive Feature Bundling）**：将互斥特征捆绑为单一特征，降低特征维度
3. **叶子节点优先生长（Leaf-wise）**：每次分裂增益最大的叶子，与 XGBoost 的按层生长（Level-wise）不同，深度更易控制但需注意过拟合

### CatBoost：处理类别特征

**CatBoost** 由 Yandex 于 2017 年发布，专门优化了类别特征的处理：

1. **有序编码（Ordered Encoding）**：使用基于排列的 Target Encoding，避免目标泄露
2. **对称决策树（Oblivious Trees）**：每层使用同一特征分裂，提升推理速度
3. **组合特征自动生成**：自动组合类别特征，捕获高阶交互

**四大 Boosting 算法对比**：

| 特性 | AdaBoost | XGBoost | LightGBM | CatBoost |
|------|---------|---------|----------|----------|
| 基学习器 | 通常为决策树桩 | 决策树 | 决策树（Leaf-wise） | 对称决策树 |
| 梯度阶数 | 一阶修正权重 | 二阶梯度 | 一阶+GOSS | 一阶+有序 |
| 类别特征 | 需编码 | 需编码 | 需编码 | **原生支持** |
| 训练速度 | 快（浅树） | 中等 | **极快** | 中等 |
| 小数据集 | 不易过拟合 | 需调参 | 易过拟合 | 效果较好 |
| 大数据集 | 不适用 | 好 | **最优** | 较好 |
| 默认参数效果 | 一般 | 好 | 需调整 | **优秀** |

## Stacking：层次化集成

**Stacking**（Stacked Generalization）由 Wolpert 于 1992 年提出，是一种**层次化集成**方法，通过元学习器（Meta-Learner）来学习如何最佳地组合基学习器的预测。

### 工作流程

1. **第一层（Base Layer）**：在训练集上训练多个不同的基学习器（如随机森林、XGBoost、神经网络等）
2. **生成元特征（Meta Features）**：使用 K 折交叉验证生成基学习器的预测值（即 Out-of-Fold 预测），避免数据泄露
3. **第二层（Meta Layer）**：用元特征训练元学习器（通常为简单的线性模型或浅层决策树）

| 样本 | 实际标签 | RF 预测 | XGBoost 预测 | NN 预测 | 元特征（3维） |
|------|---------|---------|-------------|---------|-------------|
| 1 | 1 | 0.85 | 0.92 | 0.78 | [0.85, 0.92, 0.78] |
| 2 | 0 | 0.12 | 0.08 | 0.21 | [0.12, 0.08, 0.21] |
| 3 | 0 | 0.35 | 0.42 | 0.38 | [0.35, 0.42, 0.38] |
| ... | ... | ... | ... | ... | ... |

元学习器从这些元特征中学习："当 RF 预测高且 XGBoost 也预测高时，应更加确信正类"或"当 NN 和 RF 出现分歧时，应更信任 XGBoost"等模式。

### Blending：Stacking 的简化版

**Blending** 与 Stacking 的区别在于：不使用 K 折交叉验证，而是直接将训练集划分为训练集和验证集。基学习器在训练集上训练，在验证集上生成元特征。由于操作更简单，Blending 在 Kaggle 比赛中也常见，但数据利用率较低。

## 集成学习的实际考量

### 何时选择哪种方法？

| 场景 | 推荐方法 | 理由 |
|------|---------|------|
| 树模型为主，追求极致性能 | XGBoost / LightGBM | GBDT 框架，精度最高 |
| 高维稀疏数据（如 CTR 预估） | LightGBM | 速度快，EFF 处理稀疏特征 |
| 数据包含大量类别特征 | CatBoost | 原生支持，无需预处理 |
| 需要概率校准 | Random Forest + Platt Scaling | Bagging 比 Boosting 更易校准 |
| 异构模型组合 | Stacking | 利用不同模型族的互补性 |
| 计算资源有限 | Random Forest（可并行） | Boosting 序列训练难以并行化 |
| 防止过拟合 | Bagging 类方法 | 天然不易过拟合，需控制 Boosting 轮数 |

### 超参数调优要点

对于 XGBoost/LightGBM 等 GBDT 模型，调参顺序推荐：

1. **先定学习率和树的数量**：学习率越小（0.01-0.1），需要的树越多（500-5000）
2. **树的复杂度**：`max_depth`（3-10）、`min_child_weight`、`subsample`
3. **正则化**：`lambda`（L2）、`alpha`（L1）、`gamma`（分裂最小增益）
4. **列采样**：`colsample_bytree`（0.6-0.8）

### 集成学习的陷阱

1. **集成 ≠ 堆叠更多模型**：当所有基学习器高度相关时，集成几乎没有收益
2. **Boosting 天然易过拟合**：随着迭代次数增加，训练误差持续下降但测试误差可能上升——需用早停（Early Stopping）
3. **Stacking 的元学习器过于复杂可能导致过拟合**：通常选择逻辑回归或 Ridge 回归
4. **计算成本**：集成需要训练 $T$ 个模型，资源消耗线性增长

## 集成学习的数学形式化

从函数空间的角度，集成学习可以形式化为：

$$
F(x) = \sum_{t=1}^T \alpha_t \cdot h_t(x)
$$

其中 $h_t$ 是基学习器，$\alpha_t$ 是权重系数。

**Bagging**：$\alpha_t = 1/T$，$h_t$ 独立并行训练

**Boosting**：$\alpha_t$ 由每个基学习器的加权误差率决定，$h_t$ 序列依赖训练

**Stacking**：$\alpha_t$ 由元学习器学习得到（甚至可以是输入 $x$ 的函数）

从统计学习理论的角度，通过适当的多样性约束和正则化，集成模型的 VC 维度增长速度远慢于其模型容量的增长速度，这使得集成能够在保持高表达力的同时，维持较好的泛化性能。

## 总结

集成学习是现代机器学习实践中最有效、最通用的性能提升手段之一。其核心理念——**组合多个弱学习器以获得强学习器**——已经在理论分析和大量实践中得到了充分验证：

- **方差降低**通过 Bagging 和随机森林实现
- **偏差降低**通过 Boosting 族算法实现
- **综合优化**通过 Stacking 和 Blending 实现

在实践中，建议从**随机森林**或**XGBoost**（含 LightGBM、CatBoost）起步作为基线，然后通过 Stacking 组合它们的预测结果。在额外计算资源允许的情况下，集成学习几乎总是能带来精度提升——不过需要警惕过拟合风险，尤其在 Boosting 类方法中应始终使用交叉验证进行监控。

## 参考

- Breiman, L. (1996). *Bagging Predictors*. Machine Learning.
- Breiman, L. (2001). *Random Forests*. Machine Learning.
- Friedman, J. H. (2001). *Greedy Function Approximation: A Gradient Boosting Machine*. Annals of Statistics.
- Chen, T. & Guestrin, C. (2016). *XGBoost: A Scalable Tree Boosting System*. KDD.
- Ke, G. et al. (2017). *LightGBM: A Highly Efficient Gradient Boosting Decision Tree*. NeurIPS.
- Prokhorenkova, L. et al. (2018). *CatBoost: Unbiased Boosting with Categorical Features*. NeurIPS.
- Wolpert, D. H. (1992). *Stacked Generalization*. Neural Networks.
- Zhou, Z.-H. (2012). *Ensemble Methods: Foundations and Algorithms*. CRC Press.

参见：[偏差-方差权衡](/zh/ai/ml/bias-variance-tradeoff) | [决策树与随机森林](/zh/ai/ml/neural-network-architecture) | [交叉验证](/zh/ai/ml/cross-validation)

