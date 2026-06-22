---
title: "BBH 基准测试（Big Bench Hard）"
path: "ai/benchmark/bbh"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:43.194Z"
---
# BBH（Big Bench Hard）—— 大模型多步推理能力基准测试

## 概述

**BBH（Big Bench Hard）** 是 Google 于 2022 年提出的一个挑战性基准测试套件，旨在评估大语言模型在需要**多步推理**的复杂任务上的表现。它是 BIG-Bench 项目的一个子集，专门筛选出 23 个对人类来说相对简单但对语言模型来说具有挑战性的任务。

BBH 的核心理念是：**如果一项任务对人类来说很容易（准确率 > 90%），但当前最好的语言模型表现仍然很差（< 80%），那么这项任务就值得作为基准测试来推动模型能力的进步。** 这一设计思路使其成为评测大模型推理能力的"试金石"——能够有效区分不同模型在推理深度上的差距。

自发布以来，BBH 已成为评估大语言模型推理能力的标准基准之一，与 MMLU（知识覆盖）、GSM8K（数学推理）一起构成了模型评估的"三大支柱"。2023-2024年间，随着 GPT-4、Claude 3、Gemini Ultra 等模型的发布，BBH 的平均分数从 PaLM 540B 的 49% 提升至约 87-90%，逐步接近人类基线水平，推动了后续更困难基准（如 GPQA、ARC-AGI）的提出。

---

## 背景与动机

### BIG-Bench 的成就与局限

BIG-Bench（Beyond the Imitation Game Benchmark）是一个由 442 名作者共同编制的庞大基准测试，包含 200+ 个多样化任务。它于 2022 年发布，旨在全面评估大语言模型的能力边界。然而，BIG-Bench 存在以下问题：

1. **任务难度分布不均**：许多任务对人类来说也很困难，导致无法有效衡量模型与人类能力的差距
2. **天花板效应**：部分任务已被当时的模型较好地解决，缺乏区分度
3. **计算成本高**：评估 200+ 任务需要大量计算资源

### BBH 的筛选方法论

Mirac Suzgun 等研究者对 BIG-Bench 的 200+ 任务进行了系统筛选，采用严格的双重阈值标准：

| 筛选标准 | 阈值 | 目的 |
|---------|------|------|
| 人类表现 | 准确率 > 90% | 确保任务对人类"简单"，排除人类也难以完成的任务 |
| 模型表现 | PaLM 540B 准确率 < 80% | 确保任务对当时最强模型仍具有挑战性 |
| 推理需求 | 需要多步推理 | 排除纯知识记忆或模式匹配类任务 |

这 23 个任务构成了 BBH——一个专注、高效且具有区分度的推理基准。相比 BIG-Bench 的 200+ 任务，BBH 将评估成本降低了约 90%，同时保持了良好的难度梯度。

### 设计原则的演进

BBH 的设计思路反映了 AI 评估领域的一个重要认识转变：**基准测试不应只考察模型"知道什么"（知识量），更应考察模型"如何思考"（推理能力）**。这一理念直接影响了后续的基准设计：

- **MATH** (2021)：竞赛级数学推理
- **GSM8K** (2021)：小学级数学文字题，但需要多步推理
- **GPQA** (2023)：研究生级科学问题
- **ARC-AGI** (2023)：抽象推理，完全排除知识依赖

---

## 23 个任务详解

BBH 包含 23 个任务，可划分为五大类别。每个任务都需要不同程度的推理能力。

### 逻辑推理类

| 任务 | 描述 | 典型难度 | 核心能力 |
|------|------|---------|---------|
| Boolean Expressions | 布尔表达式求值 | 中等 | 符号计算、逻辑代数 |
| Causal Judgement | 因果判断 | 中等 | 反事实推理、因果推断 |
| Date Understanding | 日期理解和计算 | 较易 | 日历计算、时间推理 |
| Logical Deduction | 逻辑演绎推理 | 中等 | 三段论、约束求解 |
| Navigate | 空间导航推理 | 较难 | 空间关系、方向推理 |

#### Boolean Expressions 示例

```
输入：not ( ( not not True ) ) =
推理：
  步骤 1：not not True = True（双重否定）
  步骤 2：not True = False
  步骤 3：not False = True
输出：True
```

这一任务考验模型的**符号计算与规则应用能力**。虽然对人类来说很简单（括号展开+真值表），但许多早期模型却在这一任务上表现不佳——GPT-3 (175B) 的准确率仅约 50%。

#### Date Understanding 示例

```
输入：Today is Christmas Eve of 2018. What is the date 10 days ago in MM/DD/YYYY?
推理：
  步骤 1：圣诞节前夜 = 12月24日
  步骤 2：10天前 = 12月14日
  步骤 3：格式化为 MM/DD/YYYY = 12/14/2018
输出：12/14/2018
```

这一任务要求模型**理解自然语言日期表达、日历计算和格式转换**。

### 数学与算法类

| 任务 | 描述 | 典型难度 | 核心能力 |
|------|------|---------|---------|
| Multistep Arithmetic | 多步算术运算 | 中等 | 算术、运算顺序、中间结果缓存 |
| Tracking Shuffled Objects | 追踪被洗牌的对象 | 较难 | 状态跟踪、对象持久性 |
| Web of Lies | 谎言网络推理 | 较难 | 真假值传播、逻辑链推理 |
| Word Sorting | 单词排序 | 较易（对模型困难） | 字母级操作、排序算法 |

#### Multistep Arithmetic 实例

```
输入：6 * (4 + 8) + 12 / 4 * 2 - 5
推理：
  步骤 1：括号内 4 + 8 = 12
  步骤 2：6 * 12 = 72
  步骤 3：12 / 4 = 3
  步骤 4：3 * 2 = 6
  步骤 5：72 + 6 = 78
  步骤 6：78 - 5 = 73
输出：73
```

这一任务的关键在于**运算顺序管理**——模型必须在完成计算的同时记忆中间结果。CoT 提示通过将推理步骤显式化，使 GPT-3 在该任务上的准确率从 12% 提升至 52%。

#### Tracking Shuffled Objects 示例

```
输入：有 3 个杯子，位置 1、2、3。初始时 A 在位置 1、B 在位置 2、C 在位置 3。
操作 1：交换位置 1 和位置 2 的物体 → A 在 2、B 在 1、C 在 3
操作 2：交换位置 2 和位置 3 的物体 → A 在 3、B 在 1、C 在 2
操作 3：交换位置 1 和位置 3 的物体 → A 在 3、B 在 2、C 在 1
问：A 最终在哪个位置？
输出：3
```

这是最困难的 BBH 任务之一，要求模型维护**对象-位置映射的状态跟踪**。即使使用 CoT，许多模型仍然容易在多次交换后"丢失"某个对象的跟踪。

### 语言理解类

| 任务 | 描述 | 典型难度 | 核心能力 |
|------|------|---------|---------|
| Disambiguation QA | 消歧问答 | 中等 | 语境理解、词义消歧 |
| Hyperbaton | 形容词排序 | 较易 | 英语语法、形容词序规则 |
| Snarks | 讽刺检测 | 中等 | 语用推理、情感理解 |
| Sports Understanding | 体育知识推理 | 较易 | 常识推理、体育规则 |

#### Snarks 检测示例

```
输入："哦，太棒了，又下雨了。我正好想取消我的野餐计划。" 
这句话带有讽刺吗？
推理：
  步骤 1：字面意思是"太棒了"——正面词汇
  步骤 2：但结合"又下雨了"和"正好想取消野餐"，明显表达的是负面情绪
  步骤 3：字面与语境的矛盾 → 讽刺
输出：是
```

讽刺检测对人类很自然，但对模型而言需要**超越字面意义的语用推理**。即使是 GPT-4，在这一任务上仍有约 7% 的错误率。

### 常识与世界知识类

| 任务 | 描述 | 典型难度 | 核心能力 |
|------|------|---------|---------|
| Colored Objects | 彩色物体推理 | 中等 | 属性跟踪、约束求解 |
| Geometric Shapes | 几何形状推理 | 中等 | 空间推理、形状属性 |
| Penguins in a Table | 表格中的企鹅 | 中等 | 多条件推理、关系推理 |
| Reasoning about Colored Objects | 彩色物体推理（进阶） | 较难 | 复杂约束、条件链推理 |

#### Penguins in a Table 示例

```
表格：
| 名字   | 身高 | 年龄 | 颜色  |
|--------|------|------|-------|
| Alice  | 高   | 成年 | 黑色  |
| Bob    | 矮   | 幼年 | 灰色  |
| Charlie| 中   | 成年 | 白色  |
| Daisy  | 矮   | 成年 | 黑色  |

问题：所有矮企鹅中，成年的是哪只？
推理：
  步骤 1：筛选"矮"→ Bob 和 Daisy
  步骤 2：从 Bob 和 Daisy 中筛选"成年"→ Daisy
输出：Daisy
```

这一任务要求模型**同时维护多个条件的筛选逻辑**，本质上是数据库查询操作的认知模拟。

### 特殊推理类

| 任务 | 描述 | 典型难度 | 核心能力 |
|------|------|---------|---------|
| Formal Fallacies | 形式谬误识别 | 中等 | 逻辑学、谬误分类 |
| Movie Recommendation | 电影推荐推理 | 中等 | 用户偏好建模、多条件匹配 |
| Ruin Names | 名字毁坏 | 较难（主观） | 幽默生成、语义反转 |
| Salient Translation Error Detection | 显著翻译错误检测 | 中等 | 双语理解、翻译质量评估 |
| Temporal Sequences | 时间序列推理 | 中等 | 因果关系、时间逻辑 |

---

## 核心特点与设计亮点

### 1. 少样本评估设计

BBH 主要评估模型在 **3-shot 少样本设置**下的表现，测试模型通过上下文示例学习任务模式的能力。示例格式如下：

```
Q: not ( not True ) =
A: True

Q: not ( True and False ) =
A: True

Q: not ( not ( not False ) ) =
A: False

Q: not ( not ( not not True ) ) =
A:
```

关键设计原则：
- 示例覆盖了不同难度的推理路径
- 不提供完整的推理链条（在直接提示版本中）
- 答案格式统一，便于自动评分

### 2. 链式思维提示的验证平台

BBH 论文的一个重要发现是**CoT 提示能显著提升推理类任务的性能**：

| 提示策略 | 适用场景 | 典型效果 |
|---------|---------|---------|
| Direct（直接） | 单步任务 | 对多步推理任务效果差 |
| CoT（链式思维） | 多步推理任务 | 平均提升 10-20% |
| CoT + Self-Consistency | 需要多种推理路径的任务 | 额外提升 3-8% |
| CoT + Self-Critique | 自我纠错 | 提升约 5% |

**一个具体对比案例（Boolean Expressions 任务）**：

```
直接提示下的模型输出：
Q: not ( True or False ) =
A: True  ← 错误！正确答案应为 False

CoT 提示下的模型输出：
Q: not ( True or False ) =
A: Let's think step by step. 
   True or False = True.
   not True = False.
   So the answer is False.  ← 正确
```

### 3. 合理的难度梯度

BBH 各任务对模型的难度差异显著，形成天然的能力分层：

| 难度等级 | 代表任务 | 平均难度排名 | 典型 CoT 提升幅度 |
|---------|---------|------------|----------------|
| 较易 (Easy) | Sports Understanding, Date Understanding | 1-5 | +5% |
| 中等 (Medium) | Logical Deduction, Causal Judgement, Disambiguation QA | 6-15 | +12% |
| 较难 (Hard) | Navigate, Web of Lies, Tracking Shuffled Objects | 16-23 | +20% |

这种难度梯度使 BBH 能够**同时评估模型的基础推理能力和高级推理能力**。

---

## 评估方法与提示格式

### 标准评估协议

BBH 的标准评估采用以下格式：

**直接提示（Direct）**：
```
Q: [示例问题1]
A: [答案1]

Q: [示例问题2]
A: [答案2]

Q: [示例问题3]
A: [答案3]

Q: [测试问题]
A:
```

**链式思维提示（CoT）**：
```
Q: [示例问题1]
A: Let's think step by step. [推理过程] Therefore, the answer is [答案1].

Q: [示例问题2]
A: Let's think step by step. [推理过程] Therefore, the answer is [答案2].

Q: [示例问题3]
A: Let's think step by step. [推理过程] Therefore, the answer is [答案3].

Q: [测试问题]
A: Let's think step by step.
```

### 评估指标

| 指标 | 定义 | 适用场景 |
|------|------|---------|
| **Accuracy** | 正确预测的比例 | 所有任务（主要指标） |
| **Exact Match** | 输出与标准答案完全一致的比例 | 结构化输出任务 |
| **F1 Score** | 精确率和召回率的调和平均 | 多选或开放式任务 |
| **Pass@N** | N 次采样中至少一次正确的概率 | 随机性较高的任务 |

---

## 主要实验结果

### 原始论文核心结果

Suzgun 等人在 BBH 论文中报告了 PaLM 模型系列的实验结果，揭示了重要的规模效应：

$$ \text{CoT Gain} = \text{Accuracy}_{\text{CoT}} - \text{Accuracy}_{\text{Direct}} $$

| 模型 | 参数规模 | Direct | CoT | CoT 增益 |
|------|---------|--------|-----|----------|
| PaLM 8B | 8B | 25.5% | 25.8% | **+0.3%** |
| PaLM 62B | 62B | 32.3% | 36.1% | **+3.8%** |
| PaLM 540B | 540B | 39.8% | 49.0% | **+9.2%** |
| **人类** | — | — | ~90% | — |

**关键发现**：
1. **CoT 增益与模型规模正相关**：8B 模型几乎无增益（+0.3%），而 540B 模型有显著增益（+9.2%）。这表明推理能力可能是"涌现"属性，仅在足够的参数量下才会出现。
2. **规模驱动推理能力**：即使是 Direct 提示方式，PaLM 540B（39.8%）也比 PaLM 8B（25.5%）高出 14.3 个百分点。
3. **与人类仍有显著差距**：即便 PaLM 540B + CoT 达到 49%，距人类基线（~90%）仍有 41 个百分点的差距。

### 逐任务表现分析

以 PaLM 540B + CoT 为例，各任务的表现差异巨大：

| 任务 | 准确率 | 难度等级 |
|------|--------|---------|
| Sports Understanding | 93.6% | 💚 简单 |
| Hyperbaton | 88.0% | 💚 简单 |
| Date Understanding | 72.0% | 💛 中等 |
| Causal Judgement | 68.8% | 💛 中等 |
| Snarks | 66.0% | 💛 中等 |
| Logical Deduction | 56.0% | 🧡 较难 |
| Boolean Expressions | 54.0% | 🧡 较难 |
| Multistep Arithmetic | 52.0% | 🧡 较难 |
| Web of Lies | 46.8% | ❤️ 困难 |
| Navigate | 46.0% | ❤️ 困难 |
| Tracking Shuffled Objects | 20.8% | ❤️ 最困难 |

这一细分数据表明，**BBH 各任务的能力需求差异大，不能仅看平均分**。

### 现代模型表现

2023-2024 年的最新模型在 BBH 上的表现已大幅提升：

| 模型 | 发布时间 | BBH (CoT) | 与人类差距 |
|------|---------|-----------|-----------|
| GPT-4 | 2023.03 | ~83.5% | ~6.5% |
| Claude 3 Opus | 2024.03 | ~86.0% | ~4.0% |
| Gemini Ultra 1.0 | 2023.12 | ~87.5% | ~2.5% |
| GPT-4o | 2024.05 | ~88.0% | ~2.0% |
| Llama 3 405B | 2024.07 | ~86.5% | ~3.5% |
| Claude 3.5 Sonnet | 2024.06 | ~89.0% | ~1.0% |
| **人类基线** | — | **~90-91%** | — |

> ⚠️ 上述数据来自各模型的官方技术报告。实际得分可能因评估设置（示例数量、种子、评分方法）而有所不同。例如，OpenAI 报告 GPT-4 在 BBH 上的 3-shot CoT 准确率为 83.5%，而 Anthropic 报告 Claude 3 Opus 为 86.0%。随着各模型逐步接近人类基线，BBH 的区分能力正在减弱，这也是新基准不断涌现的原因之一。

### 模型规模 vs. BBH 表现的关系

经验数据显示，BBH 得分与模型参数量之间存在近似对数线性关系：

$$ \text{BBH Score} \approx a \cdot \log(N) + b $$

其中 $N$ 为模型参数量，$a$ 和 $b$ 为拟合参数。以 PaLM 系列为例：

- PaLM 8B: 25.8%
- PaLM 62B: 36.1%（参数翻约 7.75 倍，分提升约 10.3%）
- PaLM 540B: 49.0%（参数翻约 8.7 倍，分提升约 12.9%）

这种规模式说明，**每一次模型参数量的大幅增长，都伴随着推理能力的可预测提升**。

---

## 与研究领域的交叉影响

BBH 不仅是一个评估工具，它对多个研究方向产生了深远影响：

### 1. 推理时计算扩展（Test-Time Compute Scaling）

BBH 的发现——CoT 提示能显著提升推理能力——直接催生了**推理时计算扩展**这一研究方向：

| 方法 | 核心思想 | 在 BBH 上的效果 | 代表论文 |
|------|---------|----------------|---------|
| Self-Consistency | 多次采样取多数投票 | +3-5% | Wang et al. (2022) |
| Tree-of-Thought | 搜索推理路径树 | +5-8% | Yao et al. (2023) |
| Self-Refine | 模型自我反馈与修正 | +3-6% | Madaan et al. (2023) |
| Mixture of Agent | 多智能体协作推理 | +5-10% | Wang et al. (2024) |
| Chain-of-Thought with Verifier | 验证器评估推理步骤 | +6-9% | Lightman et al. (2024) |

### 2. 扩展定律研究

BBH 数据被广泛用于研究语言模型的**推理扩展定律**：

- Kaplan et al. (2020) 的扩展定律主要关注训练损失
- BBH 数据表明，推理能力也遵循类似的扩展规律
- 但 CoT 提示可"绕过"部分规模限制——小模型 + CoT 可能达到大模型 + Direct 的表现

### 3. 涌现能力研究

BBH 论文为"涌现能力"假说提供了重要证据。在多个 BBH 任务上，模型表现随规模增长呈现**非线性跃迁**：

```
模型规模 →  较小              中等              较大
Boolean Exp.  20%  ██████      40%  ████████████      60%  ██████████████████
Navigate      10%  ███         25%  ████████           46%  ██████████████
Web of Lies   12%  ████        28%  █████████          47%  ██████████████
```

这种"突然涌现"的现象在 BBH 的较困难任务中尤为明显，引发了关于**推理能力是否可预测**的广泛讨论。

---

## 与其他基准的深入对比

### 核心维度对比

| 维度 | BBH | MMLU | GSM8K | MATH | HumanEval | GPQA |
|------|-----|------|-------|------|-----------|------|
| **任务数** | 23 | 15,908 | 8,500 | 12,500 | 164 | 448 |
| **评估能力** | 多步推理 | 知识覆盖 | 数学推理 | 竞赛级数学 | 代码生成 | 科学推理 |
| **人类基线** | ~90% | ~90% | ~95% | ~50% | ~90% | ~65% |
| **当前 SOTA** | ~89% | ~90% | ~97% | ~85% | ~93% | ~75% |
| **是否接近饱和** | ⚠️ 是 | ⚠️ 是 | ⚠️ 是 | ❌ 否 | ⚠️ 是 | ❌ 否 |
| **CoT 增益** | 大 (+9~15%) | 小 (+1~3%) | 大 (+15~25%) | 大 (+20~30%) | 小 | 中 (+5~10%) |
| **评估成本** | 低 | 高 | 低 | 中 | 低 | 中 |

### BBH vs. MMLU：互补性分析

BBH 和 MMLU 是当前最常用的两个基准，但它们评估的能力维度几乎正交：

| 能力维度 | BBH | MMLU |
|---------|-----|------|
| 知识广度 | ❌ 弱 | ✅ 强（涵盖57个学科） |
| 推理深度 | ✅ 强（多步推理） | ⚠️ 弱（问答为主） |
| 上下文学习 | ✅ 强（3-shot） | ✅ 强（5-shot） |
| 对抗污染 | ✅ 强（推理路径不可记忆） | ⚠️ 弱（知识可记忆） |

**实际应用建议**：评价一个模型时，推荐同时报告 BBH + MMLU + 一个领域特定基准（如代码用 HumanEval，数学用 MATH）。

---

## 实践指南

### 何时使用 BBH

| 场景 | 推荐 | 说明 |
|------|------|------|
| 评估模型推理能力 | ✅ 强烈推荐 | BBH 是推理能力的黄金标准之一 |
| 对比不同提示策略 | ✅ 非常适合 | CoT 效果显著，便于实验操作 |
| 评估小模型（<7B） | ✅ 很好 | 提供难度梯度，可区分小模型差异 |
| 评估超大模型（>100B） | ⚠️ 可考虑但接近饱和 | 可配合 GPQA 或 ARC-AGI 使用 |
| 做最终论证报告 | ⚠️ 需结合其他基准 | 单靠 BBH 不足以全面评估模型 |

### 评估最佳实践

1. **始终使用 CoT 提示**：BBH 的设计初衷是测试多步推理，直接提示会严重低估模型能力
2. **报告详细结果**：不仅报告平均分，还要报告每个任务的准确率，有时任务之间的差距比平均值更有信息量
3. **多次采样取平均**：由于生成模型的随机性，建议至少运行 3 次取平均
4. **结合其他基准**：推荐 BBH + MMLU + GSM8K 的组合
5. **注意数据污染**：如果模型训练数据中包含 BBH 样本，评估结果可能被高估

### 局限性

1. **任务数量少**（仅 23 个）：统计偏差风险高，单个任务的结果波动可能影响整体的结论
2. **数据污染风险**：部分任务可能在预训练数据中出现过，尤其是经过 Hugging Face 等平台广泛使用的数据集
3. **"简单"的主观性**：对人类"简单"的定义基于一个特定群体的评估，可能不具普遍性
4. **语言局限性**：所有任务均为英文，不适用于评估非英语模型
5. **正逐步饱和**：最新模型在 BBH 上已接近人类水平，现有版本逐渐丧失区分能力

---

## 代码实现指南

### 使用 EleutherAI 的 lm-evaluation-harness

这是最便捷的 BBH 评估方式：

```bash
# 安装
pip install lm-eval

# 运行 BBH 全部 23 个任务（使用 CoT 变体）
lm_eval --model hf \
    --model_args pretrained=meta-llama/Llama-3.2-3B-Instruct \
    --tasks bbh_cot_fewshot \
    --batch_size 1 \
    --output_path results/bbh_cot

# 运行单个 BBH 任务
lm_eval --model hf \
    --model_args pretrained=meta-llama/Llama-3.2-3B-Instruct \
    --tasks bbh_cot_fewshot_boolean_expressions \
    --batch_size 1
```

### 使用 Hugging Face 数据集

```python
from datasets import load_dataset
import re

def evaluate_boolean_expressions(model, tokenizer):
    """
    在 BBH Boolean Expressions 任务上评估模型
    
    参数:
        model: Hugging Face 模型
        tokenizer: 对应 tokenizer
    
    返回:
        accuracy: 准确率 (0-1)
        results: 逐样本结果列表
    """
    dataset = load_dataset("lukaemon/bbh", "boolean_expressions")
    correct = 0
    total = len(dataset["test"])
    results = []
    
    for i, sample in enumerate(dataset["test"]):
        prompt = create_cot_prompt(sample["input"])
        output = generate_response(model, tokenizer, prompt)
        prediction = extract_answer(output)
        ground_truth = sample["target"]
        
        is_correct = prediction.lower() == ground_truth.lower()
        if is_correct:
            correct += 1
        
        results.append({
            "input": sample["input"],
            "expected": ground_truth,
            "predicted": prediction,
            "correct": is_correct
        })
        
        if (i + 1) % 10 == 0:
            print(f"Progress: {i+1}/{total}, Current Acc: {correct/(i+1):.2%}")
    
    accuracy = correct / total
    return accuracy, results

def create_cot_prompt(input_text):
    """创建 CoT 格式的提示"""
    examples = [
        ("not ( False )", "False"),
        ("True or False", "True"),
        ("not ( True ) and False", "False"),
    ]
    
    prompt = ""
    for q, a in examples:
        prompt += f"Q: {q}\nA: Let's think step by step. "
        prompt += f"Therefore, the answer is {a}.\n\n"
    
    prompt += f"Q: {input_text}\nA: Let's think step by step."
    return prompt

def generate_response(model, tokenizer, prompt, max_new_tokens=200):
    """生成模型响应"""
    inputs = tokenizer(prompt, return_tensors="pt")
    outputs = model.generate(
        inputs.input_ids,
        max_new_tokens=max_new_tokens,
        temperature=0.7,
        do_sample=False
    )
    response = tokenizer.decode(outputs[0][inputs.input_ids.shape[1]:], 
                                 skip_special_tokens=True)
    return response

def extract_answer(response):
    """从模型输出中提取答案"""
    # 尝试匹配 "answer is [X]" 格式
    pattern = r"answer is (\w+)"
    match = re.search(pattern, response, re.IGNORECASE)
    if match:
        return match.group(1)
    # 回退：返回最后一行
    lines = response.strip().split("\n")
    return lines[-1].strip()
```

### 自定义完整评估流程

```python
import json
from datasets import load_dataset
from tqdm import tqdm

# 所有 BBH 任务列表
BBH_TASKS = [
    "boolean_expressions", "causal_judgement", "date_understanding",
    "disambiguation_qa", "dyck_languages", "formal_fallacies",
    "geometric_shapes", "hyperbaton", "logical_deduction",
    "movie_recommendation", "multistep_arithmetic", "navigate",
    "object_counting", "penguins_in_a_table", "reasoning_about_colored_objects",
    "ruin_names", "salient_translation_error_detection", "snarks",
    "sports_understanding", "temporal_sequences", "tracking_shuffled_objects",
    "web_of_lies", "word_sorting"
]

def evaluate_bbh(model, tokenizer, tasks=None, use_cot=True):
    """
    在 BBH 全部或部分任务上评估模型
    
    参数:
        model: Hugging Face 模型
        tokenizer: 对应 tokenizer
        tasks: 任务列表，默认为全部 23 个任务
        use_cot: 是否使用 CoT 提示
    
    返回:
        results: {任务名: {accuracy, results}} 的字典
        average: 平均准确率
    """
    if tasks is None:
        tasks = BBH_TASKS
    
    all_results = {}
    
    for task in tqdm(tasks, desc="Evaluating BBH"):
        try:
            dataset = load_dataset("lukaemon/bbh", task)
        except Exception as e:
            print(f"Warning: Could not load task '{task}': {e}")
            continue
        
        correct = 0
        total = len(dataset["test"])
        task_results = []
        
        for sample in dataset["test"]:
            prompt = create_prompt(sample["input"], use_cot)
            output = generate_response(model, tokenizer, prompt)
            prediction = extract_answer(output)
            ground_truth = sample["target"]
            
            is_correct = prediction.strip().lower() == ground_truth.strip().lower()
            if is_correct:
                correct += 1
            
            task_results.append({
                "input": sample["input"],
                "expected": ground_truth,
                "predicted": prediction,
                "correct": is_correct
            })
        
        accuracy = correct / total if total > 0 else 0
        all_results[task] = {
            "accuracy": accuracy,
            "total": total,
            "correct": correct,
            "details": task_results
        }
    
    # 计算加权平均值
    total_correct = sum(r["correct"] for r in all_results.values())
    total_samples = sum(r["total"] for r in all_results.values())
    average = total_correct / total_samples if total_samples > 0 else 0
    
    # 生成报告
    report = generate_report(all_results, average)
    
    return all_results, average, report

def generate_report(results, average):
    """生成格式化的 BBH 评估报告"""
    lines = ["## BBH 评估报告\n"]
    lines.append(f"**平均准确率**: {average:.2%}\n")
    
    lines.append("| 任务 | 准确率 | 正确数/总数 |")
    lines.append("|------|--------|-------------|")
    
    # 按准确率排序
    sorted_tasks = sorted(results.items(), 
                          key=lambda x: x[1]["accuracy"], 
                          reverse=True)
    
    for task, data in sorted_tasks:
        task_name = task.replace("_", " ").title()
        acc = data["accuracy"]
        lines.append(f"| {task_name} | {acc:.2%} | {data['correct']}/{data['total']} |")
    
    return "\n".join(lines)
```

---

## 演进与未来

### BBH 的进化路线

BBH 作为推理基准，经历了一条清晰的进化路径：

```
BIG-Bench (200+ 任务)
    └── BBH (23 个精选推理任务, 2022)
         ├── BBH with CoT (提升 10-20%, 2022)
         ├── BBH Harder (更难的子集, 2023)
         └── 对后续基准的影响:
              ├── GPQA (2023) — 研究生级科学推理
              ├── ARC-AGI (2023) — 纯抽象推理
              ├── SWE-Bench (2023) — 软件工程任务
              └── MATH Lvl 5 (2024) — 最难数学问题
```

### 当前挑战：BBH 正逐步被解决

各模型在 BBH 上的表现已从 2022 年的 ~49% 提升至 2024 年的 ~89%，正在接近人类基线（~90-91%）。这意味着：

1. **BBH 作为筛选器的功能正在减弱**：当多数模型都能达到 85%+ 时，基准的区分能力大幅降低
2. **需要更困难的推理基准**：研究者已经在探索 BBH-Harder、GPQA 等下一代的推理基准
3. **从 CoT 到更复杂的推理范式**：BBH 推动了 CoT，而 BBH 的饱和正在推动 Tree-of-Thought、Graph-of-Thought 等更强大的推理范式

### 未来方向

BBH 的 legacy 在于它深刻改变了我们评估大模型推理能力的方式。未来的推理基准将：

1. **更强调"新推理"而非"记忆"**：设计对抗数据污染的评估方式
2. **多模态推理**：BBH 仅限文本，未来将扩展至视觉-语言推理
3. **交互式评估**：从静态评估转向多轮交互式评估
4. **跨语言推理**：扩展至中文等多语言场景

---

## 相关资源

| 资源 | 链接 | 说明 |
|------|------|------|
| **BBH 论文** | https://arxiv.org/abs/2210.09261 | Suzgun et al. (2022) |
| **BIG-Bench 论文** | https://arxiv.org/abs/2206.04615 | Srivastava et al. (2022) |
| **BIG-Bench GitHub** | https://github.com/google/BIG-bench | 原始代码和数据 |
| **Hugging Face 数据集** | https://huggingface.co/datasets/lukaemon/bbh | BBH 23 个任务的数据集 |
| **lm-evaluation-harness** | https://github.com/EleutherAI/lm-evaluation-harness | 标准化评估工具 |
| **CoT 论文** | https://arxiv.org/abs/2201.11903 | Wei et al. (2022) |
| **Self-Consistency 论文** | https://arxiv.org/abs/2203.11171 | Wang et al. (2022) |
| **OpenAI 模型评估** | https://openai.com/index/gpt-4-research/ | GPT-4 BBH 结果 |
| **Anthropic 模型评估** | https://docs.anthropic.com/en/docs/about-claude/models | Claude 模型 BBH 结果 |
| **Google 模型评估** | https://blog.google/technology/ai/gemini-ultra-results/ | Gemini Ultra BBH 结果 |

---

## 总结

BBH 是大语言模型评估历史上的一个重要里程碑，它：

- **明确了多步推理的重要性**：推动了 CoT 提示和推理时计算扩展研究
- **提供了适度难度的挑战**：23 个对人类简单但对模型困难的任务
- **促进了评估标准化**：成为后续研究的重要参照基准
- **启发了新一代推理基准**：从 BBH 到 GPQA、ARC-AGI 的推理基准演进路径

虽然当前最先进模型已在 BBH 上接近饱和（~89%），但 BBH 仍然是评估模型基础推理能力的有效工具，尤其在研究**小型模型**、**新架构**或**对比不同提示策略**时。理解 BBH 的设计理念、评估方法和历史影响，有助于更好地设计和解读下一代基准测试。

---

> **核心参考文献**: Suzgun, M., Scales, N., Schärfli, N., Gehrmann, S., Tay, Y., Chung, H. W., ... & Wei, J. (2022). Challenging big-bench tasks and whether chain-of-thought can solve them. *arXiv preprint arXiv:2210.09261*.

