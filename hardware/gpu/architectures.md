---
title: "主流GPU架构"
path: "hardware/gpu/architectures"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:44.496Z"
---
# 主流GPU架构

GPU（Graphics Processing Unit）架构是决定图形渲染、通用计算和AI加速性能的核心基础。不同厂商的GPU架构在设计哲学、微架构特性、计算单元配置和专有加速器上各有特色，形成了多元化的竞争格局。本文系统梳理NVIDIA、AMD和Intel等厂商的主流GPU架构，涵盖从消费级游戏显卡到数据中心计算加速器的完整谱系，深入分析各代架构的微架构创新、性能演进和设计权衡。

## GPU架构概述

### 什么是GPU架构

GPU架构指的是GPU芯片的**微架构设计**——即核心计算单元的布局方式、内存层级结构、专用加速器的配置以及它们之间的数据通路设计。与CPU架构追求单线程性能不同，GPU架构的核心设计目标是大规模并行吞吐量。

| 对比维度 | CPU架构 | GPU架构 |
|----------|---------|---------|
| 设计哲学 | 低延迟，单线程性能 | 高吞吐，大规模并行 |
| 核心数 | 4-24个复杂核心 | 数千个简化核心 |
| 控制逻辑 | 复杂（分支预测、乱序执行） | 简化（顺序执行） |
| 缓存 | 大容量（MB级L3缓存） | 较小（主要依赖显存带宽） |
| 面积分配 | ~40%控制单元+~40%缓存+~20%计算 | ~10%控制+~20%缓存+~70%计算 |
| 典型应用 | 操作系统、串行任务 | 图形渲染、并行计算、AI |



![GPU芯片架构框图——展示SM、GPC、显存控制器和缓存的布局](../../assets/c6258ce1-8c90-4519-a3f7-806edddacecd.jpg)

*GPU芯片架构示意：计算单元、内存层级和互连构成的完整GPU芯片设计*

### GPU架构演进路线

GPU架构经历了从固定功能管线到统一着色器，再到AI加速的演进：

```
2000s: 固定功能管线 → 顶点/像素分离着色器
2006: 统一着色器架构（NVIDIA G80 / AMD R600）
2010s: 通用计算架构（GPGPU）+ 并行计算优化
2018+: AI加速器（Tensor Core / Matrix Core）
2020s: 光线追踪硬件 + AI渲染（DLSS/XeSS/FSR）
2023+: Chiplet封装 + 高级互连（NVLink/Infinity Fabric）
```

现代GPU架构已发展为包含以下核心组件的复杂SoC：

```
┌─────────────────────────────────────────────────┐
│ GPU Chip (Die)                                   │
│                                                   │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐          │
│  │GPC/SE 0 │  │GPC/SE 1 │  │GPC/SE N │          │
│  │ ┌─────┐ │  │ ┌─────┐ │  │ ┌─────┐ │          │
│  │ │SM/CU│ │  │ │SM/CU│ │  │ │SM/CU│ │          │
│  │ │T:128│ │  │ │T:128│ │  │ │T:128│ │          │
│  │ └─────┘ │  │ └─────┘ │  │ └─────┘ │          │
│  │ ┌─────┐ │  │ ┌─────┐ │  │ ┌─────┐ │          │
│  │ │TC/RT│ │  │ │TC/RT│ │  │ │TC/RT│ │          │
│  │ └─────┘ │  │ └─────┘ │  │ └─────┘ │          │
│  └─────────┘  └─────────┘  └─────────┘          │
│                                                   │
│  ┌──────────┐  ┌──────────┐  ┌─────────────────┐│
│  │L2 Cache  │  │Memory    │  │  Video Encode   ││
│  │(共享)     │  │Controller│  │  Decode Engine  ││
│  └──────────┘  └──────────┘  └─────────────────┘│
│                                                   │
│  ┌─────────────────────────────────────────┐     │
│  │ PCIe/NVLink/Infinity Fabric 接口          │     │
│  └─────────────────────────────────────────┘     │
└─────────────────────────────────────────────────┘
```



![NVIDIA Ada、AMD RDNA 3、Intel Xe HPG三大架构对比示意图](../../assets/900ccc68-7b4e-425b-a874-bb87f553d539.jpg)

*三大主流GPU架构对比：NVIDIA大核心单芯片、AMD Chiplet设计、Intel中型单芯片*

## NVIDIA GPU架构

### 架构代号一览

NVIDIA每隔约2年发布一代新架构，按照"Turing → Ampere → Hopper → Blackwell"的节奏演进：

| 架构代号 | 发布年份 | 制程 | 代表产品 | 关键创新 |
|----------|----------|------|----------|----------|
| Tesla (G80) | 2006 | 90nm | GeForce 8800 GTX | 统一着色器架构 |
| Fermi (GF100) | 2010 | 40nm | GeForce GTX 480 | 完整ECC支持，GPGPU成熟 |
| Kepler (GK104) | 2012 | 28nm | GeForce GTX 680 | SMX设计，功耗效率提升 |
| Maxwell (GM204) | 2014 | 28nm | GeForce GTX 980 | 动态并行调度，二级缓存扩容 |
| Pascal (GP104) | 2016 | 16nm | GeForce GTX 1080 | NVLink，统一内存，FP16支持 |
| Volta (GV100) | 2017 | 12nm | Titan V, V100 | Tensor Core (第一代) |
| Turing (TU102) | 2018 | 12nm | RTX 2080 Ti | RT Core (第一代)，混合渲染 |
| Ampere (GA102) | 2020 | 8nm(Samsung) | RTX 3090 | Tensor Core 第三代，稀疏加速 |
| Ada Lovelace | 2022 | 4N(TSMC) | RTX 4090 | 着色器重新排序，DLSS 3帧生成 |
| Hopper (GH100) | 2022 | 4N(TSMC) | H100 | Transformer引擎，动态编程 |
| Blackwell (GB100) | 2024 | 4NP(TSMC) | B200, RTX 5090 | 双芯片封装，FP4支持 |

### Ada Lovelace架构（RTX 40系列）

Ada Lovelace是NVIDIA截至2024年消费级主力架构，基于台积电4N制程，在能效和特性上相较Ampere实现重大飞跃。

#### AD102核心规格

AD102是Ada Lovelace架构的旗舰核心，规格如下：

| 参数 | AD102 | AD103 | AD104 | AD106 | AD107 |
|------|-------|-------|-------|-------|-------|
| 晶体管数 | 763亿 | 459亿 | 358亿 | 229亿 | 189亿 |
| 芯片面积 | 608mm² | 379mm² | 294mm² | 190mm² | 159mm² |
| SM数量 | 144 (完整) | 80 | 60 | 36 | 24 |
| CUDA核心 | 18432 | 10240 | 7680 | 4608 | 3072 |
| Tensor Core | 576 (第四代) | 320 | 240 | 144 | 96 |
| RT Core | 144 (第三代) | 80 | 60 | 36 | 24 |
| L2缓存 | 72MB | 64MB | 48MB | 32MB | 32MB |
| 显存位宽 | 384-bit | 256-bit | 192-bit | 128-bit | 128-bit |
| 显存类型 | GDDR6X | GDDR6X | GDDR6X | GDDR6 | GDDR6 |
| TDP | 450W | 320W | 260W | 150W | 115W |

#### 架构框图

```mermaid
graph TB
    subgraph AD102["AD102 架构框图"]
        GPC0["GPC 0<br/>12 SM + 12 RT Core + 48 Tensor Core"]
        GPC1["GPC 1<br/>12 SM + 12 RT Core + 48 Tensor Core"]
        GPC2["GPC 2<br/>12 SM + 12 RT Core + 48 Tensor Core"]
        GPC3["GPC 3<br/>12 SM + 12 RT Core + 48 Tensor Core"]
        GPC4["GPC 4<br/>12 SM + 12 RT Core + 48 Tensor Core"]
        GPC5["GPC 5<br/>12 SM + 12 RT Core + 48 Tensor Core"]
        
        ROP["12个ROP分区<br/>192个ROP单元"]
        L2["72MB L2缓存<br/>12×6MB分区"]
        MC0["显存控制器<br/>32-bit"]
        MC1["显存控制器<br/>32-bit"]
        MC2["显存控制器<br/>32-bit"]
        
        MC3["显存控制器<br/>32-bit"]
        MC4["显存控制器<br/>32-bit"]
        MC5["显存控制器<br/>32-bit"]
        
        GPC0 --> L2
        GPC1 --> L2
        GPC2 --> L2
        GPC3 --> L2
        GPC4 --> L2
        GPC5 --> L2
        
        L2 --> MC0
        L2 --> MC1
        L2 --> MC2
        L2 --> MC3
        L2 --> MC4
        L2 --> MC5
        
        MC0 --> GDDR6X["GDDR6X 2GB"]
        MC1 --> GDDR6X
        MC2 --> GDDR6X
        MC3 --> GDDR6X
        MC4 --> GDDR6X
        MC5 --> GDDR6X
        
        GPC0 --> ROP
        GPC5 --> ROP
    end
```

#### Ada SM（流处理器）内部结构

每个Ada SM包含128个CUDA核心、4个第三代RT Core、16个第四代Tensor Core和256KB寄存器文件：

```mermaid
graph TB
    subgraph SM["Ada SM (Streaming Multiprocessor)"]
        direction TB
        
        subgraph Partition_A["Partition A"]
            CUDA_A0["CUDA Core ×16"]
            CUDA_A1["CUDA Core ×16"]
            CUDA_A2["CUDA Core ×16"]
            CUDA_A3["CUDA Core ×16"]
        end
        
        subgraph Partition_B["Partition B"]
            CUDA_B0["CUDA Core ×16"]
            CUDA_B1["CUDA Core ×16"]
            CUDA_B2["CUDA Core ×16"]
            CUDA_B3["CUDA Core ×16"]
        end
        
        TC0["Tensor Core<br/>×4 (第四代)"]
        TC1["Tensor Core<br/>×4 (第四代)"]
        TC2["Tensor Core<br/>×4 (第四代)"]
        TC3["Tensor Core<br/>×4 (第四代)"]
        
        RTC["RT Core<br/>×1 (第三代)"]
        
        Warp_Scheduler["4个Warp调度器<br/>每个调度器对应一个Partition"]
        Register_File["寄存器文件<br/>256KB"]
        Shared_Mem["共享内存 / L1数据缓存<br/>128KB"]
        
        Warp_Scheduler --> Partition_A
        Warp_Scheduler --> Partition_B
        Partition_A --> TC0
        Partition_A --> TC1
        Partition_B --> TC2
        Partition_B --> TC3
        Partition_A --> RTC
        Partition_B --> RTC
        Partition_A --> Shared_Mem
        Partition_B --> Shared_Mem
    end
```

#### Ada架构关键创新

**着色器执行重排序（SER）**

传统GPU在进行光线追踪时，部分线程因光线不命中而提前完成，其余线程仍在执行，导致Warp内利用不足。Ada的SER将着色器线程动态分组成相似工作负载后重新调度：

```
传统方式（Ampere）:
[Warp 0] Ray A → Miss → 空闲 | Ray B → Hit → 阴影计算 | ...
[Warp 1] Ray C → Hit → 着色  | Ray D → Miss → 空闲     | ...
            ↑ 50% GPU利用率浪费

Ada SER优化:
[Warp 0] Ray A → Miss, Ray D → Miss → 合并Miss路径处理
[Warp 1] Ray B → Hit, Ray C → Hit   → 合并Hit路径处理
            ↑ 接近100%利用率
```

SER在光线追踪密集型场景中可带来最高**2倍着色性能提升**。

**DLSS 3帧生成**

DLSS 3利用光流加速器（OFA，Optical Flow Accelerator）分析连续帧的运动向量，结合AI模型生成全新的中间帧：

```mermaid
graph LR
    subgraph DLSS_3["DLSS 3 帧生成流程"]
        A["传统渲染帧 A"] --> OF["光流加速器<br/>分析运动向量"]
        B["传统渲染帧 B"] --> OF
        
        OF --> AA["AI帧生成<br/>(CNN模型)"]
        
        A --> AA
        
        AA --> Fake["生成中间帧<br/>(AI生成)"]
        
        A --> Combine["帧序列组合<br/>A → AI_帧 → B → AI_帧 → C"]
        Fake --> Combine
        B --> Combine
    end
```

效果：传统渲染30fps → DLSS 3插帧后可达~90fps，延迟增加微弱（~30ms的帧缓存）。

#### 性能数据（RTX 4090）

| 指标 | RTX 4090 (Ada) | RTX 3090 (Ampere) | 提升 |
|------|---------------|-------------------|------|
| 单精度(FP32)理论性能 | 82.6 TFLOPS | 35.6 TFLOPS | 2.3x |
| Tensor Core (FP16) | 660.8 TFLOPS | 142.6 TFLOPS | 4.6x |
| 光线追踪(混合) | 91 GFLOPS | 58 GFLOPS | 1.6x |
| 显存带宽 | 1,008 GB/s | 936 GB/s | 1.08x |
| L2缓存 | 72MB | 6MB | 12x |
| 游戏功耗(平均) | ~320W | ~320W | — |
| 能效(FP32/Watt) | 258 GFLOPS/W | 111 GFLOPS/W | 2.3x |

### Ampere架构（RTX 30系列）

Ampere（GA10x系列）是NVIDIA 2020年发布的架构，基于Samsung 8N制程，首次在产品全系列普及光线追踪和第二代RT Core。

#### GA102核心规格

| 参数 | GA102 | GA104 | GA106 | GA107 |
|------|-------|-------|-------|-------|
| 晶体管数 | 283亿 | 174亿 | 120亿 | 87亿 |
| 芯片面积 | 628mm² | 392mm² | 275mm² | 200mm² |
| SM数量 | 84 | 48 | 30 | 20 |
| CUDA核心 | 10752 | 6144 | 3840 | 2560 |
| Tensor Core (第三代) | 336 | 192 | 120 | 80 |
| RT Core (第二代) | 84 | 48 | 30 | 20 |
| L2缓存 | 6MB | 4MB | 3MB | 2MB |
| TDP | 350W | 320W | 200W | 115W |

#### Ampere关键创新

1. **第二代RT Core**：新增三角形插值单元，BVH遍历加速，光线交计算提高1.7倍
2. **第三代Tensor Core**：支持稀疏矩阵加速（2:4结构化稀疏），理论性能翻倍
3. **2:4结构化稀疏**：矩阵每4个元素允许2个为零，Tensor Core自动跳过零元素计算
4. **HDMI 2.1**：首次支持48Gbps带宽，实现8K@60Hz输出

```mermaid
graph TD
    subgraph Sparse["2:4 结构化稀疏原理"]
        Dense["稠密矩阵<br/>4×4 = 16个元素<br/>16次乘加"] --> Sparsify["稀疏化<br/>保留最大的2个值"]
        Sparsify --> SparseMat["稀疏矩阵<br/>4×4 = 8个非零值<br/>8次乘加"]
        SparseMat --> Result["性能提升 = 2x<br/>精度损失 < 1%"]
    end
```

**性能对比**：在ResNet-50推理中，2:4稀疏化使Tensor Core吞吐量从~1,900 img/s提升到~3,700 img/s，准确率下降仅0.3%。

### Hopper架构（数据中心）

Hopper（GH100）是NVIDIA 2022年发布的数据中心架构，专为AI训练和HPC设计：

| 参数 | GH100 (H100) |
|------|-------------|
| 晶体管数 | 800亿 |
| 制程 | TSMC 4N |
| 芯片面积 | 814mm² |
| SM数量 | 132 |
| CUDA核心 | 16896 |
| Tensor Core (第四代) | 528 |
| Transformer引擎 | 支持（FP8格式） |
| HBM3显存 | 80GB |
| 显存带宽 | 3.35 TB/s |
| TDP | 700W |
| NVLink带宽 | 900 GB/s (18×NVLink 4.0) |

#### Transformer引擎

Hopper引入Transformer引擎（Transformer Engine, TE），自动在训练过程中选择最佳数值精度：

```mermaid
graph LR
    subgraph TE["Transformer Engine 工作流"]
        Input["FP32权重"] --> Analysis["逐层分析<br/>激活值分布"]
        Analysis --> Decide{"选择精度"}
        Decide -->|"无溢出风险"| FP8["FP8前向传播<br/>2x吞吐量"]
        Decide -->|"存在溢出"| FP16["FP16前向传播"]
        FP8 --> Monitor["监控统计量"]
        FP16 --> Monitor
        Monitor --> Analysis
    end
```

实际效果：GPT-3 175B训练速度提升2x，BF16精度保持。

### Blackwell架构（2024）

Blackwell是NVIDIA 2024年最新架构，实现多项重大突破：

| 参数 | GB100 (B200) | GB202 (RTX 5090) |
|------|-------------|------------------|
| 芯片设计 | 双芯片封装(2×2080mm²) | 双芯片封装 |
| 晶体管数 | 2080亿 | 约1000亿 |
| 制程 | TSMC 4NP | TSMC 4NP |
| SM数量 | 168+ | 约192(完整) |
| Tensor Core (第五代) | 支持FP4 | 支持FP4 |
| HBM3e显存 | 192GB | 28GB GDDR7 |
| 显存带宽 | 8 TB/s | 约1.5 TB/s |
| TDP | 1000W | 600W |

#### 关键创新

1. **双芯片封装**：利用NVLink-C2C（Chip-to-Chip）互连，2个Die表现为单一逻辑GPU
2. **FP4支持**：首次支持4位浮点数，AI推理性能进一步提升
3. **第二代Transformer引擎**：支持FP4/FP6/FP8/FP16动态切换
4. **安全AI服务**：内置机密计算硬件

## AMD GPU架构

### 架构代号一览

AMD的消费级GPU采用RDNA架构，数据中心使用CDNA架构：

| 架构 | 发布 | 制程 | 代表产品 | 关键创新 |
|------|------|------|----------|----------|
| GCN 1.0 | 2012 | 28nm | HD 7970 | 通用计算优化 |
| GCN 5.0 | 2017 | 14nm | RX Vega 64 | HBM2显存 |
| RDNA 1 | 2019 | 7nm | RX 5700 XT | 全新CU设计-图形优化 |
| RDNA 2 | 2020 | 7nm | RX 6900 XT | 光线追踪, Infinity Cache |
| RDNA 3 | 2022 | 5nm+6nm | RX 7900 XTX | Chiplet封装，双发指令 |
| RDNA 4 | 2024 | 4nm | RX 8000系列 | 光线追踪架构重设计 |
| CDNA 1 | 2020 | 7nm | MI100 | AI训练优化 |
| CDNA 2 | 2021 | 6nm | MI250X | Matrix Core，OAM封装 |
| CDNA 3 | 2023 | 5nm+6nm | MI300X | Chiplet，APU融合 |
| CDNA 4 | 2024 | 3nm+4nm | MI400系列 | 先进封装 |

### RDNA 3架构（RX 7000系列）

RDNA 3是AMD首次在消费级GPU中采用Chiplet设计的架构，GCD（Graphics Compute Die）采用5nm，MCD（Memory Cache Die）采用6nm。

#### Navi 31核心规格

```mermaid
graph TB
    subgraph RDNA3["RDNA 3 (Navi 31) Chiplet设计"]
        GCD["GCD (Graphics Compute Die)<br/>5nm TSMC<br/>≈300mm²<br/>24个CU"]
        
        MCD0["MCD 0<br/>6nm<br/>16MB Infinity Cache"]
        MCD1["MCD 1<br/>6nm<br/>16MB Infinity Cache"]
        MCD2["MCD 2<br/>6nm<br/>16MB Infinity Cache"]
        MCD3["MCD 3<br/>6nm<br/>16MB Infinity Cache"]
        MCD4["MCD 4<br/>6nm<br/>16MB Infinity Cache"]
        MCD5["MCD 5<br/>6nm<br/>16MB Infinity Cache"]
        
        GCD <--> IF["Infinity Fabric<br/>5.3 TB/s"]
        IF <--> MCD0
        IF <--> MCD1
        IF <--> MCD2
        IF <--> MCD3
        IF <--> MCD4
        IF <--> MCD5
    end
```

| 参数 | Navi 31 (RX 7900 XTX) | Navi 32 (RX 7800 XT) | Navi 33 (RX 7600) |
|------|----------------------|----------------------|-------------------|
| GCD制程 | 5nm | 5nm | 6nm |
| MCD制程 | 6nm | 6nm | 整合 |
| 晶体管数 | 577亿 | 281亿 | 133亿 |
| 计算单元(CU) | 96 (6144流处理器) | 60 (3840流处理器) | 32 (2048流处理器) |
| AI加速器 | 192 (双发) | 120 (双发) | 64 (双发) |
| RT加速器 | 96 (第二代) | 60 (第二代) | 32 (第二代) |
| Infinity Cache | 96MB | 64MB | 32MB |
| 显存 | 24GB GDDR6 | 16GB GDDR6 | 8GB GDDR6 |
| 显存带宽 | 960 GB/s | 624 GB/s | 288 GB/s |
| 有效带宽(带Cache) | ~3.5 TB/s | ~2.0 TB/s | ~500 GB/s |
| TDP | 355W | 263W | 165W |

#### RDNA 3计算单元（CU）内部结构

```mermaid
graph TB
    subgraph CU["RDNA 3 计算单元 (CU)"]
        direction TB
        
        subgraph SIMD_Group["双发SIMD组"]
            S0["SIMD32单元<br/>32 ALU"]
            S1["SIMD32单元<br/>32 ALU"]
        end
        
        Scalar_Unit["标量单元<br/>（地址生成+控制流）"]
        
        AI0["AI加速器<br/>Wave MMA<br/>FP16/BF16"]
        
        RT["Ray Tracing<br/>加速器"]
        
        VGPR["向量寄存器文件<br/>2×128KB"]
        SGPR["标量寄存器文件<br/>16KB"]
        LDS["本地数据共享<br/>128KB"]
        L0["L0指令缓存<br/>32KB"]
        K_Cache["标量K缓存<br/>16KB"]
        
        Scalar_Unit --> SGPR
        SIMD_Group --> VGPR
        SIMD_Group --> AI0
        Scalar_Unit --> K_Cache
        SIMD_Group --> LDS
        AI0 --> LDS
    end
```

#### RDNA 3关键创新

**双发指令（Dual Issue）**

RDNA 3的CU可以每个时钟周期发射两条指令——一条标量指令和一条向量指令，或者两条向量指令（特定条件）：

```
RDNA 2（单发）:
┌──────────────────────┐
│ 周期1: V_ADD_F32     │ → 32个线程的浮点加法
│ 周期2: V_MUL_F32     │ → 32个线程的浮点乘法
│ 周期3: S_LOAD        │ → 标量加载（地址计算）
└──────────────────────┘
处理器利用率: ~60%

RDNA 3（双发）:
┌──────────────────────┐
│ 周期1: V_ADD_F32 + S_LOAD  │ → 向量加法 + 标量加载同时执行
│ 周期2: V_MUL_F32 + V_ADD   │ → 两条向量指令（数据无关）
│ 周期3: S_LOAD + S_LOAD     │ → 双标量加载
└──────────────────────┘
处理器利用率: ~85-90%
```

双发指令在部分工作负载中可提供高达**1.5-1.7倍**的指令吞吐量提升。

**Chiplet设计优势**

传统单芯片设计与RDNA 3 Chiplet对比：

| 维度 | 传统单芯片 (RDNA 2) | Chiplet设计 (RDNA 3) |
|------|-------------------|---------------------|
| 单芯片面积 | 520mm² (Navi 21) | 300mm² (GCD) + 6×35mm² (MCD) |
| 制程选择 | 全部用7nm | 计算用5nm，缓存用6nm |
| 良率成本 | 低良率，一片报废全损 | 高良率，MCD坏一片不影响GCD |
| 总成本估算 | ~$200 (7nm大芯片) | ~$150 (5nm+6nm混合) |
| 扩展性 | 全系列不同设计 | GCD复用，增减MCD即可 |

#### 实测性能对比

| 基准测试 | RX 7900 XTX | RTX 4080 Super | 胜负 |
|----------|-------------|----------------|------|
| 4K光栅化(平均) | 基准100% | 97% | RX领先3% |
| 4K光追(平均) | 基准100% | 127% | RTX领先27% |
| 功耗(4K游戏平均) | 325W | 280W | RTX节能15% |
| 能效(FPS/W) | 基准100% | 115% | RTX领先15% |
| 价格(2024年初) | ~$950 | ~$999 | RX更优 |

RDNA 3在光栅化性能上强劲，价格有竞争力，但在光追性能和能效上仍落后于NVIDIA的Ada架构。

### RDNA 2架构（RX 6000系列）

RDNA 2是AMD首款硬件光线追踪架构，同样采用7nm制程：

| 参数 | Navi 21 (RX 6900 XT) | Navi 22 (RX 6800) | Navi 23 (RX 6600) |
|------|---------------------|-------------------|-------------------|
| 晶体管数 | 268亿 | 172亿 | 110亿 |
| 芯片面积 | 519mm² | 336mm² | 237mm² |
| 计算单元(CU) | 80 (5120流处理器) | 60 (3840流处理器) | 28 (1792流处理器) |
| RT加速器 | 80 | 60 | 28 |
| Infinity Cache | 128MB | 96MB | 32MB |
| 显存 | 16GB GDDR6 | 16GB GDDR6 | 8GB GDDR6 |
| 显存带宽 | 512 GB/s | 460 GB/s | 224 GB/s |
| 有效带宽(带Cache) | ~2.0 TB/s | ~1.7 TB/s | ~400 GB/s |
| TDP | 300W | 250W | 132W |

**Infinity Cache工作原理**：

AMD的Infinity Cache是一个GPU片上大容量缓存，位于显存控制器与计算单元之间：

```mermaid
graph TD
    CU_Group["计算单元(CU) 80组"] --> L0["L0缓存<br/>32KB × 80"]
    L0 --> L1["L1缓存<br/>128KB × 5(WGP)"]
    L1 --> IC["Infinity Cache<br/>128MB (L3)"]
    IC --> MC["6×64位显存控制器<br/>总位宽 384-bit"]
    MC --> DRAM["GDDR6 16GB<br/>512 GB/s"]
```

相比传统仅依赖显存带宽的设计，Infinity Cache通过高命中率（通常~60-70%）显著降低有效内存延迟，使AMD能用成本较低的GDDR6实现接近GDDR6X的有效带宽。

## Intel Arc GPU架构

Intel在2022年正式重返独立GPU市场，推出Arc系列（代号Alchemist），基于Xe HPG微架构。

### Xe HPG架构（Alchemist）

Arc Alchemist是Intel首款面向游戏玩家的独立GPU架构，基于台积电6nm制程。

#### ACM-G10核心规格

| 参数 | ACM-G10 (A770) | ACM-G11 (A580) | ACM-G12 (A380) |
|------|---------------|---------------|---------------|
| 晶体管数 | 217亿 | 约100亿 | 约72亿 |
| 芯片面积 | 406mm² | 约200mm² | 约150mm² |
| Xe核心 | 32 (512 EU) | 24 (384 EU) | 8 (128 EU) |
| XMX矩阵引擎 | 512 | 384 | 128 |
| 光线追踪单元 | 32 | 24 | 8 |
| L2缓存 | 16MB | 8MB | 4MB |
| 显存 | 16GB GDDR6 | 8GB GDDR6 | 6GB GDDR6 |
| 显存带宽 | 560 GB/s | 448 GB/s | 186 GB/s |
| TDP | 225W | 175W | 75W |

#### Xe核心内部结构

```mermaid
graph TB
    subgraph Xe_Core["Xe核心 (Xe Core)"]
        direction TB
        
        subgraph EU_Array["EU阵列"]
            EU0["EU 0<br/>8×ALU + 分支"]
            EU1["EU 1<br/>8×ALU + 分支"]
            EU2["EU 2<br/>8×ALU + 分支"]
            EU3["EU 3<br/>8×ALU + 分支"]
            EU4["EU 4<br/>8×ALU + 分支"]
            EU5["EU 5<br/>8×ALU + 分支"]
            EU6["EU 6<br/>8×ALU + 分支"]
            EU7["EU 7<br/>8×ALU + 分支"]
        end
        
        Thread_Sort["线程排序单元<br/>（Thread Sorting Unit）"]
        SLM["共享本地内存<br/>128KB"]
        L1_D["L1数据缓存<br/>64KB"]
        
        XMX_Engine["XMX矩阵引擎<br/>（Xe Matrix eXtension）<br/>FP16/BF16/INT8"]
        
        Ray_Tracing["光线追踪单元<br/>BVH遍历 + 交计算"]
        
        EU_Array --> Thread_Sort
        Thread_Sort --> SLM
        EU_Array --> XMX_Engine
        EU_Array --> Ray_Tracing
        Thread_Sort --> L1_D
    end
```

#### Intel Arc关键创新

**XeSS超采样技术**

Intel的XeSS（Xe Super Sampling）采用AI驱动的深度学习超采样，与NVIDIA DLSS和AMD FSR形成三方竞争：

| 特性 | XeSS 1.x | DLSS 3 | FSR 3 |
|------|---------|--------|-------|
| AI模型 | 基于CNN | 基于CNN+Transformer | 无AI（分析算法） |
| 硬件依赖 | XMX矩阵引擎 | Tensor Core | 无（通用着色器） |
| 跨平台 | Intel Arc + 其他GPU | NVIDIA RTX | AMD+NVIDIA+Intel |
| 帧生成 | 无 | 有 | 有（Fluid Motion Frames） |
| 画质 | 良好 | 优秀 | 良好 |
| 性能提升 | ~1.5-2x | ~2-4x | ~1.5-3x |

**线程排序单元（TSU）**

Intel Arc引入TSU（Thread Sorting Unit），在执行复杂着色器时动态重排线程束以减少分歧：

```
无TSU（传统方式）:
[Warp 0] 材质A 材质A 材质B 材质B 材质A 材质A
         ↑ divergence → Warp内线程分两组执行

有TSU:
[Warp 0] 材质A 材质A 材质A 材质A | 先执行A
[Warp 1] 材质B 材质B | 再执行B
         ↑ 通过TSU将同类型工作汇聚
```

在复杂场景中，TSU可提升约10-15%的着色器性能。

#### Intel Arc性能评价

| 指标 | Arc A770 (16GB) | RTX 3060 Ti | RX 6700 XT |
|------|----------------|-------------|------------|
| 4K光栅化 | 100% | 90% | 105% |
| 1440p光栅化 | 100% | 95% | 108% |
| 光线追踪 | 100% | 120% | 110% |
| 驱动成熟度 | 良好(2024) | 成熟 | 成熟 |
| 功耗 | 225W | 200W | 230W |
| 特色 | 16GB显存, AV1编解码 | 生态完善 | 性价比 |

Intel Arc的驱动在2023-2024年间通过持续优化，性能提升约30-50%，从首发时的表现不佳到现在的具备竞争力。

## 专用AI加速架构



![Tensor Core与CUDA Core矩阵乘法对比示意图](../../assets/4553ba5f-9eb8-4cb7-8fc3-5251ffe7b453.jpg)

*Tensor Core在一个周期内完成16次乘加，等效于16个CUDA Core的工作量*

### Tensor Core（NVIDIA）

Tensor Core是NVIDIA从Volta（2017年）开始引入的专用矩阵运算单元，专为AI训练和推理中的矩阵乘法（GEMM）和卷积运算优化。

#### Tensor Core代际演进

| 代际 | 架构 | 支持精度 | 单SM数量 | 每周期操作数 | 累积性能提升 |
|------|------|---------|---------|------------|------------|
| 第一代 | Volta | FP16 | 8 | 64 | 基准 |
| 第二代 | Turing | FP16, INT8, INT4 | 8 | 256 | 4x |
| 第三代 | Ampere | FP16, BF16, INT8, TF32 | 4 | 256 | 4x |
| 第四代 | Ada/Hopper | FP8, FP16, BF16, INT8 | 4 | 512 | 8x |
| 第五代 | Blackwell | FP4, FP8, FP16, BF16 | 4+ | 1024 | 16x |

#### Tensor Core vs CUDA Core矩阵乘法

对于 $4 \times 4$ 矩阵乘法 $C = A \times B + C$：

```mermaid
graph TD
    subgraph CUDA_Core["CUDA Core (FMAD)"]
        Step1["1. 加载A[0][0]和B[0][0] → C[0][0] += A[0][0] × B[0][0]"]
        Step2["2. 加载A[0][1]和B[1][0] → C[0][0] += A[0][1] × B[1][0]"]
        Step3["3. ...共需16次乘加<br/>每次乘加 = 1个CUDA Core × 1个周期"]
        Step4["4. 总计: 16个CUDA Core执行16个周期"]
    end
    
    subgraph Tensor_Core["Tensor Core"]
        TStep1["1. 一次性加载4×4矩阵A和4×4矩阵B"]
        TStep2["2. Tensor Core内部并行执行16次乘加<br/>4×4 = 16次融合乘加 (FMA)"]
        TStep3["3. 总计: 1个Tensor Core执行1个周期"]
        TStep4["4. 等价工作量: 16倍CUDA Core吞吐量"]
    end
```

**实际性能体现**：在A100上，FP32 Tensor Core提供156 TFLOPS，而CUDA Core仅提供78 TFLOPS——Tensor Core用一半的计算资源实现了双倍吞吐量。

### Matrix Core（AMD）

AMD的Matrix Core对标NVIDIA Tensor Core，是CDNA 2（MI200系列）引入的AI矩阵加速器：

| 参数 | MI250X Matrix Core | A100 Tensor Core |
|------|-------------------|-----------------|
| FP32矩阵 | 189 TFLOPS | 156 TFLOPS |
| FP16矩阵 | 383 TFLOPS | 312 TFLOPS |
| BF16矩阵 | 383 TFLOPS | 312 TFLOPS |
| INT8矩阵 | 766 TOPS | 624 TOPS |
| 峰值功率 | 500W | 400W |
| 每瓦性能(FP16) | 0.77 TFLOPS/W | 0.78 TFLOPS/W |

AMD Matrix Core在峰值计算能力上略领先，但考虑到功耗差异，每瓦性能基本持平。

### XMX矩阵引擎（Intel）

Intel在Arc和数据中心GPU中引入XMX（Xe Matrix eXtension），功能类似Tensor Core：

| 精度 | XMX吞吐量 (Max 1550) | 等效NVIDIA硬件 |
|------|---------------------|---------------|
| FP32 | 49 TFLOPS | A100: 78 TFLOPS |
| FP16 | 98 TFLOPS | A100: 312 TFLOPS |
| INT8 | 196 TOPS | A100: 624 TOPS |

Intel在AI加速性能上与NVIDIA仍有显著差距，但通过oneAPI生态和性价比策略打开市场。

## 数据中心GPU架构对比

### 主流数据中心GPU一览

| GPU | 架构 | 制程 | FP32 | FP16 | INT8 | 显存 | 显存带宽 | TDP | 价格(估算) |
|-----|------|------|------|------|------|------|---------|-----|-----------|
| NVIDIA B200 | Blackwell | 4NP | ~112 TFLOPS | ~450 TFLOPS | ~900 TOPS | 192GB HBM3e | 8 TB/s | 1000W | ~$30,000 |
| NVIDIA H100 | Hopper | 4N | 60 TFLOPS | 2000 TFLOPS* | 4000 TOPS* | 80GB HBM3 | 3.35 TB/s | 700W | ~$25,000 |
| NVIDIA A100 | Ampere | 7nm | 19.5 TFLOPS | 312 TFLOPS* | 624 TOPS* | 80GB HBM2e | 2.0 TB/s | 400W | ~$10,000 |
| AMD MI300X | CDNA 3 | 5nm+6nm | 61.4 TFLOPS | 653 TFLOPS | 1306 TOPS | 192GB HBM3 | 5.2 TB/s | 750W | ~$15,000 |
| AMD MI250X | CDNA 2 | 6nm | 47.9 TFLOPS | 383 TFLOPS | 766 TOPS | 128GB HBM2e | 3.2 TB/s | 560W | ~$12,000 |
| Intel Max 1550 | Xe HPC | 7nm | 49 TFLOPS | 98 TFLOPS | 196 TOPS | 128GB HBM2e | 3.2 TB/s | 600W | ~$10,000 |

*注：NVIDIA的FP16/INT8值包含稀疏加速（2:4）的2x倍率。

### AI训练集群架构

```mermaid
graph TB
    subgraph Node["训练节点 (8×GPU)"]
        GPU0["GPU 0"]
        GPU1["GPU 1"]
        GPU2["GPU 2"]
        GPU3["GPU 3"]
        GPU4["GPU 4"]
        GPU5["GPU 5"]
        GPU6["GPU 6"]
        GPU7["GPU 7"]
        
        GPU0 <--> NVSwitch["NVSwitch / Infinity Fabric"]
        GPU1 <--> NVSwitch
        GPU2 <--> NVSwitch
        GPU3 <--> NVSwitch
        GPU4 <--> NVSwitch
        GPU5 <--> NVSwitch
        GPU6 <--> NVSwitch
        GPU7 <--> NVSwitch
    end
    
    Node --> NIC["NIC<br/>8×200/400 Gb/s"]
    NIC --> Switch["集群网络<br/>(InfiniBand / Ethernet)"]
    Switch --> Other_Nodes["其他训练节点"]
    Switch --> Storage["分布式存储"]
```

### AI训练性能对比

以下为典型深度学习模型的训练性能对比（每个GPU的性能）：

| 模型 | 参数量 | H100 | MI300X | B200 (估计) |
|------|--------|------|--------|------------|
| GPT-3 | 175B | ~160K tok/s | ~140K tok/s | ~300K tok/s |
| LLaMA 2 70B | 70B | ~400K tok/s | ~350K tok/s | ~750K tok/s |
| Stable Diffusion XL | 2.6B | ~12 img/s | ~10 img/s | ~22 img/s |
| ResNet-50 | 25M | ~4,000 img/s | ~3,500 img/s | ~7,500 img/s |

## GPU架构设计权衡

### 面积-性能-功耗三角

所有GPU架构设计都面临着面积（Die Size）、性能和功耗的三角约束：

```mermaid
graph TD
    A["芯片面积<br/>越大→更多SM/CU<br/>但也更高成本和功耗"] --> T[""]
    P["性能<br/>更高时钟+更多单元<br/>但功耗指数级上升"] --> T
    W["功耗<br/>更大功耗→更高散热成本<br/>但限制了芯片规模"] --> T
    T --> Balance["架构设计的平衡点"]
    
    A -.->|"~$15,000/mm² (5nm)"| Cost["成本考量"]
    P -.->|"频率每升10% → 功耗升20-30%"| Freq["频率墙"]
    W -.->|"800W是风冷极限"| Thermal["散热限制"]
```

### 各厂商设计哲学差异

```mermaid
graph LR
    subgraph NVIDIA["NVIDIA设计哲学"]
        N1["大核心 + 高功耗"]
        N2["专用加速器(Tensor/RT)"]
        N3["CUDA生态锁定"]
        N4["垂直整合(硬件+驱动+CUDA库)"]
        N5["每代架构激进创新"]
    end
    
    subgraph AMD["AMD设计哲学"]
        A1["Chiplet降低成本和升级难度"]
        A2["通用硬件+软件实现"]
        A3["开放标准(ROCm/HIP)"]
        A4["兼容性优先"]
        A5["性价比战略"]
    end
    
    subgraph Intel["Intel设计哲学"]
        I1["架构创新(TSU/XMX)"]
        I2["AI加持渲染(XeSS)"]
        I3["oneAPI跨架构"]
        I4["学习追赶阶段"]
        I5["AV1编解码差异化"]
    end
```

### 关键权衡对比

| 设计决策 | NVIDIA选择 | AMD选择 | Intel选择 | 影响 |
|----------|-----------|---------|-----------|------|
| 芯片规模 | 大(die)，高成本 | Chiplet，混合制程 | 中规模单die | 成本和扩展性 |
| 缓存策略 | 超大L2 (72MB) | 大Infinity Cache (96MB) | 中等L2 (16MB) | 有效带宽和延迟 |
| 光线追踪 | 专用RT Core | 专用RT加速器 | 专用RT单元 | 光追性能差异 |
| AI加速 | Tensor Core (深度优化) | Matrix Core | XMX (较基础) | AI生态差距 |
| 软件生态 | 闭源CUDA (最强) | 开源ROCm (追赶) | openAPI (起步) | 开发者生态 |
| 显存策略 | GDDR6X/HBM3 | GDDR6/Infinity Cache | GDDR6 | 成本和带宽 |
| 互连技术 | NVLink (私有) | Infinity Fabric (开放) | CXL (开放) | 多卡扩展性 |

## 架构选型指南

### 按使用场景选择

| 场景 | 推荐GPU架构 | 推荐型号 | 理由 |
|------|------------|---------|------|
| AI大模型训练 | NVIDIA Hopper/Blackwell | H100/B200 | CUDA+TensorRT生态无人能及 |
| AI训练(预算敏感) | AMD CDNA 3 | MI300X | 显存更大，性价比高 |
| 大模型推理 | NVIDIA Hopper/Blackwell | H100/B200 | TensorRT量化工具成熟 |
| 通用HPC | NVIDIA / AMD | A100 / MI250X | CUDA/HIP双生态 |
| 4K游戏(旗舰) | NVIDIA Ada Lovelace | RTX 4090 | 光追+DLSS体验最佳 |
| 4K游戏(性价比) | AMD RDNA 3 | RX 7900 XTX | 光栅化性能强劲，价格更低 |
| 2K游戏(中端) | AMD RDNA 3 / Intel Arc | RX 7800 XT / A770 | 性价比竞争激烈 |
| 内容创作 | NVIDIA Ada | RTX 4080 Super | CUDA加速广泛支持 |
| AV1视频编码 | Intel Arc | A770 | Intel最先支持AV1 |
| 多GPU训练 | NVIDIA | H100 + NVLink | NVLink通信效率最高 |

### 按显存需求

| 场景 | 最低显存 | 推荐显存 | 选择建议 |
|------|---------|---------|---------|
| 2K游戏 | 8GB | 12GB | RTX 4070 / RX 7800 XT |
| 4K游戏 | 12GB | 16GB+ | RTX 4080 S / RX 7900 XTX |
| Stable Diffusion | 8GB | 16GB+ | RTX 4090 (24GB最佳) |
| LLaMA 7B推理 | 16GB | 24GB | RTX 4090 / A6000 |
| LLaMA 13B推理 | 24GB | 48GB | A6000 / RTX 6000 Ada |
| LLaMA 70B推理(量化) | 48GB | 80GB+ | A100 / H100 |
| 专业数据科学 | 16GB | 32GB+ | RTX 6000 Ada / A100 |

## 未来架构趋势

### 1. 存算一体

传统冯·诺依曼架构的数据搬运瓶颈推动存算一体技术的发展：

```
传统架构: 计算←→内存（数据搬运占80%+功耗）
存算一体: 计算在内存内完成（减少移动）

实际产品:
- Samsung HBM-PIM (2021) — HBM内集成计算单元
- AMD MI300 — 整合CPU+GPU统一内存访问
- 近存计算: H100的HBM3与计算单元更接近
```

### 2. Chiplet与先进封装

Chiplet设计正成为行业趋势：

| 优势 | 说明 | 代表产品 |
|------|------|---------|
| 良率提升 | 小芯片良率高于大芯片 | AMD RDNA 3 (GCD+MCD) |
| 混合制程 | 计算用先进制程，IO用成熟制程 | AMD RDNA 3, Intel Ponte Vecchio |
| 模块化扩展 | 同类chiplet堆叠扩展性能 | NVIDIA B200 (双芯片) |
| 异构集成 | 不同功能Die集成 | AMD MI300 (CPU+GPU) |

### 3. AI集成持续深化

```
2022: Tensor Core × Transformer Engine (H100)
2024: FP4精度 + 双芯片封装 (Blackwell)
2025+: 神经网络渲染成为主流程
         AI驱动的架构自动调优
         编译器-Tensor Core联合优化
```

### 4. 软件定义的灵活性

未来GPU可能从固定功能硬件转向更多软件可编程：

- **NVIDIA**: CUDA → GPU计算Kernel → AI自动优化
- **AMD**: RDNA → ROCm开放平台 → 硬件抽象层HSA
- **Intel**: Xe → oneAPI统一编程 → CXL互连标准

## 总结

主流GPU架构的竞争已从单纯的光栅化性能扩展到AI加速、光线追踪、能效比和软件生态的全方位较量。

| 架构 | 综合实力 | 优势领域 | 短板 |
|------|---------|---------|------|
| NVIDIA Ada/Hopper/Blackwell | ★★★★★ | AI训练、光追、生态 | 价格昂贵、功耗高 |
| AMD RDNA 3 / CDNA 3 | ★★★★ | 性价比、光栅化、显存 | 光追、软件生态 |
| Intel Arc / Xe | ★★★ | 视频编码、驱动进步 | AI生态、游戏兼容性 |

对于开发者而言，选择GPU架构需要综合考虑计算需求、软件生态、总体拥有成本和未来扩展性。NVIDIA凭借CUDA生态护城河在AI领域占据主导，AMD以开放标准和性价比策略在中高端市场保持竞争力，Intel则通过不断创新和差异化功能逐步追赶。理解这些架构的设计理念和性能特性，是做出明智选型决策的基础。

## 参考文献

- NVIDIA Ada GPU Architecture Whitepaper (2022). https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf
- NVIDIA H100 Tensor Core GPU Architecture. https://resources.nvidia.com/en-us-tensor-core
- AMD RDNA 3 Architecture Whitepaper (2022). https://www.amd.com/en/technologies/rdna-3
- AMD CDNA 3 Architecture. https://www.amd.com/en/technologies/cdna
- Intel Xe HPG Architecture Overview (2022). https://www.intel.com/content/www/us/en/developer/articles/technical/intel-xe-hpg-architecture.html
- Tom's Hardware GPU Architecture Guide (2024). https://www.tomshardware.com/reviews/gpu-architecture
- Hot Chips Conference Proceedings (2022-2024)
- IEEE International Solid-State Circuits Conference (ISSCC) Proceedings

