---
title: "WinoGrande"
path: "ai/benchmark/wino_grande"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:43.687Z"
---
# WinoGrande：大规模对抗性Winograd模式常识推理基准

## 概述

**WinoGrande** 是由艾伦人工智能研究所（Allen Institute for AI, AI2）的 Keisuke Sakaguchi、Ronan Le Bras、Chandra Bhagavatula 和 Yejin Choi 于 2019 年提出的大规模常识推理基准测试（发表于 AAAI 2020，后续在 CACM 2021 刊登）。该数据集包含 **44,000 个问题**，采用填空形式的二选一答题方式，旨在评估机器模型在常识推理方面的真实能力。

WinoGrande 的设计灵感来源于经典的 **Winograd Schema Challenge（WSC）**，但通过大规模众包和创新的对抗性过滤算法（AfLite）大幅提升了数据集的规模和难度，有效减少了模型可能利用的虚假统计偏置。

WinoGrande 的出现具有双重意义：一方面，它作为 WSC 的大规模扩展，解决了原基准统计显著性不足的问题；另一方面，AfLite 算法建立了一种新的数据构建方法论——在收集数据的同时系统性地消除偏置，这一思路深刻影响了后续多个基准的设计（如 HellaSwag、Social IQa）。

### 核心信息速览

| 项目 | 说明 |
|------|------|
| **全称** | WinoGrande: An Adversarial Winograd Schema Challenge at Scale |
| **发布机构** | Allen Institute for AI (AI2) |
| **发布时间** | 2019（初版），2021（CACM正式发表） |
| **论文链接** | [arXiv:1907.10641](https://arxiv.org/abs/1907.10641) |
| **代码仓库** | [GitHub: allenai/winogrande](https://github.com/allenai/winogrande) |
| **任务类型** | 代词消解 / 常识推理（二选一填空） |
| **数据规模** | 44,000+ 问题（训练集 + 验证集 + 测试集） |
| **数据格式** | JSON Lines (JSONL) |
| **许可协议** | MIT License |
| **人工表现** | 94.0% 准确率 |
| **当前SOTA（2024-2025）** | GPT-4o: 93.8%，Claude 3.5 Sonnet: ~92%，DeepSeek V3: 90.8% |

---

## 背景：从图灵测试到Winograd Schema

### 图灵测试的诞生与局限

1950 年，艾伦·图灵在其开创性论文《计算机器与智能》中提出了"模仿游戏"（Imitation Game），也就是后世熟知的**图灵测试**。其核心想法很简单：如果一台机器能够在文本对话中让人类无法区分它是人还是机器，那么这台机器就可以被认为是"智能的"。

图灵测试在 AI 发展史上具有里程碑意义，但也逐渐暴露出两个关键问题：

**问题一：欺骗性对话策略**
1966 年，MIT 的 Joseph Weizenbaum 开发了 **ELIZA**，一个模拟心理治疗师的对话程序。ELIZA 通过简单的模式匹配和关键词替换（如将"我很难过"转换为"你为什么感到难过"），就能让许多用户误以为它具有真正的理解能力。ELIZA 的表现证明：对话流畅性并不等同于智能。

**问题二：训练数据污染**
随着大规模语言模型（LLM）的出现，几乎所有公开的对话数据都可以被模型"记住"，这使得"开放式对话"不再是评估机器智能的有效方式。模型可能只是复述训练数据中的对话模式，而非真正理解问题。

### Winograd Schema 的提出

2011 年，多伦多大学的 **Hector Levesque** 联合 Ernest Davis 和 Leora Morgenstern 提出了 **Winograd Schema Challenge（WSC）**，作为图灵测试的替代方案。Levesque 认为，评估机器智能的关键不在于"能否像人一样交谈"，而在于**能否像人一样进行常识推理**。

Winograd Schema 的核心特点是：

| 特点 | 说明 | 优势 |
|------|------|------|
| **单句判断** | 只用一个句子的问题评估 | 无需多轮对话，评估更精确 |
| **客观答案** | 有预先确定的正确答案 | 消除主观评判的偏差 |
| **需要常识** | 必须依赖世界知识才能解答 | 统计模型无法简单绕开 |
| **对比特质** | 替换一个词可能导致答案反转 | 确保真正理解语义关系 |
| **规模小巧** | 传统WSC仅273个问题 | 专家精雕细琢的高质量 |

### 经典 Winograd Schema 问题解析

**示例 1：语义角色反转**
```
句子: The city councilmen refused the demonstrators a permit because they feared violence.
问题: "they" 指的是谁？
选项: A) 市议员  B) 示威者
正确答案: A) 市议员
```

**因果分析**：在这个句子中，"because they feared violence"（因为他们害怕暴力）是"拒绝许可"的原因。害怕暴力的应当是**拒绝者**（市议员），而不是**被拒绝者**（示威者）。如果我们把 "feared" 替换为 "advocated"（鼓吹），正确答案就会变成 B) 示威者——一个词的改变导致推理链条完全反转：

| 关键词 | 因果链 | 正确答案 |
|--------|--------|---------|
| feared | 拒绝→害怕→害怕者是拒绝方 | 市议员 |
| advocated | 拒绝→鼓吹→鼓吹者是被拒绝方 | 示威者 |

**示例 2：空间属性推理**
```
句子: The trophy would not fit in the brown suitcase because it was too large.
问题: "it" 指的是什么？
选项: A) 奖杯  B) 棕色手提箱
正确答案: A) 奖杯
```

**推理过程**：
如果 "it" 指的是手提箱，这句话应该表述为"The trophy would not fit in the brown suitcase because the suitcase was too small"（因为手提箱太小）。"too large"（太大）这个修饰语明确指向了**奖杯**，而非手提箱。

**示例 3：动作与意图**
```
句子: Joan made sure to thank Susan for all the help she had received.
问题: "she" 指的是谁？
选项: A) Joan  B) Susan
正确答案: A) Joan
```

**推理**：Joan 感谢 Susan 的帮助，是因为 Joan **自己**收到了帮助。如果句子改写为"Joan made sure to thank Susan for all the help she had given"（Joan 感谢 Susan 给予的所有帮助），"she" 则指 Susan。这里涉及到英语中 "receive" 和 "give" 的语义角色区别。

### WSC 的局限性

尽管 WSC 设计精妙，但它只有 **273 个问题**，这一规模上的不足带来了四个严重问题：

1. **统计显著性不足**：在一组 273 题中，3-4 个问题的差异（约 1-1.5%）就足以改变排名。这种敏感性意味着评估结果的统计可靠性较低。
2. **过拟合风险高**：研究团队可以针对这 273 个问题手动调整模型，而模型可能只是"背下"了这些特定问题的答案模式。
3. **人工构建成本极高**：每个 Winograd Schema 问题都需要专家级语言学家的精心设计，导致扩展成本极高。273 个问题已耗费了数年时间。
4. **难以避免偏置**：即使专家精雕细琢，仍然可能引入无意识的语言偏置。例如，特定代词与特定职业的关联可能渗透在问题设计中。

截至 2019 年，神经语言模型在 WSC 变体上的准确率已接近 90%。但这真的是常识推理能力的体现吗？还是模型仅仅是发现了 WSC 数据集中的某种统计规律？这一质疑直接推动了 WinoGrande 的诞生。

---

## WinoGrande 数据集构建

### 整体构建流程

WinoGrande 的构建是一个精心设计的三阶段流程：

```
Phase 1: 大规模众包生成
  ├── 种子名词对选取（涵盖多种语义关系）
  ├── 众包工人构建填空句子
  └── 初步质量筛选（语法检查、逻辑自洽）

Phase 2: AfLite 对抗性过滤
  ├── 训练词关联分类器
  ├── 迭代去除可被统计关联解答的问题
  └── 确保剩余问题需要真正的推理

Phase 3: 质量控制与验证
  ├── 人工审核（合理性检查）
  ├── 自动校验（格式、一致性）
  └── 最终数据集发布
```

### Phase 1：大规模众包

WinoGrande 团队通过 **Amazon Mechanical Turk**（MTurk）平台进行大规模问题收集，这是当时最大的众包平台之一。

**众包任务设计**：工人被给予两个名词短语，要求构造一个包含填空符号 `_` 的句子，使得填入其中一个名词是正确的选项。

**具体操作示例**：
```
步骤 1：系统提供名词对 → ["Sarah", "Maria"]
步骤 2：工人构造句子 → "Sarah was a much better surgeon than Maria so _ always got the easier cases."
步骤 3：工人标注正确答案 → Maria (选项2)
步骤 4：系统检查句子是否有效 → 验证填空替换后语法正确
```

为了保证数据质量，WinoGrande 团队采取了多重质量控制措施：

| 质量控制措施 | 方法 | 效果 |
|------------|------|------|
| **语法校验** | 自动检查填空替换后的句子是否合法 | 过滤语法错误 |
| **逻辑自洽** | 多人标注同一问题，验证答案一致 | 确保答案客观 |
| **工人信誉系统** | 只有历史质量高的工人才能参与 | 提高整体质量 |
| **黄金标准问题** | 混入已知答案的问题检测工人认真程度 | 识别随机作答 |

### Phase 2：AfLite 对抗性过滤算法详解

#### 核心问题：什么是数据集偏置？

众包过程中，即使有严格的质量控制，数据偏置（bias）仍然不可避免。所谓"偏置"，是指数据集中存在的某些统计规律，使得模型不经过真正推理也能正确回答。偏置就像一个作弊小抄——模型只要学会"读题"而不是"解题"，就能拿到高分。

**偏置类型一览**：

| 偏置类型 | 描述 | 示例 |
|---------|------|------|
| **位置偏置** | 正确答案总是出现在固定位置（如选项 A） | 如果70%的问题中选项 A 是正确答案，模型只需一直选 A |
| **词频偏置** | 特定词汇与正确答案存在统计关联 | "doctor" 经常对应正确答案 |
| **措辞偏置** | 句子结构与答案存在关联 | 含"because"的问题答案倾向于某个选项 |
| **社会偏置** | 职业、性别等社会刻板印象 | 护士→女性，外科医生→男性 |
| **嵌入偏置** | 词嵌入空间中隐藏的语义关联 | 最隐蔽、最难检测的偏置 |

#### 传统偏置检测方法的不足

在 AfLite 之前，偏置检测主要依赖**人工审查**——由标注者识别看起来"太简单"的问题。这种方法有两个致命缺陷：

1. **无法规模化**：人工审查 44k 个问题的成本极高
2. **无法检测嵌入级偏置**：人类无法凭直觉判断词嵌入空间中的统计模式

#### AfLite 数学原理

AfLite（Adversarial Filtering Lite）的核心思想是：**如果我们能训练一个简单的模型，仅通过词关联就能在某个问题上取得显著高于随机水平的准确率，那么这个问题就存在偏置，应该被过滤掉。**

**形式化定义**：

设 $D = \{(q_1, y_1), (q_2, y_2), \ldots, (q_n, y_n)\}$ 为候选问题集合，其中 $q_i$ 是第 $i$ 个问题（包含句子和两个选项），$y_i \in \{1, 2\}$ 是正确答案。

定义一个**词关联分类器** $C$，其分类依据是问题 $q$ 和选项 $a_j$ 之间的词汇共现模式。在 AfLite 中使用对数线性模型：

$$P(y = 1 | q) = \frac{\exp(\mathbf{w}^T \phi(q, a_1))}{\sum_{j \in \{1,2\}} \exp(\mathbf{w}^T \phi(q, a_j))}$$

其中：
- $\phi(q, a_j)$ 是特征函数，提取问题句子和选项 $a_j$ 之间的 n-gram 关联特征
- $\mathbf{w}$ 是模型参数，通过最大似然估计在 $D$ 上训练得到

**具体数值示例**：

假设在候选集合中有以下问题：

| 问题ID | 句子 | 选项1 | 选项2 | 正确答案 |
|--------|------|-------|-------|---------|
| q1 | The doctor examined _ carefully. | the patient | the nurse | 1 |
| q2 | The nurse helped _ with the medication. | the doctor | the patient | 1 |
| q3 | _ was driving the car when it broke down. | The man | The woman | 1 |
| q4 | _ cooked dinner for the family. | The woman | The man | 1 |

如果训练一个简单的词关联分类器 $C$，它可能会学到模式：
- "doctor" 对应 "patient"（共现频率高）
- "nurse" 对应 "doctor"
- "driving" 对应 "man"
- "cooked" 对应 "woman"

经过 AfLite 检测，$C$ 在 q1-q4 上的准确率达到 100%（4/4），远高于随机水平 50%。因此这些问题很可能被过滤掉。

**迭代过滤过程**：

```
Algorithm: AfLite(D, θ)
  Input: 候选数据集 D, 准确率阈值 θ (通常 0.55-0.60)
  Output: 过滤后的数据集 D_filtered

  repeat
    1. 在 D 上训练词关联分类器 C
    2. 用 C 预测 D 中每个问题 q 的答案
    3. 计算 C 在 D 上的整体准确率 acc
    4. 找出 C 预测正确的问题集 D_correct
    5. 从 D 中移除 D_correct 中"最容易被正确预测"的问题
    6. 更新 D ← D \ D_correct
  until acc ≤ θ

  return D
```

**AfLite 的创新之处**：传统方法只处理人类可检测的词汇级关联，而 AfLite 将偏置检测扩展到**嵌入空间关联**。具体做法是使用预训练词向量（如 GloVe、word2vec），将问题和选项映射到嵌入空间，然后计算它们之间的语义距离。如果嵌入空间中的距离模式能显著预测答案，说明存在嵌入级别偏置。

**嵌入关联检测示例**：
```
问题: "The surgeon operated on the patient because _ had the expertise."
选项: A) surgeon  B) patient

在 GloVe 嵌入空间中：
  cos(surgeon, expertise) = 0.42 (较高)
  cos(patient, expertise) = 0.15 (较低)
  
→ "expertise" 在嵌入空间中与 "surgeon" 的语义距离更近
→ 这种关联在纯词汇层面可能不被人类察觉
→ 但嵌入模型可以利用这个信号
→ AfLite 能检测并过滤这种问题
```

#### AfLite 的过滤效果

WinoGrande 论文中报告了 AfLite 过滤前后的数据偏置水平对比：

| 指标 | 过滤前 | 过滤后 | 变化 |
|------|--------|--------|------|
| 词关联分类器准确率 | 72.3% | 54.2% | -18.1% |
| 嵌入关联分类器准确率 | 68.7% | 53.8% | -14.9% |
| 数据集大小 | ~170k 候选 | 44k 最终 | -74.3% |
| 需要推理的比例 | 低 | 高 | 显著提升 |

可见，AfLite 去除了约 74% 的候选问题，将偏置水平从超过 70% 降低到接近随机（50%），大幅提升了数据集的质量。

### Phase 3：数据集规模与版本

WinoGrande 提供了不同规模的数据集，支持从快速实验到完整训练的不同需求：

| 数据集版本 | 训练集大小 | 相对于完整集比例 | 适用场景 |
|-----------|-----------|----------------|---------|
| **train_xs** | 160 | 0.36% | 快速原型开发、调试pipeline |
| **train_s** | 640 | 1.44% | 超轻量实验、特征工程测试 |
| **train_m** | 2,558 | 5.77% | 小规模训练、基线模型评估 |
| **train_l** | 10,234 | 23.07% | 中等规模实验，多数研究使用 |
| **train_xl** | 44,351 | 100% | 完整训练集，最高准确率 |
| **dev** | 1,267 | - | 验证集（公开，用于调参） |
| **test** | 1,767 | - | 测试集（需提交到排行榜） |

**数据集的标题**：WinoGrande 的名称是"Winograd"和"Grande"（西班牙语"大"）的结合，寓意"大规模版本的 Winograd Schema"。

---

## 问题格式与分类分析

### 标准化问题格式

WinoGrande 中每个问题的标准化格式是：

```
{sentence_with_blank}
选项1：{option1}
选项2：{option2}
正确答案：1 或 2
```

### 分类示例集

**类别 1：职业与社会角色（职业常识）**

**示例 1-1**：
```
Sarah was a much better surgeon than Maria so _ always got the easier cases.
A) Sarah   B) Maria
正确答案：B) Maria
```
**推理链**："better surgeon" → 更好的外科医生处理更难的手术 → Maria 是那个"更差的"外科医生 → 她得到了更简单的病例。

**示例 1-2**：
```
The plumber and the electrician both came to fix the house, but _ was the one who dealt with the wiring.
A) the plumber   B) the electrician
正确答案：B) the electrician
```
**推理链**：电工负责电路维修，水管工负责管道维修 → "wiring"（布线）是电工的工作范畴。

**类别 2：因果关系推理**

**示例 2-1**：
```
The fisherman dropped his cellphone into the river, so _ was really upset.
A) the fisherman   B) the cellphone
正确答案：A) the fisherman
```
**推理链**：手机掉入河中 → 只有人类会产生"沮丧"这种情感 → 手机本身不会有情感反应。

**示例 2-2**：
```
The heavy rain caused the river to flood, and _ damaged many houses.
A) the rain   B) the flooding
正确答案：B) the flooding
```
**推理链**：洪水是导致房屋损坏的直接原因，雨水本身不会直接损害房屋。这里需要区分"原因"和"结果"——雨水是原因，洪灾是结果，造成实际破坏的是结果。

**类别 3：物理属性与空间关系**

**示例 3-1**：
```
The glass fell off the table and _ broke into pieces.
A) the glass   B) the table
正确答案：A) the glass
```
**推理链**：玻璃杯从桌上掉落 → 玻璃是易碎品 → 碎的是玻璃而非桌子。

**示例 3-2**：
```
The box was too small for the books so _ couldn't fit inside.
A) the box   B) the books
正确答案：B) the books
```
**推理链**：盒子太小 → 是书放不进去，而不是盒子本身无法放进某处。理解"too X for Y"的结构含义。

**类别 4：情感与意图推理**

**示例 4-1**：
```
Alex won the lottery so _ decided to throw a big party.
A) Alex   B) the lottery
正确答案：A) Alex
```
**推理链**：只有有意识的生命体才能做出决定 → 中彩票的人是决策者。

**示例 4-2**：
```
The mother scolded her son because _ had broken the vase.
A) the mother   B) her son
正确答案：B) her son
```
**推理链**：责骂的原因是有人打破花瓶 → 打破花瓶的人是儿子 → 母亲责骂是因为儿子的行为。

**类别 5：时序与顺序推理**

**示例 5**：
```
After finishing the exam, _ handed in the paper and left the room.
A) the student   B) the exam
正确答案：A) the student
```
**推理链**：只有人才会"完成考试"→"交卷"→"离开房间"这一系列动作，试卷本身不具备行动能力。

### 问题类别统计分布

根据 WinoWhat（2025）的研究，WinoGrande 验证集中的问题大致按以下类别分布：

| 常识类别 | 占比 | 难度评估（人工判断） | 典型学习难度 |
|---------|------|-------------------|------------|
| 物理常识 | ~28% | 较容易 | 低 |
| 社会常识 | ~25% | 中等 | 中 |
| 因果推理 | ~20% | 较难 | 中高 |
| 情感常识 | ~15% | 中等 | 中 |
| 空间常识 | ~8% | 较容易 | 低 |
| 时序推理 | ~4% | 中等 | 中 |

不同类别的学习难度差异显著，物理常识和空间常识类问题模型较快就能掌握，而因果推理类问题即使在大量训练后仍有明显提升空间。

---

## 模型性能全景

### 原始论文（2019-2021）的表现

Sakaguchi 等人在原始论文中报告了不同方法在 WinoGrande（完整版）上的准确率：

| 方法 | 架构 | 使用训练数据 | 准确率 |
|------|------|-------------|--------|
| **随机猜测** | - | - | 50.0% |
| 词关联分类器（AfLite基线） | 对数线性模型 | 100% | 54.2% |
| GPT-2 (full) | Transformer Decoder (1.5B) | 100% | 59.4% |
| BERT-Large | Transformer Encoder (340M) | 100% | 66.2% |
| RoBERTa-Large | Transformer Encoder (355M) | 2% | 66.5% |
| RoBERTa-Large | Transformer Encoder (355M) | 5% | 69.8% |
| RoBERTa-Large | Transformer Encoder (355M) | 10% | 72.6% |
| RoBERTa-Large | Transformer Encoder (355M) | 20% | 75.2% |
| RoBERTa-Large | Transformer Encoder (355M) | 50% | 77.8% |
| RoBERTa-Large | Transformer Encoder (355M) | 100% | 79.1% |
| **人类表现** | - | - | **94.0%** |

**关键发现**：
1. 最佳模型（RoBERTa-Large）与人类仍有约 15% 的差距，说明 WinoGrande 在发布时确实是一个高难度的基准
2. 数据量从 2% 提升到 100% 带来了约 12.6% 的准确率提升，说明**规模确实重要**
3. 从 50% 到 100% 的数据量，准确率仅提升 1.3%，呈现**明显的边际收益递减**

### 训练数据量与准确率的关系曲线

WinoGrande 论文中最引人注目的发现之一是模型准确率与训练数据量之间的关系：

```
准确率(%)
80 ┤
79 ┤                                                  ● 79.1% (100%)
78 ┤                                            ● 77.8% (50%)
77 ┤
76 ┤                                      ● 75.2% (20%)
75 ┤
74 ┤
73 ┤                                ● 72.6% (10%)
72 ┤
71 ┤
70 ┤                          ● 69.8% (5%)
69 ┤
68 ┤
67 ┤                    ● 66.5% (2%)
66 ┤
   └───┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────
      0%   10%  20%  30%  40%  50%  60%  70%  80%  90%  100%
                      训练数据使用比例
```

**数据分析**：
- 使用 2% 的数据（~887 样本）就能达到 66.5% 准确率，远超随机水平
- 使用 10% 的数据（~4,435 样本）达到 72.6%，已经接近使用所有数据的 91.8% 效果
- 从 10% 到 100% 的数据量增长（10x），准确率仅提升 6.5%，说明**预训练语言模型从少量标注数据中就能学到大量常识**

这一发现为**少样本学习**（few-shot learning）和**零样本评估**提供了新的启示：如果模型在极少量标注数据上就能做得很好的推理任务，那么它的知识主要是来自预训练阶段的大规模无监督学习，而非下游任务的标注数据。

### 迁移学习效果

WinoGrande 不仅是一个评估基准，也是一个优秀的**训练资源**。在 WinoGrande 上微调后的模型，在其他常识推理基准上的表现有显著提升：

| 基准 | 任务类型 | 原最佳 | WinoGrande微调后 | 提升幅度 |
|------|---------|--------|-----------------|---------|
| **WSC** | 代词消解 | 72.2% | **90.1%** | +17.9% |
| **DPR** | 代词消解 | 76.4% | **93.1%** | +16.7% |
| **COPA** | 因果推理 | 71.2% | **90.6%** | +19.4% |
| **KnowRef** | 知识推理 | - | **85.6%** | 新SOTA |
| **Winogender** | 性别偏置检测 | - | **97.1%** | 新SOTA |

**解读**：迁移学习的巨大成功（COPA 提升 19.4%）说明 WinoGrande 确实捕捉到了可迁移的常识推理能力，而不仅仅是数据集特有的模式。同时，在 Winogender（一个检测性别偏置的数据集）上达到 97.1% 的高分，也说明 WinoGrande 数据的构建过程有效减少了性别偏置。

### 2024-2025 年主流 LLM 表现

随着大语言模型技术的快速发展，WinoGrande 上的表现已经发生了根本性变化：

| 排名 | 模型 | 开发者 | 参数规模 | 准确率 |
|------|------|--------|---------|--------|
| 1 | GPT-4o (2024-05-13) | OpenAI | 未公开 | **93.8%** |
| 2 | GPT-4o (2024-08-06) | OpenAI | 未公开 | **92.8%** |
| 3 | Claude 3.5 Sonnet | Anthropic | 未公开 | **~92.0%** |
| 4 | DeepSeek V3 | DeepSeek | 671B MoE | **90.8%** |
| 5 | GPT-4 (turbo) | OpenAI | 未公开 | **87.5%** |
| 6 | Command R+ | Cohere | 104B | **85.4%** |
| 7 | Qwen2 72B Instruct | Alibaba | 72B | **85.1%** |
| 8 | Qwen2.5 72B Instruct | Alibaba | 72B | **84.5%** |
| 9 | Llama 3.1 70B | Meta | 70B | **83.2%** |
| 10 | Gemma 2 27B | Google | 27B | **80.1%** |
| 11 | Hermes 3 70B | Nous Research | 70B | **79.8%** |
| 12 | Phi-3.5-MoE | Microsoft | 60B MoE | **78.2%** |
| 13 | Mistral NeMo 12B | Mistral AI | 12B | **76.5%** |
| 14 | Qwen2.5-Coder 32B | Alibaba | 32B | **76.0%** |
| 15 | Gemma 2 9B | Google | 9B | **73.8%** |

### 模型规模与准确率的关系

从以上数据可以看出，WinoGrande 准确率与模型规模之间存在一定但非线性的关系：

| 模型规模区间 | 代表模型 | 准确率范围 | 每B参数增益 |
|-------------|---------|-----------|-----------|
| < 10B | Gemma 2 9B, Ministral 8B | 73-76% | 基线 |
| 10-30B | Mistral NeMo 12B, Gemma 2 27B | 76-80% | ~0.3%/B |
| 30-100B | Qwen2 72B, Llama 3.1 70B | 80-86% | ~0.15%/B |
| > 100B/前沿 | GPT-4o, Claude 3.5 | 87-94% | 边际递减 |

**观察**：
- 从 9B 到 27B（3x 参数），准确率提升约 6.3%（73.8%→80.1%）
- 从 27B 到 72B（2.7x 参数），准确率提升约 5%（80.1%→85.1%）
- 而从前沿模型到人类水平（85.1%→94.0%），还需要约 9% 的提升空间，但模型参数已经数十倍增长

这说明在 WinoGrande 这类任务上，**模型规模和推理能力并非简单正比关系**，模型架构、训练数据质量和训练策略同样重要。

### 三年进化趋势

WinoGrande 上的准确率在短短三年内从 59% 飙升到 94%，展示了大语言模型的快速进步：

| 时间节点 | 代表性模型 | 准确率 | 进步幅度 |
|---------|-----------|--------|---------|
| 2019 中 | GPT-2 (1.5B) | 59.4% | 基线 |
| 2019 末 | RoBERTa-Large (355M) | 79.1% | +19.7% |
| 2022 初 | GPT-3 (175B) | ~83% | +3.9% |
| 2023 初 | GPT-4 (未公开) | ~87% | +4% |
| 2023 末 | GPT-4 Turbo | 87.5% | +0.5% |
| 2024 中 | GPT-4o | 93.8% | +6.3% |
| 2025 | Claude Opus 4/GPT-5 | ~94%+ | ~0.2% |

WinoGrande 正在接近**完全饱和**——人类水平的上限就在 94%，模型已经几乎追平。

---

## AfLite 方法论深度分析

### 为何简单词关联分类器就能检测偏置？

一个对 AI 研究者来说直观但不一定显而易见的事实是：如果数据集存在偏置，即使是极其简单的模型也能利用它。这意味着对于复杂模型（如 BERT、GPT）所达到的高准确率，我们无法判断多少来自真正的推理，多少来自对偏置的学习。

**思维实验**：
假设一个训练集有 44k 个问题，其中存在一个偏置模式——"doctor"这个单词出现时，正确答案总是"doctor"。那么：

1. 简单的词频分类器只需记住"doctor→选doctor"就能获得高准确率
2. BERT 也会学到这个模式，但它的表现看起来像"推理"
3. 我们无法区分 BERT 的"推理"和"统计模式匹配"

AfLite 通过计算简单模型能利用多少偏置，来量化数据集"被污染"的程度。

### AfLite 的特点与局限

| 方面 | 特点 | 局限 |
|------|------|------|
| **偏置检测** | 自动化、可扩展 | 只能检测已知类型的偏置 |
| **过滤效率** | 高（去除 74% 候选问题） | 可能误删需要推理但碰巧有词关联的问题 |
| **嵌入关联** | 创新性地检测嵌入空间偏置 | 依赖预训练词向量的质量 |
| **计算成本** | 低（对数线性模型） | 无法检测 transformer 级的偏置 |
| **可解释性** | 可解释：明确知道过滤原因 | 难以解释嵌入关联的具体含义 |

### 与传统偏置减少方法的对比

| 方法 | 代表工作 | 偏置检测范围 | 是否需要人工 | 可扩展性 |
|------|---------|-------------|------------|---------|
| **人工审查** | WSC 构建 | 已知偏置 | 是 | 差 |
| **对抗性过滤（基础版）** | 早期对抗性过滤 | 词关联偏置 | 否 | 中 |
| **AfLite（WinoGrande）** | Sakaguchi 2021 | 词关联+嵌入关联 | 否 | 好 |
| **数据增强** | 平衡采样 | 特定分布偏置 | 可能 | 中 |
| **反事实数据增强** | 替换敏感属性 | 社会偏置 | 需设计 | 中 |

AfLite 的开创性在于它首次将偏置检测的范围扩展到嵌入空间，而且整个过程完全自动化，无需人工干预。

---

## 局限性与批判性分析

### 1. 偏置的残余与隐蔽性

尽管 AfLite 大幅减少了虚假关联，但完全消除数据偏置几乎是一个不可完成的任务。Kocijan 等人（2023）的综述研究指出：

- 即便经过 AfLite 过滤，模型在 WinoGrande 上的性能仍然与被过滤的候选集性能高度相关
- 这说明可能存在 AfLite 未能检测的**高阶偏置**（需要 transformer 级别的模型才能发现的高级统计模式）
- 一些偏置可能是众包过程固有的，如特定人群的语言习惯

### 2. 记忆化效应

2025 年发表的 **WinoWhat** 研究（arXiv:2503.23779）提出了一个更有力的质疑。该研究对 WinoGrande 验证集中的每个问题进行了**同义改写**（paraphrase），生成了一个新数据集 WinoWhat，然后对比了模型在原始版本和改写版本上的表现：

**WinoWhat 实验结果**：

| 模型类型 | 原始WinoGrande | WinoWhat（改写版） | 下降幅度 |
|---------|---------------|-------------------|---------|
| 小型LLM (< 7B) | ~65% | ~55% | -10% |
| 中型LLM (7-30B) | ~78% | ~65% | -13% |
| 大型LLM (70B+) | ~90% | ~75% | -15% |
| GPT-4o | ~93.8% | ~80% | ~-14% |

**关键发现**：
1. **所有模型在改写版上表现均显著下降**，说明模型依赖的不仅是推理能力
2. **大型模型下降幅度更大**（-15%），说明它们可能更多依赖于训练数据中的记忆化模式
3. **改写后的准确率差距才更接近"真正的"推理能力**——大约在 75-80% 水平，远低于 90%+

这一实验表明：WinoGrande 可能**高估了 LLM 的常识推理能力**。

### 3. 任务本质的质疑

一些批评者（Neri & Cozman, 2023）提出了一个更为根本性质疑：WSC/WinoGrande 本质上是否测试了"常识推理"？

他们的论证如下：

- WinoGrande 是**完形填空任务**（Cloze Task）——遮住一个词让模型预测
- BERT 等模型的预训练任务就是**掩码语言建模**（Masked Language Model, MLM）——遮住部分 token 让模型预测
- 两者的任务形式高度相似：MLM：`The [MASK] sat on the mat.` → 预测 "cat"；WinoGrande：`_ won the lottery so [MASK] decided to throw a party.` → 预测 "Alex"
- 模型在 WinoGrande 上的优异表现可能只是 MLM 预训练泛化的结果，而非真正的常识推理

这个批评难以完全反驳，但要承认即使 MLM 任务本身也需要一定程度的"理解"才能做好。

### 4. 文化偏置

WinoGrande 的数据集完全基于英语（美式英语），且主要来自美国众包工人群体。这导致了两个问题：

1. **文化特定性**：某些"常识"在其他文化中可能不成立。例如西方语境中"外科医生比护士地位高"的隐含假设在跨文化场景中不一定成立。
2. **语言特殊性**：英语的语法结构（如代词系统、被动语态）与中文等语言差异巨大，WinoGrande 问题无法直接翻译使用。

### 5. 基准饱和与生命周期

WinoGrande 的饱和度分析引发了更广泛的思考——**AI 基准的生命周期**：

```
准确率
100% ┤● 人类水平
  90% ┤        ●●●      ← GPT-4o/Claude 3.5 进入此区域
  80% ┤     ●
  70% ┤  ●                 ← RoBERTa-Large 明显低于人类
  60% ┤●
  50% ┤● 随机基线
     └────────────────────
     发布    1年    2年    3年    4年    5年
```

| 生命周期阶段 | 描述 | 持续时间 |
|------------|------|---------|
| **第一阶段（起步期）** | 模型远低于人类水平，基准有效区分 | 0-1 年 |
| **第二阶段（追赶期）** | 模型快速进步，差距缩小 | 1-2 年 |
| **第三阶段（瓶颈期）** | 模型接近人类水平，区分度下降 | 2-3 年 |
| **第四阶段（饱和期）** | 模型超越/持平人类，基准需要更新 | 3-4 年 |

WinoGrande 在 2019-2025 的六年内走过了完整的生命周期。当一个基准趋近饱和时，它不再能区分模型之间的真实能力差异，需要设计更难的基准来继续推动研究。

---

## 与其他常识推理基准的多维对比

### 核心指标对比

| 基准 | 全称 | 题型 | 规模 | 发布年份 | 构建方法 | 2024年SOTA | 人工水平 | 饱和状态 |
|------|------|------|------|---------|---------|-----------|---------|---------|
| **WinoGrande** | An Adversarial Winograd Schema Challenge at Scale | 二选一填空 | 44k | 2019/2021 | 众包+AfLite | ~93.8% | 94% | ⚠️ 接近饱和 |
| **WSC** | Winograd Schema Challenge | 代词消解 | 273 | 2011 | 专家构建 | ~90% | ~96% | ✅ 已饱和 |
| **PIQA** | Physical Interaction QA | 二选一 | 16k | 2020 | 众包 | ~92% | ~95% | ⚠️ 接近饱和 |
| **CSQA** | Commonsense QA | 多项选择 | 9k | 2019 | 众包 | ~88% | ~91% | ◐ 尚有余量 |
| **HellaSwag** | Hard End-of-Line | 四选一 | 70k | 2019 | 对抗性过滤 | ~94% | ~95% | ⚠️ 接近饱和 |
| **Social IQa** | Social Interaction QA | 多项选择 | 33k | 2019 | 众包 | ~86% | ~89% | ◐ 尚有余量 |
| **ARC-Challenge** | AI2 Reasoning Challenge | 多项选择 | 2.6k | 2018 | 考试题 | ~93% | ~94% | ⚠️ 接近饱和 |
| **OBQA** | OpenBookQA | 多项选择 | 0.5k | 2018 | 教科书+众包 | ~92% | ~92% | ✅ 已饱和 |

### 基准难度对比（以 Human Performance Gap 衡量）

一个更有意义的指标是**模型与人类水平的差距**：

| 基准 | 2024年模型水平 | 人类水平 | 差距 | 难度排名 |
|------|--------------|---------|------|---------|
| **Social IQa** | ~86% | ~89% | 3% | 最接近人类 |
| **WinoGrande** | ~93.8% | ~94% | 0.2% | ⬆️ |
| **HellaSwag** | ~94% | ~95% | 1% | ⬆️ |
| **CSQA** | ~88% | ~91% | 3% | ↗️ |
| **ARC-Challenge** | ~93% | ~94% | 1% | ↗️ |
| **PIQA** | ~92% | ~95% | 3% | ↗️ |
| **OBQA** | ~92% | ~92% | 0% | ➡️ 已饱和 |

WinoGrande 的 0.2% 差距已经极小，从基准的角度看，它作为 AI 常识推理能力"挑战者"的使命基本完成。但作为**评估工具**，它仍然有参考价值。

### 与其他基准的互补性

WinoGrande 虽然趋于饱和，但与其他基准组合使用时仍然有效。一个全面评估 LLM 常识推理能力的"小套餐"通常包括：

```
常识推理评估包 = WinoGrande（代词消解+常识）
                 + HellaSwag（故事续写+物理常识）
                 + PIQA（物理交互）
                 + Social IQa（社交常识）
                 + CSQA（综合常识）
```

这种组合覆盖了不同类型和多维度的常识推理能力，避免了单一基准的局限性。

---

## 实践指南

### 数据集下载

```bash
# 方式一：从官方 GitHub 仓库下载
git clone https://github.com/allenai/winogrande.git
cd winogrande

# 运行下载脚本（会自动下载所有数据版本）
bash download_winogrande.sh

# 方式二：直接使用 huggingface datasets 库
pip install datasets
```

### 数据集加载（Hugging Face Datasets）

```python
from datasets import load_dataset

# 加载 WinoGrande（完整版本）
dataset = load_dataset("winogrande", "winogrande_xl")

# 查看数据格式
print(dataset["train"][0])
# 输出：
# {
#   'sentence': 'Sarah was a much better surgeon than Maria so _ always got the easier cases.',
#   'option1': 'Sarah',
#   'option2': 'Maria',
#   'answer': '2'
# }

# 加载不同规模的版本
xs_dataset = load_dataset("winogrande", "winogrande_xs")  # 160 样本
s_dataset = load_dataset("winogrande", "winogrande_s")    # 640 样本
m_dataset = load_dataset("winogrande", "winogrande_m")    # 2558 样本
l_dataset = load_dataset("winogrande", "winogrande_l")    # 10234 样本
```

### 完整评估脚本

```python
import json
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM
from datasets import load_dataset

def evaluate_model_on_winogrande(model_name="gpt2", dataset_size="winogrande_xs"):
    """
    在 WinoGrande 上评估一个语言模型。
    
    Args:
        model_name: Hugging Face 模型名称
        dataset_size: 数据集版本（xs/s/m/l/xl）
    """
    # 加载模型和 tokenizer
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForCausalLM.from_pretrained(model_name)
    model.eval()
    
    # 加载数据集
    dataset = load_dataset("winogrande", dataset_size, split="validation")
    
    correct = 0
    total = len(dataset)
    
    for i, example in enumerate(dataset):
        sentence = example["sentence"]
        opt1 = example["option1"]
        opt2 = example["option2"]
        answer = int(example["answer"])
        
        # 构造两个候选句子
        sent1 = sentence.replace("_", opt1)
        sent2 = sentence.replace("_", opt2)
        
        # 计算困惑度（perplexity），选择困惑度更低的句子
        with torch.no_grad():
            inputs1 = tokenizer(sent1, return_tensors="pt")
            inputs2 = tokenizer(sent2, return_tensors="pt")
            
            loss1 = model(**inputs1, labels=inputs1["input_ids"]).loss
            loss2 = model(**inputs2, labels=inputs2["input_ids"]).loss
        
        pred = 1 if loss1 < loss2 else 2
        
        if pred == answer:
            correct += 1
    
    accuracy = correct / total
    print(f"Model: {model_name}")
    print(f"Dataset: {dataset_size}")
    print(f"Accuracy: {accuracy:.4f} ({correct}/{total})")
    return accuracy
```

### 提交到排行榜

WinoGrande 测试集不公开标签，需要将预测结果提交到官方排行榜进行验证。预测文件格式：

```
# sample-submission-labels.lst
winogrande_test_0  1
winogrande_test_1  2
winogrande_test_3  1
winogrande_test_4  2
...
```

每行格式：`{问题ID}  {预测标签（1或2）}`

---

## 最新进展（2025-2026）

### WinoWhat：测试改写对评估的影响

2025 年的 WinoWhat 研究是 WinoGrande 领域近年最重要的进展。研究者发现了一个值得警惕的事实：

**实验设计**：
- 保留 WinoGrande 验证集的问题语义结构
- 使用人工+LLM 辅助对所有问题进行同义改写
- 确保改写版本与原版本在语义上等价
- 对比模型在原始版和改写版上的表现

**结果**：所有主流模型在改写版上准确率下降 10-15%，说明 WinoGrande 中存在模型可利用的词汇级线索。

**意义**：WinoWhat 的发现表明，在评估 LLM 时加入**语义保持的改写操作**，可以得到对推理能力更纯净的度量。

### 多语言拓展

WinoGrande 的拓展工作正在多个语言方向展开：

- **Afri-WinoGrande**：HELM Lite 推出的非洲语言变体，覆盖 11 种低资源语言
- **中文 WinoGrande**：正在开发中，需要解决中文语法结构差异（中文没有显式代词系统）
- **跨语言迁移**：研究在英文 WinoGrande 上训练的模型如何迁移到其他语言

### 在综合评估体系中的地位

WinoGrande 已在多个大型评估框架中占据核心位置：

- **HELM**（Stanford）：WinoGrande 是核心组件之一，与 MMLU、GSM8K 等并列
- **Open LLM Leaderboard**（Hugging Face）：将 WinoGrande 作为评估 LLM 常识推理能力的标准指标
- **LLM Stats**：建立了 WinoGrande 排行榜，持续追踪模型性能变化

---

## 总结与展望

### WinoGrande 的核心贡献

| 贡献维度 | 具体内容 | 影响 |
|---------|---------|------|
| **大规模数据集** | 44k 问题，相比 WSC 的 273 题提升 160 倍 | 解决统计显著性不足的问题 |
| **AfLite 算法** | 创新性嵌入关联对抗性过滤 | 偏置减少方法论的里程碑 |
| **迁移学习价值** | 在 5 个基准上创下新 SOTA | 验证了大规模常识数据的有用性 |
| **基准设计范式** | 从"专家精雕"到"众包+自动化过滤" | 降低了高质量基准的构建门槛 |
| **AI 进步记录** | 追踪了 LLM 在常识推理上的 6 年进步 | 为 AI 能力评测留下了有价值的数据库 |

### 未来方向

1. **更难的基准设计**：尽管 AfLite 可以过滤已知偏置，但模型可能利用更隐蔽的偏置。未来的基准需要更精细的对抗性设计。

2. **动态评估**：静态基准存在记忆化问题，未来的评估可能采用**动态生成的测试集**，每次评估时创建新问题。

3. **跨模态常识**：当前常识推理主要集中在文本领域，未来需要**视觉-语言结合**的常识推理评估。

4. **从"答对"到"解释"**：不仅看答案是否正确，还要评估模型的**推理过程**——它能否解释为什么做出这样的选择。

尽管 WinoGrande 正逐渐趋近饱和，但它在数据建设方法论上的贡献——特别是 AfLite 对抗性过滤的思路——将长期影响未来基准的设计。对于评估新一代 AI 系统的常识推理能力，WinoGrande 仍然是一个不可或缺的参考基准，但研究者在使用时应该认识到它的局限性，并结合其他基准进行综合评估。

---

## 参考文献

1. Sakaguchi, K., Le Bras, R., Bhagavatula, C., & Choi, Y. (2021). WinoGrande: An Adversarial Winograd Schema Challenge at Scale. *Communications of the ACM*, 64(9), 99-106. [arXiv:1907.10641](https://arxiv.org/abs/1907.10641)
2. Levesque, H., Davis, E., & Morgenstern, L. (2011). The Winograd Schema Challenge. *AAAI Spring Symposium*.
3. Kocijan, V., Lukasiewicz, T., Davis, E., Marcus, G., & Morgenstern, L. (2023). A Review of Winograd Schema Challenge Datasets and Approaches. *arXiv preprint*.
4. Neri, H., & Cozman, F. (2023). Who Killed the Winograd Schema Challenge? *BRACIS 2023*.
5. WinoWhat: A Parallel Corpus of Paraphrased WinoGrande. (2025). *arXiv:2503.23779*.
6. [WinoGrande GitHub Repository](https://github.com/allenai/winogrande) - 数据下载与评估脚本
7. [LLM Stats WinoGrande Leaderboard](https://llm-stats.com/benchmarks/winogrande) - 模型表现排行
8. [HELM Lite - Stanford CRFM](https://crfm.stanford.edu/helm/lite/latest/) - 综合评估框架

---

> 此页面为 [AI 知识体系](/ai/index) 的一部分，内容持续更新中。

