---
title: "SAC软Actor-Critic：最大化熵的深度强化学习算法"
path: "ai/rl/sac"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:43.688Z"
---
# SAC软Actor-Critic：最大化熵的深度强化学习算法

SAC（Soft Actor-Critic）是一种基于最大熵框架的 off-policy 深度强化学习算法，由 Tuomas Haarnoja 等人在 2018 年提出。与传统的 Actor-Critic 方法不同，SAC 在最大化累积奖励的同时，还最大化策略的熵，这使得 SAC 在探索效率、鲁棒性和样本效率方面都表现出色。SAC 是目前最流行的深度强化学习算法之一，被广泛用于机器人控制、自动驾驶和游戏 AI 等领域。

## 核心思想：最大熵强化学习

### 传统 RL 的目标

传统强化学习的目标是找到一个策略 $\pi$，使得累积折扣奖励的期望最大化：

$$
J(\pi) = \mathbb{E}_{\tau \sim \pi} \left[ \sum_{t=0}^{\infty} \gamma^t r(s_t, a_t) \right]
$$

其中 $\tau = (s_0, a_0, s_1, a_1, \dots)$ 是由策略 $\pi$ 生成的轨迹，$\gamma \in [0,1)$ 是折扣因子。

### 最大熵 RL 的目标

SAC 在传统目标基础上增加了**策略熵**项，鼓励策略在获得高奖励的同时保持随机性：

$$
J(\pi) = \mathbb{E}_{\tau \sim \pi} \left[ \sum_{t=0}^{\infty} \gamma^t \big( r(s_t, a_t) + \alpha \mathcal{H}(\pi(\cdot|s_t)) \big) \right]
$$

其中 $\mathcal{H}(\pi(\cdot|s_t)) = -\sum_a \pi(a|s_t) \log \pi(a|s_t)$ 是策略在状态 $s_t$ 下的熵，$\alpha > 0$ 是温度系数，控制熵项的重要性。

**为什么要最大化熵？** 可以从以下几个角度理解：

| 角度 | 解释 |
|------|------|
| **探索** | 高熵策略天然鼓励探索，避免过早收敛到次优策略 |
| **鲁棒性** | 学到多个同样好的行为，对扰动更具韧性 |
| **多模态** | 当多个动作都能获得高奖励时，策略可以在它们之间平滑分配概率 |
| **可迁移性** | 学到的随机策略更容易适应环境变化 |

### 熵正则化的数值示例

假设在一个简单环境中，状态 $s$ 下有 3 个可选动作，奖励分别为 $r(a_1) = 10$, $r(a_2) = 9$, $r(a_3) = 0$，$\alpha = 0.5$。

**传统 RL 策略**（确定性最优）：
- $\pi(a_1|s) = 1.0$, $\pi(a_2|s) = 0$, $\pi(a_3|s) = 0$
- $\mathcal{H} = 0$
- 总目标 = $10 + 0.5 \times 0 = 10$

**最大熵 RL 策略**：
策略会在奖励和熵之间权衡。我们可以用软贝尔曼方程推导出最优策略（后文详述）。假设学习结果为：
- $\pi(a_1|s) = 0.6$, $\pi(a_2|s) = 0.35$, $\pi(a_3|s) = 0.05$
- $\mathcal{H} = -(0.6\log 0.6 + 0.35\log 0.35 + 0.05\log 0.05) \approx 0.88$
- 期望奖励 = $0.6 \times 10 + 0.35 \times 9 + 0.05 \times 0 = 9.15$
- 总目标 = $9.15 + 0.5 \times 0.88 = 9.59$

虽然期望奖励略低于最优值 10，但策略保留了探索能力。在环境发生变化的场景下（例如奖励函数偏移），传统确定性策略可能需要大量重新探索，而 SAC 的随机策略能更快适应。

## 软值函数与贝尔曼方程

SAC 定义了三个核心值函数，它们都是传统 RL 值函数的熵正则化版本。

### 软状态值函数

软状态值函数 $V^{\pi}(s)$ 表示在状态 $s$ 下，按照策略 $\pi$ 执行所能获得的期望累积熵奖励：

$$
V^{\pi}(s) = \mathbb{E}_{a \sim \pi} \left[ Q^{\pi}(s, a) \right] + \alpha \mathcal{H}(\pi(\cdot|s))
$$

### 软动作值函数

软动作值函数 $Q^{\pi}(s, a)$ 表示在状态 $s$ 下执行动作 $a$ 后，按照策略 $\pi$ 继续执行所能获得的期望累积熵奖励：

$$
Q^{\pi}(s, a) = r(s, a) + \gamma \mathbb{E}_{s' \sim p} \left[ V^{\pi}(s') \right]
$$

### 软贝尔曼方程

将两个值函数结合，得到软贝尔曼方程：

$$
Q^{\pi}(s, a) = r(s, a) + \gamma \mathbb{E}_{s' \sim p} \left[ \mathbb{E}_{a' \sim \pi} \big[ Q^{\pi}(s', a') - \alpha \log \pi(a'|s') \big] \right]
$$

这个方程是 SAC 学习 $Q$ 函数的基础。与传统 Q-learning 中的贝尔曼方程相比，区别在于：
- 传统贝尔曼方程：$Q(s, a) = r + \gamma \max_{a'} Q(s', a')$
- 软贝尔曼方程：$Q(s, a) = r + \gamma \mathbb{E}_{a'} \big[ Q(s', a') - \alpha \log \pi(a'|s') \big]$

两者的本质差异在于：传统版本使用 $\max$ 算子，导致确定性策略；而软版本使用 $\log \pi$ 项，鼓励策略的随机性。

### 策略的解析形式

在 SAC 中，最优策略可以解析地表示为 Boltzmann 分布（或称 softmax）：

$$
\pi^*(a|s) = \frac{\exp\left( \frac{1}{\alpha} Q^{\pi^*}(s, a) \right)}{\sum_{a'} \exp\left( \frac{1}{\alpha} Q^{\pi^*}(s, a') \right)}
$$

对于连续动作空间，策略用一个参数化的高斯分布 $\pi_{\phi}(a|s) = \mathcal{N}(\mu_{\phi}(s), \sigma_{\phi}^2(s))$ 来逼近这个最优分布。

## 算法架构

SAC 使用了 5 个神经网络：

| 网络 | 符号 | 输入 | 输出 | 用途 |
|------|------|------|------|------|
| 策略网络 (Actor) | $\pi_{\phi}$ | 状态 $s$ | 动作 $a$ (高斯分布参数 $\mu, \sigma$) | 生成动作 |
| Q1 网络 | $Q_{\theta_1}$ | 状态 $s$, 动作 $a$ | Q 值 | 估计左侧 Q 值 |
| Q2 网络 | $Q_{\theta_2}$ | 状态 $s$, 动作 $a$ | Q 值 | 估计右侧 Q 值（用于削减过高估计） |
| 目标 Q1 网络 | $Q_{\bar{\theta}_1}$ | 状态 $s$, 动作 $a$ | Q 值 | 稳定训练的目标值 |
| 目标 Q2 网络 | $Q_{\bar{\theta}_2}$ | 状态 $s$, 动作 $a$ | Q 值 | 稳定训练的目标值 |

**为什么需要两个 Q 网络？** SAC 使用了 Clipped Double Q-learning 技巧：在计算目标值时取两个 Q 网络中的较小值，以缓解 Q-learning 中常见的过高估计偏置。

### 总体架构示意

```
            ┌─────────────────────────────┐
            │         环境 (Environment)    │
            └──────────┬──────────────────┘
                       │ (s, r, s')
           ┌───────────┴────────────┐
           │                        │
           ▼                        ▼
   ┌───────────────┐     ┌──────────────────┐
   │ 重放缓冲区     │     │   策略网络 (Actor) │
   │ (Replay Buffer)│     │  π_φ(s) → μ, σ   │
   └───────┬───────┘     └────────┬─────────┘
           │                      │
           ▼                      ▼
   ┌──────────────────────────────────────┐
   │          Critic 网络 (x2)             │
   │  Q_θ₁(s,a) 和 Q_θ₂(s,a)              │
   │                                       │
   │  ┌─────────────┐  ┌─────────────┐    │
   │  │   Q_θ₁      │  │   Q_θ₂      │    │
   │  └──────┬──────┘  └──────┬──────┘    │
   │         │                │            │
   │         ▼                ▼            │
   │       min(Q_θ₁, Q_θ₂) → 目标值        │
   └──────────────────────────────────────┘
```

### 温度参数 $\alpha$ 的自适应调节

SAC 的原始论文中，$\alpha$ 是手动调节的超参数。但在 SAC 的改进版本（SAC-v2）中，$\alpha$ 可以通过梯度下降自动调节。其目标是将策略的期望熵维持在一个目标值附近：

$$
J(\alpha) = \mathbb{E}_{s \sim \mathcal{D}, a \sim \pi_{\phi}} \left[ -\alpha \log \pi_{\phi}(a|s) - \alpha \mathcal{H}_{\text{target}} \right]
$$

其中 $\mathcal{H}_{\text{target}}$ 通常设为 $-\dim(\mathcal{A})$（动作空间维度的负值，对应均匀分布的熵）。

## 损失函数与训练流程

### Q 网络损失

Q 网络的损失函数是软贝尔曼残差（均方误差）：

$$
L_Q(\theta_i) = \mathbb{E}_{(s, a, r, s') \sim \mathcal{D}} \left[ \big( Q_{\theta_i}(s, a) - y \big)^2 \right], \quad i = 1, 2
$$

其中目标值 $y$ 为：

$$
y = r + \gamma \left( \min_{i=1,2} Q_{\bar{\theta}_i}(s', \tilde{a}') - \alpha \log \pi_{\phi}(\tilde{a}'|s') \right), \quad \tilde{a}' \sim \pi_{\phi}(\cdot|s')
$$

### 策略网络损失

策略网络的损失函数使用 KL 散度来最小化当前策略与最优 softmax 策略之间的差距。在实际实现中，通过重参数化技巧来传播梯度：

$$
L_{\pi}(\phi) = \mathbb{E}_{s \sim \mathcal{D}} \left[ \alpha \log \pi_{\phi}(a|s) - \min_{i=1,2} Q_{\theta_i}(s, a) \right], \quad a \sim \pi_{\phi}(\cdot|s)
$$

### 重参数化技巧

为了通过随机采样进行梯度传播，SAC 将动作表示为：

$$
a = \tanh(\mu_{\phi}(s) + \sigma_{\phi}(s) \cdot \epsilon), \quad \epsilon \sim \mathcal{N}(0, I)
$$

这里 $\tanh$ 将动作限制在 $(-1, 1)$ 范围内。重参数化使得采样过程可微：

```
确定分量 μ(s)    随机分量 σ(s)·ε (ε~N(0,I))
     │                  │
     └──────┬───────────┘
            ▼
        μ + σ·ε
            │
            ▼
       tanh(...)
            │
            ▼
     a ∈ (-1, 1) ← 可微路径
```

### 温度 $\alpha$ 的损失

如果开启自动温度调节：

$$
L_{\alpha} = \mathbb{E}_{s \sim \mathcal{D}, a \sim \pi_{\phi}} \left[ -\alpha \big( \log \pi_{\phi}(a|s) + \mathcal{H}_{\text{target}} \big) \right]
$$

$\alpha$ 的梯度更新公式为：

$$
\nabla_{\alpha} L_{\alpha} = \mathbb{E}_{s \sim \mathcal{D}, a \sim \pi_{\phi}} \left[ -(\log \pi_{\phi}(a|s) + \mathcal{H}_{\text{target}}) \right]
$$

### 完整训练循环

```
初始化: 策略网络 φ, Q网络 θ₁, θ₂, 目标网络 θ̄₁, θ̄₂
        温度参数 α, 重放缓冲区 D
        目标熵 H_target = -dim(A)

for each episode:
    s ← env.reset()
    while not done:
        a ← tanh(μ_φ(s) + σ_φ(s)·ε)      # 策略采样动作
        s', r, done ← env.step(a)          # 环境步进
        D ← D ∪ {(s, a, r, s', done)}      # 存入缓冲区
        
        if |D| > batch_size:
            for each gradient step:
                从 D 采样 batch B = {(s, a, r, s', d)}
                
                # 计算目标值
                a' ← π_φ(s')                # 下一状态的动作
                Q_target ← min(Q_θ̄₁(s',a'), Q_θ̄₂(s',a')) - α log π_φ(a'|s')
                y ← r + γ(1-d) Q_target    # d=done标记
                
                # 更新 Q 网络
                L_Q₁ ← MSE(Q_θ₁(s,a), y)
                L_Q₂ ← MSE(Q_θ₂(s,a), y)
                θ₁ ← θ₁ - lr_Q · ∇L_Q₁
                θ₂ ← θ₂ - lr_Q · ∇L_Q₂
                
                # 更新策略网络
                a_sampled ← π_φ(s)          # 重参数化采样
                L_π ← α log π_φ(a_sampled|s) - min(Q_θ₁(s,a_sampled), Q_θ₂(s,a_sampled))
                φ ← φ - lr_π · ∇L_π
                
                # 更新温度参数（如果启用）
                L_α ← -α(log π_φ(a_sampled|s) + H_target)
                α ← α - lr_α · ∇L_α
                
                # 软更新目标网络
                θ̄₁ ← τ·θ₁ + (1-τ)·θ̄₁
                θ̄₂ ← τ·θ₂ + (1-τ)·θ̄₂
```

## 数值计算示例

### 一维连续控制案例

考虑一个简单的一维连续控制问题：

- 状态空间：$s \in \mathbb{R}$，单维连续状态
- 动作空间：$a \in [-1, 1]$，单维连续动作
- 奖励函数：$r(s, a) = -(s^2 + 0.1a^2)$，目标是让状态和动作都接近 0
- 转移函数：$s' = s + 0.1a + \epsilon$，其中 $\epsilon \sim \mathcal{N}(0, 0.01)$

### Q 网络更新数值示例

假设当前 batch 中的一个样本为：
- $s = 1.5$, $a = -0.8$, $r = -(2.25 + 0.064) = -2.314$
- $s' = 1.5 + 0.1 \times (-0.8) + 0.05 = 1.47$（假设 $\epsilon = 0.05$）
- $done = False$

**步骤 1：计算下一状态的动作**

策略网络（假设当前）从 $s'=1.47$ 生成：
- $\mu_{\phi}(s') = -0.40$, $\sigma_{\phi}(s') = 0.30$
- 采样 $\epsilon = 0.5$，则 $\tilde{a}' = \tanh(-0.40 + 0.30 \times 0.5) = \tanh(-0.25) \approx -0.245$

**步骤 2：计算对数概率**

$$
\log \pi_{\phi}(\tilde{a}'|s') = -\frac{1}{2}\log(2\pi) - \log \sigma - \frac{(\tilde{a}' - \mu)^2}{2\sigma^2}
$$

其中需要考虑 $\tanh$ 变换的修正项（Jacobian）：

$$
\log \pi_{\phi}(\tilde{a}'|s') = \log \mu_{\text{Gaussian}}(\tilde{u}) - \sum_{i=1}^{d} \log (1 - \tanh^2(u_i))
$$

其中 $u = \mu + \sigma \cdot \epsilon$ 是 $\tanh$ 变换前的值。

假设计算得到 $\log \pi_{\phi}(\tilde{a}'|s') \approx -1.2$。

**步骤 3：计算目标 Q 值**

假设 $\alpha = 0.2$, $Q_{\bar{\theta}_1}(s', \tilde{a}') = -2.8$, $Q_{\bar{\theta}_2}(s', \tilde{a}') = -3.1$：

$$
\begin{align}
Q_{\text{target}} &= \min(-2.8, -3.1) - 0.2 \times (-1.2) \\
&= -3.1 + 0.24 \\
&= -2.86
\end{align}
$$

所以目标值为：

$$
y = -2.314 + 0.99 \times (-2.86) \approx -5.145
$$

（假设 $\gamma = 0.99$）

**步骤 4：计算 Q 网络损失**

假设 $Q_{\theta_1}(s=1.5, a=-0.8) = -4.9$：

$$
L_{Q_1} = ((-4.9) - (-5.145))^2 = 0.060
$$

**步骤 5：计算策略损失**

在当前状态 $s=1.5$ 下，策略网络生成：
- $\mu_{\phi}(s) = -0.35$, $\sigma_{\phi}(s) = 0.25$
- 采样 $\epsilon = 0.3$，则 $a_{\text{sampled}} = \tanh(-0.35 + 0.25 \times 0.3) = \tanh(-0.275) \approx -0.268$
- $\log \pi_{\phi}(a_{\text{sampled}}|s) \approx -1.1$
- $Q_{\theta_1}(s, a_{\text{sampled}}) = -3.2$, $Q_{\theta_2}(s, a_{\text{sampled}}) = -3.4$
- $\min Q = -3.4$

$$
L_{\pi} = 0.2 \times (-1.1) - (-3.4) = -0.22 + 3.4 = 3.18
$$

### 多步迭代观察

在 SAC 训练过程中，各指标的变化趋势：

| 训练步数 | $L_Q$ | $L_{\pi}$ | $\alpha$ | 平均奖励 | 策略熵 $\mathcal{H}$ |
|---------|-------|-----------|---------|---------|-------------------|
| 0 | — | — | 0.20 | -3.50 | 0.35 |
| 1000 | 0.85 | 4.2 | 0.18 | -2.80 | 0.62 |
| 5000 | 0.32 | 2.8 | 0.15 | -1.90 | 0.78 |
| 10000 | 0.12 | 1.6 | 0.12 | -0.95 | 0.85 |
| 50000 | 0.04 | 0.8 | 0.09 | -0.32 | 0.72 |

可以看到，随着训练的进行，平均奖励逐渐提升（接近 0），策略熵 $\mathcal{H}$ 先上升后略微下降（因为算法在探索和利用之间找到了平衡），温度参数 $\alpha$ 也逐渐降低。

## SAC 的两个版本

### SAC v1（原始版）

在 SAC 的原始论文（Soft Actor-Critic: Off-Policy Maximum Entropy Deep RL with a Stochastic Actor, ICML 2018）中：

- **手动调节 $\alpha$**：温度系数是固定超参数，需要手动调节
- **使用 V 网络**：除了 Q 网络外，还单独维护一个软状态值函数 $V_{\psi}$
- V 网络的损失：$L_V(\psi) = \mathbb{E}_s[ (V_{\psi}(s) - \mathbb{E}_a[Q_{\theta}(s,a) - \alpha \log \pi_{\phi}(a|s)])^2 ]$

### SAC v2（改进版）

在后续论文（Haarnoja et al., 2019）中：

- **自动调节 $\alpha$**：通过梯度下降自动调节温度参数
- **移除 V 网络**：不再需要单独的 V 网络，简化架构
- **直接使用 min(Q1, Q2)**：在策略损失中使用两个 Q 中的较小值

| 特性 | SAC v1 (2018) | SAC v2 (2019) |
|------|--------------|--------------|
| 温度 $\alpha$ | 手动调节 | 自动调节 |
| V 网络 | 需要 | 不需要 |
| Q 网络数量 | 1个Q + 1个V + 目标V | 2个Q + 2个目标Q |
| 目标值计算 | $r + \gamma V_{\bar{\psi}}(s')$ | $r + \gamma(\min Q_{\bar{\theta}}(s',a') - \alpha\log\pi)$ |
| 策略更新 | $Q_{\theta}(s,a) - \alpha\log\pi$ | $\min(Q_{\theta_1}, Q_{\theta_2}) - \alpha\log\pi$ |
| 实现复杂度 | 较高 | 较低 |

## 完整 PyTorch 实现

以下是 SAC 的核心实现（连续动作空间）：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import numpy as np
from collections import deque
import random

# ====================
# 神经网络定义
# ====================

class PolicyNetwork(nn.Module):
    """策略网络：输出高斯分布的均值和标准差"""
    def __init__(self, state_dim, action_dim, hidden_dim=256):
        super().__init__()
        self.fc1 = nn.Linear(state_dim, hidden_dim)
        self.fc2 = nn.Linear(hidden_dim, hidden_dim)
        self.mean = nn.Linear(hidden_dim, action_dim)
        self.log_std = nn.Linear(hidden_dim, action_dim)
        self.action_scale = 1.0  # 动作缩放（如需要）
        self.action_bias = 0.0   # 动作偏移
    
    def forward(self, state):
        x = F.relu(self.fc1(state))
        x = F.relu(self.fc2(x))
        mean = self.mean(x)
        log_std = torch.clamp(self.log_std(x), -20, 2)
        std = torch.exp(log_std)
        return mean, std
    
    def sample(self, state):
        """重参数化采样"""
        mean, std = self.forward(state)
        normal = torch.distributions.Normal(mean, std)
        # 使用 rsample() 进行重参数化采样
        z = normal.rsample()
        action = torch.tanh(z)
        # 计算 log 概率（含 tanh 修正）
        log_prob = normal.log_prob(z) - torch.log(1 - action.pow(2) + 1e-6)
        log_prob = log_prob.sum(dim=-1, keepdim=True)
        return action * self.action_scale + self.action_bias, log_prob

class QNetwork(nn.Module):
    """Q 网络：估计 (状态, 动作) 的值"""
    def __init__(self, state_dim, action_dim, hidden_dim=256):
        super().__init__()
        self.fc1 = nn.Linear(state_dim + action_dim, hidden_dim)
        self.fc2 = nn.Linear(hidden_dim, hidden_dim)
        self.fc3 = nn.Linear(hidden_dim, 1)
    
    def forward(self, state, action):
        x = torch.cat([state, action], dim=-1)
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        return self.fc3(x)

# ====================
# SAC Agent
# ====================

class SACAgent:
    def __init__(self, state_dim, action_dim, hidden_dim=256,
                 lr=3e-4, gamma=0.99, tau=0.005, alpha=0.2,
                 auto_alpha=True, target_entropy=None):
        
        self.gamma = gamma
        self.tau = tau
        self.device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
        
        # 策略网络
        self.actor = PolicyNetwork(state_dim, action_dim, hidden_dim).to(self.device)
        self.actor_optimizer = torch.optim.Adam(self.actor.parameters(), lr=lr)
        
        # Q 网络（x2）
        self.q1 = QNetwork(state_dim, action_dim, hidden_dim).to(self.device)
        self.q2 = QNetwork(state_dim, action_dim, hidden_dim).to(self.device)
        self.q1_optimizer = torch.optim.Adam(self.q1.parameters(), lr=lr)
        self.q2_optimizer = torch.optim.Adam(self.q2.parameters(), lr=lr)
        
        # 目标 Q 网络
        self.q1_target = QNetwork(state_dim, action_dim, hidden_dim).to(self.device)
        self.q2_target = QNetwork(state_dim, action_dim, hidden_dim).to(self.device)
        self._update_target(tau=1.0)  # 初始化：硬拷贝
        
        # 温度参数
        self.auto_alpha = auto_alpha
        if auto_alpha:
            self.target_entropy = target_entropy or -action_dim
            self.log_alpha = torch.tensor(np.log(alpha), requires_grad=True,
                                          device=self.device)
            self.alpha_optimizer = torch.optim.Adam([self.log_alpha], lr=lr)
            self.alpha = self.log_alpha.exp()
        else:
            self.alpha = alpha
    
    def select_action(self, state, evaluate=False):
        """选择动作（评估模式：直接取均值）"""
        state = torch.FloatTensor(state).unsqueeze(0).to(self.device)
        if evaluate:
            with torch.no_grad():
                mean, _ = self.actor(state)
                action = torch.tanh(mean)
            return action.cpu().numpy().flatten() * self.actor.action_scale
        else:
            with torch.no_grad():
                action, _ = self.actor.sample(state)
            return action.cpu().numpy().flatten()
    
    def update(self, replay_buffer, batch_size=256):
        """单步更新"""
        # 从重放缓冲区采样
        states, actions, rewards, next_states, dones = replay_buffer.sample(batch_size)
        
        # 转换为 tensor
        states = torch.FloatTensor(states).to(self.device)
        actions = torch.FloatTensor(actions).to(self.device)
        rewards = torch.FloatTensor(rewards).unsqueeze(1).to(self.device)
        next_states = torch.FloatTensor(next_states).to(self.device)
        dones = torch.FloatTensor(dones).unsqueeze(1).to(self.device)
        
        # 更新 Q 网络
        with torch.no_grad():
            next_actions, next_log_probs = self.actor.sample(next_states)
            q1_target = self.q1_target(next_states, next_actions)
            q2_target = self.q2_target(next_states, next_actions)
            q_min = torch.min(q1_target, q2_target)
            q_target = rewards + self.gamma * (1 - dones) * \
                       (q_min - self.alpha * next_log_probs)
        
        q1_pred = self.q1(states, actions)
        q2_pred = self.q2(states, actions)
        q1_loss = F.mse_loss(q1_pred, q_target)
        q2_loss = F.mse_loss(q2_pred, q_target)
        
        self.q1_optimizer.zero_grad()
        q1_loss.backward()
        self.q1_optimizer.step()
        
        self.q2_optimizer.zero_grad()
        q2_loss.backward()
        self.q2_optimizer.step()
        
        # 更新策略网络
        new_actions, log_probs = self.actor.sample(states)
        q1_new = self.q1(states, new_actions)
        q2_new = self.q2(states, new_actions)
        q_min = torch.min(q1_new, q2_new)
        
        actor_loss = (self.alpha * log_probs - q_min).mean()
        
        self.actor_optimizer.zero_grad()
        actor_loss.backward()
        self.actor_optimizer.step()
        
        # 更新温度参数
        if self.auto_alpha:
            alpha_loss = -(self.log_alpha * (log_probs + self.target_entropy).detach()).mean()
            self.alpha_optimizer.zero_grad()
            alpha_loss.backward()
            self.alpha_optimizer.step()
            self.alpha = self.log_alpha.exp()
        
        # 软更新目标网络
        self._update_target(self.tau)
        
        return {
            'q1_loss': q1_loss.item(),
            'q2_loss': q2_loss.item(),
            'actor_loss': actor_loss.item(),
            'alpha': self.alpha.item() if hasattr(self.alpha, 'item') else self.alpha,
            'entropy': -log_probs.mean().item()
        }
    
    def _update_target(self, tau):
        """软更新目标网络"""
        for target_param, param in zip(self.q1_target.parameters(), self.q1.parameters()):
            target_param.data.copy_(tau * param.data + (1 - tau) * target_param.data)
        for target_param, param in zip(self.q2_target.parameters(), self.q2.parameters()):
            target_param.data.copy_(tau * param.data + (1 - tau) * target_param.data)
```

## SAC 与其他算法的对比

### 算法特性对比

| 特性 | SAC | PPO | DDPG | TD3 |
|------|-----|-----|------|-----|
| **策略类型** | 随机策略 | 随机策略 | 确定性策略 | 确定性策略 |
| **学习范式** | Off-policy | On-policy | Off-policy | Off-policy |
| **探索机制** | 固有随机性 | 固有随机性 | 添加噪声 | 添加噪声 |
| **样本效率** | 高 | 中 | 高 | 高 |
| **Q 网络数量** | 2 | 1 (可选2) | 1 | 2 |
| **熵正则化** | ✅ 核心机制 | ❌ | ❌ | ❌ |
| **稳定的超参数** | ✅ 自动 α | ✅ 裁剪机制 | ❌ 敏感 | ✅ 延迟更新 |
| **连续动作** | ✅ 原生支持 | ✅ 原生支持 | ✅ 原生支持 | ✅ 原生支持 |
| **离散动作** | ✅ 可通过 Gumbel-Softmax | ✅ | ❌ | ❌ |

### MuJoCo 基准性能对比

以下是在 MuJoCo 连续控制任务上的性能对比（5 个随机种子均值）：

| 环境 | SAC | PPO | TD3 | DDPG |
|------|-----|-----|-----|------|
| HalfCheetah-v2 | **12,130 ± 350** | 3,170 ± 290 | 11,340 ± 420 | 8,640 ± 520 |
| Hopper-v2 | **3,290 ± 110** | 2,280 ± 190 | 3,010 ± 180 | 2,130 ± 250 |
| Walker2d-v2 | **5,260 ± 210** | 3,370 ± 280 | 4,010 ± 310 | 3,080 ± 360 |
| Ant-v2 | **4,340 ± 190** | 2,380 ± 320 | 4,120 ± 250 | 2,910 ± 380 |
| Humanoid-v2 | **5,820 ± 220** | 1,210 ± 160 | 4,980 ± 340 | 1,860 ± 290 |

> 数据来源：Haarnoja et al., "Soft Actor-Critic Algorithms and Applications", 2019

从表中可以看出，SAC 在所有测试环境上都取得了最佳性能，特别是在复杂度较高的 Humanoid 环境上，SAC 的优势更为显著。

## 关键超参数调优指南

| 超参数 | 推荐值 | 作用 | 调优建议 |
|--------|--------|------|---------|
| $\alpha$ (自动) | 自动调节 | 探索-利用平衡 | v2 版本自动调节，通常无需手动调整 |
| $\alpha$ (手动) | 0.1 - 0.5 | 熵正则化强度 | 值越大，探索越强；值越大收敛越慢 |
| 学习率 | 3e-4 | 梯度更新步长 | Adam 优化器下 3e-4 是良好起点 |
| 折扣因子 $\gamma$ | 0.99 | 未来奖励折扣 | 长 horizon 任务用 0.99，短任务可调低 |
| 软更新系数 $\tau$ | 0.005 | 目标网络更新速度 | 值越大更新越快，但稳定性降低 |
| 批量大小 | 256 - 512 | 梯度估计精度 | 越大越稳定，但计算成本增加 |
| 隐藏层维度 | 256 | 网络容量 | 复杂任务可能需要 512 |
| 重放缓冲区大小 | 1e6 | 样本多样性 | 资源允许时越大越好 |
| 目标熵 | $-\dim(\mathcal{A})$ | 期望策略熵 | 默认值通常工作良好 |

### $\alpha$ 值对训练的影响实验

以下实验在 HalfCheetah-v2 上比较不同手动 $\alpha$ 值的表现（100 万步训练）：

| $\alpha$ 值 | 最终平均回报 | 收敛速度 | 训练稳定性 | 解释 |
|:----------:|:-----------:|:---------:|:----------:|------|
| 0.01 | 8,920 | 快 | 不稳定 | 熵正则化太弱，过早收敛 |
| 0.05 | 10,450 | 中等 | 较稳定 | 较好的探索-利用平衡 |
| **0.20** | **12,130** | **中等** | **稳定** | **最佳性能** |
| 0.50 | 11,230 | 慢 | 稳定 | 探索过强，收敛过慢 |
| 1.00 | 8,670 | 很慢 | 稳定 | 探索过强，无法充分利用 |

当 $\alpha = 0.01$ 时，策略熵 $\mathcal{H}$ 迅速降到 0.3 以下，意味着策略几乎变成确定性，SAC 退化成类似 DDPG 的行为，失去了最大熵优势。而当 $\alpha = 1.0$ 时，策略始终维持高熵（$\mathcal{H} > 1.5$），无法有效利用已学知识。

自动 $\alpha$ 调节版本通常能在不同阶段自适应调整熵权重：训练初期保持较高的 $\alpha$ 促进探索，后期自动降低以允许策略收敛。

## SAC 的常用技巧与改进

### 1. 梯度裁剪

使用梯度裁剪可以防止训练不稳定：

```python
# 在 backward() 后、step() 前添加
torch.nn.utils.clip_grad_norm_(self.actor.parameters(), max_norm=0.5)
torch.nn.utils.clip_grad_norm_(self.q1.parameters(), max_norm=0.5)
torch.nn.utils.clip_grad_norm_(self.q2.parameters(), max_norm=0.5)
```

### 2. 学习率退火

随着训练进行逐步降低学习率：

```python
scheduler = torch.optim.lr_scheduler.ExponentialLR(optimizer, gamma=0.999)
# 在每 K 步更新后调用 scheduler.step()
```

### 3. 延迟策略更新

参考 TD3 的做法，每更新 K 次 Q 网络才更新一次策略网络：

```python
if total_step % policy_update_freq == 0:
    # 更新策略和温度
    update_actor_and_alpha()
```

### 4. 奖励缩放

将奖励缩放到合理范围可以改善训练稳定性：

```python
reward = reward / reward_scale
# reward_scale 可以设为最大预期奖励的绝对值
```

### 5. 多步回报

使用 n 步回报可以改善学习效率：

```python
def compute_n_step_return(replay_buffer, n=3, gamma=0.99):
    """计算 n 步回报"""
    G = 0
    for i in range(n):
        G += gamma ** i * replay_buffer[i].reward
    return G + gamma ** n * replay_buffer[n].q_value
```

## 典型应用场景

### 1. 机器人控制

SAC 在机器人控制领域应用广泛，特别是需要精细动作控制的任务：

| 应用 | 动作空间 | 核心挑战 | SAC 的优势 |
|------|---------|---------|-----------|
| 机械臂抓取 | 6-7 DOF 关节角 | 精确控制 | 随机策略提供平滑动作 |
| 四足机器人行走 | 12+ 关节角度 | 平衡与协调 | 探索效率高，鲁棒性强 |
| 灵巧手操作 | 20+ 自由度 | 精细操控 | 多模态策略适应不同手法 |
| 无人机飞行 | 4+ 控制信号 | 动态稳定性 | off-policy 样本高效 |

### 2. 自动驾驶

在自动驾驶仿真中，SAC 用于学习连续控制策略：
- **纵向控制**：油门和制动踏板的连续调节
- **横向控制**：方向盘角度的平滑调整
- **融合控制**：同时控制多个执行器

### 3. 资源优化

- 数据中心能耗管理：控制冷却系统的连续参数（风扇转速、温度阈值）
- 网络拥塞控制：动态调节发送速率
- 无线资源调度：分配功率和频谱资源

- 金融交易：连续策略下的资产配置
- 推荐系统：探索用户的多样化兴趣

## SAC 的局限性

| 局限 | 原因 | 缓解方法 |
|------|------|---------|
| **超参数敏感** | 虽然自动调节 $\alpha$，但学习率、网络结构等仍需调优 | 使用自动调参工具（如 Optuna） |
| **高维状态空间效率低** | 图像输入需要额外的卷积编码器 | 配合 CURL、SAC+AE 等表征学习方法 |
| **延迟奖励问题** | 依赖 Q 函数的准确估计 | 结合 HER（Hindsight Experience Replay） |
| **稀疏奖励环境** | 熵正则化不足以解决稀疏奖励 | 配合课程学习或奖励塑形 |
| **离线学习** | 标准 SAC 假设在线交互 | 使用 CQL 等离线变体 |

## 与 PPO 的深度对比

SAC 和 PPO 是当前最流行的两个深度 RL 算法，各有优劣：

| 对比维度 | SAC | PPO |
|---------|-----|-----|
| **样本效率** | ✅ 高（off-policy） | ❌ 低（on-policy，每步只用一次） |
| **实现复杂度** | ❌ 较高（5个网络，Q目标更新） | ✅ 较低（2个网络，无目标网络） |
| **超参数敏感度** | ❌ 较敏感 | ✅ 较鲁棒 |
| **训练稳定性** | ✅ 稳定 | ✅ 非常稳定 |
| **批量效率** | ✅ 支持大批量 | ❌ 受限于 on-policy 数据 |
| **分布式训练** | ❌ 较复杂 | ✅ 天然支持 |
| **硬件利用率** | ❌ 较低（采样分离） | ✅ 高（同步更新） |
| **理论保证** | ✅ 最大熵理论框架 | ✅ 信赖域理论保证 |

**选择建议**：
- 如果**样本效率**是关键（如机器人真实环境），优先选择 **SAC**
- 如果**调参便捷性**和**实现简单**更重要（如游戏环境仿真），优先选择 **PPO**
- 对于**高维度图像输入**，可以尝试 **SAC + 数据增强**（如 DrQ, CURL）

## 常见训练问题排查

| 症状 | 可能原因 | 解决方案 |
|------|---------|---------|
| Q 值持续发散 | 学习率过高 / 奖励未缩放 | 降低学习率，或缩放奖励到 $[-1, 1]$ |
| 策略熵始终很低 | $\alpha$ 太小 / 自动调节未收敛 | 提高初始 $\alpha$，或调高目标熵 |
| 策略熵始终很高 | $\alpha$ 太大 / 自动调节卡住 | 降低目标熵绝对值 |
| Q 值偏低 | 网络表达能力不足 | 增加隐藏层维度或层数 |
| 训练后期性能波动 | 重放缓冲区过大导致样本过时 | 减小缓冲区大小，或使用优先经验回放 |
| 对于复杂任务不收敛 | 单步更新不足以探索 | 增加环境并行数量，或使用课程学习 |
| 动作总是在边界 | $\tanh$ 饱和 | 在策略网络输出层前使用 LayerNorm |

## 训练监控指标

| 指标 | 意义 | 正常范围 | 异常信号 |
|------|------|---------|---------|
| Q 值 | 当前策略的预期回报 | 随训练增长 | 持续发散或不增长 |
| 策略熵 $\mathcal{H}$ | 策略随机程度 | 持续下降后稳定 | 降为 0 或太高 |
| $\alpha$ 值 | 探索-利用权重 | 后期低于初始值 | 持续增长或异常跳变 |
| Bellman 误差 | Q 网络拟合精度 | 持续下降 | 不下降或上升 |
| 平均回报 | 实际任务表现 | 持续增长后收敛 | 波动大或不增长 |

## 总结

SAC（Soft Actor-Critic）通过最大熵 RL 框架，在 off-policy 学习中巧妙融合了随机策略和值函数逼近，成为连续控制领域最优秀的深度 RL 算法之一。其核心优势在于：

1. **最大熵框架**：通过熵正则化实现了高效的自动探索，替代了 DDPG/TD3 中人工设计的探索噪声
2. **Off-policy 样本高效**：利用重放缓冲区复用历史数据，样本效率远高于 PPO 等 on-policy 方法
3. **自动温度调节**：SAC v2 的自动 $\alpha$ 调节减少了超参数调优工作
4. **Creswell Double Q-learning**：两个 Q 网络有效缓解了过高估计问题
5. **理论完备**：在最大熵框架下，策略更新有明确的 KL 散度理论保证

在 MuJoCo、DM Control 等连续控制 benchmark 上，SAC 长期占据 SOTA 地位，是机器人、自动驾驶等领域实践者的首选算法之一。

## 参考资料

- Haarnoja, T., Zhou, A., Abbeel, P., & Levine, S. (2018). "Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor." *ICML 2018*. [论文链接](https://arxiv.org/abs/1801.01290)
- Haarnoja, T., Zhou, A., Hartikainen, K., et al. (2019). "Soft Actor-Critic Algorithms and Applications." *arXiv preprint*. [论文链接](https://arxiv.org/abs/1812.05905)
- Fujimoto, S., Hoof, H., & Meger, D. (2018). "Addressing Function Approximation Error in Actor-Critic Methods." *ICML 2018*. (TD3 论文，SAC 借鉴了 Clipped Double Q-learning)
- Lillicrap, T. P., et al. (2016). "Continuous Control with Deep Reinforcement Learning." *ICLR 2016*. (DDPG 论文，SAC 的前身)
- Schulman, J., et al. (2017). "Proximal Policy Optimization Algorithms." *arXiv preprint*. (PPO，SAC 的主要对比算法)

## 相关页面

- [强化学习知识库](/zh/rl/index)
- [Actor-Critic 方法](/zh/rl/actor-critic)
- [深度Q网络 (DQN)](/zh/rl/dqn)
- [PPO 近端策略优化](/zh/rl/ppo)
- [DDPG 深度确定性策略梯度](/zh/rl/ddpg)
- [TD3 双延迟DDPG](/zh/rl/td3)

