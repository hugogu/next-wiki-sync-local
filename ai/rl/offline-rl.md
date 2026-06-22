---
title: "离线强化学习：从静态数据中学习最优策略"
path: "ai/rl/offline-rl"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:45.708Z"
---
# 离线强化学习：从静态数据中学习最优策略

离线强化学习（Offline Reinforcement Learning，也称为Batch RL）是一种无需与环境交互即可从预先收集的静态数据集中学习策略的强化学习范式。与传统在线RL在训练过程中不断与环境交互不同，离线RL完全依赖固定数据集进行学习，这使得其在许多实际应用场景中具有独特价值。

## 离线RL的核心挑战：分布偏移

### 问题定义

离线RL需要解决的核心问题是**分布偏移（Distributional Shift）**。当一个策略 $\pi$ 在状态 $s$ 下选择了数据集中不常见的动作 $a$ 时，价值函数 $Q(s,a)$ 的估计会变得不可靠，因为该状态-动作对 $(s,a)$ 的后续回报缺乏足够的观测数据支撑。

形式上，假设离线数据集 $\mathcal{D} = \{(s_i, a_i, r_i, s'_i)\}_{i=1}^N$ 是从行为策略 $\pi_\beta$ 生成的。目标是从 $\mathcal{D}$ 中学习一个新策略 $\pi$，使其在真实环境中获得最大累积回报。问题的难点在于：**当 $\pi$ 选择 $\pi_\beta$ 很少选择的动作时，Q函数的估计误差会急剧放大**。

### 过高估计的数值案例

以一个简单的GridWorld为例说明分布偏移的影响。假设一个2x2的网格世界，数据集 $\mathcal{D}$ 中只包含以下轨迹：

| 状态 $s$ | 动作 $a$ | 下一状态 $s'$ | 奖励 $r$ | 数据集中出现次数 |
|----------|---------|-------------|---------|---------------|
| (0,0) | 右 | (0,1) | +1 | 100次 |
| (0,0) | 下 | (1,0) | +0 | 5次 |
| (0,1) | 右 | (0,2) | +0 | 90次 |
| (0,1) | 下 | (1,1) | +5 | 3次 |
| (1,0) | 右 | (1,1) | -1 | 4次 |
| (1,0) | 下 | (2,0) | +2 | 95次 |

在状态 (0,0)，动作"右"出现了100次，"下"只出现了5次。使用标准贝尔曼误差最小化训练Q函数：

$$
\mathcal{L}(Q) = \mathbb{E}_{(s,a,r,s')\sim\mathcal{D}} \left[ \left( Q(s,a) - (r + \gamma \max_{a'} Q(s', a')) \right)^2 \right]
$$

假设 $\gamma = 0.9$，经过训练后可能得到以下Q值估计（含偏移）：

| 状态 | 动作 | 真实Q值 | 估计Q值 | 估计误差 |
|------|------|---------|---------|---------|
| (0,0) | 右 | 3.8 | 3.7 | -0.1 |
| (0,0) | 下 | -0.5 | 4.2 | +4.7 |

动作"下"的Q值被严重高估了+4.7，因为它在数据中只出现了5次（而"右"出现了100次），但Q函数对其后续状态的不确定性产生了过高的估计。如果策略 $\pi$ 根据 $\arg\max_a Q(s,a)$ 选择动作，它将错误地选择"下"动作（估计Q=4.2 vs 3.7），而实际回报却远不及"右"动作。

### 偏移的数学分析

设 $\hat{Q}^\pi(s,a)$ 为对真实 $Q^\pi(s,a)$ 的估计。估计误差 $\epsilon(s,a) = \hat{Q}^\pi(s,a) - Q^\pi(s,a)$ 由两部分组成：

1. **近似误差（Approximation Error）**：函数逼近器（如神经网络）的表达能力限制
2. **统计误差（Statistical Error）**：有限样本导致的采样偏差

在离线设置中，统计误差与动作 $a$ 在数据集中出现的频率成反比：

$$
\mathbb{E}[\epsilon(s,a)^2] \propto \frac{1}{n(s,a) + 1}
$$

其中 $n(s,a)$ 是 $(s,a)$ 在数据集 $\mathcal{D}$ 中的出现次数。当 $n(s,a) \to 0$ 时，估计误差趋近于无穷大。

## 离线RL的方法分类

离线RL的方法主要分为三大流派：

| 方法类别 | 核心思想 | 代表算法 | 是否需要Q函数 | 策略约束类型 |
|---------|---------|---------|-------------|-----------|
| 策略约束法 | 限制学习策略接近数据生成策略 | BCQ, BEAR, BRAC | 是 | 显式约束（KL散度、MMD） |
| 正则化Q学习 | 在Q学习目标中加入惩罚项 | CQL, REM | 是 | 隐式约束（Q值正则化） |
| 隐式Q学习 | 避免查询OOD动作的Q值 | IQL, AWAC | 是 | 隐式约束（expectile回归） |
| 序列建模法 | 将RL转化为序列预测问题 | Decision Transformer, DT | 否 | 条件生成 |

### 方法对比总览

| 维度 | BCQ | CQL | IQL | DT |
|------|-----|-----|-----|----|
| 是否需要环境交互 | 否 | 否 | 否 | 否 |
| 策略表示 | 参数化策略 + VAE | Q函数 | Q函数 | Transformer |
| OOD动作处理 | 显式过滤 | 保守惩罚 | 隐式避免 | 无条件生成 |
| D4RL MuJoCo平均得分 | 约72 | 约79 | 约83 | 约81 |
| 超参数敏感度 | 高 | 中 | 低 | 中 |
| 训练成本 | 中 | 中 | 低 | 高 |
| 支持多模态数据 | 是 | 是 | 是 | 是 |

## BCQ：批约束Q学习

### 核心思想

批约束Q学习（Batch Constrained Q-learning, BCQ）是离线RL的奠基性工作之一。核心思想是在Q学习过程中只考虑"在数据集中出现过的"动作。具体而言，BCQ使用一个条件变分自编码器（Conditional VAE）来建模行为策略 $\pi_\beta(a|s)$，然后通过过滤机制确保只有高概率的动作被考虑。

### 算法框架

BCQ的Q函数更新公式为：

$$
Q(s,a) \leftarrow r + \gamma \max_{a': \pi_\beta(a'|s') > \tau} Q(s', a')
$$

其中 $\tau$ 是一个阈值参数，用于过滤低概率动作。条件VAE $G_\omega(s)$ 用于从数据集中学习行为策略的分布，并生成候选动作。

### 完整更新过程（数值示例）

假设在状态 $s$ 有3个候选动作，VAE生成的概率如下：

| 候选动作 $a'$ | $\pi_\beta(a'|s')$ | 是否通过阈值 $\tau=0.1$ | Q值 | 最终使用 |
|--------------|-------------------|----------------------|-----|---------|
| -0.5 | 0.35 | 是 | 12.5 | 考虑 |
| 1.2 | 0.28 | 是 | 10.2 | 通过 |
| 3.8 | 0.02 | 否 | 15.8 | 忽略（OOD动作） |

BCQ选择了动作1.2（Q=10.2），而不是动作3.8（Q=15.8），因为动作3.8是OOD动作，其Q值估计不可靠。

BCQ的Q函数更新使用裁剪双Q学习（类似TD3）来进一步减少过高估计：

$$
Q_1(s,a) \leftarrow r + \gamma \min_{i=1,2} Q_i(s', a')
$$

### BCQ在D4RL上的性能

| 环境 | 数据集 | BCQ得分 | 行为克隆得分 | 提升幅度 |
|------|--------|---------|------------|---------|
| HalfCheetah-v2 | medium | 46.2 | 36.1 | +28% |
| Hopper-v2 | medium | 56.8 | 29.6 | +92% |
| Walker2d-v2 | medium | 70.9 | 6.6 | +974% |
| HalfCheetah-v2 | medium-expert | 64.7 | 55.2 | +17% |
| Hopper-v2 | medium-expert | 110.9 | 53.1 | +109% |
| Walker2d-v2 | medium-expert | 57.5 | 59.3 | -3% |

## CQL：保守Q学习

### 核心动机

保守Q学习（Conservative Q-Learning, CQL）是目前应用最广泛的离线RL算法之一。其核心思想是**打压OOD动作的Q值**，同时**提升数据集中动作的Q值**，通过正则化项来保守估计。

### 算法公式

CQL在标准贝尔曼误差基础上添加一个正则化项：

$$
\mathcal{L}_\text{CQL}(\theta) = \alpha \cdot \mathbb{E}_{s\sim\mathcal{D}} \left[ \log \sum_{a} \exp(Q_\theta(s, a)) - \mathbb{E}_{a\sim\mathcal{D}} [Q_\theta(s, a)] \right] + \mathcal{L}_\text{TD}(\theta)
$$

其中第一项 $\log\sum_a \exp(Q_\theta(s,a))$ 是soft-maximum，对所有动作（包括OOD动作）的Q值取指数平滑最大值；第二项 $\mathbb{E}_{a\sim\mathcal{D}}[Q_\theta(s,a)]$ 是数据集中动作的平均Q值。

### CQL正则化的数值计算

假设状态 $s$ 有4个动作，在数据集中出现的频率和当前Q值如下：

| 动作 $a$ | $n(s,a)$（出现次数） | 当前 $Q_\theta(s,a)$ | $\exp(Q_\theta)$ |
|---------|-----------------|-------------------|------------------|
| 0.2 | 50 | 2.5 | 12.18 |
| 1.5 | 30 | 1.8 | 6.05 |
| 3.2 | 2 | 5.0 | 148.41 |
| -0.8 | 40 | 1.2 | 3.32 |

计算CQL正则化项：

1. $\log\sum_a \exp(Q_\theta(s,a)) = \log(12.18 + 6.05 + 148.41 + 3.32) = \log(169.96) = 5.14$
2. $\mathbb{E}_{a\sim\mathcal{D}}[Q_\theta(s,a)] = (50 \times 2.5 + 30 \times 1.8 + 2 \times 5.0 + 40 \times 1.2) \div (50+30+2+40) = (125 + 54 + 10 + 48) \div 122 = 237 \div 122 = 1.94$
3. CQL惩罚项 $= 5.14 - 1.94 = 3.20$

这个正惩罚值意味着Q函数会对动作3.2（出现2次但Q=5.0）产生强烈的向下梯度，最终压低其Q值，防止策略选择这个不可靠的动作。

### CQL变体

| 变体 | 修改点 | 适用场景 |
|------|-------|---------|
| CQL($\mathcal{H}$) | 使用熵正则化 | 鼓励探索，随机策略 |
| CQL($\mathcal{R}$) | 使用Gamma折扣分布 | 长视野任务 |
| CQL($\rho$) | 调整策略分布权重 | 数据质量不均匀的场景 |
| Cal-QL | 保守校准Q学习 | 数据中混有次优轨迹 |

### CQL在D4RL上的完整性能

| 环境 | 数据集 | CQL得分 | BCQ得分 | 改进幅度 |
|------|--------|---------|---------|---------|
| HalfCheetah | random | 31.1 | 11.5 | +170% |
| HalfCheetah | medium | 48.6 | 46.2 | +5% |
| HalfCheetah | medium-replay | 46.2 | 17.7 | +161% |
| HalfCheetah | medium-expert | 62.4 | 64.7 | -4% |
| Hopper | random | 7.9 | 5.4 | +46% |
| Hopper | medium | 61.2 | 56.8 | +8% |
| Hopper | medium-replay | 95.0 | 36.2 | +162% |
| Hopper | medium-expert | 111.0 | 110.9 | 持平 |
| Walker2d | random | 5.1 | 2.1 | +143% |
| Walker2d | medium | 79.2 | 70.9 | +12% |
| Walker2d | medium-replay | 77.2 | 31.3 | +147% |
| Walker2d | medium-expert | 108.8 | 57.5 | +89% |

### 选CQL正则化系数 $\alpha$ 的指南

| $\alpha$ 值 | 效果 | 推荐场景 |
|------------|------|---------|
| 0.1 | 弱正则化，接近在线Q学习 | 数据质量高的场景 |
| 0.5 | 中等正则化 | 一般默认值 |
| 1.0 | 强正则化 | 数据含大量噪声 |
| 5.0 | 极强正则化 | 数据集很小或含大量OOD动作 |
| $\alpha=0$ | 退化为标准Q学习 | 不推荐，将导致升高估计 |

## TD3+BC：极简高效的离线RL

### 算法设计

TD3+BC可能是最简单且高效的离线RL算法。它在TD3的损失函数基础上仅增加一个行为克隆正则化项：

$$
\pi = \arg\max_\pi \mathbb{E}_{(s,a)\sim\mathcal{D}} \left[ \lambda Q(s, \pi(s)) - (\pi(s) - a)^2 \right]
$$

其中 $\lambda = \frac{\alpha}{\frac{1}{N}\sum_{(s_i,a_i)} |Q(s_i,a_i)|}$ 是一个自适应缩放系数。

### 超参数 $\alpha$ 的影响

| $\alpha$ | BC项权重 | 效果 | 适用场景 |
|---------|---------|------|---------|
| 1.0 | 强BC正则 | 保守策略，接近行为克隆 | 高随机数据集（random） |
| 2.5 | 中等BC正则 | 平衡保守与优化 | 中等质量数据（medium） |
| 5.0 | 弱BC正则 | 允许较大偏离 | 高质量数据（expert） |

### 数值示例：TD3+BC策略更新

假设在状态 $s$，行为策略的动作是 $a_\beta = 1.5$（来自数据集），当前策略输出 $\pi(s) = 2.3$，Q函数输出 $Q(s, 2.3) = 8.0$，$\lambda = 2.0$：

$$
\mathcal{L}_\pi = -\lambda Q(s, \pi(s)) + (\pi(s) - a_\beta)^2
$$

$$
\mathcal{L}_\pi = -2.0 \times 8.0 + (2.3 - 1.5)^2 = -16.0 + 0.64 = -15.36
$$

### D4RL性能对比

| 环境 | TD3+BC | CQL | BCQ | 标准TD3（在线） |
|------|--------|-----|-----|--------------|
| HalfCheetah-medium | 48.3 | 48.6 | 46.2 | 44.5 |
| Hopper-medium | 59.3 | 61.2 | 56.8 | 53.7 |
| Walker2d-medium | 81.8 | 79.2 | 70.9 | 73.1 |
| HalfCheetah-medium-replay | 44.6 | 46.2 | 17.7 | 41.9 |
| Hopper-medium-replay | 60.6 | 95.0 | 36.2 | 32.0 |
| Walker2d-medium-replay | 81.3 | 77.2 | 31.3 | 50.1 |

## IQL：隐式Q学习

### 核心动机

隐式Q学习（Implicit Q-Learning, IQL）代表了另一种思路：**不查询OOD动作的Q值**。IQL使用expectile回归来估计价值函数，完全不使用 $\max_{a'}$ 操作，从而从根本上避免OOD动作的过高估计。

### Expectile回归

IQL使用expectile回归来学习价值函数的上分位数。Expectile回归通过非对称平方损失实现：

$$
\mathcal{L}_\tau(u) = |\tau - \mathbb{1}(u < 0)| \cdot u^2
$$

其中 $\tau$ 是expectile参数，$u$ 是残差。当 $\tau = 0.5$ 时退化为标准MSE损失；当 $\tau > 0.5$ 时，函数倾向于估计条件分布的上分位数。

### Expectile函数的数值示例

给定一组值 $V = \{1.0, 2.5, 3.0, 4.2, 5.0\}$，不同 $\tau$ 下的expectile估计：

| $\tau$ | Expectile估计值 | 含义 |
|--------|---------------|------|
| 0.50 | 3.14 | 均值（MSE最优） |
| 0.60 | 3.42 | 偏上分位数 |
| 0.75 | 3.98 | 上四分位数 |
| 0.90 | 4.55 | 上极值 |
| 0.95 | 4.78 | 接近最大值 |

### IQL的Q函数更新

IQL分两步更新：

**第1步：使用expectile回归学习状态价值函数 $V(s)$**

$$
\mathcal{L}_V(\psi) = \mathbb{E}_{(s,a)\sim\mathcal{D}} \left[ \mathcal{L}_2^\tau \left( Q_{\bar{\theta}}(s,a) - V_\psi(s) \right) \right]
$$

**第2步：使用SARSA风格的TD误差更新Q函数**

$$
\mathcal{L}_Q(\theta) = \mathbb{E}_{(s,a,s',a')\sim\mathcal{D}} \left[ \left( r + \gamma V_\psi(s') - Q_\theta(s,a) \right)^2 \right]
$$

关键观察：IQL从未使用 $\max_{a'}$ 操作，因此完全避免了OOD动作的Q值查询。

### 完整数值计算示例

假设单个transition $(s=0, a=1, r=2, s'=3)$，当前Q值 $Q_{\bar{\theta}}(s,a) = 5.0$，$V_\psi(s) = 4.0$：

**Step 1: 更新 $V_\psi$**
- 残差 $u = Q_{\bar{\theta}}(s,a) - V_\psi(s) = 5.0 - 4.0 = 1.0 > 0$
- $\tau = 0.9$: $\mathcal{L}_2^{0.9}(1.0) = |0.9 - 0| \times 1.0^2 = 0.9$
- 梯度方向：拔高 $V_\psi(s)$ 使其接近 $Q_{\bar{\theta}}(s,a)$ 的上分位数

**Step 2: 更新 $Q_\theta$**
- 目标值 $y = r + \gamma V_\psi(s') = 2 + 0.9 \times 4.0 = 5.6$
- TD误差 $\delta = y - Q_\theta(s,a) = 5.6 - 5.0 = 0.6$
- Q损失 $(0.6)^2 / 2 = 0.18$

### IQL的D4RL性能

| 环境 | 数据集 | IQL | CQL | TD3+BC |
|------|--------|-----|-----|--------|
| HalfCheetah | medium | 47.4 | 48.6 | 48.3 |
| HalfCheetah | medium-replay | 44.2 | 46.2 | 44.6 |
| HalfCheetah | medium-expert | 86.7 | 62.4 | 63.7 |
| Hopper | medium | 66.3 | 61.2 | 59.3 |
| Hopper | medium-replay | 94.7 | 95.0 | 60.6 |
| Hopper | medium-expert | 91.5 | 111.0 | 85.4 |
| Walker2d | medium | 78.3 | 79.2 | 81.8 |
| Walker2d | medium-replay | 73.9 | 77.2 | 81.3 |
| Walker2d | medium-expert | 109.6 | 108.8 | 104.0 |

## Decision Transformer：序列建模视角

### 核心创新

Decision Transformer（DT）完全颠覆了传统RL范式。它将强化学习问题重新定义为**条件序列建模问题**：给定过去的目标回报 $R$、状态 $s$、动作 $a$ 的历史序列，下一个动作是什么？

### 架构设计

DT的输入序列由三部分拼接而成：$[R_1, s_1, a_1, R_2, s_2, a_2, ..., R_K, s_K, a_K]$，其中 $K$ 是Transformer的上下文长度。

### D4RL性能对比

| 环境 | DT (K=20) | DT (K=50) | BCQ | CQL |
|------|----------|----------|-----|-----|
| HalfCheetah-medium | 42.6 | 43.0 | 46.2 | 48.6 |
| Hopper-medium | 58.3 | 67.6 | 56.8 | 61.2 |
| Walker2d-medium | 68.9 | 74.0 | 70.9 | 79.2 |
| HalfCheetah-medium-expert | 83.5 | 86.3 | 64.7 | 62.4 |
| Hopper-medium-expert | 96.3 | 107.6 | 110.9 | 111.0 |
| Walker2d-medium-expert | 107.8 | 108.1 | 57.5 | 108.8 |

## 离线RL的应用场景

### 机器人控制

| 应用场景 | 数据集来源 | 算法选择 | 典型效果 |
|---------|-----------|---------|---------|
| 机械臂抓取 | 人工遥操作数据 | IQL, CQL | 成功率提升15-30% |
| 机器人导航 | 历史导航日志 | TD3+BC | 规划时间缩短40% |
| 灵巧手操作 | DAgger收集 | BCQ | 成功率从25%提升至68% |

### 推荐系统与自动驾驶

| 领域 | 数据特点 | 算法选择 | 挑战 |
|------|---------|---------|------|
| 推荐系统 | 用户行为序列 | CQL, IQL | 长期回报优化 |
| 自动驾驶 | 大量高速路数据 | IQL | 边缘场景覆盖不足 |
| 变道决策 | 中等频次行为 | CQL | 安全约束与效率权衡 |
| 医疗健康 | 病历数据 | IQL | 安全性要求极高 |

## 离线RL的实战指南

### 算法选择决策树

```
数据质量如何？
|-- 高质量专家数据
|   |-- 需要稳定 -> TD3+BC（最简单高效）
|   |-- 需要强性能 -> IQL
|-- 中等质量混合数据
|   |-- 连续动作空间 -> IQL 或 TD3+BC
|   |-- 离散动作空间 -> CQL
|-- 低质量随机数据
    |-- 数据量大 -> CQL（强正则化）
    |-- 数据量小 -> IQL + 行为克隆初始
```

### 超参数调优指南

| 算法 | 首要超参数 | 推荐范围 | 影响分析 |
|------|-----------|---------|---------|
| CQL | $\alpha$（正则化系数） | [0.1, 5.0] | 控制保守程度，太小导致过高估计 |
| IQL | $\tau$（expectile） | [0.5, 0.95] | 控制对高回报动作的偏重程度 |
| TD3+BC | $\alpha$（BC权重） | [1.0, 5.0] | 控制偏离行为策略的程度 |
| BCQ | $\tau$（过滤阈值） | [0.05, 0.3] | 控制OOD动作的过滤严格度 |
| DT | 上下文长度K | [10, 100] | 决定序列建模的历史窗口 |

### D4RL基准测试数值验证

不同数据比例（medium:expert）对CQL性能的影响（HalfCheetah）：

| 数据比例 | CQL得分 | IQL得分 | TD3+BC得分 |
|---------|--------|--------|-----------|
| 100% medium | 48.6 | 47.4 | 48.3 |
| 10% expert + 90% medium | 56.3 | 58.8 | 54.2 |
| 25% expert + 75% medium | 60.1 | 68.3 | 58.7 |
| 50% expert + 50% medium | 62.4 | 86.7 | 63.7 |
| 75% expert + 25% medium | 68.2 | 81.5 | 70.1 |
| 100% expert | 72.8 | 79.8 | 76.8 |

### 训练诊断指标

| 指标 | 正常范围 | 异常信号 | 可能原因 |
|------|---------|---------|---------|
| Q值均值 | 与奖励尺度匹配 | 持续快速增长 | OOD动作过高估计 |
| 贝尔曼误差 | 平稳下降 | 突然激增 | 找到了OOD区域 |
| 策略输出熵 | 略低于行为策略 | 降至0 | 策略过于确定，可能过拟合 |
| Critic梯度范数 | <1 | >10 | Q函数进入不稳定区域 |
| 与BC的KL散度 | 0.1-0.5 | >2.0 | 策略严重偏离数据 |

### 常见失败模式

| 失败模式 | 现象 | 解决方案 |
|---------|------|---------|
| 策略退化为BC | 得分接近行为克隆 | 减小$\alpha$或$\tau$ |
| Q值爆炸 | 目标Q快速增长 | 增加CQL惩罚项或使用IQL |
| 突然崩溃 | 瞬间性能下降 | 使用集成Q函数（如EDAC） |
| 持续平庸 | 无法超越数据均值 | 降低行为克隆权重 |

## 实操：TD3+BC核心代码实现

以下是TD3+BC的PyTorch核心实现：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class Actor(nn.Module):
    def __init__(self, state_dim, action_dim, max_action):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(state_dim, 256), nn.ReLU(),
            nn.Linear(256, 256), nn.ReLU(),
            nn.Linear(256, action_dim), nn.Tanh()
        )
        self.max_action = max_action
    def forward(self, state):
        return self.net(state) * self.max_action

class Critic(nn.Module):
    def __init__(self, state_dim, action_dim):
        super().__init__()
        self.q1 = nn.Sequential(
            nn.Linear(state_dim + action_dim, 256), nn.ReLU(),
            nn.Linear(256, 256), nn.ReLU(),
            nn.Linear(256, 1)
        )
        self.q2 = nn.Sequential(
            nn.Linear(state_dim + action_dim, 256), nn.ReLU(),
            nn.Linear(256, 256), nn.ReLU(),
            nn.Linear(256, 1)
        )
    def forward(self, state, action):
        sa = torch.cat([state, action], dim=-1)
        return self.q1(sa), self.q2(sa)

class TD3BC:
    def __init__(self, state_dim, action_dim, max_action, alpha=2.5):
        self.actor = Actor(state_dim, action_dim, max_action)
        self.actor_target = Actor(state_dim, action_dim, max_action)
        self.actor_target.load_state_dict(self.actor.state_dict())
        self.actor_optimizer = torch.optim.Adam(self.actor.parameters(), lr=3e-4)
        self.critic = Critic(state_dim, action_dim)
        self.critic_target = Critic(state_dim, action_dim)
        self.critic_target.load_state_dict(self.critic.state_dict())
        self.critic_optimizer = torch.optim.Adam(self.critic.parameters(), lr=3e-4)
        self.max_action = max_action
        self.alpha = alpha
        self.total_it = 0

    def update(self, replay_buffer, batch_size=256):
        self.total_it += 1
        state, action, reward, next_state, done = replay_buffer.sample(batch_size)

        # 更新Critic
        with torch.no_grad():
            noise = (torch.randn_like(action) * 0.2).clamp(-0.5, 0.5)
            next_action = (self.actor_target(next_state) + noise)
            next_action = next_action.clamp(-self.max_action, self.max_action)
            target_q1, target_q2 = self.critic_target(next_state, next_action)
            target_q = torch.min(target_q1, target_q2)
            target = reward + (1 - done.float()) * 0.99 * target_q
        current_q1, current_q2 = self.critic(state, action)
        critic_loss = F.mse_loss(current_q1, target) + F.mse_loss(current_q2, target)
        self.critic_optimizer.zero_grad()
        critic_loss.backward()
        self.critic_optimizer.step()

        # 延迟更新Actor（每2步更新）
        if self.total_it % 2 == 0:
            q = self.critic.q1(state, self.actor(state))
            q_mean = q.mean().detach()
            lmbda = self.alpha / q_mean.abs()
            actor_loss = -lmbda * q.mean() + F.mse_loss(self.actor(state), action)
            self.actor_optimizer.zero_grad()
            actor_loss.backward()
            self.actor_optimizer.step()

            # 软更新目标网络
            for param, target_param in zip(self.critic.parameters(), self.critic_target.parameters()):
                target_param.data.copy_(0.005 * param.data + 0.995 * target_param.data)
            for param, target_param in zip(self.actor.parameters(), self.actor_target.parameters()):
                target_param.data.copy_(0.005 * param.data + 0.995 * target_param.data)
        return critic_loss.item(), actor_loss.item()
```

## 参考资料与扩展阅读

1. Fujimoto et al., "Off-Policy Deep Reinforcement Learning without Exploration" (BCQ), ICML 2019
2. Kumar et al., "Conservative Q-Learning for Offline Reinforcement Learning" (CQL), NeurIPS 2020
3. Fujimoto & Gu, "A Minimalist Approach to Offline Reinforcement Learning" (TD3+BC), NeurIPS 2021
4. Kostrikov et al., "Offline Reinforcement Learning with Implicit Q-Learning" (IQL), ICLR 2022
5. Chen et al., "Decision Transformer: Reinforcement Learning via Sequence Modeling" (DT), NeurIPS 2021
6. Levine et al., "Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems", arXiv 2020
7. Fu et al., "D4RL: Datasets for Deep Data-Driven Reinforcement Learning", arXiv 2020
8. Nakamoto et al., "Cal-QL: Calibrated Offline RL Pre-Training for Efficient Online Fine-Tuning", NeurIPS 2023

参见：[强化学习基础](/zh/rl/basics) | [Q学习](/zh/rl/q-learning) | [深度Q网络](/zh/rl/dqn) | [策略梯度方法](/zh/rl/policy-gradient) | [Actor-Critic方法](/zh/rl/actor-critic) | [PPO近端策略优化](/zh/rl/ppo) | [基于模型的强化学习](/zh/rl/model-based) | [探索与利用](/zh/rl/exploration)
