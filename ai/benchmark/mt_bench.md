---
title: "MT-Bench：多轮对话基准测试"
path: "ai/benchmark/mt_bench"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:43.264Z"
---
# MT-Bench：多轮对话基准测试

> MT-Bench（Multi-turn Benchmark）是 LMSYS 组织于 2023 年推出的多轮对话基准测试，用于评估大语言模型在多轮对话中的综合能力。它引入创新的 LLM-as-a-Judge 自动评估方法，成为衡量对话型 AI 模型性能的重要标准之一。

## 背景与动机

### 传统评估方法的局限

在 MT-Bench 出现之前，大语言模型的评估主要依赖以下方法：

| 评估方法 | 代表基准 | 局限性 |
|---------|---------|--------|
| 封闭式问答 | MMLU（多项选择）、HellaSwag | 无法反映真实对话场景 |
| 代码评估 | HumanEval、MBPP | 仅覆盖单一领域 |
| 人类评估 | 人工评分 | 成本高、速度慢、不可重复 |
| 单轮指令评估 | AlpacaEval、PandaLM | 无法评估多轮对话的连贯性和上下文保持能力 |

传统基准大多测试模型在**封闭式问题**上的表现（如多项选择题），输出简洁。这与 LLM 作为对话助手的典型使用场景（开放式、多轮交互）存在显著差距。例如，一个模型可能在 MMLU 上获得 90% 的分数，但在实际多轮对话中无法保持话题连贯性。

### MT-Bench 的设计目标

MT-Bench 由 UC Berkeley 的 LMSYS 组织（Lianmin Zheng、Wei-Lin Chiang 等人）提出，配套论文《Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena》（NeurIPS 2023）系统阐述了其设计理念。

核心设计原则包括：

1. **多轮评估**：评估模型在连续对话中的表现，而非单次问答
2. **覆盖广泛能力**：涵盖 8 个类别，全面评估模型的不同维度
3. **自动评分**：使用更强的 LLM（如 GPT-4）作为评判者，降低人工成本
4. **质量可控**：问题由专家精心设计，避免数据泄露和过拟合
5. **可复现**：评估流程标准化，不同研究团队可复现结果

## 基准设计

### 问题结构

MT-Bench 包含 **80 个精心设计的对话主题**，每个主题包含 **2 轮对话**（第一轮提问 + 第二轮追问），共计 **160 个问题**。

```
对话流程示意图：

Round 1:    User → [第一轮问题] → Model → [第一轮回答]
                    ↓
Round 2:    User → [基于第一轮的追问] → Model → [第二轮回答]
                    ↓
               GPT-4 Judge → 对两轮分别评分（1-10）
```

### 8 大能力类别

通过对 Chatbot Arena 用户提问数据的分析，LMSYS 总结了 8 个主要类别，每个类别 10 个主题：

| 序号 | 类别 | 英文 | 考察能力 | 示例问题 |
|------|------|------|---------|---------|
| 1 | 写作 | Writing | 文本生成、创意写作、组织能力 | "写一篇关于人工智能伦理的博客文章大纲" |
| 2 | 角色扮演 | Roleplay | 角色一致性、对话自然度 | "扮演一个中世纪铁匠，向我介绍你的工作" |
| 3 | 推理 | Reasoning | 逻辑推理、因果分析 | "如果所有 A 都是 B，所有 B 都是 C，那么所有 A 都是 C 吗？给出证明。" |
| 4 | 数学 | Math | 数学计算、问题求解 | "计算 ∫₀¹ x²dx 的值" |
| 5 | 编程 | Coding | 代码生成、调试、算法设计 | "用 Python 实现一个二叉搜索树" |
| 6 | 信息提取 | Extraction | 信息检索、结构化输出 | "从以下文本中提取所有人名和日期" |
| 7 | STEM 知识 | STEM | 科学、技术、工程、数学知识 | "解释光速不变原理及其推论" |
| 8 | 人文学科 | Humanities | 人文、社会科学知识 | "比较儒家和道家的核心思想差异" |

每个类别包含 10 个独立对话主题，第二轮问题设计为对第一轮回答的**自然追问**，测试模型在对话上下文中的一致性和深度。

### 追问策略示例

以"写作"类别的一个典型例子展示两轮对话的设计：

```
**第一轮（用户）**：
"请为一篇关于可再生能源的科普文章写一个引言段落，面向普通读者。"

**第一轮（模型）**：
[模型输出引言段落]

**第二轮（用户）**：
"基于你刚才写的引言，请为这篇文章设计三个章节的小标题和每个章节的简要概述。"

**第二轮（模型）**：
[模型输出章节结构和概述]
```

这种设计可以检验模型是否：
- 记住并理解前一回合的上下文
- 在已有内容基础上进行扩展而非重复
- 保持风格和语气的一致性

## 评分方法：LLM-as-a-Judge

### 基本原理

MT-Bench 最关键的创新是使用**更强的语言模型（默认 GPT-4）作为自动评判者**。这种方法的核心思想是：

> 如果 GPT-4 能够判断两段文本哪个更好，那么它也可以为单段文本的质量打分。

```
评分流程：

输入: 完整对话历史（问题1 + 回答1 + 问题2 + 回答2）
     ↓
GPT-4 Judge 接收评分提示词
     ↓
针对第一轮回答评分（1-10）
针对第二轮回答评分（1-10）
     ↓
输出: [turn1_score, turn2_score]
最终得分 = 两轮平均分
```

### 评分提示词模板

GPT-4 裁判使用的提示词包含以下关键要素：

```
[System Prompt]
你是一个公正的评判者。请评估AI助手对用户问题的回答质量。
评分标准：1分（完全不合格）到10分（完美）。

[User Prompt]
[对话历史]
[AI助手的回答]

请用以下格式输出评分：
- 第一轮分数：[X]
- 第二轮分数：[Y]
- 总体评分理由：[简要说明]
```

### LLM-as-a-Judge 的可靠性验证

论文通过以下实验验证了 GPT-4 作为裁判的可靠性：

**1. 与人类评分的对比**

| 指标 | GPT-4 Judge | GPT-3.5 Judge | Claude Judge |
|------|------------|--------------|-------------|
| 与人类评分的 Spearman 相关系数 | 0.83 | 0.71 | 0.72 |
| 与人类评分的 Kendall Tau 相关系数 | 0.67 | 0.56 | 0.57 |

GPT-4 法官与人类评分的 Spearman 相关系数达到 **0.83**，显著高于 GPT-3.5 和 Claude。

**2. 位置偏差分析**

LLM 裁判存在位置偏差——在比较两个回答时，更倾向于选择第一个出现的回答。MT-Bench 通过以下方法缓解：

- **交换测试**：交换两个回答的顺序重新评分，如果结果不一致则取平均
- **多轮独立评分**：对每个回答独立评分，而非两两对比

**3. 与 Chatbot Arena 人类偏好的相关性**

| 模型 | MT-Bench 分数 | Arena Elo 评分 | MMLU |
|------|-------------|--------------|------|
| GPT-4 | 8.99 | 1227 | 86.4 |
| GPT-3.5-turbo | 7.94 | 1130 | 70.0 |
| Claude-v1 | 7.90 | 1178 | 75.6 |
| Vicuna-13B | 6.39 | 1061 | 52.1 |
| Alpaca-13B | 4.53 | 930 | 48.1 |

MT-Bench 评分与人类偏好排序的一致性优于传统基准（如 MMLU）。

## 初始结果与关键发现

### 多轮对话能力差距

MT-Bench 最引人注目的发现之一是模型在第一轮和第二轮之间的**性能衰减**：

| 模型 | 第一轮平均分 | 第二轮平均分 | 衰减率 |
|------|-----------|-----------|-------|
| GPT-4 | 9.13 | 8.85 | 3.1% |
| GPT-3.5-turbo | 8.27 | 7.61 | 8.0% |
| Claude-v1 | 8.14 | 7.66 | 5.9% |
| Vicuna-13B | 6.87 | 5.91 | 14.0% |
| Vicuna-7B | 6.65 | 5.35 | 19.5% |
| Alpaca-13B | 5.10 | 3.96 | 22.4% |

**关键趋势**：
- 强大的商业模型（GPT-4、Claude）在第二轮中保持了较好的性能，衰减 <10%
- 开源模型（Vicuna、Alpaca）第二轮的衰减显著，最高达 22%
- 模型越小，多轮对话能力衰减越明显

### 按类别的能力分析

不同模型在 8 个类别上的表现差异揭示了各自的能力图谱：

```
        GPT-4    GPT-3.5    Claude    Vicuna-13B
写作     9.2       8.3       8.1       6.8
角色扮演   9.0       8.5       8.6       6.5
推理     9.1       7.8       7.5       6.3
数学     9.3       7.2       6.8       5.5
编程     9.5       8.0       7.2       6.0
提取     8.8       7.5       7.8       7.0
STEM    9.0       7.9       8.0       6.2
人文     8.8       8.2       8.4       6.8
```

**GPT-4** 在编程（9.5）和数学（9.3）类别上表现最强，显示出其推理能力的优势。

**Claude** 在人文和角色扮演类别上表现突出，反映出其安全性训练的成果。

**开源模型**在提取和写作类别上相对较好，但在编程和数学上差距明显。

## 技术实现

### 评估流程

基于 FastChat 框架的完整评估流程：

```python
# 伪代码：MT-Bench 评估流程
def evaluate_mt_bench(model, questions, judge_model="gpt-4"):
    """在 MT-Bench 上评估一个模型。"""
    scores = []
    
    for question_set in questions:
        # 第一轮
        prompt_turn1 = question_set["turns"][0]
        response_turn1 = model.generate(prompt_turn1)
        
        # 第二轮（依赖第一轮的回答）
        prompt_turn2 = construct_followup(
            question_set["turns"][1], 
            response_turn1
        )
        response_turn2 = model.generate(prompt_turn2)
        
        # GPT-4 评分
        turn1_score = judge_model.score(
            prompt_turn1, response_turn1
        )
        turn2_score = judge_model.score(
            prompt_turn2, response_turn2
        )
        
        scores.append({
            "category": question_set["category"],
            "turn1": turn1_score,
            "turn2": turn2_score,
            "average": (turn1_score + turn2_score) / 2
        })
    
    # 计算总分
    final_score = calculate_final_score(scores)
    return final_score
```

### 问题格式

每个测试问题的数据格式（JSON）：

```json
{
  "category": "writing",
  "turns": [
    "请为一篇关于可再生能源的科普文章写一个引言段落。",
    "基于你刚才的引言，设计三个章节的小标题并简述每个章节的内容。"
  ],
  "reference": "参考回答（可选）",
  "id": "writing_001"
}
```

### 运行评估

使用 FastChat 运行 MT-Bench 评估：

```bash
# 安装 FastChat
pip install "fschat[model_worker,webui]"

# 运行 MT-Bench 评估
python -m fastchat.serve.mt_bench \
    --model-path /path/to/your/model \
    --model-id my_model \
    --judge-model gpt-4 \
    --baseline-model gpt-3.5-turbo
```

## 局限性与改进

### 已知局限性

**1. LLM-as-a-Judge 的偏差**

2024 年的研究（Zheng et al.）发现 MT-Bench 的自动评估存在严重安全漏洞：

> **"空模型作弊"攻击**：通过在回答内容前添加精心设计的对抗性前缀（adversarial prefix），可以操纵 GPT-4 法官给予虚高的评分。随机搜索优化的对抗性前缀在私有 MT-Bench 评估上达到了 **9.55 分**（而真实最优 SOTA 模型为 8.96 分）。

这暴露了以下问题：
- 固定提示词模板容易被操纵
- 单模型裁判存在系统性偏差
- 评分标准不够鲁棒

**2. 问题集静态且规模有限**

- 仅 80 个主题、160 个问题，容易被模型记忆
- 类别固定，可能遗漏新兴能力领域
- 无法动态更新以适应模型发展

**3. 评分范围压缩**

- 高分模型间差异微小（如 GPT-4 8.99 vs GPT-3.5 7.94）
- 难以区分顶尖模型之间的细微差距
- 评分趋于饱和

**4. 仅考察 2 轮对话**

- 真实对话场景可能更长（10+ 轮）
- 无法评估长期上下文保持能力
- 忽略对话中话题转移、纠错等复杂场景

### 后续改进

**MT-Bench-101（ACL 2024）**

MT-Bench-101 是 MT-Bench 的细粒度扩展版本，由 Bai 等人提出：

| 维度 | MT-Bench | MT-Bench-101 |
|------|---------|-------------|
| 对话数量 | 80 主题 × 2 轮 | 1388 对话，4208 轮次 |
| 能力分类 | 8 大类 | 13 任务，3 层分级 |
| 评分方式 | GPT-4 整体评分 | 按细粒度能力评分 |
| 能力维度 | 粗粒度 | 适应性、交互性等细粒度 |
| 评测范围 | 聊天助手 | 通用对话能力 |

主要发现：
- 现有 LLM 在 MT-Bench-101 上的平均准确率低于 50%
- 适应性（Adaptability）和交互性（Interactivity）是现有模型的薄弱环节
- 即使提供上下文示例（in-context examples）和思维链（Chain-of-Thought）提示，模型的表现仍不理想

**Arena-Hard**

LMSYS 团队在 2024 年 4 月推出了 Arena-Hard，作为 MT-Bench 的下一代替代方案：

- 从 Chatbot Arena 的实时用户数据中自动筛选高质量问题
- 500 个高质量问题，动态更新
- 更高的模型区分度
- 更好地反映真实用户需求

**MT-Bench++**

Sun 等人提出的 MT-Bench++ 扩展了对 8 个类别的覆盖范围，增加了更多国际化和多语言场景的问题。

## 实际应用

### 在模型开发中的应用

**1. 迭代优化追踪**

在模型微调过程中，MT-Bench 可以作为自动化的回归测试工具：

```python
# 每次训练检查点后运行 MT-Bench
def model_iteration_check():
    base_score = MT_BENCH_BASELINE
    new_score = evaluate_mt_bench(updated_model)
    
    delta = new_score - base_score
    
    if delta < -0.2:
        print(f"⚠️ 警告：模型质量下降 {delta:.2f} 分")
        rollback_to_previous_checkpoint()
    elif delta > 0.3:
        print(f"✅ 显著改善：{delta:.2f} 分提升")
    
    analyze_category_performance(new_model)
```

**2. 能力维度分析**

通过按类别分析 MT-Bench 得分，识别模型的优势和短板：

| 类别 | 得分 | 同比上一版本 | 目标值 | 状态 |
|------|------|-----------|-------|------|
| 写作 | 8.5 | +0.3 | 8.5 | ✅ 达标 |
| 角色扮演 | 7.2 | -0.1 | 8.0 | ⚠️ 需改进 |
| 推理 | 8.1 | +0.5 | 8.0 | ✅ 达标 |
| 数学 | 6.5 | +0.8 | 7.5 | ⚠️ 需改进 |
| 编程 | 7.8 | +1.2 | 8.0 | ✅ 接近目标 |
| 信息提取 | 8.0 | +0.2 | 8.0 | ✅ 达标 |
| STEM | 7.5 | +0.4 | 8.0 | ⚠️ 需改进 |
| 人文 | 8.2 | +0.1 | 8.0 | ✅ 达标 |

### 与其他基准的对比

MT-Bench 在评估体系中的定位：

```
             ┌─────────────────────┐
             │    Chatbot Arena    │
             │  (人类偏好投票)       │
             │  ★ 黄金标准但成本高   │
             └──────────┬──────────┘
                        │ 校准
             ┌──────────▼──────────┐
             │     MT-Bench        │
             │  (LLM-as-a-Judge)   │
             │  ★ 自动化多轮评估    │
             └──────────┬──────────┘
                        │ 补充
        ┌───────────────┼───────────────┐
        │               │               │
  ┌─────▼─────┐   ┌────▼────┐   ┌──────▼─────┐
  │  MMLU    │   │ HumanEval│   │  AlpacaEval│
  │ 知识广度 │   │ 代码能力 │   │  单轮指令  │
  └──────────┘   └─────────┘   └────────────┘
```

各基准的对比：

| 维度 | MT-Bench | MMLU | HumanEval | AlpacaEval | Chatbot Arena |
|------|---------|------|-----------|-----------|-------------|
| 类型 | 开放式 | 封闭式 | 封闭式 | 开放式 | 开放式 |
| 轮次 | 多轮(2) | 单轮 | 单轮 | 单轮 | 多轮 |
| 评估方式 | LLM裁判 | 自动匹配 | 测试用例 | LLM裁判 | 人类投票 |
| 问题规模 | 80主题 | 15,908 | 164 | 805 | 动态 |
| 成本 | 低 | 免费 | 免费 | 低 | 高 |
| 评分范围 | 1-10 | 0-100% | 0-100% | 胜率% | Elo |
| 是否易过拟合 | 是 | 否 | 否 | 是 | 否 |

### 如何运行自己的 MT-Bench 评估

**步骤 1：准备环境**

```bash
git clone https://github.com/lm-sys/FastChat.git
cd FastChat
pip install -e ".[model_worker,webui]"
```

**步骤 2：下载数据集**

```bash
# MT-Bench 问题集已包含在 FastChat 中
# 也可以通过 Hugging Face 下载
wget https://huggingface.co/spaces/lmsys/mt-bench/resolve/main/question.jsonl
```

**步骤 3：运行评估**

```bash
# 评估单个模型
python3 -m fastchat.serve.mt_bench \
    --model-path meta-llama/Llama-2-7b-chat-hf \
    --model-id llama-2-7b-chat \
    --judge-model gpt-4

# 对比评估
python3 -m fastchat.serve.mt_bench \
    --model-path ./my-model \
    --model-id my-model \
    --judge-model gpt-4 \
    --baseline-model gpt-3.5-turbo
```

**步骤 4：查看结果**

评估完成后，结果将保存在 `mt_bench_results/` 目录下，包含：
- 每个问题的详细评分
- 按类别的汇总评分
- 第一轮与第二轮对比

## 版本演进时间线

```
2023-06  ─── LMSYS 发布 MT-Bench v1
               ├── 80 主题，160 问题
               ├── 8 个类别
               └── GPT-4 作为裁判
    
2023-12  ─── NeurIPS 2023 论文发表
               ├── "Judging LLM-as-a-Judge"
               └── 系统验证 LLM 裁判的可靠性

2024-06  ─── MT-Bench-101（ACL 2024）
               ├── 1388 对话，4208 轮次
               ├── 13 任务，3 级能力分类
               └── 发现现有模型平均 <50%

2024-09  ─── Arena-Hard 发布
               ├── 从实时数据自动生成
               ├── 500 高质量问题
               └── 更高区分度

2024-12  ─── 安全性研究揭示漏洞
               ├── 对抗性攻击可操纵评分
               └── 推动评估方法改进
```

## 最佳实践与建议

### 使用 MT-Bench 的注意事项

1. **不要单独依赖 MT-Bench**：应结合其他基准（MMLU、HumanEval、Chatbot Arena）综合评估
2. **关注细粒度类别**：整体分数可能掩盖类别间的差异
3. **注意过拟合风险**：MT-Bench 问题集是公开的，模型可能被针对性优化
4. **使用最新裁判模型**：推荐使用最新版 GPT-4 或 Claude 3.5 作为裁判
5. **报告置信区间**：多次运行取平均值，并报告标准差

### 与其他基准的组合使用建议

| 评估目标 | 推荐组合 | 原因 |
|---------|---------|------|
| 对话能力 | MT-Bench + Chatbot Arena | 自动 + 人类评估互补 |
| 知识广度 | MT-Bench + MMLU | 开放式 + 封闭式互补 |
| 代码能力 | MT-Bench(Coding) + HumanEval | 对话编程 + 功能验证 |
| 综合评测 | MT-Bench + MMLU + HumanEval + Arena | 覆盖多维度 |

## 总结

MT-Bench 作为多轮对话评估的里程碑，在以下方面做出了重要贡献：

1. **填补了多轮对话评估的空白**：首个系统性的多轮对话基准
2. **验证了 LLM-as-a-Judge 的可行性**：为自动评估提供了方法论基础
3. **推动了对话型 AI 的发展**：提供了一个可复现、低成本的评估工具
4. **揭示了多轮对话的挑战**：第二轮性能衰减问题成为后续研究的重要方向

同时，其局限性也推动了 Arena-Hard、MT-Bench-101 等新一代基准的发展。在实际模型评估中，建议将 MT-Bench 作为评估工具箱中的重要组成部分，而非唯一标准。

## 参考文献

1. Zheng, L., et al. (2023). "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023. [arXiv:2306.05685](https://arxiv.org/abs/2306.05685)
2. Bai, Y., et al. (2024). "MT-Bench-101: A Fine-Grained Benchmark for Evaluating Large Language Models in Multi-Turn Dialogues." ACL 2024.
3. Chiang, W.L., et al. (2024). "Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference." [arXiv:2403.04132](https://arxiv.org/abs/2403.04132)
4. Li, T., et al. (2024). "From Live Data to High-Quality Benchmarks: The Arena-Hard Pipeline." LMSYS Blog.
5. Zheng, C., et al. (2024). "Cheating Automatic LLM Benchmarks: Null Models Achieve High Win Rates."
6. LMSYS Organization. [MT-Bench on Hugging Face](https://huggingface.co/spaces/lmsys/mt-bench)
7. LMSYS Organization. [Chatbot Arena Leaderboard](https://huggingface.co/spaces/lmsys/chatbot-arena-leaderboard)

