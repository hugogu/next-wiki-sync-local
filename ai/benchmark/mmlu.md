---
title: "MMLU：大规模多任务语言理解基准"
path: "ai/benchmark/mmlu"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:42.613Z"
---
# MMLU：大规模多任务语言理解基准

MMLU（Massive Multitask Language Understanding）是由 Dan Hendrycks 等人于 2020 年提出的**大规模多任务语言理解基准测试**，论文发表于 ICLR 2021。MMLU 旨在全面评估语言模型在多学科领域的知识广度和推理能力，是 AI 领域最具影响力的基准之一，截至 2024 年中已累计超过 1 亿次下载量，成为 LLM 性能评估的"标配"指标。

MMLU 的核心思想是：要真正衡量一个语言模型的"智能水平"，不能仅靠单一任务或领域，必须覆盖从基础学科到专业领域的广泛知识。它考验模型三方面能力：

- **知识检索（Knowledge Retrieval）**：从训练数据中准确提取事实性知识
- **推理能力（Reasoning）**：运用逻辑推理和演绎思维解决问题
- **理解能力（Comprehension）**：理解文本上下文并做出合理判断

![MMLU 多学科评测概念图——57个学科围绕语言理解核心](../../assets/25634ca8-f003-4313-aefc-3cc1509a83c3.jpg)

*MMLU 测评覆盖 STEM、人文社科、医学法律等 57 个学科，全面衡量模型的知识广度*

## 数据集构成

MMLU 数据集包含 **15,908 道选择题**，覆盖 **57 个学科任务**，分为四大领域：

### 领域分布

```mermaid
graph TD
    M[MMLU 15,908 题] --> S[STEM 18 学科]
    M --> H[人文与社会科学 18 学科]
    M --> P[专业领域 16 学科]
    M --> L[形式逻辑与伦理学 5 学科]
    S --> S1[抽象代数、高等数学、计算机科学]
    S --> S2[物理学、化学、生物学]
    S --> S3[电气工程、机械工程、天文学]
    H --> H1[美国历史、世界历史、政治学]
    H --> H2[法学、经济学、心理学]
    H --> H3[社会学、哲学、文化研究]
    P --> P1[医学、临床知识、药学]
    P --> P2[营养学、管理学、市场营销]
    P --> P3[会计学、公共卫生、兽医学]
    L --> L1[形式逻辑、道德规范]
    L --> L2[法学推理、国际法]
```

### 学科数量与题目分布

| 领域 | 学科数 | 约占总题量 | 典型学科举例 |
|------|--------|-----------|-------------|
| STEM | 18 | ~35% | 大学数学(1,000题)、物理学(754题)、计算机科学(1,000题) |
| 人文与社会科学 | 18 | ~30% | 美国历史(751题)、法学(750题)、经济学(745题) |
| 专业领域 | 16 | ~28% | 医学(750题)、临床知识(750题)、管理学(750题) |
| 形式逻辑与伦理学 | 5 | ~7% | 形式逻辑(400题)、道德规范(350题) |

### 难度层次

MMLU 的问题从入门到专家级分为三个层次：

| 难度等级 | 对应教育水平 | 示例问题类型 |
|---------|-------------|-------------|
| 基础概念 | 高中水平 | 基础数学运算、历史事件时间线、生物细胞结构 |
| 中级理解 | 大学本科水平 | 微积分、有机化学、微观经济学均衡分析 |
| 高级专家 | 研究生/执业水平 | 医学诊断推理（类似 USMLE）、法律判例比较（类似 BAR 考试）、工程优化问题 |

## 评估方法

### Few-Shot 范式

MMLU 采用 **few-shot 评测**范式，通常使用 **5-shot** 设置：

1. **提示构建**：为每个学科提供 5 个示例问题及答案（QA 对）作为上下文
2. **目标测试**：提出当前需要回答的问题，模型从 A/B/C/D 四个选项中选出答案
3. **宏平均**：评估全部 57 个学科后，计算**宏平均准确率**（Macro Average Accuracy）

```mermaid
sequenceDiagram
    participant E as 评估框架
    participant M as LLM 模型
    E->>E: 加载 MMLU 数据集
    loop 每个学科 (×57)
        E->>E: 选取该学科的 5 个示例
        loop 每个测试题
            E->>E: 构建 Few-Shot Prompt
            E->>M: 传入 Prompt（5示例 + 当前问题）
            M->>E: 输出 A/B/C/D 选项
            E->>E: 比对正确答案
        end
        E->>E: 计算该学科准确率
    end
    E->>E: 宏平均 = 所有学科准确率均值
    E->>E: 输出最终得分
```

### 评估指标

| 指标 | 说明 | 典型值（2024年） |
|------|------|----------------|
| **整体准确率** | 57个学科的宏平均准确率 | GPT-4o: 88.7% |
| **学科准确率** | 每个学科独立计算 | 范围 65%-95% |
| **校准度（Calibration）** | 模型置信度与正确率的匹配程度 | GPT-4: 较差（高置信度错误） |
| **随机基线** | 四选一的随机猜测正确率 | 25% |
| **人类专家基线** | 领域专业人士的答题准确率 | ≈89.8% |

### 标准评估实现

```python
def evaluate_mmlu(model, dataset):
    """
    MMLU 标准评估流程
    
    - 对每个学科独立进行 few-shot 评估
    - 使用 temperature=0 确保确定性输出
    """
    subject_scores = {}
    
    for subject in dataset.subjects:
        correct = 0
        total = len(dataset[subject].questions)
        
        for question in dataset[subject].questions:
            # 构建 few-shot prompt：5个示例 + 当前问题
            prompt = build_few_shot_prompt(
                examples=dataset[subject].examples[:5],
                question=question
            )
            
            # 模型输出（temperature=0 确保可复现）
            output = model.generate(prompt, temperature=0)
            
            # 解析答案选项（A/B/C/D）
            answer = output.strip()[-1] if output.strip() else ""
            if answer in ["A", "B", "C", "D"] and answer == question.correct_answer:
                correct += 1
        
        subject_scores[subject] = correct / total
    
    # 宏平均：各学科准确率的简单算术平均
    overall = sum(subject_scores.values()) / len(subject_scores)
    return overall, subject_scores
```

### 重要评估细节

- **Prompt 模板统一**：所有 57 个学科使用相同的 prompt 模板，格式预定义
- **Temperature=0**：保证输出确定性和可复现性
- **约束解码**：部分实现通过 logit bias 或 constrained decoding 强制模型只输出 A-D
- **Prompt 顺序敏感**：示例顺序和格式的微小变化可能导致 1-3% 的得分差异

## 历史演进与性能提升

### 模型表现时间线

| 时间段 | 代表模型 | 参数量 | MMLU 准确率 | 关键突破 |
|-------|---------|--------|------------|---------|
| 2020年 | GPT-3 | 175B | ~43.9% | 首次显著超越随机基线(25%) |
| 2021年 | Gopher | 280B | ~60.0% | 首次突破 60% 大关 |
| 2022年 | Chinchilla | 70B | ~67.5% | "少参数+多数据"范式胜利 |
| 2022年 | PaLM | 540B | ~69.3% | 参数规模巅峰期的代表 |
| 2023年3月 | GPT-4 | 未知 | ~86.4% | **首次超越人类专家水平** |
| 2023年7月 | Claude 2 | 未知 | ~78.5% | 安全优先模型的出色表现 |
| 2024年5月 | GPT-4o | 未知 | ~88.7% | 多模态增强的知识广度 |
| 2024年6月 | Claude 3.5 Sonnet | 未知 | ~88.3% | 接近人类专家上限 |
| 2024年7月 | Llama 3.1 405B | 405B | ~88.6% | 开源模型首度追平闭源 |
| 2024年9月 | o1-preview | 未知 | ~90.8% | 推理时计算(scaling test-time compute)的胜利 |
| 2025年 | GPT-4.1 | 未知 | ~90.2% | 超越人类专家上限(89.8%) |
| 2025年 | Claude 4 Sonnet | 未知 | ~88.5% | 安全与性能的新平衡 |

![MMLU 性能演进——从 2020 年的 43.9% 到 2025 年的 90%+](../../assets/3b8cf27d-5e75-44b5-acc9-04654efc760b.jpg)

*MMLU 准确率从 2020 年到 2025 年实现了翻倍增长，展示了大语言模型的指数级进步*

### 增长速度分析

从上表可以看出 MMLU 的性能提升经历了三个阶段：

**第一阶段（2020-2022）：线性增长期**
- GPT-3 (43.9%) → PaLM (69.3%)，两年提升约 25 个百分点
- 平均每年提升约 12.5 个百分点
- 主要由模型参数规模和训练数据的扩大驱动

**第二阶段（2022-2023）：突破期**
- PaLM (69.3%) → GPT-4 (86.4%)，一年提升约 17 个百分点
- 关键在于架构创新、训练优化和对齐技术的综合进步
- GPT-4 首次超越人类专家基线（当时设为 89.8%）

**第三阶段（2023-2025）：饱和期**
- GPT-4 (86.4%) → GPT-4.1 (90.2%)，两年仅提升约 4 个百分点
- 增长速度明显放缓
- 考虑到 MMLU 自身约 9% 的错误标注，实际"天花板"约为 91%
- 顶级模型之间的差距已缩小到 1-2% 以内

## 学科特异性分析

不同学科对模型能力的要求差异显著。以下是 2024-2025 年阶段模型的典型表现分布：

### 模型表现最优的学科（通常 90%+）

| 学科 | 典型准确率 | 特点 |
|------|-----------|------|
| 美国历史 | 92-95% | 事实性知识为主，答案边界清晰 |
| 微生物学 | 91-94% | 标准化知识体系，教材覆盖面广 |
| 药学 | 90-93% | 明确的药理知识和分类 |
| 电气工程 | 90-93% | 基于物理定律和数学公式 |
| 世界历史 | 89-92% | 丰富的历史文献数据支撑 |

这些学科的共同点是：**事实性知识丰富，答案有明确的对错边界，大量类似文本存在于训练数据中**。

### 模型表现较弱的学科（通常 70-80%）

| 学科 | 典型准确率 | 难点 |
|------|-----------|------|
| 法学 | 72-78% | 判例比较、原则适用需要语境理解 |
| 道德规范 | 70-76% | 伦理判断无绝对正确答案 |
| 形式逻辑 | 73-79% | 结构化推理易出现"看似合理但错误"的结论 |
| 经济学 | 76-82% | 模型依赖直觉而非正式经济模型分析 |
| 全球事务 | 70-78% | 多文化语境、地缘政治判断 |

这些学科的难点在于它们需要**辩证思考、伦理判断和语境理解**，而非简单的事实回忆。

### 校准度问题

研究发现，当前高性能模型存在显著的**过置信（Overconfidence）**问题：

```python
# 校准度计算示例
# 模型对某题给出 95% 的置信度（认为答案正确的概率），
# 但实际正确率可能只有 70-80%

def compute_calibration_error(predictions, correct_answers, n_bins=10):
    """
    计算预期校准误差（Expected Calibration Error, ECE）
    """
    bin_size = 1.0 / n_bins
    total_error = 0
    
    for i in range(n_bins):
        lower = i * bin_size
        upper = (i + 1) * bin_size
        bin_predictions = [
            p for p in predictions
            if lower <= p.confidence < upper
        ]
        if not bin_predictions:
            continue
        
        bin_accuracy = sum(1 for p in bin_predictions if p.correct) / len(bin_predictions)
        bin_confidence = sum(p.confidence for p in bin_predictions) / len(bin_predictions)
        bin_weight = len(bin_predictions) / len(predictions)
        
        total_error += bin_weight * abs(bin_confidence - bin_accuracy)
    
    return total_error
```

模型在法学和道德相关领域表现尤为突出：**虽然准确率相对较低（70-78%），但模型输出时的置信度很高（>90%）**。这意味着模型在犯错时往往"不知道自己错了"，在实际应用（如医疗建议、法律咨询）中可能导致严重后果。

### 语言多样性问题

尽管 MMLU 是多任务基准，其**语言视角以英语为中心**。所有 57 个学科的问题均为英文，且知识内容侧重于西方教育体系。这导致：

- 非英语环境下训练的模型处于天然劣势
- 全球南方国家相关的知识内容覆盖不足
- 非西方教育体系（如中式教育、非洲教育）的知识评估缺失

这催生了中文版本的 MMLU 评测：

| 基准 | 学科数 | 特点 | 发布年份 |
|------|--------|------|---------|
| **CMMLU** | 67 | 面向中华文化圈，中英文双语 | 2023 |
| **C-Eval** | 52 | 基于中国教育体系，四个难度级别 | 2023 |
| **MMLU-CN** | 57 | MMLU 的官方中文翻译版 | 2024 |

CMMLU 的结果尤其值得关注：许多在英文 MMLU 上得分 85%+ 的模型，在 CMMLU 上的得分骤降至 60-70%，暴露出模型在知识多样性方面的系统性缺陷。

## MMLU 的变体与衍生

### MMLU-Pro

2024 年 6 月，研究人员发布了 **MMLU-Pro**——MMLU 的强化升级版：

- 从原 15,908 题中精选 12,032 道**难度更高**的题目
- 选项从 4 个扩展到最多 **10 个**（9% 的题目使用 10 选项）
- 排除了人工审核中发现的 **576 道存疑题目**（占原题的约 3.6%）
- 引入了两种新题型：**多选项多选题**和**组合推理题**

MMLU-Pro 与 MMLU 的难度对比：

| 指标 | MMLU | MMLU-Pro | 差距 |
|------|------|----------|------|
| 题目总数 | 15,908 | 12,032 | -24% |
| 平均选项数 | 4 | 5.3 | +33% |
| GPT-4 得分 | 86.4% | ~72% | -14.4pp |
| 随机基线 | 25% | ~15-20% | -5-10pp |
| 人类专家表现 | 89.8% | ~85% | -4.8pp |

### MMLU-Redux

Gema 等人（2024）对 MMLU 的 **5,700 道题**进行了逐道人工审核，发现了重要的质量问题：

- **9% 的题目存在答案错误**（ground-truth errors）
- 约 **5% 的题目表述模糊**，导致多个选项都可能正确
- **3% 的题目存在知识过时**的问题（如引用已被更新的医学指南）
- 修正后，MMLU 实际"可信得分"的上限约为 **91%**

这意味着：**超过 91% 的 MMLU 得分在统计上不再有意义**——因为题目自身的错误标注率已经超过了这个阈值。

### CMMLU 与 C-Eval

| 特征 | CMMLU | C-Eval |
|------|-------|--------|
| 学科数 | 67 | 52 |
| 题目总数 | ~11,500 | ~13,900 |
| 语言 | 中文 + 英文 | 纯中文 |
| 数据来源 | 教材/考试/学术 | 中国高考、考研、执考 |
| 难度分层 | 三阶（基础/中级/高级） | 四阶（入门/中级/高级/专家） |
| 中国特定学科 | 中国历史/法律/文化（20+学科） | 全领域中国化 |
| 典型模型表现（2024） | GPT-4: ~76%, Llama-3.8B: ~52% | GPT-4: ~78%, Qwen-72B: ~70% |

## MMLU 的局限性

### 1. 饱和与天花板效应

截至 2025 年，MMLU 面临严重的**天花板效应**：

```mermaid
graph LR
    subgraph "MMLU 可区分区间"
        A[随机基线 25%] --> B[GPT-3 43.9%]
        B --> C[PaLM 69.3%]
        C --> D[GPT-4 86.4%]
        D --> E[天花板 91%]
    end
    E --> F[无效区间<br/>91% 以上<br/>题目错误标注<br/>导致无法区分]
    
    style E fill:#f96,stroke:#333
    style F fill:#f99,stroke:#333,stroke-dasharray: 5 5
```

### 2. 选择题形式的固有局限

MMLU 全部为**四选一**的选择题，这一格式存在根本性限制：

| 局限 | 具体表现 | 影响程度 |
|------|---------|---------|
| **无法评估生成能力** | 不能测试长文写作、代码生成、创意表达 | 严重 |
| **选项偏置** | 模型可能利用选项长度、位置等模式规律 | 中等 |
| **无多步推理** | 单题不涉及 Chain-of-Thought 推理链 | 严重 |
| **回忆而非推理** | 更多测试知识记忆而非推理能力 | 中等 |
| **选项提示效应** | 选项本身可能给出答案线索 | 轻微 |

**具体示例**：对于问题"What is the capital of France? (A) London (B) Berlin (C) Paris (D) Madrid"，模型可能通过识别"Paris"是唯一在所有语境中都频繁出现的城市名来推断答案——这不是知识，而是统计模式匹配。

### 3. 数据污染风险

作为公开基准，MMLU 面临严重的数据污染风险：

| 污染渠道 | 风险等级 | 影响 |
|---------|---------|------|
| 训练数据直接包含测试题 | **极高** | 模型"记住"答案而非"理解"知识 |
| 网络爬取包含题目讨论 | 高 | 模型可能见过变体但非原题 |
| 论文中的题目示例 | 中 | 学术论文常引用部分题目作为示例 |
| 第三方评测平台的泄露 | 中 | 模型通过 API 调用的间接暴露 |

学术界已开发多种检测数据污染的方法：

- **n-gram 重叠检测**：检查模型输出与 MMLU 题目的 n-gram 重叠率
- **成员推断攻击**：通过模型在已知 vs 未知数据上的行为差异判断
- **洗标测试**：打乱选项后观察性能是否显著下降
- **时间戳验证**：检查模型的"知识截断日期"与 MMLU 发布时间的关系

### 4. 与实际能力的差距

研究反复证实：MMLU 高分**不等于**模型在实际应用中表现优秀：

| 能力维度 | MMLU 能否评估 | 更好的评估方式 |
|---------|--------------|--------------|
| 多步推理 | ❌ 不能 | GSM8K, MATH, GPQA |
| 代码生成 | ❌ 不能 | HumanEval, SWE-bench |
| 工具使用 | ❌ 不能 | BFCL, ToolBench |
| 长文本理解 | ❌ 不能 | LongBench, RULER |
| 多轮对话 | ❌ 不能 | MT-Bench, Chatbot Arena |
| 安全对齐 | ❌ 不能 | AdvBench, HarmBench |
| 开放式生成 | ❌ 不能 | 人工评估, LLM-as-Judge |

## 应对策略：多维评测体系

鉴于 MMLU 的局限性，业界已建立更完善的评测体系：

### 核心补充基准

| 基准 | 评测目标 | 形式 | 难度 | 与 MMLU 的互补性 |
|-----|---------|------|------|----------------|
| **GPQA** | 研究生级推理 | 多选（专家编写） | 极高 | 防止数据污染，难度远超 MMLU |
| **GSM8K** | 数学推理 | 开放式问答 | 中等 | 评估推理过程而非知识记忆 |
| **MATH** | 高等数学推理 | 开放式问答 | 高 | 系统化数学推理 |
| **BBH (BIG-Bench Hard)** | 复杂推理 | 多选+开放式 | 高 | 测试 23 项推理能力 |
| **HumanEval** | 代码生成 | 代码 | 中高 | 评估编程能力 |
| **SWE-bench** | 端到端软件工程 | 代码PR | 极高 | 真实软件工程任务 |
| **MT-Bench** | 多轮对话质量 | LLM 打分 | 中 | 评估交互能力 |
| **Chatbot Arena** | 人类偏好 | Elo 评分 | 多变 | 真实用户评价 |
| **HLE (Humanity's Last Exam)** | 极限推理 | 多选+问答 | 极高 | 精选防污染题目 |

### 推荐评估组合

对于严肃的模型能力评估，建议至少包含以下维度：

```mermaid
graph TD
    C[完整模型评估] --> K[知识广度]
    C --> R[推理能力]
    C --> G[生成能力]
    C --> S[安全性]
    C --> P[实践能力]
    
    K --> K1[MMLU / MMLU-Pro]
    K --> K2[CMMLU / C-Eval]
    
    R --> R1[GSM8K / MATH]
    R --> R2[GPQA / BBH]
    R --> R3[ARC-Challenge]
    
    G --> G1[HumanEval / MBPP]
    G --> G2[MT-Bench]
    
    S --> S1[AdvBench / HarmBench]
    S --> S2[TruthfulQA]
    
    P --> P1[SWE-bench Verified]
    P --> P2[Chatbot Arena Elo]
    
    style C fill:#e1f5fe,stroke:#0288d1
    style K1 fill:#e8f5e9
    style R1 fill:#e8f5e9
```

## 实际使用指南

### 作为评估指标使用时

1. **不要将 MMLU 作为唯一评估指标**——它只能反映模型在事实性知识方面的广度
2. **关注学科级指标**——整体得分会掩盖模型在特定领域的短板
3. **使用 MMLU-Pro 替代**——如果需要区分高级模型之间的差异
4. **配合其他基准**——必须配合推理(GSM8K)、代码(HumanEval)、对话(MT-Bench)等基准

### 进行 MMLU 评测时

| 参数 | 推荐值 | 注意事项 |
|------|--------|---------|
| Few-Shot 数量 | 5-shot | 更少可能低估模型能力 |
| 温度 | 0 | 确保可复现的结果 |
| Prompt 模板 | 与原作者一致 | 模板差异可导致 1-3% 偏差 |
| 评估框架 | EleutherAI LM Eval Harness | 业界标准，结果可比较 |
| 报告粒度 | 整体 + 57 学科 | 学科级别更能发现问题 |

### 使用开源工具

```bash
# 使用 LM Evaluation Harness 评估 MMLU
python -m lm_eval \
    --model hf \
    --model_args pretrained=meta-llama/Llama-3.1-8B,trust_remote_code=True \
    --tasks mmlu \
    --num_fewshot 5 \
    --batch_size 8 \
    --output_path results/mmlu_llama31_8b.json

# 使用 HELM 框架
helm-run \
    --run-specs "mmlu:model=llama3.1-8b" \
    --suite my-evaluation \
    --max-eval-instances 15908
```

### 解读模型报告时

当看到模型厂商声称在 MMLU 上获得了某分数时，需要注意：

- **是否使用 CoT 增强**？Chain-of-Thought 可显著提升推理类任务的得分（+3-8%）
- **使用的是标准版还是 MMLU-Pro**？版本不同分数差异可达 15 个百分点
- **Few-Shot 设置**？0-shot、5-shot 还是 25-shot？设置不同结果可能差异 5%+
- **数据污染检查**？模型训练数据是否包含 MMLU 题目？
- **第三方验证**？推荐参考 HELM、Open LLM Leaderboard 等独立评估
- **置信区间**？MMLU 仅有 15,908 题，统计学上的置信区间约为 ±0.5-1%

## 开源评估框架对比

| 框架 | 维护方 | 支持的模型 | MMLU 实现成熟度 | 特色功能 |
|------|--------|-----------|----------------|---------|
| **LM Eval Harness** | EleutherAI | 所有 (HF/API/vLLM) | ⭐⭐⭐⭐⭐ 最成熟 | 300+ 任务，格式标准化 |
| **HELM** | Stanford CRFM | 主要 API + HF | ⭐⭐⭐⭐ 标准化 | 多维度评估，透明报告 |
| **OpenCompass** | 上海AI Lab | 所有 | ⭐⭐⭐⭐⭐ 中文友好 | 70+ 基准，中英双语 |
| **UltraEval** | 清华 THUKEG | 主要 HF | ⭐⭐⭐ 轻量级 | 易扩展，支持自定义 |
| **lmms-eval** | EvalScope | 多模态 | ⭐⭐⭐ 新兴 | 支持图文多模态 |

## 总结

MMLU 是 AI 评估领域的**重要里程碑**，它首次提出用**多学科、多任务、多难度**体系来全面评估语言模型能力。在 2020-2023 年间，MMLU 准确率的快速提升清晰展现了 LLM 能力的指数级进展。然而，随着评估分数的饱和和对其局限性的认识加深，MMLU 正从"核心评测基准"转变为"基础基线评测"。

现代模型评估应当采用 **MMLU + MMLU-Pro + 推理 + 代码 + 对话 + 安全** 的多维评测体系，才能获得对模型能力的全面认识。MMLU 的历史贡献不可磨灭，但它已经完成了自己的使命——为之后的更高级评测铺平了道路。

---

## 参考文献

1. Hendrycks, D., et al. (2020). "Measuring Massive Multitask Language Understanding." *ICLR 2021*. [arXiv:2009.03300](https://arxiv.org/abs/2009.03300)
2. Gema, A. P., et al. (2024). "Are We Done with MMLU?" — MMLU 错误标注分析
3. Wang, Y., et al. (2024). "MMLU-Pro: A More Robust and Challenging Multi-Task Language Understanding Benchmark."
4. Huang, Y., et al. (2023). "C-Eval: A Multi-Level Multi-Discipline Chinese Evaluation Suite for Foundation Models." [arXiv:2305.08322](https://arxiv.org/abs/2305.08322)
5. Li, H., et al. (2023). "CMMLU: Measuring Massive Multitask Language Understanding in Chinese." [arXiv:2306.09212](https://arxiv.org/abs/2306.09212)
6. Liang, P., et al. (2022). "Holistic Evaluation of Language Models (HELM)." Stanford CRFM.
7. Srivastava, A., et al. (2022). "Beyond the Imitation Game: Quantifying and extrapolating the capabilities of language models (BIG-Bench)." *TMLR 2023*.
8. Gao, L., et al. (2023). "A Framework for Few-Shot Language Model Evaluation." — EleutherAI LM Evaluation Harness

