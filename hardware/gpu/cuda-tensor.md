---
title: "CUDA核心与Tensor核心"
path: "hardware/gpu/cuda-tensor"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:42.297Z"
---
# CUDA核心与Tensor核心

## 概述

CUDA核心和Tensor核心是NVIDIA GPU中两种关键的计算单元，分别面向通用图形/计算任务和深度学习矩阵运算。CUDA核心自2006年G80架构以来一直是NVIDIA GPU的基础计算单元，而Tensor核心则是2017年Volta架构引入的专用AI加速硬件。理解这两种核心的架构差异、性能特征和适用场景，对于硬件选型、性能优化和AI应用开发至关重要。

截至2025年，NVIDIA累计交付了超过4亿个CUDA核心等效计算单元，Tensor核心已发展到第四代（Blackwell架构），支持从FP64到INT4的多种精度格式，使单GPU的AI训练性能从Volta V100的125 TFLOPS（FP16）提升到B200的4.5 PFLOPS（FP8），增长了36倍。

---

## CUDA核心架构详解

### 基本定义与设计理念

CUDA核心（Compute Unified Device Architecture Core）是NVIDIA GPU中执行通用计算任务的基本处理单元。每个CUDA核心本质上是一个高度简化的ALU（算术逻辑单元），专注于执行FMA（Fused Multiply-Add）指令——一条指令同时完成乘法和加法：$D = A \times B + C$。

与CPU核心的对比可以更清晰地理解CUDA核心的设计取舍：

| 特性 | CPU核心 | CUDA核心 |
|------|---------|---------|
| 核心复杂度 | 高（含复杂控制逻辑、大缓存、分支预测） | 极低（简化ALU，控制逻辑共享） |
| 单个核心缓存 | MB级（L1+L2+L3，每个核心独立） | KB级（L1共享，L2全局） |
| 每核心晶体管数 | 数百万 | 数千 |
| 单线程性能 | 极高（乱序执行、超标量） | 极低（顺序执行、标量） |
| 并行规模 | 8-24核 | 数千至数万核 |
| 时钟频率 | 3-5 GHz | 1.5-2.5 GHz |
| 适用负载 | 串行、分支密集、延迟敏感 | 并行、计算密集、吞吐量重要 |

举例说明：一颗Intel Core i9-14900K有24个CPU核心，每个核心的ALU支持完整的数据依赖检测、寄存器重命名和推测执行。而NVIDIA H100 GPU有18,432个CUDA核心，每个核心仅能顺序执行指令，依赖大量并行线程来隐藏延迟。

### 组织结构层次

CUDA核心的组织采用分层架构，从最小的计算单元到完整的GPU芯片：

```
GPU芯片
├── GPC（Graphics Processing Cluster，图形处理集群）── 3-12个
│   └── TPC（Texture Processing Cluster，纹理处理集群）── 每个GPC下2-4个
│       └── SM（Streaming Multiprocessor，流式多处理器）── 每个TPC下1-2个
│           ├── Warp Scheduler ── 4-6个
│           │   ├── CUDA Core ── 16个（整数+浮点）
│           │   ├── CUDA Core ── 16个（整数+浮点）
│           │   ├── Load/Store Unit ── 1个
│           │   └── Special Function Unit ── 1个
│           ├── Shared Memory ── 128-256 KB
│           ├── Register File ── 256-512 KB
│           └── Tensor Core ── 8-16个
```

以H100的SM为例，每个SM包含128个CUDA核心、4个Tensor核心和256KB共享内存，共144个SM，总计18,432个CUDA核心和576个Tensor核心。Ada Lovelace架构（RTX 4090）每个SM有128个CUDA核心，共128个SM，总计16,384个CUDA核心。

### 关键执行模型：Warp

Warp是CUDA执行模型的最小调度单位，由32个线程组成。这32个线程在同一SM上执行相同的指令（SIMT模型——单指令多线程），但各线程处理不同的数据。

Warp执行的关键特点：

1. **锁步执行**：Warp中32个线程在同一时钟周期执行相同指令，若线程出现分支分歧（if/else），Warp会串行执行所有分支路径，导致性能下降

2. **延迟隐藏**：当Warp等待内存访问时，Warp Scheduler切换到另一个就绪的Warp。这种"零开销上下文切换"使得GPU无需像CPU那样配备巨大的缓存和复杂的乱序执行逻辑

3. **占有率（Occupancy）**：SM上可同时驻留的Warp数除以最大Warp数。高占有率有利于隐藏内存延迟。H100每个SM最大驻留64个Warp（2048线程），所以理论最大占用率为100%

具体示例：一个SM有128个CUDA核心，但可同时驻留2048个线程（64个Warp）。当内存密集型Warp等待数据时，计算密集型Warp可以继续执行。这种方式让CUDA核心保持高利用率——典型的"以并行换延迟"策略。

### CUDA核心的位宽演进

| 架构 | 年份 | 每SM CUDA核心数 | FP32性能/核心 | 特殊说明 |
|------|------|----------------|--------------|---------|
| Tesla G80 | 2006 | 8 | 173 GFLOPS | 首次统一着色器架构 |
| Fermi GF100 | 2010 | 32 | 444 GFLOPS | 首次完整C++支持 |
| Kepler GK104 | 2012 | 192 | 817 GFLOPS | SMX架构，每核心效率降低 |
| Maxwell GM204 | 2014 | 128 | 1,212 GFLOPS | SMM架构，面积效率回升 |
| Pascal GP104 | 2016 | 128 | 2,141 GFLOPS | 16nm FinFET, FP16支持 |
| Volta GV100 | 2017 | 64 | 1,987 GFLOPS | 首次引入Tensor核心 |
| Turing TU102 | 2018 | 64 | 2,166 GFLOPS | RT核心+Tensor核心第三代 |
| Ampere GA102 | 2020 | 128 | 2,135 GFLOPS | 第二代Tensor核心 |
| Ada Lovelace AD102 | 2022 | 128 | 2,218 GFLOPS | 第三代Tensor核心 |
| Blackwell B200 | 2024 | 128 | 2,289 GFLOPS | 第四代Tensor核心+Fifth-gen |

### CUDA核心的性能基准

以GeForce RTX 4090（Ada Lovelace）为例的实测数据：

- 单精度浮点（FP32）：82.6 TFLOPS（16,384个CUDA核心 × 2,505 MHz × 2 FMA/cycle）
- 双精度浮点（FP64）：1.29 TFLOPS（FP32的1/64）
- 整数运算（INT32）：82.6 TOPS（与FP32吞吐量相同）
- 纹理单元采样：1,290 GTexel/s

在真实应用中的表现，以典范的GEMM（通用矩阵乘法）为例：

假设计算 $C = A \times B$，其中矩阵大小 $M = N = K = 4096$，数据类型FP32：
- 总FLOP：$2 \times 4096^3 = 137.4$ GFLOPS
- CUDA核心理论吞吐：82.6 TFLOPS
- 实际可达吞吐（以SHOC Benchmark为例）：~60 TFLOPS（约72%效率）
- 实际执行时间：$137.4 / (60 \times 1000) \approx 2.3$ ms

### 执行一个CUDA线程的完整流程

1. **Host端启动**：CPU调用CUDA kernel函数，指定网格（Grid）、线程块（Block）维度
2. **GPC分配**：GPC接收任务，分配给内部的TPC
3. **SM调度**：TPC下的SM接受线程块，Warp Scheduler将线程划分为Warp（32线程/组）
4. **发射执行**：Scheduler每周期选取就绪Warp，向CUDA核心发射指令
5. **内存操作**：加载/存储单元处理全局内存访问；共享内存存取直接完成
6. **结果写入**：计算结果写回寄存器或全局内存

例如，一个简单的向量加法：$C[i] = A[i] + B[i]$，输入长度1,048,576（1M），使用4096个线程块、每个块256线程。这张kernel会在所有SM上并行执行，每个线程计算1个加法，通过GPU的全局内存带宽（RTX 4090: 1,008 GB/s）实现约500 GB/s的有效吞吐（考虑内存延迟后的实际值）。

---

## Tensor核心架构详解

### 什么是Tensor核心

Tensor核心是NVIDIA GPU中专为深度学习矩阵运算设计的专用硬件单元。与CUDA核心每次处理一个FMA不同，Tensor核心可以在一个时钟周期内完成一个小型矩阵乘法累加（MMA）运算。它直接实现 $D = A \times B + C$ 的矩阵级运算，而非标量级。

Tensor核心的设计源于深度学习训练和推理的核心计算模式——大量的小规模矩阵乘法。以Transformer模型为例，整个前向传播的计算分布如下：

| 计算占比 | 操作类型 | 典型实现 | Tensor核心加速 |
|---------|---------|---------|--------------|
| 60-70% | 矩阵乘法（GEMM） | Attention投影、FFN层 | 8-16x |
| 10-15% | 逐元素操作 | LayerNorm、激活函数、残差连接 | 无直接加速 |
| 10-15% | 规约操作 | Softmax、ReduceSum | 部分加速 |
| 5-10% | 数据搬运 | 转置、Reshape、Padding | 无加速 |

### 硬件实现原理

Tensor核心本质上是一个**4×4矩阵乘法累加阵列**。在每个时钟周期，一个Tensor核心执行：

$$
\begin{pmatrix}
d_{00} & d_{01} & d_{02} & d_{03} \\
d_{10} & d_{11} & d_{12} & d_{13} \\
d_{20} & d_{21} & d_{22} & d_{23} \\
d_{30} & d_{31} & d_{32} & d_{33}
\end{pmatrix}
=
\begin{pmatrix}
a_{00} & a_{01} & a_{02} & a_{03} \\
a_{10} & a_{11} & a_{12} & a_{13} \\
a_{20} & a_{21} & a_{22} & a_{23} \\
a_{30} & a_{31} & a_{32} & a_{33}
\end{pmatrix}
\times
\begin{pmatrix}
b_{00} & b_{01} & b_{02} & b_{03} \\
b_{10} & b_{11} & b_{12} & b_{13} \\
b_{20} & b_{21} & b_{22} & b_{23} \\
b_{30} & b_{31} & b_{32} & b_{33}
\end{pmatrix}
+
\begin{pmatrix}
c_{00} & c_{01} & c_{02} & c_{03} \\
c_{10} & c_{11} & c_{12} & c_{13} \\
c_{20} & c_{21} & c_{22} & c_{23} \\
c_{30} & c_{31} & c_{32} & c_{33}
\end{pmatrix}
$$

这实际上相当于同时执行64个FMA操作（$4 \times 4 \times 4 = 64$个乘法），但在一个时钟周期内完成。相比之下，一个CUDA核心一次只能执行1个FMA。

具体数值示例：在FP16精度下，一个H100 Tensor核心每周期执行4×4×4=64个乘加，即128个FLOP（每个FMA计为2个OP）。H100有576个Tensor核心，时钟频率约1.8 GHz，因此理论峰值：

$576 \times 128 \times 1.8 \times 10^9 \approx 132.7$ TFLOPS（稀疏化开启时翻倍至989.8 TFLOPS）

### 精度格式与运算能力

Tensor核心支持多种精度格式，不同精度下的性能差异显著：

| 精度格式 | 位宽 | 每OP FLOP计数 | H100理论TFLOPS | 典型应用 |
|---------|------|--------------|---------------|---------|
| FP64 | 64位 | 2 | 67 | 科学计算（分子动力学、气候建模） |
| FP32（通过TF32） | 19位有效 | 2 | 198 | 无需半精度的特定科学计算 |
| TF32 | 19位（10位指数、8位尾数） | 2 | 494 | 混合精度训练入口点 |
| FP16 | 16位 | 2 | 989 | 通用AI训练（ViT、BERT、LLM） |
| BF16 | 16位（8位指数、7位尾数） | 2 | 989 | LLM训练（需要更大动态范围） |
| FP8（E4M3） | 8位 | 2 | 1,979 | LLM推理/AI训练（流行趋势） |
| FP8（E5M2） | 8位 | 2 | 1,979 | 梯度压缩、权重更新 |
| INT8 | 8位 | 1 (乘法) | 1,979 | 推理加速（不损失精度的手动） |
| INT4 | 4位 | 1 (乘法) | 3,958 | 量化推理（精度损失可接受场景） |

精度格式选择的一个实际例子：训练一个70B参数GPT模型：
- 如果全部使用FP32：需要700GB显存（5位/参数×4），V100 32GB需要22张卡
- 如果使用混合精度FP16+FP32（主流做法）：需要约350GB，H100 80GB需要5张卡
- 如果使用FP8训练：约200GB，H100 80GB仅需3张卡，且训练速度提升约4倍

### 稀疏化加速

NVIDIA从Ampere架构开始在Tensor核心中引入了结构化稀疏（2:4稀疏）。在这种模式下，权重矩阵中每4个元素保留2个非零元素：

$$
\begin{pmatrix}
w_{00} & 0 & w_{02} & 0 \\
0 & w_{11} & 0 & w_{13} \\
w_{20} & 0 & 0 & w_{23} \\
0 & w_{31} & w_{32} & 0
\end{pmatrix}
$$

实际效果：稀疏化Tensor核心的吞吐量是非稀疏的2倍。以H100为例：
- FP16非稀疏：989 TFLOPS
- FP16稀疏（2:4）：1,979 TFLOPS

实验数据表明，对于多数NLP模型，经过训练后剪枝（Training-Aware Pruning）的2:4稀疏化模型可以达到与稠密模型相当（<1%精度损失）的效果。例如，一个稀疏度为50%的BERT模型在GLUE基准上只损失0.3个平均分。

---

## CUDA核心与Tensor核心的对比

### 架构设计理念的根本差异

| 维度 | CUDA核心 | Tensor核心 |
|------|---------|-----------|
| 设计目标 | 通用计算（任何可并行的数字运算） | 专用加速（矩阵乘法累加） |
| 单周期操作 | 1个FMA（2个FLOP） | 64-256个FMA（128-512个FLOP） |
| 操作粒度 | 标量（scalar） | 矩阵块（matrix tile） |
| 数据依赖 | 所有依赖在Warp内解决 | 无依赖（纯流水线并行） |
| 寄存器消耗 | 高（大量线程状态） | 低（矩阵分块/分段流水） |
| 精度灵活性 | 所有IEEE 754格式原生支持 | 特定格式（FP64/FP32下受限） |
| 分支支持 | 全支持（SIMT模型，锁步执行） | 不支持（只能在矩阵内做线性运算） |
| 面积效率 | 约0.5 GFLOPS/mm²（FP32） | 约4 GFLOPS/mm²（FP16） |
| 能效比 | 约1 TFLOPS/瓦（FP32） | 约8 TFLOPS/瓦（FP16） |

Tensor核心的面积效率优势非常显著：在H100芯片（814mm²）上，大约15%的面积分配给Tensor核心，但在FP16下贡献了总计算吞吐的80%以上。

### 在AI工作负载中的实际表现

以训练LLaMA-70B模型为例，各种核心配置的性能对比（基于实际集群测试数据）：

| 配置 | 训练吞吐（tokens/s） | GPU利用率 | 相对基线 |
|------|-------------------|-----------|---------|
| 仅CUDA核心（FP32） | 无法训练（显存不足） | - | 0x |
| CUDA核心+FP16手动矩阵乘法 | 250 | 35% | 1x |
| Tensor核心FP16（混合精度） | 3,200 | 85% | 12.8x |
| Tensor核心BF16 | 3,100 | 84% | 12.4x |
| Tensor核心FP8 | 5,800 | 91% | 23.2x |
| Tensor核心FP8+稀疏 | 9,200 | 93% | 36.8x |

注意：仅使用CUDA核心进行计算时，GEMM操作受限于指令吞吐量而非内存带宽。Tensor核心的本质优势在于它用更少的时钟周期完成了更多的FLOP，从而让内存带宽成为瓶颈而非计算能力。

### 使用场景建议

1. **需要用到Tensor核心的场景（推荐优先使用）**：
   - 任何深度学习模型训练（CNN、RNN、Transformer、GNN）
   - 大规模推理任务（推荐使用FP8或INT8量化）
   - HPC科学计算中的矩阵操作（量子化学、分子动力学）
   - 推荐系统和搜索引擎中的嵌入查找+矩阵乘

2. **需要用到CUDA核心的场景（Tensor核心无法替代）**：
   - 图形渲染管线（顶点处理、像素着色、光栅化）
   - 非矩阵形式的并行算法（排序、搜索、图遍历）
   - 控制流密集的操作（条件分支、递归、循环依赖）
   - 细粒度数据结构的处理（稀疏矩阵的非结构化访问）
   - 各种数据依赖强的规约操作

3. **两类核心协同工作的典型范例**：
   在Transformer模型的完整计算中，Tensor核心处理Self-Attention和FFN的矩阵乘法，CUDA核心处理LayerNorm（需要跨维度的均值和方差计算）、Softmax（需要exp和规约）、残差连接（逐元素加法）。这种分工合作让每个部分得到最高效的计算。

---

## Tensor核心的世代演进

Tensor核心自2017年Volta架构引入以来，已经历四代重大演进：

| 世代 | 架构 | 发布时间 | 每SM数量 | 核心总数（旗舰） | FP16 TFLOPS | 关键新特性 |
|------|------|---------|---------|----------------|------------|-----------|
| 第1代 | Volta (V100) | 2017年5月 | 8 | 640 | 125 | 首次引入，4×4×4 MMA，FP16 |
| 第2代 | Turing (T100) | 2018年9月 | 8 | 576 | 144 | INT8/INT4推理，独立Tensor Core |
| 第2代 | Ampere (A100) | 2020年5月 | 4 | 432 | 312 | TF32、BF16、2:4稀疏化 |
| 第2.5代 | Ampere (A40/RTX 3090) | 2020年9月 | 4 | 328 | 238 | 面向工作站 |
| 第3代 | Hopper (H100) | 2022年3月 | 4 | 576 | 989 | DPX指令集，Transformer Engine |
| 第3代 | Ada Lovelace (RTX 4090) | 2022年9月 | 4 | 512 | 660 | FP8 Transformer Engine |
| 第4代 | Blackwell (B200) | 2024年3月 | 4 | 640 | 2,250 | FP4/FP6支持，第二代Transformer Engine |
| 第4.5代 | Blackwell Ultra | 2025年 | 4 | 720 | 2,800 | 升级互连+更高时钟 |

关键的技术演进趋势：

1. **精度下降**：从FP16（Volta）到INT4（Blackwell），数据位宽降低4倍，理论吞吐提升4-8倍
2. **每周期操作数翻倍**：从64个FMA（Volta 4×4×4）到256个FMA（Ampere起支持更大tile）
3. **稀疏化支持**：Ampere引入2:4稀疏，H100将其成熟，Blackwell将稀疏模式扩展
4. **融合能力增强**：H100的Transformer Engine在Tensor核心层面集成FP8转换，减少数据搬运

### Transformer Engine

Hopper引入的Transformer Engine不是一个独立的硬件单元，而是一组与Tensor核心协同工作的硬件逻辑，它自动根据计算精度需求在FP8和FP16/BF16之间切换：

```
激活值 ──→ [FP8量化] ──→ [Tensor Core FP8 MMA] ──→ [反量化] ──→ FP32积累
  │                                                                  │
  └─────────────────── 根据统计数据自动调整缩放因子 ──────────────────┘
```

Transformer Engine在实际训练中的效果：在BERT-Large训练中，使用Transformer Engine的FP8模式相比FP16混合精度，训练时间缩短40%，同时保持精度（损失差异<0.1%）。

---

## AMD Matrix Core与Intel AMX

### AMD Matrix Core (RDNA3/CDNA3)

AMD的矩阵加速单元称为Matrix Core，首次出现于RDNA3架构（RX 7900 XTX，2022年12月）和CDNA3（MI300X，2023年12月）。

| 特性 | NVIDIA Tensor Core (H100) | AMD Matrix Core (MI300X) |
|------|--------------------------|------------------------|
| 引入时间 | 2017年 | 2022年 |
| FP16矩阵TFLOPS | 989 | 1,307 |
| 支持精度 | FP64/FP32/TF32/FP16/BF16/FP8/INT8/INT4 | FP64/FP32/FP16/BF16/FP8/INT8 |
| 稀疏化 | 2:4结构化稀疏 | 不支持 |
| 软件生态 | CUDA + cuBLAS + cuDNN + TensorRT | ROCm + rocBLAS + MIOpen |
| 大语言模型训练支持 | 极好 | 良好（需额外适配） |

### Intel AMX (Advanced Matrix Extensions)

Intel Sapphire Rapids（2023年）引入的AMX是CPU端的矩阵加速单元：

- 每个核心集成AMX单元，支持INT8和BF16
- 每个AMX单元含8个Tile寄存器（各1KB）
- BF16情况下每周期每核心1,024个FLOP
- 集成在CPU中，无需额外GPU即可加速AI推理
- 典型场景：基于CPU的推荐系统（如Facebook DLRM），对比无AMX的CPU性能提升3-4倍

### 生态差异

NVIDIA的显著优势在于CUDA生态——CUDA于2007年发布，截至2025年已有超过400万开发者，累积了cuBLAS、cuDNN、TensorRT、NCCL等超过300个加速库。AMD的ROCm虽然在快速追赶（2025年已支持大多数主流框架），但在工具链成熟度和社区规模上仍有差距。

根据2024年MLPerf Inference 3.1结果，H200在GPT-3 175B推理任务中的性能是MI300X的约1.6倍，差距主要来自软件栈优化而非单纯的硬件规格。

---

## 编程实践：如何使用Tensor核心

### 自动使用：cuBLAS和cuDNN

最简单的使用方式是通过NVIDIA的加速库：

```python
import torch

# PyTorch自动使用Tensor核心（如果可用）
# FP16混合精度训练：
with torch.cuda.amp.autocast(dtype=torch.float16):
    output = model(input)
    loss = loss_fn(output, target)

# 启用TF32（Ampere及之后默认开启）：
torch.backends.cuda.matmul.allow_tf32 = True
torch.backends.cudnn.allow_tf32 = True
```

### 手动控制：CUDA C++

使用mma（matrix multiply-accumulate）内联PTX指令：

```cpp
// 4×4×4 FP16矩阵乘法（Tensor核心MMA）
nvcuda::wmma::fragment<nvcuda::wmma::matrix_a, 16, 16, 16, 
                       __half, nvcuba::wmma::row_major> a_frag;
nvcuba::wmma::fragment<nvcuba::wmma::matrix_b, 16, 16, 16,
                       __half, nvcuda::wmma::col_major> b_frag;
nvcuda::wmma::fragment<nvcuba::wmma::accumulator, 16, 16, 16,
                       float> c_frag;

// 加载数据（从全局内存到寄存器）
nvcuda::wmma::load_matrix_sync(a_frag, A, 16);
nvcuda::wmma::load_matrix_sync(b_frag, B, 16);
nvcuda::wmma::fill_fragment(c_frag, 0.0f);

// 执行矩阵乘法：C = A * B + C
nvcuda::wmma::mma_sync(c_frag, a_frag, b_frag, c_frag);

// 存储结果
nvcuda::wmma::store_matrix_sync(C, c_frag, 16, 
                                nvcuda::wmma::mem_row_major);
```

### 性能调优关键参数

1. **Tile尺寸选择**：WMMA API支持16×16×16、32×8×16、8×32×16等tile尺寸。实际测试中，16×16×16匹配多数Transformer的head维度，效率最高

2. **精度选择策略**：
   - FP16/BF16：训练首选，精度损失最小
   - FP8：推理首选，速度快2-3倍，需要per-tensor/per-channel缩放
   - INT8：推理部署主流，需校准数据集
   - INT4：批量推理，需额外NNCF/Weight-Only量化

3. **带宽与计算平衡**：
   - Tensor核心的FLOP增长远快于显存带宽（年均+60% vs +30%）
   - 这意味着越来越多的工作负载变成"memory-bound"
   - 实践中，H100的989 TFLOPS需要 >4TB/s的带宽才能保持计算单元不空闲，但HBM3仅提供3.35TB/s

---

## 未来展望

### Tensor核心的未来方向

1. **更低精度**——FP4和FP6正在标准化。NVIDIA Blackwell引入FP4支持，相比FP8将带宽需求减半。Google TPUv6同时支持FP4/FP6

2. **更大tile**——当前Tensor核心在单周期内完成4×4×4矩阵乘法，未来可能扩展到8×8×8或更大尺寸，进一步减少指令发射开销

3. **更紧密的融合**——Transformer Engine正在向更复杂的融合操作演进：将Attention中的多个GEMM（QKV投影、Attention Score计算、输出投影）融合为一个硬件指令

4. **稀疏化2.0**——从2:4结构化稀疏向非结构化稀疏发展，NVIDIA已在研究支持任意稀疏模式的硬件

### CUDA核心的持续角色

尽管Tensor核心占据了越来越多AI工作负载，CUDA核心并未失去意义：

- **异构计算**：每个新的Tensor核心世代都保留了CUDA核心的数量，因为它们仍然是处理非矩阵任务的基础
- **图形渲染**：随着光线追踪和DLSS的普及，CUDA核心在着色器中承担了更多AI预处理和后处理任务
- **新负载类型**：图神经网络、推荐系统、强化学习等新型AI方法，计算模式不全是矩阵乘法

从NVIDIA的产品路线图看，在可预见的未来（3-5年），每个SM仍会同时包含CUDA核心、Tensor核心和RT核心，三类计算单元协同工作。这种异构设计是NVIDIA GPU的核心竞争力——无论是AI研究人员、游戏开发者还是HPC科学家，都能在同一硬件上找到高效的计算路径。

---

## 参考资料

- [NVIDIA CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/) —— CUDA核心编程官方文档
- [NVIDIA Tensor Core Programming Guide](https://docs.nvidia.com/cuda/tensor-core-programming/) —— Tensor核心编程指南
- [NVIDIA H100 Tensor Core GPU Architecture](https://resources.nvidia.com/en-us-tensor-core) —— H100白皮书
- [MLPerf Inference v3.1 Results](https://mlcommons.org/benchmarks/inference/) —— 推理基准
- [FlashAttention: Fast and Memory-Efficient Exact Attention](https://arxiv.org/abs/2205.14135) —— Tensor核心优化Attention的代表性论文
- [AMD ROCm Documentation](https://rocm.docs.amd.com/) —— AMD ROCm平台文档
- [Intel AMX Introduction](https://www.intel.com/content/www/us/en/products/docs/accelerator-engines/advanced-matrix-extensions.html) —— Intel AMX介绍
- 参见：[GPU概述](/zh/hardware/gpu/index) | [GPU架构原理](/zh/hardware/gpu/architecture) | [GPU编程模型](/zh/hardware/gpu/programming)

