---
title: "集成显卡与核显"
path: "hardware/gpu/integrated"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:45.793Z"
---
# 集成显卡与核显

集成显卡（Integrated Graphics Processing Unit），通常简称为核显（当集成在 CPU 内部时），是将图形处理单元与中央处理器封装在同一芯片或同一封装内的显卡方案。与独立显卡（Discrete GPU，dGPU）相比，集成显卡共享系统内存、功耗更低、成本更低，是消费级计算设备中**最广泛使用的图形解决方案**。据 Jon Peddie Research 统计，2023 年全球约 85% 的 PC 出货量搭载了某种形式的集成显卡，覆盖从办公笔记本到高端超极本的全品类。

## 发展历史与演进

### 北桥集成时代（1990s—2000s）

早期集成显卡集成在主板北桥芯片中，代表产品包括 Intel 810/815 芯片组（1999 年）和 NVIDIA nForce 系列集成 GPU。这些方案的性能极弱——Intel 810 的 3D 性能在 Quake III 中仅能跑出 10-15 fps——但胜在"免费"，大幅降低了入门级 PC 的总成本。

```mermaid
timeline
    title 集成显卡演进时间线
    1999 : Intel 810 芯片组集成
         : 北桥集成，AGP 接口
    2006 : Intel GMA 系列
         : 支持 DirectX 9
    2010 : Intel HD Graphics
         : 集成于 CPU 内部
         : Clarkdale 架构
    2011 : AMD APU 发布
         : Fusion 架构
         : Llano 系列
    2017 : Intel Iris Plus
         : eDRAM 缓存
    2020 : Apple M1 发布
         : 统一内存架构
    2022 : AMD RDNA 2 核显
         : 680M 性能飞跃
    2023 : Intel Arc 核显
         : Xe-LPG 架构
```

### CPU 集成时代（2010 至今）

Intel 在 2010 年推出的 Clarkdale 处理器首次将 GPU 集成到 CPU 封装中（仍是独立 Die），2011 年的 Sandy Bridge 则将 GPU 和 CPU 放在同一硅片上。这一转变意义重大：**GPU 从"可选项"变成了 CPU 的标准组件**，每颗出货的 Core 处理器都包含图形单元。

AMD 在 2011 年推出 Fusion APU（Accelerated Processing Unit），将 CPU 核心和 GPU 核心整合在同一芯片上，并提出了异构计算（Heterogeneous Computing）的理念——让 GPU 参与通用计算负载。

### 现代核显革命（2020 至今）

Apple M 系列芯片（2020 年）重新定义了集成显卡。M1 内置的 Apple GPU 通过统一内存架构（Unified Memory Architecture）将 CPU 和 GPU 共享同一物理内存池，实现了传统 x86 平台无法比拟的带宽利用效率。随后 Intel 和 AMD 也大幅提升了其核显性能：

- **AMD RDNA 2/3 核显**：Radeon 680M 的理论性能超越 NVIDIA GTX 1050 Ti，可在 1080p 中低画质下流畅运行《赛博朋克 2077》等 3A 大作
- **Intel Xe-LPG 架构**：Meteor Lake 处理器的 Arc 核显首次引入光线追踪硬件支持
- **Qualcomm Adreno**：Snapdragon X Elite 内置的 Adreno GPU 在 AI PC 浪潮中瞄准轻薄本的图形需求

## 集成显卡架构

### 硬件架构分类

根据 GPU 与 CPU 的集成方式，可分为以下几种架构：

| 架构类型 | 位置 | 特点 | 代表产品 |
|---------|------|------|---------|
| 芯片组集成 | 北桥芯片 | 通过 FSB 连接，延迟大，带宽低 | Intel G41，NVIDIA nForce 700 |
| CPU 封装内独立 Die | 与 CPU 在同一封装但不同 Die | 各自独立工艺节点，通过内部总线连接 | Intel Clarkdale，Lynnfield |
| 同芯片集成（Monolithic） | CPU 与 GPU 在同一 Die | 紧密耦合，共享 LLC，低延迟 | Intel Sandy Bridge 起，AMD APU |
| Chiplet 集成 | 通过先进封装互连 | 灵活选择工艺节点，可升级 | AMD Phoenix，Intel Meteor Lake |
| 统一内存 SoC | CPU+GPU+内存控制器统一 | 无数据拷贝，极致效率 | Apple M 系列 |

### 内存架构

集成显卡面临的最大挑战是**内存带宽瓶颈**。独立显卡拥有专用的 GDDR 或 HBM 显存，带宽可达数百 GB/s（RTX 4090 约 1008 GB/s），而集成显卡必须与 CPU 共享系统内存（DDR4/DDR5/LPDDR5），带宽严重受限。

```mermaid
graph TD
    subgraph "独立显卡架构"
        CPU1[CPU] -- PCIe --> GPU1[dGPU]
        GPU1 -- GDDR6X --> VRAM1[专用显存<br/>~1000 GB/s]
    end
    
    subgraph "传统核显架构"
        CPU2[CPU] --> CC[Core Complex]
        CPU2 --> IGP[iGPU 核心]
        CC -- DDR 通道 --> RAM1[系统内存<br/>25-120 GB/s]
        IGP -- DDR 通道 --> RAM1
    end
    
    subgraph "统一内存架构"
        CPU3[CPU 核心] --> MEM[共享内存池<br/>100-800 GB/s]
        GPU3[GPU 核心] --> MEM
        NPU3[NPU] --> MEM
    end
```

**传统核显的内存分配机制**：

1. **固定分配（Fixed）**：在 BIOS 中设置固定大小的显存（如 512MB 或 1GB），系统启动时预留
2. **动态分配（Dynamic / DVMT）**：Intel 的 Dynamic Video Memory Technology，根据负载动态调整显存大小，最大可占系统内存的 50%
3. **弹性分配（Flexible / UMA）**：操作系统和驱动动态协商，按需分配，无固定上限

**带宽瓶颈的缓解技术**：

| 技术 | 描述 | 效果 |
|------|------|------|
| eDRAM / L4 缓存 | CPU 封装内集成小容量高带宽缓存 | 带宽提升 50-100% |
| LPDDR5 高带宽内存 | 使用更高带宽的 LPDDR 代替普通 DDR | X 2-X 3 带宽 |
| 双通道/四通道内存 | 增加内存通道数 | 线性提升带宽 |
| 内存压缩 | 对显存数据实时压缩 | 等效带宽提升 30-50% |
| 零拷贝技术 | 避免 CPU-GPU 间数据搬运 | 减少带宽消耗 |

### Intel Iris Xe 架构

Intel Iris Xe（12 代起）和后续的 Xe-LPG（Meteor Lake）架构是 Intel 在核显领域的重要布局：

- **执行单元（XE Core）**：每个 Xe Core 包含 16 个矢量引擎和 16 个矩阵引擎（XMX），支持 INT8/FP16 加速
- **光线追踪单元**：Meteor Lake 的 Xe-LPG 首次在核显中引入光线追踪硬件
- **频率与功耗**：动态频率 1.0-2.0 GHz，TDP 范围 15W（U 系列）到 45W（H 系列）
- **编解码引擎**：支持 AV1 硬件编码/解码，HEVC 10/12-bit 解码

| 代际 | 架构 | EU 数量 | 频率 | 最大 FP32 TFLOPS | 显存方案 |
|------|------|---------|------|-----------------|---------|
| Gen12 (Tiger Lake) | Xe-LP | 96 | 1.1 GHz | ~1.7 | LPDDR4/4X |
| Gen12.2 (Alder Lake) | Xe-LP | 96 | 1.45 GHz | ~2.2 | DDR5/LPDDR5 |
| Gen12.7 (Raptor Lake) | Xe-LP | 96 | 1.65 GHz | ~2.5 | DDR5/LPDDR5 |
| Gen12.8 (Meteor Lake) | Xe-LPG | 128 | 2.0 GHz | ~4.1 | LPDDR5X-7467 |

### AMD RDNA 2/3 核显架构

AMD 的 Radeon 600M/700M 系列核显基于 RDNA 2/3 架构，性能是 x86 平台上最强的集成显卡：

```mermaid
graph LR
    subgraph "RDNA 3 iGPU 架构 (Phoenix)"
        CU1[CU<br/>WGP 0] --> SM[共享资源<br/>L1 $, L2 $]
        CU2[CU<br/>WGP 1] --> SM
        CU3[CU<br/>WGP 2] --> SM
        CU4[CU<br/>WGP 3] --> SM
        SM --> MC[内存控制器<br/>DDR5/LPDDR5X]
        MC --> RAM[系统内存]
    end
```

关键特性：
- **计算单元（CU）**：每个 CU 包含 64 个流处理器（SP），Phoenix 系列最高 12 CU = 768 SP
- **Infinity Cache**：核显版也继承了一定容量的 L2/L3 缓存（约 4MB），减少对系统内存的访问
- **Radeon Super Resolution (RSR)**：驱动级别的 FSR 超分技术，优化核显游戏体验
- **AV1 编码**：RDNA 3 核显支持 AV1 硬件编码

| APU 型号 | GPU | CU 数 | 频率 | FP32 TFLOPS | TDP 范围 |
|----------|-----|-------|------|-------------|----------|
| Ryzen 7 7840U | Radeon 780M | 12 | 2.7 GHz | ~8.3 | 15-30W |
| Ryzen 5 7640U | Radeon 760M | 8 | 2.6 GHz | ~5.3 | 15-30W |
| Ryzen 7 7735U | Radeon 680M | 12 | 2.2 GHz | ~6.8 | 15-30W |
| Ryzen 5 6600U | Radeon 660M | 6 | 1.9 GHz | ~2.9 | 15-25W |
| Ryzen 7 5800U | Radeon 8 Graphics | 8 | 2.0 GHz | ~2.0 | 10-25W |

### Apple 统一内存架构

Apple M 系列芯片的 GPU 集成度最高，**CPU 核心、GPU 核心、NPU 和内存控制器全部通过 Apple Fabric 高速互联**：

**M 系列 GPU 关键参数**：

| 芯片 | GPU 核心数 | 内存带宽 | 统一内存容量 | GPU FP32 TFLOPS |
|------|-----------|---------|-------------|----------------|
| M1 | 7-8 | ~68 GB/s | 8-16 GB | ~2.6 |
| M1 Pro | 14-16 | ~200 GB/s | 16-32 GB | ~5.3 |
| M1 Max | 24-32 | ~400 GB/s | 32-64 GB | ~10.4 |
| M2 | 8-10 | ~100 GB/s | 8-24 GB | ~3.6 |
| M2 Pro | 16-19 | ~200 GB/s | 16-32 GB | ~6.8 |
| M2 Max | 30-38 | ~400 GB/s | 32-96 GB | ~13.6 |
| M3 | 8-10 | ~100 GB/s | 8-24 GB | ~4.1 |
| M3 Pro | 14-18 | ~150 GB/s | 18-36 GB | ~7.4 |
| M3 Max | 30-40 | ~300-400 GB/s | 36-128 GB | ~14.2 |

**统一内存架构的优势**：

1. **零拷贝数据传输**：CPU 和 GPU 不需要通过 PCIe 拷贝数据，减少了延迟和功耗
2. **灵活的容量分配**：系统自动决定多少内存分配给 GPU，无需用户或驱动预设
3. **高带宽低延迟**：Apple Fabric 提供了远超传统 DDR 的带宽，M3 Max 达到 400 GB/s
4. **Tile Based Deferred Rendering (TBDR)**：Apple GPU 使用基于 Tile 的延迟渲染架构，大幅减少对外部内存的带宽需求，在相同内存带宽下可实现更高的填充率

## 技术深度：集成显卡的关键优化技术

### SIMD 利用率与 Wavefront

GPU 计算的核心是 SIMD（Single Instruction Multiple Data）。集成显卡在执行图形或计算负载时，需要尽可能保持执行单元忙碌。与独立显卡相比，集成显卡的 EU/CU 数量少得多（12 CU vs 4096 CU），因此**利用率至关重要**。

```mermaid
graph TD
    subgraph "SIMD 执行模型"
        W1[Wavefront A<br/>64 threads] --> SIMD1[SIMD Unit 0]
        W2[Wavefront B<br/>64 threads] --> SIMD2[SIMD Unit 1]
        W3[Wavefront C<br/>64 threads] --> SIMD3[SIMD Unit 2]
        W4[Wavefront D<br/>波型切换] --> SIMD1
    end
    
    W1 -- 内存延迟 --> WAIT[等待内存]
    WAIT --> W4[切换到 Wavefront D]
    
    subgraph "延迟隐藏"
        W1 -- 读取内存 --> STALL[停顿 200 cycles]
        STALL --> M1_1[访问系统 DDR<br/>~50-100ns 延迟]
        W4 -- 计算 --> COMP[执行 ALU 指令]
    end
```

在 Radeon 780M（12 CU）上，每个 CU 可以同时保留 10 个 Wavefront（共 120 个），当当前 Wavefront 等待内存时，硬件自动切换到另一个就绪的 Wavefront，实现**延迟隐藏**。这也是为什么集成显卡对内存延迟异常敏感——内存带宽和延迟直接决定了可用 Wavefront 的切换效率。

### SLC / LLC 命中率优化

集成显卡通常与 CPU 共享最后一级缓存（LLC）。Intel 的 L3 缓存和 AMD 的 Infinity Cache 在核显场景中起到关键的带宽缓冲作用：

```
Intel Meteor Lake (Meteor Lake-P):
┌────────────────────────────────┐
│    CPU P-core × 6 (Redwood)    │
│    CPU E-core × 8 (Crestmont)  │
│    LP E-core × 2 (Crestmont)   │
├────────────────────────────────┤
│    GPU Xe-LPG (8 Xe Core)      │
├────────────────────────────────┤
│   LLC (L3 Cache) 12MB          │
│   ─ 共享于 CPU 和 GPU 之间     │
├────────────────────────────────┤
│   Memory Controller            │
│   LPDDR5X-7467 双通道          │
└────────────────────────────────┘
```

当渲染的 Tile 数据能够命中 LLC 时，GPU 无需访问系统内存。据 Intel 官方数据，合理配置下核显的 LLC 命中率可达 60-80%，等效带宽提升 2-3 倍。

### 动态频率与功耗管理

集成显卡面临严格的功耗约束——在笔记本中，CPU 和 GPU 共享 TDP 预算（如 28W）。**动态分配机制**至关重要：

- **Intel Dynamic Tuning Technology (DTT)**：基于 AI 的功耗预测模型，实时在 CPU 和 GPU 之间分配功率，误差 < 5%
- **AMD SmartShift**：在锐龙 CPU 和 Radeon GPU 之间动态分配 15-45W 的 TDP 预算
- **Apple Performance Controller**：硬件级功耗管理，控制 M 系列芯片上 CPU、GPU、NPU、Media Engine 的即时功耗

以 Ryzen 7 7840U 为例，在 28W TDP 限制下：

| 负载场景 | CPU 功耗 | GPU 功耗 | CPU 频率 | GPU 频率 | 说明 |
|---------|---------|---------|---------|---------|------|
| 轻负载 | 5W | - | 1.5 GHz | 200 MHz | 浏览网页 |
| 视频播放 | 2W | 3W | 1.2 GHz | 600 MHz | 硬件解码生效 |
| 办公多任务 | 15W | - | 3.5 GHz | 300 MHz | 仅 CPU 活跃 |
| 轻度游戏 | 10W | 18W | 2.8 GHz | 2.0 GHz | GPU 优先分配 |
| 重度游戏 | 8W | 20W | 2.4 GHz | 2.2 GHz | GPU 满载 |

### 性能实测数据

| 测试项目 | Radeon 780M<br/>(28W) | Intel Xe-LPG<br/>(28W) | Apple M2 GPU<br/>(15W) | RTX 3050 Laptop<br/>(45W) |
|---------|:-------------------:|:---------------------:|:--------------------:|:------------------------:|
| 3DMark Time Spy | 2,850 | 1,950 | 3,100 | 4,800 |
| 3DMark Fire Strike | 7,200 | 5,400 | 7,800 | 12,000 |
| CS:GO (1080p 高) | 130 fps | 95 fps | - | 180 fps |
| DOTA 2 (1080p 最高) | 85 fps | 65 fps | - | 120 fps |
| 赛博朋克 2077 (1080p 低) | 45 fps | 30 fps | - | 65 fps |
| 古墓丽影暗影 (1080p 低) | 52 fps | 38 fps | - | 80 fps |
| Cinebench R23 GPU | 2,400 | 1,800 | 3,200 | 5,500 |
| Blender (BMW) | 4 min 12s | 5 min 30s | 3 min 00s | 2 min 15s |

> 注：实际表现强烈依赖 TDP 分配策略、内存配置（双通道 vs 单通道）和散热方案。单通道 DDR5 内存下 Radeon 780M 性能下降约 30-40%。

## 集成显卡的应用场景

### 办公与生产力

集成显卡在现代办公场景中已完全胜任：

- **网页浏览、Office 办公、视频会议**：核显的 2D 加速和视频编解码功能远超需求
- **4K 视频播放**：硬解码 HEVC/AV1 常见于 2019 年后的核显，流畅度优于纯 CPU 软解（功耗降低 80%）
- **图片处理（Photoshop/Lightroom）**：轻度编辑流畅，但复杂滤镜和大型照片拼接时可能感受到延迟
- **多显示器支持**：现代核显最多支持 3-4 个 4K 显示器（如 Intel Iris Xe 支持 4×4K@60Hz）

### 轻度游戏

核显在以下游戏场景中表现可用：

| 游戏类型 | 核显表现 | 建议设置 | 代表游戏 |
|---------|---------|---------|---------|
| 竞技类网游 | 流畅 | 1080p 中高画质 | LOL，CS:GO，DOTA 2 |
| 策略类 | 流畅 | 1080p 中画质 | 文明 VI，星际争霸 2 |
| 老 3A 游戏 | 可玩 | 720p/900p 低画质 | GTA V，巫师 3 |
| 新 3A 游戏 | 勉强可玩 | 720p 最低画质+FSR | 赛博朋克 2077 |
| VR 游戏 | 不推荐 | - | VR 独占内容 |

### 内容创作

集成显卡的内容创作能力取决于具体任务：

- **视频剪辑（1080p）**：流畅，利用硬件编解码
- **视频剪辑（4K）**：Apple M 系列和 AMD 700M 系列流畅；Intel 处理复杂时间线可能有卡顿
- **3D 建模（Blender）**：可进行基础建模，但 Cycles 渲染效率低
- **AI/ML 推理**：可通过 OpenCL/Vulkan/DirectML 加速，但性能有限

### AI 场景

随着 NPU（神经网络处理单元）成为新一代处理器的标配，核显在 AI 场景中的角色正在变化：

```mermaid
graph LR
    subgraph "AI 工作负载分配"
        CPU_AI[CPU] -->|序列化任务| T1[Transformer 推理<br/>少量 token]
        GPU_AI[iGPU] -->|并行矩阵计算| T2[图像分类<br/>Stable Diffusion]
        NPU_AI[NPU] -->|低功耗推理| T3[实时语音<br/>背景模糊<br/>Always-on AI]
    end
    
    T1 --> R[输出]
    T2 --> R
    T3 --> R
```

核显可以使用其 SIMD/矩阵计算单元（如 Intel XMX、AMD Matrix Core）加速轻量级 AI 推理，但在大模型场景下受限于显存容量——**只有 Apple M 系列和 Qualcomm X Elite 的统一内存架构能够直接运行更大的模型**（如 7B 参数 LLM）。

## 集成显卡 vs 独立显卡：深度对比

### 性能-功耗-成本三角

| 维度 | 集成显卡（核显） | 入门独显（RTX 3050） | 中端独显（RTX 4060） |
|------|:--------------:|:-----------------:|:-----------------:|
| 典型 TDP | 15-45W（共享 CPU） | 45-75W | 115-150W |
| 3DMark TS GPU 得分 | 1,800-3,000 | 4,800-5,500 | 10,500-12,000 |
| 显存带宽 | 25-120 GB/s（共享 DDR） | 128-256 GB/s | 256-288 GB/s |
| 显存容量 | 动态分配（最多 8 GB） | 4-6 GB | 8-12 GB |
| 光追性能 | 有限 | 基础 | 可用 |
| DLSS/FSR | FSR（驱动级） | DLSS+FSR | DLSS+FSR |
| 成本（OEM 端） | $0（已包含在 CPU 中） | ~$80-120 | ~$200-300 |
| 系统整体功耗 | 35-65W（含 CPU） | 90-130W | 150-200W |

### 带宽换算：为什么集成显卡面临瓶颈

以双通道 DDR5-5600 为例，理论带宽计算：

$$
\text{Bandwidth} = \frac{5600 \times 128}{8} = 89,600 \ \text{MB/s} \approx 89.6 \ \text{GB/s}
$$

其中 128 bit = 2 通道 × 64 bit 每通道。

对比主流独立显卡的显存带宽：

| 显卡 | 显存类型 | 显存带宽 | 带宽倍率（vs DDR5 双通道） |
|------|---------|---------|:-----------------------:|
| iGPU (DDR5-5600 双通道) | 系统 DDR5 | 89.6 GB/s | 1× |
| iGPU (LPDDR5X-7467) | 系统 LPDDR5X | ~120 GB/s | 1.34× |
| RTX 3050 6GB | GDDR6 96-bit | 168 GB/s | 1.88× |
| RTX 4060 | GDDR6 128-bit | 272 GB/s | 3.04× |
| RTX 4070 | GDDR6X 192-bit | 504 GB/s | 5.63× |
| RTX 4090 | GDDR6X 384-bit | 1,008 GB/s | 11.25× |

这就是为什么 RDNA 3 的 780M 在理论 FP32 算力（8.3 TFLOPS）上已经超越 GTX 1650（2.8 TFLOPS）和接近 RTX 3050（6-7 TFLOPS），但在实际游戏中仍落后 20-40%——**带宽限制了算力的有效发挥**。

### 什么时候该选集成显卡？

**选择集成显卡的典型场景**：

1. **轻薄本**：无需随身携带充电器，8-15 小时续航，重量 < 1.5 kg
2. **办公台式机**：成本敏感，不需要游戏功能，小体积
3. **Mac 生态用户**：M 系列的 GPU 性能在同功耗下极具竞争力，且有 macOS 生态优化
4. **HTPC / 家庭媒体中心**：4K 视频播放对核显绰绰有余
5. **服务器/工作站辅助显示**：仅需基础图形输出

**选择独立显卡的典型场景**：

1. **游戏玩家**：尤其是 3A 大作、VR 游戏
2. **专业内容创作者**：3D 渲染、4K/8K 视频剪辑、AI 训练
3. **多显示器高分辨率工作流**：4×4K @ 120Hz 或更高
4. **AI 本地推理**：尤其是大语言模型、图像生成

## 集成显卡选型指南

### Intel 核显选型

| 需求 | 建议的处理器系列 | GPU 型号 | 注意事项 |
|------|---------------|---------|---------|
| 基础办公 | Core i3 (12-14代) / N100 | UHD 730/770 | 双通道内存必需 |
| 轻办公+4K 视频 | Core i5/i7 (12-14代) | Iris Xe 80EUs | U 系列即可 |
| 轻度游戏+创作 | Core Ultra 7 (Meteor Lake) | Arc 8 Xe Cores | LPDDR5X 内存 |
| 极致轻薄 | Core i7-1360P | Iris Xe 96EUs | 关注散热性能 |
| 专业创作（轻度） | Core i9-13900H | Iris Xe 96EUs | 配 DDR5 4800+ |

### AMD APU 选型

| 需求 | 建议的 APU 系列 | GPU 型号 | 注意事项 |
|------|---------------|---------|---------|
| 办公+轻度网游 | Ryzen 5 7640U | Radeon 760M (8 CU) | 性价比最高 |
| 重度网游+轻度 3A | Ryzen 7 7840U | Radeon 780M (12 CU) | 需双通道 LPDDR5X |
| 迷你 HTPC | Ryzen 7 5800H | Vega 8 | 成本低，性能可用 |
| 游戏掌机 | Ryzen Z1 Extreme | Radeon 780M 降频版 | 专为低功耗优化 |
| 视频编辑（轻） | Ryzen 9 7940HS | Radeon 780M (12 CU) | 32 GB 内存起步 |

### 集成显卡使用的最佳实践

```
集成显卡性能最大化 Checklist：
□ 确保使用双通道内存（两根 DIMM/SO-DIMM）
□ 内存频率尽可能高（DDR5-5600+，LPDDR5X-7500+）
□ BIOS 中分配足够显存（建议 2GB+）
□ 确保笔记本散热良好（核显降频阈值较低）
□ 使用最新显卡驱动（Intel/AMD 每月更新）
□ 启用 FSR/RSR 等超分技术
□ 对内存进行超频（AMD APU 尤其敏感）
□ Windows 中设置高性能电源模式
```

## 行业趋势与未来方向

### AI PC 时代的新角色

2024 年是"AI PC"元年，集成显卡的角色正在从"够用的图形解决方案"转变为"AI 加速的基础设施"：

- **Intel**：Meteor Lake 的 VPU 加 Xe-LPG GPU，支持 Windows ML Studio 本地运行 7B 模型
- **AMD**：Ryzen 8040 系列搭配 XDNA NPU 和 RDNA 3 GPU，实现 NPU+iGPU 混合 AI 加速
- **Qualcomm**：Snapdragon X Elite 45 TOPS AI 算力，Adreno GPU 支持 DirectML
- **Apple**：M 系列的 Neural Engine 和 GPU 统一承担 AI 推理，性能在该级别处于领先地位

### Chiplet 化

未来集成显卡将不再与 CPU 共用同一工艺节点和 Die。Intel Meteor Lake 已采用 Chiplet 设计——CPU 使用 Intel 4 工艺，GPU 使用台积电 N5/N6 工艺，各自选择最优制程节点。这为核显带来的好处：

- GPU 可以使用更先进的工艺节点
- 可以根据市场需求灵活调整 GPU Die 规格（Xe Core 数量）
- CPU 和 GPU 可以独立升级迭代

### 带宽突破方向

| 技术 | 预期带宽提升 | 预计时间 | 技术挑战 |
|------|:----------:|---------|---------|
| LPDDR6 | 2-3× vs LPDDR5X | 2026 | 功耗，量产成本 |
| CXL 内存池化 | 1.5-2× | 2025+ | 延迟 |
| 3D 堆叠缓存 | 3-5× per bit | 2025-2027 | 热管理，成本 |
| HBM 集成 | 10× | 2028+ | 封装复杂度，成本 |
| 近存计算 | 5-10× | 2027+ | 架构颠覆 |

### 光线追踪走向普及

核显支持光追从"噱头"变为"基础能力"：

- Intel Xe-LPG 核显已支持光追
- AMD RDNA 3.5（Strix Point）核显增强光追性能
- Apple M3 GPU 硬件级光追首次引入
- 到 2026 年，预计所有出货的 PC 核显都将支持硬件光追

## 常见问题

**Q：买笔记本需要核显还是独显？**
A：如果主要是办公、上网、看视频，核显足够。如果有游戏需求或需要 CUDA 加速，建议配独显。注意：同价格的核显笔记本通常续航更好、更轻薄。

**Q：台式机有必要买带核显的 CPU 吗？**
A：如果不配独显，核显是必需品。如果配了独显，核显可以作为故障诊断时的备选方案，但大部分高功耗 CPU（如 Intel KF 系列）不带核显。建议：配独显的话选无核显版 CPU（便宜 $20-30）。

**Q：如何最大化核显性能？**
A：最重要的是双通道内存。单通道 DDR5 下核显性能下降约 30-40%。其次是内存频率，越快越好。此外保持散热良好、使用新版驱动、开启 FSR 都能有效提升帧率。

**Q：Apple M 系列是核显还是独显？**
A：从技术定义上属于核显——和 CPU 集成在同一芯片上、共享系统内存。但 M3 Max 的 GPU FP32 算力（14 TFLOPS）已超过许多独立显卡（如 RTX 4060 笔记本电脑版约 11 TFLOPS），是核显性能的巅峰。

**Q：核显可以外接显卡吗？**
A：大部分笔记本支持 Thunderbolt/USB4 外接显卡。但外接方案通常有 10-20% 性能损失（PCIe 带宽限制），且需要独立供电的显卡坞，成本不低。

## 延伸阅读

- [GPU 概述](/zh/hardware/gpu/index)
- [GPU 架构原理](/zh/hardware/gpu/architecture) — 深入 GPU 核心架构
- [CUDA 核心与 Tensor 核心](/zh/hardware/gpu/cuda-tensor) — GPU 计算单元详解
- [GPU 显存体系](/zh/hardware/gpu/memory) — 显存技术全景
- [数据中心 GPU](/zh/hardware/gpu/datacenter) — 高性能 GPU 方案
- [内存通道与拓扑](/zh/hardware/memory/channels) — 内存对核显性能的影响
- [CPU 架构](/zh/hardware/cpu/architectures) — 主流 CPU 架构信息

---

*集成显卡已经从"能用"进化到"好用"。对于办公、学习和轻度创作用户，现代核显（Radeon 780M、Apple M 系列）足以满足大多数需求；对于游戏和重度专业工作，独立显卡仍是不可或缺的存在。AI PC 时代的到来，正赋予核显全新的使命——成为端侧 AI 推理的基础计算单元。*

