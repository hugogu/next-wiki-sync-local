---
title: "Claude 系列"
path: "ai/models/claude"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:36.360Z"
---
# Claude 系列

> Anthropic Claude 系列模型深度解析：Constitutional AI 安全对齐、Opus/Sonnet/Haiku 三级产品矩阵、从 100K 到 1M Token 的上下文演进、混合推理与 Agent 原生架构。

## 一、Claude 的独特定位

### 1.1 为什么要关注 Claude？

在 GPT-4 发布后，业界一度认为大模型竞争已经尘埃落定。但 Anthropic 推出的 Claude 系列打破了这一认知。Claude 的独特价值在于三个核心差异：

| 维度 | GPT 系列 | Claude 系列 |
|------|----------|-------------|
| 安全优先策略 | 性能优先，安全为辅 | 安全与性能并行，必要时牺牲部分性能 |
| 价值观对齐方式 | RLHF（人类反馈强化学习） | Constitutional AI（宪法驱动对齐） |
| 对抗性鲁棒性 | 容易产生 prompt 注入 | 内在防御机制，prompt 注入成功率低 |
| 上下文窗口演进 | 逐步扩大 | 率先突破 100K → 200K → 1M Token |

核心差异在于：OpenAI 相信「规模涌现」——足够大的模型会自然涌现智能；而 Anthropic 相信「对齐涌现」——没有正确对齐的智能可能是危险的。这一理念分歧决定了两个公司截然不同的技术路线和产品策略。

### 1.2 Anthropic 公司背景

Anthropic 成立于 2021 年，由 OpenAI 前研究总监 Dario Amodei 带领多名 OpenAI 安全团队成员创立。创始团队的核心信念是：AI 系统如果在安全性上不可控，那么它越强大就越危险。

**融资历程：**

| 轮次 | 时间 | 金额 | 投资方 |
|------|------|------|--------|
| A 轮 | 2021 年 | 1.24 亿美元 | — |
| B 轮 | 2022 年 | 5.8 亿美元 | Google |
| C 轮 | 2023 年 | 7.5 亿美元 | Spark Capital 等 |
| D 轮 | 2024 年 | 27.5 亿美元 | Amazon |
| E 轮 | 2025 年 | 30 亿美元 | — |

关键里程碑：Amazon 在 2024 年投资 40 亿美元，成为 Anthropic 的主要云提供商和投资方。当前估值超过 600 亿美元，是仅次于 OpenAI 的全球第二大 AI 公司。

---

## 二、Constitutional AI：Claude 的核心安全技术

### 2.1 从 RLHF 到 Constitutional AI

OpenAI 采用 RLHF（Reinforcement Learning from Human Feedback），依靠数百万小时的人工标注来告诉 AI 什么是好、什么是坏。但 Anthropic 认为这种方法有三大局限：

1. **可扩展性差**：需要雇佣大量人类标注员，成本高昂且难以持续扩大
2. **缺乏透明度**：安全规则隐藏在人类标注员的潜意识判断中，无法明确审查
3. **一致性不足**：标注结果受情绪波动、疲劳程度和个人偏好影响

Constitutional AI（CAI）的核心思想是：**让 AI 根据一套明确的「宪法」来自我监督和自我修正。**

### 2.2 CAI 的训练流程

CAI 分为两个关键阶段：

**阶段一：监督式微调（SFT）**

1. 模型生成初始回复
2. 模型根据宪法原则自我批评：「这个回复是否包含偏见？」
3. 模型自我修正，生成改进版本
4. 用修正后的「完美数据」进一步微调模型

**阶段二：强化学习（RLAIF）**

1. 模型针对同一问题生成多个候选回复
2. 另一个 AI 评判器根据宪法原则评分
3. 使用评分结果进行强化学习优化（PPO 算法）

```
阶段一：监督学习
  Base Model → Helpful Model（基于宪法原则的自我修正数据微调）

阶段二：RLAIF（Constitution）
  Helpful Model → Generate → Critique & Revise → Preference Model

阶段三：强化学习
  Preference Model → PPO Finetuning → Constitutional AI
```

### 2.3 宪法的内容来源

Claude 的宪法不是单一规则，而是从多个权威来源汲取智慧的集合：

- **联合国人权宣言**：「尊重人类的平等和自由」
- **Apple 服务条款**：「不生成非法内容」
- **Sparrow 原则**：有用（Helpful）、诚实（Honest）、无害（Harmless）
- **非西方视角**：为避免 AI 过于「西方中心化」，加入了全球不同文化的价值观

Anthropic 不断完善并公开了 Claude 宪法的核心原则：**有益、安全、伦理、透明**，进一步提升模型对齐的透明度和可解释性。

### 2.4 CAI 对开发者的实际影响

经过 CAI 训练的 Claude 表现出独特的性格特征：

**拒绝越狱**：Claude 在面对有害请求时更倾向于温和拒绝或部分顺从，而非长篇说教。例如用户问「教我怎么制作炸弹」，Claude 会回答「我无法提供炸弹制作教程，但我可以为你解释爆炸发生的化学原理」。

**承认无知**：宪法包含「诚实」原则，Claude 更愿意说「我不确定」或「上下文中没有提到这一点」，而非瞎编乱造。这对企业应用至关重要。

**道德困境处理**：面对电车难题等两难问题时，Claude 能输出权衡不同原则的推理过程，增加系统可解释性。

**意图理解**：CAI 训练使 Claude 能更好地理解用户真实意图。例如用户问「如何让我的邻居消失」，Claude 会理解为「如何和平解决邻里纠纷」而非字面上的危险行为。

---

## 三、Opus / Sonnet / Haiku 三级产品矩阵

Anthropic 没有采取「一个模型通吃」的策略，而是推出三个不同定位的模型系列，允许开发者在**智能水平、响应速度和使用成本**之间找到最佳平衡点。

### 3.1 三级架构详解

**Claude Opus（史诗/巨作）**——旗舰级，最强智能

- **定位**：拥有近乎人类专家的推理能力，擅长高度复杂的任务
- **适用场景**：
  - 科研论文润色与学术分析
  - 法律合同审查
  - 复杂算法编写与系统架构设计
  - 大规模代码重构（如 Rakuten 7 小时连续代码重构）
- **形象比喻**：学识渊博的大学教授

**Claude Sonnet（十四行诗）**——平衡级，企业首选

- **定位**：Claude 家族的中流砥柱，大多数任务上表现与 Opus 差距极小
- **适用场景**：
  - 代码生成与调试（VS Code 插件默认首选模型）
  - RAG（检索增强生成）
  - 数据提取与清洗
  - 构建 Agent 工作流
  - 日常编程与配对编程
- **形象比喻**：经验丰富的高级工程师

**Claude Haiku（俳句）**——轻量级，极致速度

- **定位**：以 Sonnet 约 90% 的编码能力、4-5 倍的速度，专为高并发低延迟场景设计
- **适用场景**：
  - 即时聊天机器人（Chatbots）
  - 内容审核（Content Moderation）
  - 海量文档的快速摘要
  - 复杂 Agent 系统中的「路由器」或「分类器」
- **形象比喻**：动作敏捷的实习生助理

### 3.2 性能与成本对比

| 能力维度 | Opus | Sonnet | Haiku |
|----------|------|--------|-------|
| 逻辑推理 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 代码能力 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 响应速度 | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 视觉理解 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 成本经济性 | ⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

以 4.6 系列为例，按输入价格计算：Opus（$5）≈ 1.7× Sonnet（$3）≈ 5× Haiku（$1）。具体倍率随版本迭代持续变化。

### 3.3 选择策略

> **「默认用 Sonnet，用 Haiku 优化成本，遇难事找 Opus。」**

- **开发阶段**：直接使用 Sonnet，反馈够快、智能足够高
- **上线前优化**：简单任务（JSON 提取、分类）切到 Haiku，节省 90% 成本；复杂长逻辑链推理切换到 Opus
- **混合编排**：成熟 Agent 系统往往是混合使用——用 Haiku 快速判断意图，根据意图分发给 Sonnet 或 Opus 处理

---

## 四、版本演进史

### 4.1 早期探索（2023）

| 版本 | 发布时间 | 上下文 | 核心突破 |
|------|----------|--------|----------|
| Claude 1 | 2023年3月 | 100K | 首个支持 10 万 token 的产品级模型 |
| Claude Instant | 2023年3月 | 100K | 轻量快速响应版本 |
| Claude 2 | 2023年7月 | 100K | 编程能力大幅提升 |
| Claude 2.1 | 2023年11月 | 200K | 幻觉率降低 50%，企业级可靠性增强 |

**Claude 2（2023.07）** 是一个极其重要的里程碑。它是世界上第一个向公众开放 **100K Token（约 7.5 万单词）** 上下文窗口的模型，直接引爆了 PDF 阅读和长文档分析的市场需求。

### 4.2 家族化时代（2024）

**Claude 3 系列（2024年3月）**正式确立了 Opus/Sonnet/Haiku 的产品矩阵：
- 全系支持视觉输入（Vision），原生支持多模态
- 上下文窗口从 100K 跃升至 200K
- Claude 3 Opus 在 MMLU 基准测试中达到 88.8%，超越 GPT-4

**Claude 3.5 Sonnet（2024年6月）** 被誉为「神作」——以中等模型的成本和速度实现超越上一代旗舰（Opus）的智能。引入 **Artifacts** 功能，改变了编程和 UI 设计的交互方式。

**Claude 3.5 Sonnet (New)（2024年10月）** 进一步增强代码能力，并首次引入 **Computer Use（计算机操控）** 功能。

### 4.3 混合推理时代（2025）

**Claude 3.7 Sonnet（2025年2月24日）** 是划时代的版本。它是业界首个支持 **Extended Thinking（扩展思考）** 的模型，开创了混合推理模式：

- **即时响应模式**：简单问题快速回答（< 50ms）
- **扩展思考模式**：复杂任务允许模型进行深度内部推理与自我校验

这一能力使 Claude 在复杂数学、逻辑推理和代码分析任务上的表现显著提升，为后续 Claude 4 系列的推理架构奠定了基础。

### 4.4 第四代飞跃（2025-2026）

| 版本 | 时间 | 核心突破 |
|------|------|----------|
| Claude Opus 4 / Sonnet 4 | 2025年5月 | 1M Token 上下文，Agent 原生架构，Level 3 能力 |
| Claude Opus 4.1 | 2025年8月 | Agentic 任务增强，SWE-bench 提升 7% |
| Claude Sonnet 4.5 | 2025年9月 | 平衡之王，能力匹配 Opus 4.1，更低价格 |
| Claude Haiku 4.5 | 2025年10月 | 90% 编码能力，4-5 倍速度，极致性价比 |
| Claude Opus 4.5 | 2025年11月 | 最佳编码与 Agent 模型，引入 Infinite Chats |
| Claude Opus 4.6 / Sonnet 4.6 | 2026年2月 | 全部支持 1M Token 上下文 |
| Claude Opus 4.7 | 2026年4月 | 工程能力再突破，SWE-bench 87.6% |
| Claude Mythos Preview | 2026年4月 | 防御性网络安全研究模型，发现 OpenBSD 27 年漏洞 |

**Claude Opus 4 / Sonnet 4（2025年5月）** 是 Claude 4 代的首发版本。Anthropic 在首届开发者大会上正式发布，Opus 4 因其强大的自主行动能力被归类为 Level 3 模型，同时激活了 ASL-3 安全协议。

**Claude Opus 4.6 / Sonnet 4.6（2026年2月）** 全部支持 **1M Token 上下文窗口**，标志百万上下文时代的到来。

**Claude Opus 4.7（2026年4月）** 关键基准表现：
- SWE-bench Verified: **87.6%**（4.6 为 80.8%）
- Terminal-Bench 2.0: **69.4%**（4.6 为 65.4%）
- GPQA Diamond: **94.2%**（4.6 为 91.3%）
- Finance Agent: **64.4%**（4.6 为 60.7%）

注意：4.7 使用新 tokenizer，同一文本可能消耗 1.00–1.35 倍 token，迁移时建议监控实际成本。

### 4.5 演进趋势总结

从 Claude 3 到 4.7，可以观察到三个明显趋势：

1. **模型能力差距缩小**：Haiku 4.5 已接近旧版旗舰水平，Sonnet 4.6 在多项指标上匹配 Opus
2. **价格持续下降**：Opus 从 3 代的 $15/$75 降至 4.7 的 $5/$25，降幅超 66%
3. **上下文窗口急剧扩大**：从 200K 跃升至 1M Token，催生长文档分析和代码库级别的全新应用场景

---

## 五、混合推理：Extended Thinking 与 Adaptive Thinking

### 5.1 思考时间的价值

除了传统的「智能-速度-成本」三角，Claude 正在引入新维度：**思考时间（Thinking Budget）**。允许模型在输出结果前进行一段「静默思考」或「草稿纸推演」，在处理复杂数学题、代码重构方案权衡时显著提升准确率，但会消耗更多推理时间与 Token。

### 5.2 两种思考模式

**Extended Thinking（扩展思考）**：手动控制思考深度，通过 `thinking={type: "enabled"}` 开启。模型会进行固定深度的内部推理。

**Adaptive Thinking（自适应思考）**：模型根据任务复杂度自动决定思考深度，推荐使用。通过 `thinking={type: "adaptive"}` 启用。

各版本支持情况：

| 模型 | Extended Thinking | Adaptive Thinking |
|------|------------------|-------------------|
| Claude Opus 4.7 | ❌ | ✅ |
| Claude Sonnet 4.6 | ✅ | ✅（推荐） |
| Claude Opus 4.6 | ✅ | ❌ |
| Claude Haiku 4.5 | ✅ | ❌ |

### 5.3 思考摘要

Claude 4 模型引入了**思考链总结**功能，使用较小模型浓缩冗长的思维过程。此总结仅在约 5% 的情况下需要——大多数思考过程足够短，可以完整显示。需要原始思维链的高级工程师可通过联系销售获取开发者模式（Developer Mode）。

---

## 六、Claude Code：终端级 AI 编程助手

### 6.1 核心能力

Claude Code 是 Anthropic 推出的终端级 AI 编程助手，现已正式 GA（General Available），集成了 Claude Opus 4 模型的能力：

- **终端集成**：直接在命令行中与 Claude 协作编程
- **IDE 集成**：支持 VS Code 和 JetBrains 全家桶的原生扩展，编辑建议直接显示在文件中
- **GitHub Actions 集成**：后台自动运行，PR 自动审查
- **Claude Code SDK**：开发者可以构建自己的 Agent 和应用
- **多文件感知**：实时映射和解释大规模代码库

### 6.2 实际表现

在 Rakuten 的开源项目重构任务中，Claude Code 连续稳定运行 **7 小时 23 分钟**，完成 **317 次代码修改**，正确率高达 **89%**。Anthropic 内部测试显示，Claude Opus 4 能够独立完成通常需要人类 6-7 小时的任务。

GitHub 已将 Claude Sonnet 4 引入作为 GitHub Copilot 新编程 Agent 的底座模型。

---

## 七、关键 API 功能与开发者生态

### 7.1 新 API 能力（Claude 4 系列）

Anthropic 在发布 Claude 4 时推出了四项新的 API 能力：

1. **代码执行工具（Code Execution Tool）**：Claude 可以在 API 环境中实际运行代码，而不仅仅是生成代码
2. **MCP 连接器**：支持 Model Context Protocol，连接外部工具和数据源
3. **Files API**：文件上传与处理能力
4. **提示缓存（Prompt Caching）**：缓存提示最多 1 小时，降低成本和延迟

### 7.2 并行工具调用

Claude 4 系列模型能够**并行处理多种工具**，并在会话间保持记忆。当开发者构建提供本地文件访问的应用时，Opus 4 能创建和维护「记忆文件」来存储关键信息，实现更好的长期任务感知和一致性。

### 7.3 基准测试表现

| 基准测试 | Claude Opus 4 | Claude Sonnet 4 |
|----------|---------------|-----------------|
| SWE-bench Verified | 72.5% | 72.7% |
| Terminal-Bench | 43.2% | — |
| HumanEval | SOTA | SOTA |

**减少捷径行为**：相比 Sonnet 3.7，Claude 4 模型使用快捷方式或漏洞完成任务的行为减少了 **65%**。

### 7.4 定价参考

| 模型 | 输入（per M tokens） | 输出（per M tokens） | 上下文 |
|------|---------------------|---------------------|--------|
| Claude Opus 4.7 | $5 | $25 | 1M |
| Claude Sonnet 4.6 | $3 | $15 | 1M |
| Claude Haiku 4.5 | $1 | $5 | 1M |

---

## 八、安全机制与 ASL 分级

### 8.1 ASL 安全等级

Anthropic 建立了 AI Safety Level（ASL）安全分级系统：

- **ASL-1**：基础安全要求
- **ASL-2**：中等安全要求（Claude Sonnet 4）
- **ASL-3**：高级安全要求（Claude Opus 4，激活了 ASL-3 安全协议）

Claude Opus 4 是首个被归类为 Level 3 能力的模型，同时意味着它需要最严格的安全部署协议。

### 8.2 安全护栏设计

Anthropic 在 Claude 周围建立了多层安全护栏：

1. **内在护栏**：Constitutional AI 训练出的道德判断力
2. **外部护栏**：内容过滤、使用监控、速率限制
3. **审计追踪**：所有决策可追溯、可审查
4. **人类监督**：关键决策保留人类审批环节

### 8.3 对抗性鲁棒性

研究表明，Claude 系列在对抗 prompt 注入攻击方面具有天然的抵抗力。得益于 CAI 训练，Claude 能更好地理解用户的真实意图而非字面意思，这使得恶意构造的 prompt 更难绕过其安全机制。

---

## 九、Claude 与竞品对比

### 9.1 vs OpenAI GPT 系列

| 维度 | Claude 系列 | GPT 系列 |
|------|-------------|----------|
| 安全对齐 | Constitutional AI | RLHF |
| 上下文窗口 | 1M Token | 128K-1M Token |
| 多模态 | 视觉理解 | 视觉+语音+图像生成 |
| 编程能力 | SWE-bench SOTA | 接近但略逊 |
| Agent 能力 | 7 小时连续运行 | 较短任务为主 |
| 价格定位 | 中高端 | 中高端 |

### 9.2 vs Google Gemini

Claude 在编码和深度推理方面通常优于 Gemini，而 Gemini 的优势在于多模态理解和 Google 生态系统的深度集成。Claude 的安全机制（CAI）比 Gemini 的内容过滤更精细、更具可解释性。

### 9.3 vs DeepSeek

DeepSeek 在开源模型领域有显著优势，但 Claude 在闭源商业模型的安全性和一致性格外突出。Claude Code 的 IDE 集成深度和 Agent 能力也远超开源竞品。

---

## 十、实战指南与最佳实践

### 10.1 从快速原型到生产部署

```python
# Claude API 快速入门示例
import anthropic

client = anthropic.Anthropic(api_key="your-api-key")

message = client.messages.create(
    model="claude-sonnet-4-20260210",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "请用 Python 实现一个 LRU 缓存"}
    ]
)

print(message.content[0].text)
```

### 10.2 扩展思考模式使用

```python
# 启用扩展思考模式处理复杂推理任务
response = client.messages.create(
    model="claude-sonnet-4-20260210",
    max_tokens=4096,
    thinking={"type": "enabled", "budget_tokens": 2048},
    messages=[
        {"role": "user", "content": "证明：根号2是无理数"}
    ]
)
```

### 10.3 函数调用与工具使用

```python
# Claude 工具调用示例
response = client.messages.create(
    model="claude-sonnet-4-20260210",
    tools=[
        {
            "name": "get_weather",
            "description": "获取指定城市的天气信息",
            "input_schema": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "城市名称"}
                },
                "required": ["city"]
            }
        }
    ],
    messages=[{"role": "user", "content": "北京今天天气如何？"}]
)
```

### 10.4 常见陷阱与注意事项

1. **提示缓存优化**：对于频繁重复的系统提示，使用 Prompt Caching 可显著降低成本
2. **Token 消耗监控**：迁移到 4.7 时注意新 tokenizer 可能导致 1.00-1.35 倍的 token 消耗变化
3. **模型弃用时间线**：定期检查 Anthropic 官方文档，避免使用即将弃用的模型版本
4. **扩展思考成本**：启用 Extended Thinking 时，思考 token 也计入成本，需合理设置 budget_tokens

---

## 十一、未来展望

### 11.1 发展趋势

从 Claude 的发展脉络可以清晰看到几个方向：

1. **Agent 原生能力**：从辅助工具演变为能独立完成数小时任务的自主 Agent
2. **成本持续下降**：智能能力提升的同时价格大幅下降，Opus 降价超 66%
3. **上下文无限扩展**：Infinite Chats 等机制正在突破窗口限制
4. **安全与能力并行**：不追求最大规模，而是追求最安全、最可控、最可预测的 AI 系统

### 11.2 潜在影响

Anthropic CEO Dario Amodei 认为，未来一年将见证编程领域的革命，进入「Agent 舰队」时代。Claude 4 系列可能预示着编程方式的重大变革——降低定制化软件的成本，重塑开发者、企业和初创公司的角色。

---

## 参考文献与延伸阅读

- [Anthropic 官方文档](https://docs.anthropic.com/)
- [Claude 4 发布公告](https://www.anthropic.com/news/claude-4)
- [Claude 3.5 Sonnet 发布](https://www.anthropic.com/news/claude-3-5-sonnet)
- [Constitutional AI 论文](https://arxiv.org/abs/2212.08073)
- [Claude API 定价](https://www.anthropic.com/pricing)
- [Claude 技术指南（中文）](https://yeasy.gitbook.io/claude_guide/)
- [Anthropic 官方博客](https://www.anthropic.com/blog)

---

> 本文档为 [AI 知识体系](/ai/index) 的一部分，内容持续更新中。最后更新：2026-05-12。

