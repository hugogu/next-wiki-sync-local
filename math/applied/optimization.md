---
title: "最优化"
path: "math/applied/optimization"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:31.713Z"
---
# 最优化

**最优化**（Optimization）是数学中的一个核心分支，研究如何在给定的约束条件下，从所有可行方案中找到使某个目标函数取极值（极大值或极小值）的最优解。最优化理论与算法广泛存在于工程设计、经济决策、机器学习、运筹管理、信号处理等几乎所有科学技术领域中。

## 最优化问题的基本形式

一个标准的最优化问题可以表述为：

$$
\begin{aligned}
\min_{x \in \mathcal{D}} \quad & f(x) \\
\text{s.t.} \quad & g_i(x) \le 0, \quad i = 1, \dots, m \\
& h_j(x) = 0, \quad j = 1, \dots, p
\end{aligned}
$$

其中 $x$ 是决策变量（向量），$f(x)$ 是目标函数，$g_i(x) \le 0$ 是不等式约束，$h_j(x) = 0$ 是等式约束，$\mathcal{D}$ 是定义域。若 $\mathcal{D} = \mathbb{R}^n$ 且没有任何约束，则称为**无约束优化**。

根据目标函数和约束的性质，最优化可以划分为多个重要子领域。

---

## 线性规划

**线性规划**（Linear Programming, LP）是目标函数和约束条件均为仿射函数（线性函数 + 常数项）的最优化问题。它是运筹学中最成熟、应用最广泛的分支之一。

### 标准形式

$$
\min_{x} \quad c^T x \quad \text{s.t.} \quad Ax = b, \; x \ge 0
$$

其中 $c \in \mathbb{R}^n$ 是成本向量，$A \in \mathbb{R}^{m \times n}$ 是约束矩阵，$b \in \mathbb{R}^m$ 是右端向量。

### 对偶理论

每个线性规划问题都有一个对应的**对偶问题**。原始问题和对偶问题之间有密切的联系：

- 若原始问题是极小化问题，则对偶问题是极大化问题
- 弱对偶定理：对偶问题的目标值 ≤ 原始问题的目标值
- 强对偶定理：若原始问题有最优解，则对偶问题也有最优解，且目标值相等
- 互补松弛条件：原始变量和对偶变量不能同时为正，除非对应的约束是紧的

对偶理论在线性规划的敏感性分析、分解算法中发挥着重要作用。

### 求解算法

| 算法 | 复杂度 | 适用场景 |
|------|--------|----------|
| **单纯形法**（Simplex） | 指数级最坏情况，多项式平均 | 中小规模，稀疏矩阵 |
| **内点法**（Interior Point） | $O(n^3 \log(1/\varepsilon))$ | 大规模问题 |
| **椭球法**（Ellipsoid） | $O(n^4 L)$ | 理论重要，实际少用 |
| **网络单纯形法** | 多项式 | 网络流问题 |

### 实际应用

- 生产计划与资源调度
- 运输与物流路径优化
- 资产组合配置（Markowitz 模型）
- 企业供应链管理
- 广告投放预算分配

### Hugo 的实践笔记

> 在实际工程中使用 LP，大部分情况并不需要自己实现求解器。推荐使用成熟的求解器库：
> - **商用求解器**：Gurobi、CPLEX（学术免费，性能极强）
> - **开源求解器**：HiGHS、GLPK、SCIP
> - **Python 接口**：`scipy.optimize.linprog`（内点法 + 单纯形法可选）、`PuLP`（建模语言式）
>
> 一个常见坑点：原始-对偶严格可行内点法的收敛性很大程度取决于问题的数值条件。当约束矩阵 $A$ 近似奇异时，Cholesky 分解中的主元可能接近零，导致求解失败。此时需要做**预处理**——消去冗余约束、对列做尺度归一化。

---

## 凸优化

**凸优化**（Convex Optimization）是目标函数为凸函数、可行集为凸集的最优化问题。凸优化的核心魅力在于：**任何局部最优解都是全局最优解**。

### 凸集与凸函数

**凸集**：对于集合 $C$ 中任意两点 $x, y$ 和 $\theta \in [0, 1]$，有 $\theta x + (1 - \theta) y \in C$。

**凸函数**：对于凸集定义域内的任意 $x, y$ 和 $\theta \in [0, 1]$，有：
$$
f(\theta x + (1 - \theta) y) \le \theta f(x) + (1 - \theta) f(y)
$$

凸函数的一阶条件是：$f(y) \ge f(x) + \nabla f(x)^T (y - x)$，即切线永远是函数的下界。

### 凸优化问题的分类

```
凸优化问题
├── 线性规划（LP）
├── 二次规划（QP）—— 凸二次目标 + 线性约束
├── 二次约束二次规划（QCQP）
├── 半定规划（SDP）
├── 锥规划
│   ├── 二阶锥规划（SOCP）
│   └── 半定锥规划（SDP）
└── 几何规划（GP）—— 可变换为凸形式
```

### KKT 条件

Karush–Kuhn–Tucker（KKT）条件是最优性条件的推广。对于凸优化问题，KKT 条件是充分必要条件：

1. **稳定性**：$\nabla f(x^*) + \sum_i \lambda_i \nabla g_i(x^*) + \sum_j \nu_j \nabla h_j(x^*) = 0$
2. **原始可行**：$g_i(x^*) \le 0, \; h_j(x^*) = 0$
3. **对偶可行**：$\lambda_i \ge 0$
4. **互补松弛**：$\lambda_i g_i(x^*) = 0, \; \forall i$

### 凸优化的应用

- 支持向量机（SVM）的训练（二次规划）
- LASSO 回归和岭回归
- 最优控制中的线性二次型调节器（LQR）
- 信号处理中的压缩感知（$\ell_1$ 范数优化）
- 组合优化中的半定松弛

### 常用工具

- **CVX** / **CVXPY**：高层次凸优化建模语言，自动转换为标准锥规划
- **ECOS** / **SCS**：高效的锥求解器
- **MOSEK**：商用求解器，对 SDP 和 SOCP 支持极好

> Hugo 的经验：CVXPY 写问题非常方便，但要注意其默认求解器（ECOS）对某些病态问题收敛慢。遇到求解失败时，切换为 SCS 求解器（一阶方法，对大规模问题更稳定）或 MOSEK 往往能解决问题。此外，**将问题转化为等价的锥形式**（如将 $\ell_1$ 范数约束转化为 SOCP）能显著提高求解效率。

---

## 非线性规划

**非线性规划**（Nonlinear Programming, NLP）指目标函数或约束条件中存在非线性函数（且不一定是凸的）的最优化问题。其复杂度远高于凸优化。

### 关键特性

| 特性 | 说明 |
|------|------|
| **多极值** | 存在多个局部最优解 |
| **鞍点** | 梯度为零但既非极大也非极小 |
| **不可微** | 目标函数可能非光滑 |
| **病态条件** | Hessian 矩阵特征值差异大 |

### 求解方法

#### 无约束优化

1. **梯度下降法**（Gradient Descent）
   - $x_{k+1} = x_k - \alpha_k \nabla f(x_k)$
   - 一阶方法，对病态条件收敛慢
   - 动量加速（Momentum）和 Nesterov 加速可改善

2. **牛顿法**（Newton's Method）
   - $x_{k+1} = x_k - [\nabla^2 f(x_k)]^{-1} \nabla f(x_k)$
   - 二阶方法，二次收敛速度
   - Hessian 矩阵必须正定，否则需修正（如 LM 方法）

3. **拟牛顿法**（Quasi-Newton）
   - BFGS、L-BFGS 算法
   - 用梯度差分近似 Hessian 矩阵的逆
   - L-BFGS 在大规模优化中极为常用

4. **共轭梯度法**（Conjugate Gradient）
   - 存储量低，适合大规模问题

#### 约束优化

1. **序列二次规划**（SQP）
   - 在每一步迭代中求解一个 QP 子问题
   - 业界最成功的 NLP 算法之一

2. **罚函数法**（Penalty Method）
   - 将约束作为惩罚项加入目标函数
   - 外罚法、内点罚函数法（Barrier Method）

3. **增广拉格朗日法**（Augmented Lagrangian）
   - 结合拉格朗日乘子法和罚函数法
   - LANCELOT 等软件的实现基础

### 工具与库

- **SciPy**：`scipy.optimize.minimize` 集成了多种算法（Nelder-Mead、BFGS、L-BFGS-B、SLSQP、trust-constr）
- **NLopt**：轻量级 NLP 库，支持多种局部和全局算法
- **IPOPT**：基于内点法的大规模 NLP 求解器
- **SNOPT**：基于 SQP 的稀疏 NLP 求解器

> Hugo 踩坑记录：
> - 使用 `scipy.optimize.minimize` 时，**不要贪心选择 method='trust-constr' 做所有问题**。它对大规模约束问题非常慢，并且容易在约束边界处震荡。对于约束较少的问题，SLSQP 是更稳定的选择。
> - **梯度的数值精度**：当手动提供梯度但 Hessian 未提供时，数值 Hessian 近似可能引入误差。建议总是做一次有限差分梯度校验（`scipy.optimize.check_grad`）。
> - 某些非线性约束会导致可行域为空，但求解器可能不会显式告诉你，而是返回一个不可行点。务必检查 `result.success` 和约束违反量。

---

## 变分法与最优控制

**变分法**（Calculus of Variations）是最优化的函数空间推广：决策变量是函数而非有限维向量。它研究如何找到使泛函 $J[y] = \int_a^b L(x, y, y') dx$ 取极值的函数 $y(x)$。

### Euler–Lagrange 方程

泛函极值的必要条件由 Euler–Lagrange 方程给出：

$$
\frac{\partial L}{\partial y} - \frac{d}{dx}\left( \frac{\partial L}{\partial y'} \right) = 0
$$

这个方程是变分法的核心，也是物理中最小作用量原理的数学基础。

### 最优控制

最优控制是最优化的一个重要分支，决策的是随时间变化的控制信号 $u(t)$，使得系统状态 $x(t)$ 按动力学演化并最小化某个性能指标。

**Pontryagin 最大值原理**给出了最优控制的必要条件：

$$
u^*(t) = \arg\min_{u} \mathcal{H}(x, u, \lambda, t)
$$

其中 $\mathcal{H}$ 是哈密顿函数，$\lambda$ 是协态变量。

**动态规划**（Dynamic Programming）和 **Bellman 方程** 是另一条路径。在连续时间下的 Hamilton-Jacobi-Bellman（HJB）方程为：

$$
-\frac{\partial V}{\partial t} = \min_u \left[ L(x, u) + \nabla V \cdot f(x, u) \right]
$$

HJB 方程是充分条件，但通常难以解析求解（高维 PDE）。

### 实际应用

- 机器人轨迹规划（时间最优控制）
- 火箭发射与轨道转移
- 自动驾驶汽车路径跟踪
- 经济中的最优增长模型
- 最优实验设计

### 数值方法

- **打靶法**（Shooting Method）：猜测初始协态，正向积分状态和协态方程
- **直接配点法**（Direct Collocation）：将最优控制离散化为 NLP
- **微分动态规划**（DDP）/ iLQR：针对机器人控制的序列二次逼近方法

> Hugo 的经验：实际工程中最优控制问题大多用**直接法**求解——打靶法对初始猜测极其敏感，而且协态的初值选择是门玄学。直接配点法配合 IPOPT 或 SNOPT 做 NLP 求解是业界标配。CasADi 是一个非常好用的工具，它支持自动微分和直接法最优控制建模。

---

## 全局优化

当目标函数存在多个局部极值时，全局优化需要找到全局最优解。这是一类更难的问题。

### 常见方法

1. **模拟退火**（Simulated Annealing）
   - 概率性跳坑机制
   - 降温速率对效果影响大

2. **遗传算法**（Genetic Algorithm）
   - 基于种群的自然选择机制
   - 适合离散变量和组合优化

3. **粒子群优化**（PSO）
   - 群体智能，每个粒子追踪个体和全局最佳

4. **贝叶斯优化**（Bayesian Optimization）
   - 基于高斯过程代理模型
   - 适合黑箱函数、评估成本高的问题（如超参数调优）

5. **分支定界法**（Branch and Bound）
   - 用于混合整数规划（MIP）
   - 理论保证最优性

### 工具推荐

- **scipy.optimize.differential_evolution**：差分进化全局优化
- **Optuna** / **Hyperopt**：超参数调优，支持贝叶斯方法
- **CMA-ES**：协方差自适应进化策略，连续优化效果好
- **Gurobi** / **CPLEX**：对混合整数线性规划（MILP）和混合整数二次规划（MIQP）支持极好

> Hugo 的看法：全局优化不是万能的。很多人一上来就丢给遗传算法，实际上如果问题规模中等且结构良好，用**凸松弛 + 分支定界**比纯启发式方法有更好的理论保证。贝叶斯优化在深度学习超参数搜索中很流行，但对于低维度（<20维）效果最好，高维时高斯过程核函数的选择很关键。

---

## 优化问题的分类图谱

```
                              [ 最优化 ]
                             /         \
                        [凸]            [非凸]
                       /   \            /    \
                    [LP]  [SOCP]    [NLP]  [全局优化]
                   /  \      |        |        |
               [单纯形][内点] [锥规划] [SQP]  [GA/SA/PSO]
```

---

## 优化在机器学习中的角色

机器学习本质上是大量的优化问题：

| 问题类型 | 损失函数 | 优化方法 |
|----------|----------|----------|
| 线性回归 | MSE（凸二次） | 闭式解 / SGD |
| 岭回归 | MSE + $\ell_2$ 正则 | 闭式解 |
| LASSO | MSE + $\ell_1$ 正则 | 坐标下降 / FISTA |
| 逻辑回归 | Log Loss（凸） | IRLS / SGD |
| 支持向量机 | Hinge Loss（凸） | SMO / QP |
| 神经网络 | 高度非凸 | SGD / Adam / RMSProp |
| 决策树 | 信息增益（非平滑） | 贪心分裂 |

深度学习中，SGD 和 Adam 是事实标准。虽然损失函数高度非凸，但实践中 SGD 总能找到泛化能力很好的解，这至今仍是一个开放的理论问题。

---

## 最佳实践总结

1. **看清问题结构**：是凸的还是非凸的？有没有特殊结构（可分性、稀疏性）？
2. **选对算法**：凸问题用内点法或一阶方法，非凸问题根据规模和精度要求选局部法或全局法
3. **关注数值稳定性**：尺度归一化、梯度校验、约束违反量检查
4. **重视预处理**：消除冗余约束、合并变量、对约束矩阵做条件数改善
5. **增量调试**：从简单版本开始（先解无约束，再加约束），逐步增加复杂度
6. **问题转换**：很多问题可以通过变量替换或松弛转化为更易求解的形式（如 $\ell_0 \to \ell_1$ 松弛）

### Hugo 的工程建议

> 在工程应用中，我的经验是：
> 1. **不要浪费时间去实现自己的 LP/QP 求解器**——这是 PhD 论文级别的工作。直接用 Gurobi 或 HiGHS。
> 2. **检查对偶间隙**——如果求解器支持，务必检查对偶信息。对偶间隙大说明问题可能是非凸的或者求解还没收敛。
> 3. **敏感性分析很重要**——不仅有最优解，还要知道解对参数变化的敏感度。对偶变量（影子价格）提供了这些信息。
> 4. **鲁棒优化**——当模型参数本身有不确定性时，考虑用鲁棒优化（Robust Optimization）或分布鲁棒优化（Distributionally Robust Optimization）来得到对数据误差不敏感的解。
> 5. **矩阵结构利用**——如果 Hessian 或约束矩阵是稀疏的、分块对角的、或带结构的（如 Toeplitz），选择能利用这些结构的求解器可以快几个数量级。

---

## 推荐资源

### 书籍

- [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) — Stephen Boyd & Lieven Vandenberghe（凸优化圣经，免费在线）
- [Numerical Optimization](https://link.springer.com/book/10.1007/978-0-387-40065-5) — Nocedal & Wright（数值优化综合教材）
- [Linear Programming](https://link.springer.com/book/10.1007/978-0-387-74625-6) — Vašek Chvátal（线性规划经典入门）
- [Optimization for Machine Learning](https://mitpress.mit.edu/9780262026469/optimization-for-machine-learning/) — Sra, Nowozin & Wright

### 在线课程

- [Stanford EE364a — Convex Optimization I](https://see.stanford.edu/Course/EE364A) (Boyd)
- [Stanford CME307 — Optimization](https://web.stanford.edu/class/cme307/) (Ye)

### 软件工具

| 工具 | 类型 | 适用场景 |
|------|------|----------|
| Gurobi | 商用求解器 | LP/QP/MIP/MIQP，性能最强 |
| HiGHS | 开源求解器 | LP/QP/MIP，性能接近商用 |
| CVXPY | 建模语言 | 凸优化快速原型 |
| CasADi | NLP + 最优控制 | 最优控制、动力学优化 |
| Optuna | 超参数调优 | 机器学习超参数搜索 |
| SciPy optimize | 综合工具包 | Python 环境下的通用优化 |

---

> 此页面为[数学知识库](/math/index)的一部分。
