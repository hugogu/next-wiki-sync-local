---
title: "LiveCodeBench：全流程无污染的代码生成基准测试"
path: "ai/benchmark/livecodebench"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:51.073Z"
---
# LiveCodeBench：全流程无污染的代码生成基准测试

## 概述

LiveCodeBench 是一个**去数据污染（Contamination-Free）** 的代码生成基准测试，由 Naman Jain、King Han、Alex Gu 等人于 2024 年 3 月提出（arXiv:2403.07974），并被 **ICLR 2025** 接收为 Conference Paper。与 HumanEval、MBPP 等静态基准不同，LiveCodeBench 持续从 **LeetCode、AtCoder、CodeForces** 三大竞赛平台收集最新编程题目，确保模型在测试前从未见过这些题目。它不仅是代码生成基准，还覆盖了**自我修复（Self-Repair）**、**代码执行（Code Execution）** 和**测试输出预测（Test Output Prediction）** 等更全面的代码能力维度。

截至 2026 年 5 月，LiveCodeBench 已评估超过 70 个模型，包含 500+ 道持续更新的高质量编程题，成为衡量 LLM 代码能力的事实标准之一。

### 核心设计动机

在 LiveCodeBench 出现之前，代码评估面临一个核心困境：

> **静态基准（HumanEval / MBPP）上的分数已经失去区分度。** 到 2023 年末，许多模型在 HumanEval 上达到 80-95% 的 pass@1，在这些基准上已经无法区分不同模型之间的真实能力差距。更严重的是，这些题目公开多年，几乎所有后来的模型在训练过程中都"见过"它们，分数包含了大量记忆成分，而非真实推理能力。

LiveCodeBench 通过**持续引入全新题目**从根本上解决了这个问题。

## 数据来源与题目采集

LiveCodeBench 从三个主流的竞争编程平台持续采集题目，每个平台有不同的难度梯度和题目风格：

### LeetCode（力扣）

- **题目来源**：每周竞赛（Weekly Contest / Biweekly Contest）
- **难度范围**：Easy / Medium / Hard
- **每题分值**：通过率 70%+ 为 Easy，30%-70% 为 Medium，<30% 为 Hard
- **特点**：偏重实际工程中常用的数据结构和算法，如数组操作、动态规划、图论等
- **通过率分布**（在竞赛平台上）：

| 难度 | 平均通过率 | 典型题目类型 | 平均编码行数 |
|------|-----------|-------------|------------|
| Easy | 75-85% | 数组、字符串、哈希表 | 15-30 行 |
| Medium | 35-55% | DP、树、二分查找、BFS/DFS | 30-60 行 |
| Hard | <25% | 复杂 DP、图论、高级数据结构 | 50-100+ 行 |

### AtCoder（日本竞赛平台）

- **题目来源**：ABC（AtCoder Beginner Contest）、ARC（Regular Contest）、AGC（Grand Contest）
- **难度范围**：ABC A/B/C/D（入门到中等），ARC E/F（中等到困难），AGC（困难）
- **特点**：题目设计精良，强调数学推导和算法思维，尤其擅长组合数学、数论题
- **与 LeetCode 的区别**：AtCoder 更注重纯算法竞赛能力，而非工程实战

### CodeForces（俄罗斯竞赛平台）

- **题目来源**：Div.2 / Div.1 / Div.3 竞赛
- **难度范围**：800-3500+ Rating（Codeforces 特有的分级系统）
- **特点**：全球最大的竞争编程平台，题目范围最广、难度梯度最陡峭
- **参与度**：每题平均 10,000+ 参赛者，统计数据可靠

### 难度引导的题目筛选策略

LiveCodeBench 引入了**难度引导的筛选策略**（Difficulty-Guided Problem Curation），这是其核心方法论创新之一。具体流程如下：

1. **采集原始数据**：从三大平台采集近期竞赛题目
2. **通过率统计**：基于大量参赛者的实际通过率确定难度
3. **过滤极端值**：排除通过率 > 85%（天花板效应）或 < 5%（地板效应）的题目
4. **平衡分布**：确保 Easy / Medium / Hard 的比例大致为 20% / 50% / 30%
5. **语言支持检查**：确保题目至少支持 Python 和 C++ 两种语言
6. **元数据标注**：标注题目的算法标签、数据结构标签、竞赛平台和发布日期

**筛选示例**：假设从某个月的 CodeForces Div.2 中采集了 20 道题：

| 筛选阶段 | 题目数量 | 剩余比例 |
|---------|---------|---------|
| 原始采集 | 20 | 100% |
| 排除通过率 > 85% 的简单题 | 18 | 90% |
| 排除通过率 < 5% 的极难题 | 16 | 80% |
| 排除不支持 Python 的题 | 15 | 75% |
| 最终保留 | **15** | **75%** |

## 四个评估场景详解

LiveCodeBench 最大的区别是它不只是评估"代码生成"这单一维度。以下详细解释四个评估场景：

### 1. 代码生成（Code Generation）

这是最核心的评估场景，也是传统基准的唯一评估维度。

**任务描述：**
- 输入：问题描述（自然语言）+ 函数签名 + 样例输入/输出
- 输出：完整的函数实现
- 评价：使用隐藏测试用例验证正确性

**具体流程：**

```
问题描述: "Given an array of integers nums and an integer target,
return indices of the two numbers such that they add up to target."
    ↓
模型生成解答:
def twoSum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        diff = target - num
        if diff in seen:
            return [seen[diff], i]
        seen[num] = i
    ↓
用10-20个隐藏测试用例验证:
✅ Input: [2,7,11,15], target=9 → Output: [0,1]
✅ Input: [3,2,4], target=6 → Output: [1,2]
✅ Input: [3,3], target=6 → Output: [0,1]
❌ Edge case: [] → 抛出异常处理
    ↓
计算 pass@1 (见下文指标说明)
```

### 2. 自我修复（Self-Repair）

这个场景模拟了开发者"写完代码 → 发现错误 → 根据反馈修复"的真实工作流。

**任务描述：**
- 第一步：模型先生成一段代码（与代码生成任务相同）
- 第二步：系统提供测试反馈（哪些测试通过了，哪些没有）
- 第三步：模型根据反馈修复代码
- 评价：修复后的代码是否通过了所有测试

**具体流程：**

```
Round 1: 模型生成代码
    ↓
测试执行: 3/5 测试通过, 2/5 测试失败
失败1: Input [1,2,3], target=4 → Expected [0,2], Got [1,1]
失败2: Input [0,4,3,0], target=0 → Expected [0,3], Got None
    ↓
Round 2: 将测试失败信息反馈给模型
    ↓
模型修复代码（意识到需要处理重复元素和等于target/2的情况）
    ↓
重新测试: 5/5 全部通过 ✅
```

**统计发现**：自我修复的成功率通常高于代码生成的 pass@1，因为：
- 模型获得了一部分反馈信息（知道哪些 case 失败了）
- 但修复本身也有难度（需要定位 bug 并修改）
- 整体上，Self-Repair 分数比 Code Generation 高 5-15%

### 3. 测试输出预测（Test Output Prediction）

这个场景评估模型对**测试理解**的能力，即给定问题描述，预测隐藏测试的期望输出。

**任务描述：**
- 输入：问题描述 + 隐藏测试输入
- 输出：预测的期望运行结果 / 返回值
- 评价：预测是否准确（exact match）

**数值示例：**

```
问题：找到数组中的最大子数组和（Kadane 算法）
隐藏测试输入: [-2, 1, -3, 4, -1, 2, 1, -5, 4]
正确输出: 6  (子数组 [4, -1, 2, 1] 的和)

模型预测: 6  ✅
```

这个场景之所以重要，是因为它不要求模型生成可运行的代码，而是测试模型是否真正理解了**问题逻辑**和**期望行为**。

有趣的事实：在所有场景中，Test Output Prediction 的得分普遍最低，即使是最先进的模型：
- o4-mini (High) : 仅 63.5%
- GPT-4o (2024-08) : 仅 3.3%

这意味着**理解代码的预期行为** 比写代码本身更难。

### 4. 代码执行（Code Execution）

评估模型理解和追踪代码执行过程的能力：

**任务描述：**
- 输入：一段代码 + 特定输入
- 输出：代码的执行结果 / 中间状态追踪
- 评价：执行结果是否正确

这个场景测试的是模型的"模拟执行器"能力，即不实际运行代码，就能在脑海中模拟代码的执行过程。

## 指标详解：Pass@k 的数学推导

LiveCodeBench 使用 **pass@k** 作为主要指标。理解这个指标的数学含义对于正确解读排行榜至关重要。

### 直观理解

- **pass@1**：如果你只让模型生成一次代码，能通过全部测试的概率
- **pass@5**：如果你让模型生成 5 次，从中选一个最好的，能通过全部测试的概率

### 数学公式

给定一个问题，模型生成了 $n$ 个候选解答，其中有 $c$ 个通过全部测试：

$$ \text{pass@k} = 1 - \frac{\binom{n-c}{k}}{\binom{n}{k}} $$

### 具体计算示例

假设我们让一个模型为"两数之和"问题生成 10 个解答：

```python
# 生成的10个解答中，通过全部测试的数量
c = 3  # 3个正确，7个错误
n = 10 # 总共生成10个

# pass@1 计算：
pass_1 = 1 - C(10-3, 1) / C(10, 1)
       = 1 - 7/10
       = 0.30  (30%)

# pass@5 计算：
pass_5 = 1 - C(7, 5) / C(10, 5)
       = 1 - 21/252
       ≈ 0.9167  (91.67%)
```

**为什么用这个公式而非简单比例？**

简单比例 $c/n$ 是**概率的有偏估计**，因为它在 $c=0$ 时输出 0，无法区分模型是完全不懂还是运气不好。

pass@k 公式是**无偏估计**（unbiased estimator），它准确反映了"从 n 个中随机选 k 个，至少包含一个正确的概率"。

## 数据污染：核心创新

LiveCodeBench 最重大的贡献是系统性地解决了代码评估中的数据污染问题。以下通过一个具体案例说明：

### 污染检测方法

```python
# 假设模型 A 的训练截止日期是 2024-01-31
# 将 LiveCodeBench 的题目按月分组

model_cutoff = "2024-01-31"

score_by_month = {
    "2023-09": 0.85,  # 发布在 cutoff 之前 → 可能有污染
    "2023-10": 0.82,
    "2023-11": 0.80,
    "2023-12": 0.78,
    "2024-01": 0.75,
    "2024-02": 0.55,  # 发布在 cutoff 之后 → 新鲜题目
    "2024-03": 0.52,
    "2024-04": 0.48,
}

# 观察：cutoff 前后有 ~25% 的性能断崖
# → 强烈提示: 模型在训练中记住了大量历史题目
```

### 污染对排行榜的影响

根据 LiveCodeBench 论文和研究社区的观察：

| 模型类型 | 在旧题目上的得分 | 在新题目上的得分 | 下降幅度 | 污染风险 |
|---------|----------------|----------------|---------|---------|
| 闭源模型（严格 cutoff） | ~45% | ~43% | ~2% | 低 |
| 开源模型（明确 checkpoint） | ~40% | ~38% | ~2% | 低 |
| 未知训练数据的模型 | ~55% | ~35% | ~20% | **高** |
| 在 GitHub 代码上训练的模型 | ~60% | ~30% | ~30% | **极高** |

**关键洞察**：2025 年 Goodeye Labs 的年度分析报告指出，"一些模型在静态基准上的高分被暴露为记忆而非推理"，这是当年评估领域最具影响力的发现之一。

## 与其他代码基准的全面对比

LiveCodeBench 补充而非替代了其他基准。以下是系统性的对比：

| 维度 | HumanEval | MBPP | EvalPlus | SWE-bench | LiveCodeBench |
|------|----------|------|---------|----------|---------------|
| **题目数量** | 164 | 974 | 164+974 | 2,294 | 400+（持续增长） |
| **题目来源** | 人工编写 | 人工编写 | 扩展 HumanEval | GitHub Issues | 竞赛平台采集 |
| **难度** | 简单-中等 | 简单 | 中等 | 困难（工程级） | 中等-困难 |
| **评估维度** | 仅生成 | 仅生成 | 生成+测试 | 全流程修复 | **生成+修复+预测+执行** |
| **数据污染风险** | 极高 | 极高 | 极高 | 中等 | **极低** |
| **持续更新** | ❌ | ❌ | ❌ | ❌ | ✅ |
| **2024年区分度** | 低（天花板） | 低 | 中 | 高 | **非常高** |
| **评估成本** | 低 | 中 | 中 | 高 | 中-高 |
| **场景相关性** | 算法面试 | 基础编程 | 算法面试 | **实际开发** | 竞赛编程 |
| **多语言支持** | Python | Python | Python | Python | **Python, C++, Java** |

### 与其他"无污染"基准的比较

LiveCodeBench 和 LiveBench 有时会被混淆。它们的关系是：

- **LiveBench**（https://livebench.ai/）：由 LiveCodeBench 团队扩展出的更通用基准，包含 **数学、推理、语言理解、指令遵循、数据分析** 等多个子任务，其中**编程部分使用 LiveCodeBench** 的数据
- **LiveCodeBench**：专门聚焦于代码能力的基准

两者共享核心创新（持续更新防污染），但 LiveCodeBench 专注于编程领域，而 LiveBench 覆盖更多领域。

## 最新排行榜数据

### LiveCodeBench 原版排行榜（2026年5月）

以下数据整合了多个公开排行榜：

| 排名 | 模型 | 总体 pass@1 | Code Gen | Self-Repair | Test Pred. | Code Exec |
|-----|------|------------|----------|-------------|-----------|----------|
| 1 | o4-mini (High) | **80.2%** | 99.1% | 89.4% | 63.5% | 68.8% |
| 2 | o3 (High) | **75.8%** | 99.1% | 84.4% | 57.1% | 62.6% |
| 3 | o4-mini (Medium) | **74.2%** | 98.2% | 86.5% | 52.7% | 59.4% |
| 4 | DeepSeek-V4-Pro-Max | **73.5%** | — | — | — | — |
| 5 | DeepSeek-V4-Flash-Max | **71.6%** | — | — | — | — |
| 9 | o3-mini (High) | **67.4%** | 99.1% | 84.4% | 38.4% | 47.7% |
| 12 | o4-mini (Low) | **65.9%** | 98.2% | 80.1% | 38.4% | 46.9% |
| 15 | o3-mini (Medium) | **63.0%** | 99.1% | 80.1% | 31.5% | 41.3% |
| 19 | Claude-Opus-4 (Thinking) | **56.6%** | 98.2% | 70.9% | 24.1% | 33.2% |
| 20 | Claude-Sonnet-4 (Thinking) | **55.9%** | 97.3% | 66.0% | 26.6% | 33.7% |
| 24 | GPT-4o (2024-08-06) | **29.5%** | 82.5% | 26.0% | 3.3% | 6.2% |
| 26 | GPT-4o-mini (2024-07-18) | **27.5%** | 81.9% | 18.9% | 3.9% | 5.3% |

**关键分析：**

1. **Code Generation** 方面，顶级推理模型几乎完美（~99%），但这不代表它们在实际工程中也能达到同样水准
2. **Self-Repair** 的精髓在于中低端模型的区分：GPT-4o 只有 26%，而 o4-mini High 达到 89.4%
3. **Test Output Prediction** 是最难的场景，即便是 o4-mini High 也仅 63.5%，GPT-4o 只有 3.3%——这对模型理解隐藏测试逻辑的能力是巨大的挑战
4. **reasonsing effort 的影响**：o4-mini 在 High / Medium / Low 之间的差距显著，说明推理深度对代码能力有直接影响

### DeepSeek-V4 体系表现

DeepSeek-V4 系列在 2026 年初表现抢眼：

| 模型 | 参数量 | LiveCodeBench 得分 | 输入/输出价格 ($/M tok) |
|------|-------|------------------|----------------------|
| DeepSeek-V4-Pro-Max | 1.6T (MoE) | **0.935** | $1.74 / $3.48 |
| DeepSeek-V4-Flash-Max | 284B (MoE) | **0.916** | $0.14 / $0.28 |
| DeepSeek-V3.2 (Thinking) | 685B | **0.833** | — |
| DeepSeek-V3.2-Exp | 685B | **0.741** | — |
| DeepSeek-R1-0528 | 671B | **0.733** | $0.55 / $2.19 |
| Qwen3 32B | 33B | **0.657** | $0.10 / $0.30 |

值得注意的是 DeepSeek-V4-Flash-Max 以 284B 参数、$0.14/M tok 的极低成本实现了接近 Pro 的性能，性价比极高。

### LiveCodeBench Pro（2025年6月）

LiveCodeBench Pro 是 2025 年 6 月发布的增强版本，由奥运奖牌得主团队（来自 IOI、ICPC）标注和分析：

**核心改进：**
- 题目来自 **Codeforces、ICPC、IOI** 的更高难度题目
- 每个题目由人类专家标注算法分类标签
- 对模型失败的答案进行**逐行分析**

**最新分数（2026年5月）：**

| 排名 | 模型 | 总体得分 |
|-----|------|---------|
| 1 | **GPT-5.4** | **87.5%** |
| 2 | Gemini 3.1 Pro | 82.9% |
| 3 | Muse Spark | 80.0% |

**惊人的发现（来自 Pro 论文）：**

> "在不使用外部工具的情况下，即使在2025年，最佳模型在中等难度题目上仅达到 53% pass@1，而在困难题目上为 **0%**——这些领域仍然是人类奥运奖牌得主出色表现的天下。"

这意味着最难的竞争编程问题仍然超出了当前所有 LLM 的能力范围。人类高级专家（grandmaster 级别）在 Codeforces 上的正确率可以达到 70-80%，而最先进的 LLM 在同等难度下很难超过 20%。

## 实际使用指南

### 如何在自己的模型上运行 LiveCodeBench

```bash
# Step 1: 克隆仓库
git clone https://github.com/livecodebench/livecodebench.git
cd livecodebench

# Step 2: 安装依赖
pip install -r requirements.txt

# Step 3: 拉取最新题库数据
python -m livecodebench.fetch_data

# 这会下载最新的 LeetCode/AtCoder/CodeForces 题目
# 数据存储在 ~/.livecodebench/data/ 目录下

# Step 4: 运行模型推理
# 需要实现一个模型接口脚本，生成每个问题的候选解答
# 使用以下命令生成解答：
python -m livecodebench.generate \
    --model your_model_script \
    --output_dir ./outputs

# Step 5: 评估得分
python -m livecodebench.evaluate \
    --model_outputs ./outputs \
    --result_dir ./results

# 结果会按场景和时间分段输出详细报告
```

### 提交到公开排行榜

1. 在 HuggingFace Space（https://huggingface.co/spaces/livecodebench/leaderboard）提交
2. 需要提供：
   - 模型详细信息（参数量、架构类型、训练数据截止日期）
   - 生成的评估文件（JSON 格式，包含每个问题的 pass@1 分数）
   - 生成参数（temperature、top_p、采样次数等）
3. 维护者审核后（通常 1-3 个工作日）更新排行榜

## 局限性与未来方向

### 已知局限

1. **场景偏差（Scenario Bias）**
   - LiveCodeBench 侧重于竞争编程题，而非实际工程场景
   - 模型可能在算法竞赛题上表现优异，但在框架开发、API 调用、代码重构上表现平平
   - **建议**：与 SWE-bench（工程级）、EvalPlus（代码质量）配合使用

2. **语言覆盖**
   - 主要评估语言为 Python 和 C++
   - 对 Java、JavaScript、Rust 等语言的支持有限
   - 这使得评估结果对全栈开发者或特定语言场景的代表性不足

3. **难度上限**
   - 原版 LiveCodeBench 的题目最高到 Codeforces 2400 Rating
   - 超过 2800 Rating 的极难题目前几乎没有覆盖
   - LiveCodeBench Pro 部分解决了这个问题，但题目量有限

4. **评估成本**
   - 每个模型：约 400 题 × 20 个样本 = 8,000 次推理
   - 加上 Self-Repair（需要两轮推理）：16,000 次
   - 总计约 24,000 次推理，对于研究者来说成本较高
   - 建议：首次评估可使用 5 个样本（n=5）快速估算

### 建议配合使用的基准

为了全面评估 LLM 的代码能力，建议配合以下基准：

| 基准 | 评估重点 | 为什么配合 LiveCodeBench |
|-----|---------|----------------------|
| **SWE-bench** | 工程级 Bug 修复 | 补充实际工程场景缺失 |
| **EvalPlus** | 代码功能性 + 测试覆盖率 | 补充代码质量评估维度 |
| **CruxEval** | 代码理解 | 补充对代码语义理解的能力 |
| **BigCode Leaderboard** | 多语言代码生成 | 补充语言覆盖不足 |
| **Chatbot Arena** | 人类偏好 | 补充用户体验维度 |

## 参考文献与引用

### 核心论文

```bibtex
@inproceedings{
    jain2025livecodebench,
    title={LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code},
    author={Naman Jain and King Han and Alex Gu and Wen-Ding Li and Fanjia Yan and Tianjun Zhang and Sida Wang and Armando Solar-Lezama and Ion Stoica},
    booktitle={The Thirteenth International Conference on Learning Representations},
    year={2025},
    url={https://openreview.net/forum?id=chfJJYC3iL}
}
```

### LiveCodeBench Pro 论文

```bibtex
@misc{zheng2025livecodebenchpro,
    title={LiveCodeBench Pro: How Do Olympiad Medalists Judge LLMs in Competitive Programming?},
    author={Zihan Zheng, Zerui Cheng, Zeyu Shen et al.},
    year={2025},
    eprint={2506.11928},
    archivePrefix={arXiv},
    primaryClass={cs.SE}
}
```

### 相关资源

| 资源 | 链接 |
|------|------|
| 官方网站 | https://livecodebench.github.io/ |
| 公开排行榜 | https://livecodebench.github.io/leaderboard.html |
| GitHub 仓库 | https://github.com/livecodebench/livecodebench |
| 论文（arXiv） | https://arxiv.org/abs/2403.07974 |
| Pro 论文（arXiv） | https://arxiv.org/abs/2506.11928 |
| HuggingFace Space | https://huggingface.co/spaces/livecodebench/leaderboard |
| LLM-Stats 排行 | https://llm-stats.com/benchmarks/livecodebench |
| Artificial Analysis | https://artificialanalysis.ai/evaluations/livecodebench |
| 对比参考 LiveBench | https://livebench.ai/ |

