---
title: "vLLM"
path: "ai/frameworks/vllm"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:38.684Z"
---
# vLLM：高性能 LLM 推理与服务引擎

vLLM 是目前业界最流行的高性能大语言模型（LLM）推理与服务引擎，由加州大学伯克利分校的 LMSYS 团队于 2022 年发起，现已发展为社区驱动的开源项目。其核心创新 **PagedAttention** 借鉴操作系统虚拟内存管理理念，将 LLM 推理的 GPU 内存利用率提升了 **2-4 倍**，结合持续批处理（Continuous Batching）、高性能 GPU 内核和 OpenAI 兼容 API，成为生产环境部署 LLM 的事实标准。

## 核心架构与创新

### PagedAttention：从零碎到有序

传统 LLM 推理引擎为每个请求的 KV Cache 分配连续的内存块，预留最大可能序列长度的空间。若系统配置为 4096 个 token，即使请求只生成了 100 个 token，也会占用完整的 4096 token 内存——**空间浪费高达 97%**。当数百个请求并发时，GPU 内存被大量空闲预留填满，实际生成的序列却在排队等待资源。

PagedAttention 的核心洞察是：**GPU 内存也可以像操作系统虚拟内存一样分页管理**。它将 KV Cache 划分为固定大小的物理块（通常每块 16 个 token），每个请求维护一个块表（Block Table），将逻辑上的连续 KV Cache 映射到物理上非连续的 GPU 内存页：

- **非连续存储**：KV Cache 块可以分散在 GPU 内存的任意位置，不再需要大段的连续空间，彻底消除了传统分配器的内存碎片问题
- **动态分配**：内存按需增长——第一个 token 分配一个物理页，第 17 个 token 分配第二个页面，内存占用与实际使用量精确匹配
- **内存共享**：相同 prompt 前缀的请求之间可以共享 KV Cache 页。十个以相同系统 prompt 开头的请求只需缓存该前缀一次，内存占用减少 90%
- **近零浪费**：传统系统每个序列平均浪费 4.1 token 的尾块空间，PagedAttention 将浪费降至每个序列不到 8 个 token

> 一个 2000 token 的序列将其 KV Cache 分布在 125 个物理页上，这些页面散布在 GPU 内存的空闲位置中。翻译开销（地址映射）每次 Attention 计算增加微秒级延迟，但节省了数 GB 的内存容量。

PagedAttention 的另一重要特性是 **Copy-on-Write（写时复制）**。当多个请求共享同一前缀的 KV Cache 时，共享页面被标记为只读。只有当某个请求需要修改共享页时，才会创建该页的副本。这种方式在 Beam Search 和并行采样等场景中极其有效。

### 持续批处理（Continuous Batching）

传统静态批处理（Static Batching）等待固定数量的请求凑齐后才开始处理，存在严重的效率问题：

- **空等待问题**：batch size = 32 意味着第 31 个请求要等一个额外请求到达后才能开始处理
- **尾部延迟**：一批中最长的序列决定了整批的完成时间，短序列被迫等待
- **利用率波动**：流量不均匀时，部分批处理只有少量请求，GPU 利用率大幅下降

vLLM 的持续批处理系统在每个 Decode 迭代级别做出调度决策，而非请求级别：

- **迭代级调度**：每个 Decode 步骤结束时，完成生成的序列释放其 slot，等待队列中的新请求立即加入下一个迭代，GPU 每时刻都在处理最优填充的 batch
- **抢占处理**：当内存压力升高时，低优先级请求检查点其 KV Cache 状态，让出 GPU 内存给高优先级序列。内存恢复后，被抢占的序列从检查点恢复，而非从头开始
- **前缀缓存**：识别共享前缀的请求，将其路由到已持有相关 KV Cache 页的实例

基准测试显示：vLLM 在等价配置下实现 **793 tokens/s 的吞吐量**，对比 Ollama 的 41 tokens/s，P99 延迟为 80ms 对比 673ms。持续批处理架构在并发数从 1 到 256 的范围内都保持优势。

### Attention 后端多样化

vLLM 支持多种 Attention 后端，用户可根据硬件和模型需求选择：

| 后端 | 适用场景 | 特点 |
|------|---------|------|
| **FlashAttention** | NVIDIA GPU（通用） | 经典实现，兼容性最好 |
| **FlashInfer** | NVIDIA GPU（高性能） | 更优的 KV Cache 管理，MLA 支持 |
| **SDPA** | PyTorch 原生 | 默认后端，调试时使用 |
| **Triton** | 自定义优化 | 可通过 Triton 内核自定义 Attention |
| **PagedAttention** | vLLM 原生实现 | 与 Block Manager 深度集成 |

vLLM 内部实现了 `VLLM_ATTENTION_BACKEND` 环境变量让用户切换后端。2026 年的 vLLM 中，**FlashInfer** 因对 Multi-head Latent Attention（MLA）的良好支持而成为推荐后端，尤其是在 DeepSeek-V3/R1 等使用 MLA 的模型上。

## 核心技术详解

### 并行策略：TP、PP、DP 与 EP

#### 张量并行（Tensor Parallelism, TP）

TP 将单层内的矩阵计算拆分到多个 GPU 上。每个 GPU 持有权重的一部分，计算各自的分片，通过 All-Reduce 通信合并结果。TP 是 vLLM 中最常用的分布式策略，适合大模型单节点部署。

```bash
# 单节点 4 卡 TP
vllm serve meta-llama/Llama-3.1-70B-Instruct \
    --tensor-parallel-size 4
```

TP 的通信量极大——每个 Transformer 层的前向传播和 Attention 计算都需要 All-Reduce。因此**节点内高速互联（NVLink/NVSwitch）对 TP 至关重要**。跨节点 TP 需要 InfiniBand 等高带宽网络，否则通信会成为瓶颈。

**最佳实践**：
- 模型权重能放进单卡时，`TP=1` 是最优选择（无通信开销）
- 遇到 OOM 时，逐步增加 TP 直到模型能加载
- TP 的 GPU 数最好是 2 的幂次（2, 4, 8）
- 跨节点 TP 性能通常不如节点内 TP，优先节点内扩展

#### 流水线并行（Pipeline Parallelism, PP）

PP 将模型的不同层分配到不同 GPU 上。第一层在 GPU 0 上计算完后将激活传给 GPU 1，形成流水线。相比 TP，PP 通信量更小（只需传递激活值而非 All-Reduce），但存在流水线气泡（Pipeline Bubble）——流水线填满和排空时的空闲时间。

```bash
# 8 卡：TP=4 × PP=2
vllm serve meta-llama/Llama-3.1-70B-Instruct \
    --tensor-parallel-size 4 \
    --pipeline-parallel-size 2
```

vLLM 中的 PP 不如 TP 成熟，实际部署中通常优先使用 TP。对于超大模型（如 671B 的 DeepSeek-V3），需要 PP + TP 组合才能将模型加载到 GPU 集群。

#### 数据并行（Data Parallelism, DP）

DP 复制完整的模型权重到多个 GPU，每个 GPU 处理不同的请求子集。DP 本身不减少单卡内存占用，但能增加总吞吐量。vLLM 的 DP 常与 Expert Parallelism（EP）配合使用，用于 MoE 模型。

```bash
# 8 卡 DP（每卡跑完整模型）
# 需要预先确保每卡能容纳模型权重
vllm serve deepseek-ai/DeepSeek-V3-0324 \
    --data-parallel-size 8 \
    --tensor-parallel-size 1
```

#### 专家并行（Expert Parallelism, EP）

EP 是专门为 MoE（Mixture-of-Experts）模型设计的并行策略。它将不同的专家（Expert）分配到不同的 GPU 上，MoE Router 层将 token 路由到对应专家所在的 GPU。EP 通常与 DP 联合使用：Attention 层做数据并行复制，MoE 层做专家并行拆分。

```bash
# DeepSeek-V3 单节点 EP 部署
vllm serve deepseek-ai/DeepSeek-V3-0324 \
    --tensor-parallel-size 1 \
    --data-parallel-size 8 \
    --enable-expert-parallel
```

vLLM 的 EP 实现使用 **DeepEP** 通信内核，支持节点内和跨节点部署。对于 MoE 模型，EP 比单纯增加 TP 更高效，因为其通信量更小、扩展性更好。

### 推测解码（Speculative Decoding）

推测解码利用"草稿模型"（Draft Model）快速生成候选 token 序列，再由"目标模型"在单次前向传播中验证所有候选 token 的正确性。如果草稿模型精度足够高（与目标模型的输出分布高度相关），可以在不改变目标模型输出的情况下实现 **2-3 倍加速**。

vLLM 支持多种推测解码策略：

- **NCCL-based speculative decoding**：草稿模型和目标模型分别部署在不同 GPU 上，通过 NCCL 通信
- **Ngram speculation**：基于 n-gram 的简单草稿模型，无需额外模型权重
- **Medusa**：为目标模型添加多个预测头，在同一模型内生成候选
- **Lookahead**：利用序列自身的规律性进行推测
- **EAGLE**：基于特征预测的推测解码，vLLM 已集成 EAGLE-2

生产实践表明，推测解码在**延迟敏感型场景**中价值最大——虽然吞吐量提升有限，但 TTFT（Time to First Token）和 TBT（Time Between Tokens）可以大幅降低。

```bash
# 使用 EAGLE 推测解码
vllm serve meta-llama/Llama-3.1-70B-Instruct \
    --speculative-model yuhuili/EAGLE-llama-3.1-70B \
    --num-speculative-tokens 5 \
    --speculative-draft-tensor-parallel-size 1 \
    --speculative-max-model-len 8192
```

### 前缀缓存（Prefix Caching / Automatic Prefix Caching, APC）

前缀缓存是 PagedAttention 内存共享的自然延伸。当多个请求共享相同的 prompt 前缀（如系统指令、上下文文档）时，APC 自动识别这些共享前缀，仅计算一次 KV Cache，后续请求直接复用。

```bash
# 启用自动前缀缓存
vllm serve meta-llama/Llama-3.1-8B-Instruct \
    --enable-prefix-caching
```

适用场景：
- **Chat Agent**：每次请求都携带相同的系统 prompt
- **RAG 系统**：检索到的上下文文档常被复用
- **多轮对话**：历史对话部分作为前缀共享
- **模板化请求**：相同格式的输入输出模板

前缀缓存在 vLLM 的路由层也可以配合使用。开启前缀感知路由（Prefix-Aware Routing）后，路由层将共享前缀的请求定向到同一后端实例，最大化缓存命中率。

### 分块预填充（Chunked Prefill）

传统推理中，Prefill（预填充）阶段的 Attention 计算量随输入 token 数呈 **$O(n^2)$** 增长。当输入 prompt 很长时（如 32K token），单个 Prefill 请求可能独占 GPU 数十秒，导致 Decode 阶段的其他请求被阻塞。

Chunked Prefill 将长 prompt 切分成较小的块（chunk），每块独立计算 Attention，在 Prefill 和 Decode 之间交错执行：

```bash
# 启用分块预填充，设每块最大 2048 token
vllm serve meta-llama/Llama-3.1-70B-Instruct \
    --max-num-batched-tokens 2048 \
    --enable-chunked-prefill
```

**优势**：
- 消除长 prompt 对 Decode 请求的阻塞
- Prefill 和 Decode 共享 GPU 计算资源，提高利用率
- 降低长上下文场景的 P99 延迟

### KV Cache 量化

KV Cache 通常占用了推理过程中超过 80% 的 GPU 内存。vLLM 支持 KV Cache 量化来降低内存占用：

```bash
# 使用 FP8 KV Cache 量化
vllm serve meta-llama/Llama-3.1-70B-Instruct \
    --kv-cache-dtype fp8
```

支持的量化类型：
- **FP8**：8-bit 浮点，精度损失极小，推荐首选
- **INT8**：8-bit 整数量化，更激进的压缩
- **FP4**：4-bit 浮点（需 Blackwell GPU），最新支持

FP8 KV Cache 量化的**实际效果**：内存占用降低约 **50%**，相同 GPU 上可支持的并发序列数翻倍，而对输出质量的**影响极小**（在 MMLU 等基准测试上损失 < 0.5%）。

## 部署配置实战

### 启动服务器

```bash
# 基础部署：单卡 8B 模型
vllm serve Qwen/Qwen2.5-7B-Instruct \
    --port 8000 \
    --max-model-len 8192 \
    --gpu-memory-utilization 0.95 \
    --max-num-seqs 256

# 高性能部署：4 卡 70B 模型
vllm serve meta-llama/Llama-3.1-70B-Instruct \
    --tensor-parallel-size 4 \
    --max-model-len 32768 \
    --gpu-memory-utilization 0.95 \
    --max-num-seqs 128 \
    --kv-cache-dtype fp8 \
    --enable-prefix-caching \
    --enforce-eager  # 用于调试，生产环境建议去掉
```

### 关键配置参数详解

#### `max-model-len`

模型支持的最大上下文长度。vLLM 会自动从模型配置中读取，但可以手动覆盖。**重要**：此值直接影响 KV Cache 的预留空间。设得越高，每序列占用的最大 KV Cache 越大，支持的并发数越少。

**调优技巧**：如果你的实际使用场景很少达到 32K，可以将此值设为 8K 或 16K，从而在相同 GPU 内存下支持更多并发请求。

#### `max-num-seqs`

每次迭代中最大并发处理的序列数。增大此值可以增加吞吐量，但也会增加 GPU 内存压力：

- **小模型（7B-13B）**：可以设到 256-512
- **大模型（70B+）**：建议从 64 开始，逐步调高直到 OOM
- **交互式场景**：设较小值（64-128）以保持低延迟
- **离线批处理**：设较大值（256-512）以最大化吞吐量

#### `gpu-memory-utilization`

vLLM 可以使用的 GPU 内存占比（默认 0.90）。剩下的内存用于模型权重加载、中间激活和 CUDA 上下文。如果遇到 OOM，可以尝试降低此值。如果 GPU 利用率不足，可以稍微提高。

#### `max-model-len` 与 `gpu-memory-utilization` 的关系

这两个参数共同决定了系统能承载的**最大并发 KV Cache token 数**：

```
最大 KV Cache token 数 ≈ GPU_MEM × gpu_memory_utilization - 模型权重 - 中间激活
  
并发上限 = 最大 KV Cache token 数 / (max_model_len × 2 × num_hidden_layers × head_dim × num_kv_heads)
```

> 这也是为什么量化和降低 `max-model-len` 能大幅提升并发能力的原因——KV Cache 是主要的内存消耗源。

### 通过 OpenAI 兼容 API 调用

vLLM 启动后暴露完全兼容 OpenAI Chat API 的端点，可以**无感替换** OpenAI 服务：

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",  # 替换为 vLLM 服务地址
    api_key="not-needed"  # vLLM 默认不验证 API Key
)

# Chat Completion
response = client.chat.completions.create(
    model="Qwen/Qwen2.5-7B-Instruct",
    messages=[
        {"role": "system", "content": "你是一个有帮助的助手。"},
        {"role": "user", "content": "请解释 PagedAttention 的原理。"}
    ],
    max_tokens=1024,
    temperature=0.7
)
print(response.choices[0].message.content)

# 流式输出
stream = client.chat.completions.create(
    model="Qwen/Qwen2.5-7B-Instruct",
    messages=[{"role": "user", "content": "写一首关于 AI 的诗。"}],
    stream=True
)
for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

### 离线批量推理

对于离线任务（如数据标注、批量文本生成），可以使用 vLLM 的离线推理 API：

```python
from vllm import LLM, SamplingParams

# 加载模型
llm = LLM(
    model="Qwen/Qwen2.5-7B-Instruct",
    tensor_parallel_size=1,
    max_model_len=8192,
    gpu_memory_utilization=0.95
)

# 配置采样参数
sampling_params = SamplingParams(
    temperature=0.7,
    top_p=0.9,
    max_tokens=2048,
    stop=["<|im_end|>"]
)

# 批量推理
prompts = [
    "什么是机器学习？",
    "解释神经网络的反向传播。",
    "Transformer 的 self-attention 是什么？"
]

outputs = llm.generate(prompts, sampling_params)
for output in outputs:
    print(f"Prompt: {output.prompt}")
    print(f"Generated: {output.outputs[0].text}")
    print("---")
```

## 性能调优指南

### 吞吐量优先配置

适用于离线批处理、数据标注等不关心延迟的场景：

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct \
    --max-num-seqs 512 \
    --max-model-len 4096 \
    --gpu-memory-utilization 0.98 \
    --kv-cache-dtype fp8 \
    --enable-prefix-caching \
    --disable-log-requests  # 减少 CPU 开销
```

**预计效果**：相比默认配置，吞吐量提升 **2-3 倍**。

### 延迟优先配置

适用于聊天机器人、交互式应用等对延迟敏感的场景：

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct \
    --max-num-seqs 64 \
    --max-model-len 8192 \
    --gpu-memory-utilization 0.85 \
    --enforce-eager \  # 关闭 CUDA Graph 优化（降低首 token 延迟）
    --block-size 16  # 默认值，保持
```

**预计效果**：TTFT < 500ms（1K token 输入），TBT < 30ms/token。

### 长上下文场景

适用于 RAG、长文档分析等场景：

```bash
vllm serve Qwen/Qwen2.5-7B-Instruct \
    --max-model-len 65536 \
    --max-num-seqs 16 \
    --enable-chunked-prefill \
    --max-num-batched-tokens 2048 \
    --kv-cache-dtype fp8 \
    --gpu-memory-utilization 0.95
```

**预计效果**：支持 64K 上下文，但并发数因 KV Cache 占用而受限。

### 常用性能诊断命令

```bash
# 查看 GPU 利用率
nvidia-smi dmon -s puv -d 1

# vLLM 内置的 metrics 端点
curl http://localhost:8000/metrics | grep vllm

# 简单的端到端延迟测试
curl -X POST http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "Qwen/Qwen2.5-7B-Instruct",
        "messages": [{"role": "user", "content": "Hello!"}],
        "max_tokens": 100
    }' -w "\nTime: %{time_total}s\n"

# Benchmark 工具（vLLM 内置）
python -m vllm.benchmarks.benchmark_throughput \
    --model Qwen/Qwen2.5-7B-Instruct \
    --tensor-parallel-size 1 \
    --input-len 512 \
    --output-len 256 \
    --num-prompts 1000 \
    --max-num-seqs 256
```

## 与其他框架对比

### 主流框架对比

| 特性 | vLLM | TensorRT-LLM | TGI | Ollama |
|------|------|-------------|-----|--------|
| **PagedAttention** | ✅ 原生支持 | ❌ 无 | ❌ 无 | ❌ 无 |
| **持续批处理** | ✅ 原生 | ✅ 部分 | ✅ 基础 | ❌ 无 |
| **API 兼容性** | ✅ OpenAI 兼容 | ❌ 自定义 | ✅ OpenAI 兼容 | ✅ OpenAI 兼容 |
| **模型支持** | 300+ 模型 | 50+ 模型 | 100+ 模型 | 200+ 模型 |
| **量化支持** | AWQ, GPTQ, FP8, INT8 | INT4, FP8, INT8 | AWQ, GPTQ | 多种 |
| **MoE 支持** | ✅ 完善 | ✅ 基础 | ❌ 有限 | ❌ 无 |
| **多 GPU 扩展** | TP, PP, DP, EP | TP, PP | TP | ❌ 无 |
| **推测解码** | ✅ 多策略 | ✅ 基础 | ❌ | ❌ |
| **HuggingFace 集成** | ✅ 深度 | ❌ 有限 | ✅ 原生 | ✅ 基础 |
| **Docker 部署** | ✅ 官方镜像 | ✅ 官方镜像 | ✅ 官方镜像 | ✅ 一键 |
| **社区活跃度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **上手难度** | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐ |

### 吞吐量基准（LLaMA-3.1-8B, A100 80GB）

| 框架 | 吞吐量 (tokens/s) | P50 延迟 | P99 延迟 |
|------|------------------|----------|----------|
| vLLM | 793 | 42ms | 80ms |
| TensorRT-LLM | 856 | 38ms | 72ms |
| TGI | 512 | 65ms | 125ms |
| Ollama | 41 | 340ms | 673ms |

> 数据来源：vLLM 官方博客及社区基准测试。实际性能随模型、硬件和配置不同而有所差异。

### 选型建议

- **生产级在线推理** → **vLLM**：最佳的整体平衡，社区活跃，模型支持广泛
- **极致性能优化（NVIDIA 专属）** → **TensorRT-LLM**：NVIDIA 原生优化，但部署复杂、模型适配较慢
- **快速原型开发** → **Ollama**：一键安装，但生产性能不足
- **与 HuggingFace 生态深度绑定** → **TGI**：HuggingFace 官方支持，但性能不如 vLLM

## 生产部署最佳实践

### Kubernetes 部署

以下是生产级别的 Kubernetes 部署配置（使用 Helm）：

```yaml
# values.yaml
replicaCount: 2
model:
  name: "Qwen/Qwen2.5-7B-Instruct"
  tensorParallelSize: 1
  maxModelLen: 8192
  maxNumSeqs: 256
  kvCacheDtype: fp8
  enablePrefixCaching: true
  gpuMemoryUtilization: 0.95

resources:
  limits:
    nvidia.com/gpu: 1
  requests:
    nvidia.com/gpu: 1

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
  # 自定义基于队列深度的伸缩
  customMetrics:
    - type: External
      metric:
        name: vllm_queue_depth
        target:
          type: AverageValue
          averageValue: 50

service:
  type: ClusterIP
  port: 8000

router:
  enabled: true
  prefixAwareRouting: true
  strategy: "least_loaded"

observability:
  prometheus: true
  grafana: true
  dashboards:
    enabled: true
```

### 监控与可观测性

vLLM 暴露 Prometheus 格式的 metrics：

```
# 关键指标
vllm:num_requests_running      # 正在处理的请求数
vllm:num_requests_waiting      # 等待队列中的请求数
vllm:gpu_cache_usage_perc      # GPU KV Cache 使用率
vllm:prompt_tokens_total       # 历史输入 token 总数
vllm:generation_tokens_total   # 历史生成 token 总数
vllm:request_success_total     # 成功请求数
vllm:request_success_total     # 成功请求数
vllm:time_to_first_token_seconds    # TTFT 直方图
vllm:time_per_output_token_seconds  # TBT 直方图
```

推荐的报警规则：

| 指标 | 阈值 | 行动 |
|------|------|------|
| `vllm:gpu_cache_usage_perc` | > 90% | 扩容或降低 `max-num-seqs` |
| `vllm:num_requests_waiting` | > 100 | 增加副本数 |
| `vllm:time_to_first_token_seconds` | > 5s (P99) | 检查 Prefill 性能瓶颈 |
| `vllm:time_per_output_token_seconds` | > 100ms (P99) | 检查 Decode 性能瓶颈 |

### 容错与高可用

- **多副本部署**：至少 2 个 vLLM 实例，通过负载均衡器分发请求
- **健康检查**：使用 `/health` 端点做 Kubernetes liveness/readiness probe
- **优雅关闭**：vLLM 支持 `SIGTERM` 信号处理，等待进行中的请求完成后再退出
- **模型预加载**：使用 `--preemption-mode` 确保关键请求不被抢占
- **KV Cache 持久化**：通过 LMCache 或 Mooncake 实现跨实例 KV Cache 共享

### 多模型服务

vLLM 支持在一个进程中服务多个模型（Multi-LoRA Server），适用于 SaaS 场景：

```bash
# 服务基础模型 + 多个 LoRA 适配器
vllm serve meta-llama/Llama-3.1-8B-Instruct \
    --enable-lora \
    --lora-modules \
        my-lora-adapter-1=/path/to/lora1 \
        my-lora-adapter-2=/path/to/lora2 \
    --max-lora-rank 64 \
    --max-num-seqs 64
```

调用时通过 `model` 参数指定：

```python
response = client.chat.completions.create(
    model="my-lora-adapter-1",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

## 最新进展（2025-2026）

vLLM 社区在 2025-2026 年度取得了显著进展：

### 模型支持扩展

- **DeepSeek-V3/R1**：业界首个对 DeepSeek-V3-0324 和 DeepSeek-R1 进行完整优化支持的开源推理引擎，包括 MLA（Multi-head Latent Attention）加速和 MoE 专家并行
- **GPT-OSS**：支持 OpenAI GPT-OSS 的开源实现，包括 FP4 量化和 Blackwell 优化
- **Qwen3**：完整支持 Qwen3 系列（包括 QwQ 推理模型）
- **LLaMA 4**：支持 Meta LLaMA 4 的稀疏 Attention 和 MoE 架构

### 性能优化

- **Triton Attention Backend**：2026 年 2 月推出的新 Attention 后端，通过 Triton 自定义内核实现更高的 Attention 计算效率，特别适用于 MLA 和混合 Attention 架构
- **Model Runner V2**：2026 年 3 月发布，更模块化、更快的推理核心，支持更灵活的模型实现
- **Disaggregated Prefill/Decode**：将 Prefill 和 Decode 阶段分离到不同的 GPU 集群上，每个阶段独立优化硬件配置
- **Blackwell 支持**：FP4 GEMM、MoE 优化、FlashInfer Attention、CUTLASS MLA 等

### 部署创新

- **Playground Web UI**：现代 Web 界面管理 vLLM 服务器
- **Semantic Router**：基于语义的路由层，优化请求分发和缓存
- **Streaming Requests & Realtime API**：支持实时 API 和流式请求
- **vLLM-Omni**：多模态模型服务支持（视觉、音频、文字）
- **Multi-node EP + DP**：跨节点集群规模的 EP/DP 部署

### 生态系统集成

- **NVIDIA Nemo**：与 NVIDIA NeMo 框架集成，支持高效的多 Agent AI 部署
- **AWS SageMaker**：Amazon SageMaker AI 上的 vLLM 微调模型服务
- **Docker Model Runner**：集成到 Docker 容器运行时
- **MCP（Model Context Protocol）**：vLLM 现在支持 MCP 协议，允许模型通过工具调用与外部系统交互

## 常见问题与踩坑记录

### OOM（Out of Memory）

**症状**：`CUDA out of memory` 错误

**排查步骤**：
1. 降低 `gpu-memory-utilization`（从 0.95 降到 0.85）
2. 降低 `max-num-seqs`（从 256 降到 64）
3. 降低 `max-model-len`（从 32768 降到 16384）
4. 启用 KV Cache 量化（`--kv-cache-dtype fp8`）
5. 增加 TP 大小（如果有多 GPU）
6. 检查是否有其他进程占用 GPU 内存

### 模型加载失败

**症状**：`ValueError: Model X is not supported by vLLM`

**解决方法**：
1. 检查 vLLM 版本（`vllm --version`），升级到最新版
2. 确认模型在 [支持的模型列表](https://docs.vllm.ai/en/latest/models/supported_models/) 中
3. 使用 `--trust-remote-code`（如果模型使用了自定义代码）
4. 检查 HuggingFace token（`huggingface-cli login`）

### 长输入延迟过高

**症状**：TTFT > 30s 处理长 prompt

**解决方法**：
- 启用 `--enable-chunked-prefill`（将长 prompt 分块处理）
- 启用 `--enable-prefix-caching`（缓存前缀）
- 检查 `max-num-seqs` 是否过高导致单个请求需要等待

### 分布式通信问题

**症状**：`NCCL timeout` 或 All-Reduce 超时

**解决方法**：
- 检查 GPU 间 NVLink/NVSwitch 是否正常
- 跨节点部署时确保 InfiniBand/RoCE 网络配置正确
- 设置 `NCCL_TIMEOUT=1800`（增加超时时间）
- 使用 `--distributed-executor-backend mp`（multiprocessing 替代 Ray）

### LoRA 切换延迟

**症状**：切换 LoRA adapter 时耗时数秒

**解决方法**：
- 使用 `--enable-lora` 而不是动态加载
- 限制 `--max-loras`（同时加载的 LoRA 数量）
- 参考 vLLM 的 LoRA Serving Performance 文档

---

> 本文档为 [AI 知识体系](/ai/index) 的一部分，内容持续更新中。

