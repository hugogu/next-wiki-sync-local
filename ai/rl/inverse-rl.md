---
title: "逆强化学习：从行为推断奖励函数的逆向推理框架"
path: "ai/rl/inverse-rl"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:45.279Z"
---
# 逆强化学习：从行为推断奖励函数的逆向推理框架

逆强化学习（Inverse Reinforcement Learning, IRL）是强化学习领域中一个独特而重要的分支。与标准强化学习从**奖励函数 $R$ 学习最优策略 $\pi^*$** 不同，IRL 解决的是**从专家行为演示中推断隐含的奖励函数 $R$** 的问题。这一逆向范式在模仿学习、自动驾驶、机器人操作和人机交互等领域具有广泛的应用价值。

**核心问题**：给定一个专家（人类或其他智能体）在马尔可夫决策过程（MDP）中的行为轨迹 $\mathcal{D} = \{\tau_1, \tau_2, \dots, \tau_N\}$，其中每条轨迹 $\tau = \{(s_0, a_0), (s_1, a_1), \dots, (s_T, a_T)\}$，推断出使得该行为表现为最优的奖励函数 $R: \mathcal{S} \times \mathcal{A} \to \mathbb{R}$。

**与标准 RL 的本质区别**：

| 维度 | 标准强化学习 (RL) | 逆强化学习 (IRL) |
|------|-------------------|-----------------|
| 输入 | 奖励函数 $R$（已知） | 专家演示 $\mathcal{D}$（已知） |
| 输出 | 最优策略 $\pi^*$ | 奖励函数 $R$（隐含） |
| 目标 | 最大化累积奖励 | 解释专家行为背后的目标 |
| 挑战 | 探索-利用困境 | 歧义性（多解问题） |

## 问题动机：为什么要从行为推断奖励？

### 奖励设计的根本困境

手动设计奖励函数是强化学习中最棘手的工程挑战之一。以下是几个经典案例：

**案例 1：自动驾驶中的奖励冲突**

假设我们要训练一辆自动驾驶汽车。粗糙的奖励函数可能设定为：
- 到达目的地：$+100$
- 碰撞：$-1000$
- 偏离车道：$-0.1/步$

然而，这样的简单奖励会导致智能体学习到"作弊"行为——在到达目的地之前反复轻微碰撞以积累安全分数，或者沿着非高效路径缓慢行驶。

| 奖励设计缺陷 | 智能体学到的行为 | 实际结果 |
|-------------|-----------------|---------|
| 只有最终奖励 | 原地打转积累时间 | 永远无法到达目的地 |
| 碰撞惩罚过重 | 停止不动避免任何风险 | 无法完成任务 |
| 速度奖励 | 高速行驶忽视安全 | 频繁碰撞 |
| 油耗惩罚 | 停车并结束任务 | 完全不移动 |

**案例 2：Atari 游戏中的奖励黑客**

在经典的《蒙特祖玛的复仇》（Montezuma's Revenge）游戏中，设计者设置的奖励信号非常稀疏——玩家需要完成一系列复杂的操作序列才能获得+300的钥匙奖励。标准RL智能体几乎无法学习，因为随机探索几乎不可能碰到奖励信号。

### IRL 的解决思路

IRL 的核心洞察是：**观察专家行为比设计奖励函数更容易**。一个经验丰富的驾驶员（专家）可以轻松展示如何驾驶，但要定义一个精确到每一步的奖励函数却极其困难。

### 实际应用场景

| 应用领域 | 专家演示来源 | 推断的目标 |
|---------|-------------|-----------|
| 自动驾驶 | 人类驾驶数据 | 驾驶决策偏好（安全、效率、舒适） |
| 机器人操作 | 人类示范操作 | 操作意图与约束条件 |
| 游戏AI | 高水平玩家回放 | 玩家的深层策略目标 |
| 医疗诊断 | 医生诊断决策记录 | 诊断推理中的价值判断 |
| 人机交互 | 用户行为日志 | 用户的真实偏好与目标 |

## 数学形式化

### 标准 RL 的首要问题

在标准强化学习中，首要（forward）问题定义为：给定 MDP/R，

$$
\mathcal{P}_{\text{forward}} : \{\mathcal{S}, \mathcal{A}, T, \gamma, R\} \;\longrightarrow\; \pi^* = \arg\max_{\pi} \mathbb{E}\left[\sum_{t=0}^{\infty} \gamma^t R(s_t, a_t)\right]
$$

其中 $\mathcal{S}$ 是状态空间，$\mathcal{A}$ 是动作空间，$T(s' | s, a)$ 是状态转移概率，$\gamma \in [0,1)$ 是折扣因子，$R: \mathcal{S} \times \mathcal{A} \to \mathbb{R}$ 是奖励函数。

### IRL 的逆向问题

IRL 解决的逆向问题形式化为：

$$
\mathcal{P}_{\text{inverse}} : \{\mathcal{S}, \mathcal{A}, T, \gamma, \mathcal{D}\} \;\longrightarrow\; R
$$

其中 $\mathcal{D} = \{\tau_1, \tau_2, \dots, \tau_N\}$ 是专家演示集合。

### 关键数学模型

**最优条件**：如果专家行为是最优的，那么专家的策略 $\pi_E$ 必须满足最优贝尔曼方程：

$$
V^*(s) = \max_{a \in \mathcal{A}} \left[ R(s, a) + \gamma \sum_{s'} T(s' | s, a) V^*(s') \right]
$$

对于专家选择的最优动作 $a^* = \pi_E(s)$，有：

$$
R(s, a^*) + \gamma \sum_{s'} T(s' | s, a^*) V^*(s') \geq R(s, a) + \gamma \sum_{s'} T(s' | s, a) V^*(s'), \quad \forall a \neq a^*
$$

这构成了 IRL 的核心约束条件——**专家动作对应的 Q 值必须不低于所有非专家动作**。

## 逆强化学习的基本原理

### 不适定问题的本质

IRL 天生是一个**不适定问题**（ill-posed problem），原因在于：

**高度歧义性**：同一组专家演示可以由无数个奖励函数解释。例如：

| 奖励函数 $R_1$ | 奖励函数 $R_2$ | 是否产生相同行为 |
|----------------|---------------|----------------|
| $R(s,a) = 0$ | $R(s,a) = 5$ | 是（常数偏移不影响策略） |
| $R(s,a)$ | $R'(s,a) = c \cdot R(s,a)$ | 是（正数缩放不影响策略） |
| $R_{\text{true}}$ | $R_{\text{true}} + F$（势能函数） | 是（势能整形不影响最优策略） |

**数学证明**：对于任意奖励函数 $R$，如果添加一个势能函数（potential-based shaping function）$F(s, a, s') = \Phi(s') - \Phi(s)$，得到 $R'(s, a, s') = R(s, a, s') + F(s, a, s')$，则两个奖励函数产生完全相同的**最优策略**。

### Ng & Russell (2000) 的开创性工作

Ng 和 Russell 在 2000 年的开创性论文中奠定了 IRL 的数学基础。他们证明了：

**定理（NG-Russell）**：对于有限状态空间的 MDP，如果给定最优策略 $\pi^*$，则存在一个奖励函数集合 $\mathcal{R}$，使得 $\pi^*$ 在该集合中的任意奖励函数下都是最优的。特别地，线性奖励函数族：

$$
R(s) = w_1 \phi_1(s) + w_2 \phi_2(s) + \dots + w_k \phi_k(s)
$$

具有足够的表达能力来表示多数实际问题中的专家偏好。

**数值示例**：考虑一个 3 状态的简单网格世界（S1 → S2 → S3，目标在 S3）：

假设专家策略 $\pi^*$ 为：在 S1 向右，在 S2 向右，在 S3 停止。转移概率 $T$ 是确定性的，$\gamma = 0.9$。

我们需要找到 $R(s)$ 使得在 S2 时选择"向右"优于"向左"：

$$
R(S2, \text{向右}) + \gamma V^*(S3) \geq R(S2, \text{向左}) + \gamma V^*(S1)
$$

假设我们设奖励函数为 $R(s) = \mathbb{I}[\text{在 S3}]$（即 $R(S3) = 1$, $R(S1)=R(S2)=0$），则：

| 状态 | $V^*(s)$ 计算 | 结果 | 专家动作 |
|------|---------------|------|---------|
| S3 | $V^*(S3) = 1$ | 1 | 停止 |
| S2 | $V^*(S2) = 0 + 0.9 \times 1 = 0.9$ | 0.9 | 向右 |
| S1 | $V^*(S1) = 0 + 0.9 \times 0.9 = 0.81$ | 0.81 | 向右 |

验证 S2 的最优性：
- 向右：$Q(S2, \rightarrow) = 0 + 0.9 \times 1 = 0.9$
- 向左：$Q(S2, \leftarrow) = 0 + 0.9 \times 0.81 = 0.729$
- 结论：$Q(\rightarrow) > Q(\leftarrow)$ ✓

### 特征匹配方法（Apprenticeship Learning）

Abbeel 和 Ng (2004) 提出了基于**特征期望匹配**的学徒学习算法，是 IRL 的重要里程碑。

**核心思想**：如果专家策略 $\pi_E$ 的特征期望 $\mu(\pi_E)$ 与学到的策略 $\pi$ 的特征期望 $\mu(\pi)$ 足够接近，则两个策略的性能也足够接近。

**特征期望**定义为：

$$
\mu(\pi) = \mathbb{E}\left[\sum_{t=0}^{\infty} \gamma^t \phi(s_t) \;\middle|\; \pi\right]
$$

其中 $\phi(s_t) \in \mathbb{R}^k$ 是状态的特征向量。

**算法框架**：

```
1. 从专家演示中估计特征期望 μ_E
2. 初始化空策略集 Π = ∅
3. 重复：
   a. 在当前候选策略中找最优化权重 w
   b. 用权重 w 求解标准 MDP，得到新策略 π_t
   c. 计算 π_t 的特征期望 μ(π_t)
   d. 将 π_t 加入 Π
   e. 如果 ||μ_E - μ(π_t)|| ≤ ε，停止
4. 输出最终的奖励权重 w
```

**数值示例**：考虑 2D 网格世界（3×3），专家轨迹从 (0,0) 到 (2,2)：

特征 $\phi(s) = [\phi_{\text{x-coord}}, \phi_{\text{y-coord}}]^T$。

| 时间步 | 状态 | $\phi$ | 动作 |
|-------|------|--------|------|
| 0 | (0,0) | [0, 0] | 右 |
| 1 | (0,1) | [0, 1] | 右 |
| 2 | (0,2) | [0, 2] | 下 |
| 3 | (1,2) | [1, 2] | 下 |
| 4 | (2,2) | [2, 2] | 停止 |

设 $\gamma = 0.9$，计算专家特征期望：

$$
\mu_E = \sum_{t=0}^{4} \gamma^t \phi(s_t) = 1\cdot[0,0] + 0.9\cdot[0,1] + 0.81\cdot[0,2] + 0.729\cdot[1,2] + 0.656\cdot[2,2]
$$

$$
\mu_E = [0 + 0 + 0 + 0.729 + 1.312, \; 0 + 0.9 + 1.62 + 1.458 + 1.312] = [2.041, 5.29]
$$

学到的奖励权重 $w = [w_x, w_y]$ 会尝试使得学到的策略 $\pi_t$ 的特征期望 $\mu(\pi_t)$ 接近 $\mu_E$。

## 主要 IRL 算法详解

### 最大边际方法（Maximum Margin IRL）

最大边际 IRL 由 Ng 和 Russell (2000) 提出，通过最大化**最优策略与非最优策略之间的 Q 值差值**来消除歧义性。

**优化目标**：

$$
\max_{R} \sum_{s \in \mathcal{S}} \left[ Q^*(s, a^*) - \max_{a \neq a^*} Q^*(s, a) \right]
$$

其中 $a^* = \pi_E(s)$ 是专家在状态 $s$ 下的动作。

**线性规划形式**：

假设 $R(s) = w^T \phi(s)$，则优化问题可以写为：

$$
\begin{aligned}
\max_{w, \xi} &\quad \sum_{s \in \mathcal{S}} \sum_{a \neq \pi_E(s)} \left( Q^*(s, \pi_E(s)) - Q^*(s, a) \right) - \lambda \|w\|_1 \\
\text{s.t.} &\quad Q^*(s, \pi_E(s)) \geq Q^*(s, a) + \xi_s, \quad \forall s, \forall a \neq \pi_E(s) \\
&\quad \xi_s \geq 0, \quad \forall s
\end{aligned}
$$

其中 $\xi_s$ 是松弛变量，处理专家演示可能不是完全最优的情况。

**数值示例**：考虑 2 状态 MDP（状态 A 和 B），专家在 A 选择动作 1，在 B 选择动作 2。

| 状态 | 动作 | Q 值 | 状态 | 动作 | Q 值 |
|------|------|------|------|------|------|
| A | a=1 | $R(A,1) + 0.9 V(B)$ | B | a=2 | $R(B,2) + 0.9 V(A)$ |
| A | a=2 | $R(A,2) + 0.9 V(A)$ | B | a=1 | $R(B,1) + 0.9 V(B)$ |

约束条件：
- $R(A,1) + 0.9V(B) \geq R(A,2) + 0.9V(A) + \xi_A$
- $R(B,2) + 0.9V(A) \geq R(B,1) + 0.9V(B) + \xi_B$

目标：最大化 $\xi_A + \xi_B - \lambda\|w\|_1$

### 最大熵逆强化学习（MaxEnt IRL）

最大熵 IRL 由 Ziebart 等人 (2008) 提出，解决了最大边际方法的一个关键缺陷：**歧义性问题的概率化处理**。

**核心思想**：在满足专家特征期望匹配约束的奖励函数集合中，选择**熵最大**的那个，即在所有可能的轨迹分布中，选择最均匀的那个。

**轨迹概率模型**：

假设轨迹 $\tau$ 的概率与累积奖励呈指数关系：

$$
P(\tau | R) = \frac{\exp(\sum_{t} \gamma^t R(s_t, a_t))}{Z}
$$

其中 $Z = \sum_{\tau} \exp\left(\sum_{t} \gamma^t R(s_t, a_t)\right)$ 是配分函数（partition function）。

**最优化目标**（最大化对数似然）：

$$
\max_{w} \; \mathcal{L}(w) = \log P(\mathcal{D} | w) = \sum_{\tau \in \mathcal{D}} \sum_{t} \gamma^t w^T \phi(s_t, a_t) - \log Z
$$

**梯度**：

$$
\nabla_w \mathcal{L} = \mathbb{E}_{\tau \sim \mathcal{D}} \left[ \sum_{t} \gamma^t \phi(s_t, a_t) \right] - \mathbb{E}_{\tau \sim P(\tau|w)} \left[ \sum_{t} \gamma^t \phi(s_t, a_t) \right]
$$

即：**专家特征期望 - 模型特征期望**。

**数值示例**：3 状态的链式 MDP，专家演示 10 条轨迹。

| 轨迹编号 | 路径 | 状态序列 | 累计 $\sum \gamma^t \phi$ |
|----------|------|---------|-------------------------|
| 1 | S1→S2→S3→目标 | [0,1,2,3] | [0, 0.9, 1.62, 2.43] |
| 2 | S1→S2→S3→目标 | [0,1,2,3] | [0, 0.9, 1.62, 2.43] |
| 3 | S1→S2→S3→目标 | [0,1,2,3] | [0, 0.9, 1.62, 2.43] |
| ... | ... | ... | ... |

专家平均特征期望 $\mu_E = [0, 0.9, 1.62, 2.43]$。

假设初始权重 $w = [0.1, 0.1, 0.1, 0.5]$，则每条轨迹的奖励累积为：

| 轨迹 | 奖励总和 $\sum w^T \phi$ | $\exp(\text{奖励})$ | 概率 |
|------|------------------------|-------------------|------|
| S1→S2→S3→目标 | 0.1×0 + 0.1×0.9 + 0.1×1.62 + 0.5×2.43 = 1.467 | 4.335 | 0.43 |
| S1→S3（捷径） | 0.1×0 + 0.5×2.43 = 1.215 | 3.371 | 0.33 |
| S1→S2→S1→S2→S3→目标 | 0.1×0 + 0.1×0.9 + ... = 2.183 | 8.869 | 0.24 |

梯度更新后，权重 $w$ 会调整使得模型分布更接近专家分布。

### 最大熵 IRL 的算法流程

```
算法：最大熵逆强化学习 (MaxEnt IRL)
输入：专家演示轨迹 D，特征函数 φ，MDP 无奖励 (S, A, T, γ)
输出：奖励权重 w

1. 计算专家特征期望 μ_E = E_D[Σ γ^t φ(s_t)]
2. 初始化 w = 0
3. 重复直到收敛：
   a. 使用当前 w 构建奖励函数 R(s) = w^T φ(s)
   b. 在 MDP\{R} 中计算最优策略 π(s,a)
   c. 使用 Soft Value Iteration 计算策略下的状态访问频率 D(s)
   d. 计算模型特征期望 μ_model = Σ_s D(s) φ(s)
   e. 计算梯度：∇L = μ_E - μ_model
   f. 更新权重：w ← w + α · ∇L
4. 返回 w
```

**Soft Value Iteration 计算**：

$$
V_{\text{soft}}(s) = \log \sum_{a \in \mathcal{A}} \exp\left( Q(s, a) \right)
$$

$$
Q(s, a) = R(s, a) + \gamma \sum_{s'} T(s' | s, a) V_{\text{soft}}(s')
$$

### 贝叶斯逆强化学习（Bayesian IRL）

Ramanurti 和 Russell (2006) 提出了贝叶斯 IRL 方法，通过**后验概率分布**而非点估计来处理奖励函数的歧义性。

**贝叶斯框架**：

$$
P(R | \mathcal{D}) \propto P(\mathcal{D} | R) P(R)
$$

其中 $P(R)$ 是先验分布（表示对奖励函数的先验知识），$P(\mathcal{D}|R)$ 是似然（专家演示在奖励函数 $R$ 下的概率）。

**似然函数**：

$$
P(\mathcal{D} | R) = \sum_{\pi} P(\mathcal{D} | \pi) P(\pi | R)
$$

在实践中通常假设专家策略 $\pi_E$ 是 $\varepsilon$-最优的：

$$
P(a | s, R) = \begin{cases}
1 - \varepsilon & \text{如果 } a = a^* \\
\frac{\varepsilon}{|\mathcal{A}| - 1} & \text{其他}
\end{cases}
$$

其中 $a^* = \arg\max_a Q^*(s,a)$。

**采样方法**：使用 MCMC（马尔可夫链蒙特卡洛方法）从后验分布中采样：

```
1. 初始化奖励函数 R₀
2. 对于 t = 1, 2, ..., T:
   a. 从提议分布 q(R' | R_{t-1}) 采样候选 R'
   b. 计算接受率 α = min(1, P(R'|D)·q(R_{t-1}|R') / (P(R_{t-1}|D)·q(R'|R_{t-1})))
   c. 以概率 α 接受 R'，否则保持 R_{t-1}
3. 丢弃开始的 burn-in 样本，用剩余的样本估计后验分布
```

### 生成式对抗模仿学习（GAIL）

Ho 和 Ermon (2016) 将生成式对抗网络（GAN）引入 IRL，提出了 GAIL（Generative Adversarial Imitation Learning）。

**核心架构**：

```
          ┌──────────────┐
          │   专家轨迹    │
          │    (真实)     │
          └──────┬───────┘
                 │
    ┌────────────┼────────────┐
    │            ▼            │
    │    ┌──────────────┐    │
    │    │  判别器 D    │    │
    │    │ D(s,a) ∈[0,1]│    │
    │    └──────┬───────┘    │
    │           │ 奖励信号    │
    │           ▼            │
    │    ┌──────────────┐    │
    │    │  生成器 π    │    │
    │    │ (学到的策略)  │    │
    │    └──────┬───────┘    │
    │           │            │
    │           ▼            │
    │    ┌──────────────┐    │
    │    │  生成轨迹    │    │
    │    └──────────────┘    │
    └────────────────────────┘
```

**优化目标**：

$$
\min_{\pi} \max_{D} \; \mathbb{E}_{\tau \sim \pi_E}[\log D(s,a)] + \mathbb{E}_{\tau \sim \pi}[\log(1 - D(s,a))] - \lambda H(\pi)
$$

其中 $H(\pi)$ 是策略的熵正则项。

**GAIL 与 IRL 的关系**：GAIL 隐含地学到了一个奖励函数 $R(s,a) = -\log D(s,a)$（或 $\log D(s,a) - \log(1 - D(s,a))$），等同于最大熵 IRL 框架的实例化。

**数值对比**：

| 指标 | 行为克隆 (BC) | GAIL | 最大熵 IRL |
|------|-------------|------|-----------|
| 专家轨迹需求 | 少量即可 | 需要较多 | 中等数量 |
| 分布偏移处理 | ❌ 严重 | ✅ 自适应 | ✅ 较好 |
| 奖励函数输出 | ❌ 无 | ✅ 隐含 | ✅ 显式 |
| 计算复杂度 | $\mathcal{O}(N)$ | $\mathcal{O}(N \times K)$ | $\mathcal{O}(N \times S \times A)$ |
| 高维状态表现 | ❌ 差 | ✅ 强 | ❌ 弱 |

**实验数据**（Ho & Ermon, 2016，MuJoCo 环境）：

| 环境 | 行为克隆 | GAIL | 最大熵 IRL | 专家水平 |
|------|---------|------|-----------|---------|
| Hopper-v1 | 1894 | 3234 | 1798 | 3567 |
| Walker2d-v1 | 189 | 2738 | 942 | 3997 |
| HalfCheetah-v1 | 1143 | 3264 | 1556 | 4663 |
| Ant-v1 | 1084 | 2078 | 1012 | 3821 |

## IRL 算法对比分析

### 算法特性对比

| 特性 | 最大边际 IRL | 最大熵 IRL | 贝叶斯 IRL | GAIL |
|------|------------|-----------|-----------|------|
| 奖励函数形式 | 线性 | 线性 | 任意 | 非线性（神经网络） |
| 歧义性处理 | 最大化边际 | 最大化熵 | 后验分布 | 对抗训练 |
| 演示要求 | 最优 | 次优也可 | 次优也可 | 次优也可 |
| 扩展性 | $\mathcal{O}(S \cdot A)$ | $\mathcal{O}(S \cdot A)$ | $\mathcal{O}(S^2)$ | $\mathcal{O}(N)$ |
| 奖赏可解释性 | 高 | 高 | 高 | 低 |
| 典型应用 | 网格世界 | 路径规划 | 认知建模 | 机器人控制 |

### 收敛性与稳定性

| 算法 | 收敛保证 | 收敛速度 | 对初始化敏感度 |
|------|---------|---------|--------------|
| 最大边际 IRL | ✅ 线性规划有保证 | 快 | 不敏感 |
| 最大熵 IRL | ✅ 凸优化保证 | 中 | 适中 |
| 贝叶斯 IRL | ❌ MCMC 无保证 | 慢 | 敏感 |
| GAIL | ❌ GAN 训练不稳定 | 中 | 敏感 |

## IRL 的挑战与局限性

### 计算复杂度

IRL 的每次迭代都需要求解一次完整的 MDP（前向问题），这在状态空间较大时计算代价极高。

| 状态空间大小 | 单次 MDP 求解 | IRL 迭代次数 | 总复杂度 |
|-------------|-------------|-------------|---------|
| $10^3$ | $\mathcal{O}(10^5)$ | 100 | $\mathcal{O}(10^7)$ |
| $10^6$ | $\mathcal{O}(10^9)$ | 1000 | $\mathcal{O}(10^{12})$ |
| 连续空间 | 需近似方法 | 1000+ | 极高 |

### 歧义性与非唯一性

IRL 的核心数学困境可以总结为：**奖励函数空间 $\mathcal{R}$ 到策略空间 $\Pi$ 的映射是多对一的**。

```
        R₁ ───┐
        R₂ ───┤
        R₃ ───┼──→ π*
        R₄ ───┤
        R₅ ───┘
        
        多个奖励函数 → 同一最优策略
```

这意味着，仅从策略行为无法唯一确定奖励函数。

### 专家次优性问题

现实中的专家演示往往不是完全最优的，这给 IRL 带来了额外挑战：

| 专家质量 | 行为特点 | IRL 效果 |
|---------|---------|---------|
| 完美最优 | 始终选择最佳动作 | ✅ 理论保证 |
| 近最优 (ε-贪心) | 大部分时间最优，偶尔失误 | ✅ 鲁棒 |
| 次优但一致 | 有系统性偏差 | ⚠️ 学到错误奖励 |
| 噪声专家 | 行为随机性大 | ⚠️ 需大量数据 |
| 非专家 | 完全是随机的 | ❌ 无法推断 |

## 代码实现

### 网格世界上的最大熵 IRL 实现

```python
import numpy as np

class MaxEntIRL:
    """基于网格世界的最大熵逆强化学习"""
    
    def __init__(self, n_states, n_actions, transition_matrix, gamma=0.9):
        """
        参数:
            n_states: 状态数量
            n_actions: 动作数量
            transition_matrix: 形状 (n_states, n_actions, n_states)
            gamma: 折扣因子
        """
        self.n_states = n_states
        self.n_actions = n_actions
        self.T = transition_matrix  # P(s' | s, a)
        self.gamma = gamma
    
    def soft_value_iteration(self, reward, n_iter=100, tol=1e-6):
        """软值迭代：计算 Boltzmann 理性下的状态-动作值"""
        V = np.zeros(self.n_states)
        
        for i in range(n_iter):
            V_old = V.copy()
            Q = np.zeros((self.n_states, self.n_actions))
            
            for s in range(self.n_states):
                for a in range(self.n_actions):
                    # Q(s,a) = R(s,a) + γ * Σ P(s'|s,a) * V(s')
                    Q[s, a] = reward[s, a] + self.gamma * np.dot(self.T[s, a], V)
            
            # Soft Bellman update: V(s) = log(Σ_a exp(Q(s,a)))
            for s in range(self.n_states):
                max_q = np.max(Q[s])
                V[s] = max_q + np.log(np.sum(np.exp(Q[s] - max_q)))
            
            if np.max(np.abs(V - V_old)) < tol:
                break
        
        # 计算最优策略
        policy = np.zeros((self.n_states, self.n_actions))
        for s in range(self.n_states):
            max_q = np.max(Q[s])
            exp_q = np.exp(Q[s] - max_q)
            policy[s] = exp_q / np.sum(exp_q)
        
        return policy, Q, V
    
    def compute_state_visitation(self, policy, start_dist=None, n_steps=100):
        """计算状态访问频率"""
        if start_dist is None:
            start_dist = np.ones(self.n_states) / self.n_states
        
        # 初始化访问频率
        visit = np.zeros(self.n_states)
        current = start_dist.copy()
        
        for t in range(n_steps):
            visit += current * (self.gamma ** t)
            next_dist = np.zeros(self.n_states)
            
            for s in range(self.n_states):
                for a in range(self.n_actions):
                    next_dist += current[s] * policy[s, a] * self.T[s, a]
            
            current = next_dist
        
        # 归一化
        visit /= np.sum(visit) + 1e-10
        return visit
    
    def fit(self, expert_demonstrations, feature_matrix, n_iter=200, lr=0.01):
        """
        训练最大熵 IRL
        
        参数:
            expert_demonstrations: 专家轨迹列表，每条轨迹是 (states, actions) 元组
            feature_matrix: 形状 (n_states, n_features)
            n_iter: 迭代次数
            lr: 学习率
        """
        n_features = feature_matrix.shape[1]
        
        # 步骤1：计算专家特征期望
        expert_feature_expectation = np.zeros(n_features)
        total_steps = 0
        
        for states, actions in expert_demonstrations:
            disc = 1.0
            for s in states:
                expert_feature_expectation += disc * feature_matrix[s]
                disc *= self.gamma
            total_steps += len(states)
        
        expert_feature_expectation /= len(expert_demonstrations)
        
        # 步骤2：梯度下降优化奖励权重
        w = np.zeros(n_features)
        loss_history = []
        
        for iteration in range(n_iter):
            # a. 构建奖励函数
            reward = np.zeros((self.n_states, 1))
            for s in range(self.n_states):
                reward[s, 0] = np.dot(w, feature_matrix[s])
            # 复制到所有动作
            reward = np.tile(reward, (1, self.n_actions))
            
            # b. 计算当前策略
            policy, Q, V = self.soft_value_iteration(reward)
            
            # c. 计算模型状态访问频率
            visit = self.compute_state_visitation(policy)
            
            # d. 计算模型特征期望
            model_feature_expectation = np.zeros(n_features)
            for s in range(self.n_states):
                model_feature_expectation += visit[s] * feature_matrix[s]
            
            # e. 计算损失和梯度
            grad = expert_feature_expectation - model_feature_expectation
            loss = np.linalg.norm(grad)
            loss_history.append(loss)
            
            # f. 更新权重
            w += lr * grad
            
            if iteration % 50 == 0:
                print(f"Iteration {iteration}: loss = {loss:.6f}")
        
        self.w = w
        self.loss_history = loss_history
        return w


# 使用示例：2×2 网格世界
def create_gridworld():
    """创建 4 状态（2×2）网格世界"""
    n_states = 4
    n_actions = 4  # 上, 下, 左, 右
    T = np.zeros((n_states, n_actions, n_states))
    
    # 状态布局：
    # [0] [1]
    # [2] [3]
    
    for s in range(n_states):
        for a in range(n_actions):
            # 默认：执行动作，按确定性转移
            if a == 0:  # 上
                if s in [2, 3]:  # 底行 → 顶行
                    T[s, a, s - 2] = 1.0
                else:  # 已经在顶行 → 不动
                    T[s, a, s] = 1.0
            elif a == 1:  # 下
                if s in [0, 1]:  # 顶行 → 底行
                    T[s, a, s + 2] = 1.0
                else:  # 已经在底行 → 不动
                    T[s, a, s] = 1.0
            elif a == 2:  # 左
                if s in [1, 3]:  # 右列 → 左列
                    T[s, a, s - 1] = 1.0
                else:  # 已经在左列 → 不动
                    T[s, a, s] = 1.0
            elif a == 3:  # 右
                if s in [0, 2]:  # 左列 → 右列
                    T[s, a, s + 1] = 1.0
                else:  # 已经在右列 → 不动
                    T[s, a, s] = 1.0
    
    return T

# 示例运行
T = create_gridworld()
irl = MaxEntIRL(n_states=4, n_actions=4, transition_matrix=T, gamma=0.9)

# 特征矩阵：状态的位置坐标
feature_matrix = np.array([
    [0, 0],  # 状态0: (0,0)
    [0, 1],  # 状态1: (0,1)
    [1, 0],  # 状态2: (1,0)
    [1, 1],  # 状态3: (1,1) -> 目标
])

# 生成人工专家轨迹（目标在状态3）
expert_trajs = [
    (np.array([0, 0, 1, 3]), np.array([3, 3, 1])),  # S0→S1→S3
    (np.array([2, 2, 0, 1, 3]), np.array([0, 3, 3, 1])),  # S2→S0→S1→S3
    (np.array([1, 3]), np.array([3, 1])),  # S1→S3
]

print("训练最大熵 IRL...")
w = irl.fit(expert_trajs, feature_matrix, n_iter=200, lr=0.01)
print(f"\n学到的奖励权重: w = {w}")
print(f"各状态的奖励值 R(s) = w·φ(s):")
for s in range(4):
    r = np.dot(w, feature_matrix[s])
    print(f"  状态 {s} (坐标 {feature_matrix[s]}): R = {r:.4f}")
```

### GAIL 简化实现

```python
import torch
import torch.nn as nn
import torch.optim as optim

class PolicyNetwork(nn.Module):
    """策略网络（生成器）"""
    def __init__(self, state_dim, action_dim, hidden_dim=64):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(state_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, action_dim),
            nn.Softmax(dim=-1)
        )
    
    def forward(self, state):
        return self.net(state)

class Discriminator(nn.Module):
    """判别网络：区分为专家还是学到的策略"""
    def __init__(self, state_dim, action_dim, hidden_dim=64):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(state_dim + action_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, 1),
            nn.Sigmoid()
        )
    
    def forward(self, state, action):
        x = torch.cat([state, action], dim=-1)
        return self.net(x)

def train_gail(expert_states, expert_actions, state_dim, action_dim, 
               env_step_fn, n_epochs=1000, batch_size=64):
    """
    GAIL 训练函数
    
    参数:
        expert_states: 专家状态 numpy 数组
        expert_actions: 专家动作 numpy 数组（one-hot）
        env_step_fn: 环境交互函数 fn(state, action) -> next_state
        n_epochs: 训练轮数
        batch_size: 批大小
    """
    device = 'cuda' if torch.cuda.is_available() else 'cpu'
    
    policy = PolicyNetwork(state_dim, action_dim).to(device)
    discriminator = Discriminator(state_dim, action_dim).to(device)
    
    policy_optimizer = optim.Adam(policy.parameters(), lr=3e-4)
    disc_optimizer = optim.Adam(discriminator.parameters(), lr=1e-3)
    
    # 转换为 torch tensor
    expert_states_t = torch.FloatTensor(expert_states).to(device)
    expert_actions_t = torch.FloatTensor(expert_actions).to(device)
    
    d_loss_history = []
    
    for epoch in range(n_epochs):
        # --- 更新判别器 ---
        # 从策略采样生成轨迹
        gen_states, gen_actions = [], []
        state = torch.FloatTensor([0]).to(device)  # 初始状态
        for _ in range(20):  # 采样 20 步
            with torch.no_grad():
                action_probs = policy(state)
                action = torch.multinomial(action_probs, 1)
                one_hot_action = torch.zeros(action_dim).to(device)
                one_hot_action[action.item()] = 1.0
            
            gen_states.append(state.cpu().numpy()[0])
            gen_actions.append(one_hot_action.cpu().numpy())
            
            # 与环境交互
            next_state = env_step_fn(state.cpu().numpy()[0], action.item())
            state = torch.FloatTensor([next_state]).to(device)
        
        gen_states_t = torch.FloatTensor(np.array(gen_states)).to(device)
        gen_actions_t = torch.FloatTensor(np.array(gen_actions)).to(device)
        
        # 判别器损失：BCE 损失
        d_expert = discriminator(expert_states_t, expert_actions_t)
        d_gen = discriminator(gen_states_t, gen_actions_t)
        
        d_loss = -torch.mean(torch.log(d_expert + 1e-8) + torch.log(1 - d_gen + 1e-8))
        
        disc_optimizer.zero_grad()
        d_loss.backward()
        disc_optimizer.step()
        
        # --- 更新策略 ---
        # 使用判别器的输出作为奖励信号
        d_gen = discriminator(gen_states_t, gen_actions_t)
        # 奖励 = -log(1 - D(s,a)) 或 log D(s,a)
        reward = -torch.log(1 - d_gen + 1e-8)
        
        # 策略梯度更新（简化）
        policy_loss = -torch.mean(reward)
        
        policy_optimizer.zero_grad()
        policy_loss.backward()
        policy_optimizer.step()
        
        d_loss_history.append(d_loss.item())
        
        if epoch % 100 == 0:
            disc_acc = (torch.mean((d_expert > 0.5).float()).item() + 
                       torch.mean((d_gen < 0.5).float()).item()) / 2
            print(f"Epoch {epoch}: D_loss={d_loss.item():.4f}, D_acc={disc_acc:.3f}")
    
    return policy, discriminator, d_loss_history
```

## IRL 与相关领域的交叉

### IRL vs 行为克隆 (BC)

行为克隆通过监督学习直接学习从状态到动作的映射：

$$
\pi_{\text{BC}}(a|s) = \arg\max_{\pi} \sum_{(s,a) \in \mathcal{D}} \log \pi(a|s)
$$

| 对比维度 | 行为克隆 (BC) | 逆强化学习 (IRL) |
|---------|-------------|----------------|
| 学习目标 | 模仿专家动作 | 推断专家目标 |
| 泛化能力 | 受限于演示分布 | 可泛化到新任务 |
| 分布漂移 | ❌ 严重（累积误差） | ✅ 鲁棒 |
| 奖励需求 | ❌ 不需要 | ✅ 输出可解释的奖励 |
| 计算效率 | 高（一次训练） | 低（多次 MDP 求解） |
| 组合迁移 | ❌ 不能 | ✅ 奖励可组合 |

**分布漂移的数值分析**：

假设一个 $n$ 步决策过程，每步 BC 策略的错误率为 $\varepsilon$。经过 $n$ 步后，累计误差：

| 步数 $n$ | BC 累计误差 $1-(1-\varepsilon)^n$ ($\varepsilon=0.1$) | IRL 累计误差 |
|----------|-----------------------------------------------------|-------------|
| 1 | 0.10 | ~0.10 |
| 5 | 0.41 | ~0.12 |
| 10 | 0.65 | ~0.13 |
| 50 | 0.995 | ~0.15 |

IRL 由于学到了底层奖励函数，策略在未见过的状态下仍能做出合理决策。

### IRL vs 模仿学习

模仿学习是 IRL 的上位概念。两者关系如下：

```
                ┌─────────────────────────────────────┐
                │           模仿学习                  │
                │    Learning from Demonstration      │
                ├─────────────────────────────────────┤
                │  ┌─────────┐   ┌──────────────────┐  │
                │  │   BC   │   │   IRL → RL       │  │
                │  │ 行为克隆 │   │ 逆强化学习→前向RL │  │
                │  └─────────┘   └──────────────────┘  │
                │  ┌──────────────────────────────────┐ │
                │  │  GAIL (IRL + GAN)               │ │
                │  └──────────────────────────────────┘ │
                │  ┌──────────────────────────────────┐ │
                │  │  ​One-shot / Few-shot 模仿学习    │ │
                │  └──────────────────────────────────┘ │
                └─────────────────────────────────────┘
```

### IRL vs 离线强化学习

| 维度 | 逆强化学习 (IRL) | 离线强化学习 (Offline RL) |
|------|-----------------|-------------------------|
| 数据 | 专家演示（也可以次优） | 任意历史数据（可混合） |
| 输出 | 奖励函数 | 策略或 Q 函数 |
| 对数据质量要求 | 较高（需合理行为） | 中等（需覆盖度） |
| 外推能力 | 可推断未见偏好 | 受限（分布外问题） |

## 实际应用案例分析

### 自动驾驶中的 IRL

**问题**：从人类驾驶数据中学习驾驶偏好。

自动驾驶的奖励函数通常包含多个相互冲突的目标：

$$
R_{\text{driving}} = w_1 \cdot R_{\text{safety}} + w_2 \cdot R_{\text{efficiency}} + w_3 \cdot R_{\text{comfort}} + w_4 \cdot R_{\text{legality}}
$$

| 子目标 | 度量方式 | 基于专家的典型权重 |
|--------|---------|-----------------|
| 安全性 | 碰撞概率、安全距离保持 | $w_1 = 0.5$ |
| 效率 | 到达时间、平均速度 | $w_2 = 0.3$ |
| 舒适度 | 加速度方差、方向盘平滑度 | $w_3 = 0.15$ |
| 合法性 | 限速遵守、车道保持 | $w_4 = 0.05$ |

**研究成果**：Ziebart 等人 (2008) 将最大熵 IRL 应用于驾驶路线预测，使用 25 维特征（包括道路类型、交叉口密度、速度限制等），成功预测了 90% 以上的驾驶路线选择。

### 机器人操作中的 IRL

**问题**：从人类示范中学到复杂的机器人操作技能。

| 操作任务 | 专家演示方式 | 学习的奖励函数特征 | 成功率 |
|---------|-------------|-----------------|-------|
| 抓取杯子 | 操作器遥操作 | 接近杯口、握力适中 | 78% |
| 拧瓶盖 | 人类演示 | 旋转扭矩、卡扣对齐 | 65% |
| 叠衣物 | 人示范+视频 | 折叠对称性、纹理对齐 | 72% |
| 倒水 | 动觉教学 | 杯嘴角度、液面高度 | 70% |

### 游戏 AI 中的 IRL

**围棋**：AlphaGo 的初始策略网络是通过监督学习从人类棋谱中学到的，本质上是一种 IRL 的变体。学到的策略（价值判断）隐含了人类棋手的奖励函数。

**Atari 游戏**：从人类玩家回放中学习 IRL，推断出人类的游戏目标：

| 游戏 | 人类推断的奖励函数 | AI 学到的策略表现 |
|------|------------------|-----------------|
| Seaquest | 救潜水员 + 击沉敌舰 | 比原始分数奖励策略好 30% |
| Enduro | 保持高排名 + 避免碰撞 | 达到专业人类水平 |
| Ms. Pac-Man | 吃豆子 + 躲避鬼魂 + 吃大力丸 | 超越 DQN 原始设定 |

## 未来方向与开放问题

### 当前热点研究方向

| 研究方向 | 核心问题 | 代表性工作 |
|---------|---------|-----------|
| 深度 IRL | 如何在深度网络中实现 IRL | Fu et al. (2018) - AIRL |
| 多模态 IRL | 多个专家的多种行为模式 | Choi et al. (2012) |
| 交互式 IRL | 允许向专家主动提问 | Laskey et al. (2017) |
| 多任务 IRL | 从多个任务中学习共享奖励结构 | Xu et al. (2019) |
| 安全 IRL | 学习满足安全约束的奖励 | Malik et al. (2021) |

### 开放挑战

1. **可扩展性**：当前 IRL 方法在高维连续状态空间中仍面临巨大计算挑战
2. **歧义性量化**：如何有效量化奖励函数推断的不确定性
3. **因果推断**：将 IRL 与因果推理结合，从"相关性"走向"因果性"
4. **终身学习**：持续从新观测中更新奖励函数而不遗忘
5. **人机对齐**：确保学到的奖励函数真正反映人类的深层偏好

### 与 AI 安全的关联

IRL 在 AI 安全中扮演重要角色，特别是在**价值对齐问题**（value alignment problem）中：

> **价值对齐问题**：如何确保 AI 系统的目标与人类的真实价值观一致？

与手动设定奖励函数相比，IRL 通过观察人类行为来推断奖励，能够规避许多奖励错误指定（reward misspecification）问题：

| 奖励错误指定类型 | 手动设定 | IRL 推断 |
|----------------|---------|---------|
| 奖励黑客（Reward Hacking） | ❌ 高概率 | ✅ 较低概率 |
| 目标错位（Goal Misgeneralization） | ❌ 常见 | ✅ 较好 |
| 代理目标（Proxy Goal） | ❌ 严重 | ⚠️ 取决于专家质量 |
| 奖励稀疏性 | ❌ 需手工设计 | ✅ 自动学习 |

## 参考文献

1. Ng, A. Y., & Russell, S. (2000). Algorithms for inverse reinforcement learning. *ICML 2000*.
2. Abbeel, P., & Ng, A. Y. (2004). Apprenticeship learning via inverse reinforcement learning. *ICML 2004*.
3. Ziebart, B. D., Maas, A. L., Bagnell, J. A., & Dey, A. K. (2008). Maximum entropy inverse reinforcement learning. *AAAI 2008*.
4. Ramamurti, D., & Russell, S. (2006). Bayesian inverse reinforcement learning. *UAI 2006*.
5. Ho, J., & Ermon, S. (2016). Generative adversarial imitation learning. *NeurIPS 2016*.
6. Finn, C., Levine, S., & Abbeel, P. (2016). Guided cost learning: Deep inverse optimal control via policy optimization. *ICML 2016*.
7. Fu, J., Luo, K., & Levine, S. (2018). Learning robust rewards with adversarial inverse reinforcement learning. *ICLR 2018*.
8. Arora, S., & Doshi, P. (2021). A survey of inverse reinforcement learning: Challenges, methods and progress. *Artificial Intelligence*, 297, 103500.
9. Ziebart, B. D. (2010). Modeling purposeful adaptive behavior with the principle of maximum causal entropy. *PhD Thesis, CMU*.
10. Laskey, M., et al. (2017). Shir: A novel algorithm for human-in-the-loop inverse reinforcement learning. *IROS 2017*.

## 相关页面

- [强化学习知识库](/zh/rl/index)
- [模仿学习](/zh/rl/imitation-learning)
- [策略梯度方法](/zh/rl/policy-gradient)
- [探索与利用](/zh/rl/exploration)
- [基于模型的强化学习](/zh/rl/model-based)

