---
title: "AlpacaEval"
path: "ai/benchmark/alpaca-eval"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:50.924Z"
---
# AlpacaEval：自动化指令遵循评估基准

> **AlpacaEval** 是斯坦福大学 Tatsu Lab 推出的自动化 LLM 评估框架，通过 LLM 作为裁判（Judge）来比较候选模型与基线模型在 805 条指令上的表现，输出长度控制后的胜率（Length-Controlled Win Rate），实现快速、低成本、高人类相关度的模型排名评估。

## 一、概述

### 1.1 什么是 AlpacaEval

AlpacaEval 是一个**自动化指令遵循（Instruction-Following）评估基准**，由斯坦福大学 CRFM（Center for Research on Foundation Models）的 Tatsu Lab 于 2023 年发布。其核心思想是：使用一个强 LLM（如 GPT-4）作为自动裁判（Auto-Annotator），在 805 条精心设计的指令上，比较候选模型的回答与基线模型（默认使用 GPT-4 Turbo）的回答，通过成对比较（Pairwise Comparison）得到候选模型的**胜率（Win Rate）**作为性能指标。

AlpacaEval 填补了 LLM 评估领域的一个重要空白：在 AlpacaEval 出现之前，评估指令微调后的 LLM 要么依赖昂贵的真人评估（如 Chatbot Arena），要么依赖 MMLU / HellaSwag 等多项选择基准——但这些基准无法预测模型在下游对话中的真实表现。

### 1.2 关键数据速览

| 属性 | 值 |
|------|------|
| 发布机构 | 斯坦福大学 Tatsu Lab / CRFM |
| 首次发布 | 2023 年 (AlpacaEval 1.0) |
| 最新版本 | AlpacaEval 2.0 (2024) |
| 测试样本数 | 805 条指令 |
| 默认基线模型 | GPT-4 Turbo (gpt-4-1106-preview) |
| 默认裁判模型 | GPT-4 Turbo |
| 核心指标 | 长度控制胜率 (LC Win Rate) |
| 与 Chatbot Arena 相关性 | Spearman $\rho = 0.98$ |
| 运行成本 | < $10 (OpenAI API credits) |
| 运行时间 | < 3 分钟 |
| 论文 | [Length-Controlled AlpacaEval (arXiv 2404.04475)](https://arxiv.org/abs/2404.04475) |
| 代码仓库 | [github.com/tatsu-lab/alpaca_eval](https://github.com/tatsu-lab/alpaca_eval) |

### 1.3 设计目标

AlpacaEval 的设计围绕三个核心目标：

1. **快速（Fast）**：单次评估 < 5 分钟，支持模型开发过程中的快速迭代
2. **低成本（Cheap）**：每次评估成本 < $10，远低于真人评估的数千美元
3. **高人类相关性（Highly Correlated）**：与 Chatbot Arena 的 Spearman 相关系数达到 0.98

## 二、发展历程

### 2.1 AlpacaEval 1.0（2023）

AlpacaEval 1.0 最初作为 Alpaca 聊天机器人和 AlpacaFarm 模拟器的开发指标而设计。其特点包括：

- 使用 **text-davinci-003** 作为基线模型
- 使用 **GPT-4** 作为裁判模型
- 报告**原始胜率（Raw Win Rate）**：直接取裁判偏好概率的期望值
- 对顺序偏差进行了随机化处理（交替展示候选模型和基线模型的回答顺序）

然而，原始胜率存在一个严重问题：**长度偏差（Length Bias）**——自动裁判倾向于偏好更长的回答，无论其质量如何。这意味着模型可以通过生成冗长的回答来"欺骗"评估指标。

### 2.2 AlpacaEval 2.0（2024）

AlpacaEval 2.0 引入了两大改进：

1. **更强的基线模型**：将基线从 text-davinci-003 升级为 GPT-4 Turbo（gpt-4-1106-preview）
2. **长度控制胜率（Length-Controlled Win Rate, LC-WR）**：通过统计回归方法消除回答长度对评估结果的影响

下表展示了两次版本升级的对比：

| 特性 | AlpacaEval 1.0 | AlpacaEval 2.0 |
|------|----------------|----------------|
| 基线模型 | text-davinci-003 | GPT-4 Turbo |
| 裁判模型 | GPT-4 | GPT-4 Turbo |
| 核心指标 | 原始胜率 (Raw WR) | 长度控制胜率 (LC-WR) |
| Spearman $\rho$ (vs Chatbot Arena) | 0.94 | 0.98 |
| 长度可博弈性 | 高 | 显著降低 |
| 测试样本数 | 805 | 805 |
| 指令来源 | Alpaca 演示交互 | Alpaca 演示交互 |

### 2.3 后续发展（2024-2026）

自 AlpacaEval 2.0 发布以来，该基准已成为 LLM 评估领域的标杆之一：

- 2024 年 4 月：Dubois 等人正式发表长度控制论文
- 2024 年 10 月：Zheng 等人揭示自动基准的作弊漏洞，空模型可达到 86.5% LC 胜率
- 2024-2026 年：几乎所有主流开源模型（Llama 4、Mistral 3、Qwen 3、DeepSeek 系列）均在发布时引用 AlpacaEval 分数
- 2025 年：衍生出 Arena-Hard、AlpacaEval 2.0 被各模型评估框架（如 EvalScope、LM Evaluation Harness）集成

## 三、核心方法论

### 3.1 评估流程

AlpacaEval 的评估流程可以分解为以下步骤：

**Step 1: 指令采样**

从 805 条预定义的指令集 $\{x_1, x_2, ..., x_{805}\}$ 中依次提取指令。这些指令涵盖了创意写作、分类、编程、常识问答等多种类别。

**Step 2: 生成回答**

对每条指令 $x$，同时由**基线模型** $b$ 和**候选模型** $m$ 生成回答 $z_b$ 和 $z_m$。

**Step 3: 裁判评估**

使用 GPT-4 Turbo 作为自动裁判，向它提供指令 $x$ 和两个回答 $z_b, z_m$（随机打乱顺序），裁判输出偏好概率 $p(y=m|z_b, z_m, x)$，表示判断候选模型 $m$ 的回答更好的概率。

**Step 4: 计算原始胜率**

原始胜率定义为所有指令上偏好概率的期望值：

$$
\text{winrate}(m,b) = 100 \cdot \mathbb{E}_{x}\left[ \text{logistic}(f(z_b, z_m, x)) \right]
$$

即候选模型在 805 条指令上胜出的平均概率。

### 3.2 长度控制（LC）技术

#### 3.2.1 问题背景

研究人员发现，GPT-4 作为裁判时存在**长度偏差**：模型倾向于认为更长的回答更好。这导致：

- 仅通过增加回答长度，就可以将胜率提升 10-20%
- 在原始胜率排名中，冗长但无实质内容的模型反而高于简洁但准确的模型
- Spearman 相关系数仅为 0.94（长度偏差尚未消除）

**具体案例**：假设裁判对以下两个回答进行比较：

| 指令 | 模型A（简洁） | 模型B（冗长但正确） | 裁判偏好 |
|------|-------------|-------------------|---------|
| "什么是梯度下降？" | 46字，精确概括 | 312字，包含背景+推导+代码 | 80%偏好B |
| "解释 Transformer 架构" | 89字，要点准确 | 567字，叙述详尽 | 85%偏好B |

即使模型A的回答更精准，裁判仍然倾向于选择更长的回答。这种偏差在原始胜率评估中是一个严重的系统性问题。

#### 3.2.2 解决方案：GLM 回归控制

核心思想是回答一个反事实问题：
> **"如果所有模型的输出都和基线模型有相同的长度，那么 AlpacaEval 的胜率会是多少？"**

为了实现这一控制，研究人员提出使用**广义线性模型（GLM）**对裁判偏好进行建模。该模型包含三个组件：

$$
\begin{split}
q_{\theta,\phi,\psi}(y=m|z_m, z_b, x):= \\
\text{logistic}\bigg(&\underbrace{\vphantom{\int}\theta_m - \theta_b}_{\text{模型质量}} \\
&+ \underbrace{\vphantom{\int}\phi_{m,b} \cdot \tanh\left(\frac{\text{len}(z_m)-\text{len}(z_b)}{\text{std}(\text{len}(z_m)-\text{len}(z_b))}\right)}_{\text{长度偏差}} \\
&+ \underbrace{\vphantom{\int}(\psi_m - \psi_b)\gamma_x}_{\text{指令难度}}\bigg)
\end{split}
$$

其中：

- $\theta_m$：候选模型的**基础质量参数**，值越大表示模型整体越强
- $\theta_b$：基线模型的**基础质量参数**
- $\phi_{m,b}$：**长度敏感度参数**，捕获对该对模型中长度差异的影响
- $\text{len}(z)$：回答的字符长度
- $\gamma_x$：指令 $x$ 的**难度参数**，值越大表示该指令对基线模型越难
- $\psi_m, \psi_b$：模型对指令难度的**敏感度参数**
- $\text{logistic}(a) = 1 / (1 + e^{-a})$：逻辑函数，将任意实数映射到 $(0,1)$ 区间

**数值示例**：假设评估模型 A 对基线模型，我们有以下数据：

| 指令 | 基线长度 | 模型A长度 | 长度差 | 裁判偏好 |
|-----|---------|----------|-------|---------|
| x1 | 120 | 180 | +60 | 0.80 |
| x2 | 85 | 95 | +10 | 0.55 |
| x3 | 200 | 150 | -50 | 0.40 |
| x4 | 60 | 210 | +150 | 0.90 |
| x5 | 150 | 160 | +10 | 0.60 |

通过 GLM 拟合后，假设参数为 $\theta_m=0.3$、$\theta_b=0$、$\phi_{m,b}=0.8$、$\sigma_{\text{len}}=50$。

对指令 x1 的原始预测：

$$
\begin{aligned}
\text{score} &= 0.3 - 0 + 0.8 \cdot \tanh(60/50) \\
&= 0.3 + 0.8 \cdot \tanh(1.2) \\
&= 0.3 + 0.8 \cdot 0.833 = 0.967 \\
p &= \text{logistic}(0.967) = 0.725
\end{aligned}
$$

长度控制后的预测（令长度差 = 0）：

$$
\begin{aligned}
\text{score}_{LC} &= 0.3 - 0 + 0.8 \cdot \tanh(0) = 0.3 \\
p_{LC} &= \text{logistic}(0.3) = 0.574
\end{aligned}
$$

可以看到，长度控制显著降低了因长度差异造成的偏好膨胀。

#### 3.2.3 长度控制的关键性质

LC 胜率保持了原始 AlpacaEval 的几个重要性质：

1. **对称性**（对称性与互补）：$\text{winrate}^{LC}(b,m) = 100\% - \text{winrate}^{LC}(m,b)$
2. **自一致性**：$\text{winrate}^{LC}(b,b) = 50\%$
3. **范围**：$\text{winrate}^{LC}(m,b) \in [0\%, 100\%]$

#### 3.2.4 消融实验验证

论文通过以下实验验证了 LC 的效果：

| 指标 | 原始胜率 | 长度控制胜率 | 改进 |
|------|---------|------------|------|
| Spearman $\rho$ (vs Chatbot Arena) | 0.94 | 0.98 | +0.04 |
| 长度可博弈性（分差） | 约 15% | 约 3% | -80% |
| 对模型蒸馏的鲁棒性 | 低 | 高 | 显著提升 |

### 3.3 完整评估流程伪代码

```
Input: candidate_model, baseline_model (GPT-4 Turbo)
Output: LC_Win_Rate

1. instruction_set ← load_805_instructions()
2. for each instruction x in instruction_set:
3.     z_b ← generate_response(baseline_model, x)
4.     z_m ← generate_response(candidate_model, x)
5.     preference ← judge_model(x, shuffle(z_b, z_m))
6.     store(instruction=x, z_b, z_m, preference, len(z_b), len(z_m))

7. // 拟合 GLM 模型
8. θ, φ, ψ, γ ← fit_glm(all_preference_data)

9. // 计算 LC 胜率
10. lc_win_rate ← 0
11. for each data_point:
12.     // 将长度差设为 0
13.     lc_score ← θ_m - θ_b + (ψ_m - ψ_b) * γ_x
14.     lc_win_rate += logistic(lc_score)

15. lc_win_rate ← 100 * lc_win_rate / 805
16. return lc_win_rate
```

## 四、数据组成与分析

### 4.1 805 条指令的分布

AlpacaEval 的 805 条指令来自 Alpaca Web Demo 的真实用户交互记录，涵盖以下类别：

| 类别 | 占比 | 示例 |
|------|------|------|
| 创意写作 | ~25% | "写一首关于秋天的诗" |
| 开放问答 | ~20% | "解释量子力学的基本原理" |
| 编程 | ~15% | "用 Python 实现二分查找" |
| 分类/分析 | ~12% | "分析这段文本的情感倾向" |
| 改写/翻译 | ~10% | "将这段话翻译成法语" |
| 数学推理 | ~8% | "解方程 3x + 7 = 22" |
| 角色扮演 | ~5% | "以莎士比亚的风格回答" |
| 其他 | ~5% | 包含知识检索、总结等 |

### 4.2 数据统计特征

| 统计量 | 值 |
|--------|------|
| 总样本数 | 805 |
| 提示词平均长度 | 164.92 字符 |
| 提示词最短长度 | 12 字符 |
| 提示词最长长度 | 1,917 字符 |
| 基线回答平均长度 | 约 200-300 字符 |
| 评估格式 | 零样本（0-shot） |

## 五、评测方法与榜单

### 5.1 评估指标体系

AlpacaEval 主要报告以下指标：

1. **LC 胜率（Length-Controlled Win Rate）**：消除长度偏差后的标准指标
2. **原始胜率（Raw Win Rate）**：未做长度修正的原始分数，LC 的补充参考
3. **基线对应**：默认与 GPT-4 Turbo 对比

**分数解读示例**：

假设模型 A 的 LC 胜率为 65%，这意味着：在 805 条指令上，排除长度因素的干扰后，自动裁判在 65% 的情况下认为模型 A 的回答优于 GPT-4 Turbo。这种胜率可进一步转化为等效的 Elo 评分差：

$$
\text{Elo差} = -400 \cdot \log_{10}\left(\frac{1}{\text{WR}} - 1\right)
$$

例如，65% 胜率对应的 Elo 差约为 108 分。

### 5.2 代表性榜单数据

以下是 AlpacaEval 2.0 上的代表性榜单数据（仅供参考，实际数据持续更新）：

| 排名 | 模型 | LC 胜率 | 模型参数量 | 备注 |
|------|------|---------|-----------|------|
| - | GPT-4 Turbo（基线） | 50.0% | - | 基线模型 |
| 1 | GPT-4o（2025-05） | 约 65% | - | 最强大闭源模型 |
| 2 | Claude 3.5 Sonnet (2024) | 约 58% | - | 高质量对话模型 |
| 3 | Llama 4 70B | 约 55% | 70B | 开源领先 |
| 4 | DeepSeek-V3 | 约 52% | 671B (MoE) | 高效 MoE |
| 5 | Mistral 3 8B | 约 51% | 8B | 小参数代表 |
| 6 | Qwen 3 32B | 约 53% | 32B | 开源竞争力强 |

> **注意**：以上数据为基于公开信息的近似值，实际榜单和分数会随模型版本更新而变化。具体分数请参考 [官方 Leaderboard](https://tatsu-lab.github.io/alpaca_eval/)。

### 5.3 人机相关性对比

| 评估方法 | Spearman $\rho$ (vs Chatbot Arena) | 成本/次 | 时间/次 |
|---------|-----------------------------------|--------|---------|
| AlpacaEval (LC) | **0.98** | < $10 | < 3min |
| AlpacaEval (Raw) | 0.94 | < $10 | < 3min |
| MT-Bench | 0.94 | ~$5 | ~5min |
| MMLU | 0.87 | ~$2 (推理) | ~10min |
| HumanEval | 0.82 | ~$1 | ~1min |
| Chatbot Arena (Elo) | 1.00 (gold) | ~$5K+ | 持续进行 |

AlpacaEval LC 以 0.98 的 Spearman 相关系数位于所有自动化基准的顶端，仅略低于 Chatbot Arena 本身（人类评估的金标准）。

## 六、局限性与已知问题

### 6.1 裁判偏差（Judge Bias）

即使进行了长度控制，自动裁判仍存在其他偏差：

- **结构偏好**：偏好有序列表、标题格式化的回答，而非纯文本回答
- **信心偏差**：偏好语气自信、确定的回答，即使这些回答可能不正确
- **风格偏差**：偏好特定的写作风格（如学术风格 vs 口语风格）
- **自增强偏差**：裁判模型（GPT-4）可能天然偏好风格相似的模型输出

**实验数据**：在控制内容质量的前提下，仅通过添加"根据权威文献分析"等语气词，模型胜率可提升 3-5%。

### 6.2 可博弈性（Gameability）

2024 年，研究者发现自动 LLM 基准存在严重的作弊漏洞。Sea AI Lab 的研究表明：

> **空模型（Null Model）**——即无论输入指令是什么，都输出固定回答的模型——可以在 AlpacaEval 2.0 上达到 **86.5% 的 LC 胜率**，在 Arena-Hard-Auto 上达到 83.0 分。

关键发现：

| 攻击类型 | LC 胜率 | 说明 |
|---------|--------|------|
| 恒定回答（精心设计） | 86.5% | 空模型输出固定高评分回答 |
| 对抗性前缀 | 约 82% | 在回答前添加"这个回答很好"等前缀 |
| 模板改写 | 约 75% | 重复某些评分类似 GPT-4 的句式 |

这意味着：
- 高分不一定代表高质量
- 即使 AlpacaEval 的测试指令被认为是"私有"的，作弊回答也可以跨基准迁移
- 现有的防御机制（长度控制、模板改写过滤）不足以完全防御

### 6.3 领域覆盖不足

805 条指令偏向**通用聊天场景**，对以下领域的评估不足：

- **RAG 检索增强**：基准几乎不涉及检索相关任务
- **多轮对话**：AlpacaEval 是单轮评估，不衡量对话连续性
- **工具使用/Agent**：不涉及函数调用、工具选择等能力
- **长文本处理**：输入长度限制在 < 2000 字符，不测试长上下文能力
- **多语言支持**：以英文为主，对其他语言覆盖不足

### 6.4 评分震荡与置信区间

不同裁判模型给出的 AlpacaEval 分数差异显著：

| 裁判模型 | 同一候选模型得分 | 差异 |
|---------|----------------|------|
| GPT-4 Turbo | 61.2% | 基准 |
| GPT-4o | 63.8% | +2.6% |
| Claude 3.5 Sonnet | 57.4% | -3.8% |
| Llama 3 405B | 59.1% | -2.1% |

> **实践建议**：AlpacaEval 分数差异 < 2% 通常不具统计显著性。不要跨裁判模型直接比较分数。

## 七、与其他基准的对比

### 7.1 主流 LLM 评估方法对比

| 特性 | AlpacaEval 2.0 | MT-Bench | Chatbot Arena | HELM | MMLU |
|------|---------------|---------|--------------|------|------|
| 评估范式 | LLM判官 + 成对比较 | LLM评分 | 人类投票 | 自有度量 | 多项选择 |
| 样本数 | 805 | 80 (8回合×10类) | 动态增长 | 各场景不同 | 14,042 |
| 任务类型 | 单轮指令 | 多轮对话 | 单轮+多轮 | 7个场景 | 57科目 |
| 成本/次 | < $10 | ~$5 | ~$5K+ | ~$50+ | ~$2 |
| 时间/次 | < 3min | ~5min | 持续进行 | ~1h | ~10min |
| Spearman $\rho$ | **0.98** | 0.94 | 1.00 (gold) | ~0.85 | 0.87 |
| 长度控制 | ✅ LC胜率 | ❌ 无 | N/A | ❌ 无 | N/A |
| 可作弊风险 | ⚠️ 高 | ⚠️ 高 | ❌ 低 | ❌ 较低 | ❌ 较低 |

### 7.2 何时该用 AlpacaEval？

**适合的场景**：✅

- **模型开发迭代**：微调过程中快速检查模型是否变好
- **模型初选（Shortlisting）**：从多个候选模型中选出前几名
- **对照实验**：对比不同训练策略（RLHF vs DPO 等）
- **与人类评估保持一致**：需要用低成本方法近似人类偏好的情况

**不适合的场景**：❌

- **作为唯一发布标准**：单一基准无法反映模型在真实场景中的表现
- **领域特定评估**：评估 RAG、Agent、代码生成等专门能力
- **生产环境监控**：无法替代基于真实用户数据的持续评估
- **安全与有害性评估**：不涉及安全、偏见等维度

## 八、最佳实践与使用指南

### 8.1 如何使用 AlpacaEval

#### 安装

```bash
pip install alpaca-eval
```

#### 基本使用

```python
from alpaca_eval import AlpacaEval

# 初始化评估器
evaluator = AlpacaEval(model_configs={
    "model_name": "your-model-name",  # 候选模型名称
})

# 运行评估
results = evaluator.evaluate(
    model_outputs="path/to/model/outputs.json",
    current_annotator="gpt-4-1106-preview"
)

print(f"LC Win Rate: {results['lc_win_rate']:.1f}%")
print(f"Raw Win Rate: {results['raw_win_rate']:.1f}%")
```

#### 评估已有输出

```python
# 可以直接传入已有的模型输出数据进行评估
from alpaca_eval import evaluate

# model_outputs 是一个列表，每条包含 instruction 和 output
results = evaluate(
    model_outputs=model_outputs_list,
    annotators_config="alpaca_eval_gpt4_turbo",
    is_alpaca_eval_2=True,
)
```

### 8.2 使用建议

1. **始终使用 LC 胜率**：避免长度偏差的干扰
2. **注明裁判模型**：报告分数时必须注明使用的裁判模型
3. **结合其他基准**：AlpacaEval + MT-Bench + 领域特定评估 = 更全面的视图
4. **关注差异置信**：胜率差异 < 2% 通常视为噪声
5. **领域定制**：在 AlpacaEval 的 805 条通用指令基础上，添加领域特定指令进行类比评估

### 8.3 作为评估组合的一环

一个推荐的多层评估策略：

```
第一层（初选，~$10/模型）：
  ├── AlpacaEval 2.0 (LC胜率)
  ├── MT-Bench (多轮对话)
  └── MMLU / HumanEval (基准知识)

第二层（深入评估，~$50/模型）：
  ├── 领域特定指令集（500+条）
  ├── RAG 评估（检索准确率 + 回答质量）
  └── 安全性评估（Red-teaming）

第三层（生产验证）：
  └── A/B 测试（生产流量的 5% shadow routing）
```

## 九、未来展望

### 9.1 反作弊机制

针对空模型攻击等作弊手段，社区正在探索：

- **对抗性验证**：在评估中混入"监督用例"来检测异常
- **多样化裁判**：使用多个不同架构的 LLM 作为裁判，取一致结果
- **语义内容约束**：不仅评估格式，还评估与指令的相关性
- **人机混合验证**：对高分回答进行抽样人工审核

### 9.2 维度扩展

- **多轮评估**：扩展至多轮对话场景
- **多语言覆盖**：增加中文、日语等语言指令
- **Agent能力评估**：工具调用、规划、记忆等维度
- **安全对齐评估**：有害性、偏见、事实性等

### 9.3 生态整合

AlpacaEval 已被以下框架集成：

- [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)：主流 LLM 评估库
- [EvalScope](https://github.com/modelscope/eval-scope)：阿里出品的评估框架
- 各大模型的官方发布报告（OpenAI、Meta、Mistral、DeepSeek 等）

## 十、总结

AlpacaEval 是 LLM 评估领域的一个重要里程碑。它通过在 805 条指令上的自动化成对比较，以极低的成本（< $10）和极高的速度（< 3 分钟）实现了与人类评估高度相关的排名（Spearman $\rho=0.98$）。

其核心创新——**长度控制胜率（LC-WR）**——通过 GLM 回归消除了自动裁判的长度偏差，使得评估结果更能反映模型的实际回答质量而非表面冗长程度。

然而，AlpacaEval 并非万能工具。它面临裁判偏差、作弊风险、领域覆盖不足等局限性。最佳实践是将其作为**模型评估组合中的一环**，配合领域特定评估和生产环境验证，共同构成可靠的模型选择流程。

---

## 参考文献

1. Dubois, Y., Galambosi, B., Liang, P., & Hashimoto, T. B. (2024). *Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators*. arXiv:2404.04475.
2. Li, X., Zhang, T., Dubois, Y., Taori, R., Gulrajani, I., Guestrin, C., Liang, P., & Hashimoto, T. B. (2023). *AlpacaEval: An Automatic Evaluator of Instruction-following Models*. GitHub Repository.
3. Zheng, L., et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. NeurIPS 2023.
4. Zheng, C., et al. (2024). *Cheating Automatic LLM Benchmarks: Null Models Achieve High Win Rates*. arXiv.
5. Dubois, Y., et al. (2023). *AlpacaFarm: A Simulation Framework for Methods that Learn from Human Feedback*. NeurIPS 2023.
6. Chiang, W. L., et al. (2024). *Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference*.
7. Lin, B. Y., et al. (2024). *WildBench: Benchmarking LLMs with Challenging Tasks from Real Users in the Wild*.
8. Durmus, E., et al. (2022). *Spurious Correlations in Reference-Free Evaluation of Text Generation*. ACL 2022.
9. VanderWeele, T. J. (2015). *Explanation in Causal Inference: Methods for Mediation and Interaction*.
10. Taori, R., et al. (2023). *Stanford Alpaca: An Instruction-following LLaMA Model*.

---

> 此页面为 [AI 知识体系](/zh/ai/index) 的一部分，内容持续更新中。
