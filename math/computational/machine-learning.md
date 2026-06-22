---
title: "机器学习数学"
path: "math/computational/machine-learning"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:32.511Z"
---
# 机器学习数学

机器学习（Machine Learning）本质上是**用数学方法从数据中学习模式**。无论是经典的线性回归、支持向量机，还是现代的深度学习、概率图模型，其背后的数学原理都是理解、设计和改进算法的关键。本文系统梳理机器学习所涉及的数学基础，涵盖线性代数、概率论、信息论、优化理论、核方法、概率图模型和深度学习数学。

> 本文为数学知识库的一部分，与[微积分](/math/analysis/calculus)、[线性代数](/math/algebra/linear)、[概率论](/math/probability/probability-theory)等条目互为参考。

---

## 1. 线性代数基础

线性代数是机器学习的核心数学语言。数据集通常表示为矩阵，模型训练本质上是矩阵运算，降维、特征提取等操作都依赖线性代数工具。

### 1.1 向量与矩阵基础

**向量**是数据的原子表示单位。一个 $d$ 维向量 $x \in \mathbb{R}^d$ 表示一个样本的 $d$ 个特征。整个数据集则构成一个 $n \times d$ 的矩阵 $X \in \mathbb{R}^{n \times d}$，其中 $n$ 为样本数，$d$ 为特征数。

矩阵的基本运算：

- **矩阵乘法**：$C = AB$，其中 $C_{ij} = \sum_{k} A_{ik}B_{kj}$
- **转置**：$(A^T)_{ij} = A_{ji}$
- **逆矩阵**：若 $A$ 可逆，则 $AA^{-1} = I$
- **迹**：$\mathrm{tr}(A) = \sum_i A_{ii}$（对角线元素之和）
- **内积**：$\langle x, y \rangle = x^T y = \sum_i x_i y_i$

### 1.2 范数与距离

**向量范数**衡量向量的大小：

- **L1 范数**：$\|x\|_1 = \sum_i |x_i|$ — 产生稀疏解，用于 Lasso 回归
- **L2 范数**：$\|x\|_2 = \sqrt{\sum_i x_i^2}$ — 欧几里得距离，用于 Ridge 回归
- **无穷范数**：$\|x\|_\infty = \max_i |x_i|$

**矩阵范数**中，最常用的是 **Frobenius 范数**：

$$\|A\|_F = \sqrt{\sum_i \sum_j A_{ij}^2} = \sqrt{\mathrm{tr}(A^T A)}$$

### 1.3 特征值与特征向量

对于方阵 $A \in \mathbb{R}^{d \times d}$，若存在非零向量 $v$ 和标量 $\lambda$ 满足：

$$Av = \lambda v$$

则 $v$ 称为 $A$ 的特征向量，$\lambda$ 为对应的特征值。特征值分解将矩阵分解为：

$$A = Q \Lambda Q^{-1}$$

其中 $Q$ 的列是特征向量，$\Lambda$ 是对角矩阵（对角元为特征值）。

**应用**：PCA（主成分分析）的核心就是协方差矩阵的特征值分解——最大特征值对应的特征向量指向数据方差最大的方向。

### 1.4 奇异值分解（SVD）

SVD 是特征值分解的推广，适用于任何矩阵 $A \in \mathbb{R}^{m \times n}$：

$$A = U \Sigma V^T$$

其中 $U \in \mathbb{R}^{m \times m}$ 和 $V \in \mathbb{R}^{n \times n}$ 是正交矩阵，$\Sigma \in \mathbb{R}^{m \times n}$ 是对角矩阵（奇异值沿对角线排列）。

**SVD 的机器学习应用**：
- **矩阵补全**（推荐系统）：通过截断 SVD 填充缺失评分
- **降维**：保留最大的 $k$ 个奇异值近似原矩阵
- **图像压缩**：$A \approx U_k \Sigma_k V_k^T$

### 1.5 正定与半正定矩阵

对称矩阵 $A$ 若对所有非零向量 $x$ 满足 $x^T A x > 0$，称为**正定矩阵**（$A \succ 0$）；若满足 $x^T A x \geq 0$，称为**半正定矩阵**（$A \succeq 0$）。

**意义**：在机器学习中，核矩阵、协方差矩阵、Hessian 矩阵通常都是半正定的。凸优化中，Hessian 半正定是函数凸性的标志。

---

## 2. 概率论与统计

机器学习处理的是不确定性，概率论是描述和推理不确定性的数学框架。

### 2.1 基本概念

- **概率分布**：随机变量 $X$ 取值的概率规律
- **条件概率**：$P(Y|X) = \frac{P(X,Y)}{P(X)}$
- **贝叶斯定理**：$P(Y|X) = \frac{P(X|Y) P(Y)}{P(X)}$
- **期望**：$\mathbb{E}[X] = \sum_x x P(x)$（离散）或 $\int x p(x) dx$（连续）
- **方差**：$\mathrm{Var}(X) = \mathbb{E}[(X - \mathbb{E}[X])^2]$
- **协方差**：$\mathrm{Cov}(X, Y) = \mathbb{E}[(X - \mathbb{E}[X])(Y - \mathbb{E}[Y])]$

### 2.2 常用概率分布

机器学习中最常见的概率分布：

| 分布 | 用途 | 概率密度/质量函数 |
|------|------|-------------------|
| 正态分布 | 误差建模、初始化 | $p(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ |
| 伯努利分布 | 二分类 | $P(X=x) = p^x (1-p)^{1-x}$ |
| 多项分布 | 多分类 | $P(X = x) = \frac{n!}{x_1! \cdots x_k!} \prod p_i^{x_i}$ |
| 指数族分布 | 广义线性模型 | $p(x\|\theta) = h(x) \exp(\eta(\theta)^T T(x) - A(\theta))$ |

### 2.3 极大似然估计（MLE）

MLE 寻找使观测数据概率最大的参数：

$$\hat{\theta}_{\mathrm{MLE}} = \arg\max_\theta P(\mathcal{D} | \theta)$$

等价于最小化负对数似然（NLL）：

$$\hat{\theta}_{\mathrm{MLE}} = \arg\min_\theta -\sum_{i=1}^n \log p(y_i | x_i, \theta)$$

**例子**：线性回归中，若假设误差服从正态分布，MLE 等价于最小化均方误差（MSE）。

### 2.4 最大后验估计（MAP）

MAP 引入参数的先验分布，将贝叶斯定理应用到估计中：

$$\hat{\theta}_{\mathrm{MAP}} = \arg\max_\theta P(\theta | \mathcal{D}) = \arg\max_\theta [\log P(\mathcal{D} | \theta) + \log P(\theta)]$$

**与正则化的关系**：在 $P(\theta)$ 为正态分布时，MAP 等价于 L2 正则化（Ridge）；在 $P(\theta)$ 为拉普拉斯分布时，等价于 L1 正则化（Lasso）。

### 2.5 贝叶斯推断

贝叶斯推断不给出单一参数估计，而是计算参数的完整后验分布：

$$P(\theta | \mathcal{D}) = \frac{P(\mathcal{D} | \theta) P(\theta)}{P(\mathcal{D})}$$

其中 $P(\theta)$ 是先验分布，$P(\mathcal{D}|\theta)$ 是似然，$P(\mathcal{D})$ 是证据（边际似然）。

**预测**时，对所有可能的参数做积分（全贝叶斯）：

$$P(y^* | x^*, \mathcal{D}) = \int P(y^* | x^*, \theta) P(\theta | \mathcal{D}) d\theta$$

**挑战**：后验分布通常没有解析解，需要 MCMC 采样或变分推断近似。

---

## 3. 信息论基础

信息论为机器学习提供了度量不确定性和信息量的数学工具。

### 3.1 熵

熵度量随机变量的不确定性：

$$H(X) = -\sum_x P(x) \log P(x) = -\mathbb{E}[\log P(X)]$$

**性质**：
- 均匀分布的熵最大（最不确定）
- 确定分布的熵为零
- 对于二值变量，熵在 $p=0.5$ 时最大

### 3.2 联合熵与条件熵

**联合熵**：$H(X, Y) = -\sum_{x,y} P(x,y) \log P(x,y)$

**条件熵**：给定 $X$ 后 $Y$ 的不确定性：

$$H(Y|X) = -\sum_{x,y} P(x,y) \log P(y|x)$$

**链式法则**：$H(X, Y) = H(X) + H(Y|X)$

### 3.3 KL 散度

KL 散度（Kullback-Leibler Divergence）度量两个概率分布之间的差异：

$$D_{\mathrm{KL}}(P \| Q) = \sum_x P(x) \log \frac{P(x)}{Q(x)} = \mathbb{E}_{x \sim P} \left[\log \frac{P(x)}{Q(x)}\right]$$

**性质**：
- $D_{\mathrm{KL}}(P\|Q) \geq 0$，等号成立当且仅当 $P = Q$
- 非对称：$D_{\mathrm{KL}}(P\|Q) \neq D_{\mathrm{KL}}(Q\|P)$
- 在变分推断中，我们最小化 $D_{\mathrm{KL}}(Q\|P)$（反向 KL）或 $D_{\mathrm{KL}}(P\|Q)$（前向 KL）

### 3.4 交叉熵

交叉熵是机器学习中最常用的损失函数之一：

$$H(P, Q) = -\sum_x P(x) \log Q(x) = H(P) + D_{\mathrm{KL}}(P \| Q)$$

**分类中的使用**：对于 $K$ 类分类问题，交叉熵损失为：

$$\mathcal{L} = -\sum_{i=1}^n \sum_{k=1}^K y_{ik} \log \hat{y}_{ik}$$

其中 $y_{ik}$ 是 one-hot 真实标签，$\hat{y}_{ik}$ 是模型预测的 Softmax 概率。

### 3.5 互信息

互信息度量两个变量的依赖程度：

$$I(X; Y) = D_{\mathrm{KL}}(P(X,Y) \| P(X)P(Y)) = H(X) - H(X|Y)$$

**意义**：互信息为零表示 $X$ 和 $Y$ 独立。互信息在**特征选择**中被广泛使用——我们选择与目标变量互信息最大的特征。

---

## 4. 优化理论

机器学习模型的训练归结为最小化（或最大化）一个目标函数。

### 4.1 凸优化基础

一个函数 $f(x)$ 是凸函数，若满足：

$$f(tx_1 + (1-t)x_2) \leq t f(x_1) + (1-t) f(x_2), \quad \forall t \in [0, 1]$$

**一阶条件**（可微凸函数）：$f(y) \geq f(x) + \nabla f(x)^T (y - x)$

**二阶条件**（二次可微凸函数）：$\nabla^2 f(x) \succeq 0$（Hessian 半正定）

**凸优化的优势**：局部最优即全局最优。

### 4.2 梯度下降法

梯度下降是最基础的优化算法。参数更新规则为：

$$\theta_{t+1} = \theta_t - \eta \nabla \mathcal{L}(\theta_t)$$

其中 $\eta$ 是学习率，$\nabla \mathcal{L}(\theta_t)$ 是损失函数的梯度。

**梯度下降的三种变体**：

1. **Batch Gradient Descent** — 使用全部数据计算梯度，收敛稳定但计算量大
2. **Stochastic Gradient Descent（SGD）** — 每次使用一个样本，引入随机性帮助跳出局部最优
3. **Mini-batch SGD** — 每次使用一个小批量（通常 32-512 个样本），折中稳定性和效率

### 4.3 动量与自适应方法

**Momentum**：加速梯度下降在相关方向的收敛，抑制震荡：

$$v_{t+1} = \gamma v_t + \eta \nabla \mathcal{L}(\theta_t)$$
$$\theta_{t+1} = \theta_t - v_{t+1}$$

**AdaGrad**：自适应学习率，对频繁出现的特征给予较小更新，对稀疏特征给予较大更新：

$$\theta_{t+1, i} = \theta_{t, i} - \frac{\eta}{\sqrt{G_{t, ii} + \epsilon}} \nabla \mathcal{L}(\theta_{t, i})$$

其中 $G_t$ 是历史梯度平方的累积和。

**Adam**（Adaptive Moment Estimation）：结合 Momentum 和 RMSProp，是目前最常用的优化器：

$$m_t = \beta_1 m_{t-1} + (1-\beta_1) g_t$$
$$v_t = \beta_2 v_{t-1} + (1-\beta_2) g_t^2$$
$$\hat{m}_t = \frac{m_t}{1-\beta_1^t}, \quad \hat{v}_t = \frac{v_t}{1-\beta_2^t}$$
$$\theta_{t+1} = \theta_t - \frac{\eta}{\sqrt{\hat{v}_t} + \epsilon} \hat{m}_t$$

典型超参数：$\beta_1 = 0.9$，$\beta_2 = 0.999$，$\epsilon = 10^{-8}$

### 4.4 二阶优化方法

**牛顿法**利用 Hessian 矩阵提供曲率信息：

$$\theta_{t+1} = \theta_t - \eta H^{-1} \nabla \mathcal{L}(\theta_t)$$

其中 $H$ 是 Hessian 矩阵。牛顿法收敛更快（二次收敛），但计算 $H^{-1}$ 的代价是 $O(d^3)$，对于深度网络不实用。

**拟牛顿法**（BFGS、L-BFGS）近似 Hessian 矩阵，兼顾效率和收敛性。

### 4.5 约束优化与拉格朗日对偶

对于约束优化问题：

$$\min_x f(x) \quad \text{s.t.} \quad g_i(x) \leq 0, \; h_j(x) = 0$$

拉格朗日函数为：

$$\mathcal{L}(x, \alpha, \beta) = f(x) + \sum_i \alpha_i g_i(x) + \sum_j \beta_j h_j(x)$$

**KKT 条件**给出最优解的必要条件。这在 SVM 的推导中至关重要——通过拉格朗日对偶将原问题转化为对偶问题，从而引入核函数。

---

## 5. 核方法

核方法（Kernel Methods）是机器学习中的一个经典框架，通过"核技巧"将线性模型扩展到非线性空间。

### 5.1 核技巧

核心思想：将数据 $x$ 隐式映射到高维特征空间 $\phi(x)$，使得原本线性不可分的数据在高维空间中变得线性可分。**核函数**定义为映射后的内积：

$$K(x, x') = \langle \phi(x), \phi(x') \rangle$$

**关键优势**：不需要显式计算 $\phi(x)$（可能无限维），直接通过核函数计算内积。

### 5.2 常用核函数

| 核函数 | 形式 | 特点 |
|--------|------|------|
| 线性核 | $K(x, x') = x^T x'$ | 等价于原始线性模型 |
| 多项式核 | $K(x, x') = (\gamma x^T x' + r)^d$ | 有限维多项式特征空间 |
| RBF 核（高斯核） | $K(x, x') = \exp(-\gamma \|x - x'\|^2)$ | 无限维特征空间，最常用 |
| Sigmoid 核 | $K(x, x') = \tanh(\gamma x^T x' + r)$ | 类似两层神经网络 |
| 拉普拉斯核 | $K(x, x') = \exp(-\gamma \|x - x'\|_1)$ | 对噪声更鲁棒 |

**RBF 核**的 $\gamma$ 参数控制高斯函数的宽度：$\gamma$ 越大，每个样本的影响范围越窄，模型越复杂（易过拟合）；$\gamma$ 越小，影响范围越宽，模型越平滑（易欠拟合）。

### 5.3 核方法的应用

**支持向量机（SVM）**是核方法最经典的应用。SVM 的对偶形式完全依赖于核函数：

$$\max_\alpha \sum_{i=1}^n \alpha_i - \frac{1}{2} \sum_{i=1}^n \sum_{j=1}^n \alpha_i \alpha_j y_i y_j K(x_i, x_j)$$

决策函数也通过核函数表达：

$$f(x) = \text{sign}\left(\sum_{i=1}^n \alpha_i y_i K(x_i, x) + b\right)$$

**其他核方法应用**：
- **核岭回归**（KRR）：岭回归的核化版本
- **核 PCA**：主成分分析的核化版本，可提取非线性主成分
- **高斯过程**：一种完全贝叶斯的核方法，同时给出预测和不确定性估计

### 5.4 Mercer 定理

Mercer 定理告诉我们什么样的函数可以作为有效的核函数：对称函数 $K(x, x')$ 是有效核函数当且仅当对于任意有限点集，核矩阵 $K_{ij} = K(x_i, x_j)$ 是半正定的。

这个性质保证了核方法最终优化问题仍然是凸的。

---

## 6. 概率图模型

概率图模型（Probabilistic Graphical Models, PGMs）将图论与概率论结合，用图结构表示随机变量之间的条件依赖关系。PGM 的核心优势在于：

1. **结构化表示**：直观描述复杂变量关系
2. **条件独立性**：图结构编码了变量间的条件独立假设
3. **高效推理**：利用图结构分解概率计算

### 6.1 贝叶斯网络

贝叶斯网络（Bayesian Network）是有向无环图（DAG），节点表示随机变量，边表示因果依赖关系。

**联合概率分解**：

$$P(X_1, \ldots, X_n) = \prod_{i=1}^n P(X_i | \text{Pa}(X_i))$$

其中 $\text{Pa}(X_i)$ 是 $X_i$ 的父节点集合。

**示例**：朴素贝叶斯分类器是最简单的贝叶斯网络。假设特征在给定类别下条件独立：

$$P(Y | X_1, \ldots, X_d) \propto P(Y) \prod_{i=1}^d P(X_i | Y)$$

尽管"特征独立"假设在现实中很少成立，朴素贝叶斯在许多问题上（如文本分类、垃圾邮件检测）仍然表现良好。

### 6.2 马尔可夫随机场

马尔可夫随机场（Markov Random Field, MRF）是无向图模型。节点间的边表示**相互作用**而非因果。

**联合概率**由团（Clique）上的势函数定义：

$$P(X) = \frac{1}{Z} \prod_{c \in \mathcal{C}} \psi_c(X_c)$$

其中 $\psi_c$ 是团势函数（非负），$Z = \sum_X \prod_c \psi_c(X_c)$ 是归一化常数（配分函数）。

**条件随机场**（CRF）是 MRF 在条件概率建模上的推广：

$$P(Y | X) = \frac{1}{Z(X)} \prod_{c \in \mathcal{C}} \psi_c(Y_c, X)$$

CRF 在序列标注（命名实体识别、词性标注）和图像分割中被广泛使用。

### 6.3 隐马尔可夫模型

HMM 是一种特殊的动态贝叶斯网络，用于序列数据的建模。包含两组随机变量：

- **隐状态** $z_1, \ldots, z_T$：马尔可夫链，无记忆性
- **观测** $x_1, \ldots, x_T$：由当前隐状态生成

**三组参数**：
- 初始状态概率 $\pi_i = P(z_1 = i)$
- 转移概率 $A_{ij} = P(z_t = j | z_{t-1} = i)$
- 发射概率 $P(x_t | z_t)$

**三个基本问题**：
1. **评估**：给定参数，计算观测序列概率 $P(X|\theta)$ — Forward 算法
2. **解码**：给定观测，找到最可能的隐状态序列 — Viterbi 算法
3. **学习**：从观测序列估计参数 — Baum-Welch 算法（EM 算法的特例）

### 6.4 变分推断

变分推断（Variational Inference, VI）是贝叶斯后验近似的主流方法。核心思想：用一个简单的分布 $q(\theta)$ 近似真后验 $p(\theta|\mathcal{D})$，通过最小化 KL 散度：

$$q^* = \arg\min_q D_{\mathrm{KL}}(q(\theta) \| p(\theta|\mathcal{D}))$$

等价于最大化**证据下界**（ELBO）：

$$\mathrm{ELBO}(q) = \mathbb{E}_{q}[\log p(\mathcal{D}, \theta)] - \mathbb{E}_{q}[\log q(\theta)] \leq \log p(\mathcal{D})$$

**VAE**（变分自编码器）将变分推断与神经网络结合，是现代生成模型的基石之一。

### 6.5 MCMC 采样

马尔可夫链蒙特卡洛（MCMC）方法通过构建一条马尔可夫链来从目标分布中采样，链的平稳分布就是目标分布。

**Metropolis-Hastings** 算法：
1. 从提议分布 $q(\theta'|\theta_t)$ 采样候选 $\theta'$
2. 以概率 $\alpha = \min\left(1, \frac{p(\theta'|\mathcal{D}) q(\theta_t|\theta')}{p(\theta_t|\mathcal{D}) q(\theta'|\theta_t)}\right)$ 接受 $\theta'$

**Gibbs 采样**是 MH 的特例，每次只更新一个维度，条件分布已知时效率很高。

MCMC 是贝叶斯推断的黄金标准，但计算成本高，在大规模数据中通常不如变分推断实用。

---

## 7. 深度学习数学

深度学习将多层非线性变换组合成强大的函数逼近器。其数学基础包括前向传播、反向传播、各种激活函数和正则化技术。

### 7.1 前向传播

一个 $L$ 层全连接网络的前向传播：

$$z^{(1)} = W^{(1)} x + b^{(1)}$$
$$a^{(1)} = \sigma(z^{(1)})$$
$$z^{(2)} = W^{(2)} a^{(1)} + b^{(2)}$$
$$a^{(2)} = \sigma(z^{(2)})$$
$$\vdots$$
$$\hat{y} = a^{(L)} = \sigma(z^{(L)})$$

其中 $W^{(l)}$ 是权重矩阵，$b^{(l)}$ 是偏置向量，$\sigma(\cdot)$ 是激活函数。

### 7.2 反向传播

反向传播从输出层开始，逐层计算梯度，应用链式法则：

对于输出层：$\delta^{(L)} = \nabla_a \mathcal{L} \odot \sigma'(z^{(L)})$

对于隐藏层：$\delta^{(l)} = ((W^{(l+1)})^T \delta^{(l+1)}) \odot \sigma'(z^{(l)})$

梯度：$\frac{\partial \mathcal{L}}{\partial W^{(l)}} = \delta^{(l)} (a^{(l-1)})^T$，$\frac{\partial \mathcal{L}}{\partial b^{(l)}} = \delta^{(l)}$

其中 $\odot$ 表示逐元素乘法。

### 7.3 激活函数

| 激活函数 | 定义 | 特点 |
|----------|------|------|
| Sigmoid | $\sigma(x) = \frac{1}{1 + e^{-x}}$ | 输出范围 (0,1)，但梯度饱和（梯度消失） |
| Tanh | $\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$ | 输出范围 (-1,1)，零中心化，缓解梯度消失有限 |
| ReLU | $\text{ReLU}(x) = \max(0, x)$ | 计算简单，缓解梯度消失，但"神经元死亡"问题 |
| Leaky ReLU | $\text{LReLU}(x) = \max(\alpha x, x)$ | 解决 ReLU 死亡问题，$\alpha$ 通常取 0.01 |
| GELU | $\text{GELU}(x) = x \Phi(x)$ | Transformer 中广泛使用，更平滑的 ReLU 变体 |
| Swish | $\text{Swish}(x) = x \cdot \sigma(x)$ | Google 提出的自门控激活函数 |

**梯度消失**：Sigmoid 和 Tanh 在饱和区域梯度接近零，导致深层网络的前面层几乎不更新。

**ReLU 的优势**：在 $x > 0$ 区域梯度恒为 1，缓解了梯度消失。

### 7.4 损失函数

| 任务 | 损失函数 | 形式 |
|------|----------|------|
| 回归 | 均方误差 MSE | $\frac{1}{n} \sum (y_i - \hat{y}_i)^2$ |
| 回归（鲁棒） | Huber 损失 | 在误差小时为 MSE，误差大时为 MAE |
| 二分类 | 二分类交叉熵 | $-\frac{1}{n} \sum [y_i \log \hat{y}_i + (1-y_i) \log(1-\hat{y}_i)]$ |
| 多分类 | 交叉熵（Softmax） | $-\frac{1}{n} \sum_i \sum_k y_{ik} \log \hat{y}_{ik}$ |
| 学习排序 | Triplet 损失 | $\max(\|f(a) - f(p)\|^2 - \|f(a) - f(n)\|^2 + \alpha, 0)$ |

### 7.5 正则化

正则化防止模型过拟合，本质上是引入对参数复杂度的惩罚。

**L1/L2 正则化**：

$$\mathcal{L}_{\text{reg}} = \mathcal{L}(\theta) + \lambda \|\theta\|_p$$

- L2（权重衰减）：$\lambda \sum \theta_i^2$ — 使权重趋近于 0
- L1：$\lambda \sum |\theta_i|$ — 使权重变为稀疏（部分为 0）

**Dropout**：在训练时随机"丢弃"一部分神经元（以概率 $p$ 将其输出置为零）。等效于在子网络集合上做集成学习。

**Batch Normalization**：对每层的输入做标准化：

$$\hat{x}^{(k)} = \frac{x^{(k)} - \mathbb{E}[x^{(k)}]}{\sqrt{\mathrm{Var}[x^{(k)}] + \epsilon}}$$
$$y^{(k)} = \gamma^{(k)} \hat{x}^{(k)} + \beta^{(k)}$$

其中 $\gamma$ 和 $\beta$ 是可学习的缩放和偏移参数。

**Layer Normalization**：与 Batch Normalization 不同，LN 对每个样本的所有特征做标准化，在 Transformer 和 RNN 中表现更好。

### 7.6 注意力机制与 Transformer

注意力机制的核心是计算查询 $Q$ 与键 $K$ 的相似度，再用 softmax 加权求和值 $V$：

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right) V$$

缩放因子 $\sqrt{d_k}$ 防止点积过大导致 softmax 梯度饱和。

**多头注意力**将 $Q, K, V$ 投影到 $h$ 个子空间，分别计算注意力再拼接：

$$\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \ldots, \text{head}_h) W^O$$
$$\text{head}_i = \text{Attention}(QW_i^Q, KW_i^K, VW_i^V)$$

**Transformer 架构**由多头注意力和前馈网络交替堆叠，配合残差连接和层归一化。其成功可归因于：

1. **并行计算**：自注意力可并行计算所有位置的表示
2. **长距离依赖**：任意两个位置之间的路径长度为 1（对比 RNN 的 $O(L)$）
3. **可扩展性**：堆叠更多层和参数可稳定提升性能（Scaling Law）

---

## 8. 矩阵微积分

深度学习训练大量涉及对矩阵和向量的求导，理解矩阵微积分非常实用。

### 8.1 标量对向量的梯度

对于 $f: \mathbb{R}^d \to \mathbb{R}$，梯度定义为偏导数的向量：

$$\nabla f(x) = \left[\frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \ldots, \frac{\partial f}{\partial x_d}\right]^T$$

**常用梯度**：

- $\frac{\partial}{\partial x} (a^T x) = a$
- $\frac{\partial}{\partial x} (x^T A x) = (A + A^T)x$
- 当 $A$ 对称时：$\frac{\partial}{\partial x} (x^T A x) = 2Ax$

### 8.2 标量对矩阵的梯度

对于 $f: \mathbb{R}^{m \times n} \to \mathbb{R}$：

- $\frac{\partial}{\partial W} (a^T W b) = a b^T$
- $\frac{\partial}{\partial W} \|W\|_F^2 = 2W$
- $\frac{\partial}{\partial W} \frac{1}{2} \|XW - Y\|_F^2 = X^T(XW - Y)$（线性回归的标准梯度）

### 8.3 链式法则的向量化

在神经网络中，链式法则用于反向传播。设 $z = Wx + b$，$a = \sigma(z)$，损失 $\mathcal{L} = \ell(a, y)$，则：

$$\frac{\partial \mathcal{L}}{\partial z} = \frac{\partial \mathcal{L}}{\partial a} \odot \sigma'(z)$$
$$\frac{\partial \mathcal{L}}{\partial W} = \frac{\partial \mathcal{L}}{\partial z} x^T$$
$$\frac{\partial \mathcal{L}}{\partial b} = \frac{\partial \mathcal{L}}{\partial z}$$
$$\frac{\partial \mathcal{L}}{\partial x} = W^T \frac{\partial \mathcal{L}}{\partial z}$$

---

## 9. 实践要点

### 9.1 数值稳定性

- 使用 **Log-Sum-Exp 技巧**避免数值溢出：$\log(\sum e^{x_i}) = c + \log(\sum e^{x_i - c})$，其中 $c = \max x_i$
- Softmax 实现时先减去最大值再计算指数
- 梯度裁剪（Gradient Clipping）防止梯度爆炸（RNN 训练中的常见问题）

### 9.2 初始化策略

| 方法 | 适用激活 | 初始化分布 |
|------|----------|------------|
| Xavier/Glorot | Tanh, Sigmoid | $\mathcal{U}(-\sqrt{6/(n_{in}+n_{out})}, \sqrt{6/(n_{in}+n_{out})})$ |
| He | ReLU, Leaky ReLU | $\mathcal{N}(0, \sqrt{2/n_{in}})$ |
| Orthogonal | RNN | 正交矩阵 |
| Zero | Biases | 0 |

良好的初始化保持前向和反向传播中信号方差的稳定，避免梯度消失或爆炸。

### 9.3 学习率调度

- **Step Decay**：每 $k$ 个 epoch 乘以 $\gamma$
- **Cosine Annealing**：$\eta_t = \eta_{\min} + \frac{1}{2}(\eta_{\max} - \eta_{\min})(1 + \cos(\frac{t}{T}\pi))$
- **Warmup**：线性增加学习率，稳定训练初期
- **Reduce on Plateau**：验证损失停滞时降低学习率

### 9.4 维数灾难（Curse of Dimensionality）

随着特征维度增加，数据在高维空间中变得稀疏。这意味着：
- 需要指数级增长的样本才能准确估计密度/距离
- 基于距离的方法（kNN、核密度估计）在高维空间中失效
- 所有样本到原点的距离趋于相等（"高维球的体积集中在球壳"）

**缓解方法**：降维（PCA、t-SNE、UMAP）、特征选择、流形假设（高维数据实际位于低维流形上）。

---

## 10. 总结与拓展阅读

机器学习的数学体系是层层递进的：

- **线性代数**提供表示工具（向量、矩阵、变换）
- **概率论与统计**提供不确定性推理框架
- **信息论**提供度量与比较分布的工具
- **优化理论**提供训练算法
- **核方法与概率图模型**提供结构化建模框架
- **深度学习数学**提供大规模函数逼近的理论基础

### 推荐阅读

- **《The Elements of Statistical Learning》**（Hastie et al.）— 统计学习的经典教材
- **《Pattern Recognition and Machine Learning》**（Bishop）— PGM 和贝叶斯方法的权威参考
- **《Deep Learning》**（Goodfellow et al.）— 深度学习"花书"，数学深度适中
- **《Convex Optimization》**（Boyd & Vandenberghe）— 凸优化标准教材
- **《Probabilistic Graphical Models》**（Koller & Friedman）— PGM 百科全书

### 数学知识库相关页面

- [微积分](/math/analysis/calculus) — 梯度、导数、泰勒展开
- [线性代数](/math/algebra/linear) — 矩阵运算、特征分解
- [概率论](/math/probability/probability-theory) — 分布、贝叶斯推断
- [最优化](/math/applied/optimization) — 凸优化、梯度方法
- [统计学](/math/probability/statistics) — 估计、假设检验
- [信息论](/math/probability/information-theory) — 熵、互信息、编码

