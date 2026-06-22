---
title: "SWE-bench：软件工程基准测试"
path: "ai/benchmark/swe_bench"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:43.769Z"
---
# SWE-bench：软件工程基准测试

## 概述

**SWE-bench**（Software Engineering Benchmark）是 2023 年由普林斯顿大学 NLP 团队（Carlos E. Jimenez、John Yang 等）提出的一项革命性基准测试。与传统的代码生成基准（如 HumanEval、MBPP）不同，SWE-bench **不要求模型从零写函数**，而是要求模型面对真实的 GitHub Issue，在完整代码仓库中定位 bug、理解上下文、编写 patch，并通过项目自身的单元测试。

> **核心差异**：写一个 `binary_search` 实现是"代码生成"；在 4 万行 Django 代码中找到导致某个模板渲染异常的 commit，定位根本原因，然后写一个 3 行 patch——这才是"软件工程"。

SWE-bench 被公认为当前**最接近真实软件工程**的评估标准，也是 2026 年各大模型厂商激烈争夺的最重要的编码能力标尺。

## 版本演进

SWE-bench 发展至今已衍生出多个子集，覆盖不同评估需求和难度等级：

| 版本 | 发布时间 | 样本数 | 特点 | 难度 |
|------|----------|--------|------|------|
| **SWE-bench Full** | 2023.10 | 2,294 | 原始版本，覆盖 12 个 Python 项目 | 基准 |
| **SWE-bench Lite** | 2023 | 300 | 简化子集，降级低评估门槛和成本 | 中等 |
| **SWE-bench Verified** | 2024.08 | 500 | 经人工验证的高质量子集，当前主流标准 | 可靠 |
| **SWE-bench Multimodal** | 2024.10 | 517 | 引入 JavaScript 项目，含截图等视觉元素 | 困难 |
| **SWE-bench Multilingual** | 2025 | 300 | 覆盖 9 种编程语言 | 困难 |
| **SWE-bench Pro** | 2025 | ~500 | 多文件工程任务，难度最高 | 极难 |
| **SWE-bench Live** | 2025 | 动态 | 持续采集最新 GitHub Issue，防数据污染 | 最新 |

### SWE-bench Full（原始版）

由 2,294 个真实 Issue-PR 对构成，数据来源为 12 个主流 Python 开源项目：

| 项目 | Issue 数 | 占比 | 说明 |
|------|----------|------|------|
| django/django | 850 | 37% | Python Web 框架 |
| sympy/sympy | 386 | 17% | 符号数学库 |
| scikit-learn/scikit-learn | 229 | 10% | 机器学习库 |
| sphinx-doc/sphinx | 187 | 8% | 文档生成工具 |
| matplotlib/matplotlib | 184 | 8% | 数据可视化库 |
| pytest-dev/pytest | 119 | 5% | 测试框架 |
| pydata/xarray | 110 | 5% | 多维数组库 |
| astropy/astropy | 95 | 4% | 天文学工具包 |
| pylint-dev/pylint | 57 | 2.5% | Python 代码检查器 |
| psf/requests | 44 | 2% | HTTP 库 |
| mwaskom/seaborn | 22 | 1% | 统计可视化库 |
| pallets/flask | 11 | 0.5% | 微型 Web 框架 |

**局限性**：Full 版存在部分 Issue 描述不清晰、验收标准不明确、测试用例有缺陷的问题。更关键的是，由于数据自 2023 年起公开，存在**数据污染**风险——很多 2024 年后训练的开源模型可能已经"见过"这些 Issue。

### SWE-bench Verified（当前黄金标准）

2024 年 8 月，OpenAI 与 SWE-bench 原始作者合作，对全部 2,294 个任务进行了**逐个人工审核**。三位独立评审员确认：
- Issue 描述是否清晰、可理解
- 单元测试是否恰当、能准确验证修复
- 任务是否存在其他影响评估可靠性的问题

最终筛选出 **500 个**高质量样本。这 500 个任务构成当前最可靠的评估标准。几乎所有主流模型厂商都报告 Verified 分数。

### SWE-bench Full/Verified 覆盖的 12 个 Python 仓库

```mermaid
pie title SWE-bench Verified 项目分布（示意）
    "Django" : 37
    "SymPy" : 17
    "scikit-learn" : 10
    "Sphinx" : 8
    "Matplotlib" : 8
    "pytest" : 5
    "xarray" : 5
    "Astropy" : 4
    "pylint" : 2.5
    "requests" : 2
    "Seaborn" : 1
    "Flask" : 0.5
```

### SWE-bench Pro

2025 年推出的更高难度版本，任务涉及**跨多个文件**协调修改。需要模型同时理解项目结构、模块依赖关系和接口约定。Pro 的分数显著低于 Verified，当前最高分仅约 60%，尚有极大的提升空间。

### SWE-bench Live

为了解决数据污染问题，Live 版持续从 GitHub 抓取**最新的** Issue，每个 Issue 在合并 PR 后才加入评估集。这意味着模型不可能提前"看过"这些任务。Live 分数反映的是模型对**最新真实问题**的即时处理能力。

## 任务流程

### 完整评估管道

```
                    ┌─────────────────────────┐
                    │  GitHub Issue 描述       │
                    │  "修复 X 模块中 Y 功能   │
                    │   在 Z 条件下崩溃的问题" │
                    └──────────┬──────────────┘
                               │
                    ┌──────────▼──────────────┐
                    │  克隆完整代码仓库       │
                    │  (git checkout 到 Issue  │
                    │   被提交时点的版本)      │
                    └──────────┬──────────────┘
                               │
                    ┌──────────▼──────────────┐
                    │  理解问题上下文          │
                    │  - 阅读 Issue 描述       │
                    │  - 查看相关代码区域      │
                    │  - 理解项目结构          │
                    └──────────┬──────────────┘
                               │
                    ┌──────────▼──────────────┐
                    │  定位相关文件和代码      │
                    │  - 搜索 bug 相关代码     │
                    │  - 分析调用链            │
                    │  - 理解数据流            │
                    └──────────┬──────────────┘
                               │
                    ┌──────────▼──────────────┐
                    │  编写修复 patch          │
                    │  (产生 unified diff)     │
                    └──────────┬──────────────┘
                               │
                    ┌──────────▼──────────────┐
                    │  运行项目单元测试        │
                    │  - 测试是否通过✅        │
                    │  - 不破坏其他功能✅      │
                    └──────────┬──────────────┘
                               │
                    ┌──────────▼──────────────┐
                    │  ✅ 成功 = 修复通过     │
                    └─────────────────────────┘
```

### 一个具体的例子

假设 Django 项目中有一个 Issue（#12345）：

**Issue 描述**：`QuerySet.filter()` 在传入 `None` 作为参数值时抛出 `TypeError`，而不是返回空结果集。

模型需要：
1. 克隆 Django 源码到 `django/django.git`
2. 定位到 `django/db/models/query.py` 中的 `filter()` 方法
3. 分析调用链：`filter()` → `add_q()` → `_filter_or_exclude()` → `_add_q_to_branches()`
4. 理解问题出在哪一层——是 `Q` 对象的处理逻辑不兼容 `None` 参数
5. 写出类似下面的 patch：

```diff
--- a/django/db/models/query.py
+++ b/django/db/models/query.py
@@ -1091,6 +1091,8 @@ class QuerySet:
+    def _filter_or_exclude(self, *args, **kwargs):
+        if args == (None,) and not kwargs:
+            return self.none()
```

6. 运行 Django 自带的单元测试。只有既修复了 bug（test 通过）、又没有引入新的回归（已有测试不失败），才算成功。

## 评估方法论

### 评估指标

SWE-bench 使用 **% Resolved**（通过率）作为核心指标：

$$
\text{Pass Rate} = \frac{\text{通过测试的 Issue 数}}{\text{总 Issue 数}} \times 100\%
$$

这是 **pass@1** 评估：

- 模型只有**一次**机会提交 patch
- patch 必须是 unified diff 格式
- 评估器自动 apply patch 并运行项目测试套件
- 所有原本因该 bug 而失败的测试必须变成通过
- 没有原本通过的测试可以被破坏（无回归）

### 评估环境

| 维度 | 规范 |
|------|------|
| **运行环境** | 无网络访问的 Linux Docker 容器 |
| **代码库** | git checkout 到 Issue 提交前的版本 |
| **工具** | bash shell（标准命令行工具） |
| **提示词** | 包含 Issue 描述、仓库信息、token 预算、可用工具 |
| **限制** | 2M uncached read/write tokens（含推理），20M cached read tokens |
| **防作弊** | 删除 Issue 后的 git 历史，防止模型看到人类解决方案 |

### Token 消耗示例

一个典型 SWE-bench 任务对推理模型来说 token 消耗巨大：

| 组件 | 估计 token 数 |
|------|-------------|
| 仓库上下文（codebase snapshot） | 10K - 100K+ |
| Issue 描述 | 200 - 1,000 |
| 搜索结果/文件预览 | 5K - 50K |
| 推理链（CoT） | 5K - 20K |
| 每次工具调用 | 1K - 5K |
| 总对话历史（多轮迭代） | 50K - 500K+ |

## Leaderboard 数据

### SWE-bench Verified（2026年5月最新）

| 排名 | 模型 | 分数 | 提供方 | 备注 |
|------|------|------|--------|------|
| 1 | Claude Mythos Preview | **93.9%** | Anthropic | 当前最高分 |
| 2 | Claude Opus 4.7 (Adaptive) | **87.6%** | Anthropic | 自适应推理 |
| 3 | GPT-5.3 Codex | **85.0%** | OpenAI | 专为编码优化的 Codex 版本 |
| 4 | Claude Sonnet 5 | **92.4%** | Anthropic | 最佳 agentic coding 模型 |
| 5 | Claude Opus 4.6 | **72.0%** | Anthropic | 搭配 Augment Code 脚手架 |
| 6 | Gemini 3.1 Pro | **80.6%** | Google | 1M 上下文窗口 |
| 7 | DeepSeek-V4-Pro-Max | **80.6%** | DeepSeek | 1.6T 稀疏 MoE |
| 8 | GPT-5.2 | **80.0%** | OpenAI | 通过统一脚手架评估 |
| 9 | Claude Sonnet 4.6 | **79.6%** | Anthropic | 性价比均衡 |
| 10 | Qwen 3.5 | **78.3%** | Alibaba | 开源模型领先 |

### SWE-bench Pro

| 排名 | 模型 | 分数 | 备注 |
|------|------|------|------|
| 1 | GLM-5.1 | **58.4%** | 国产模型意外领先 |
| 2 | GPT-5.4 Pro | **57.7%** | 接近 |
| 3 | Claude Opus 4.6 | **57.3%** | 新版本 |
| 4 | DeepSeek-V4 | **54.1%** | |

### 脚手架 Agent 排行榜（按通过率排序，2026年4月）

SWE-bench 的评估不仅测试**基础模型**的能力，也测试**脚手架（scaffold）** 的工程设计。以下是按完整 Agent 系统排名的数据：

| 排名 | Agent 系统 | 基础模型 | Verified | Full | 类型 |
|------|-----------|----------|----------|------|------|
| 1 | Augment Code SWE-Agent | Claude Opus 4.6 | **72.0%** | 54.1% | 商业 |
| 2 | OpenHands + CodeAct v3 | Claude Opus 4.6 | **68.4%** | 51.2% | 开源 |
| 3 | Cursor Background Agent | Claude Sonnet 4.6 | **65.7%** | 48.9% | IDE 集成 |
| 4 | Cline (Autonomous Mode) | Claude Sonnet 4.6 | **59.8%** | 44.1% | VS Code 插件 |
| 5 | Factory Droid | GPT-5.3 Codex | **58.1%** | 43.2% | CI/CD |
| 6 | Devin 2.0 | Proprietary | **45.8%** | 35.6% | 独立平台 |
| 7 | OpenHands + CodeAct v2 | GPT-5.2 | **44.7%** | 33.9% | 开源 |
| 8 | SWE-agent v1 | Claude Sonnet 4.5 | **43.2%** | 31.1% | 开源 |
| 9 | AutoCodeRover v2 | GPT-5.2 | **38.6%** | 29.4% | 学术 |
| 10 | Agentless v2 | Claude Sonnet 4.5 | **34.2%** | 26.1% | 无工具调用 |

## 脚手架 vs 基础模型：一个关键洞察

> **最重要的数字不是一个绝对值，而是同一基础模型在不同 Agent 框架下表现的差距。**

看一个具体的数据点：

| Agent 系统 | 基础模型 | 分数 |
|-----------|----------|------|
| Augment Code SWE-Agent | Claude Opus 4.6 | **72.0%** |
| SWE-agent v1 | Claude Sonnet 4.5 | **43.2%** |
| Cline (Autonomous Mode) | Claude Sonnet 4.6 | **59.8%** |
| SWE-agent v1 | GPT-5.2 | **29.7%** |

同一个 Claude Sonnet 4.5 模型，使用不同脚手架，分数可以在 **43.2%**（SWE-agent v1）到 **59.8%**（Cline）之间**相差 16 个百分点**。这意味着：

1. **脚手架设计比模型选择更重要**——如何组织检索策略、上下文管理、错误恢复逻辑，决定了大部分性能差异
2. **厂商自报分数 ≠ 你能获得的分数**——直接在 API 上层调用做一个简单的 agent，与精心工程化的 Agent 框架，效果差之千里
3. **对比基础模型时需控制脚手架变量**——Epoch AI 的 bash-only 评估控制在一个最小脚手架上，才能看到模型之间的真实差距

## 关键挑战

### 仓库级理解

模型需要理解整个项目架构：模块依赖关系、设计模式、编码约定、跨文件引用。例如 Django 的 ORM 涉及 `models.py`、`query.py`、`lookups.py`、`expressions.py` 等多个文件的相互调用。

### 多文件修改

在 SWE-bench Pro 中，一个 bug 可能需要同时修改 3-5 个文件的协调修改。例如：
- `models.py`：添加新字段
- `query.py`：修改查询逻辑
- `admin.py`：更新管理界面
- `tests/`：修复测试用例

### 测试通过

与 HumanEval 的简单测试不同，SWE-bench 运行项目**完整的测试套件**。这意味着：

- 一个写得很"正确"但风格不匹配的 patch 可能被误判
- 修复一个 bug 可能无意中破坏另一个功能（回归测试）
- 测试本身依赖特定的环境配置

### 上下文窗口限制

一个中等规模仓库（如 Django）的代码量是 40 万行+，远超当前所有模型上下文窗口。模型必须策略性地检索相关代码，而不是期望一次性看到全部代码。

### 基础设施的差异

| 难度维度 | 难度系数（1-10） | 说明 |
|---------|----------------|------|
| 问题定位 | 9 | 从数万行代码中找到 bug 位置 |
| 代码理解 | 8 | 理解不熟悉的模块和 API |
| patch 生成 | 7 | 编写正确且兼容的 diff |
| 测试通过 | 9 | 通过全部现有测试，无回归 |
| 多文件协调 | 10 | 跨文件修改的一致性 |
| 时间限制 | 6 | 2M token 预算内的搜索空间 |

## 为什么 SWE-bench 是 2026 年的「王」

### 与 HumanEval 的对比

| 对比维度 | HumanEval | SWE-bench Verified |
|----------|-----------|-------------------|
| 任务类型 | 单函数生成 | 多文件工程修复 |
| 样本数量 | 164 | 500 |
| 代码规模 | 数十行 | 数千至数万行 |
| 理解深度 | 算法逻辑 | 工程架构 |
| 测试强度 | 几个断言 | 项目完整测试套件 |
| 2025 年分数 >93% | 饱和 | ~81% |
| 2026 年分数 | ~96% | ~94%（Claude Mythos） |
| 区分度 | ❌ 已饱和 | ✅ 仍有空间 |
| 现实相关性 | 低 | 高 |

**结论**：HumanEval 已死，SWE-bench 称王。

### 与其他编码基准的对比

| 基准 | 任务类型 | 样本数 | 饱和状态 | 难度评级 |
|------|---------|--------|----------|---------|
| **HumanEval** | 单函数生成 | 164 | ❌ 2024 年已饱和 | 初阶 |
| **MBPP** | 单函数生成 | 974 | ❌ 接近饱和 | 初阶 |
| **LiveCodeBench** | 编程竞赛题 | 动态 | ✅ 仍有区分度 | 中阶 |
| **GSM8K** | 数学推理 | 8,500 | ❌ 2025 年已饱和 | 数学推理 |
| **SWE-bench Verified** | 多文件工程修复 | 500 | ✅ 有力区分 | 高阶 |
| **SWE-bench Pro** | 多文件协调修改 | ~500 | ✅ 大量空间 | 超高阶 |
| **SWE-bench Live** | 最新实时 Issue | 动态 | ✅ 防污染 | 超难 |

### 不同模型能力维度的 SWE-bench 分数演变

```
分数增长趋势（SWE-bench Verified，2023-2026）
  100% ┤                                          ★ Claude Mythos 93.9%
   90% ┤                                 ★ GPT-5.3 85%
   80% ┤                      ★ Opus 4.0
   70% ┤               ★ Sonnet 3.5
   60% ┤          ★ GPT-4
   50% ┤     ★ Claude 2
   40% ┤ ★ GPT-3.5
   30% ┤
   20% ┤
   10% ┤
    0% └──────────────────────────────────────
       2023      2024      2025      2026
```

## 数据污染与防范

### 污染的类型

1. **显式污染**：模型训练集包含了 SWE-bench 中的 Issue-PR 对
2. **隐式污染**：模型通过训练数据中的 GitHub 源码间接接触过相关代码库
3. **测试污染**：模型见过或记住了测试用例

### 防范措施

- **SWE-bench Live**：动态采集最新 Issue，在 Issue 修复被合并后才加入评估集
- **Versioned 子集**：每次模型发布后更新评估集子集
- **git 历史移除**：评估时删除 Issue 后的所有 git 历史
- **无网络环境**：Docker 容器无网络访问，防止模型搜索外部信息

## Agent 架构对 SWE-bench 的影响

### 常见 Agent 框架的设计空间

| Agent 框架 | 方法论 | 核心策略 | 复杂度 |
|-----------|--------|---------|--------|
| **OpenHands (CodeAct)** | 迭代式编程 | bash 执行 + 文件编辑 + 测试运行 | 中 |
| **SWE-agent** | ACI（Agent-Computer Interface） | 自定义命令行工具集 | 低 |
| **AutoCodeRover** | 程序分析引导 | 静态分析 + 符号执行 | 高 |
| **Cline** | IDE 原生集成 | VS Code API + linter + 测试 | 低 |
| **Augment Code** | 企业级工程 | 检索 + patch + 验证流水线 | 高 |
| **Cursor** | 背景 Agent | IDE 原生文件编辑 | 低 |
| **Devin** | 全栈自动 | 浏览器 + shell + IDE 全方位 | 高 |

### 脚手架与基础模型的配对实验结果

| 基础模型 | SWE-agent v1 | OpenHands CodeAct v3 | Cline | Cursor |
|---------|-------------|---------------------|-------|--------|
| Claude Opus 4.6 | 未报告 | **68.4%** | 未报告 | 未报告 |
| Claude Sonnet 4.6 | 未报告 | 未报告 | **59.8%** | **65.7%** |
| Claude Sonnet 4.5 | **43.2%** | 未报告 | 未报告 | 未报告 |
| GPT-5.2 | **29.7%** | **44.7%** | 未报告 | 未报告 |
| Llama 4 Maverick | 未报告 | 未报告 | **18.3%** | 未报告 |

> ⚠️ 注意：这些数据来自不同评估机构，脚手架版本和评估配置可能不完全一致。但它们共同揭示了**脚手架的巨大影响**。

## 在 2026 年的地位

截至 2026 年 5 月，SWE-bench 已成为**超越 MMLU** 的最具影响力 AI 编码基准测试。其地位体现在：

1. **模型发布标配**：几乎所有主流模型（GPT-5、Claude 4、Gemini 3、DeepSeek-V4）的发布公告中都包含 SWE-bench Verified 分数
2. **产品竞争焦点**：Cline、Cursor、Devin、OpenHands 等产品将 SWE-bench 分数作为核心营销指标
3. **学术引用**：原论文已被引用超过 1,000 次
4. **行业认可**：被 Epoch AI、Vals AI、BenchLM 等第三方测评平台作为核心基准
5. **投资决策参考**：风投机构在评估 AI 编码创业公司时，SWE-bench 分数是关键参考指标

## 局限性与批评

### 正当批评

1. **仅覆盖 Python**：SWE-bench（原始版和 Verified）仅涵盖 Python 项目。虽然 Multilingual 版已扩展，但 Python 仍占主导
2. **只测修复，不测开发**：任务是修复现有 bug，而非从零构建新功能
3. **测试作为 Oracle 的缺陷**：测试可能本身有 bug、不完整，或者模型找到了不同于人类的修复方式导致测试不通过
4. **Docker 环境差异**：不同评估机构使用的 Docker 镜像和依赖版本可能存在差异

### 改进方向

- **Live 版**解决数据污染问题
- **Multimodal 版**加入 UI 截图等视觉输入
- **Pro 版**提升多文件任务难度
- **多语言扩展**覆盖 Java、TypeScript、Go、Rust 等

## 实践建议

### 对于研究者

- 使用 **Verified** 子集进行公平比较
- 报告时**标明脚手架版本**（例如 "GPT-5.2 + SWE-agent v1" 非 "GPT-5.2 得分 29.7%"）
- 优先使用 **bash-only** 或统一脚手架控制变量
- 引用 **Live** 版结果以证明防污染能力

### 对于工程师

- 不要只看基础模型分数——工程化 Agent 框架的收益 **远大于** 升级模型版本
- Cursor + Claude Sonnet 4.6（65.7%）> Claude Opus 4.6 裸 API
- 投入资源在：检索策略、错误恢复、测试验证管道
- 实测不同脚手架组合，不要直接复用他人的 Agent 架构

### 对于产品经理

- SWE-bench 分数 ≠ 实际开发效率
- 关注特定领域的质量（如 Django、React 相关的修复能力）
- 考虑 token 成本和延迟（高 SWE-bench 分数通常意味着高推理成本）

## 总结

SWE-bench 从一个学术基准发展为 2026 年 AI 编码能力的**终极标尺**。它迫使 AI 从写"玩具代码"进化到理解真实工程，从单函数生成到完整仓库级问题解决。随着 Claude Mythos 达到 93.9%、开源模型（DeepSeek-V4）追到 80.6%，SWE-bench 也在推动整个行业的前沿。

但 SWE-bench 的最终价值不在于分数本身——而在于它定义了什么是"真正的软件工程能力"，**引导 AI 编码工具从 IR 级补全走向真正的开发者助手**。

---

> 此页面为 [AI Benchmark 体系](/ai/benchmark) 的一部分。

