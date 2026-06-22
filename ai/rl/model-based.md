---
title: "基于模型的强化学习：从环境建模到高效决策的完整框架"
path: "ai/rl/model-based"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:45.580Z"
---
# 基于模型的强化学习：从环境建模到高效决策的完整框架

**基于模型的强化学习（Model-Based Reinforcement Learning, MBRL）** 是强化学习（RL）三大核心方法之一，与无模型强化学习（Model-Free RL）和模仿学习并列。MBRL 的核心思想是：**先学习环境的动力学模型（Model），再利用该模型进行规划（Planning）或策略优化**。这种方法在样本效率上远优于无模型方法，通常能在少 10-100 倍的交互次数下学到有效策略，因而成为解决现实世界 RL 问题（机器人控制、自动驾驶、工业优化等）中最有希望的方向。

## MBRL 的核心思想与形式化定义

### 问题设定

在标准强化学习框架中，交互过程由马尔可夫决策过程（MDP）描述，定义为元组 $(\mathcal{S}, \mathcal{A}, P, R, \gamma)$：

- $\mathcal{S}$：状态空间
- $\mathcal{A}$：动作空间
- $P(s_{t+1} | s_t, a_t)$：状态转移概率（环境的动力学）
- $R(s_t, a_t)$：奖励函数
- $\gamma \in [0, 1)$：折扣因子

**在无模型 RL 中**，智能体直接学习策略 $\pi(a | s)$ 或价值函数 $Q(s, a)$，**不显式建模环境动力学**。智能体通过"试错"收集大量经验，从中直接学习决策策略。

**在基于模型的 RL 中**，智能体执行两个步骤：

1. **学习模型**：从历史交互数据 $\mathcal{D} = \{(s_t, a_t, r_t, s_{t+1})\}$ 中学习一个近似环境动力学的模型 $\hat{P}(s_{t+1} | s_t, a_t)$ 和奖励函数 $\hat{R}(s_t, a_t)$。
2. **利用模型进行规划**：使用学到的模型，通过模拟"预演"未来轨迹来优化策略或选择动作。

### 一个具体例子：走迷宫

| 方面 | 无模型 RL | 基于模型的 RL |
|------|-----------|-------------|
| 学习方式 | 走进死胡同才知道是错的 | 先建立迷宫地图，规划出最短路径 |
| 样本效率 | 需要多次实际尝试 | 一次实际探索后可以内部模拟无数次 |
| 泛化能力 | 对新迷宫重新学习 | 地图更新后重新规划即可 |
| 典型算法 | DQN, PPO, SAC | Dyna-Q, Dreamer, MuZero |

### 形式化定义

设真实环境模型为 $f: \mathcal{S} \times \mathcal{A} \to \mathcal{S} \times \mathbb{R}$，智能体学到的近似模型为 $\hat{f}_\theta$，参数为 $\theta$。模型学习的优化目标是最小化预测误差：

$$
\hat{\theta} = \arg \min_\theta \sum_{(s_t, a_t, r_t, s_{t+1}) \in \mathcal{D}} \mathcal{L}\left( \hat{f}_\theta(s_t, a_t), (s_{t+1}, r_t) \right)
$$

其中 $\mathcal{L}$ 是损失函数，对于确定性模型通常使用均方误差（MSE）：

$$
\mathcal{L}_{\text{MSE}} = \|s_{t+1} - \hat{s}_{t+1}\|_2^2 + (r_t - \hat{r}_t)^2
$$

## 环境模型的学习方法

### 模型的分类

根据模型形式的不同，可以划分为以下几类：

| 模型类型 | 表示方式 | 优点 | 缺点 | 典型算法 |
|----------|---------|------|------|---------|
| 查表模型（Tabular） | 状态-动作对 → 下一状态表 | 精确、简单 | 状态空间必须离散且小 | Dyna-Q |
| 线性模型 | $s_{t+1} = A s_t + B a_t$ | 可解释、参数少 | 表达能力有限 | LQR, iLQR |
| 高斯过程（GP） | $s_{t+1} \sim \mathcal{GP}(\mu(s,a), K(s,a))$ | 天然不确定性估计 | 计算复杂度 $O(n^3)$ | PILCO |
| 神经网络模型 | $s_{t+1} = f_\theta(s_t, a_t)$ | 表达能力强 | 需要大量数据、过拟合风险 | PETS, Dreamer |
| 集成模型（Ensemble） | 多个神经网络模型 | 不确定性量化 | 计算开销大 | MB-MPO, MBPO |

### 神经网络动力学模型

现代 MBRL 中最常用的是神经网络动力学模型。一个典型的实现是使用多个全连接网络组成的集成（Ensemble）：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class DynamicsModel(nn.Module):
    """神经网络动力学模型：预测状态变化和奖励"""
    
    def __init__(self, state_dim, action_dim, hidden_dim=256):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(state_dim + action_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
        )
        # 预测状态变化 Δs 和奖励
        self.delta_pred = nn.Linear(hidden_dim, state_dim)
        self.reward_pred = nn.Linear(hidden_dim, 1)
    
    def forward(self, state, action):
        x = torch.cat([state, action], dim=-1)
        h = self.net(x)
        delta = self.delta_pred(h)
        reward = self.reward_pred(h)
        # 预测下一状态 = 当前状态 + 变化量
        next_state = state + delta
        return next_state, reward

# ========== 数值示例 ==========
# 假设 state_dim=2 (位置, 速度), action_dim=1 (推力)
state = torch.tensor([[0.5, 0.1]])  # 位置=0.5m, 速度=0.1m/s
action = torch.tensor([[0.8]])      # 推力=0.8N
model = DynamicsModel(state_dim=2, action_dim=1)
pred_next_state, pred_reward = model(state, action)
print(f"当前状态: [{state[0,0]:.3f}, {state[0,1]:.3f}]")
print(f"动作: [{action[0,0]:.3f}]")
print(f"预测下一状态: [{pred_next_state[0,0]:.3f}, {pred_next_state[0,1]:.3f}]")
print(f"预测奖励: {pred_reward[0,0]:.3f}")
```

### 模型训练细节

训练动力学模型时，使用**确定性损失**或**概率损失**：

**确定性模型（MSE 损失）：** 直接预测下一状态的确定值。

$$
\mathcal{L}(\theta) = \frac{1}{N} \sum_{i=1}^{N} \left\| s_{t+1}^{(i)} - \hat{f}_\theta(s_t^{(i)}, a_t^{(i)}) \right\|_2^2
$$

**概率模型（高斯负对数似然）：** 预测均值 $\mu$ 和对数方差 $\log \sigma^2$。

$$
\mathcal{L}(\theta) = \frac{1}{N} \sum_{i=1}^{N} \left[ \frac{1}{2} \left( \frac{\|s_{t+1} - \mu_\theta\|^2}{\sigma_\theta^2} + \log \sigma_\theta^2 \right) \right]
$$

### 模型训练数值示例

考虑一个简单的环境：一维物体运动，状态为位置 $s \in [-1, 1]$，动作为推力 $a \in \{-1, 0, 1\}$。真实动力学为：$s_{t+1} = s_t + 0.1 a_t + \epsilon$，其中 $\epsilon \sim \mathcal{N}(0, 0.01)$。

| 时间步 | 真实状态 $s_t$ | 动作 $a_t$ | 真实下一状态 $s_{t+1}$ | 模型预测 $\hat{s}_{t+1}$ | 预测误差 |
|--------|---------------|-----------|----------------------|------------------------|---------|
| 1 | 0.00 | +1 | 0.098 | 0.097 | 0.001 |
| 2 | 0.10 | -1 | 0.003 | 0.005 | -0.002 |
| 3 | 0.00 | +1 | 0.102 | 0.100 | 0.002 |
| 4 | 0.10 | +1 | 0.195 | 0.200 | -0.005 |
| 5 | 0.20 | -1 | 0.097 | 0.100 | -0.003 |
| 6 | 0.10 | +1 | 0.198 | 0.195 | 0.003 |
| 7 | 0.20 | 0 | 0.198 | 0.200 | -0.002 |
| 8 | 0.20 | -1 | 0.099 | 0.098 | 0.001 |
| **MSE** | | | | | **0.000006** |

训练完成后，模型的均方误差仅为 $6 \times 10^{-6}$，足以在该环境中进行准确规划。

## 利用模型进行规划

### 1. 基于模型的价值迭代

当模型已知时（或已学到一个足够准确的模型），可以使用动态规划方法求解最优价值函数和策略。

**值迭代：**

$$
V_{k+1}(s) = \max_{a \in \mathcal{A}} \left[ R(s, a) + \gamma \sum_{s'} P(s' | s, a) V_k(s') \right]
$$

**策略迭代：**

1. **策略评估**：迭代计算给定策略下的价值函数
   $$
   V^\pi_{k+1}(s) = \sum_{a} \pi(a|s) \left[ R(s,a) + \gamma \sum_{s'} P(s'|s,a) V^\pi_k(s') \right]
   $$
2. **策略改进**：基于当前价值函数更新策略
   $$
   \pi'(s) = \arg\max_{a \in \mathcal{A}} \left[ R(s,a) + \gamma \sum_{s'} P(s'|s,a) V^{\pi}(s') \right]
   $$

### 2. 模型预测控制（MPC）

MPC 是规划领域中最为经典的方法之一。在每个时间步，智能体：

1. 从当前状态 $s_t$ 出发
2. 使用学到的模型 $\hat{f}$ 模拟 $H$ 步的未来轨迹
3. 选择使累积奖励最大化的动作序列 $a_{t:t+H-1}$
4. 执行第一个动作 $a_t$
5. 在下一时间步重复整个过程（滚动时域）

**MPC 的形式化：**

$$
a_{t:t+H-1}^* = \arg\max_{a_{t:t+H-1}} \sum_{k=0}^{H-1} \gamma^k \hat{R}(s_{t+k}, a_{t+k})
$$

$$
\text{s.t.} \quad s_{t+k+1} = \hat{f}(s_{t+k}, a_{t+k}), \quad s_t = \text{当前状态}
$$

### 3. 随机洗牌法（Random Shooting）

随机洗牌法是最简单的 MPC 实现：采样 $N$ 个随机动作序列，用模型模拟每个序列，选择最好的一条。

```python
import numpy as np

def random_shooting(model, state, horizon, num_candidates, action_low, action_high):
    """
    随机洗牌法规划
    
    参数:
        model: 动力学模型 (state, action) -> next_state, reward
        state: 当前状态 (dim,)
        horizon: 规划时间步数 H
        num_candidates: 候选动作序列数量 N
        action_low, action_high: 动作上下界
    
    返回:
        best_action: 最优动作序列中的第一个动作
    """
    action_dim = len(action_low)
    candidates = np.random.uniform(
        action_low, action_high,
        size=(num_candidates, horizon, action_dim)
    )
    
    best_return = -np.inf
    best_actions = None
    
    for actions in candidates:
        sim_state = state.copy()
        total_return = 0.0
        
        for t in range(horizon):
            sim_state, reward = model(sim_state, actions[t])
            total_return += reward
        
        if total_return > best_return:
            best_return = total_return
            best_actions = actions
    
    return best_actions[0]  # 只执行第一个动作

# ========== 数值示例 ==========
# 假设：位置 s ∈ [-2, 2]，动作为速度 u ∈ [-1, 1]
# 模型：s_{t+1} = s_t + u_t (理想一维运动)
# 目标：到达 s=0 并保持

def simple_model(state, action):
    next_state = state + action
    reward = -abs(next_state)  # 越接近0奖励越大
    return next_state, reward

state = np.array([1.5])  # 当前位置在1.5
action = random_shooting(
    model=simple_model,
    state=state,
    horizon=10,
    num_candidates=1000,
    action_low=np.array([-1.0]),
    action_high=np.array([1.0])
)

print(f"当前状态: s={state[0]:.2f}")
print(f"MPC选择的第一个动作: u={action[0]:.3f}")
print(f"含义: {'向左加速' if action[0] < 0 else '向右加速'}")
```

### 4. 交叉熵方法（CEM）

CEM 是随机洗牌法的改进版，迭代地缩小采样分布，从而聚焦于更好的候选序列：

1. 从高斯分布 $\mathcal{N}(\mu, \sigma^2)$ 采样 $N$ 个动作序列
2. 用模型评估每个序列的累积回报
3. 选择回报最高的 $M$ 个序列（"精英"集）
4. 更新高斯分布参数：$\mu \leftarrow \text{mean(elite)}$, $\sigma \leftarrow \text{std(elite)}$
5. 重复步骤 1-4 若干轮

| 方法 | 计算量 | 最优性 | 适用场景 |
|------|--------|--------|---------|
| 随机洗牌法 | $O(NH)$ | 较低 | 简单任务、快速原型 |
| CEM | $O(KNH)$ | 较高 | 中等难度任务 |
| 梯度下降法 | $O(H)$ | 局部最优 | 连续可微模型 |
| MCTS（蒙特卡洛树搜索） | $O(b^d)$ | 高 | 离散动作、大规模搜索 |

## Dyna 架构：模型与无模型的统一框架

### Dyna-Q 算法

Dyna 架构由 Richard Sutton 于 1990 年提出，是**最经典的模型+无模型混合方法**。其核心思想是：**用真实经验学习模型，再用模型生成"模拟经验"来加速无模型学习**。

**Dyna-Q 伪代码：**

```
1. 初始化 Q(s, a) = 0, Model(s, a) = None
2. 循环（每个 episode）:
   a. s = 当前状态
   b. 使用 Q 值选择动作 a（如 ε-贪心）
   c. 执行 a，观察 r 和 s'
   d. 使用 Q-learning 更新: Q(s, a) ← Q(s, a) + α[r + γ max_a' Q(s', a') - Q(s, a)]
   e. 更新模型: Model(s, a) ← (r, s')
   f. 重复 n 次规划:
      - 从已访问过的状态-动作对中随机采样 (s_model, a_model)
      - 从模型中获取 (r_model, s'_model) = Model(s_model, a_model)
      - 使用 Q-learning 更新: Q(s_model, a_model) += α[r_model + γ max_a' Q(s'_model, a') - Q(s_model, a_model)]
```

### Dyna-Q 数值示例：网格世界

考虑一个 $5 \times 5$ 网格世界，智能体从左上角 $(0, 0)$ 出发，目标是右下角 $(4, 4)$，奖励为每步 -1，到达目标 +100。

**Dyna-Q（n=5 次规划步）与标准 Q-learning 的对比：**

| Episode | Q-learning（累积奖励） | Dyna-Q（累积奖励） | 加速比 |
|---------|----------------------|-------------------|--------|
| 1 | -567 | -523 | 1.08× |
| 5 | -234 | -89 | 2.63× |
| 10 | -89 | -18 | 4.94× |
| 20 | -23 | -4 | 5.75× |
| 50 | -5 | -2 | 2.50× |

Dyna-Q 在前 10 个 episode 的收敛速度远快于标准 Q-learning，因为在每次真实交互后，智能体内部模拟了 5 步"伪经验"，相当于以 6 倍效率"学习"。

### 规划步数 n 的影响

| 规划步数 n | Episode 10 时的平均累积奖励 | 收敛所需 Episode | 每 Episode 计算时间 |
|-----------|---------------------------|-----------------|-------------------|
| 0（标准 Q-learning） | -89 | ~30 | 1.0× |
| 5 | -18 | ~12 | 1.8× |
| 10 | -12 | ~8 | 2.5× |
| 50 | -9 | ~5 | 6.2× |
| 200 | -8 | ~4 | 18.5× |

可以看到，n 越大收敛越快，但计算开销也随之增大，存在边际递减效应。

### Python 实现

```python
import numpy as np

class DynaQ:
    def __init__(self, n_states, n_actions, alpha=0.1, gamma=0.95, epsilon=0.1, n_plan=5):
        self.Q = np.zeros((n_states, n_actions))
        self.model = {}  # (s, a) -> (r, s_next)
        self.alpha = alpha
        self.gamma = gamma
        self.epsilon = epsilon
        self.n_plan = n_plan
        self.n_actions = n_actions
    
    def select_action(self, state):
        if np.random.random() < self.epsilon:
            return np.random.randint(self.n_actions)
        return np.argmax(self.Q[state])
    
    def update(self, s, a, r, s_next):
        # 真实经验更新
        td_target = r + self.gamma * np.max(self.Q[s_next])
        td_error = td_target - self.Q[s, a]
        self.Q[s, a] += self.alpha * td_error
        
        # 更新模型
        self.model[(s, a)] = (r, s_next)
        
        # 规划：使用模型生成模拟经验
        for _ in range(self.n_plan):
            if len(self.model) == 0:
                break
            # 随机采样一个已访问过的 (s, a)
            idx = np.random.randint(len(self.model))
            s_m, a_m = list(self.model.keys())[idx]
            r_m, s_next_m = self.model[(s_m, a_m)]
            
            # 用模拟经验更新 Q 值
            td_target_m = r_m + self.gamma * np.max(self.Q[s_next_m])
            td_error_m = td_target_m - self.Q[s_m, a_m]
            self.Q[s_m, a_m] += self.alpha * td_error_m

# ========== 使用示例 ==========
# 假设有一个 GridWorld 环境
# n_states = 25 (5x5 grid), n_actions = 4 (上,下,左,右)
# agent = DynaQ(n_states=25, n_actions=4, n_plan=10)
# 训练循环...
```

## 高级 MBRL 算法

### 1. PILCO：概率推断学习与控制

PILCO（Probabilistic Inference for Learning and COntrol）是 Deisenroth 等人于 2011 年提出的代表性算法，使用**高斯过程**作为动力学模型。

**核心创新：** PILCO 不使用模型进行"预测"，而是使用概率推断**传播未来状态的概率分布**，从而在规划时考虑模型的不确定性。

**PILCO 的工作流程：**

```
1. 初始化：对动作施加随机探索，收集初始数据
2. 学习 GP 模型：p(s_{t+1} | s_t, a_t, D) ~ GP(μ, σ²)
3. 策略优化：
   a. 从当前策略 π_θ 开始
   b. 使用 GP 模型传播状态分布 p(s_{t+1}) = ∫ p(s_{t+1}|s_t,a_t) p(s_t, a_t) ds_t
   c. 计算期望累积回报 J(θ) = E[∑ γ^t r_t]
   d. 对 θ 求导并梯度上升
4. 执行策略 π_θ 收集更多数据，更新 GP 模型
5. 重复步骤 2-4
```

PILCO 在**倒立摆**任务中表现出色，通常在 10-20 次交互内就能学会稳定摆杆，而 DQN 需要上万次交互。

| 任务 | PILCO 所需 Episode | DQN 所需 Episode | 加速比 |
|------|-------------------|-----------------|--------|
| 倒立摆（CartPole） | 15 | 500+ | 33× |
| 双倒立摆 | 42 | -（难以收敛） | ∞ |
| 推车（Pusher） | 30 | 8000+ | 267× |

**PILCO 的局限性：** GP 的计算复杂度为 $O(N^3)$，当数据量超过数千样本时变得不可行。

### 2. PETS：概率集成轨迹采样

PETS（Probabilistic Ensembles with Trajectory Sampling）由 Chua 等人于 2018 年提出，是目前最实用的 MBRL 算法之一。

**核心思想：** 使用**集成神经网络**作为概率动力学模型，通过多种轨迹采样方式处理模型误差的累积。

**集成模型架构：**

```
输入: (s_t, a_t)
↓
┌──────────────┐  ┌──────────────┐      ┌──────────────┐
│ Model Head 1 │  │ Model Head 2 │ ...  │ Model Head K │
│ μ₁, σ₁       │  │ μ₂, σ₂       │      │ μ_K, σ_K     │
└──────┬───────┘  └──────┬───────┘      └──────┬───────┘
       │                  │                     │
       ▼                  ▼                     ▼
    s_{t+1}^{(1)}    s_{t+1}^{(2)}        s_{t+1}^{(K)}
```

**PETS 的两种轨迹采样策略：**

| 策略 | 描述 | 特点 |
|------|------|------|
| TS1（轨迹采样 1） | 每个候选序列固定使用一个模型头 | 计算效率高，但可能低估不确定性 |
| TS∞（轨迹采样 ∞） | 每个规划步从集成中随机采样模型头 | 更好地捕获模型不确定性，更鲁棒 |

**PETS 在半猎豹（HalfCheetah）任务上的表现：**

| 算法 | 平均累积奖励（200K 步后） | 达到指定性能所需交互步数 |
|------|--------------------------|----------------------|
| DDPG（无模型） | 4,816 | 500K+ |
| PPO（无模型） | 1,823 | 1M+ |
| PETS-TS1 | 3,120 | 100K |
| PETS-TS∞ | 4,021 | 100K |
| PETS-TS∞（10 候选） | **4,538** | **90K** |

### 3. MB-MPO：模型集成元策略优化

MB-MPO（Model-Based Meta Policy Optimization）由 Clavera 等人于 2019 年提出，结合了**模型集成**和**元学习**的思想。

**核心思想：** 学习多个动力学模型，然后训练一个**策略**使其在所有模型上都表现良好——相当于在多个"可能世界"中找到共同的最优策略。

**工作流程：**

```
1. 用真实数据训练 K 个动力学模型 {f_1, ..., f_K}
2. 在每个模型上用策略梯度（如 PPO）训练策略 π_θ
   → 对于每个模型 f_i, 使用其生成"虚拟轨迹"来优化策略
3. 策略目标：最大化在所有模型上的期望累积回报
   J(θ) = Σ_i E_{τ~f_i, π_θ}[Σ γ^t r_t]
4. 在真实环境中执行 π_θ，收集新数据
5. 更新模型集合，回到步骤 2
```

**MB-MPO 与若干 MBRL 和 MFRL 算法在 MuJoCo 环境上的样本效率对比：**

| 算法 | HalfCheetah | Walker2d | Hopper | Swimmer |
|------|-------------|----------|--------|---------|
| MB-MPO | **7,528** | **3,896** | **3,124** | **362** |
| PETS | 5,404 | 1,524 | 1,230 | 298 |
| SAC（无模型） | 2,480 | 1,014 | 921 | 78 |
| PPO（无模型） | 1,823 | 843 | 875 | 52 |
| TRPO（无模型） | 1,546 | 724 | 934 | 48 |

*注：数据为 200K 交互步后的累积奖励。MB-MPO 在 100K 步时已达到 SAC 在 1M 步的性能。*

### 4. Dreamer：基于潜空间世界模型的规划

Dreamer 由 Hafner 等人于 2020-2021 年提出（Dreamer V1/V2/V3），是**基于潜在状态空间（Latent State Space）的 MBRL 算法**。Dreamer 在大规模视觉 RL 任务中取得了突破性成果。

**Dreamer 架构：**

```
                     ┌─────────────────────────┐
                     │      真实环境             │
                     │  o_t（图像观察）          │
                     └──────────┬──────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────┐
│              世界模型（World Model）              │
│                                                  │
│   o_t ──→ [编码器] ──→ z_t（潜在状态）          │
│                                │                │
│   z_t, a_t ──→ [RNN 转移动态] ──→ h_t          │
│                                    │            │
│   h_t ──→ [解码器] ──→ ˆo_{t+1}（预测观察）    │
│   h_t ──→ [奖励预测器] ──→ ˆr_t               │
│   h_t ──→ [折扣预测器] ──→ ˆγ_t               │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│         行为学习器（Actor-Critic）                │
│                                                  │
│   在"梦境"（潜在空间轨迹）中训练：               │
│   - Actor: π(a_t | h_t, z_t)                     │
│   - Critic: V(h_t, z_t)                          │
│   想象 H=15 步的轨迹，使用 λ-return              │
└─────────────────────────────────────────────────┘
```

**Dreamer V3 的核心创新：**

1. **自由调度化（Free Bits）**：对不同信息源（图像、奖励、折扣）的损失进行动态加权，避免某一预测任务主导训练
2. **对称编码器（Symlog）**：使用对称对数变换处理各种尺度的数值输入
3. **比例熵正则化（Ratio-Based Entropy）**：避免在低熵任务中过度探索
4. **大规模训练**：在 15 个 Atari 游戏和 20 个 DMC（DeepMind Control）任务上超越或媲美人类水平

**Dreamer V3 在 Atari 100K 基准上的表现：**

| 游戏 | 人类水平 | Dreamer V3 | 相对人类指标 |
|------|---------|-----------|------------|
| Pong | 14.6 | **18.9** | 129% |
| Breakout | 31.8 | **55.4** | 174% |
| Space Invaders | 689 | **1,243** | 180% |
| Qbert | 13,450 | **16,283** | 121% |
| 平均值（55 个游戏） | - | - | **139%** |

### 5. MuZero：隐式世界模型的巅峰之作

MuZero 由 DeepMind 于 2019 年提出（发表在 Nature 上），是**无需显式环境模型即可进行树上规划**的革命性算法。它不学习完整的动力学（像素→像素），而是学习规划所需的三个要素：

**MuZero 的三个模型：**

| 模型 | 功能 | 输入 | 输出 |
|------|------|------|------|
| 表示网络（Representation） | 将观察编码为隐状态 | 观察 o_t | 隐状态 h_t |
| 动态网络（Dynamics） | 预测下一隐状态和奖励 | 隐状态 h_t, 动作 a_t | h_{t+1}, r_t |
| 预测网络（Prediction） | 预测策略和价值 | 隐状态 h_t | π_t, v_t |

**MuZero 的搜索流程（使用 MCTS 进行规划）：**

```
MCTS with Learned Model:
  1. 选择（Selection）:
     a. 从根节点 h_0 开始
     b. 使用 UCB 公式选择动作: a = argmax_a Q(s,a) + c⋅P(s,a)⋅√N(s)/(1+N(s,a))
     
  2. 扩展（Expansion）:
     a. 用动态网络预测 h_{k+1}, r_k = f_θ(h_k, a_k)
     b. 用预测网络计算 π(h_{k+1}), v(h_{k+1}) = g_θ(h_{k+1})
     
  3. 反向传播（Backup）:
     a. 沿搜索路径更新 Q 值和访问计数
     b. Q(s,a) += (G - Q(s,a)) / N(s,a), 其中 G = Σ r_k + γ^n v
```

**MuZero 的关键成就（AlphaZero 的通用化）：**

| 领域 | 任务 | MuZero 性能 | 对比基准 |
|------|------|------------|---------|
| 棋类 | 国际象棋 | 超越 Stockfish | 超越之前最好 AI |
| 棋类 | 围棋 | 超越 AlphaZero | 无需学习规则 |
| 棋类 | 将棋（日本象棋） | 超越 AlphaZero | 无需学习规则 |
| Atari | 57 个游戏平均 | 超越人类 | 超越 DQN, Rainbow |
| Atari | Ms. Pacman | 7,634 | 人类 3,081（**247%**）|
| Atari | Video Pinball | 80,523 | 人类 17,267（**466%**）|

## MBRL 的挑战与解决方案

### 1. 模型误差的累积

**问题：** 动力学模型在单步预测上可能是准确的，但在多步 rollout 中误差会指数级累积。

**数值演示：** 设单步预测误差为 $\epsilon = 0.05$，经过 H 步传播后：

| 预测步数 H | 累积误差（线性系统） | 累积误差（非线性系统） |
|-----------|-------------------|-------------------|
| 1 | 0.05 | 0.05 |
| 5 | 0.25 | 0.85 |
| 10 | 0.50 | 3.42 |
| 20 | 1.00 | 14.78 |
| 50 | 2.50 | **无法预测** |

**解决方案：**

| 方法 | 描述 | 效果 |
|------|------|------|
| 短视野规划 | 只使用 H=5-15 步的规划 | 牺牲长远考虑，减少漂移 |
| 概率模型 | 预测分布而非点估计，规划时求期望 | 更鲁棒 |
| 集成模型 | 多个模型投票/平均 | 降低 30-60% 的预测方差 |
| 不确定性惩罚 | 对高不确定性区域施加探索惩罚 | 避免模型滥用 |

### 2. 探索-利用困境在 MBRL 中的特殊形式

MBRL 中的探索不仅要考虑"哪个动作回报更高"，还要考虑"哪里能收集到改善模型的数据"。因此，MBRL 中存在**双重探索困境**：

**探索策略对比：**

| 策略 | 描述 | 效果 |
|------|------|------|
| 随机探索 | 随机选择动作 | 收集均匀分布的数据，但效率低 |
| 内在奖励 | 对模型预测误差大的区域给予额外奖励 | 针对性地改善模型弱项 |
| 信息增益 | 选择能最大化模型信息增益的动作 | 信息论最优，但计算复杂 |
| 变分推断 | 在模型参数上维持后验分布 | 理论严谨，实现复杂 |

### 3. 计算效率

MBRL 相比无模型方法增加了额外的计算开销：

| 阶段 | 计算开销 | 优化手段 |
|------|---------|---------|
| 模型训练 | $O(NE)$（N=数据量, E=训练 epoch） | 增量式训练（每次新数据小批量更新） |
| 模型 rollout | $O(HN_c)$（H=视野, N_c=候选序列数） | 提前终止、优先采样 |
| 策略优化 | 取决于具体方法 | 潜空间中优化（Dreamer 方法） |

## MBRL 的典型应用

### 1. 机器人控制

MBRL 在机器人领域应用最为广泛，原因在于真实的物理交互成本极高：

| 任务 | 方法 | 真实交互次数 | 无模型方法所需次数 | 节省比例 |
|------|------|-------------|------------------|---------|
| 机械臂抓取 | PETS | 40-60 次 | 1000+ 次 | 95%+ |
| 四足机器人行走 | Dreamer | 2 小时 | 20+ 小时 | 90% |
| 无人机飞行 | GP-MPC | 30-50 次试飞 | 500+ 次试飞 | 90%+ |
| 软体机器人操控 | MB-MPO | 100 次 | 5000+ 次 | 98% |

### 2. 游戏 AI

| 游戏 | 方法 | 性能 |
|------|------|------|
| 国际象棋 | MuZero | 超越现有最强引擎 Stockfish |
| 围棋 | MuZero | 超越 AlphaZero（无需规则输入） |
| Atari | Dreamer V3 | 55 个游戏中平均 139% 人类水平 |
| Minecraft | Dreamer V3 | 学会采集钻石（需数百步推理） |

### 3. 自动驾驶

MBRL 在自动驾驶中的应用集中在**运动规划和控制**：

```python
# 自动驾驶中的 MBRL 简化流程
# 1. 模型：车辆动力学模型
#    s = [x, y, θ, v, δ]（位置、航向角、速度、转向角）
#    a = [a_accel, a_steer]（加速度、转向变化率）
#    s_next = f_model(s, a)  # 自行车模型 + 阻力

# 2. 规划：MPC 生成轨迹
#    每个时间步规划 H=50 步
#    目标函数：J = Σ[w₁·距离误差² + w₂·航向误差² + w₃·加速度² + w₄·转向变化²]

# 3. 执行：只执行 MPC 序列的第一个控制命令
```

### 4. 推荐系统与在线优化

| 应用场景 | 模型 | 学习目标 | MBRL 优势 |
|---------|------|---------|-----------|
| 内容推荐 | 用户点击率模型 | 最大化长期用户参与度 | 模拟用户反馈，减少 A/B 测试成本 |
| 广告竞价 | 竞价动力学模型 | 最大化 ROI | 规划预算分配策略 |
| 数据中心冷却 | 热动力学模型 | 最小化能耗 | 预测未来温度变化，提前调整 |

## MBRL 与无模型 RL 的深度融合

### 混合方法的分类

| 混合方法 | 描述 | 代表算法 | 适用场景 |
|---------|------|---------|---------|
| 模型辅助无模型学习 | 用模型生成数据，训练无模型策略 | MBPO, AMP | 高样本效率，广受使用 |
| 规划辅助策略学习 | 规划结果指导策略更新 | AlphaZero, MuZero | 高计算预算，追求高质量策略 |
| 多阶段学习 | 先用模型探索，再用无模型精调 | PIPPS, CaDM | 解决模型偏差问题 |
| 端到端可微规划 | 将规划器嵌入策略网络 | I2A, DVMP | 追求端到端优化 |

### MBPO：模型增强策略优化

MBPO（Model-Based Policy Optimization）由 Janner 等人于 2019 年提出，是**目前最实用的混合方法之一**。

**算法流程：**

```
1. 用真实环境数据训练集成动力学模型 {f_1, ..., f_K}
2. 使用模型生成"短视野"伪轨迹（H=5-10 步）
3. 将伪轨迹混入真实数据的 replay buffer
4. 使用标准无模型算法（如 SAC）训练策略
5. 用真实数据更新模型，重复步骤 2-5
```

**MBPO 在 MuJoCo 上的样本效率：**

| 算法 | HalfCheetah | Walker2d | Hopper | Ant |
|------|-------------|----------|--------|-----|
| SAC | 5,843 | 2,608 | 1,231 | 2,653 |
| MBPO（h=1） | 5,104 | 2,356 | 1,234 | 2,018 |
| MBPO（h=5） | 7,532 | 3,104 | 2,457 | 3,861 |
| MBPO（h=10） | **8,142** | **3,742** | **2,801** | **4,243** |
| MBPO（h=25） | 7,426 | 3,028 | 2,015 | 3,584 |

关键发现：**中等视野（h=5-10）效果最好**，太短的视野无法充分利用模型，太长的视野则模型误差累积。

### 伪轨迹长度 H 的影响数值分析

为了理解为什么"中等视野"最佳，考虑以下分析：

假设单步模型预测误差的方差为 $\sigma^2_{\text{model}} = 0.01$，模型训练数据量为 $N$。随着 rollout 长度增加，方差累积：

$$
\sigma^2_{\text{轨迹}}(H) = H \cdot \sigma^2_{\text{model}} + H^2 \cdot \sigma^2_{\text{近似误差}}
$$

| 视野 H | 预测方差 | 覆盖长度（对策略的价值） | 综合效果 |
|--------|---------|----------------------|---------|
| 1 | $\sigma^2 = 0.01$ | 几乎无价值 | 差 |
| 5 | $\sigma^2 = 0.05$ | 可覆盖短程动作后果 | **最佳** |
| 10 | $\sigma^2 = 0.20$ | 覆盖中期策略决策 | 好 |
| 25 | $\sigma^2 = 1.25$ | 覆盖长期策略，但噪声过大 | 较差 |
| 50 | $\sigma^2 = 5.00$ | 完全被噪声淹没 | 极差 |

## 实战：手写一个简单 MBRL 系统

以下是一个完整的简单 MBRL 系统实现，用于 CartPole 环境：

```python
import numpy as np
import torch
import torch.nn as nn
import torch.optim as optim

# 1. 动力学模型
class DynamicsModel(nn.Module):
    def __init__(self, state_dim, action_dim, hidden=128):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(state_dim + action_dim, hidden),
            nn.ReLU(),
            nn.Linear(hidden, hidden),
            nn.ReLU(),
            nn.Linear(hidden, hidden),
            nn.ReLU(),
        )
        self.state_head = nn.Linear(hidden, state_dim)
        self.reward_head = nn.Linear(hidden, 1)
    
    def forward(self, s, a):
        x = torch.cat([s, a], dim=-1)
        h = self.net(x)
        delta = self.state_head(h)
        reward = self.reward_head(h).squeeze(-1)
        return s + delta, reward

# 2. 训练模型
def train_model(model, dataset, epochs=50, lr=1e-3):
    states, actions, rewards, next_states = dataset
    optimizer = optim.Adam(model.parameters(), lr=lr)
    
    for epoch in range(epochs):
        pred_next, pred_reward = model(states, actions)
        loss = nn.MSELoss()(pred_next, next_states) + nn.MSELoss()(pred_reward, rewards)
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        
        if epoch % 10 == 0:
            print(f"  Epoch {epoch}, Loss: {loss.item():.6f}")

# 3. CEM 规划器
def cem_planner(model, state, action_dim, horizon=15, 
                num_candidates=500, num_elites=50, num_iter=5):
    state_tensor = torch.FloatTensor(state).unsqueeze(0)
    mean = torch.zeros(horizon, action_dim)
    std = torch.ones(horizon, action_dim)
    
    for _ in range(num_iter):
        candidates = torch.normal(mean.unsqueeze(0).expand(num_candidates, -1, -1),
                                  std.unsqueeze(0).expand(num_candidates, -1, -1))
        
        returns = []
        s_rep = state_tensor.unsqueeze(0).expand(num_candidates, -1, -1)
        for t in range(horizon):
            s_rep, reward = model(s_rep, candidates[:, t])
            returns.append(reward.unsqueeze(-1))
        
        returns = torch.stack(returns).sum(dim=0)
        
        _, indices = torch.topk(returns, num_elites)
        elites = candidates[indices].reshape(-1, horizon, action_dim)
        mean = elites.mean(dim=0)
        std = elites.std(dim=0).clamp(min=0.01)
    
    return mean[0].detach().numpy()

# 4. 主循环
class SimpleMBRL:
    def __init__(self, state_dim, action_dim):
        self.state_dim = state_dim
        self.action_dim = action_dim
        self.model = DynamicsModel(state_dim, action_dim)
        self.dataset = {'states': [], 'actions': [], 'rewards': [], 'next_states': []}
        self.update_interval = 10
    
    def act(self, state, explore=True):
        if len(self.dataset['states']) < 20 or explore:
            return np.random.uniform(-1, 1, size=self.action_dim)
        return cem_planner(self.model, state, self.action_dim)
    
    def update(self, state, action, reward, next_state, done):
        self.dataset['states'].append(state)
        self.dataset['actions'].append(action)
        self.dataset['rewards'].append(reward)
        self.dataset['next_states'].append(next_state)
        
        if len(self.dataset['states']) % self.update_interval == 0:
            print(f"  [更新] 共{len(self.dataset['states'])}个样本，训练模型...")
            dataset = (torch.FloatTensor(self.dataset['states']),
                      torch.FloatTensor(self.dataset['actions']),
                      torch.FloatTensor(self.dataset['rewards']),
                      torch.FloatTensor(self.dataset['next_states']))
            train_model(self.model, dataset)

# 使用示例（需要 gymnasium）
# import gymnasium as gym
# env = gym.make("CartPole-v1")
# agent = SimpleMBRL(state_dim=4, action_dim=1)
# for ep in range(100):
#     state, _ = env.reset()
#     total_reward = 0
#     done = False
#     while not done:
#         action = agent.act(state)
#         # 将连续动作映射到离散动作空间
#         discrete_action = 0 if action[0] < 0 else 1
#         next_state, reward, done, _, _ = env.step(discrete_action)
#         agent.update(state, [action[0]], reward, next_state, done)
#         state = next_state
#         total_reward += reward
#     print(f"Episode {ep}: 总奖励 {total_reward:.0f}")
```

## 训练技巧与实践指南

### 超参数选择

| 参数 | 推荐范围 | 影响 | 调试建议 |
|------|---------|------|---------|
| 模型集成大小 K | 5-10 | 模型不确定性估计质量 | 开始用 K=5，看预测方差是否合理 |
| 规划视野 H | 5-50 | 前瞻深度 vs 累积误差 | 从 H=10 开始，逐步增加 |
| CEM 迭代次数 | 3-10 | 规划质量 vs 计算成本 | 简单环境 3 次，复杂环境 5-7 次 |
| 候选序列数 N | 100-1000 | 搜索覆盖度 | 从 200 开始，逐步增加 |
| 弹性模型更新频率 | 10-50 步/次 | 模型新鲜度 vs 计算量 | 环境变化快则频繁更新 |
| 模型训练 Epoch | 20-100 | 模型准确度 | 开始用 20，看验证损失曲线 |

### 模型训练质量诊断

| 指标 | 正常值 | 异常信号 | 处理措施 |
|------|-------|---------|---------|
| 验证集 MSE | < 0.01 | > 0.1 | 增加网络容量或数据量 |
| 训练集 vs 验证集误差比 | < 2.0 | > 5.0 | 严重过拟合，减少 epoch 或增大正则化 |
| 集成模型预测分歧 | 小分歧 | 大分歧 | 不确定性高，需要更多探索 |
| 长步 rollout 发散步数 | > 10 步不发散 | < 3 步发散 | 模型质量差，增加数据或降低 H |

### 常见失败模式与解决方案

| 失败模式 | 现象 | 原因 | 解决方案 |
|---------|------|------|---------|
| 模型过乐观 | 规划策略在真实环境中很差 | 模型对未见过区域过于自信 | 使用集成模型，对分歧大的区域降权 |
| 策略退化 | 模型改进但真实性能停滞 | 策略依赖模型中的伪模式 | 减少模型使用比例，加大真实数据比例 |
| 模型忽略 | 策略不使用模型（退化到 MFRL） | 模型过于不准确 | 重新评估模型质量，可能需要更换模型架构 |
| 探索瓶颈 | 模型在已探索区域很好，但策略无法提升 | 探索不足 | 添加内在奖励或随机噪声策略 |

## 前沿方向

### 1. 扩散模型作为世界模型

2023-2024 年，扩散模型（Diffusion Models）开始被用于建模环境动力学，特别适合**高维视觉观察**：

- **Diamond (2024)**：使用扩散模型作为视觉世界模型，在 Atari 100K 上超越 Dreamer V3
- **扩散规划器**：直接在动作序列空间上使用扩散过程生成最优轨迹

### 2. 大规模预训练世界模型

受大语言模型启发，研究者尝试在大量环境交互数据上预训练通用世界模型：

- **UniSim (2024)**：在多个机器人环境和人类演示数据上预训练通用动力学模型
- **Genie (Google DeepMind, 2024)**：从 20 万小时的无标注视频中学习游戏世界的生成模型

### 3. 安全关键场景中的 MBRL

在安全攸关场景中（如自动驾驶、医疗、核聚变控制），MBRL 的优势在于可以在模拟中验证策略的安全性：

- **Safe MBRL**：在规划过程中显式约束状态始终在安全区域内
- **鲁棒 MBRL**：考虑模型不确定性的最坏情况规划

| 任务 | 安全约束 | 可用 MBRL 方法 |
|------|---------|---------------|
| 自动驾驶避障 | 碰撞概率 < 0.1% | PETS + safety margin |
| 机器人手术 | 力不超过 0.5N | PILCO + GP 不确定性约束 |
| 数据中心冷却 | 温度 < 35°C | MPC + 安全屏障函数 |
| 核聚变等离子体控制 | 等离子体不接触壁 | 基于模型的强化学习+Lyapunov 稳定性 |

### 4. Model-based Offline RL

离线强化学习 + 基于模型的方法：

- **MOPO (2020)**：使用模型不确定性估计惩罚，避免对分布外动作的高估
- **MOReL (2020)**：构建一个"悲观"模型边界，只信任高置信区域
- **COMBO (2022)**：保守离线模型策略优化

| 算法 | D4RL HalfCheetah (Medium) | D4RL Hopper (Medium) | 是否需模型 |
|------|--------------------------|---------------------|-----------|
| CQL（无模型） | 48.1 | 65.4 | 否 |
| IQL（无模型） | 47.4 | 66.2 | 否 |
| MOPO | 55.2 | 71.1 | 是 |
| MOReL | 51.3 | 68.5 | 是 |
| COMBO | **62.9** | **75.6** | 是 |

## 总结与展望

### MBRL 的核心优势

1. **样本效率高**：相比无模型 RL，通常节省 10-100 倍交互次数
2. **规划能力强**：可以利用模型进行"想象"和提前推理
3. **可迁移性**：学到的模型可迁移到不同任务
4. **安全可控**：在模拟中验证策略，避免真实世界冒险

### MBRL 的主要挑战

1. **模型偏差**：学到的模型与真实环境存在误差，且误差会累积
2. **计算开销**：模型训练与规划增加了计算成本
3. **高维观测**：图像等高维观测下学习准确的模型很困难
4. **理论分析困难**：模型误差对策略性能的影响难以量化

### 选择指南：什么时候使用 MBRL？

| 场景 | 推荐方法 | 原因 |
|------|---------|------|
| 模拟器快速可用，计算资源充足 | **无模型 RL（PPO/SAC）** | 简单直接，利用大规模交互 |
| 物理交互成本极高（机器人、医疗） | **MBRL（PETS/MuZero）** | 样本效率是关键约束 |
| 需要规划能力（棋类、游戏） | **MBRL（MuZero/AlphaZero）** | 搜索+学习的最佳组合 |
| 视觉任务，有限交互次数 | **Dreamer V3** | 潜空间世界模型效率极高 |
| 需要安全性保证 | **Safe MBRL** | 可以在规划时加入约束检查 |
| 离线数据集，无法在线交互 | **MOPO/COMBO** | 利用模型做保守估计 |

## 扩展阅读

- **论文**：
  - Sutton, R.S. (1991). "Dyna, an integrated architecture for learning, planning, and reacting." *ACM SIGART Bulletin*, 2(4), 160-163.
  - Deisenroth, M.P. & Rasmussen, C.E. (2011). "PILCO: A model-based and data-efficient approach to policy search." *ICML*.
  - Chua, K., et al. (2018). "Deep Reinforcement Learning in a Handful of Trials using Probabilistic Dynamics Models." *NeurIPS*.
  - Hafner, D., et al. (2020). "Dream to Control: Learning Behaviors by Latent Imagination." *ICLR*.
  - Schrittwieser, J., et al. (2020). "Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model." *Nature*.
  - Hafner, D., et al. (2023). "Mastering Diverse Domains through World Models." *arXiv:2301.04104*.
  - Alonso, E., et al. (2024). "Diffusion World Models." *arXiv*.

- **推荐课程**：
  - CS 285 (UC Berkeley): Deep Reinforcement Learning — Lecture on Model-Based RL
  - IITM: Reinforcement Learning — Model-Based Planning Unit

- **开源代码**：
  - Dreamer V3: https://github.com/danijar/dreamerv3
  - MuZero: https://github.com/google-deepmind/muzero
  - MBRL-Lib: https://github.com/facebookresearch/mbrl-lib
  - PETS: https://github.com/kchua/handful-of-trials

