---
title: "多智能体强化学习：从独立学习到协同决策的完整框架"
path: "ai/rl/multi-agent"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:45.424Z"
---
# 多智能体强化学习：从独立学习到协同决策的完整框架

多智能体强化学习（Multi-Agent Reinforcement Learning, MARL）是强化学习领域中一个极具挑战又充满应用价值的研究方向。与单智能体 RL 在独立环境中学习不同，MARL 研究的是**多个智能体在共享环境中同时学习、相互作用和协同决策**的问题。每个智能体的决策不仅影响自身的收益，也改变其他智能体的状态和收益函数，这使得环境不再是"平稳的"（non-stationary），从根本上改变了学习问题的性质。

**核心问题**：在包含 $N$ 个智能体的环境中，每个智能体 $i$ 通过与环境和其他智能体的交互，学习一个策略 $\pi_i: \mathcal{O}_i \to \mathcal{A}_i$，使得在联合策略 $(\pi_1, \dots, \pi_N)$ 下，自身的累积折扣奖励 $\mathbb{E}\left[\sum_{t=0}^{\infty} \gamma^t r_i^t\right]$ 最大化（或在合作场景下，最大化团队总收益）。

## MARL 的独特挑战

### 非平稳性：MARL 与单智能体 RL 的根本区别

在单智能体 RL 中，状态转移函数 $P(s' | s, a)$ 在整个训练过程中是固定的。但在 MARL 中，对于智能体 $i$ 而言，其他智能体的策略 $\pi_{-i}$ 在持续变化，导致智能体 $i$ 感知到的转移概率：

$$
P_i(s' | s, a_i) = \sum_{a_{-i}} P(s' | s, a_i, a_{-i}) \cdot \pi_{-i}(a_{-i} | s)
$$

其中 $\pi_{-i}$ 代表除 $i$ 之外所有智能体的联合策略。由于 $\pi_{-i}$ 在学习过程中持续变化，$P_i(s' | s, a_i)$ 也是时变的。

**数值示例**：考虑一个简单的 2×2 网格世界，两个智能体争夺一个奖励位置。

| 时间步 | 智能体1策略 | 智能体2策略 | 智能体1去(1,1)的成功率 | 智能体1的期望收益 |
|--------|------------|------------|---------------------|----------------|
| t=0 | 随机探索 | 随机探索 | 25% | 0.25 |
| t=100 | 倾向于(1,1) | 随机探索 | 70% | 0.70 |
| t=500 | 倾向于(1,1) | 也倾向于(1,1) | 50%（碰撞竞争） | 0.40 |
| t=1000 | 学习避开(1,1) | 固守(1,1) | 10% | 0.10 |

> 智能体1在第500步后观测到"去(1,1)"的成功率从70%降到了50%，但这并不是环境本身变化了，而是因为智能体2改变了策略。这就是**非平稳性**——智能体的马尔可夫决策过程因其他智能体的学习而动态变化。

### 部分可观测性

在许多 MARL 场景中，智能体无法观测到环境的全局状态或其他智能体的完整信息。这形成**部分可观测马尔可夫博弈**（Partially Observable Markov Game, POMG），每个智能体只有局部观测 $o_i = \Omega_i(s)$。

### 信用分配问题（Credit Assignment）

在合作场景中，所有智能体共享一个团队奖励 $R_{\text{team}}$。问题是：如何判断每个智能体的个体贡献？

**数值示例**：两支机器人足球队，最终比分 3:1 获胜（团队奖励 +100）。

| 智能体 | 行为 | 对团队奖励的贡献 | 挑战 |
|-------|------|----------------|------|
| 前锋A | 射入2球 | 关键贡献 | 有人说是他的跑位拉开防守 |
| 中场B | 2次助攻 | 重要贡献 | 但没有直接得分 |
| 后卫C | 成功防守8次 | 防守贡献 | 没有他的防守比分可能是3:3 |
| 守门员D | 扑出3次必进球 | 关键贡献 | 当被进球时仍被扣分？ |
| 全体 | - | 团队奖励+100 | 如何公平分配这+100？ |

**维数灾难（Scalability）**：联合动作空间随智能体数量呈指数级增长。如果有 $N$ 个智能体，每个有 $|\mathcal{A}|$ 个动作，则联合动作空间大小为 $|\mathcal{A}|^N$。

## 数学形式化：马尔可夫博弈

### 定义

马尔可夫博弈（Markov Game），也称为**随机博弈**（Stochastic Game），是 MARL 的标准数学框架。一个 $N$ 智能体的马尔可夫博弈由元组 $(\mathcal{S}, \mathcal{A}_1, \dots, \mathcal{A}_N, P, r_1, \dots, r_N, \gamma)$ 定义：

- $\mathcal{S}$：有限状态空间
- $\mathcal{A}_i$：智能体 $i$ 的动作空间，联合动作空间 $\mathcal{A} = \mathcal{A}_1 \times \dots \times \mathcal{A}_N$
- $P: \mathcal{S} \times \mathcal{A} \to \Delta(\mathcal{S})$：状态转移概率函数
- $r_i: \mathcal{S} \times \mathcal{A} \to \mathbb{R}$：智能体 $i$ 的奖励函数
- $\gamma \in [0,1)$：折扣因子

智能体 $i$ 的目标是最大化其期望累积折扣奖励：

$$
J_i(\pi_1, \dots, \pi_N) = \mathbb{E}_{a_t \sim \pi(\cdot | s_t), s_{t+1} \sim P(\cdot | s_t, a_t)}\left[\sum_{t=0}^{\infty} \gamma^t r_i(s_t, a_t)\right]
$$

其中 $a_t = (a_{1,t}, \dots, a_{N,t})$ 是联合动作，$\pi(a|s) = \prod_{i=1}^N \pi_i(a_i|s)$ 是联合策略。

### 马尔可夫博弈 vs. 单智能体 MDP

| 维度 | 单智能体 MDP | 马尔可夫博弈 |
|------|-------------|-------------|
| 智能体数量 | 1 | $N \geq 2$ |
| 动作空间 | $\mathcal{A}$ | $\mathcal{A}_1 \times \dots \times \mathcal{A}_N$ |
| 奖励函数 | 单一 $R(s,a)$ | 每个智能体独立的 $r_i(s, a_1, \dots, a_N)$ |
| 解决方案概念 | 最优策略 $\pi^*$ | 纳什均衡、相关均衡等 |
| 环境稳定性 | 平稳 | 非平稳（策略依赖） |

## MARL 的分类体系

### 按智能体关系分类

| 类别 | 奖励结构 | 均衡概念 | 代表算法 | 典型场景 |
|------|---------|---------|---------|---------|
| **完全合作** | $r_1 = r_2 = \dots = r_N = R_{\text{team}}$ | 最优联合策略 | VDN, QMIX, COMA, MAPPO | 多机器人协作、自动驾驶车队 |
| **完全竞争** | $r_1 = -r_2$ (二人零和) | 纳什均衡（极大极小值） | Minimax-Q, NFSP | 棋类博弈（围棋、国际象棋） |
| **混合/一般和** | 任意 $r_i$ | 纳什均衡/相关均衡 | MADDPG, PSRO | 扑克、拍卖、经济模拟 |

### 按学习范式分类

```
                    MARL 算法分类
                         │
        ┌────────────────┼────────────────┐
        │                │                │
    独立学习        集中训练分散执行    集中学习
        │                │                │
   ┌────┴────┐     ┌────┴────┐          │
   │        │     │         │           │
  IQL     IAC    CTDE      CCTC        MFC
                 │         │
           ┌─────┼──┐      │
           │     │  │      │
          VDN  QMIX  │    MADDPG
                    COMA
```

## 完全合作 MARL 与值函数分解

### 问题设定

在完全合作设定下，所有智能体共享相同的奖励函数 $R_{\text{team}}(s, a_1, \dots, a_N)$。目标是学习一个联合策略 $\pi_{\text{joint}}$ 最大化：

$$
J(\pi_{\text{joint}}) = \mathbb{E}\left[\sum_{t=0}^{\infty} \gamma^t R_{\text{team}}(s_t, a_t)\right]
$$

核心挑战是**信用分配**——如何从全局奖励中推断每个智能体的贡献。

### 独立 Q-Learning（IQL）

最朴素的方法：让每个智能体独立地学习自己的 Q 函数 $Q_i(o_i, a_i)$，忽略其他智能体的存在。

**更新规则**（对智能体 $i$）：

$$
Q_i(o_i, a_i) \leftarrow Q_i(o_i, a_i) + \alpha\left[r_i + \gamma \max_{a_i'} Q_i(o_i', a_i') - Q_i(o_i, a_i)\right]
$$

其中 $o_i$ 是智能体 $i$ 的局部观测，$r_i$ 是接收到的奖励。

**IQL 的严重问题**：

由于每个智能体忽视其他智能体的策略变化，它的经验 $(\text{state}, \text{action}, \text{reward}, \text{next\_state})$ 不满足独立同分布假设。类比：一个大厨在做菜时，厨房里突然来了9个厨师各自独立地决定要放什么调料。每个人都按照"我之前放盐味道还可以，那下次再多放点"的逻辑行事，最终的结果必定是一团糟。

**数值实验**：在 5×5 Gridworld 合作收集任务中，2个智能体需要收集散落的5个物品。

| 训练轮次 | IQL 团队得分 | IQL 探索熵 | 问题描述 |
|----------|------------|-----------|---------|
| 1K | 1.2 | 0.95 | 两个智能体都在随机探索 |
| 10K | 2.8 | 0.85 | 开始学会走向物品，但经常撞车 |
| 50K | 3.1 | 0.72 | 陷入局部最优——各自占领一个区域 |
| 100K | 3.0 | 0.68 | 无法突破——因为彼此策略变化导致 Q 值震荡 |
| 200K | 2.9 | 0.70 | Q 值发散，性能反而下降 |

### VDN：值函数分解网络

Value Decomposition Networks（VDN）通过将联合动作值函数分解为个体值函数的和来解决信用分配问题：

$$
Q_{\text{tot}}(s, a_1, \dots, a_N) = \sum_{i=1}^{N} Q_i(s, a_i)
$$

训练时，TD 误差基于全局 Q 值计算：

$$
\mathcal{L} = \mathbb{E}\left[\left(R_{\text{team}} + \gamma \max_{a'} Q_{\text{tot}}(s', a') - Q_{\text{tot}}(s, a)\right)^2\right]
$$

**局限性**：简单的加法分解假设智能体之间**互不影响**，这在实际场景中很少成立。比如两个机器人搬箱子，$\text{效率}_{\text{合作}} \neq \text{效率}_1 + \text{效率}_2$，因为合作产生了协同效应。

### QMIX：单调值函数分解

QMIX 放松了 VDN 的线性分解约束，使用一个混合网络（mixing network）来组合个体 Q 值：

$$
Q_{\text{tot}}(s, a_1, \dots, a_N) = f_{\text{mix}}\left(Q_1(s, a_1), \dots, Q_N(s, a_N)\right)
$$

**单调性约束**：混合网络的权重必须非负，确保：

$$
\frac{\partial Q_{\text{tot}}}{\partial Q_i} \geq 0, \quad \forall i
$$

这意味着无论其他智能体做什么，个体最优动作仍然是有利于全局的决策。

**QMIX 架构示意**：

```
               ┌──────────────┐
               │  Q_tot(s,a)  │
               └──────┬───────┘
                      │
               ┌──────┴───────┐
               │  Mixing Net  │
               │  (正权重 × 超网络) │
               └───┬───┬───┬──┘
                   │   │   │
              ┌────┴┐ ┌┴──┐ ┌┴───┐
              │ Q₁ │ │Q₂ │...│ Q_N│  ← 个体 Q 网络
              └──┬─┘ └┬──┘ └┬───┘
                 │    │     │
              o₁,a₁ o₂,a₂ o_N,a_N
```

**QMIX vs VDN 性能对比**（StarCraft II 微操环境 SMAC，2s3z 场景）：

| 训练步数 (K) | VDN 胜率 | QMIX 胜率 | QMIX 相对提升 |
|--------------|---------|-----------|-------------|
| 500K | 35% | 52% | +48.6% |
| 1000K | 58% | 76% | +31.0% |
| 1500K | 72% | 84% | +16.7% |
| 2000K | 78% | 91% | +16.7% |

数据来源：QMIX 原始论文（Rashid et al., 2018）

### COMA：反事实多智能体策略梯度

COMA（Counterfactual Multi-Agent Policy Gradients）从**反事实基线**的角度解决信用分配问题。

**核心公式**——智能体 $i$ 的优势函数：

$$
A_i(s, a) = Q(s, a) - \mathbb{E}_{a_i' \sim \pi_i(\cdot | s)}\left[Q(s, (a_i', a_{-i}))\right]
$$

其中 $a_{-i}$ 表示除 $i$ 外所有智能体的联合动作。

**数值示例**：2个智能体的搬箱任务。

| 联合动作 (a₁, a₂) | 团队奖励 |
|-----------------|---------|
| (push, push) | +10（合作成功） |
| (push, idle) | 0（半途而废） |
| (idle, push) | 0（半途而废） |
| (idle, idle) | -1（时间浪费） |

计算 $A_1(s, \text{push})$ 当联合动作为 (push, push)：

- $Q(s, (\text{push}, \text{push})) = 10$
- 智能体1的边际化期望：$\mathbb{E}_{a_1'}[Q(s, (a_1', \text{push}))] = \pi_1(\text{push}) \cdot 10 + \pi_1(\text{idle}) \cdot 0$
- 若 $\pi_1(\text{push}) = 0.6$，$\pi_1(\text{idle}) = 0.4$：
  - $A_1 = 10 - (0.6 \times 10 + 0.4 \times 0) = 10 - 6 = 4$

反之，计算 $A_2(s, \text{push})$ 当联合动作为 (push, push)：

- $Q(s, (\text{push}, \text{push})) = 10$
- 若 $\pi_2(\text{push}) = 0.7$，$\pi_2(\text{idle}) = 0.3$：
  - $A_2 = 10 - (0.7 \times 10 + 0.3 \times 0) = 10 - 7 = 3$

> 反事实优势告诉智能体1："你选择push，相比于你选择idle（保持另一智能体动作不变），净收益为4。"这消除了团队奖励中的协同耦合，准确反映了单智能体贡献。

## 混合场景与 MADDPG

### MADDPG 框架

MADDPG（Multi-Agent Deep Deterministic Policy Gradient）是目前最广泛使用的混合场景 MARL 算法之一。它的核心理念是**集中训练、分散执行**（Centralized Training with Decentralized Execution, CTDE）。

**架构**：训练时 Critic 可以访问所有智能体的观测和动作；执行时 Actor 只依赖局部观测。

$$Q_i^{\text{central}}(s, a_1, \dots, a_N) \quad \text{vs.} \quad \pi_i^{\text{local}}(o_i)$$

**Critic 更新**：

$$
\mathcal{L}(\phi_i) = \mathbb{E}\left[\left(r_i + \gamma Q_i^{\mu'}(\mathbf{o}', \pi_1^{\theta_1'}(o_1'), \dots, \pi_N^{\theta_N'}(o_N')) - Q_i^{\mu}(\mathbf{o}, a_1, \dots, a_N)\right)^2\right]
$$

**Actor 更新**（策略梯度）：

$$
\nabla_{\theta_i} J(\pi_i) = \mathbb{E}\left[\nabla_{\theta_i} \pi_i^{\theta_i}(a_i | o_i) \cdot \nabla_{a_i} Q_i^{\mu}(\mathbf{o}, a_1, \dots, a_N)\right]_{a_i = \pi_i(o_i)}
$$

### MADDPG 架构图

```
                    训练阶段（集中）
                    ┌──────────────────────────────┐
                    │          Critic i            │
                    │  Q( [o₁,o₂,...,o_N],         │
                    │      [a₁,a₂,...,a_N] )       │
                    └─────┬────────────┬───────────┘
                          │            │
              ┌───────────┴──┐  ┌──────┴───────────┐
         o₁──►│  Actor 1     │  │  Actor 2    ...  │◄──o_N
              │  π₁(o₁)→a₁   │  │  π_N(o_N)→a_N   │
              └──────────────┘  └──────────────────┘

                    执行阶段（分散）
              ┌──────────────┐  ┌──────────────────┐
         o₁──►│  Actor 1     │  │  Actor 2    ...  │◄──o_N
              │  a₁ = π₁(o₁) │  │  a_N = π_N(o_N) │
              └──────────────┘  └──────────────────┘
```

**MADDPG 在合作捕食任务中的性能**（3个捕食者追1个猎物，2D 连续空间）：

| 训练步数 (M) | MADDPG 捕获率 | 独立 DDPG 捕获率 | 随机策略捕获率 |
|-------------|-------------|-----------------|--------------|
| 0.5M | 28% | 15% | 8% |
| 1M | 52% | 22% | 8% |
| 2M | 74% | 31% | 8% |
| 5M | 91% | 42% | 8% |

> 集中 Critic 提供了全局视角，有效缓解了非平稳性问题；独立 DDPG 因为环境动态变化，性能明显受限。

## MAPPO：多智能体 PPO

MAPPO 将 PPO 算法扩展到多智能体场景，是一种简单但高效的 CTDE 算法。

**算法流程**：

1. 每个智能体 $i$ 有 Actor $\pi_{\theta_i}$ 和 Critic $V_{\phi_i}$
2. **Critic 使用全局信息**（集中训练）
3. **Actor 使用局部观测**（分散执行）
4. **PPO 裁剪目标**：

$$
\mathcal{L}_{\text{CLIP}}(\theta_i) = \mathbb{E}\left[\min\left(\frac{\pi_{\theta_i}(a_i|o_i)}{\pi_{\theta_i^{\text{old}}}(a_i|o_i)} A_i^{\text{GAE}}, \text{clip}\left(\frac{\pi_{\theta_i}(a_i|o_i)}{\pi_{\theta_i^{\text{old}}}(a_i|o_i)}, 1-\epsilon, 1+\epsilon\right) A_i^{\text{GAE}}\right)\right]
$$

**MAPPO vs 其他算法**（SMAC 1c3s5z 场景）：

| 算法 | 胜率 | 训练步数 |
|------|------|---------|
| QMIX | 87% | 2M |
| MAPPO（全局状态） | 93% | 1.5M |
| MAPPO（仅观测） | 81% | 2M |
| IQL | 32% | 3M |
| VDN | 76% | 2M |

数据来源：MAPPO 原始论文（Yu et al., 2021）

## MARL 评估方法

### 常用基准环境

| 环境 | 类型 | 智能体数量 | 动作空间 | 特点 |
|------|------|-----------|---------|------|
| **SMAC** (StarCraft II) | 合作 | 2-27 | 离散 | 微观操作，单元组合 |
| **MADRL Particle** | 合作/竞争/混合 | 2-6 | 连续 | 物理控制，基础研究 |
| **Hanabi** | 合作 | 2-5 | 离散 | 部分可观测，信息不对称 |
| **Melting Pot** | 混合 | 2-8 | 离散/连续 | 通用AI，社会困境 |
| **SMARTS** | 混合 | 2-30 | 连续 | 自动驾驶场景 |
| **Google Research Football** | 合作 | 2-11 | 离散 | 多智能体足球 |
| **Flatland** | 合作 | 2-50 | 离散 | 铁路调度，稀疏奖励 |

### 评估指标

| 指标 | 说明 | 适用场景 |
|------|------|---------|
| 团队累积奖励 | 合作场景下总奖励 | 完全合作 |
| 纳什均衡距离 | 策略到 NE 的偏差 | 竞争/混合 |
| 社会福利 | 所有智能体奖励之和 | 混合场景 |
| 帕累托效率 | 是否在帕累托边界上 | 混合场景 |
| 非平稳度 | 策略随时间的变化率 | 通用 |
| 鲁棒性 | 策略对队友策略变化的适应能力 | 通用 |

## MARL 的广泛应用

### 游戏 AI

**AlphaStar**：DeepMind 在 StarCraft II 中训练的 AI 系统，使用 MARL 技术训练多个种族智能体，达到了大师级别。其训练涉及联盟训练（League Training）——维护一个由不同策略的智能体组成的"联盟"，互相训练以达到鲁棒性。

| 对战对象 | 种族 | 地图 | 胜负 |
|---------|------|------|------|
| AlphaStar vs 职业选手TLO | Protoss | — | 5:0 |
| AlphaStar vs 职业选手MaNa | Protoss | — | 5:0 |
| AlphaStar vs 顶级人族玩家 | Random | — | 胜率>90% |
| AlphaStar Final 版本 | 三种族 | 全部 | Grandmaster >99.8% 玩家 |

### 自动驾驶车队

多辆自动驾驶车辆组成车队，通过 V2V 通信实现协同决策（变道、交叉路口通行、密集区域导航）。

### 机器人多机协作

仓库机器人调度、无人机编队飞行、多机械臂协同操作。例如亚马逊仓库中数以百计的 Kiva 机器人协同搬运货架——每个机器人独立决策但共享整体货物分拣目标。

**数值示例**：100个仓库机器人的调度问题

| 调度策略 | 每小时订单处理量 | 碰撞率 | 平均等待时间 |
|---------|----------------|-------|------------|
| 独立随机导航 | 230 | 8% | 45秒 |
| 集中路径规划 | 450 | 0.5% | 12秒 |
| MARL (QMIX) | 510 | 0.3% | 8秒 |
| MARL (MADDPG) | 535 | 0.1% | 6秒 |

### 经济学和社会模拟

拍卖机制设计、市场模拟、网约车平台调度。例如 Uber 全球数百万司机通过强化学习决策接单策略——每个司机是一个智能体，平台（中央协调器）设计激励机制引导全局最优。

## 主要算法总结

| 算法 | 场景 | 范式 | 核心思想 | 通信要求 | 复杂度 |
|------|------|------|---------|---------|-------|
| IQL | 任意识别 | 独立 | 各自为政学Q值 | 无 | $O(N)$ |
| VDN | 合作 | CTDE | Q_tot = sum Q_i | 集中值函数 | $O(N)$ |
| QMIX | 合作 | CTDE | 单调混合网络 | 集中值函数 | $O(N)$ |
| COMA | 合作 | CTDE | 反事实基线 | 集中值函数+策略 | $O(N)$ |
| MADDPG | 混合 | CTDE | 集中Critic+分散Actor | 集中Critic | $O(N^2)$ |
| MAPPO | 合作 | CTDE | PPO + 全局状态Critic | 全局状态 | $O(N)$ |
| NFSP | 竞争 | 独立 | 虚拟遗憾最小化 | 无 | $O(N)$ |
| MFC | 大规模 | 降维 | 平均场近似 | 聚合信息 | $O(1)$ |

注：复杂度中的 $N$ 为智能体数量。$O(N^2)$ 表示需要 $N$ 个 Critic 各处理 $N$ 个观测。

## 开放挑战与前沿方向

### 当前五大挑战

| 挑战 | 具体问题 | 当前最佳实践 |
|------|---------|------------|
| 可扩展性 | 智能体数量 >100 时算法失效 | 平均场MARL、图神经网络、注意力机制 |
| 非平稳性 | 队友策略变化导致维度灾难 | CTDE、双缓冲经验回放、逆遗忘 |
| 通信效率 | 智能体间需要通信但带宽有限 | 差异化通信GNN、门控机制 |
| 泛化能力 | 策略对新队友/新场景不适应 | 元学习、零样本协同、自博弈 |
| 奖励设计 | 稀疏+延迟奖励下的协作困难 | 课程学习、内在奖励、分层MARL |

### 前沿研究方向

1. **图神经网络 MARL**：将智能体用图拓扑表示，通过 GNN 实现可扩展的智能体间信息聚合
2. **注意力机制 MARL**：使用 Transformer/MAB 让 Critic 动态关注相关智能体的信息
3. **情境理论 MARL**：建模智能体对其他智能体的"信念"和"意图"，实现更高级的协同
4. **零样本协同**：训练出的智能体无须额外交互就能与陌生队友协作
5. **逆向 MARL**：多智能体场景下从群体行为推断隐含的协作规则

### 实际应用中的工程建议

| 问题 | 症状 | 解决建议 |
|------|------|---------|
| 训练不稳定 | 奖励曲线上蹿下跳 | 降低学习率、增加经验回放容量、使用软更新 |
| 策略退化 | 智能体学会"偷懒"搭便车 | 引入个体奖励、使用反事实基线(COMA)、添加内在奖励 |
| 过早收敛 | 陷入局部次优协作模式 | 增加探索噪声、使用自博弈、课程学习 |
| 维度爆炸 | N>10时训练时间平方增长 | 使用值函数分解、分组训练、平均场近似 |

## 参考资料

- Littman, M. L. (1994). "Markov games as a framework for multi-agent reinforcement learning." ICML.
- Lowe, R., et al. (2017). "Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments." NeurIPS.
- Rashid, T., et al. (2018). "QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning." ICML.
- Foerster, J., et al. (2018). "Counterfactual Multi-Agent Policy Gradients." AAAI.
- Yu, C., et al. (2021). "The Surprising Effectiveness of PPO in Cooperative Multi-Agent Games." NeurIPS.
- Sunehag, P., et al. (2018). "Value-Decomposition Networks For Cooperative Multi-Agent Learning." AAMAS.
- Vinyals, O., et al. (2019). "Grandmaster level in StarCraft II using multi-agent reinforcement learning." Nature.
- Yang, Y., & Wang, J. (2020). "An Overview of Multi-Agent Reinforcement Learning from Game Theoretical Perspective." arXiv.
- Hernandez-Leal, P., et al. (2019). "A Survey and Critique of Multiagent Deep Reinforcement Learning." JAAMAS.

