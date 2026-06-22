---
title: "RAG 检索增强生成"
path: "ai/tech/rag"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:37.398Z"
---
# RAG 检索增强生成

> RAG（Retrieval-Augmented Generation，检索增强生成）是当前构建 LLM 应用最为广泛的基础架构之一。它通过**外部知识库检索 + 大模型生成**的组合范式，有效解决了 LLM 的幻觉问题、知识截止问题和私有知识整合问题。本文全面梳理 RAG 的技术体系，从基础原理到高级优化，从工程实践到评估方法。

## 一、背景与动机

### 1.1 为什么需要 RAG

大语言模型（LLM）虽然能力强大，但存在三个核心缺陷：

- **知识截止**：模型训练有截止日期，无法获取训练数据之后的新知识
- **幻觉问题**：面对未知问题，模型可能编造看似合理但错误的答案
- **知识隔离**：模型无法访问企业的私有数据、实时数据或个人文档

RAG 通过让 LLM 在推理时检索外部知识源，从根本上解决了上述问题。相比模型微调（Fine-tuning），RAG 具有以下优势：

| 维度 | RAG | Fine-tuning |
|------|-----|-------------|
| 知识更新 | 即时生效，只需更新知识库 | 需要重新训练或微调 |
| 幻觉控制 | 强（基于检索结果生成） | 弱（依赖模型记忆） |
| 资源成本 | 低（无需 GPU 训练） | 高（需要训练资源） |
| 数据安全 | 可控（知识在本地索引） | 知识嵌入模型参数中 |
| 实现复杂度 | 中等 | 高 |

### 1.2 RAG 发展简史

- **2020 年**：Lewis 等人提出 RAG 概念（论文《Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks》），首次将 dense retriever 与 BART 生成器端到端训练
- **2023 年**：ChatGPT 爆发带动 RAG 产业化，LangChain 和 LlamaIndex 等框架使得 RAG 开发门槛大幅降低
- **2024 年**：Advanced RAG 技术成熟（Self-RAG、CRAG、Corrective RAG），多模态 RAG 涌现
- **2025 年**：Agentic RAG 成为主流，RAG 与 Agent 深度结合，GraphRAG 从学术进入工程实践

## 二、RAG 核心架构

### 2.1 标准 RAG 流水线（Naive RAG）

标准的 RAG 流程可以分为**索引阶段**和**查询阶段**：

**索引阶段（Indexing Pipeline）：**

1. **文档加载**：收集 PDF、网页、数据库等源文件
2. **文本分割（Chunking）**：将文档切分为语义完整的片段
3. **向量化（Embedding）**：用 Embedding 模型将每个 Chunk 转为向量
4. **存入向量库**：向量 + 原始文本 + 元数据写入向量数据库

**查询阶段（Query Pipeline）：**

1. **查询向量化**：用户问题用同一 Embedding 模型转为向量
2. **向量检索**：在向量库中执行 ANN（Approximate Nearest Neighbor）搜索
3. **结果重排序**：用 Re-rank 模型对 Top-K 结果精确排序
4. **提示构建**：将检索结果注入 LLM 的上下文（Context）
5. **生成回答**：LLM 基于上下文 + 问题生成答案

一张图概括 RAG 架构：

```mermaid
flowchart LR
    A[文档] --> B[Chunking]
    B --> C[Embedding]
    C --> D[(向量数据库)]
    E[用户查询] --> F[Embedding]
    F --> D
    D --> G[检索结果]
    G --> H[Re-rank]
    H --> I[LLM 生成]
    I --> J[最终回答]
```

### 2.2 组件详解

#### 文本分割（Chunking）策略

Chunking 是 RAG 中最关键也最易被忽视的环节。分块质量直接影响检索效果：

| 策略 | 方法 | 适用场景 | 优缺点 |
|------|------|----------|--------|
| 固定大小 | 按字符/RAG Token数切分 | 简单文档 | 可能截断语义 |
| 递归分割 | 按段落→句子逐级切分 | 通用 | 最常用，LangChain 默认 |
| 语义分割 | 基于 LLM 识别语义边界 | 复杂长文 | 效果好但成本高 |
| 文档结构分割 | 按标题/章节切分 | 结构化文档（PDF/Markdown） | 保留文档逻辑 |
| 代理分割 | 用 LLM 判断最佳分割点 | 高质量需求 | 延迟高，成本高 |
| Late Chunking | 先编码长文本再切分 | 长文档 | 保留全局上下文 |

**实践中推荐参数**：
- Chunk 大小：500-1500 tokens（取决于检索粒度）
- Overlap：10-20% 的 chunk 大小
- 策略：优先使用文档结构分割（如按 Markdown 标题），退回到递归字符分割

> **Hugo 的踩坑记录**：某次做企业文档检索，固定 512 token 切分导致大量表格被截断，召回率从 85% 掉到 32%。改用按段落分割 + 200 token overlap 后召回恢复至 78%。关键教训：**Chunking 策略必须适配文档类型，没有万能方案**。

#### Embedding 模型

Embedding 模型负责将文本转换为语义向量。选择时关注三个指标：

- **维度**：通常 768-1536 维，高维度更精确但存储成本更高
- **MTEB 基准**：主流 Embedding 模型排名
- **语言支持**：中文任务优先支持双语的模型

主流 Embedding 模型对比（2025）：

| 模型 | 维度 | MTEB | 语言 | 特点 |
|------|------|------|------|------|
| text-embedding-3-large | 3072 | 64.6 | 多语言 | OpenAI，质量最高但付费 |
| text-embedding-3-small | 1536 | 62.3 | 多语言 | OpenAI，性价比之选 |
| BGE-large-zh-v1.5 | 1024 | 68.6(中文) | 中英 | 中文最优，开源免费 |
| BAAI/bge-m3 | 1024 | 74.6 | 100+语言 | 多语言统一模型 |
| GTE-Qwen2 | 1024 | 76.4 | 中英 | 阿里出品，Qwen 底座 |
| jina-embeddings-v3 | 1024 | 67.1 | 多语言 | 支持多任务，LoRA 适配 |

> **选型建议**：中文场景首选 BGE-m3 或 GTE-Qwen2；预算充足用 OpenAI text-embedding-3-small；需要多语言通用场景用 jina-v3。

#### 向量数据库

向量数据库的核心功能是存储向量并高效执行相似性搜索（ANN）。主流选择：

| 产品 | 运行方式 | 索引算法 | 特点 |
|------|----------|----------|------|
| Milvus | 分布式部署 | IVF/HNSW | 企业级，支持 GPU 加速 |
| Qdrant | 自部署/托管 | HNSW | Rust 实现，性能极佳 |
| Weaviate | 自部署/托管 | HNSW | 内置向量化模块 |
| Pinecone | 全托管 SaaS | - | 开箱即用，无需运维 |
| Chroma | 嵌入式 | HNSW | 开发友好，适合原型 |
| FAISS | 库（非 DB） | IVF/HNSW | Meta 出品，最核心的 ANN 库 |
| pgvector | PostgreSQL 扩展 | IVFFlat/HNSW | 复用 PG 生态 |

**选型参考**：
- **原型开发**：Chroma（零配置）或 FAISS（最大灵活性）
- **中小规模**（<100 万向量）：pgvector（无需额外运维，复用 PostgreSQL）
- **大规模生产**：Milvus/Qdrant（分布式、高可用、GPU 加速）
- **不想运维**：Pinecone（SaaS 全托管，价格较贵）

**HNSW 索引参数推荐（Hugo 生产经验）**：
- `M=16`（平衡检索速度与精度）
- `ef_construction=200`（构建时的搜索宽度）
- `ef_search=100`（检索时的搜索宽度）
- 以上参数在 100 万向量、768 维场景下，召回率约 97%，单次检索约 3ms

## 三、检索优化技术

### 3.1 查询优化

#### 查询重写（Query Rewriting）

用户原始查询可能表达模糊，通过 LLM 将查询改写为更适合检索的形式：

```
原始查询 → LLM → 改写查询
"这个怎么用？" → "如何使用 API 完成用户认证？"
```

**实现方式**：
- **HyDE（Hypothetical Document Embedding）**：先让 LLM 根据问题生成一段假设性的回答文档，然后用这段文档的向量去检索实际文档。此方法尤其适合用户提问方式与文档表达方式差异大的场景。
- **Multi-Query**：将一个查询扩写为多个角度不同的子查询，分别检索后合并结果。

#### 查询分解（Query Decomposition）

对于多跳问题（Multi-hop Question），需要拆解为多个简单查询：

```
"2024 年诺贝尔物理学奖得主毕业于哪所大学？"
→ 查询1: "2024 年诺贝尔物理学奖得主是谁"
→ 查询2: "[姓名] 的教育背景 / 毕业院校"
```

#### 查询路由（Query Routing）

根据查询类型路由到不同的检索策略：
- 事实性问题 → 走知识图谱检索
- 开放性问题 → 走向量检索
- 摘要型问题 → 走大窗口检索

### 3.2 检索策略

#### 混合检索（Hybrid Search）

结合**稠密检索（Dense）**和**稀疏检索（Sparse）**的优势：

- **Dense（向量检索）**：捕捉语义相似性，用 Embedding 向量做 ANN
- **Sparse（关键词检索）**：捕捉精确匹配，通常用 BM25（基于 TF-IDF 的改进算法）

**混合方法**：
```python
# 伪代码示意
dense_score = cosine_similarity(query_emb, doc_emb)  # 语义匹配
sparse_score = bm25_score(query, doc_text)            # 关键词匹配
final_score = alpha * dense_score + (1-alpha) * sparse_score
```

`alpha` 值通常设置为 0.5-0.8，具体看文档类型。代码文档建议 `alpha=0.5`（关键词精确度高），论文文档建议 `alpha=0.8`（语义匹配更重要）。

#### RRF（Reciprocal Rank Fusion）

将多个检索结果按排名融合：
$$\text{RRF}(d) = \sum_{r \in R} \frac{1}{k + r(d)}$$

其中 $k$ 通常设为 60，$r(d)$ 是文档 $d$ 在检索系统 $r$ 中的排名。这种方法简单有效，不需要做分数量纲对齐。

### 3.3 重排序（Re-Ranking）

向量检索的 ANN 结果是近似的，需要用更精确的模型进行二次排序。

**常用 Re-rank 模型**：

| 模型 | 类型 | 特点 |
|------|------|------|
| BGE-Reranker-v2 | Cross-encoder | 中文表现最优 |
| Cohere Rerank | API | 质量高但付费 |
| bge-reranker-v2-m3 | Cross-encoder | 多语言通用 |
| jina-reranker-v2 | API | 支持多粒度重排 |

**重要**：Cross-encoder 性能远优于 Bi-encoder。向量检索用 Bi-encoder（快），重排序用 Cross-encoder（准）。

> **Hugo 的经验**：某次做法律文档 RAG，使用 BGE 检索 Top-100，然后用 Cross-encoder 重排取 Top-10，最终答案准确率从 72% 提升到 91%。但重排会引入约 50ms 延迟，需要权衡。

### 3.4 高级 RAG 模式

#### Self-RAG

由论文《Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection》提出。LLM 在生成过程中**自我判断**是否检索、检索什么、如何利用检索结果：

```
查询 → LLM 判断是否需要检索
  ├─ 否 → 直接生成回答
  └─ 是 → 检索文档 → LLM 判断文档相关性
           ├─ 相关 → 基于文档生成 → 检查是否忠实于文档
           └─ 不相关 → 重新检索或拒绝回答
```

**优点**：减少不必要的检索调用，提高生成质量和事实一致性。

#### Corrective RAG（CRAG）

当检索到的文档质量不高时，不是直接使用，而是进行**纠错和补全**：

1. 评估检索文档的相关性
2. 如果文档质量低 → 用 Web Search 补充
3. 如果文档部分相关 → 提取其中相关片段
4. 如果文档质量高 → 正常使用

#### Adaptive RAG

根据问题复杂度动态调整检索策略：
- 简单问题 → 单次检索
- 中等复杂度 → 多轮检索
- 复杂问题 → 多步推理 + 多次检索

#### Agentic RAG

将 RAG 嵌入 Agent 工作流中，让 LLM Agent**自主决定**搜索计划、搜索时机和搜索策略：

```mermaid
flowchart LR
    A[用户问题] --> B[Agent]
    B --> C{规划}
    C --> D[搜索知识库]
    C --> E[搜索网页]
    C --> F[查询数据库]
    C --> G[执行计算]
    D & E & F & G --> H[综合回答]
    H --> I[最终输出]
```

这是 2025 年最主流的 RAG 范式，LangChain、CrewAI 等框架提供完善的 Agentic RAG 支持。

## 四、RAG 评估体系

### 4.1 评估维度

RAG 评估需要从**检索质量**和**生成质量**两个层面进行：

#### 检索质量指标

| 指标 | 含义 | 计算方式 |
|------|------|----------|
| Recall@K | 前 K 个结果中找到相关文档的比例 | 相关文档数 / 总相关文档数 |
| Precision@K | 前 K 个结果中相关文档的比例 | 相关文档数 / K |
| MRR（Mean Reciprocal Rank） | 第一个相关结果的排名倒数的均值 | $\frac{1}{|\mathcal{Q}|} \sum_{i=1}^{|\mathcal{Q}|} \frac{1}{\text{rank}_i}$ |
| NDCG（Normalized Discounted Cumulative Gain） | 考虑排序位置的归一化累计增益 | 按排序位置加权求和后归一化 |
| MAP（Mean Average Precision） | 平均精度的均值 | 各查询平均精度的算术平均 |

#### 生成质量指标

| 指标 | 含义 | 评估方式 |
|------|------|----------|
| Faithfulness（忠实度） | 回答是否基于检索文档 | LLM-as-Judge 或人工 |
| Answer Relevancy | 回答是否回答了问题 | LLM-as-Judge |
| Context Precision | 上下文是否包含必要信息 | 自动计算 |
| Hallucination Rate | 模型编造信息的比例 | LLM-as-Judge |
| Groundedness | 回答是否引用具体来源 | 检测引用来源 |

### 4.2 评估框架

| 框架 | 特点 | 适用场景 |
|------|------|----------|
| **Ragas**（最推荐） | 开源，自动生成测试集，支持多种指标 | 全流程评估 |
| **TruLens** | 反馈循环，支持持续监控 | 生产环境 |
| **LangSmith** | LangChain 生态，可视化监控 | LangChain 用户 |
| **DeepEval** | 使用简单，L1 评估策略 | 快速评估 |
| **Phoenix (Arize)** | 开源，支持 LLM 可观测性 | 复杂生产环境 |

**Ragas 集成示例**：

```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall
)

result = evaluate(
    dataset=test_dataset,  # 包含 question, answer, contexts, ground_truth
    metrics=[
        faithfulness,
        answer_relevancy,
        context_precision,
        context_recall
    ]
)
print(result)
```

### 4.3 生产环境监控

上线后的持续监控至少需要关注以下指标：

1. **无答案率**：用户提问无法检索到有效内容的比例。过高说明知识库覆盖不足。
2. **用户反馈**：正/负反馈率，直接反映系统质量。
3. **平均延迟**：检索延迟 + LLM 生成延迟，需要控制在 3-5 秒内。
4. **Token 消耗**：输入 token 与输出 token 的比例。输入过大说明上下文窗口浪费。
5. **检索命中分布**：是否只有少数文档被频繁检索，说明知识库利用不均衡。

### 4.4 常见失败模式诊断

| 症状 | 可能原因 | 解决方案 |
|------|----------|----------|
| 检索结果不相关 | Chunk 太小 / Embedding 不匹配 | 调整 Chunk 大小 / 更换 Embedding 模型 |
| 答案不完整 | Chunk 截断关键信息 | 增加 Chunk 大小或 Chunk Overlap |
| 答案包含矛盾信息 | Chunk Overlap 太小 / 未去重 | 增加去重机制 |
| 检索延迟高 | 向量索引参数不合理 | 优化 HNSW 参数或升级索引 |
| 频繁幻觉 | 检索质量低 / Context 窗口不足 | 优化检索 + Re-rank 或增加 Context |
| 多跳问题回答错误 | 单次检索无法覆盖 | 切换为 Multi-hop RAG 或 Agentic RAG |

## 五、工程实践与性能优化

### 5.1 知识库管理

**增量更新策略**：
- **全量重建**：定期（如每周）重建索引，保证一致性
- **增量更新**：新增文档单独向量化后追加，删除文档标记为无效
- **Streaming Ingestion**：对于实时数据源（如新闻），使用消息队列（Kafka）+ 流处理的方式持续更新

**知识去重**：使用 MinHash 或 SimHash 对相似文档去重，避免检索到几乎相同的内容导致 Token 浪费。

**知识时效性标记**：给每个 Chunk 添加时间戳元数据，查询时可以根据时间范围过滤。

### 5.2 性能优化

#### 延迟优化

RAG 系统的端到端延迟需要控制在 2-5 秒：

| 优化方向 | 方法 | 预期提升 |
|----------|------|----------|
| 向量检索 | 调整 HNSW `ef_search` | 检索从 10ms → 2ms |
| Embedding 计算 | 用 GPU/API 代替 CPU | 50ms → 10ms |
| LLM 推理 | 使用 vLLM 等推理引擎 | 首 token 延迟从 3s → 0.5s |
| 缓存 | 高频查询向量结果缓存 | 命中时省去检索时间 |
| 流式输出 | 首 token 到达后立即开始输出 | 用户体验显著提升 |

> **Hugo 的真实案例**：某客服 RAG 系统，直接用 llama.cpp 推理延迟高达 8 秒。换成 vLLM + 量化模型后，首 token 延迟降到 600ms，配合 Streaming 输出，用户几乎感觉不到等待。

#### 缓存策略

- **语义缓存**：对语义相似的查询返回缓存结果。使用 AGGR 或 GPTCache 实现。
- **向量缓存**：缓存查询向量和对应的检索结果，适用于高频查询场景。
- **LLM 输出缓存**：对相同（问题 + 上下文）组合缓存 LLM 输出。

### 5.3 上下文窗口管理

LLM 的上下文窗口是有限的（Claude 200K、GPT-4o 128K），但 RAG 不应该用完所有窗口。

**Context 组织原则**：
1. **相关性优先**：将最相关的结果放在最前面
2. **去冗余**：去除语义相似度高的文档
3. **保持结构**：保留文档标题和元数据，帮助 LLM 理解来源
4. **控制长度**：目标使用上下文窗口的 30-50%，预留空间给指令和思考

**Prompt 模板 (Hugo 内部实践)**：

```
你是一个基于知识库的问答助手。

请基于以下参考资料回答用户的问题。
如果参考资料不足以回答问题，请如实告知「我没有找到相关信息」。
回答时请引用具体来源。

参考资料（按相关度从高到低排列）：

{context}

---

用户问题：{question}

回答：
```

### 5.4 多模态 RAG

传统的 RAG 只处理纯文本。多模态 RAG 可以同时检索文本和图片、表格、图表。

**实现方式**：
1. **图转文**：使用多模态 LLM（如 GPT-4V、Qwen-VL）为图片生成描述文字，将描述作为 text chunk 存入向量库
2. **统一向量化**：使用多模态 Embedding（如 CLIP、Jina CLIP v2）将文本和图片映射到同一向量空间
3. **分路检索**：文本检索和图片检索分开，但重排序时一起考虑

**推荐方式**：对于工程实践，方式 1（图转文）最简单有效。方式 2 用于需要图片精确匹配的场景。方式 3 用于高精度多模态场景。

## 六、主流框架与工具

### 6.1 RAG 开发框架

| 框架 | 语言 | 核心优势 | 适用场景 |
|------|------|----------|----------|
| **LangChain** | Python/JS | 生态系统最成熟，组件最丰富 | 企业级生产应用 |
| **LlamaIndex** | Python | 数据索引能力最强，支持 160+ 数据源 | 数据密集型应用 |
| **Haystack** | Python | 模块化设计，原生支持评估 | 问答系统 |
| **Canopy (Pinecone)** | Python | Pinecone 原生，简洁高效 | Pinecone 用户 |
| **R2R** | Python | LLM 原生应用平台，开箱即用 | 中小团队快速搭建 |

> **Hugo 的使用经验**：LangChain 组件丰富但抽象层次太多，调试困难。小项目建议直接用 LlamaIndex 或直接调 API。生产项目用 LangChain 需要建立团队内部的封装层，降低耦合度。

### 6.2 推理框架

| 框架 | 特点 |
|------|------|
| **vLLM** | PagedAttention 算法，主流推理引擎，支持多种量化 |
| **TGI** | HuggingFace 出品，与 HF 生态集成度最高 |
| **Ollama** | 本地运行模型最简单的方式，适合开发/测试 |
| **llama.cpp** | 纯 C++ 实现，资源占用最低 |
| **TensorRT-LLM** | NVIDIA 官方，GPU 利用率最高 |

## 七、前沿趋势（2025）

### 7.1 GraphRAG

微软开源的 GraphRAG 将知识图谱引入 RAG，通过构建文档的实体关系图来解决全局性问题。传统 RAG 擅长回答具体事实问题，GraphRAG 擅长回答需要跨文档综合分析的 "宏问题"。

**GraphRAG vs 传统 RAG**：
- 传统 RAG：检索文档片段 → 生成回答
- GraphRAG：抽取实体 → 构建关系图 → 社区检测 → 生成摘要 → 回答

### 7.2 长上下文可能让 RAG 过时吗？

Claude 3.5 到 4 系列支持 200K-500K token 上下文窗口，GPT-4-128K 也已经是标配。但长上下文**并不意味着** RAG 不再必要：

1. **成本问题**：长上下文的推理成本与输入 token 数成正比
2. **迷失在中间**：研究（Liu et al., 2024）表明，LLM 对长上下文中间位置的信息召回率远低于开头和结尾
3. **延迟问题**：超长上下文的首 token 延迟显著增加

所以当前共识是：**长上下文与 RAG 是互补关系**。RAG 负责精确定位相关文档，长上下文负责在同一轮对话中承载更多检索结果。

### 7.3 Speculative RAG

通过同时检索多个候选文档并行生成候选回答，再由验证器选择最佳回答。在保持质量的同时显著降低延迟。

## 八、总结与建议

### 构建 RAG 系统的路线图

对于从零开始搭建 RAG 系统的团队，建议按以下顺序迭代：

1. **MVP 阶段**：Naive RAG（Embedding + 向量检索 + LLM 生成）
2. **优化阶段**：引入 Chunking 优化 + 混合检索 + Re-rank
3. **完善阶段**：HyDE / Multi-Query + CRAG / Self-RAG
4. **生产阶段**：评估体系 + 监控告警 + 缓存 + AB 测试
5. **进阶阶段**：Agentic RAG + GraphRAG + 多模态 RAG

### 关键原则

- **检索质量优先于生成技巧**：再好的 prompt 也救不了错误的上下文
- **评估驱动迭代**：没有量化指标就没有优化方向
- **Chunking 是第一步也是最重要的一步**：花时间理解你的文档类型
- **混合检索 + Re-rank 是性价比最高的优化**：实现简单，效果提升显著
- **先正确再快**：不要过早优化延迟，保证回答质量是第一优先级

---

> **相关链接**：
> - [Transformer 架构详解](/ai/tech/transformer)
> - [Attention 机制演进](/ai/tech/attention)
> - [Embedding 与向量表示](/ai/tech/embedding)
> - [RAG Papers on arxiv](https://arxiv.org/search/?query=RAG+retrieval+augmented+generation&searchtype=all)
> - [LangChain RAG 文档](https://python.langchain.com/docs/tutorials/rag/)
> - [LlamaIndex 官方指南](https://docs.llamaindex.ai/en/stable/)

> 本文为 [AI 知识体系](/ai/index) 的核心章节之一，持续更新。
