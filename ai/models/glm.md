---
title: "GLM 系列：从通用语言模型到Agent原生架构"
path: "ai/models/glm"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:36.710Z"
---
# GLM 系列：从通用语言模型到Agent原生架构

> 智谱AI（Z.AI）GLM 系列模型是代表中国AI前沿水平的语言模型家族，涵盖从千亿参数基座模型到开源对话模型的完整产品线。本文系统梳理 GLM 系列的架构演进、关键技术突破、核心模型特点及行业应用实践。

---

## 一、发展历程

GLM（General Language Model）模型家族的演进路径清晰地反映了中国AI从研究创新到工程落地的完整脉络。

### 1.1 时间线概览

| 时间 | 模型 | 关键突破 |
|------|------|---------|
| 2021.03 | GLM (原版) | 提出通用语言模型架构（Autoregressive Blank Infilling） |
| 2022.08 | GLM-130B | 130B稠密模型，中英双语，ICLR 2023 |
| 2023.03 | ChatGLM-6B | 首个开源双语对话模型，GitHub 41k+ Stars |
| 2023.06 | ChatGLM2-6B | 升级至32K上下文，推理速度提升42% |
| 2023.09 | CodeGeeX2 | 支持100+编程语言，VSCode/JetBrains插件 |
| 2023.10 | ChatGLM3-6B | 统一Agent/代码/对话三层架构 |
| 2024.06 | GLM-4 | 全面对标GPT-4，128K上下文，All Tools |
| 2024.08 | GLM-4-9B | 开源9B参数版本，MIT协议 |
| 2025.06 | GLM-4.5 | 355B MoE架构，Agent原生设计，ARC三合一 |
| 2025.08 | GLM-4.7 | 升级编码能力，推出Flash轻量化版本 |
| 2025.09 | CodeGeeX4 | 9B参数，SWE-Bench开源最优 |
| 2026.02 | GLM-5 | 744B MoE，DeepSeek Sparse Attention，MIT开源 |
| 2026.04 | GLM-5.1 | 进一步优化推理和Agent能力 |

### 1.2 从研究项目到商业生态

智谱AI源于清华大学知识工程实验室（KEG），其创始人兼CEO张鹏博士是中国最早一批从事大规模预训练模型研究的学者。GLM系列的发展可分为三个阶段：

- **学术探索期（2021-2022）**：以GLM-130B为代表，聚焦基础架构创新，在ICLR、ACL等顶会发表研究成果
- **开源影响期（2023）**：ChatGLM-6B开源引爆社区，成为2023年中国最具影响力的开源大模型
- **商业化成熟期（2024-至今）**：通过智谱AI开放平台（bigmodel.cn）和Z.AI平台（z.ai）提供API服务，构建从API到企业私有部署的完整解决方案

---

## 二、核心架构创新

### 2.1 GLM 预训练框架

GLM架构（General Language Model）的核心理念是**统一自然语言理解和生成**。与GPT（仅解码器单向生成）和BERT（仅编码器双向理解）不同，GLM采用**自回归空白填充**（Autoregressive Blank Infilling）策略。

**核心原理**：
- 将输入文本中的一部分token随机mask掉（类似BERT的预训练任务）
- 但使用自回归方式逐token预测被mask的内容（类似GPT的生成方式）
- 通过2D位置编码区分"已知上下文"和"生成部分"的位置关系

数学上，对于输入序列 $x = (x_1, x_2, \dots, x_n)$，随机选择一组位置集合 $S$ 进行mask，模型需要最大化以下似然：

$$
\max_{\theta} \log p_{\theta}(x_S | x_{\setminus S}) = \sum_{t=1}^{|S|} \log p_{\theta}(x_{s_t} | x_{s_{<t}}, x_{\setminus S})
$$

其中 $x_S$ 是被mask的token，$x_{\setminus S}$ 是保留的上下文部分。这种设计使得一个模型同时具备双向理解和单向生成的能力。

### 2.2 2D位置编码

GLM引入了创新的**2D位置编码机制**：

- **第1维**：表示token在整个序列中的原始位置
- **第2维**：表示在mask片段内的相对位置

这种设计让模型既能理解全局上下文关系，又能感知生成片段内部的结构。这是与GPT单向注意力或T5的Span Corruption方法的本质区别。

### 2.3 MoE架构演进

从GLM-4.5开始，模型转向**混合专家（Mixture of Experts, MoE）**架构：

| 模型 | 总参数 | 激活参数 | 架构类型 | 层数 | 
|------|--------|---------|---------|------|
| GLM-130B | 130B | 130B | Dense | 70 |
| GLM-4 | ~200B | ~200B | Dense | 60+ |
| GLM-4.5 | 355B | 32B | MoE | 60+ |
| GLM-4.5-Air | 106B | 12B | MoE | 60+ |
| GLM-4.7 | 355B | 32B | MoE | 60+ |
| GLM-4.7-Flash | 30B | 3B | MoE | ~40 |
| **GLM-5** | **744B** | **40B** | **MoE + DS Sparse Attention** | **80+** |

MoE架构的核心优势在于**通过条件计算实现"大容量、低成本"**：每个token只激活一小部分专家（~10%参数），从而在推理时保持可控的计算开销，同时模型的总容量远大于稠密模型。

GLM-5在MoE基础上进一步集成了**DeepSeek Sparse Attention**，显著提升了长序列处理效率和推理质量。

### 2.4 混合推理模式（Hybrid Reasoning）

从GLM-4.5开始引入双模式推理：

- **Thinking Mode（思考模式）**：用于复杂推理、多步计划和工具调用场景，模型会进行深入的内部推理链
- **Non-Thinking Mode（非思考模式）**：用于简单问答和快速响应场景，直接生成结果

这种设计借鉴了人类"快思慢想"的双系统理论（Kahneman），让模型在不同场景下选择最优的推理策略。

---

## 三、主要模型详解

### 3.1 GLM-130B（2022-2023）

GLM-130B是GLM系列的第一个大规模模型，也是中国最早开源的千亿参数级模型。

**关键规格**：
- 参数：130B（稠密）
- 训练数据：4000亿token（中英双语）
- 上下文窗口：2048 tokens
- 训练硬件：96台NVIDIA DGX-A100（768张A100 GPU）
- 训练时间：约60天

**技术突破**：
- 提出INT8量化训练，大幅降低显存需求
- 实现稳定的超大模型训练，解决Loss Spike问题
- 在MMLU、LAMBADA等基准上接近GPT-3（175B）水平

GLM-130B被ICLR 2023接收，成为该会议历史上少数的大规模模型论文之一。

### 3.2 ChatGLM-6B（2023.03）

ChatGLM-6B是引爆中国开源AI社区的标志性模型，也是中国首个开源的双语对话模型。

**关键信息**：
- 参数：62亿（6B）
- 基于GLM架构，针对对话场景优化
- 支持INT4量化，最低只需6GB显存运行
- GitHub 41k+ Stars，2023年中国社区最热门开源大模型
- 2023年下载量超1000万次

**实践建议**：
- 单卡部署推荐：RTX 3090/4090（24GB显存可运行INT4量化的完整模型）
- 本地微调推荐使用P-Tuning v2，INT4量化下最低7GB显存即可启动
- CPU部署需额外安装OpenMP以获得并行加速

**局限与反思**：
- 模型规模较小，复杂推理能力有限
- 容易被误导和注入（Safety Alignment不足）
- 输出内容受概率随机性影响，不能保证准确性

### 3.3 ChatGLM2 / ChatGLM3（2023）

**ChatGLM2-6B**（2023.06）：
- 上下文长度从2K提升至32K（16倍提升）
- 推理速度提升42%，采用FlashAttention
- 在MMLU上的表现提升超过10个点

**ChatGLM3-6B**（2023.10）：
- 提出统一的三层架构：Agent + Code + Conversation
- 支持Function Call（工具调用），是当时少有的开源Agent能力
- 代码能力显著提升，在HumanEval上达到ChatGLM2的2倍

### 3.4 GLM-4 系列（2024）

GLM-4是智谱AI对标GPT-4的旗舰模型系列，核心版本包括：

- **GLM-4**：旗舰版本，全面对标GPT-4
- **GLM-4-Air**：轻量版本，降低推理成本
- **GLM-4-9B**：开源版本，MIT协议

**关键能力**：
| 评测维度 | GLM-4 | GPT-4 | GPT-4 Turbo (128K) | Claude 3 Opus |
|---------|-------|-------|-------------------|--------------|
| MMLU (EN) | 87.3% | 86.4% | 85.0% | 87.7% |
| MMLU (ZH) | 84.0% | - | 82.1% | 82.7% |
| GSM8K | 较高 | - | - | - |
| HumanEval | 较高 | - | - | - |
| IFEval | 接近 | - | 匹配 | - |
| 长上下文 (128K) | 匹配 | - | 匹配 | 匹配 |
| AlignBench (ZH) | 超越 | - | - | - |

**GLM-4 All Tools**：
- 统一工具调用能力：Web Browser、Python Interpreter、Text-to-Image、User-defined Functions
- 在AgentBench等任务上达到或超越GPT-4 All Tools水平
- 自主判断何时以及使用何种工具完成任务

**GLM-4-32B-0414（2025）**：
- 32B参数的优化版本
- 在代码生成、Function Calling、搜索问答、报告生成等方面表现优异
- Base版本在部分基准上可与GPT-4o、DeepSeek-V3-0324（671B）相媲美

### 3.5 GLM-4.5/4.6/4.7 系列（2025）

GLM-4.5标志着GLM系列从Dense架构向MoE架构的全面转型，提出**ARC（Agentic, Reasoning, Coding）**三位一体的设计理念。

**GLM-4.5 核心规格**：
- 355B总参数 / 32B激活参数（旗舰版）
- 106B总参数 / 12B激活参数（Air版）
- 训练数据：23T tokens
- 支持Thinking/Non-Thinking双模式
- MIT开源协议，可商用
- 原生Agent优化：工具调用、Web浏览、软件工程

**GLM-4.7 升级重点**：
- 编码能力大幅提升，成为"新的编码伙伴"
- 推出GLM-4.7-Flash（30B-A3B轻量版）
- Agent性能持续优化

**MLPerf表现**：
GLM-4.5在MLPerf Inference v5.0中，以基于MoE的离线推理方案，在NVIDIA H100 GPU上实现了开箱即用的高性能推理，展示了MoE架构在实际部署中的效率优势。

### 3.6 GLM-5（2026.02）

GLM-5是Z.AI自GLM-4.5以来首次架构升级，也是目前最强的开源权重模型。

**核心规格**：
- 744B总参数 / 40B激活参数
- 集成DeepSeek Sparse Attention
- 训练数据：28.5T tokens
- 上下文窗口：200K tokens
- 精度：原生BF16（需~1.5TB显存）
- 许可证：MIT

**评测表现**（Artificial Analysis）：

| 评测维度 | GLM-5 | GLM-4.7 | 差异 |
|---------|-------|---------|------|
| Intelligence Index | **50** | 42 | +8点 |
| Agentic Index | **63** | - | 开源最高 |
| AA-Omniscience | **-1** | -36 | +35点 |
| 幻觉率 | - | - | **-56%** |
| GDPval-AA ELO | **1412** | - | 仅次Claude Opus 4.6和GPT-5.2 |

**关键改进**：
1. **幻觉大幅降低**：通过更频繁地"拒答"（abstaining）实现，模型学会了对不确定问题不胡乱回答
2. **Agent性能跃升**：在模拟自动售货机经营一年的Vending Bench 2基准上，最终账户余额$4,432，接近Claude Opus 4.5
3. **Token效率提升**：比GLM-4.7减少35%的输出token量获得更高分数
4. **开源首次进入50分俱乐部**：成为首个在AI Intelligence Index v4.0上达到50+的开源权重模型

**产品兼容性**：
- Z.Chat（chat.z.ai）直接使用
- 通过Z.AI API或BigModel API调用
- 兼容Claude Code和OpenClaw
- 第三方API：Novita、GMI Cloud、DeepInfra（FP8精度）

### 3.7 GLM-5.1（2026近期）

最新版本在上线后继续优化，重点提升：
- 复杂推理链的稳定性
- 多轮Agent任务的一致性
- 边缘场景的处理能力

### 3.8 CodeGeeX 系列

CodeGeeX是智谱AI推出的代码生成模型系列：

| 版本 | 发布 | 参数 | 特点 |
|------|------|------|------|
| CodeGeeX | 2022 | 13B | 100+语言，VSCode插件 |
| CodeGeeX2 | 2023 | 6B+ | 基于ChatGLM2，推理加速 |
| CodeGeeX3 | 2024 | 基于GLM-4 | 代码理解显著提升 |
| CodeGeeX4 | 2025 | 9B | SWE-Bench开源最优 |

**CodeGeeX4-9B**（2025）：
- 在SWE-Bench Verified上达到开源模型最优水平
- 支持VSCode和JetBrains IDE插件
- 累计生成超过10亿行代码
- 可作为Claude Code、Roo Code的底层模型

> **Hugo实践笔记**：CodeGeeX插件的VSCode体验与GitHub Copilot相比，在中文注释场景下表现更好（更理解中文语义），但在复杂重构场景下Car建议质量仍有差距。可将其作为"中国场景增强"的Copilot补充方案，而非完全替代。

### 3.9 多模态模型家族

智谱AI在多模态方向也有完整布局：

- **CogView**：文本到图像生成系列
- **CogVideo**：文本到视频生成
- **VisualGLM-6B**：图像理解对话模型
- **CogVLM**：视觉-语言基础模型

这些模型与GLM语言模型共享底层架构，实现了跨模态的语义理解和生成。

---

## 四、训练方法论

### 4.1 预训练数据

GLM系列的数据策略具有清晰的演进脉络：

| 版本 | 数据量 | 数据构成 | 数据质量方法 |
|------|--------|---------|------------|
| GLM-130B | 0.4T tokens | 中英双语 | 基本过滤+去重 |
| GLM-4 | 10T+ tokens | 中英+24种语言 | 来源筛选+目标混合 |
| GLM-4.5 | 23T tokens | 多样化和均衡 | 按源质量评分+语义去重 |
| GLM-5 | 28.5T tokens | Web+Code+STEM | 专用分类器提取信号+阶段性混合 |

**数据质量演进**：
- 早期（GLM-130B）：粗粒度过滤，依靠规模和多样性
- 中期（GLM-4）：引入来源级质量评分，人工+自动混合筛选
- 近期（GLM-4.5+）：语义级去重（处理模板类近似重复）、领域感知的混合比例
- 最新（GLM-5）：专用分类器从噪声web数据中提取高质量信号，Code和STEM数据比例提升

### 4.2 训练流程

GLM-4.5/5系列采用**多阶段课程学习**（Multi-stage Curriculum）策略：

1. **Pre-training（预训练）**：大规模语料的基础语言建模
2. **Mid-training（中期训练）**：领域专业化（代码、数学、科学）
3. **Post-training（后训练）**：
   - SFT（监督微调）：指令遵循和人类偏好对齐
   - RL（强化学习）：使用PPO或GRPO算法优化
   - Expert Iteration/Distillation：专家迭代和数据蒸馏

### 4.3 对齐技术

GLM系列在RLHF（基于人类反馈的强化学习）基础上，发展了一系列特色对齐技术：

- **多轮奖励建模**：不仅评估单轮回答质量，还评估对话累积效果
- **分层对齐**：安全性对齐优先，能力对齐次之
- **幻觉抑制专项**：GLM-5通过训练模型"拒答"机制，将幻觉率降低56%
- **AlignBench驱动**：自研中文对齐评测基准，确保中文场景下的输出质量

---

## 五、API与部署方案

### 5.1 开放平台

智谱AI提供多个接入渠道：

| 平台 | 地址 | 特点 |
|------|------|------|
| Z.AI (国际) | api.z.ai | OpenAI兼容API，支持GLM-5/4.5/4.7 |
| BigModel (国内) | bigmodel.cn | 中文优化，GLM-4系列 |
| HuggingFace | huggingface.co/zai-org | 开源模型权重 |
| ModelScope | modelscope.cn | 中文社区 |

### 5.2 API调用示例

**Python SDK (Z.AI)**：

```python
from zai import ZaiClient

client = ZaiClient(api_key="your-api-key")

response = client.chat.completions.create(
    model="glm-5",
    messages=[
        {"role": "user", "content": "请解释GLM架构的核心创新"}
    ],
    thinking={"type": "enabled"},
    max_tokens=4096,
    temperature=0.6
)

print(response.choices[0].message.content)
```

**OpenAI兼容API (BigModel)**：

```python
from openai import OpenAI

client = OpenAI(
    api_key="your-api-key",
    base_url="https://open.bigmodel.cn/api/paas/v4"
)

response = client.chat.completions.create(
    model="glm-4",
    messages=[
        {"role": "user", "content": "介绍GLM-4的核心能力"}
    ]
)
```

> **Hugo实践笔记**：Z.AI API（z.ai）的OpenAI兼容性较好，可以直接替换代码中的 `base_url` 使用。GLM-5的 `thinking` 模式在复杂逻辑推理场景下效果明显，但对简单问答会引入不必要的延迟，建议根据场景灵活选择模式。

### 5.3 本地部署方案

| 模型 | 最低显存 | 推荐硬件 | 精度 |
|------|---------|---------|------|
| ChatGLM-6B | 6GB | RTX 3090 | INT4 |
| GLM-4-9B | 8GB | RTX 4090 | INT4 |
| GLM-4-9B | 18GB | RTX 4090 | BF16 |
| GLM-4.5-Air | 24GB | A100 40G | FP8 |
| GLM-4.5-Air | ~64GB | 2x A100 | BF16 |
| GLM-4.5 | ~180GB | 8x A100 | FP8 |
| GLM-5 | ~1.5TB | 多节点 | BF16 |

**框架支持**：
- Hugging Face Transformers（标准集成）
- vLLM（高性能推理框架）
- Ollama（本地快速体验，社区支持）
- SGLang（结构化生成）

> **Hugo实践笔记**：在实际项目中使用过ChatGLM-6B的P-Tuning v2微调（英伟达T4显卡），在中文客服场景下效果提升明显。但需要注意的是，小模型（6B级）在处理多轮对话和长文本时会出现"遗忘"现象，生产环境建议使用GLM-4-9B以上级别。

---

## 六、Agent能力深度分析

### 6.1 All Tools 架构

GLM-4 All Tools引入的**统一工具调用框架**是GLM系列Agent能力的里程碑：

```
用户输入
    ↓
[意图理解模块] → 判断是否需要使用工具
    ↓                     ↓
  生成回答          [工具选择器]
                     ↓
                ├── Web Browser（网页浏览/搜索）
                ├── Python Interpreter（代码执行）
                ├── Image Generation（文生图）
                └── User-defined Functions（自定义函数）
                     ↓
                [工具执行结果]
                     ↓
                [结果融合模块]
                     ↓
                  生成最终回答
```

### 6.2 GLM-4.5/5 的Agent原生设计

从GLM-4.5开始，Agent能力不再是"附加功能"，而是**模型设计的核心出发点**：

- **前瞻性规划**：GLM-5在Vending Bench 2中展示了一年期经营规划能力
- **自修正机制**：当工具执行结果与预期不符时，自动调整策略
- **多工具协同**：支持浏览器+代码+图像生成的复合任务编排
- **状态持久化**：跨多次工具调用的状态管理

### 6.3 与竞品对比

| 能力维度 | GLM-5 | GPT-5 | Claude Opus 4 | DeepSeek V3 |
|---------|-------|-------|---------------|------------|
| 基本问答 | 优 | 优 | 优 | 优 |
| 复杂推理 (Thinking) | 优 | 优★ | 优★ | 优 |
| 代码生成 | 优 | 优★ | 优★ | 优 |
| 多模态输入 | 文本仅 | 全模态 | 全模态 | 文本仅 |
| Agent (Tool Use) | 优★ | 优 | 优★ | 良 |
| 长上下文 (200K) | 优 | 优 | 优★ | 优 |
| 中文能力 | 优★ | 良 | 良 | 优 |
| 幻觉率 | 低★ | 低 | 极低★ | 中 |
| 开源 | ✅ MIT | ❌ | ❌ | ✅ |
| 部署成本 | 高(1.5TB) | - | - | 中(F8) |

（★表示该维度有明显优势）

---

## 七、应用场景与最佳实践

### 7.1 适用场景

**GLM-5 最强场景**：
- **Agentic Coding**：自主代码生成和重构，兼容Claude Code/Roo Code
- **企业RAG**：基于200K长上下文的深度文档分析
- **结构化文档生成**：从原始数据生成符合格式规范的报告
- **长期多步规划**：需要多轮推理和工具调用的复杂任务

**GLM-4.5 推荐场景**：
- 前端开发：Web应用构建
- 软件工程全流程：需求→编码→测试
- 工具调用密集场景：搜索→执行→融合

**GLM-4-9B 适合场景**：
- 本地部署的中文对话应用
- 企业私有化部署（数据安全敏感场景）
- 基于P-Tuning的低成本垂直领域微调

**CodeGeeX**：
- VSCode/JetBrains IDE内的代码补全和生成
- 中文开发团队（对中文注释和需求理解更好）

### 7.2 场景限制与注意事项

- **多模态输入受限**：GLM-5仅支持文本输入输出，不支持图像/视频理解（相比之下Kimi K2.5支持图像输入）
- **部署成本高**：BF16精度下GLM-5需要约1.5TB显存，多数场景建议通过API使用
- **复杂推理稳定性和幻觉抑制仍在追赶**：虽然GLM-5已经大幅降低幻觉率，但在代码推理和数学验证场景下，与Claude Opus仍有差距
- **国际生态兼容性**：部分第三方框架对GLM系列的集成不如主流模型（如Llama）完善

### 7.3 Prompt建议

**Thinking模式启用条件**：
- 多步推理：数学题、逻辑推理、规划类问题
- 代码调试：需要分析错误原因并修复
- 文档分析：长文本的理解和总结

**Non-Thinking模式适用**：
- 简单问答：事实性问题
- 文本翻译、改写
- 快速内容生成

**Agent场景最佳实践**：
```python
# Agent任务建议的message结构
messages = [
    {"role": "system", "content": "你是一个精通数据分析的助手。你可以使用Python来处理数据，使用浏览器来搜索信息。"},
    {"role": "user", "content": "请分析2025年Q4中国AI市场的趋势数据，生成一份PDF报告"}
]
# 设置thinking=true启用推理模式
```

---

## 八、生态与社区

### 8.1 开源生态

智谱AI是当前中国开源力度最大的大模型公司之一：

- **GitHub组织**：zai-org（原THUDM）
- **主要开源项目**：GLM-5、GLM-4.5、GLM-4-9B、ChatGLM-6B、CodeGeeX、CogVideo、CogView
- **许可证**：大部分采用MIT开源协议，允许商业使用
- **Hugging Face**：所有主要模型均发布并持续维护

ChatGLM-6B的GitHub突破41k Stars，是2023年中国社区最受欢迎的开源大模型项目，开创了中国开源大模型社区的先河。

### 8.2 商业生态

- **API服务**：通过Z.AI（国际）和BigModel（国内）提供
- **企业服务**：智谱AI提供企业级部署、微调、定制化服务
- **行业解决方案**：金融、医疗、教育、法律等行业的大模型解决方案
- **合作生态**：与华为昇腾、NVIDIA等硬件厂商深度合作，支持国产芯片部署

### 8.3 行业影响力

智谱AI在中国AI产业中的地位：
- 国内最早一批推出大模型API服务的公司
- 在学术影响力（论文被引数）方面领先同行
- 在政府、金融、教育等行业的项目落地经验丰富
- 是中国AI大模型"五虎"之一（智谱AI、百度、阿里、字节、月之暗面）

---

## 九、技术哲学与设计理念

GLM系列的技术演进体现了几个核心设计哲学：

1. **统一而非分工**：从GLM架构开始就追求用单一模型统一理解和生成，而非像ChatGPT早期方案那样依赖多个专家的Pipeline
2. **自底向上的开放**：坚持核心模型开源，降低AI技术的准入门槛
3. **Agent原生架构**：GLM-4.5/5系列将Agent能力从"附加功能"提升为核心设计目标，反映了对AI发展方向的前瞻判断
4. **中文优先**：始终以中文场景为首要优化目标，在AlignBench等中文基准上持续领先

---

## 十、未来展望

GLM系列的发展方向预示着中国开源大模型的演进趋势：

1. **模型规模持续增长**：GLM-5已达到744B参数级别，未来可能突破万亿参数
2. **Agent能力深化**：从"工具调用"走向"自主决策"，更多工业级Agent应用
3. **多模态融合**：目前已覆盖文本+图像+视频，未来将实现更强的跨模态理解和生成
4. **端侧部署**：GLM-4.7-Flash（30B-A3B）代表了对边缘设备部署的探索
5. **推理增强**：GLM-Z1系列（rumination能力）展示了向深度推理方向的拓展
6. **生态开放**：持续开源，兼容主流框架，降低使用门槛

---

## 参考资源

- [GLM-130B: An Open Bilingual Pre-trained Model (arXiv)](https://arxiv.org/abs/2210.02414)
- [ChatGLM: A Family of Large Language Models from GLM-130B to GLM-4 All Tools (arXiv)](https://arxiv.org/abs/2406.12793)
- [GLM-4.5: Agentic, Reasoning, and Coding Foundation Models (arXiv)](https://arxiv.org/abs/2508.06471)
- [GLM-5 Technical Report (arXiv)](https://arxiv.org/abs/2602.15763)
- [Z.AI 开发者文档](https://docs.z.ai/)
- [BigModel 智谱AI开放平台](https://bigmodel.cn/)
- [GitHub: zai-org](https://github.com/zai-org)
- [HuggingFace: zai-org](https://huggingface.co/zai-org)
- [Artificial Analysis: GLM-5 评测](https://artificialanalysis.ai/articles/glm-5-everything-you-need-to-know)

---

> 此页面为 [AI 知识体系](/ai/index) 的一部分，内容持续更新中。

