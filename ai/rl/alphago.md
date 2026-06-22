---
title: "AlphaGo 与游戏 AI"
path: "ai/rl/alphago"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:46.131Z"
---
# AlphaGo 与游戏 AI

AlphaGo 是由 Google DeepMind 开发的人工智能围棋程序，2015 年 10 月首次击败职业棋手樊麾，2016 年 3 月以 4:1 击败世界冠军李世石，标志着 AI 在围棋领域首次超越人类顶级水平。随后 AlphaGo Zero（2017）和 AlphaZero（2017）进一步实现了"从零自学"的突破，将方法推广至国际象棋和将棋。这些里程碑不仅改写了游戏 AI 的历史，也深刻影响了深度强化学习的整个研究方向。

围棋的复杂度远超国际象棋和中国象棋：棋盘为 $19 \times 19$ 的网格，合法状态数约为 $10^{170}$，每一步的可选落子点位约 250 个，总博弈树复杂度约 $10^{761}$。相比之下，国际象棋仅约 $10^{46}$。正是这种天文数字般的搜索空间，使围棋成为检验 AI 能力的"圣杯"。

## 围棋的复杂度

### 状态空间与博弈树

围棋的搜索空间规模可以用以下关键指标衡量：

| 指标 | 围棋 | 国际象棋 | 中国象棋 | 日本将棋 |
|------|------|----------|----------|----------|
| 棋盘大小 | $19 \times 19$ | $8 \times 8$ | $9 \times 10$ | $9 \times 9$ |
| 合法状态数 | $\sim 10^{170}$ | $\sim 10^{47}$ | $\sim 10^{43}$ | $\sim 10^{71}$ |
| 平均分支因子 | $\sim 250$ | $\sim 35$ | $\sim 40$ | $\sim 80$ |
| 平均对局长度 | $\sim 150$ 手 | $\sim 40$ 步 | $\sim 50$ 步 | $\sim 60$ 步 |
| 博弈树复杂度 | $\sim 10^{761}$ | $\sim 10^{123}$ | $\sim 10^{85}$ | $\sim 10^{143}$ |

> 注：围棋的分支因子（250 种选择）使穷举搜索完全不可行。即使每秒评估 $10^{12}$ 个棋局，也需要 $10^{749}$ 年才能穷举所有可能。

### 围棋为何如此困难

围棋 AI 长期被视为 AI 领域的终极挑战，原因在于：

1. **搜索空间爆炸**：分支因子 250，搜索深度 150，朴素搜索需评估 $250^{150} \approx 10^{359}$ 个节点
2. **难以定义启发式函数**：不同于国际象棋中可以通过"子力总和"估算局面，围棋的局面对全局形状高度依赖
3. **缺少剪枝策略**：围棋的落子点几乎无法用规则提前排除（不像国际象棋的着法生成有明确规则限制）
4. **全局性**：一子的影响可以在几十步后体现于棋盘另一端

人类棋手依赖直觉（"棋感"）和各种模式的识别来快速定位关键着法。让 AI 学会这种"直觉"是 AlphaGo 的核心创新。

## AlphaGo 的架构

AlphaGo（即 AlphaGo Fan 版本）使用了**策略网络 + 价值网络 + 蒙特卡洛树搜索**的混合架构，是一项"深度学习 + 强化学习 + 树搜索"的系统工程创新。

### 整体架构概览

AlphaGo 的训练流程依次经过以下四个阶段，每个阶段为下一阶段提供基础：

```
第一阶段：监督学习（SL）
    ↓  策略网络 p_σ 训练：3000万盘人类对局，预测人类落子（57.0% accuracy）
第二阶段：快速走棋网络
    ↓  快速策略 p_π 训练：线性 softmax，2μs/棋，24.2% accuracy
第三阶段：强化学习（RL）
    ↓  RL策略网络 p_ρ 训练：自己与自己对弈，战胜SL网络（80%胜率）
第四阶段：价值网络
    ↓  价值网络 v_θ 训练：3000万自对弈局面，预测胜率（MSE = 0.226）
最终：整合为 MCTS 系统
```

### 第一阶段：监督学习策略网络（SL Policy Network）

架构：13 层卷积神经网络，每层包含约 200 个 $3 \times 3$ 或 $5 \times 5$ 卷积核，使用 ReLU 激活。

- **输入**：将 $19 \times 19$ 棋盘编码为 48 个特征平面
- **输出**：$19 \times 19 = 361$ 个位置的 softmax 概率分布
- **训练数据**：KGS Go Server 上的 3000 万盘人类对局
- **优化目标**：最大化人类落子的对数似然

$$
\mathcal{L}_{\text{SL}} = -\sum_{i} \log p_\sigma(a_i | s_i)
$$

**训练结果**：

| 指标 | 值 |
|------|-----|
| 准确率（Top-1） | 57.0% |
| 准确率（Top-3） | 75.5% |
| 每步推理时间 | 约 3ms（GPU） |

> 57% 的准确率意味着在 250 个落子点中，AI 能准确预判人类职业选择的概率超过一半。这在当时是围棋 AI 的最高水平。

### 快速走棋网络（Rollout Policy）

为了提高 MCTS 的评估速度，AlphaGo 额外训练了一个轻量级网络：

- **架构**：线性 softmax，仅使用 $3 \times 3$ 的局部特征和 3 个棋盘特征平面
- **速度**：每步仅需 2$\mu$s，是 SL 网络速度的 1500 倍
- **准确率**：24.2%（虽然远低于 SL 网络，但足够引导 Rollout 获得粗略估计）

### 第二阶段：强化学习策略网络（RL Policy Network）

从监督学习网络中初始化参数，然后通过自我对弈进行强化学习：

- 当前网络与自身先前一个随机版本对弈（保存过去 500 个检查点，随机选取对手）
- 使用策略梯度方法优化

$$
\nabla_\rho J = \mathbb{E}_{a \sim p_\rho(\cdot|s)} [\nabla_\rho \log p_\rho(a|s) \cdot (R(s) - v(s))]
$$

**实验结果**：

| 对比 | SL网络 vs RL网络 |
|------|-----------------|
| 胜率 | RL 网络胜率 > 80% |
| 棋风变化 | RL 网络学会了更激进的"打劫"和"封锁"策略 |

### 第三阶段：价值网络（Value Network）

- **架构**：与 SL 网络类似的 13 层 CNN，但输出层改为单神经元 tanh
- **输出**：$v_\theta(s) \in [-1, 1]$（+1 表示当前玩家必胜，-1 表示必败）
- **训练数据**：RL 策略网络自对弈 3000 万盘，仅保留每盘最后一手的局面
- **为了防止过拟合**：每盘棋只取一个局面进行训练

**损失函数（MSE）**：

$$
\mathcal{L}_{\text{Value}} = \frac{1}{n}\sum_{i=1}^n (v_\theta(s_i) - z_i)^2
$$

其中 $z_i \in \{-1, +1\}$ 是该盘棋的最终胜负结果。

**性能对比**：

| 评估方法 | 均方误差（MSE） | 与真实胜负的相关系数 |
|----------|----------------|---------------------|
| 价值网络 | 0.226 | 0.38 |
| Rollout 评估（100 次） | 0.226 | 0.38 |
| 纯 MCTS（无价值网络） | 0.376 | 0.18 |

> 价值网络与 100 次随机 Rollout 的评估精度相当，但速度快了超过 1000 倍。

### 蒙特卡洛树搜索（MCTS）

AlphaGo 的 MCTS 部分是整个系统的"决策中枢"，不仅使用价值网络评估叶节点，还利用策略网络指导搜索方向。搜索过程的四个阶段如下：

```
┌─────────────────────────────────────────────────────────────┐
│                     MCTS 单次模拟流程                        │
├─────────┬─────────┬──────────┬──────────┬───────────────────┤
│ 选择     │ 扩展    │ 价值评估  │ 反向传播  │                   │
│ (Select) │ (Expand)│ (Eval)   │ (Backup)  │                   │
├─────────┼─────────┼──────────┼──────────┼───────────────────┤
│ 从根节点 │ 选择Q+U│ 创建新节 │ a. 价值网 │ 将叶节点价值v     │
│ 开始，逐 │  最大  │ 点，用策 │  络评估   │ 沿路径反向更新   │
│ 层按公式 │ 的边   │ 略网络初 │ b. Rollout│ 所有节点的      │
│ 选择边   │         │ 始化先验  │  评估     │ Q(s,a) 值        │
└─────────┴─────────┴──────────┴──────────┴───────────────────┘
```

**选择阶段公式**：

在节点 $s$ 处选择动作 $a$ 以最大化：

$$
a = \arg\max_a \left[ Q(s, a) + u(s, a) \right]
$$

其中探索项 $u(s,a)$：

$$
u(s, a) = c_{puct} \cdot P(s,a) \cdot \frac{\sqrt{\sum_b N(s,b)}}{1+N(s,a)}
$$

参数说明：
- $Q(s,a)$：已统计的动作价值估计
- $P(s,a)$：策略网络输出的先验概率
- $N(s,a)$：该动作被选择的次数
- $c_{puct}$：探索常数，初始设为 5，控制探索强度

**叶节点评估**：采用价值网络与 Rollout 的加权平均：

$$
V(s_L) = (1 - \lambda) \cdot v_\theta(s_L) + \lambda \cdot z_L
$$

其中 $\lambda$ 取 0.5，$z_L$ 是快速 Rollout 的结果。

**搜索规模**：

| 版本 | 每次决策的模拟次数 | 搜索策略 |
|------|-------------------|---------|
| AlphaGo Fan | 约 1000 次 MCTS 模拟 | 分布式 40 个搜索线程，40 个 CPU + 8 个 GPU |
| AlphaGo Lee | 约 10000 次 MCTS 模拟 | 分布式 40 个搜索线程，48 个 TPU |
| AlphaGo Master | 约 20000 次 MCTS 模拟 | 单机 4 个 TPU |

### 神经网络架构的数值示例

让我们用一个简化的小棋盘（$5 \times 5$）来直观理解神经网络的运作：

**输入数据示例**：
```
棋盘状态（简化）：
  . . . . .       编码为 48 个特征平面
  . ○ . . .       ○ = 白子 → 特征平面 0
  . . ● . .       ● = 黑子 → 特征平面 1
  . . . . .       最近落子位置 → 特征平面 2
  . . . . .       气数 → 特征平面 3...
```

**策略网络输出示例**：
```
softmax 概率分布（5×5=25个位置）：
  [[0.01, 0.01, 0.02, 0.01, 0.01],
   [0.01, 0.08, 0.15, 0.03, 0.01],
   [0.02, 0.04, 0.12, 0.05, 0.02],
   [0.01, 0.06, 0.10, 0.03, 0.01],
   [0.01, 0.01, 0.02, 0.01, 0.01]]
   
概率和 = 1.00，最高概率位置(1,2) = 0.15，对应"星位"定式推荐
```

**MCTS 三个阶段的值演化（假设同一个局面）**：

| 模拟次数 | 节点 A 的 Q 值 | 节点 A 的 N | u(s,a) | U(s,a) = Q + u |
|----------|---------------|-------------|--------|----------------|
| 1 | 0 | 0 | 5.00 | 0 + 5.00 = 5.00 |
| 5 | 0.12 | 5 | 1.37 | 0.12 + 1.37 = 1.49 |
| 10 | 0.15 | 10 | 0.89 | 0.15 + 0.89 = 1.04 |
| 50 | 0.38 | 50 | 0.37 | 0.38 + 0.37 = 0.75 |
| 100 | 0.42 | 100 | 0.23 | 0.42 + 0.23 = 0.65 |
| 500 | 0.51 | 500 | 0.13 | 0.51 + 0.13 = 0.64 |

可以看到，随着模拟次数 $N$ 增加，探索项 $u$ 逐渐衰减，节点更依赖 $Q$ 值做出判断。

## 历代 AlphaGo 对比

### 一代 AlphaGo（AlphaGo Fan，2015）

2015 年 10 月，AlphaGo 以 5:0 战胜欧洲围棋冠军樊麾二段，成为首个在全尺寸棋盘上无让子击败职业棋手的计算机程序。此时，AlphaGo 使用了前面描述的完整四阶段训练流程。

**训练资源**：

| 组件 | 资源 |
|------|------|
| 训练硬件 | 176 个 GPU（分布式） |
| 监督学习数据 | 3000 万盘人类对局 |
| 强化学习数据 | 3000 万盘自对弈 |
| 价值网络数据 | 3000 万盘自对弈 |
| 搜索阶段 | 各 40 个搜索线程 + 8 GPU |

### AlphaGo Lee（2016）

2016 年 3 月，升级版 AlphaGo 以 4:1 击败韩国棋手李世石九段。核心改进包括：

- 训练了**双策略网络**：一个人类棋谱训练的 SL 网络 + 一个自我对弈训练的 RL 网络
- 使用**分布式 MCTS**：48 个 TPU + 大量 CPU 协同搜索
- 每次搜索模拟从 1000 次增加到 10000 次

**五盘对局详情**：

| 对局 | 日期 | 执棋 | 结果 | 手数 | 关键节点 |
|------|------|------|------|------|---------|
| 第 1 局 | 2016-03-09 | AlphaGo(黑) | AlphaGo 中盘胜 | 186 | 李世石低估 AI 中腹能力，AI 空城应劫 |
| 第 2 局 | 2016-03-10 | AlphaGo(白) | AlphaGo 中盘胜 | 211 | Move 37 五路拆二震惊棋界，破传统棋理 |
| 第 3 局 | 2016-03-12 | AlphaGo(黑) | AlphaGo 中盘胜 | 176 | AI 领先 3-0，锁定胜局 |
| 第 4 局 | 2016-03-13 | AlphaGo(白) | 李世石胜 | 180 | Move 78"挖"堪称妙手，AI 产生错觉 |
| 第 5 局 | 2016-03-15 | AlphaGo(黑) | AlphaGo 中盘胜 | 280 | AI 最后一刻弃子转换锁定胜局 |

> **Move 37 的深远影响**：第 2 局中，AlphaGo 在棋盘左侧五线"拆二"——这是一步从未被人类棋手认真考虑过的着法。职业棋手评论员当时认为这是一步失误，但后续复盘显示这步棋以超前的策略姿态奠定了局面优势，史称"AlphaGo 打破了围棋的美学认知"。

### AlphaGo Master（2017 年初）

2017 年 1 月，Master 版本以"Master"为网名在野狐围棋和弈城围棋上取得 60 连胜，击败了柯洁、朴廷桓、井山裕太等当时世界排名前十的所有棋手。

**关键改进**：
- 去除了 Rollout 网络，纯依赖深度神经网络评估
- 单机运行（仅使用 4 个 TPU）
- MCTS 模拟次数增加到约 20000 次
- 策略网络与价值网络合并为单一双头神经网络

**60 场比赛结果统计**：

| 对手群体 | 对局数 | 胜场 | 胜率 |
|----------|--------|------|------|
| 世界冠军 | 15 | 15 | 100% |
| 九段棋手 | 32 | 32 | 100% |
| 其他职业 | 13 | 13 | 100% |
| **总计** | **60** | **60** | **100%** |

### AlphaGo Zero（2017 年 10 月）

AlphaGo Zero 是 AlphaGo 系列的最大突破：**彻底脱离人类知识，完全从自我对弈中学习**。

**结构与算法的核心差异**：

| 方面 | AlphaGo (2016) | AlphaGo Zero (2017) |
|------|----------------|---------------------|
| 训练数据 | 人类棋谱 + 自对弈 | 完全自对弈（零人类数据） |
| 神经网络 | 两个独立网络（策略+价值） | 单一双头网络 |
| 输入特征 | 48 个人工设计特征平面 | 仅 17 个基本特征平面 |
| MCTS Rollout | 同时使用价值网络 + Rollout | 仅使用价值网络 |
| 训练方式 | 固定数据集，多阶段训练 | 在线自对弈，单端到端训练 |
| 训练时间 | 数月 | 仅 72 小时达到超越 AlphaGo Lee |
| 推理硬件 | 48 TPU（分布式） | 单机 4 TPU |

**零知识学棋的奇迹：3 天达到超越人类**：

AlphaGo Zero 在 40 天训练中的性能演进：

| 训练时间 | 自我对弈盘数 | 棋力水平 | 对 AlphaGo Lee 胜率 |
|----------|-------------|---------|-------------------|
| 0 小时 | 0 | 完全随机 | 0% |
| 12 小时 | 约 50 万盘 | 学会基本定式 | — |
| 24 小时 | 约 100 万盘 | 达到业余段位 | — |
| 36 小时 | 约 150 万盘 | 超过 AlphaGo Fan | 约 70% |
| 48 小时 | 约 200 万盘 | 接近职业水平 | 约 80% |
| 72 小时 | 约 300 万盘 | **超过 AlphaGo Lee** | **100% (100:0)** |
| 40 天 | 约 2900 万盘 | 超过 AlphaGo Master | 89% 对 Master |

**统一神经网络架构**：

AlphaGo Zero 使用 20 或 40 个 Residual Block（残差块），每个包含两个 $3 \times 3$ 卷积层，输入输出：

```
输入：17 个特征平面（19×19×17）
  │
  ▼
初始卷积块：256 个 3×3 滤波器 → BN → ReLU
  │
  ▼
残差塔 × 20 或 40
  ┌─────────────┐
  │ Conv 3×3 256→BN→ReLU    │
  │ Conv 3×3 256→BN          │
  │ + (残差连接) → ReLU      │
  └─────────────┘
  │
  ├──────────┬──────────────┐
  ▼          ▼              ▼
策略头：     价值头：
Conv 1×1 2→  Conv 1×1 1→
FC 362       FC 256 → FC 1
  │          │
softmax    tanh
  │          │
策略分布    胜率 v∈[-1,1]
(361位置)
```

**损失函数**：

$$
\mathcal{L} = (v_\theta - z)^2 - \pi^\top \log p_\theta + c \|\theta\|^2
$$

其中：
- $v_\theta$：网络预测的胜率
- $z$：实际对局结果 $\{-1, +1\}$
- $\pi$：MCTS 搜索后的改进策略
- $p_\theta$：网络输出的原始策略
- $c$：L2 正则化系数

**MCTS 在 AlphaGo Zero 中的简化**：

相比初代 AlphaGo，Zero 的 MCTS 删除了 Rollout 部分，直接将叶节点由神经网络价值代替：

$$
\text{叶节点价值} = v_\theta(s_L)
$$

选择阶段的 PUCT 公式变为：

$$
a = \arg\max_a \left[ Q(s,a) + c_{\text{puct}} \cdot P(s,a) \cdot \frac{\sqrt{\sum_b N(s,b)}}{1+N(s,a)} \right]
$$

其中 $\sqrt{\sum_b N(s,b)}$ 是总访问次数的平方根，鼓励探索访问次数少的动作。

### AlphaZero（2017 年 12 月）

AlphaZero 将 AlphaGo Zero 的方法推广到多个棋类游戏，证明**单一通用算法**可以在围棋、国际象棋和将棋中达到超人类水平。

**训练数据对比**：

| 游戏 | 训练时间 | 自对弈盘数 | 搜索模拟/步 | 胜负结果 |
|------|---------|-----------|------------|---------|
| 围棋 | 8 小时 | 约 50 万 | 800 | AlphaGo Zero 100:0 |
| 国际象棋 | 2 小时 | 约 45 万 | 800 | Stockfish 155:6 |
| 将棋 | 2 小时 | 约 45 万 | 800 | Elmo 93:7+ |

**AlphaZero 的核心参数**：

| 参数 | 国际象棋 | 将棋 | 围棋 |
|------|---------|------|------|
| 残差块数量 | 20 | 20 | 40 |
| 卷积滤波器 | 256 | 256 | 256 |
| 学习率 | 0.2 | 0.2 | 0.2 |
| $c_{\text{puct}}$ | 2.5 | 2.5 | 2.5 |
| 温度系数 $T$ | 1→0.1 | 1→0.1 | 1→0.1 |
| 训练轮数 | 700K | 700K | 700K |

## AlphaGo 对游戏 AI 的深远影响

### 技术遗产

AlphaGo 的影响远超围棋领域，它在以下方向开创了新局面：

1. **从监督到无监督**：AlphaGo Zero 证明，在规则明确的环境中，纯粹的自我对弈可以比人类专家学习更好
2. **MCTS + 深度神经网络**：这一结合成为许多规划类问题的通用范式
3. **策略迭代的稳定实践**：通过自对弈数据不断更新策略网络和价值网络
4. **RL 在分支搜索中的应用**：将强化学习作为大规模搜索树中的指导信号

### 在 Atari 游戏中的应用

DeepMind 的 DQN（2015）首次将 RL 应用到 Atari 2600 游戏中，提供了不同于 AlphaGo 的另一条路线：

| 特性 | AlphaGo/Zero | DQN |
|------|-------------|-----|
| 游戏类型 | 完全信息的回合制策略 | 实时执行的动作游戏 |
| 搜索方法 | MCTS | 无显式搜索，纯端到端 Q 学习 |
| 学习方式 | 策略迭代 + 自对弈 | Q 学习 + 经验回放 |
| 输入 | 19×19 的编码特征 | 84×84×4 的原始像素帧 |
| 输出 | 361 个落子点的概率分布 | 4-18 个离散动作的 Q 值 |

**Atari 基准上 DQN 的性能**：

| 游戏 | DQN 得分 | 人类专家 | 超越人类 |
|------|---------|---------|---------|
| Breakout | 401 | 31 | ✅ |
| Pong | 20.9 | 14.5 | ✅ |
| Space Invaders | 1976 | 1652 | ✅ |
| Seaquest | 5286 | 20182 | ❌ |
| Montezuma's Revenge | 0 | 4753 | ❌ |

### 后续游戏 AI 里程碑

**MuZero（2019）**：
MuZero 进一步扩展了 AlphaZero 的范式，**不需要知道游戏的规则**（不依赖环境模型）。它内部学习了一个隐式模型来预测价值、策略和奖励：

```
输入：过去观测
  │
  ▼
表征网络 hθ：将历史观测映射到隐状态 s⁰
  │
  ▼
动态网络 gθ：隐状态 sᵏ + 动作 aᵏ⁺¹ → 下一状态 sᵏ⁺¹
  │
  ▼
预测网络 fθ：隐状态 sᵏ → (策略 πᵏ, 价值 vᵏ)
```

MuZero 在围棋、国际象棋、将棋和 Atari 游戏上均达到了超越人类水平，证明了不依赖规则模型的通用规划能力。

| 游戏 | MuZero 评分 | 对比 AlphaZero |
|------|------------|---------------|
| 围棋 | AlphaZero 水平 | 同等（无需规则知识） |
| 国际象棋 | 与 AlphaZero 持平 | 同等 |
| 将棋 | 与 AlphaZero 持平 | 同等 |
| Atari 57 款 | 平均 154% 人类基线 | 无 AlphaZero 可比 |

### 具身 AI 与实时博弈的挑战

AlphaGo/AlphaZero 的成功虽然令人振奋，但它们的核心假设——**完全信息、回合制、确定性、完美规则定义**——限制了直接迁移到更广泛的现实世界问题：

| 特征 | 棋类游戏 | 现实任务（机器人、自动驾驶） |
|------|---------|-------------------------|
| 信息结构 | 完全信息（棋盘完全可见） | 部分可观测（传感器有限） |
| 时间结构 | 回合制 | 实时连续 |
| 动作空间 | 离散 361 维 | 连续高维（关节角度） |
| 规则定义 | 完美已知 | 未知或模糊 |
| 环境反馈 | 确定性的 | 随机的或未知 |
| 奖励 | 稀疏但明确（胜/负） | 需要精心设计的奖励函数 |

这正是为什么 AlphaGo 不只是"学会了下棋"——它验证了**深度神经网络 + 树搜索 + 自我对弈**这一范式的有效性，为后续在更复杂领域的应用铺平了道路。

## 开源项目与复现

### 开源实现

| 项目 | 语言 | 支持的游戏 | GitHub Stars | 特点 |
|------|------|-----------|-------------|------|
| Leela Zero | C++ | 围棋 | 5.2k | 近乎完美的 AlphaGo Zero 复现 |
| ELF OpenGo | C++/Python | 围棋 | 3.4k | Facebook AI 的 AlphaZero 复现 |
| Minigo | Python | 围棋 | 4.9k | Google 的轻量级 AlphaGo Zero 实现 |
| katago | C++ | 围棋 | 3.5k | 最先进的免费围棋 AI（MCTS + 训练增强） |
| Sabaki | JS/Electron | 围棋 GUI | 2.4k | 可视化对战平台 |
| Leela Chess Zero | C++ | 国际象棋 | 2.2k | AlphaZero 国际象棋实现 |

### Python 实现 MCTS（简化版）

```python
import math
import random
from collections import defaultdict

class MCTSNode:
    """蒙特卡洛树搜索节点"""
    def __init__(self, state, parent=None, action=None, prior=0):
        self.state = state          # 游戏状态
        self.parent = parent        # 父节点
        self.action = action        # 到达此节点的动作
        self.prior = prior          # 先验概率 P(s,a)
        self.visit_count = 0        # 访问次数 N(s,a)
        self.total_value = 0.0      # 累计价值 W(s,a)
        self.children = {}          # 子节点字典

    def is_expanded(self):
        return len(self.children) > 0

    def value(self):
        """平均价值 Q(s,a) = W/N"""
        if self.visit_count == 0:
            return 0
        return self.total_value / self.visit_count

    def ucb_score(self, c_puct=1.5):
        """PUCT 上界分数"""
        q_value = self.value()
        explore = c_puct * self.prior * math.sqrt(
            self.parent.visit_count) / (1 + self.visit_count)
        return q_value + explore

    def best_child(self, c_puct=1.5):
        """选择 UCB 分数最高的子节点"""
        return max(self.children.values(),
                   key=lambda child: child.ucb_score(c_puct))

    def select_leaf(self):
        """从根节点向下选择到叶节点"""
        node = self
        while node.is_expanded():
            node = node.best_child()
        return node

    def expand(self, action_probs):
        """扩展节点：为每个合法动作创建子节点"""
        for action, prob in action_probs.items():
            if action not in self.children:
                new_state = self.state.apply_action(action)
                self.children[action] = MCTSNode(
                    new_state, parent=self, action=action, prior=prob)

    def backup(self, value):
        """反向传播：沿路径更新价值和访问计数"""
        node = self
        while node is not None:
            node.visit_count += 1
            node.total_value += value
            value = -value  # 交替视角
            node = node.parent


def mcts_search(root_state, neural_network, num_simulations=800):
    """
    执行 MCTS 搜索，返回改进后的策略
    """
    root = MCTSNode(root_state)

    for _ in range(num_simulations):
        # 1. 选择叶节点
        leaf = root.select_leaf()

        # 2. 如果是终止状态
        if leaf.state.is_terminal():
            value = leaf.state.reward()  # +1 win, -1 lose
        else:
            # 3. 神经网络评估
            policy, value = neural_network.predict(leaf.state)
            # 4. 扩展叶节点
            leaf.expand(policy)

        # 5. 反向传播
        leaf.backup(value)

    # 6. 计算改进策略（归一化访问次数）
    policy = {}
    for action, child in root.children.items():
        policy[action] = child.visit_count
    total = sum(policy.values())
    policy = {a: n / total for a, n in policy.items()}

    return policy
```

## 总结与展望

### AlphaGo 的历史地位

AlphaGo 系列是人工智能发展史上的里程碑式工作。从 2015 年首次击败职业棋手，到 2017 年 AlphaGo Zero 从零自学超越人类，DeepMind 在两年的时间里完成了通常需要几十年才能实现的突破。

**关键时间线**：

| 时间 | 事件 | 意义 |
|------|------|------|
| 2014 | DeepMind 被 Google 收购 | 团队正式启动围棋 AI 项目 |
| 2015.10 | AlphaGo 5:0 胜樊麾 | 首次程序击败职业棋手 |
| 2016.03 | AlphaGo 4:1 胜李世石 | 世界瞩目，AI 进入大众视野 |
| 2017.01 | AlphaGo Master 60 连胜 | 证实人类已无胜算 |
| 2017.05 | Master 3:0 胜柯洁 | 人类最强棋手被 AI 完胜 |
| 2017.10 | AlphaGo Zero 发表 | 零人类知识、更强更高效 |
| 2017.12 | AlphaZero 发表 | 通用棋类 AI 范式 |
| 2018.12 | AlphaGo 退役 | DeepMind 宣布关闭 AlphaGo 项目 |
| 2019 | MuZero 发表 | 无模型规划通用算法 |

### 对深度学习社区的影响

AlphaGo 证明了深度强化学习可以在极其复杂的策略空间中达到超人水平。其核心技术遗产包括：

1. **MCTS + 神经网络的系统性集成**：搜索不再是"附加模块"，而是学习过程的核心组成部分
2. **自对弈作为无限的训练数据源**：在可模拟的环境中，AI 可以生成比人类全历史更多的对局数据
3. **策略迭代在实践中的成功**：理论上存在的收敛性问题在实践中被克服，说明了工程优化的深远价值
4. **零知识学习的可行性验证**：在设计良好的学习框架下，AI 可以不被人类经验束缚——这意味着 AI 发现的围棋定式往往与传统定式有微妙差异，拓宽了人类棋手的视野

### 未来方向

- **大语言模型与规划的结合**：LLM 可以使用 AlphaGo 风格的方法改进自己的推理策略（如 Self-Consistency、Tree-of-Thoughts）
- **多智能体博弈**：大规模自对弈训练可扩展到自动驾驶场景中多车交互
- **不确定性条件下的规划**：MuZero 的模型学习方法可应用于真实世界中无法精确建模的场景
- **科学发现**：AlphaFold（蛋白质折叠）和 AlphaDev（算法发现）都借鉴了 AlphaGo 的强化学习和搜索范式

## 参考资料

- Silver, D., et al. (2016). "Mastering the game of Go with deep neural networks and tree search." *Nature*, 529, 484-489.
- Silver, D., et al. (2017). "Mastering the game of Go without human knowledge." *Nature*, 550, 354-359.
- Silver, D., et al. (2018). "A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play." *Science*, 362(6419), 1140-1144.
- Schrittwieser, J., et al. (2020). "Mastering Atari, Go, chess and shogi by planning with a learned model." *Nature*, 588, 604-609.
- Mnih, V., et al. (2015). "Human-level control through deep reinforcement learning." *Nature*, 518, 529-533.
- DeepMind AlphaGo 官方博客：https://deepmind.google/research/alphago
- AlphaGo Zero 官方博客：https://deepmind.google/blog/alphago-zero-starting-from-scratch
- Leela Zero 开源项目：https://github.com/leela-zero/leela-zero
- Surag Nair, "Simple Alpha Zero" 教程：https://suragnair.github.io/posts/alphazero.html

