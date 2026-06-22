---
title: "Embedding 与向量表示"
path: "ai/tech/embedding"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:37.900Z"
---
# Embedding 与向量表示

> **Embedding**（嵌入）是将离散对象（文本、图像、音频等）映射到连续向量空间的技术，是现代 AI 系统的核心基础。本文将深入探讨 Embedding 的原理、主流方法、相似度度量、向量数据库、工程实践与最新进展。

---

## 一、核心概念与原理

### 1.1 什么是 Embedding

Embedding 的本质是一个**从离散符号空间到连续向量空间**的映射函数：

$$
f: \mathcal{D} \to \mathbb{R}^d
$$

其中 $\mathcal{D}$ 是原始对象空间（词汇、句子、图像、用户等），$\mathbb{R}^d$ 是 $d$ 维实数向量空间。Embedding 向量具有以下关键性质：

- **语义相似性**：语义相近的对象在向量空间中距离较近
- **线性关系**：向量之间可以进行算术运算（如经典的 `king - man + woman ≈ queen`）
- **降维表示**：将高维稀疏表示（如 one-hot 编码）压缩为低维稠密向量
- **可迁移性**：预训练的 Embedding 可以迁移到下游任务

### 1.2 分布式表示 vs 离散表示

| 特性 | One-hot 编码 | 分布式 Embedding |
|------|-------------|-----------------|
| 维度 | 词汇表大小（$V$） | 固定维度（$d$, 通常 $d \ll V$） |
| 稀疏性 | 极度稀疏（仅1位为1） | 稠密（所有维度都有值） |
| 语义信息 | 无（向量正交） | 包含语义关系 |
| 泛化能力 | 差 | 强 |
| 存储开销 | $O(V \times V)$ | $O(V \times d)$ |

分布式表示的核心思想是 **Distributional Hypothesis**（分布假说）：**"You shall know a word by the company it keeps"** — 词语的语义由其上下文决定。这一假说最早由 Zellig Harris（1954）提出，是所有现代 Embedding 方法的理论基础。

### 1.3 Embedding 的数学本质

从数学角度看，Embedding 学习可以理解为：

**矩阵分解视角**：给定一个共现矩阵 $\mathbf{M} \in \mathbb{R}^{V \times V}$（或 $\mathbb{R}^{V \times C}$），其中 $M_{ij}$ 表示词 $i$ 与上下文 $j$ 的共现频次，我们希望找到两个低秩矩阵 $\mathbf{W} \in \mathbb{R}^{V \times d}$ 和 $\mathbf{C} \in \mathbb{R}^{C \times d}$，使得：

$$
\mathbf{M} \approx \mathbf{W} \mathbf{C}^T
$$

其中 $\mathbf{W}$ 的行就是词的 Embedding 向量。

**概率视角**：Embedding 通过最大化条件概率来学习：

$$
P(w_t | w_{t-k}, \ldots, w_{t-1}, w_{t+1}, \ldots, w_{t+k}) = \frac{\exp(\mathbf{v}_{w_t}^T \mathbf{h})}{\sum_{w \in V} \exp(\mathbf{v}_w^T \mathbf{h})}
$$

这本质上是 Softmax 回归在语言建模中的应用。

---

## 二、文本 Embedding 方法

### 2.1 经典词嵌入：Word2Vec

Word2Vec（Mikolov et al., 2013）是 Google 提出的高效词向量训练框架，有两种架构：

#### 2.1.1 CBOW（Continuous Bag-of-Words）

通过上下文词预测目标词。输入是上下文的词向量平均，输出是目标词的 Softmax 概率：

![CBOW 架构](https://wiki.hugogu.cn/_assets/cbow-architecture.png)

CBOW 的优化目标是最大化：

$$
J = \frac{1}{T} \sum_{t=1}^{T} \log P(w_t | w_{t-k}, \ldots, w_{t-1}, w_{t+1}, \ldots, w_{t+k})
$$

#### 2.1.2 Skip-gram

通过目标词预测上下文词。Skip-gram 对低频词效果更好，但训练速度较慢：

![Skip-gram 架构](https://wiki.hugogu.cn/_assets/skipgram-architecture.png)

Skip-gram 的优化目标：

$$
J = \frac{1}{T} \sum_{t=1}^{T} \sum_{-k \leq j \leq k, j \neq 0} \log P(w_{t+j} | w_t)
$$

#### 2.1.3 训练优化技术

**负采样（Negative Sampling）**：为了加速 Softmax 的计算，Word2Vec 引入了负采样，将多分类问题转化为二分类问题：

$$
\log \sigma(\mathbf{v}_{w_o}^T \mathbf{v}_{w_i}) + \sum_{k=1}^{K} \mathbb{E}_{w_k \sim P_n(w)} [\log \sigma(-\mathbf{v}_{w_k}^T \mathbf{v}_{w_i})]
$$

其中 $\sigma$ 是 Sigmoid 函数，$K$ 是负样本数量（通常 5-20），$P_n(w)$ 是噪声分布（通常为 Unigram 分布的 $3/4$ 次方）。

**层次 Softmax（Hierarchical Softmax）**：使用 Huffman 树将计算复杂度从 $O(V)$ 降低到 $O(\log V)$。

**实践参数建议**：

| 参数 | CBOW | Skip-gram | 说明 |
|------|------|-----------|------|
| 窗口大小 | 5-10 | 5-10 | 越大捕捉越多的主题信息 |
| 向量维度 | 100-300 | 100-300 | 维度越高信息越丰富但训练越慢 |
| 负样本数 | 5-20 | 5-20 | 越大结果越精确但训练越慢 |
| 最小词频 | 5-10 | 5-10 | 过滤低频噪音词 |
| 学习率 | 0.025 | 0.025 | 初始值，训练中线性衰减 |

### 2.2 GloVe（Global Vectors）

GloVe（Pennington et al., 2014）由斯坦福大学提出，结合了矩阵分解和局部上下文窗口方法的优点。

GloVe 的损失函数：

$$
J = \sum_{i,j=1}^{V} f(X_{ij}) (\mathbf{w}_i^T \tilde{\mathbf{w}}_j + b_i + \tilde{b}_j - \log X_{ij})^2
$$

其中 $X_{ij}$ 是词 $i$ 和词 $j$ 的共现次数，$f(X_{ij})$ 是一个截断权重函数：

$$
f(x) = \begin{cases}
(x/x_{\text{max}})^\alpha & \text{if } x < x_{\text{max}} \\
1 & \text{otherwise}
\end{cases}
$$

典型参数：$x_{\text{max}} = 100$，$\alpha = 3/4$。

与 Word2Vec 的对比：

| 特性 | Word2Vec | GloVe |
|------|---------|-------|
| 训练方式 | 局部上下文窗口 | 全局共现统计 |
| 统计信息 | 隐式使用 | 显式使用 |
| 并行化 | 较难 | 更容易 |
| 小数据集表现 | 较好 | 较差 |
| 数学优雅性 | 一般 | 较好（有明确的损失函数） |

### 2.3 FastText

FastText（Bojanowski et al., 2016）在 Word2Vec 基础上引入了**子词（subword）信息**：

每个词由其字符 n-gram 的向量之和表示：

$$
\mathbf{v}_w = \sum_{g \in G_w} \mathbf{z}_g
$$

其中 $G_w$ 是词 $w$ 的所有字符 n-gram（通常 $n=3-6$）集合，$\mathbf{z}_g$ 是 n-gram $g$ 的向量。

**优势**：
- 能处理**未登录词（OOV）**：通过 n-gram 组合生成未见过词的向量
- 捕捉形态学信息：如词根、前缀、后缀
- 对拼写错误和形态变化有更好的鲁棒性

### 2.4 上下文感知 Embedding

传统静态 Embedding（Word2Vec, GloVe）为每个词分配一个固定向量，无法处理**一词多义**问题。上下文感知 Embedding 解决了这一局限：

#### 2.4.1 ELMo（Embeddings from Language Models）

ELMo（Peters et al., 2018）使用双向 LSTM 生成上下文相关的 Embedding：

$$
\text{ELMo}_k^{\text{task}} = \gamma^{\text{task}} \sum_{j=0}^{L} s_j^{\text{task}} \mathbf{h}_{k,j}^{LM}
$$

其中 $\mathbf{h}_{k,j}^{LM}$ 是第 $j$ 层 BiLM 的输出，$s_j^{\text{task}}$ 是 Softmax 归一化的层权重。

#### 2.4.2 BERT 系列 Embedding

BERT 使用 Transformer 的双向编码器生成深度上下文 Embedding：

![BERT Embedding 架构](https://wiki.hugogu.cn/_assets/bert-embedding.png)

BERT 的不同层编码不同层次的信息：
- **浅层**（第1-4层）：捕捉词性、句法信息
- **中层**（第5-8层）：捕捉语义角色、实体关系
- **深层**（第9-12层）：捕捉上下文相关的语义信息

对于 BERT 的 Sentence Embedding，有多种 Pooling 策略：

| 策略 | 方法 | 适用场景 |
|------|------|---------|
| CLS token | 取 [CLS] 位置的输出 | 分类任务 |
| Mean pooling | 所有 token 向量平均 | 语义相似度 |
| Max pooling | 每个维度取最大值 | 关键词提取 |
| Weighted pooling | 按重要性加权平均 | 通用场景 |
| 第一/最后层 | 选择特定层的输出 | 取决于具体任务 |

### 2.5 Sentence Embedding

#### 2.5.1 SBERT（Sentence-BERT）

SBERT（Reimers & Gurevych, 2019）使用 Siamese 网络结构，对 BERT 进行微调以生成语义丰富的句子 Embedding：

![SBERT 架构](https://wiki.hugogu.cn/_assets/sbert-architecture.png)

SBERT 的三种训练目标：

1. **分类目标**（Classification Objective）：
   $$o = \text{softmax}(W_t \cdot (u, v, |u - v|))$$

2. **回归目标**（Regression Objective）：直接计算余弦相似度

3. **三元组目标**（Triplet Objective）：
   $$\max(||s_a - s_p|| - ||s_a - s_n|| + \epsilon, 0)$$

#### 2.5.2 OpenAI Embeddings

OpenAI 提供 `text-embedding-3-small` 和 `text-embedding-3-large` 模型：

```python
import openai

client = openai.OpenAI()
response = client.embeddings.create(
    model="text-embedding-3-small",  # 1536 维
    input="Your text here"
)
embedding = response.data[0].embedding
```

特点：
- `text-embedding-3-small`：1536 维，性价比高
- `text-embedding-3-large`：3072 维（可降至 256 维），精度更高
- 支持 `dimensions` 参数动态降维
- 最大输入 8192 tokens

### 2.6 中文 Embedding 🐾

> **Hugo 的实践经验**：在我做 RAG 系统的过程中，英文任务首选 OpenAI embeddings，中文任务强烈推荐 bge-large-zh-v1.5 或 BAAI 的 m3e-base。如果涉及中英混合，text-embedding-3-small 是最稳妥的选择。

**推荐的中文 Embedding 模型**：

| 模型 | 维度 | Hugging Face | 说明 |
|------|------|-------------|------|
| BAAI/bge-large-zh-v1.5 | 1024 | [Link](https://huggingface.co/BAAI/bge-large-zh-v1.5) | 中文任务 SOTA |
| moka-ai/m3e-base | 768 | [Link](https://huggingface.co/moka-ai/m3e-base) | 中英双语，轻量级 |
| shibing624/text2vec-base-chinese | 768 | [Link](https://huggingface.co/shibing624/text2vec-base-chinese) | 语义相似度 |
| BAAI/bge-m3 | 1024 | [Link](https://huggingface.co/BAAI/bge-m3) | 多语言（102种语言） |

**踩坑记录：中文 Embedding 的注意事项**

1. **分词器一致性问题**：训练和推理使用不同分词器会导致 Embedding 质量显著下降
2. **字符编码**：确保文本是 UTF-8，避免繁体/简体混用导致向量偏移
3. **领域适配**：通用 Embedding 在垂直领域（金融、医疗）效果差，建议用领域数据微调
4. **Query 前缀**：BGE 系列要求在查询前加 `"为这个句子生成表示以用于检索相关文章："` 前缀
5. **归一化**：BGE 模型的输出默认已 L2 归一化，直接计算内积等价于余弦相似度

---

## 三、图像 Embedding

### 3.1 卷积网络 Embedding

图像 Embedding 通常通过 CNN 的倒数第二层（全连接层之前）提取：

```python
import torch
import torchvision.models as models
from PIL import Image
from torchvision import transforms

model = models.resnet50(pretrained=True)
# 移除最后的分类层，取 2048 维 Embedding
model = torch.nn.Sequential(*list(model.children())[:-1])

preprocess = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406],
                         std=[0.229, 0.224, 0.225]),
])

img = Image.open("image.jpg")
input_tensor = preprocess(img).unsqueeze(0)
with torch.no_grad():
    embedding = model(input_tensor).squeeze()
print(f"Image embedding shape: {embedding.shape}")  # torch.Size([2048])
```

### 3.2 Vision Transformer（ViT）Embedding

ViT（Dosovitskiy et al., 2020）将图像分割为 patches，用 Transformer 编码，从 [CLS] token 的位置提取 Embedding：

$$
\mathbf{z}_0 = [x_{\text{class}}; x_p^1 \mathbf{E}; x_p^2 \mathbf{E}; \cdots; x_p^N \mathbf{E}] + \mathbf{E}_{\text{pos}}
$$

$$
\mathbf{z}_L = \text{Transformer}(\mathbf{z}_0)
$$

最终 Embedding 为 $\mathbf{z}_L^0$（[CLS] token 的最后一层输出）。

### 3.3 CLIP 多模态 Embedding

CLIP（Contrastive Language-Image Pre-training）使用对比学习，将图像和文本映射到同一向量空间：

![CLIP 架构](https://wiki.hugogu.cn/_assets/clip-architecture.png)

训练目标：最大化配对的图像-文本对的余弦相似度，最小化非配对对的相似度：

$$
L = -\frac{1}{N} \sum_{i=1}^{N} \log \frac{\exp(\text{sim}(I_i, T_i) / \tau)}{\sum_{j=1}^{N} \exp(\text{sim}(I_i, T_j) / \tau)} - \frac{1}{N} \sum_{i=1}^{N} \log \frac{\exp(\text{sim}(T_i, I_i) / \tau)}{\sum_{j=1}^{N} \exp(\text{sim}(T_i, I_j) / \tau)}
$$

其中 $\text{sim}(a, b) = a^T b / (||a|| \cdot ||b||)$ 为余弦相似度，$\tau$ 是温度系数。

```python
import clip
from PIL import Image

model, preprocess = clip.load("ViT-B/32")
image = preprocess(Image.open("photo.jpg")).unsqueeze(0)
text = clip.tokenize(["a dog", "a cat", "a car"])

with torch.no_grad():
    image_features = model.encode_image(image)
    text_features = model.encode_text(text)
    # L2 归一化
    image_features /= image_features.norm(dim=-1, keepdim=True)
    text_features /= text_features.norm(dim=-1, keepdim=True)
    # 计算相似度
    similarity = (100.0 * image_features @ text_features.T).softmax(dim=-1)
```

---

## 四、向量相似度度量

### 4.1 主流距离度量

#### 余弦相似度（Cosine Similarity）

$$
\text{cos}(\mathbf{a}, \mathbf{b}) = \frac{\mathbf{a} \cdot \mathbf{b}}{||\mathbf{a}|| \cdot ||\mathbf{b}||} = \frac{\sum_{i=1}^{d} a_i b_i}{\sqrt{\sum_{i=1}^{d} a_i^2} \sqrt{\sum_{i=1}^{d} b_i^2}}
$$

- **范围**：$[-1, 1]$（归一化 Embedding 的范围为 $[-1, 1]$）
- **特点**：只关注方向，忽略向量长度
- **适用场景**：文本 Embedding（长度差异通常无意义）

#### 欧几里得距离（Euclidean Distance）

$$
||\mathbf{a} - \mathbf{b}|| = \sqrt{\sum_{i=1}^{d} (a_i - b_i)^2}
$$

- **范围**：$[0, \infty)$
- **特点**：考虑方向和长度
- **适用场景**：聚类、KNN

#### 内积（Dot Product）

$$
\mathbf{a} \cdot \mathbf{b} = \sum_{i=1}^{d} a_i b_i
$$

- **范围**：$(-\infty, \infty)$
- **特点**：未归一化时受向量长度影响大
- **适用场景**：归一化后等价于余弦相似度

#### 曼哈顿距离（L1 Distance）

$$
||\mathbf{a} - \mathbf{b}||_1 = \sum_{i=1}^{d} |a_i - b_i|
$$

- **特点**：对异常值更鲁棒
- **适用场景**：高维空间的检索（L2 在高维可能过稀疏）

### 4.2 度量选择指南

> **Hugo 的经验**：大多数现代 Embedding 模型都输出 L2 归一化的向量，此时内积 = 余弦相似度。对于 RAG 系统，使用余弦相似度最通用；对于需要快速近似的场景，使用内积可以减少一次计算。

| 场景 | 推荐度量 | 原因 |
|------|---------|------|
| 文本检索（RAG） | 余弦相似度 | 忽略向量长度噪声 |
| 图像检索 | 余弦相似度 | CLIP 输出已归一化 |
| 聚类分析 | 欧几里得距离 | 更自然的几何意义 |
| 推荐系统 | 内积 | 隐式包含流行度信息 |
| 异常检测 | 马氏距离 | 考虑特征相关性 |

### 4.3 近似最近邻搜索（ANN）

精确的 KNN 在大规模向量检索中不可行（$O(Nd)$ 的时间复杂度），因此需要近似方法：

![ANN 技术对比](https://wiki.hugogu.cn/_assets/ann-comparison.png)

#### HNSW（Hierarchical Navigable Small World）

HNSW 是目前最流行的近似最近邻算法，构建多层图索引：

- **精度**：极高（95-99% 召回率）
- **速度**：亚毫秒级
- **内存**：较高（需维护多层图）
- **构建时间**：慢（贪心构造）

```python
import hnswlib

dim = 768
p = hnswlib.Index(space='cosine', dim=dim)
p.init_index(max_elements=100000, ef_construction=200, M=16)
p.add_items(embeddings, ids)
p.set_ef(50)  # 搜索时的精度-速度权衡

labels, distances = p.knn_query(query_embedding, k=10)
```

#### IVF（Inverted File Index）

将向量空间划分为 Voronoi 单元：

- **精度**：中等（80-95% 召回率）
- **速度**：较快
- **内存**：低
- **构建时间**：中等

#### PQ（Product Quantization）

将向量分块量化，大幅压缩存储：

- **精度**：较低
- **速度**：快
- **内存**：极低（压缩率可达 8-64 倍）
- **适用场景**：大规模索引（百万到十亿级）

---

## 五、向量数据库

### 5.1 主流向量数据库对比

| 数据库 | 索引类型 | 部署方式 | 分布式 | 混合搜索 | 特点 |
|--------|---------|---------|--------|---------|------|
| **Milvus** | HNSW, IVF, PQ | 云/自托管 | ✅ | ✅ | 功能最全，大规模场景首选 |
| **Qdrant** | HNSW | Docker/云 | ✅ | ✅ | Rust 实现，性能优异 |
| **Weaviate** | HNSW | Docker/云 | ✅ | ✅ | 原生 GraphQL，插件丰富 |
| **Pinecone** | 专有 | SaaS 云 | ✅ | ✅ | 全托管，无需运维 |
| **ChromaDB** | HNSW | 嵌入式 | ❌ | ❌ | 轻量级，适合开发原型 |
| **FAISS** | 多种 | 库（非 DB） | ❌ | ❌ | 性能最佳，需要自己管理 |

> **Hugo 实践建议**：
> - **快速原型**：ChromaDB + `all-MiniLM-L6-v2` 模型
> - **中小规模**（< 100万向量）：Qdrant 或 Weaviate（Docker 一键部署）
> - **大规模生产**（> 100万向量）：Milvus
> - **不想管运维**：Pinecone（但贵）
> - **极致性能**：FAISS 直接集成

### 5.2 ChromaDB 快速入门

```python
import chromadb
from chromadb.utils import embedding_functions

# 使用默认的 all-MiniLM-L6-v2
client = chromadb.Client()
collection = client.create_collection("my_docs")

# 添加文档
collection.add(
    documents=[
        "This is a document about cats",
        "This is a document about dogs",
        "This document is about quantum physics"
    ],
    metadatas=[
        {"source": "cat_wiki", "category": "animals"},
        {"source": "dog_wiki", "category": "animals"},
        {"source": "physics_wiki", "category": "science"}
    ],
    ids=["doc1", "doc2", "doc3"]
)

# 检索
results = collection.query(
    query_texts=["Tell me about animals"],
    n_results=2
)
print(results['documents'])  # [['This is a document about cats', 'This is a document about dogs']]
```

### 5.3 混合搜索（Hybrid Search）

混合搜索结合**关键词匹配**和**语义搜索**，在很多场景下比纯向量搜索更有效：

```python
# 在 Qdrant 中实现混合搜索
from qdrant_client import QdrantClient
from qdrant_client.models import (
    Filter, FieldCondition, MatchValue,
    SearchParams, HybridFusion,  
    PrefetchQuery
)

client = QdrantClient("localhost", port=6333)

# 稀疏向量（关键词） + 稠密向量（语义） 融合搜索
search_result = client.search_batch(
    collection_name="my_collection",
    requests=[
        SearchRequest(
            vector=query_dense_embedding,
            limit=10,
            with_payload=True,
        ),
        SearchRequest(
            vector=query_sparse_vector,
            limit=10,
            with_payload=True,
        ),
    ],
)

# 或用 RRF (Reciprocal Rank Fusion) 融合结果
```

**Hybrid Search 常见融合策略**：

| 方法 | 公式 | 说明 |
|------|------|------|
| RRF | $score = \sum \frac{1}{k + rank_i}$ | 简单有效，无需分数归一化 |
| 加权和 | $score = \alpha \cdot s_{dense} + (1 - \alpha) \cdot s_{sparse}$ | 需要分数归一化 |
| DPR | 学习融合权重 | 效果最好但成本最高 |

---

## 六、Embedding 在实际项目中的应用 🐾

### 6.1 RAG（检索增强生成）

RAG 是 Embedding 最广泛的应用场景之一。

**典型流程**：

```
文档 → 分块 → Embedding → 向量数据库 ← 检索 ← 查询 Embedding
                                 ↓
                            相关文档片段 + 查询 → LLM → 回答
```

**分块策略**：

> **Hugo 的踩坑记录**：在我的 RAG 项目中，我们尝试了不同的分块策略，以下是结论：
> - 中文文档固定 512 token 分块，重叠 128 token → 找长文中的细节信息效果最好
> - 语义分块（按段落/标题分割）→ 上下文完整性好，但存在分块大小不一导致的检索不均衡
> - **对代码文档**：按函数/类分割，每个函数作为一个独立文档块
> - **对答案型文档**：Q&A 对直接作为独立块，检索精度最高
> - 重叠窗口很重要：能避免关键信息被切分到两个块之间，导致检索不到

```python
def chunk_document(text, chunk_size=512, overlap=128):
    """智能分块函数"""
    chunks = []
    # 先按段落分割
    paragraphs = text.split('\n\n')
    current_chunk = ""
    
    for para in paragraphs:
        if len(current_chunk) + len(para) < chunk_size:
            current_chunk += para + "\n\n"
        else:
            chunks.append(current_chunk.strip())
            # 保留重叠部分
            overlap_text = current_chunk[-overlap:] if len(current_chunk) > overlap else ""
            current_chunk = overlap_text + para + "\n\n"
    
    if current_chunk.strip():
        chunks.append(current_chunk.strip())
    return chunks
```

### 6.2 语义搜索系统

**多阶段检索架构**（我的生产系统设计）：

```
Query → [阶段1: 粗排] → top-100 → [阶段2: 精排] → top-10 → LLM 回答
          ANN检索         候选     Cross-encoder    最终
```

**为什么需要两阶段？**：
- ANN 快但不精确（召回率 90%+ 但 Precision 较低）
- Cross-encoder 精确但慢（不能全量计算）
- 用 ANN 做第一层过滤，Cross-encoder 重排序是最优性价比

```python
# 两阶段检索实现
from sentence_transformers import SentenceTransformer, CrossEncoder

bi_encoder = SentenceTransformer('BAAI/bge-large-zh-v1.5')
cross_encoder = CrossEncoder('cross-encoder/ms-marco-MiniLM-L-6-v2')

# 阶段1: 双编码器检索
query_emb = bi_encoder.encode(query)
# ... FAISS 检索 top-100 ...

# 阶段2: 交叉编码器重排序
pairs = [(query, doc) for doc in top_100]
scores = cross_encoder.predict(pairs)
reranked = sorted(zip(top_100, scores), key=lambda x: x[1], reverse=True)[:10]
```

### 6.3 Embedding 在推荐系统中的应用

```
用户行为序列 → Embedding → 用户向量
              ⬇
item 池 → Embedding → item 向量
              ⬇
        向量检索（用户 → item）
              ⬇
          Top-N 推荐
```

**核心公式**：

预测用户 $u$ 对物品 $i$ 的偏好：

$$
\hat{r}_{ui} = \mathbf{v}_u^T \mathbf{v}_i + b_u + b_i + \mu
$$

其中 $\mathbf{v}_u$ 和 $\mathbf{v}_i$ 是用户和物品的 Embedding，$b_u$ 和 $b_i$ 是偏置项，$\mu$ 是全局均值。

### 6.4 图像相似度搜索

```python
import torch
import torch.nn.functional as F

def search_similar_images(query_img_path, image_db_paths, top_k=5):
    """基于 Embedding 的图像相似度搜索"""
    model = load_clip_model()
    
    query_emb = extract_image_embedding(model, query_img_path)
    db_embs = torch.stack([
        extract_image_embedding(model, p) for p in image_db_paths
    ])
    
    # 计算余弦相似度
    similarities = F.cosine_similarity(
        query_emb.unsqueeze(0), db_embs
    )
    
    # 返回 top-k 结果
    top_indices = similarities.argsort(descending=True)[:top_k]
    return [(image_db_paths[i], similarities[i].item()) for i in top_indices]
```

### 6.5 异常检测

通过比较一个样本的 Embedding 与其近邻的 Embedding 来判断异常：

```python
def anomaly_score(embedding, reference_embeddings, k=5):
    """基于 k-NN 距离的异常分数"""
    distances = torch.cdist(embedding.unsqueeze(0), reference_embeddings)
    top_k_distances, _ = distances.topk(k, largest=False)
    return top_k_distances.mean().item()

# 高 anomaly_score → 可能是异常
```

---

## 七、Embedding 质量评估

### 7.1 离线评估指标

| 指标 | 描述 | 计算方式 |
|------|------|---------|
| Recall@K | Top-K 中召回的正例比例 | $\frac{|\text{relevant} \cap \text{retrieved}|}{|\text{relevant}|}$ |
| MRR | 第一个正确答案的倒数排名 | $\frac{1}{N} \sum \frac{1}{\text{rank}_i}$ |
| NDCG | 归一化折扣累计收益 | $\frac{\sum \frac{2^{\text{rel}_i} - 1}{\log_2(i+1)}}{\text{IDCG}}$ |
| MAP | 平均精度均值 | $\frac{1}{Q} \sum \frac{1}{m_j} \sum \text{Precision}(k)$ |

### 7.2 常见质量问题

**1. 各向异性（Anisotropy）问题**
Embedding 向量倾向于聚集在一个小的锥形区域而非均匀分布：

$$
\text{Anisotropy} = \mathbb{E}_{x,y}[\text{cos}(x, y)] \quad \text{(期望余弦相似度)}
$$

理想情况下各向同性（各方向均匀），值接近 0；如果值 > 0.5，说明 Embedding 存在严重各向异性。

**解决方法**：
- **标准化**：减去均值向量
- **Whitening**：白化变换
- **对比学习**：SimCSE 等方法

**2. 维度坍缩（Dimension Collapse）**
部分维度退化为常数，失去表达能力：

```python
def check_dimension_collapse(embeddings, threshold=0.01):
    """检查 Embedding 维度是否坍缩"""
    var_per_dim = embeddings.var(dim=0)
    collapsed_dims = (var_per_dim < threshold).sum().item()
    total_dims = embeddings.shape[1]
    print(f"坍缩维度: {collapsed_dims}/{total_dims} ({collapsed_dims/total_dims*100:.1f}%)")
    return collapsed_dims
```

**3. 突发性（Hubness）问题**
少数向量成为许多其他向量的近邻（Hub），导致检索偏差。

### 7.3 实践中的 Embedding 选择建议

> **Hugo 的决策流程：选择什么 Embedding 模型？**

```
1. 是英文还是中文？
   ↓
   英文 → OpenAI text-embedding-3-small（通用首选）
         sentence-transformers/all-MiniLM-L6-v2（本地部署）
   中文 → BAAI/bge-large-zh-v1.5（首选）
         moka-ai/m3e-base（轻量场景）
   ↓
2. 维度要求？
   1024 维 → 精度优先
   768 维   → 平衡选择
   256 维   → 存储优先（OpenAI 支持动态降维）
   ↓
3. 部署方式？
   云 API → OpenAI / Cohere
   本地   → Sentence Transformers / HuggingFace
   ↓
4. 领域特异性？
   通用领域 → 上述模型即可
   垂直领域 → 在上述模型基础上做领域微调
```

---

## 八、最新进展与趋势（2025-2026）

### 8.1 长文本 Embedding

传统 Embedding 模型有 512 token 的输入限制，新模型支持更长的上下文：

| 模型 | 最大上下文 | 维度 | 发布方 |
|------|-----------|------|--------|
| Voyage-3-large | 32K tokens | 1024 | Voyage AI |
| jina-embeddings-v3 | 8K tokens | 1024 | Jina AI |
| Nomic Embed v2 | 8K tokens | 768 | Nomic AI |
| Cohere Embed v3 | 512 tokens | 1024 | Cohere |

### 8.2 Matryoshka Representation Learning（MRL）

MRL 允许同一个 Embedding 模型生成可变维度的向量，低维是更高维的子集：

$$
\mathbf{z}^{(d)} = \mathbf{z}^{(D)}_{1:d} \quad \text{取前 $d$ 维}
$$

这意味着**一次计算，多种维度可用**，显著降低存储成本。OpenAI 的 `text-embedding-3-small/large` 使用了这一技术。

```python
# 使用 OpenAI 的动态维度
response = client.embeddings.create(
    model="text-embedding-3-large",
    input="Hello world",
    dimensions=512  # 从 3072 降到 512
)
```

### 8.3 多模态 Embedding 的统一

新一代 Embedding 模型同时支持文本、图像、音频和视频：

- **ImageBind**（Meta）：将六种模态对齐到同一向量空间
- **Any-to-Any** 模型（如 Gemini, GPT-4o）：原生支持多种模态的 Embedding
- **GME（General Multimodal Embedding）**：Qwen2-VL 系列的多模态 Embedding

### 8.4 Embedding-as-a-Service（EaaS）

Embedding 服务化趋势：

| 服务 | 免费额度 | 特色 |
|------|---------|------|
| OpenAI | 无 | 质量最高，生态最好 |
| Voyage AI | 免费 2 亿 token | 长文档 Embedding |
| Cohere | 免费 100 万 token/月 | 多语言支持 |
| Jina AI | 免费 100 万 token | 开源模型 |
| Ollama | 免费本地 | 完全离线 |

### 8.5 端侧 Embedding 模型

移动设备上的轻量 Embedding 模型：

- **MobileBERT-based**：< 100MB
- **TinyBERT (4L-312D)**：~55MB
- **ONNX 量化版本**：可将模型压缩至 10-20MB

```bash
# 使用 ONNX 量化
python -m optimum.onnxruntime.quantization \
    --model_id BAAI/bge-small-zh-v1.5 \
    --output ./bge-small-zh-onnx \
    --quantize int8
```

---

## 九、常见问题与踩坑记录 🐾

### 9.1 为什么我的 Embedding 检索效果不好？

**检查清单**：

1. [ ] 模型是否与语言匹配？（中文 ≠ 英文模型）
2. [ ] 是否加了 Query Prefix？（BGE 需要特殊前缀）
3. [ ] 分块策略是否合理？（太大丢失细节，太小丢失上下文）
4. [ ] 是否正确归一化？（内积 vs 余弦）
5. [ ] 向量维度是否匹配？（模型输出 ≠ 索引配置）
6. [ ] 索引参数是否调优？（ef_construction, M, ef）
7. [ ] 是否需要混合搜索？（纯语义在专有名词上可能不如关键词）

### 9.2 性能优化建议

> **Hugo 的经验**：我管理过一个日均 10 万次检索的 RAG 系统，以下是我们踩过的坑和解决方案：

| 问题 | 现象 | 解决方案 |
|------|------|---------|
| 检索延迟高 | 单次查询 > 500ms | 使用 HNSW 索引，调整 ef 参数 |
| 内存不足 | 100 万向量占用 > 10GB | 使用 Product Quantization 压缩到 1-2GB |
| 召回率低 | 找不到相关文档 | 增大 chunk overlap，添加 hybrid search |
| 结果无意义 | 返回不相关的内容 | 调整 Embedding 模型，添加 reranker |
| 冷启动 | 新文档加入后检索不到 | 实时更新索引 vs 定期重建 |

### 9.3 Embedding 的安全考虑

- **向量注入攻击**：恶意构造的查询可能检索到不应暴露的内容
- **隐私泄露**：Embedding 向量可能重建原始数据的近似内容
- **对抗性 Embedding**：微小扰动导致检索结果完全偏离

防御措施：
- Access Control 层对检索结果进行过滤
- 对敏感文档添加 ACL 元数据
- 使用 Differential Privacy 训练 Embedding 模型

---

## 参考资料

1. [Word2Vec: Efficient Estimation of Word Representations in Vector Space](https://arxiv.org/abs/1301.3781) - Mikolov et al., 2013
2. [GloVe: Global Vectors for Word Representation](https://nlp.stanford.edu/projects/glove/) - Pennington et al., 2014
3. [Enriching Word Vectors with Subword Information (FastText)](https://arxiv.org/abs/1607.04606) - Bojanowski et al., 2016
4. [BERT: Pre-training of Deep Bidirectional Transformers](https://arxiv.org/abs/1810.04805) - Devlin et al., 2019
5. [Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks](https://arxiv.org/abs/1908.10084) - Reimers & Gurevych, 2019
6. [CLIP: Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) - Radford et al., 2021
7. [BGE: BAAI General Embedding](https://github.com/FlagOpen/FlagEmbedding) - BAAI, 2023
8. [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147) - Kusupati et al., 2022
9. [FAISS: A Library for Efficient Similarity Search](https://github.com/facebookresearch/faiss) - Facebook Research
10. [HNSW: Efficient and Robust Approximate Nearest Neighbor Search](https://arxiv.org/abs/1603.09320) - Malkov & Yashunin, 2016

---

> 此页面为 [AI 知识体系](/ai/index) 的一部分，内容持续更新中。

