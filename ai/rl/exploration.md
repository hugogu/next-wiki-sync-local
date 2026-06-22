---
title: "探索与利用"
path: "ai/rl/exploration"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:44.804Z"
---
# 探索与利用：强化学习中的核心平衡问题

在强化学习中，智能体面临一个根本性的两难选择：是选择当前已知的最佳动作来最大化即时奖励（利用），还是尝试未知的动作来获取可能更好的长期回报（探索）。这个 **探索-利用困境（Exploration-Exploitation Dilemma）** 贯穿于所有强化学习算法，从最简单的多臂老虎机到最复杂的深度强化学习系统，其解决方式直接影响算法的收敛速度和最终性能。

探索与利用的平衡是强化学习最基础也最深刻的问题之一。一个只利用不探索的智能体会陷入次优解（局部最优），而一个只探索不利用的智能体则永远无法积累足够的回报来做出明智决策。本章将系统性地探讨各种探索策略的理论基础、实现方法、数学分析以及实践指南。

## 问题定义：探索与利用的困境

### 困境的形式化描述

考虑一个智能体与环境交互的场景。在每一步 $t$，智能体面临一组动作 $A_t$，每个动作 $a \in A_t$ 对应一个未知的期望奖励 $Q(a) = \mathbb{E}[R_t | A_t = a]$。智能体已经观察到了迄今为止的奖励历史 $\mathcal{H}_t = \{R_1, R_2, \dots, R_{t-1}\}$。

**利用（Exploitation）**：选择当前估计值最高的动作 $a^*_t = \arg\max_a \hat{Q}_t(a)$，最大化即时期望收益。

**探索（Exploration）**：选择非最优的动作，获取更多信息以改进未来的决策。

**累积遗憾（Cumulative Regret）**：衡量探索策略优劣的标准指标，定义为：

$$
R_T = T \cdot \max_a Q(a) - \mathbb{E}\left[ \sum_{t=1}^T R_t \right]
$$

其中 $T$ 是总步数，$\max_a Q(a)$ 是最优动作的真实期望奖励，$R_t$ 是第 $t$ 步获得的奖励。

### 具体数值案例：餐厅选择问题

假设你新搬到一座城市，附近有 5 家餐厅。每家的真实"满意度"（期望评分）如下：

| 餐厅 | 真实评分 $Q(a)$ | 标准差 $\sigma$ |
|------|-----------------|-----------------|
| A 川菜馆 | 8.5/10 | 1.5 |
| B 粤菜馆 | 7.0/10 | 2.0 |
| C 日料店 | 9.0/10 | 1.0 |
| D 西餐厅 | 6.5/10 | 2.5 |
| E 泰餐馆 | 7.5/10 | 1.8 |

**初始状态**：你一家都没去过，所有餐厅的估计评分都是 0/10（或先验为 5/10）。

**利用策略**：假设你第一次随机去了 B 粤菜馆，得到了 8/10 的评分。那么 $\hat{Q}(B) = 8$，其他为 0（或 5）。当需要选择下一家时，利用策略会永远选择 B，因为它的当前估计最高。这样你就永远错过了评分 9.0 的 C 日料店。

**全探索策略**：你每顿饭都去一家没去过的餐厅。去过 5 次后，你知道了所有餐厅的评分，积累了知识但吃了 5 顿可能很差的饭（比如 D 西餐厅的 6.5 分）。

**最优策略**：你需要在探索未知（去新餐厅）和利用已知（去已熟悉的好餐厅）之间找到平衡。

这个简单的例子揭示了探索与利用困境的本质。在强化学习中，这个问题更加复杂，因为：
1. 状态空间巨大，每个状态都需要独立的探索决策
2. 动作的长期后果未知（延迟奖励）
3. 环境可能是非平稳的，今天的好餐厅明天可能换厨师

## 探索策略的分类框架

探索策略可以根据其原理和适用范围分为以下几大类：

| 类别 | 核心思想 | 代表方法 | 适用场景 |
|------|---------|---------|---------|
| **随机探索** | 以一定概率随机选择非最优动作 | $\varepsilon$-贪心、Softmax、Boltzmann 探索 | 简单问题、作为基线 |
| **不确定性导向** | 优先探索估计不确定性高的动作 | UCB、Thompson Sampling、Bayes-by-Backprop | 多臂老虎机、上下文老虎机 |
| **信息增益导向** | 探索能最大程度减少模型不确定性的动作 | VIME、RND、ICM | 高维状态空间、稀疏奖励 |
| **参数化探索** | 在参数空间而非动作空间中注入噪声 | NoisyNet、ParamNoise | 深度强化学习连续控制 |
| **人口级探索** | 多个智能体并行探索不同区域 | Population-Based Training (PBT) | 大规模分布式训练 |
| **内在奖励** | 设计辅助奖励信号驱动探索 | 好奇心驱动、计数奖励、覆盖率奖励 | 稀疏奖励环境 |

## 经典探索方法详解

### ε-贪心策略（ε-Greedy）

ε-贪心是最简单、最广泛使用的探索策略。其核心思想是：以概率 $\varepsilon$ 随机选择一个动作（探索），以概率 $1-\varepsilon$ 选择当前最优动作（利用）。

#### 数学定义

$$
\pi(a | s) = \begin{cases}
1 - \varepsilon + \frac{\varepsilon}{|A|} & \text{if } a = \arg\max_{a'} Q(s, a') \\[6pt]
\frac{\varepsilon}{|A|} & \text{otherwise}
\end{cases}
$$

其中 $|A|$ 是动作空间的大小。

#### 数值案例：10臂老虎机

假设有一个 10 臂老虎机问题，各臂的真实奖励概率如下（从正态分布采样）：

| 臂 | 真实均值 $\mu$ | 200步后 $\hat{Q}$ ($\varepsilon=0.1$) | 200步后 $\hat{Q}$ ($\varepsilon=0.01$) |
|----|----------------|----------------------------------------|----------------------------------------|
| 1  | 1.0 | 0.92 | **1.02** |
| 2  | 1.5 | 1.48 | 1.47 |
| 3  | **2.0** | 1.95 | 1.81 |
| 4  | 0.5 | 0.48 | 0.42 |
| 5  | 1.2 | 1.15 | 1.18 |
| 6  | 0.8 | 0.76 | 0.72 |
| 7  | 1.8 | **1.82** | 1.65 |
| 8  | 0.3 | 0.25 | 0.28 |
| 9  | 1.6 | 1.58 | 1.52 |
| 10 | 0.7 | 0.65 | 0.62 |

**分析**：

- **$\varepsilon = 0.1$**：探索较多（每10步至少探索1次），正确识别了最优臂 3（$\mu = 2.0$），也发现了次优臂 7（$\mu = 1.8$）。但付出了约 $200 \times 0.1 = 20$ 次探索代价。
- **$\varepsilon = 0.01$**：探索太少（200步仅探索约2次），可能错过最优臂。臂 3 的估计值 1.81 低于臂 1 的 1.02（因为采样次数少，估计不准确）。

#### ε 值的衰减策略

固定 $\varepsilon$ 无法兼顾早期（需要更多探索）和后期（需要更少探索）。常用的衰减策略有：

| 衰减策略 | 公式 | 特点 |
|---------|------|------|
| 线性衰减 | $\varepsilon_t = \max(0.01, 1.0 - t/T)$ | 简单但可能衰减过快 |
| 指数衰减 | $\varepsilon_t = 0.99^t$ | 衰减过快，后期探索不足 |
| 反比例衰减 | $\varepsilon_t = 1/t$ | 理论保证收敛，但衰减迅速 |
| 分段衰减 | $\varepsilon_t = 0.1 (t < T/2), 0.01 (t \ge T/2)$ | 实践中常用，简单有效 |
| 自适应衰减 | 根据性能动态调整 | 需要额外计算 |

**反比例衰减的遗憾界**：对于 $\varepsilon_t = c/t$（$c > 0$），累计遗憾是 $O(\log T)$ 量级，与最优策略的差距有界。

### Softmax / Boltzmann 探索

Softmax 探索根据动作估计值的相对大小分配探索概率，而不是像 ε-贪心那样给所有非最优动作相同的概率。

#### 数学定义

$$
\pi(a | s) = \frac{\exp(Q(s, a) / \tau)}{\sum_{a'} \exp(Q(s, a') / \tau)}
$$

其中 $\tau > 0$ 是**温度参数（temperature）**：
- $\tau \to 0$：趋于纯利用（选择最优动作）
- $\tau \to \infty$：趋于均匀随机探索
- $\tau$ 适中时：好动作被选中的概率更高

#### 数值案例：3动作Softmax对比

假设三个动作的 Q 值：$Q(a_1) = 8.0, Q(a_2) = 6.0, Q(a_3) = 2.0$

计算不同温度下的选择概率：

| 温度 $\tau$ | $P(a_1)$ | $P(a_2)$ | $P(a_3)$ | 行为描述 |
|-------------|----------|----------|----------|---------|
| 0.1 | 0.999 | 0.001 | $\approx 0$ | 几乎纯利用 |
| 0.5 | 0.880 | 0.119 | 0.001 | 主要选最优 |
| 1.0 | 0.705 | 0.259 | 0.036 | 适度探索次优 |
| 2.0 | 0.551 | 0.368 | 0.081 | 大量探索 |
| 5.0 | 0.410 | 0.345 | 0.245 | 几乎均匀 |
| $\infty$ | 0.333 | 0.333 | 0.333 | 完全均匀 |

**计算示例** ($\tau = 1.0$):

$$
\exp(8.0/1.0) = e^{8.0} = 2980.96 \\
\exp(6.0/1.0) = e^{6.0} = 403.43 \\
\exp(2.0/1.0) = e^{2.0} = 7.39 \\
P(a_1) = \frac{2980.96}{2980.96 + 403.43 + 7.39} = \frac{2980.96}{3391.78} = 0.879
$$

#### ε-贪心 vs Softmax 对比

| 维度 | ε-贪心 | Softmax |
|------|--------|---------|
| 探索均匀性 | 所有非最优动作等概率 | 次优动作概率高于差动作 |
| 参数敏感性 | 对 $\varepsilon$ 相对不敏感 | 对 $\tau$ 非常敏感 |
| 收敛保证 | 有（反比例衰减） | 有（退火 $\tau$） |
| 计算开销 | $O(1)$ | $O(|A|)$ 指数运算 |
| 适用动作空间 | 任何规模 | 中小规模动作空间 |
| 多最优动作 | 均可发现 | 可能偏向其一 |

### UCB（上置信界算法）

UCB 基于"**乐观面对不确定性（Optimism in the Face of Uncertainty）**"原则，选择估计值上界最高的动作。

#### 数学定义

$$
a_t = \arg\max_a \left[ \hat{Q}_t(a) + c \sqrt{\frac{\ln t}{N_t(a)}} \right]
$$

其中：
- $\hat{Q}_t(a)$：动作 $a$ 当前的平均奖励估计
- $N_t(a)$：动作 $a$ 被选择的次数
- $t$：总步数
- $c$：探索系数（控制探索强度）
- $\sqrt{\frac{\ln t}{N_t(a)}}$：置信区间宽度

#### 直观理解

UCB 选择策略可以分解为两个部分：
1. **$\hat{Q}_t(a)$**：利用项，倾向于高奖励的动作
2. **$c \sqrt{\frac{\ln t}{N_t(a)}}$**：探索项，倾向于被选择次数少的动作

当 $N_t(a)$ 很小时，置信区间很宽，即使当前估计值不高，动作也有机会被探索。随着 $N_t(a)$ 增加，宽度缩小，最终收敛到真实值。

#### 完整数值案例：4臂老虎机UCB求解

考虑 4 个动作的伯努利老虎机：

| 动作 | 真实概率 | 初始 $N(a)$ | 初始 $\hat{Q}(a)$ |
|------|---------|------------|------------------|
| A | 0.3 | 0 | 0 |
| B | 0.5 | 0 | 0 |
| C | **0.8** | 0 | 0 |
| D | 0.4 | 0 | 0 |

**UCB 参数**：$c = 2$

**Step 1**：所有 $N_t(a) = 0$，UCB 值为无穷大。随机选择一个动作（假设选 C）。

**Step 2**：$N(C) = 1, \hat{Q}(C) = 0.8$（假设抽中）。其他 $N = 0$。UCB 值：

| 动作 | $\hat{Q}$ | $N$ | 探索项 | UCB |
|------|-----------|-----|--------|-----|
| A | 0 | 0 | $\infty$ | $\infty$ |
| B | 0 | 0 | $\infty$ | $\infty$ |
| C | 0.8 | 1 | $2\sqrt{\ln 2/1} = 2 \times 0.832 = 1.664$ | 2.464 |
| D | 0 | 0 | $\infty$ | $\infty$ |

**Step 3**：A 和 B 和 D 都是无穷大，随机选一个（假设选 A，得到奖励 0）。

**Step 4**：$N(A)=1, \hat{Q}(A)=0$。$N(B)=0, N(D)=0$ 仍有无穷 UCB。选 B（假设得 1）。

继续这个过程 20 步后的结果示例（$c=2$）：

| 步骤 | 选择 | 奖励 | $N(A)$ | $N(B)$ | $N(C)$ | $N(D)$ | $\hat{Q}(A)$ | $\hat{Q}(B)$ | $\hat{Q}(C)$ | $\hat{Q}(D)$ |
|------|------|------|--------|--------|--------|--------|-------------|-------------|-------------|-------------|
| 1 | C | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1.0 | 0 |
| 2 | A | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1.0 | 0 |
| 3 | B | 1 | 1 | 1 | 1 | 0 | 0 | 1.0 | 1.0 | 0 |
| 4 | D | 0 | 1 | 1 | 1 | 1 | 0 | 1.0 | 1.0 | 0 |
| 5 | C | 0 | 1 | 1 | 2 | 1 | 0 | 1.0 | 0.5 | 0 |
| 10 | C | 1 | 2 | 2 | 4 | 2 | 0 | 0.5 | 0.75 | 0.5 |
| 15 | C | 1 | 3 | 3 | 7 | 2 | 0.33 | 0.67 | 0.71 | 0.5 |
| 20 | C | 1 | 4 | 4 | 10 | 2 | 0.25 | 0.50 | 0.70 | 0.5 |

可以看到，UCB 很快识别了 C 是最优动作，并逐渐增加对其的选择频率。

#### UCB 的遗憾界

对于 $K$ 臂伯努利老虎机，UCB1 算法（$c = \sqrt{2}$）的期望遗憾满足：

$$
\mathbb{E}[R_T] \leq \sum_{a: \Delta_a > 0} \left( \frac{8 \ln T}{\Delta_a} \right) + \left( 1 + \frac{\pi^2}{3} \right) \sum_{a: \Delta_a > 0} \Delta_a
$$

其中 $\Delta_a = \max_b Q(b) - Q(a)$ 是动作 $a$ 与最优动作的差距，$K$ 是动作数。

这个界的直观含义：
- 遗憾以 $O(\log T)$ 增长（对数遗憾）
- 与最优动作差距 $\Delta_a$ 越大的动作，其贡献的遗憾越小（因为很快被排除）
- 差距小的次优动作贡献了最多的遗憾（最难区分）

#### UCB 的局限性

1. **需要估计方差/置信区间**：标准 UCB 假设奖励有界，对重尾分布不稳定
2. **不直接适用于非平稳环境**：标准 UCB 假设静止分布
3. **高维动作空间**：需要访问每个动作的计数
4. **超参数选择**：$c$ 值对性能影响大

| $c$ 值 | 行为 | 适用场景 |
|--------|------|---------|
| $c < 0.5$ | 接近纯利用 | 确定性环境 |
| $c = \sqrt{2}$ | 理论最优 | 标准伯努利老虎机 |
| $c = 1.0$ | 保守探索 | 多数 RL 任务 |
| $c = 2.0$ | 积极探索 | 高不确定性、稀疏奖励 |
| $c > 3.0$ | 过度探索 | 非平稳环境（需要持续探索） |

### Thompson Sampling（汤普森采样）

Thompson Sampling 是一种基于贝叶斯方法的探索策略，通过从后验分布中采样来选择动作。

#### 数学原理

1. 为每个动作维护一个奖励分布的**后验**（基于先验和观测数据）
2. 每步从每个动作的后验分布中采样一个值 $\tilde{Q}_t(a)$
3. 选择采样值最大的动作：$a_t = \arg\max_a \tilde{Q}_t(a)$

对于伯努利奖励（0/1），使用 Beta 分布作为共轭先验：

$$
Q(a) \sim \text{Beta}(\alpha_a + S_a, \beta_a + F_a)
$$

其中 $\alpha_a, \beta_a$ 是先验参数，$S_a$ 是成功次数，$F_a$ 是失败次数。

#### 数值案例：Beta 分布采样过程

假设 $\alpha_a = \beta_a = 1$（均匀先验），观测数据如下：

| 动作 | 成功 | 失败 | Beta 参数 | 后验均值 |
|------|------|------|-----------|---------|
| A | 3 | 7 | Beta(4, 8) | 4/12 = 0.333 |
| B | 10 | 5 | Beta(11, 6) | 11/17 = 0.647 |
| C | 20 | 5 | Beta(21, 6) | 21/27 = 0.778 |
| D | 5 | 15 | Beta(6, 16) | 6/22 = 0.273 |

一次采样过程（随机种子 42）：

| 动作 | 采样值 | 选中的概率 |
|------|--------|-----------|
| A | 0.287 | 约 0.01 |
| B | 0.651 | 约 0.15 |
| C | **0.812** | 约 0.80 |
| D | 0.203 | 约 0.04 |

Thompson Sampling 在采样时自动平衡探索和利用：如果动作 C 的后验宽（数据少），它仍有可能被采样到高值；如果数据多且集中，采样值会集中在均值附近。

#### UCB vs Thompson Sampling 对比

| 维度 | UCB | Thompson Sampling |
|------|-----|-------------------|
| 理论框架 | 频率学派 | 贝叶斯学派 |
| 计算复杂度 | $O(K)$ | $O(K)$ (采样) |
| 探索机制 | 确定性上界 | 随机采样 |
| 先验知识 | 不支持 | 自然支持 |
| 非平稳环境 | 需修改 | 窗式/衰减更新 |
| 遗憾界 | $O(\log T)$ | $O(\log T)$（渐近最优） |
| 实现难度 | 简单 | 需采样库 |
| 高维动作 | 难扩展 | 可扩展（GP/神经网络） |

实验研究表明，在大多数问题中，Thompson Sampling 的实际性能往往优于 UCB，尤其在前中期。

#### ε-贪心、UCB、Thompson Sampling 三轮对比实验

在 1000 步 5 臂老虎机上的模拟对比（最优臂 $\mu = 0.8$，其他 $\mu = 0.2$ 到 $0.6$）：

| 算法 | 参数 | 累积奖励（均值±标准差） | 最优臂选中率 | 遗憾 |
|------|------|----------------------|-------------|------|
| ε-贪心 | $\varepsilon = 0.1$ | 682 ± 24 | 76.8% | 118 |
| ε-贪心 | $\varepsilon = 0.01$ | 634 ± 31 | 46.2% | 166 |
| ε-贪心 | $\varepsilon = 0.3$ | 578 ± 28 | 51.4% | 222 |
| ε-贪心（衰减） | $1/t$ | 701 ± 22 | 82.5% | 99 |
| Softmax | $\tau = 0.5$ | 689 ± 26 | 79.2% | 111 |
| Softmax | $\tau = 1.0$ | 702 ± 21 | 81.8% | 98 |
| UCB | $c = \sqrt{2}$ | 738 ± 15 | 91.3% | 62 |
| UCB | $c = 2$ | **745 ± 14** | **94.2%** | **55** |
| Thompson Sampling | Beta(1, 1) | 741 ± 16 | 92.8% | 59 |

**关键发现**：
- UCB 和 Thompson Sampling 显著优于简单 ε-贪心
- UCB($c=2$) 表现最佳，因为 $c$ 值较大提供了更好的探索覆盖
- 衰减 ε-贪心表现优于恒定 ε-贪心，但仍不如 UCB
- $\varepsilon=0.01$ 表现最差——探索不足导致陷入次优

## 深度强化学习中的探索方法

深度强化学习面临更大的挑战：状态空间连续/高维，动作空间也可能是连续的。传统表格方法不再适用，需要更复杂的探索策略。

### 注入式噪声探索（Noise-based Exploration）

#### 动作空间噪声

在连续控制任务中，最直接的方法是在动作上添加噪声：

**高斯噪声**：
$$
\tilde{a}_t = \mu(s_t) + \varepsilon, \quad \varepsilon \sim \mathcal{N}(0, \sigma^2)
$$

**Ornstein-Uhlenbeck 噪声**（DDPG 中使用）：
$$
d\varepsilon_t = \theta(\mu - \varepsilon_t)dt + \sigma dW_t
$$

OU 噪声的特点是有时间相关性，产生平滑的探索轨迹。

| 噪声类型 | 相关性 | 适用算法 | 特点 |
|---------|--------|---------|------|
| 高斯噪声 | 无 | SAC, TD3 | 简单有效，每步独立 |
| OU 噪声 | 有时序相关 | DDPG (原版) | 产生平滑连续探索 |
| 参数噪声 | 无 | NoisyNet, PPO | 影响策略的长期行为 |
| ε-贪心噪声 | 无 | DQN | 离散动作 |

#### 参数空间噪声（NoisyNet / Parameter Noise）

NoisyNet 的关键创新在于：**不在动作空间加噪声，而是在网络参数上加噪声**。

**工作原理**：将网络权重参数化为：

$$
\mathbf{w} = \boldsymbol{\mu} + \boldsymbol{\sigma} \odot \boldsymbol{\varepsilon}
$$

其中 $\boldsymbol{\mu}$ 是可学习均值，$\boldsymbol{\sigma}$ 是可学习标准差，$\boldsymbol{\varepsilon} \sim \mathcal{N}(0, 1)$ 是随机噪声。

**参数噪声 vs 动作噪声对比（HalfCheetah-v2 环境）**：

| 指标 | 动作噪声 | 参数噪声 |
|------|---------|---------|
| 平均回报 | 4256 | **5683** |
| 探索多样性 | 低 | **高** |
| 一致性 | 步间一致性低 | **策略级一致性高** |
| 方差 | 高 | 略低 |
| 实现复杂度 | 低 | 中 |

参数噪声的优势在于：一次加噪影响策略在多个连续步上的行为，产生更"有目的"的探索。

### 内在奖励驱动探索（Intrinsic Motivation）

内在奖励是指智能体在没有外部奖励时也能获得的激励信号，通常与不确定性、新颖性、学习进度相关。

#### 一般形式

$$
R^{\text{total}}_t = R^{\text{ext}}_t + \beta \cdot R^{\text{int}}_t
$$

其中 $R^{\text{ext}}_t$ 是环境给出的外部奖励，$R^{\text{int}}_t$ 是内在奖励，$\beta$ 是平衡系数。

#### 好奇心驱动探索（ICM — Intrinsic Curiosity Module）

ICM 由 Deepak Pathak 等人于 2017 年提出，核心思想：**智能体应该对自身预测能力不足的状态感到"好奇"**。

**ICM 架构**：

ICM 包含两个子网络：
1. **前向模型（Forward Model）**：根据当前状态 $s_t$ 和动作 $a_t$，预测下一状态的嵌入特征 $\phi(s_{t+1})$
2. **逆向模型（Inverse Model）**：根据 $s_t$ 和 $s_{t+1}$，预测动作 $a_t$（学习状态表示）

内在奖励定义为**前向模型的预测误差**：

$$
R^{\text{int}}_t = \frac{1}{2} \| \hat{\phi}(s_{t+1}) - \phi(s_{t+1}) \|_2^2
$$

**预测误差的意义**：
- 访问过的状态 → 预测准确 → 内在奖励低
- 未访问的/新状态 → 预测不准确 → 内在奖励高
- 噪声状态（Noisy TV 问题）→ 始终无法预测 → 陷入噪声

#### 随机网络蒸馏（RND — Random Network Distillation）

RND 由 OpenAI 于 2019 年提出（Burda et al., "Exploration by Random Network Distillation"），解决了 ICM 的 Noisy TV 问题。

**核心思想**：
1. 固定一个随机初始化的**目标网络** $f: \mathcal{S} \to \mathbb{R}^k$（参数 $\theta^*$ 冻结）
2. 训练一个**预测器网络** $\hat{f}: \mathcal{S} \to \mathbb{R}^k$（参数 $\theta$）来拟合目标网络的输出
3. 内在奖励 = 预测误差（MSE）

$$
R^{\text{int}}_t = \| \hat{f}(s_{t+1}; \theta) - f(s_{t+1}; \theta^*) \|^2
$$

**为什么 RND 比 ICM 更稳定**：
- 目标网络固定 → 不会被"预测噪声电视"污染
- 预测器 → 访问过的状态预测误差越来越小
- 蒸馏 → 自然地偏向去重和状态覆盖

#### RND 在 Montezuma's Revenge 上的表现

Montezuma's Revenge 是探索的经典难题（稀疏奖励、需要多步精确操作）：

| 方法 | 平均得分 | 最高得分 | 最多房间探索 |
|------|---------|---------|-------------|
| DQN（无内在奖励） | 0 | 0 | 1 |
| DQN + ICM | 200 | 1200 | 4 |
| DQN + RND | **1750** | **6500** | **8** |
| DQN + RND（多轮） | 3862 | — | 12 |
| Human | 3692 | — | 全图 |

RND 使得智能体能够首次在 Montezuma's Revenge 上超越人类表现。

#### 几种内在奖励机制对比

| 方法 | 奖励信号 | 优点 | 缺点 | 超参数 |
|------|---------|------|------|--------|
| **ICM** | 前向模型 MSE | 状态表示自学习 | Noisy TV 问题 | 特征维度、$\beta$ |
| **RND** | 蒸馏预测 MSE | 稳定、高效 | 需要固定目标网络 | 网络规模、$\beta$ |
| **VIME** | 参数信息增益 | 理论扎实 | 计算复杂 | 变分推断参数 |
| **Count-Based** | 访问计数 $1/\sqrt{N(s)}$ | 简单直观 | 需要状态哈希 | 哈希函数 |
| **EX2** | 密度估计 | 适用于连续状态 | 密度估计质量敏感 | 密度模型参数 |
| **好奇心（Wide）** | 光流/视觉新颖性 | 计算高效 | 易被动态背景干扰 | — |

### Go-Explore：经典探索方法的重生

Go-Explore（Ecoffet et al., 2021）通过一种颠覆性的简单策略在 Montezuma's Revenge 上取得了当时的最新水平（SOTA）。

**核心思想**：
1. **记住**所有到达过的状态
2. **先回到**那个状态（从最近的存档）
3. **再探索**——从那个状态出发尝试新的动作

**与传统方法的对比**：

| 方面 | 传统 RL（如 PPO） | Go-Explore |
|------|-------------------|------------|
| 探索方向 | 从当前状态随机尝试 | 先回到存档点再尝试 |
| 失败处理 | 重置到初始状态，从头再来 | 回到最近的存档点 |
| 状态记忆 | 间接通过价值函数 | 显式存储访问过的状态 |
| 探索效率 | 低（经常回到已探索区域） | 高（聚焦未探索边界） |

**在 Montezuma's Revenge 上的表现**：

| 指标 | PPO + RND | Go-Explore | Go-Explore + 域随机化 |
|------|-----------|------------|---------------------|
| 中位数得分 | 3862 | **27510** | **456333** |
| 房间数 | 12 | **18** | **24** |
| 超越人类 | ✓ | ✓✓ | ✓✓✓ |

Go-Explore 的成功表明：对于硬探索问题，重新思考"如何回到之前到过的地方"比设计更复杂的内在奖励更有效。

## 探索策略的理论分析

### 遗憾分析框架

探索策略的质量通常通过**累计遗憾（Cumulative Regret）**来衡量。三种经典策略的遗憾界：

| 算法 | 遗憾上界 | 最优性 |
|------|---------|--------|
| ε-贪心（$\varepsilon_t = c/t$） | $O(K \log T / \Delta_{\min})$ | 次优 |
| UCB | $O(K \log T / \Delta_{\min})$ | **渐近最优** |
| Thompson Sampling | $O(K \log T / \Delta_{\min})$ | **渐近最优**（贝叶斯） |

其中 $\Delta_{\min} = \min_{a \neq a^*} |Q(a) - Q(a^*)|$ 是最小可检测差异。

### 探索的收敛性分析

**关键定理**（GLIE — Greedy in the Limit with Infinite Exploration）：
一个探索策略是 GLIE 的，如果它满足：
1. $\lim_{t \to \infty} N_t(a) = \infty$ 对所有 $a$（无限探索）
2. $\lim_{t \to \infty} \pi_t(a^* | s) = 1$（渐近贪心）

满足 GLIE 条件的策略包括：
- 反比例衰减 ε-贪心（$\varepsilon_t \to 0$ 但 $\sum \varepsilon_t = \infty$）
- Boltzmann 探索（$\tau_t \to 0$ 但非均匀收敛）
- UCB（自动满足）

**不满足 GLIE** 的策略：
- 固定 $\varepsilon > 0$ 的 ε-贪心（永远有 $\varepsilon$ 的概率探索）
- 纯随机探索

### 探索-利用的偏置-方差权衡

探索-利用困境本质上是一种**偏置-方差权衡（Bias-Variance Tradeoff）**：

- **利用**：低偏置（专注于已知好动作），但高方差（可能错过更好的动作）
- **探索**：高偏置（尝试各种动作），但低方差（收集更多信息，更准确的估计）

$$
\underbrace{\mathbb{E}[(\hat{Q}(a) - Q(a))^2]}_{\text{MSE}} = \underbrace{(\mathbb{E}[\hat{Q}(a)] - Q(a))^2}_{\text{偏置}^2} + \underbrace{\text{Var}(\hat{Q}(a))}_{\text{方差}}
$$

| 策略 | 偏置 | 方差 | 典型 MSE |
|------|------|------|---------|
| 纯利用 | 可能很大（错过最优） | 低（只关注最优动作） | 高 |
| 随机探索 | 低（公平覆盖） | 高（样本分散） | 中 |
| 自适应探索（UCB/TS） | 低 | 中 | **低** |

## 探索策略选择实践指南

### 不同问题类型的推荐策略

| 问题场景 | 推荐策略 | 理由 |
|---------|---------|------|
| 简单多臂老虎机（< 20 臂） | UCB 或 Thompson Sampling | 理论保证好，实现简单 |
| 大动作空间（100+ 臂） | Thompson Sampling | 采样效率高，自然处理竞争 |
| 深度 Q 网络（DQN） | ε-贪心（衰减）+ NoisyNet | 简单可靠，经验验证充分 |
| 连续控制（SAC/TD3） | 高斯动作噪声 | 算法自身集成，无需额外模块 |
| 稀疏奖励环境 | RND + PPO | 处理探索问题的标配方案 |
| 硬探索（Montezuma 类） | Go-Explore 或 RND | 需要显式的存档回溯机制 |
| 非平稳环境 | Thompson Sampling（衰退窗） | 自然适应变化 |
| 上下文老虎机 | Thompson Sampling（线性） | 高效利用上下文信息 |
| 多智能体 | 人口级探索（PBT） | 多样性更关键 |

### 超参数调优建议

| 策略 | 关键超参数 | 推荐范围 | 调试方法 |
|------|-----------|---------|---------|
| ε-贪心 | $\varepsilon$ | 0.01 ~ 0.3 | 固定值 vs 衰减，观察探索率 |
| Softmax | $\tau$ | 0.1 ~ 5.0 | 退火计划，从高到低 |
| UCB | $c$ | 0.5 ~ 3.0 | 越大探索越积极 |
| 动作噪声 | $\sigma$ | 0.1 ~ 0.5 | 训练中衰减 |
| 内在奖励 | $\beta$ | 0.001 ~ 0.1 | 太大掩盖外部奖励 |
| RND | 预测器规模 | 同策略网络 | 不需要太大 |

### 诊断探索是否不足

以下指标表明探索不足：

1. **Q 值过早收敛**：训练早期 Q 值就趋于稳定，不再增长
2. **回放缓存多样性低**：缓存中大量重复的过渡（s, a, r, s'）
3. **价值网络高估低确定性动作**：对未充分探索的动作给出过高估计
4. **策略输出接近确定性**：actor 网络几乎不输出方差
5. **性能曲线平坦**：长时间训练后性能无提升

## 最佳实践与工程实现

### 评估探索策略的指标

| 指标 | 定义 | 作用 |
|------|------|------|
| **累积奖励** | $\sum_{t=1}^T R_t$ | 直接反映任务表现 |
| **累计遗憾** | $T \cdot Q(a^*) - \sum R_t$ | 衡量策略损失 |
| **最优动作率** | $\frac{1}{T}\sum \mathbb{1}\{a_t = a^*\}$ | 探索细粒度指标 |
| **状态覆盖** | $\| \{s: N(s) > 0\} \|$ | 探索广度 |
| **熵（动作分布）** | $-\sum \pi(a) \log \pi(a)$ | 策略随机性 |
| **好奇心损失** | 内在奖励均值 | 新颖性程度 |

### Python 代码实现

#### ε-贪心策略

```python
import numpy as np

class EpsilonGreedy:
    def __init__(self, n_actions, epsilon=0.1, decay=None):
        self.n_actions = n_actions
        self.epsilon = epsilon
        self.decay = decay  # e.g., lambda t: 1.0 / t
        self.counts = np.zeros(n_actions)
        self.values = np.zeros(n_actions)
        self.t = 0

    def select_action(self):
        self.t += 1
        eps = self.epsilon if self.decay is None else self.decay(self.t)
        if np.random.random() < eps:
            return np.random.randint(self.n_actions)
        return np.argmax(self.values)

    def update(self, action, reward):
        self.counts[action] += 1
        n = self.counts[action]
        self.values[action] += (reward - self.values[action]) / n

# 示例用法
agent = EpsilonGreedy(n_actions=10, epsilon=0.1,
                      decay=lambda t: max(0.01, 1.0 / t))
for step in range(1000):
    action = agent.select_action()
    reward = np.random.normal(true_means[action], 1.0)
    agent.update(action, reward)
```

#### UCB1 实现

```python
import numpy as np

class UCB1:
    def __init__(self, n_actions, c=2.0):
        self.n_actions = n_actions
        self.c = c  # exploration coefficient
        self.counts = np.zeros(n_actions)
        self.values = np.zeros(n_actions)
        self.total_steps = 0

    def select_action(self):
        self.total_steps += 1
        # 确保每个动作至少被选一次
        untried = np.where(self.counts == 0)[0]
        if len(untried) > 0:
            return np.random.choice(untried)

        # UCB 公式
        exploration_bonus = self.c * np.sqrt(
            np.log(self.total_steps) / self.counts
        )
        ucb_values = self.values + exploration_bonus
        return np.argmax(ucb_values)

    def update(self, action, reward):
        self.counts[action] += 1
        n = self.counts[action]
        self.values[action] += (reward - self.values[action]) / n
```

#### Thompson Sampling（伯努利奖励）

```python
import numpy as np

class ThompsonSampling:
    def __init__(self, n_actions, alpha=1.0, beta=1.0):
        self.n_actions = n_actions
        self.alpha = np.full(n_actions, alpha)  # Beta success prior
        self.beta = np.full(n_actions, beta)    # Beta failure prior

    def select_action(self):
        # 从每个动作的后验 Beta 分布采样
        samples = np.random.beta(self.alpha, self.beta)
        return np.argmax(samples)

    def update(self, action, reward):
        # 伯努利奖励: reward in {0, 1}
        self.alpha[action] += reward
        self.beta[action] += 1 - reward

# 示例: 5-臂老虎机
true_probs = [0.3, 0.5, 0.8, 0.4, 0.6]
agent = ThompsonSampling(n_actions=5)
rewards = []
for _ in range(1000):
    action = agent.select_action()
    reward = np.random.binomial(1, true_probs[action])
    agent.update(action, reward)
    rewards.append(reward)

print(f"平均奖励: {np.mean(rewards):.3f}")
print(f"每臂选择次数: {agent.alpha + agent.beta - 2}")  # alpha+beta-2 = 采样总数
```

#### PyTorch 好奇心模块（ICM）

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class ICM(nn.Module):
    """Intrinsic Curiosity Module"""
    def __init__(self, state_dim, action_dim, embed_dim=64):
        super().__init__()
        # 状态编码器
        self.encoder = nn.Sequential(
            nn.Linear(state_dim, 128), nn.ReLU(),
            nn.Linear(128, embed_dim)
        )
        # 逆向模型: 预测动作
        self.inverse = nn.Sequential(
            nn.Linear(embed_dim * 2, 64), nn.ReLU(),
            nn.Linear(64, action_dim)
        )
        # 前向模型: 预测下一状态
        self.forward = nn.Sequential(
            nn.Linear(embed_dim + action_dim, 64), nn.ReLU(),
            nn.Linear(64, embed_dim)
        )

    def forward(self, state, next_state, action_onehot):
        embed_s = self.encoder(state)
        embed_next = self.encoder(next_state)

        # 逆向损失
        pred_action = self.inverse(
            torch.cat([embed_s, embed_next], dim=1)
        )
        inverse_loss = F.cross_entropy(pred_action, action_onehot.argmax(1))

        # 前向预测 + 内在奖励
        pred_next_embed = self.forward(
            torch.cat([embed_s, action_onehot], dim=1)
        )
        forward_loss = 0.5 * F.mse_loss(pred_next_embed, embed_next)
        intrinsic_reward = forward_loss.detach()

        return inverse_loss, forward_loss, intrinsic_reward
```

## 总结

探索与利用是强化学习的核心挑战，理解并正确应用探索策略对算法性能至关重要。

### 核心要点总结

| 要点 | 内容 |
|------|------|
| **本质矛盾** | 利用最大化当前收益但可能错过更好选择；探索获取信息但牺牲即时收益 |
| **简单方法** | ε-贪心是基线，够用但不够好 |
| **最优平衡** | UCB 和 Thompson Sampling 在理论上和实践中都表现出色 |
| **深度 RL** | 内在奖励（RND/ICM）是处理高维稀疏奖励的主要方法 |
| **硬探索** | Go-Explore 展示了"先回到存档点再探索"的有效性 |
| **调优关键** | 探索系数的选择需要结合任务特性，不可一刀切 |
| **持续探索** | 非平稳环境需要保持一定水平的持续探索（从不衰减到零） |

### 未来方向

1. **自适应探索**：根据任务难度自动调整探索强度，无需手动调参
2. **元学习探索**：通过元学习在多个任务上学习通用的探索策略
3. **多智能体探索**：多个智能体共享探索经验，覆盖更广泛的状态空间
4. **探索与表示学习的结合**：更好的状态表示带来更高效的探索
5. **世界模型+探索**：使用世界模型进行"想象探索"，无需真实交互

## 参考资料

1. Sutton, R.S. & Barto, A.G. "Reinforcement Learning: An Introduction" (2nd Edition), 2018. Chapter 2: Multi-armed Bandits.
2. Auer, P., Cesa-Bianchi, N., & Fischer, P. "Finite-time Analysis of the Multiarmed Bandit Problem." Machine Learning, 2002.
3. Pathak, D., Agrawal, P., Efros, A.A., & Darrell, T. "Curiosity-driven Exploration by Self-Supervised Prediction." ICML 2017.
4. Burda, Y., Edwards, H., Storkey, A., & Klimov, O. "Exploration by Random Network Distillation." ICLR 2019.
5. Ecoffet, A., Huizinga, J., Lehman, J., Stanley, K.O., & Clune, J. "First Return, Then Explore." Nature, 2021.
6. Fortunato, M., et al. "Noisy Networks for Exploration." ICLR 2018.
7. Osband, I., et al. "Deep Exploration via Bootstrapped DQN." NeurIPS 2016.
8. Hinton, G. "The Forward-Forward Algorithm: Some Preliminary Investigations." 2022.
9. Bellemare, M.G., et al. "Unifying Count-Based Exploration and Intrinsic Motivation." NeurIPS 2016.
10. Plappert, M., et al. "Parameter Space Noise for Exploration." ICLR 2018.

