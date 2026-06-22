---
title: "Chain-of-Thought 思维链推理"
path: "ai/tech/chain-of-thought"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:35.649Z"
---
# Chain-of-Thought 思维链推理

> 思维链（Chain-of-Thought, CoT）是一种引导大语言模型（LLM）通过中间推理步骤解决复杂问题的提示技术，自2022年提出以来已成为提升LLM推理能力的核心方法之一。

## 概述

Chain-of-Thought（CoT）由 Google 的 Jason Wei 等人于2022年在一篇题为 *"Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"* 的论文中正式提出。其核心思想是：在提示中提供一系列中间推理步骤的示例（而非直接给出答案），引导模型生成类似的逐步推理过程，从而显著提升模型在算术、常识推理、符号推理等复杂任务上的表现。

CoT 的提出背景在于：尽管大语言模型在各类 NLP 任务上表现出色，但在需要多步推理的复杂问题上（如数学应用题、逻辑谜题）表现往往不尽如人意。传统的直接输入输出映射（input → output）范式无法显式建模推理过程，而 CoT 通过引入中间推理链（input → reasoning chain → output）填补了这一空白。

### 发展历程

| 时间 | 里程碑 | 关键贡献 |
|------|--------|----------|
| 2022.01 | CoT Prompting (Wei et al.) | 首次提出思维链提示，Few-shot CoT |
| 2022.05 | Zero-shot CoT (Kojima et al.) | 无需示例，只需添加"Let's think step by step" |
| 2022.07 | Self-Consistency (Wang et al.) | 多次采样取多数答案，提升鲁棒性 |
| 2023.03 | Tree-of-Thought (Yao et al.) | 将线性链扩展为树状搜索结构 |
| 2023.05 | Graph-of-Thought (Besta et al.) | 进一步扩展为图结构，支持多路径聚合 |
| 2024 | PoT / Tool-integrated CoT | Program-of-Thought，结合代码执行验证 |

## 核心概念与原理

### CoT 的基本形式

Chain-of-Thought 的核心思想可以用以下范式表述：

$$
\text{Input} \to \text{Intermediate Reasoning Steps} \to \text{Final Answer}
$$

**传统 Prompt（无推理链）：**

```
Q: Roger 有5个网球，他又买了2罐网球，每罐有3个。现在他有多少个网球？
A: 11
```

**CoT Prompt（含推理链）：**

```
Q: Roger 有5个网球，他又买了2罐网球，每罐有3个。现在他有多少个网球？
A: Roger 一开始有5个网球。2罐网球，每罐3个，所以一共买了 2 × 3 = 6 个。5 + 6 = 11。所以答案是 11。

Q: 食堂有23个苹果，用了20个做午餐，又买了6个。现在有多少个苹果？
A: 食堂原来有23个苹果。用了20个，所以剩下 23 - 20 = 3 个。又买了6个，所以现在有 3 + 6 = 9 个。所以答案是 9。
```

### CoT 为何有效？

CoT 的有效性可以从以下几个角度理解：

**1. 显式推理分解**：将复杂问题分解为一系列更简单的子步骤，降低每一步的推理难度，使模型"逐个击破"。

**2. 工作记忆扩展**：推理链作为外部工作记忆，帮助模型在后续步骤中回顾中间结果，避免信息遗忘。这类似于人类在解复杂问题时在纸上写下中间结果。

**3. 错误定位与修正**：当最终答案错误时，推理链提供了可追溯的中间步骤，便于定位错误发生的环节。研究表明，CoT 的错误往往发生在推理链的中后期步骤。

**4. 组合泛化**：CoT 使模型能将其在训练中习得的基本推理能力组合起来解决新型问题，体现了一种组合泛化（compositional generalization）能力。

## 主要变体与技术

### 1. Few-shot CoT（标准 CoT 提示）

**原理**：在提示中包含若干包含完整推理链的示例（demonstrations），然后让模型对新的问题进行类似的逐步推理。

**关键发现**：
- 推理链的格式比内容更重要——即使推理示例是"错误"的，只要格式正确，模型仍能产生正确的推理（Wei et al., 2022）
- 示例数量通常为 3-8 个为佳，过多并不一定更好
- 推理链示例需要与目标问题在推理类型上匹配（算术、符号、常识等）

**示例构建原则**：

```python
# Few-shot CoT 示例格式
prompt = """Q: {问题1}
A: {推理链1} 所以答案是 {答案1}。

Q: {问题2}
A: {推理链2} 所以答案是 {答案2}。

Q: {新问题}
A:"""
```

### 2. Zero-shot CoT

由东京大学的 Kojima 等人于2022年提出，是 CoT 技术的重要突破——无需任何示例。

**原理**：在问题后添加一个简单的触发句 "Let's think step by step"（让我们一步步思考），即可诱导模型生成推理链。

```python
# Zero-shot CoT
prompt = "一个香蕉3个，小明买了5串香蕉，每串有4个香蕉。他一共有多少个香蕉？\n让我们一步步思考。"
```

**Zero-shot CoT 的优势**：
- 零成本：无需手动构建示例
- 通用性强：适用于各类推理任务
- 易于部署：只需在后处理中提取答案

**触发短语的变体**：

| 触发短语 | 效果评估 |
|----------|----------|
| "Let's think step by step" | 最通用，效果稳定 |
| "Let's work this out" | 类似效果 |
| "首先，" | 中文场景有效 |
| "一步一步分析，" | 中文场景有效 |
| "We can solve this by" | 对数学问题略优 |

**关键发现**：Kojima 等人的实验表明，Zero-shot CoT 在 GSM8K（小学数学）上准确率从 10.4% 提升至 40.7%，改善约 4 倍。

### 3. Self-Consistency（自一致性）

由 Wang 等人于2022年提出，解决了单次 CoT 推理路径不稳定的问题。

**核心思想**：同一问题在不同采样下的推理路径可能不同，通过多次采样并取多数答案，可以获得更可靠的最终结果。

```
输入: "小明有 12 个苹果，给了小红 1/3，又给了小刚一半剩下的，还剩下几个？"

采样1: 12 → 给小红 12×1/3=4 → 剩下 8 → 给小刚 8×1/2=4 → 剩下 4
采样2: 12 → 给小红 4 → 剩下 8 → 给小刚 4 → 剩下 4
采样3: 12 → 给小红 4 → 剩下 8 → 给小刚 4 → 剩下 4
采样4: 12 → 给小红 4 → 剩下 6(错误) → 给小刚 3 → 剩下 3

投票结果: 答案 4 出现 3 次，答案 3 出现 1 次 → 最终答案: 4
```

**Self-Consistency 的完整性表述**：

$$
\text{Final Answer} = \arg\max_{a} \sum_{i=1}^{k} \mathbb{1}[\text{decode}_i = a]
$$

其中 $k$ 是采样次数，$\text{decode}_i$ 是第 $i$ 次解码的输出结果。

**关键参数**：
- **采样次数**：$k = 5$ 到 $k = 40$，通常 $k = 10-20$ 效果较好
- **温度参数**：$\text{temperature} = 0.5-0.7$ 最佳，过低会导致采样路径趋同
- **Top-p 采样**：$\text{top\_p} = 0.9$ 常用设置

**效果**：在 GSM8K 上，Self-Consistency 将 CoT 准确率从 58% 提升至 74%（Wang et al., 2022）。

### 4. Tree-of-Thought（ToT，思维树）

由普林斯顿大学的 Yao 等人于2023年提出，将线性推理链扩展为树状搜索结构。

**核心思想**：在每个推理步骤，模型生成多个可能的"思考节点"，然后通过评估函数选择最有希望的节点继续探索，类似蒙特卡洛树搜索（MCTS）。

```
                    [问题: 24点游戏: 6, 10, 8, 4]
                          /        |        \
                    [6+10=16]  [10-6=4]  [10×6=60]
                    /    \       /    \      /    \
              [16+8=24] [16-8] [4-8] [4×8] ...    ...
                 |                        |
              [24×4]                  [32-4?]
```

**ToT 的关键组件**：

1. **思维分解（Thought Decomposition）**：定义如何从当前状态生成下一个候选思维
2. **思维评估（State Evaluation）**：使用模型自身或外部评估函数给每个状态打分
3. **搜索算法（Search Algorithm）**：DFS、BFS、MCTS 等搜索策略

**ToT 的具体实现**：

```python
def tree_of_thought(problem, max_depth=3, branching=5, eval_threshold=0.7):
    """Tree-of-Thought 的简化实现"""
    from queue import PriorityQueue

    # 初始化搜索树
    start_node = {"state": problem, "path": [], "depth": 0}
    frontier = PriorityQueue()
    frontier.put((-1.0, start_node))  # 负分实现最大堆
    best_solutions = []

    while not frontier.empty():
        _, node = frontier.get()
        depth = node["depth"]

        if depth >= max_depth:
            # 评估最终解
            score = evaluate_solution(node["state"], problem)
            best_solutions.append((score, node))
            continue

        # 生成候选思维
        candidates = generate_thoughts(node["state"], n=branching)

        for candidate in candidates:
            # 评估候选
            score = evaluate_thought(candidate, problem)
            if score >= eval_threshold:
                new_state = node["state"] + "\n" + candidate
                child = {
                    "state": new_state,
                    "path": node["path"] + [candidate],
                    "depth": depth + 1
                }
                frontier.put((score, child))

    # 返回最佳解
    best_solutions.sort(key=lambda x: x[0], reverse=True)
    return best_solutions[0][1] if best_solutions else None
```

**效果**：ToT 在 24 点游戏上的成功率从 CoT 的 7.3% 大幅提升至 74%（GPT-4 + ToT）。

### 5. Graph-of-Thought（GoT，思维图）

由 Besta 等人于2023年提出，进一步将推理结构从树扩展为有向无环图（DAG）。

**核心创新**：
- **多路径聚合**：允许多个中间结果汇合到同一个后续节点
- **循环推理**：支持从结果反向修正中间步骤
- **图拓扑优化**：可动态调整图的拓扑结构，根据问题复杂度自适应

**GoT 与传统方法的对比**：

| 特性 | Standard CoT | ToT | GoT |
|------|-------------|-----|-----|
| 数据结构 | 线性链 | 树 | 有向无环图 |
| 推理方向 | 单向 | 单向 | 双向/多向 |
| 路径聚合 | 不支持 | 不支持 | 支持 |
| 复杂度 | $O(n)$ | $O(b^d)$ | $O(b^d)$（更高） |
| 适用场景 | 简单推理 | 中等复杂 | 高度复杂推理 |

### 6. Automatic Chain-of-Thought（Auto-CoT）

由 Zhang 等人提出，自动化构建 CoT 示例的过程，减少人工成本。

**流程**：
1. **问题聚类**：将问题集通过语义嵌入聚类，形成若干类别
2. **代表性采样**：从每个簇中选择一个代表性样本
3. **CoT 生成**：使用 Zero-shot CoT 为该样本生成推理链
4. **筛选验证**：检查生成的推理链质量，过滤不可靠样本

**优势**：无需人工标注，可随领域扩展自动适配。

### 7. Program-of-Thought（PoT，思维程序）

由 Chen 等人提出，用代码执行代替自然语言推理。

**核心思路**：让模型生成 Python 代码而非自然语言推理链，然后通过执行代码获得正确答案。这种方法尤其适用于数值计算密集的任务。

```
Q: 一个数列前3项为2, 6, 18，求第10项。

# PoT 输出
def solve():
    # 观察到这是等比数列，公比为 3
    a1 = 2
    r = 3
    n = 10
    result = a1 * (r ** (n - 1))
    return result

answer = solve()
# 执行结果: 39366
```

**PoT 的优势**：
- 计算准确性：避免了大模型的算术错误
- 可验证性：代码执行结果可复现
- 复杂计算：可处理 CoT 难以准确计算的大数、矩阵运算等

### 8. Multimodal CoT（多模态思维链）

由 Zhang 等人于2023年提出，将 CoT 扩展到多模态场景（图文推理）。

**关键贡献**：
- 视觉特征与文本推理链的融合
- 分阶段训练：先从图文输入生成推理链，再从推理链生成答案
- 在 ScienceQA 数据集上达到 90%+ 准确率

## 技术细节与实现

### 解码策略设置

CoT 效果对采样参数较为敏感，以下是推荐设置：

```python
import openai  # 或对应的 LLM API

def chain_of_thought_inference(prompt, model="gpt-4", temperature=0.7, top_p=0.9):
    """
    CoT 推理函数
    """
    response = openai.ChatCompletion.create(
        model=model,
        messages=[
            {"role": "user", "content": prompt}
        ],
        temperature=temperature,  # 0.7 适合 CoT 的多样性
        top_p=top_p,
        max_tokens=1024,
        stop=["\n\n"]  # 防止推理链过度延伸
    )
    return response.choices[0].message.content

def self_consistency_inference(prompt, model="gpt-4", n_samples=10, temperature=0.7):
    """
    Self-Consistency 推理
    """
    responses = []
    for i in range(n_samples):
        response = chain_of_thought_inference(prompt, model, temperature)
        responses.append(response)

    # 提取并投票选择最佳答案
    answers = extract_answers(responses)
    final_answer = majority_vote(answers)
    return final_answer, responses
```

### 中文场景的 Zero-shot CoT

在中文场景下，触发短语的本地化选择会影响效果：

```python
# 中文 Zero-shot CoT 示例
prompt_variants = [
    "请一步一步推理，然后给出最终答案。",
    "让我们一步步思考。",
    "首先，我们来分析这个问题。",
    "逐步分析：",
    "我们来拆解这个问题。",
]

def zero_shot_cot_zh(question, trigger="让我们一步步思考。"):
    prompt = f"{question}\n{trigger}"
    return llm_generate(prompt)
```

### 答案提取策略

CoT 生成的结果通常是"推理链 + 最终答案"的组合，因此需要可靠地从输出中提取答案：

```python
import re

def extract_answer(text, answer_prefix="所以答案是"):
    """
    从 CoT 输出中提取最终答案
    """
    # 方法1: 查找答案前缀
    if answer_prefix in text:
        after_prefix = text.split(answer_prefix)[-1]
        answer = after_prefix.strip().rstrip("。.!！")
        return answer

    # 方法2: 正则匹配最后出现的数字
    numbers = re.findall(r"[=]\s*(\d+\.?\d*)", text)
    if numbers:
        return numbers[-1]

    # 方法3: 取最后一行
    lines = [l.strip() for l in text.split("\n") if l.strip()]
    return lines[-1] if lines else text
```

### 幻觉抑制与验证

CoT 推理可能产生"看似合理但实际错误的推理链"（hallucinated reasoning）。缓解策略包括：

1. **验证提示（Verification Prompt）**：生成推理链后，单独验证每个步骤的逻辑一致性
2. **事实核查（Fact Checking）**：对于涉及事实的推理，使用外部知识库验证中间结论
3. **反向推理（Reverse Checking）**：从答案反向推导，检查是否能回到原始条件
4. **一致性检查（Consistency Check）**：用不同方式推导同一问题，检查结果是否一致

```python
def verified_cot(question):
    """带验证的 CoT 推理"""
    # 阶段1: 生成推理链
    chain = generate_cot(question)

    # 阶段2: 验证推理链
    verification_prompt = f"""请检查以下推理的每一步是否逻辑正确：

问题: {question}
推理: {chain}

如果有错误，请指出具体哪一步错误以及为什么。"""
    verification = llm_generate(verification_prompt)

    if "错误" in verification or "无误" not in verification:
        # 推理有误，重新生成
        return corrected_cot(question, verification)

    # 阶段3: 答案提取
    return extract_answer(chain)
```

## 实践案例与应用

### 案例1：数学应用题推理

```
问题：一个班级有 45 名学生。其中 2/5 是女生，剩下的都是男生。
如果男生中有 1/3 戴眼镜，那么戴眼镜的男生有多少人？

CoT 推理：
第一步：女生人数 = 45 × 2/5 = 18 人。
第二步：男生人数 = 45 - 18 = 27 人。
第三步：戴眼镜的男生人数 = 27 × 1/3 = 9 人。
所以答案是 9。
```

### 案例2：逻辑推理

```
问题：如果所有的 A 都是 B，所有的 B 都是 C，那么以下哪个结论必然成立？
1. 所有的 A 都是 C  2. 所有的 C 都是 A  3. 有些 A 不是 C

CoT 推理：
第一步：所有的 A 都是 B，意味着 A ⊆ B。
第二步：所有的 B 都是 C，意味着 B ⊆ C。
第三步：由传递性，A ⊆ B ⊆ C，所以 A ⊆ C。
第四步：A ⊆ C 意味着所有的 A 都是 C，即结论1成立。
第五步：结论2和3不一定成立，因为没有足够信息。
所以答案是 1。
```

### 案例3：常识推理

```
问题：一个人走进了一个房间，里面有一支蜡烛、一盏煤油灯和一个壁炉。
但他只有一根火柴。他应该先点燃什么？

错误回答：蜡烛（因为通常先点蜡烛）。

CoT 推理：
第一步：这个人有一根火柴，需要点亮某种东西来照明。
第二步：无论他想点燃蜡烛、煤油灯还是壁炉，他都需要先点火柴。
第三步：只有先点燃火柴，才能用火柴点燃其他东西。
所以答案是：先点燃火柴。
```

### 案例4：代码生成中的 CoT

```python
def sort_cities_by_latitude(cities):
    """
    问题：有一个城市列表，需要按纬度排序返回城市名。
    使用思维链辅助复杂代码生成。
    """
    # 思路：
    # 1. 假设输入是 [("北京", 39.9), ("上海", 31.2), ("广州", 23.1)]
    # 2. 需要根据纬度（第二元素）排序
    # 3. 返回城市名（第一元素）的有序列表

    # 使用关键函数 sort + key
    sorted_cities = sorted(
        cities,
        key=lambda x: x[1]  # 按纬度排序
    )
    return [city[0] for city in sorted_cities]
```

## 与其他技术的对比

### CoT vs. 传统 Prompting

| 维度 | 传统 Prompting | Chain-of-Thought |
|------|---------------|------------------|
| 推理方式 | 直接映射 (input → output) | 逐步推理 (input → steps → output) |
| 可解释性 | 黑盒 | 推理链可追溯 |
| 多步推理 | 弱 | 强 |
| 算术任务 | 中低 (~10-30%) | 高 (~60-90%) |
| 符号推理 | 弱 | 强 |
| 推理成本 | 低 | 较高（更多 token） |
| 延迟 | 低 | 较高（更多生成步骤） |

### CoT vs. 微调（Fine-tuning）

| 维度 | 微调 | CoT Prompting |
|------|------|---------------|
| 成本 | 高（训练数据 + 计算资源） | 低（仅推理时) |
| 灵活性 | 单一任务专用 | 通用推理增强 |
| 模型覆盖 | 所有模型 | 仅大型模型（>10B） |
| 迁移性 | 差 | 好 |

### CoT vs. 检索增强生成（RAG）

RAG 与 CoT 解决的是不同层次的问题，可以互补使用：
- **RAG**：引入外部知识弥补模型知识局限
- **CoT**：增强推理能力和中间步骤透明度
- **RAG + CoT**：将检索到的信息作为推理链的一部分

## 局限性与挑战

### 1. 模型规模门槛

CoT 的效果与模型规模正相关。Wei 等人的实验表明，CoT 的显著收益仅在模型参数量达到约 100B 以上时才出现。小模型（如 T5-11B）上 CoT 的效果不明显甚至可能下降。

### 2. 推理链长度与质量

- 长推理链可能导致"中途遗忘"现象，后续步骤依赖于前面步骤的记忆，当链过长时错误累积
- 推理链的质量受限于模型的逻辑一致性，可能出现"看似合理但实际错误"的虚假推理

### 3. 计算开销

CoT 生成推理链产生的 token 数通常数倍于直接回答，导致更高的推理延迟和计算成本。对于在线部署场景，这可能带来实际的性能问题。

### 4. 评估困难

缺乏衡量推理链质量的自动化标准。目前主要依靠：
- 最终答案正确性（容易受随机性影响）
- 人工评估推理步骤的合理性（成本高）
- 逐步验证（依赖外部验证器）

### 5. 任务依赖

并非所有任务都受益于 CoT：
- **有益场景**：数学推理、符号推理、逻辑谜题、策略规划
- **中性场景**：知识问答、文本摘要、翻译
- **可能有害**：简单分类、情感分析（增加噪声）

## 最新进展与未来方向

### 1. CoT-SC 推理融合

将 CoT 与 Self-Consistency 深度结合，通过多个采样路径的聚合进一步提升鲁棒性。最新的研究引入加权投票机制，根据每个推理路径的置信度赋予不同权重。

### 2. 主动推理（Active Reasoning）

模型在推理过程中主动识别信息缺口，决定何时需要外部知识、何时推理路径需要回溯。这体现了"知道何时不知道"的元认知能力。

### 3. 分层推理（Hierarchical CoT）

将复杂问题分解为层次结构，每一层处理不同粒度的推理子任务，最后整合结果。类似于人类解决问题的结构化方法。

### 4. 多语言 CoT

CoT 在非英语语言上的表现正在被广泛研究。初步结果表明，用目标语言进行 CoT 推理通常优于先用英语推理再翻译。中文 CoT 的研究也在快速发展中。

### 5. Agent 集成

CoT 正被广泛应用于 AI Agent 的规划模块中，作为 Agent 的"思考引擎"，帮助 Agent 进行任务分解、工具选择和中间结果验证。

### 6. 链式与图式的交叉

新的研究方向探索将 CoT、ToT、GoT 等不同推理结构进行动态组合，根据任务特性自动选择最优的推理拓扑。

## 总结

Chain-of-Thought 是近年来大语言模型推理能力提升的关键技术之一。从最初的 Few-shot 到 Zero-shot，从线性链到树状/图状结构，CoT 正在不断进化。它的核心价值在于：

1. **释放了 LLM 的潜在推理能力**，让模型不仅"知道"而且"会推理"
2. **提供了可解释的推理过程**，使错误可定位、可修正
3. **为更复杂的推理系统**（Agent、混合推理系统）奠定了基础

随着模型的持续进步，CoT 及其变体将成为 AI 系统架构中的基础设施级组件，就像"注意力机制"之于 Transformer 一样普遍。

---

> 本文是 [AI 知识库](/ai/index) 的一部分。

## 参考文献

1. Wei, J., et al. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. *NeurIPS 2022*.
2. Kojima, T., et al. (2022). Large Language Models are Zero-Shot Reasoners. *NeurIPS 2022*.
3. Wang, X., et al. (2022). Self-Consistency Improves Chain of Thought Reasoning in Language Models. *ICLR 2023*.
4. Yao, S., et al. (2023). Tree of Thoughts: Deliberate Problem Solving with Large Language Models. *NeurIPS 2023*.
5. Besta, M., et al. (2023). Graph of Thoughts: Solving Elaborate Problems with Large Language Models. *arXiv:2308.09687*.
6. Zhang, Z., et al. (2023). Automatic Chain of Thought Prompting in Large Language Models. *ICLR 2023*.
7. Chen, W., et al. (2023). Program of Thoughts Prompting: Disentangling Computation from Reasoning for Numerical Reasoning Tasks. *TMLR 2023*.
8. Zhang, Z., et al. (2023). Multimodal Chain-of-Thought Reasoning in Language Models. *arXiv:2302.00923*.

