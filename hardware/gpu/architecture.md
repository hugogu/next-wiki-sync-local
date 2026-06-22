---
title: "GPU架构原理"
path: "hardware/gpu/architecture"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:42.003Z"
---
# GPU架构原理

## 概述

图形处理器（GPU）是一种专门为并行计算设计的处理器，其核心架构理念与通用CPU截然不同。CPU追求单个线程的低延迟执行，而GPU追求数千个线程的高吞吐并行。这种架构差异源于两者不同的设计目标：CPU需要处理各种不可预测的控制流和中断，而GPU主要处理高度规则、可并行的图形渲染和矩阵计算任务。

截至2025年，主流GPU已从单纯的图形渲染硬件演变为通用并行计算平台，在科学计算、人工智能训练与推理、数据分析等领域发挥着不可替代的作用。NVIDIA 的 GPU 统治着 AI 加速市场，其 H100/H200/B100 系列在 LLM 训练中占据主导地位；AMD 的 RDNA 和 CDNA 系列也在游戏和数据中心领域稳步增长；Intel 通过 Arc 系列重新进入独立 GPU 市场。

本章将深入剖析 GPU 的核心架构原理，包括并行架构设计、执行模型、存储层次、渲染管线以及现代 GPU 的关键特性。

---

## GPU 并行架构设计

### 架构根本差异：CPU vs GPU

CPU和GPU的架构差异可以通过"面积分配"直观理解。CPU将大量芯片面积用于控制逻辑和缓存（以加速单个线程），而GPU将大部分面积用于计算单元（以便同时运行数千个线程）：

| 特性 | CPU | GPU |
|------|-----|-----|
| 设计目标 | 低延迟单线程 | 高吞吐并行 |
| 核心数量 | 4-64个强核心 | 数千个简单核心 |
| 每个核心面积 | 大（复杂控制+大缓存） | 小（简单控制+小缓存） |
| 控制逻辑占比 | ~50% | ~5% |
| 缓存面积占比 | ~30% | ~10-15% |
| ALU面积占比 | ~20% | ~80% |
| 并发线程数 | 几十个 | 数万个 |
| 典型频率 | 3-5 GHz | 1-2 GHz |
| 内存带宽 | 50-100 GB/s | 500-2000+ GB/s |

具体数值示例：NVIDIA H100 GPU 拥有 18,432 个 CUDA 核心，而一款 16 核的 Intel Core i9-14900K 只有 16 个高性能核心。但 H100 的运行频率仅为约 1.8 GHz，远低于 CPU 的 5 GHz 以上。GPU 用较低的频率换取了数量级的并行度提升。

### GPU 内部层次结构

以 NVIDIA 的架构为例，GPU的内部层次结构从顶层到底层依次为：

```
GPU芯片（例如 GH100）
├── GPC（图形处理集群）× 8-12
│   ├── TPC（纹理处理集群）× 2
│   │   ├── SM（流式多处理器）× 2
│   │   │   ├── Warp Scheduler × 4
│   │   │   ├── 寄存器文件（256KB）
│   │   │   ├── 共享内存（可达228KB）
│   │   │   ├── Tensor Core × 4
│   │   │   ├── CUDA Core × 64
│   │   │   ├── 特殊函数单元（SFU）× 4
│   │   │   └── L0指令缓存
│   │   └── 纹理单元 × 2
│   ├── Raster Engine
│   └── L2缓存分片
├── 显存控制器（HBM3e接口）× 6
└── NVLink/PCIe接口
```

**AMD的层次结构**（以RDNA 3为例）采用类似的但不同的分组方式：

```
GPU芯片
├── Shader Engine × 2-4
│   ├── Shader Array × 2
│   │   ├── WGP（工作组处理器）× 2
│   │   │   ├── 双CU（计算单元）
│   │   │   │   ├── Vector ALU × 64
│   │   │   │   ├── Scalar ALU × 2
│   │   │   │   ├── Matrix Core
│   │   │   │   └── LDS（局部数据共享）
│   │   │   └── L1缓存（32KB）
│   │   └── L0缓存
│   └── Geometry Processor
├── L2缓存
└── Memory Controller
```

**Intel Arc的Xe核架构**（以Xe HPG为例）：

```
GPU芯片
├── Render Slice × 4-8
│   ├── Xe Core × 4-16
│   │   ├── Xe Vector Engine × 8（256-bit SIMD）
│   │   ├── Xe Matrix Engine (XMX)
│   │   ├── L1缓存
│   │   └── 线程排序单元
│   ├── Ray Tracing Unit × 1
│   ├── Geometry Unit
│   └── Rasterizer
├── L2缓存
└── Memory Controller
```

---

## 执行模型

### SIMT（单指令多线程）—— NVIDIA 的核心模型

SIMT（Single Instruction, Multiple Threads）是NVIDIA GPU的基本执行模型。它与CPU的SIMD类似但更加灵活：

**基本概念**：
- **Warp**：32个线程为一组，在同一个周期执行相同的指令
- **线程块（Thread Block）**：多个Warp组成，可协作并通过共享内存通信
- **网格（Grid）**：多个线程块组成，涵盖整个计算任务

```
网格（Grid）—— 整个计算任务
├── 线程块0（Block 0）—— 在同一个SM上执行
│   ├── Warp0：线程0-31
│   ├── Warp1：线程32-63
│   ├── Warp2：线程64-95
│   └── Warp3：线程96-127
├── 线程块1（Block 1）
│   ├── Warp0：线程0-31
│   ├── Warp1：线程32-63
│   └── ...
├── 线程块2（Block 2）
└── ...
```

**Warp 的执行机制**：
1. SM 中的 Warp Scheduler 选择下一个可执行的 Warp
2. 该 Warp 中的所有 32 个线程执行同一条指令
3. 如果一个 Warp 遇到分支（if/else），部分线程会执行指令A，部分执行指令B，这称为**线程束发散**（Warp Divergence），会降低执行效率
4. SM 可以同时调度多个 Warp，通过快速切换来隐藏内存延迟

**Warp Divergence 的实际影响**：

假设有以下代码：
```cuda
if (threadId % 2 == 0) {
    // 偶数线程执行此路径
    result = compute_a(threadId);
} else {
    // 奇数线程执行此路径
    result = compute_b(threadId);
}
```

在同一个 Warp 中，偶数线程和奇数线程交替排列。当 Warp 执行到分支时，偶数线程执行 `compute_a` 路径，奇数线程被屏蔽；然后奇数线程执行 `compute_b` 路径，偶数线程被屏蔽。**两个路径依次执行**，总耗时翻倍。

优化方案：确保同一个 Warp 中的所有线程走相同路径：

```cuda
// ❌ 差——Warp内发散
if (threadId % 2 == 0) { ... } else { ... }

// ✅ 好——Warp内无发散（用 Warp 对齐的方式）
int warpId = threadId / 32;
if (warpId % 2 == 0) { ... } else { ... }
```

### Wavefront —— AMD 的执行模型

AMD 使用 Wavefront 替代 Warp，每个 Wavefront 包含 64 个线程（比 NVIDIA 的 32 大一倍）：

| 特性 | NVIDIA Warp | AMD Wavefront |
|------|-------------|---------------|
| 线程数 | 32 | 64 |
| 引入时间 | G80（2006） | R600（2007） |
| 调度单位 | 半个Warp | Wavefront |
| 分支发散代价 | 32线程串行化 | 64线程串行化 |
| 控制流粒度 | 更细 | 更粗 |

64线程的Wavefront意味着分支发散的潜在代价更高——一次if/else分支可能导致最多64个线程分两批执行，而NVIDIA最多32个。

### Intel 的 SIMD 模型

Intel Arc GPU 使用基于 SIMD（单指令多数据）的执行模型，与 NVIDIA 的 SIMT 有所不同。每个 Xe Vector Engine 是 256-bit 宽的 SIMD，可同时处理 8 个 FP32 操作或 16 个 FP16 操作。Intel 使用"线程排序单元"来管理指令流，没有直接的 Warp 或 Wavefront 概念。

### 三种执行模型对比

| 模型 | 代表厂商 | 最小执行单位 | 分支处理 | 灵活性 | 历史渊源 |
|------|---------|-------------|---------|-------|---------|
| SIMT | NVIDIA | 32线程Warp | 屏蔽+重聚 | 高 | 源自MIMD思想 |
| Wavefront | AMD | 64线程Wavefront | 屏蔽+重聚 | 中 | 类SIMT但加大粒度 |
| SIMD | Intel | 256-bit向量 | 需手动向量化 | 低 | 源自CPU SIMD扩展 |

---

## GPU 内存层次结构

GPU的存储层次比CPU更复杂，因为需要同时满足高带宽和线程间通信的需求。

### 完整内存层次

```
                寄存器（Register）
           每个线程私有，256KB / SM
         延迟：~1周期，容量：极小
                    │
            共享内存 / L1缓存
         线程块内共享，最多228KB/SM
         延迟：~30周期，容量：小
                    │
              L2 缓存（统一）
              全局共享，30-80MB
           延迟：~200周期，容量：中
                    │
 ┌──────────────────┼──────────────────┐
 │                  │                  │
显存（GDDR/HBM）    常量内存        纹理内存
 4-188 GB           64KB           独立空间
 ~200-300周期      仅读取         专为2D访问
                   广播给线程      支持硬件插值
```

### 各级存储的详细分析

#### 寄存器（Register）

- **容量**：每个 SM 约 65,536 个 32-bit 寄存器（H100），共 256KB
- **分配**：寄存器被编译器自动分配给线程的局部变量
- **关键约束**：寄存器数量直接限制每个 SM 能同时容纳的线程数
- **Spilling 问题**：如果每个线程使用的寄存器超过 SM 的容量，编译器会将多余变量"溢出"到局部内存（实际上进入显存），性能会急剧下降

**实际影响示例**：
- H100 SM 有 65,536 个寄存器
- 最大支持 2,048 个线程/SM（64 Warp × 32 线程）
- 如果每个线程使用 32 个寄存器 → 65,536 / 32 = 2,048 → 可填满 SM
- 如果每个线程使用 64 个寄存器 → 65,536 / 64 = 1,024 → 只能运行一半线程
- 如果每个线程使用 128 个寄存器 → 65,536 / 128 = 512 → 并行度降至 25%

这就产生了一个关键优化原则：**减少寄存器使用量以减少寄存器溢出，或者适当增加寄存器使用以降低内存访问**，需要根据实际应用权衡。

#### 共享内存（Shared Memory）

共享内存是可编程的片上 SRAM，由线程块内的所有线程共享：

| 世代 | 每SM共享内存 | 备注 |
|------|-------------|------|
| Kepler（GK110） | 48 KB | 固定分配 |
| Maxwell（GM200） | 96 KB | 可配置L1/共享 |
| Pascal（GP100） | 64 KB | 与L1统一 |
| Volta（GV100） | 96 KB | 独立L1 |
| Turing（TU102） | 64 KB | 独立L1 |
| Ampere（GA100） | 可达228 KB | 大幅增加 |
| Hopper（GH100） | 228 KB | 支持动态分区 |

**共享内存的核心用途**：
1. **线程块内通信**：同一个线程块内的线程通过共享内存交换数据
2. **合并全局内存访问**：将非合并的全局访问转换为合并的共享内存读取 + 数据复用
3. **减少全局内存带宽压力**：缓存频繁访问的数据

**矩阵乘法的共享内存优化示例**（CUDA）：

```cuda
// 没有共享内存的版本：每次迭代都要从全局内存读取
__global__ void matmul_naive(float* A, float* B, float* C, int N) {
    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;
    float sum = 0.0f;
    for (int k = 0; k < N; ++k) {
        sum += A[row * N + k] * B[k * N + col];
    }
    C[row * N + col] = sum;
}
// 对于1024×1024矩阵访问模式：A的行访问不连续，B的列访问不连续
// 全局内存读取次数：N × 每个线程 = 1024 × (1个块) × 多次

// 使用共享内存的优化版本（Tile分块）
__global__ void matmul_tiled(float* A, float* B, float* C, int N) {
    __shared__ float As[TILE_SIZE][TILE_SIZE];
    __shared__ float Bs[TILE_SIZE][TILE_SIZE];
    
    int row = blockIdx.y * TILE_SIZE + threadIdx.y;
    int col = blockIdx.x * TILE_SIZE + threadIdx.x;
    float sum = 0.0f;
    
    for (int t = 0; t < N / TILE_SIZE; ++t) {
        // 协同加载Tile到共享内存
        As[threadIdx.y][threadIdx.x] = A[row * N + t * TILE_SIZE + threadIdx.x];
        Bs[threadIdx.y][threadIdx.x] = B[(t * TILE_SIZE + threadIdx.y) * N + col];
        __syncthreads();
        
        for (int k = 0; k < TILE_SIZE; ++k) {
            sum += As[threadIdx.y][k] * Bs[k][threadIdx.x];
        }
        __syncthreads();
    }
    C[row * N + col] = sum;
}
// 全局内存读取次数减少：每个数据被一个Tile内的所有线程复用 TILE_SIZE 次
// TILE_SIZE=16时，全局访问量降低为 1/16
```

对于 4096×4096 的 FP32 矩阵乘法：
- 朴素版本：约 256 GB 全局内存读取（N² × N × 4 bytes × 2矩阵）
- Tiled版本（TILE=16）：约 32 GB 全局内存读取（减少到1/8）
- 使用 Tensor Core 的 cuBLAS 版本：约 0.5-2 GB（使用混合精度和进一步优化）

#### 显存（Global Memory / VRAM）

显存通过专用的高带宽接口连接 GPU，是 GPU 的主存储器。

| GPU | 显存类型 | 容量 | 带宽 | 位宽 |
|-----|---------|------|------|------|
| RTX 4090 | GDDR6X | 24 GB | 1,008 GB/s | 384-bit |
| RTX 5090 | GDDR7 | 32 GB | ~1,792 GB/s | 512-bit |
| H100 | HBM3 | 80 GB | 3,350 GB/s | 5,120-bit |
| H200 | HBM3e | 141 GB | 4,800 GB/s | 5,120-bit |
| B200 | HBM3e | 192 GB | 8,000 GB/s | 10,240-bit |
| MI300X | HBM3 | 192 GB | 5,200 GB/s | 8,192-bit |
| RX 7900 XTX | GDDR6 | 24 GB | 960 GB/s | 384-bit |

**内存合并访问（Memory Coalescing）**：

GPU 的内存控制器以 128 字节为单位读取显存数据。如果同一个 Warp 中 32 个线程访问的地址在同一个 128 字节段内，则一次读取即可完成所有请求，这称为内存合并。反之，如果地址分散在不同段中，需要多次读取。

```
✅ 内存合并（一次128字节读取完成所有请求）
线程: 0  1  2  3 ... 31
地址: A  A+4  A+8 ... A+124
      |__________________|
       一个128字节段

❌ 非合并（需要4次128字节读取）
线程: 0  1  2  3 ... 31
地址: B  B+512  B+1024 ... B+32000
      |__| |____| |____|...
      段0   段1    段2...    需要4次
```

实际矩阵乘法中，列主序访问（访问 B[k][col] 时不同线程的 col 连续）就是合并的，而行主序访问（访问 A[row][k] 时不同线程的行不连续）则不是。这就是为什么 Tiled 算法通过共享内存来优化这种非合并访问。

#### 常量内存和纹理内存

- **常量内存**（Constant Memory）：64KB 只读空间，具备缓存机制。当一个 Warp 中的所有线程读取同一个常量地址时，延迟仅为 1 个周期。常用于存储查表数据或固定的权重参数。
- **纹理内存**（Texture Memory）：专为图形渲染设计的只读空间，支持 2D 空间局部性缓存和硬件双线性插值。在通用计算中，可用于优化不规则访问模式（如随机访问的二维数组）。

### 内存带宽示例计算

以 H100 为例，计算其理论带宽：

- 内存类型：HBM3
- 显存频率：2.6 GHz（数据速率）
- 位宽：5,120 bit（每个 HBM3 堆栈 1,024-bit × 5 堆栈...实际上 H100 的逻辑位宽为 5,120 bit）
- 一般计算公式：带宽 = 频率 × 每周期传输次数 × 位宽 / 8
- H100 HBM3 的标准计算：**2.6 GHz × 2（DDR） × 5,120 bit / 8 = 3,328 GB/s ≈ 3.35 TB/s**

作为对比，Intel i9-14900K 的理论内存带宽仅约 89 GB/s（双通道 DDR5-6000）。H100 的内存带宽是 i9 的 37 倍，这解释了 GPU 在处理大规模数据并行任务时的巨大优势。

---

## GPU 渲染管线

### 传统图形管线

GPU 最初为图形渲染而设计，其渲染管线是 GPU 架构的根本基础：

```
        顶点数据（Vertex Data）
               │
        顶点着色器（Vertex Shader）
        ┌─────────────────────┐
        │ 坐标变换、光照计算    │
        │ 输出：变换后的顶点    │
        └─────────────────────┘
               │
        图元装配（Primitive Assembly）
        ┌─────────────────────┐
        │ 点、线、三角形组合    │
        │ 剔除背面、视锥裁剪    │
        └─────────────────────┘
               │
        光栅化（Rasterization）
        ┌─────────────────────┐
        │ 图元 → 片段（像素）   │
        │ 深度测试、模板测试    │
        └─────────────────────┘
               │
        片段着色器（Fragment Shader）
        ┌─────────────────────┐
        │ 像素着色、纹理采样    │
        │ 输出：最终颜色值      │
        └─────────────────────┘
               │
        帧缓冲（Frame Buffer）
```

### 各阶段硬件实现

**顶点着色器**：
- 输入：顶点属性（位置、法线、纹理坐标、颜色）
- 处理：Model-View-Projection 矩阵变换、法线变换、顶点光照
- 典型性能：现代 GPU 每秒可处理数十亿个顶点
- 扩展：Tessellation（细分曲面）和 Geometry Shader（几何着色器）阶段已逐渐被 Mesh Shader 取代

**光栅化**：
- 计算每个像素是否被三角形覆盖
- 采用 Edge Walking 算法：沿三角形边界逐行扫描
- 包含 Early-Z 测试（在片段着色前进行深度测试，减少不必要的着色计算）

**片段着色器**：
- 最消耗计算资源的阶段
- 支持纹理采样（Texture Sampling）：将纹理映射到像素
- 使用硬件纹理单元（TMU）实现双线性/三线性过滤和各项异性过滤

### 现代管线演进：从固定到可编程

1999年GeForce 256引入了硬件T&L（Transform & Lighting），2001年GeForce 3引入了可编程着色器，此后 GPU 渲染能力指数级增长。关键里程碑：

| 年代 | GPU系列 | 里程碑 |
|------|---------|-------|
| 1999 | GeForce 256 | 首个GPU，硬件T&L |
| 2001 | GeForce 3 | 可编程顶点/像素着色器 |
| 2006 | GeForce 8800 GTX | 统一着色器架构（G80） |
| 2012 | GeForce GTX 680 | 支持计算着色器 |
| 2018 | GeForce RTX 2080 | 实时光线追踪+DLSS |
| 2020 | GeForce RTX 3080 | 第二代RT Core+Tensor Core |
| 2022 | GeForce RTX 4090 | 第三代RT Core+光流加速器 |
| 2025 | GeForce RTX 5090 | 第四代RT Core+DLSS 4.0 |

### 统一着色器架构

G80（2006）引入的统一着色器架构是现代 GPU 的重大突破：

```
❌ 传统分离架构（G7x世代）：
  [固定VS单元]  —独立—  [固定PS单元]  —独立—  [固定几何单元]

✅ 统一着色器架构（G80后）：
  [通用SM]  [通用SM]  [通用SM]  [通用SM]  
   └─── 一个着色器可执行顶点/片段/计算任何工作
```

**优势**：
- 负载平衡更好：任何 SM 可执行任何类型的工作
- 避免固定单元闲置（如游戏中顶点少像素多时，VS空转）
- 降低硬件复杂度
- 更容易实现计算着色器（Compute Shader）

### 计算着色器（Compute Shader）

计算着色器让 GPU 可以脱离图形管线，直接执行通用计算：

```c
// 一个简单的 GPU 计算着色器（HLSL）
[numthreads(256, 1, 1)]
void CSMain(uint3 id : SV_DispatchThreadID) {
    // 从结构化缓冲区读取输入
    float a = InputBuffer[id.x];
    float b = InputBuffer[id.x + 1];
    
    // 执行任意计算（不限于图形）
    float result = a * b + sin(a) - exp(b);
    
    // 写入输出缓冲区
    OutputBuffer[id.x] = result;
}
```

这开启了 GPGPU（General-Purpose GPU Computing）的时代，从物理模拟到 AI 训练，GPU 的应用远远超出了图形范畴。

---

## 网格着色器（Mesh Shader）—— 新一代几何处理

传统图形管线在过去使用了 Vertex Shader + Geometry Shader + Tessellation 的组合，但 NVIDIA 在 Turing 架构（2018）中引入的 Mesh Shader 正在逐步取代这个复杂的管线：

### 从传统到现代

```
❌ 传统管线（复杂、碎片化）：
Vertex Shader → Tessellation → Geometry Shader

✅ Mesh Shader 管线（统一、灵活）：
Task Shader（可选） → Mesh Shader → 光栅化
```

### 工作原理

Mesh Shader 引入两个新阶段：

1. **Task Shader**（可选）：快速剔除对整个几何体组（Meshlet）不可见的三角形，避免后续处理无用数据
2. **Mesh Shader**：生成和处理图元，替代 Vertex + Tessellation + Geometry Shader

```
场景中的模型
    │
Task Shader（每个Meshlet一个线程组）
    │  ├─ 检查Meshlet是否可见
    │  ├─ 如果是，发射给Mesh Shader
    │  └─ 如果否，丢弃（零开销）
    │
Mesh Shader（每个线程组处理一个Meshlet）
    │  ├─ 读取压缩几何数据
    │  ├─ 执行顶点变换
    │  ├─ 生成图元（三角形）
    │  └─ 写入输出
    │
    光栅化 → 片段着色器
```

**性能优势**（来自 NVIDIA 的官方测试数据）：
- 相比传统管线，Mesh Shader 可减少几何体处理负载达 50-80%
- 在复杂场景中（如开放世界游戏），三角形剔除效率提升数倍
- 示例：《赛博朋克2077》中的植被渲染使用 Mesh Shader 后性能提升约 40%

---

## 光线追踪硬件

### RT Core 架构

NVIDIA 从 Turing（RTX 20系列）开始在 GPU 中集成专用的光线追踪核心（RT Core），将光线求交计算分摊到专用硬件中。

```
BVH（包围盒层次结构）遍历过程：

光线
  │
  ├──→ 遍历 BVH 树的内部节点
  │       ├── AABB求交（硬件加速）
  │       ├── 命中 → 继续向下
  │       └── 未命中 → 跳过子树
  │
  └──→ 到达叶子节点（三角形列表）
          └── 光线-三角形求交（硬件加速）
```

### RT Core 的代际演进

| 世代 | GPU | 关键特性 | 性能提升（相比上一代） |
|------|-----|---------|---------------------|
| 第1代 | Turing (RTX 20) | BVH遍历+三角形求交 | - |
| 第2代 | Ampere (RTX 30) | 运动模糊加速 | 1.7× |
| 第3代 | Ada Lovelace (RTX 40) | 不透明微网格、SER（着色器执行重排序） | 2-3× |
| 第4代 | Blackwell (RTX 50) | 线性扫描加速、更大BVH扇出 | 2-2.5× |

### 混合渲染管线

现代游戏使用混合渲染，将光栅化和光线追踪结合：

```
主渲染（光栅化）
    │
    ├── 生成 G-Buffer（法线、位置、材质ID等）
    │
    └── 基于 G-Buffer 的光线追踪效果
        ├── 反射（Reflections）
        │   ├── 使用屏幕空间光线追踪（SSR）作为降级方案
        │   └── 全分辨率RT反射用于镜面区域
        ├── 阴影（Shadows）
        │   └── 使用RT填充区域阴影、软影
        ├── 环境光遮蔽（AO）
        │   └── 比SSAO/ HBAO更精确
        └── 全局光照（GI）
            └── 使用多帧累计 + 降噪
```

对于 1080p 开启 DLSS 质量模式的游戏帧数对比：

| 游戏 | RT Off | RT On (中) | RT On (高) | RT On (路径追踪) |
|------|--------|-----------|-----------|----------------|
| Cyberpunk 2077（RTX 4090） | 180fps | 110fps | 75fps | 45fps |
| Alan Wake 2（RTX 4090） | 160fps | 95fps | 60fps | 35fps |
| Minecraft RTX（RTX 4090） | 400fps | - | - | 120fps |

可见光线追踪对性能的影响很大，需要 DLSS 等超分辨率技术来弥补。

---

## AI 加速硬件

### Tensor Core（NVIDIA）

Tensor Core 是 NVIDIA 自 Volta（2017）引入的专用矩阵计算单元，专为深度学习训练/推理设计。

**工作原理**：

Tensor Core 在一个时钟周期内执行一个 4×4 矩阵乘加操作：

```
D = A × B + C

    [a11 a12 a13 a14]   [b11 b12 b13 b14]   [c11 c12 c13 c14]
    [a21 a22 a23 a24]   [b21 b22 b23 b24]   [c21 c22 c23 c24]
D = [a31 a32 a33 a34] × [b31 b32 b33 b34] + [c31 c32 c33 c34]
    [a41 a42 a43 a44]   [b41 b42 b43 b44]   [c41 c42 c43 c44]
    
传统CUDA Core处理：
- 16次乘+16次加 = 32次操作
- 需要多个周期完成

Tensor Core处理：
- 1个周期完成完整4×4矩阵乘加
- 等效64个FMA操作/周期
- 相对CUDA Core的理论性能提升：约8-16×
```

**代际演进**：

| 世代 | GPU | FP16 FLOPS/TFLOPS | 新数据类型 |
|------|-----|-------------------|-----------|
| 第1代 | V100 | 125 | FP16 |
| 第2代 | T4 | 65 | INT8, INT4 |
| 第3代 | A100 | 312 | TF32, BF16 |
| 第4代 | H100 | 989 | FP8, FP6 |
| 第5代 | B200 | 4500 | FP4, FP6 |

**FFN层的FP8 vs BF16 精度影响**：
- Llama 3 70B 在 FP8 Tensor Core 上训练：与 BF16 精度损失 < 0.1%（困惑度相差 < 0.05）
- 内存带宽减少 50%（FP8 比 BF16 数据量减半）
- 训练速度提升约 1.8-2×
- 因此当前主流大模型训练已广泛采用 FP8/BF16 混合精度

### AMD Matrix Core

AMD 自 RDNA 3（2023）和 CDNA 3 引入 Matrix Core，对标 NVIDIA Tensor Core：

| AMD GPU | Matrix Core规格 | 峰值FP16 | 配套框架 |
|---------|----------------|---------|---------|
| RX 7900 XTX | 每CU 2个 | 123 TFLOPS | ROCm + PyTorch |
| MI300X | 8个Matrix Engine/CU | 1300+ TFLOPS | ROCm + PyTorch |
| MI350 | 进一步升级 | 2000+ TFLOPS (预期) | ROCm |

AMD 的 Matrix Core 采用 Wave Matrix Multiply-Accumulate（WMMA）指令，功能类似 NVIDIA 的 WMMA API。

### Intel XMX

Intel Arc GPU 使用 Xe Matrix eXtension（XMX）引擎，支持 DP4a、INT8、FP16：

| Intel GPU | XMX规格 | 峰值INT8 | 配套框架 |
|----------|---------|---------|---------|
| Arc A770 | 每Xe Core 1个XMX | 131 TOPS | oneAPI + XeSS |
| Arc B580 | 增强XMX | - | XeSS 2 |

XMX 也用于 Intel 的超分辨率技术 XeSS（Xe Super Sampling）。

### AI加速硬件对比

| 特性 | NVIDIA Tensor Core | AMD Matrix Core | Intel XMX |
|------|-------------------|-----------------|-----------|
| 首次引入 | V100 (2017) | RX 7900 (2023) | Arc A (2022) |
| FP16性能(TFLOPS) | ~989 (H100) | ~1300 (MI300X) | 待定 |
| FP8支持 | ✅ (H100+) | ✅ (MI350) | ❌ |
| 矩阵尺寸 | 4×4 | 4×4 | 4×2 |
| 软件栈 | CUDA/cuBLAS | ROCm | oneAPI |
| 生态成熟度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |

---

## 性能优化关键概念

### Occupancy（占用率）

占用率是衡量 SM 中活跃线程比例的关键指标：

```
占用率 = 活跃Warp数 / SM最大Warp数 × 100%
```

**影响占用率的因素**：
1. 每个线程使用的寄存器数量
2. 每个线程块使用的共享内存大小
3. 线程块大小（Block Size）

**H100 SM 的占用率计算示例**：

假设线程块大小为 256（8个Warp），每个线程使用 32 个寄存器，每个线程块使用 0 共享内存：

- 最大 Warp/SM = 64（2,048 线程 / 32）
- 寄存器限制：65,536 / (256 × 32) = 8 个线程块 → 64 Warp（正好填满）
- 共享内存限制：228 KB / 0 KB → 无限制

占用率 = 64 / 64 = 100%

如果每个线程使用 64 个寄存器：
- 寄存器限制：65,536 / (256 × 64) = 4 个线程块 → 32 Warp
- 占用率 = 32 / 64 = 50%

**占用率并非越高越好**：在内存受限的 kernel 中，较高的占用率有助于隐藏内存延迟。但在计算受限的 kernel 中，过多的线程可能导致寄存器溢出，反而降低性能。最佳占用率通常需要根据实际 application 进行调整。

### 延迟隐藏

GPU 通过大量线程切换来隐藏内存访问延迟：

```
时间 →
SM: [Warp0执行] [Warp0等待显存] [Warp1执行] [Warp1等待显存] [Warp0继续]
    ↓              ↓  Warp切换      ↓              ↓  Warp切换
    计算指令       内存访问（~300周期）  计算指令       内存访问
```

如果 SM 能同时容纳 64 个 Warp，且每次 Warp 切换需要 4 周期，则切换完整一圈需要：
- 64 × 4 = 256 周期
- 若内存延迟为 300 周期，则第一个 Warp 在恢复时可能仍未就绪
- 需要 300 / (64 × 4) ≈ 1.17 倍覆盖，勉强够
- 实际上需要每 SM 更多 Warp 或者更少切换开销

这就是为什么 GPU 需要高占用率——它决定了能否有效隐藏内存延迟。

### Roofline Model

Roofline Model 是分析 GPU kernel 性能瓶颈的经典方法：

```
性能
  ↑
  │            ┌── 计算受限区 ──┐  （斜率=带宽上限）
  │            │                │
  │━━━━━━━━━━━━━━━━━━━━━━━━━━━━│━━━━━━━━━━━ （实际FLOPS上限）
  │            │                │
  │            │   ╱╲╱╲╱╲╱     │
  │            │  ╱  ╱  ╱      │
  │  内存受限区│ ╱  ╱  ╱       │
  │    (斜率=  │╱  ╱  ╱        │
  │    带宽)   │               │
  │            └───────────────┘
  └───────────────────────────────────→ 计算密度（FLOPS/Byte）
```

**判断方法**：
- 计算密度 = 总 FLOPS / 总内存访问量（单位：FLOPS/Byte）
- 如果计算密度低于"屋顶转折点"：**内存受限**（需要优化访问模式）
- 如果计算密度高于转折点：**计算受限**（需要优化算法）

**实际例子**——两个 kernel 对比：

| Kernel | 计算量(FLOPS) | 内存访问(Byte) | 计算密度 | 瓶颈 |
|--------|--------------|---------------|---------|------|
| Vector Add | 1 (整合法+存) | 12 (3×4B) | 0.08 | 🔴 内存受限 |
| 4×4矩阵乘(Tile) | 128 (2×4×4×4) | 32 (2×16×1) | 4.0 | 🟢 计算受限 |

H100 的转折点约在 100 FLOPS/Byte 左右（基于 989 TFLOPS / 3.35 TB/s），因此即使矩阵乘，多数 kernel 也处于内存受限或内存与计算的边缘。

---

## GPU 架构的未来趋势

### Chiplet 架构

传统的 monolithic GPU 芯片面临良率和成本问题，chiplet（小芯片）架构成为趋势：

| GPU | 芯片组成 | 互联技术 |
|-----|---------|---------|
| MI300X | 4个GCD + 8个HBM3 | Infinity Fabric |
| Instinct MI250 | 2个GCD | Infinity Fabric |
| Nvidia B200 | 2个Die | NVLink-C2C |
| Intel Ponte Vecchio | 47个tile | Xe Link + EMIB |

带来的挑战：
- 跨芯片通信延迟增加
- 需要软件感知拓扑结构
- 内存一致性管理复杂化

### 近存计算与存算一体

GPU 架构正在探索将计算更靠近内存放置：

- 目前：HBM 和 GPU 计算单元通过 2.5D 中介层互联
- 展望：3D 堆叠将 SRAM 直接集成在计算单元顶部
- 远期：使用 ReRAM/PCM 等新型存储介质实现真正的存内计算

预计到 2027 年，3D 堆叠内存可将内存带宽提升至 10-15 TB/s，同时将功耗降低 30-50%。

### AI 与图形的深度融合

- DLSS、FSR、XeSS 等超分算法将 AI 推理引擎嵌入渲染管线
- 神经渲染：使用神经网络直接生成纹理、材质和光照
- AI 驱动的 texture 压缩与生成
- 预计到 2027 年，GPU 的 40-60% 算力将用于 AI 相关任务（从当前的 20-30%）

---

## 总结

GPU 架构的演进始终围绕一个核心原则：**用大规模并行换取高吞吐**。从最初的固定图形管线，到统一着色器架构，再到集成 AI 加速器和光线追踪硬件，GPU 已成为最灵活和最强大的并行计算平台之一。

关键架构要点：
1. **SIMT 执行模型**使 GPU 能高效管理数万个并发线程
2. **分层存储体系**从寄存器到显存，各有明确的性能-容量权衡
3. **统一着色器**架构奠定了 GPGPU 的基础
4. **专用硬件单元**（RT Core、Tensor Core）极大加速了特定领域计算
5. **延迟隐藏机制**使 GPU 在大量线程间高效切换
6. **Roofline Model** 提供了分析 kernel 性能瓶颈的框架

## 延伸阅读

- [GPU概述](/zh/hardware/gpu/index)
- [GPU显存体系](/zh/hardware/gpu/memory)
- [CUDA核心与Tensor核心](/zh/hardware/gpu/cuda-tensor)
- [光线追踪硬件](/zh/hardware/gpu/ray-tracing)
- [GPU编程模型](/zh/hardware/gpu/programming)
- [数据中心GPU](/zh/hardware/gpu/datacenter)
- [计算机体系结构概述](/zh/hardware/architecture/index)
- [CPU微架构](/zh/hardware/architecture/microarchitecture)

