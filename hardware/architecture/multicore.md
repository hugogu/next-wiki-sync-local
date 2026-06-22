---
title: "多核与多处理器"
path: "hardware/architecture/multicore"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:41.134Z"
---
# 多核与多处理器

**多核（Multi-core）** 是指在单个处理器芯片上集成两个或更多独立计算核心的技术架构，而**多处理器（Multi-processor）** 则指在系统中集成多个独立处理器芯片的系统设计。随着摩尔定律的物理极限逼近，单纯提升单核频率已不可持续（2004年前后遭遇"频率墙"问题），多核架构成为持续提升计算性能的主要路径。

截至2025年，消费级处理器核心数已达24核（Intel Core i9-14900K），服务器处理器达到192核（AmpereOne），而GPU处理器则拥有数以万计的计算单元。本章深入剖析多核处理器的架构原理、通信机制、性能模型和编程范式。

## 从单核到多核的演进

### 历史背景

2004年是处理器史上的分水岭。在此之前，Intel和AMD通过提升时钟频率（从Pentium的60MHz到Pentium 4的3.8GHz）和指令级并行（流水线深度从5级到31级）来提升性能。但这一策略在2004年遭遇瓶颈：

| 挑战 | 具体问题 | 影响 |
|------|---------|------|
| **功耗墙** | 频率每提升1GHz，功耗增加约50W | Pentium 4 Prescott（130W TDP，散热成本激增 |
| **指令级并行瓶颈** | 更深流水线带来分支预测失败惩罚增加 | 31级流水线的NetBurst架构效率下降 |
| **漏电流问题** | 制程微缩至90nm后漏电流指数级增长 | 静态功耗占比从10%升至40%+ |

Intel在2005年发布首款双核处理器Pentium D（本质上是在同一封装中放置两个Prescott核心），同年AMD发布真双核Athlon 64 X2（原生双核设计，核心间通过系统请求接口通信）。从此，行业正式进入多核时代。

### 核心数量增长趋势

| 年份 | 代表处理器 | 核心数 | 制程 | 说明 |
|------|-----------|-------|------|------|
| 2005 | Intel Pentium D / AMD Athlon 64 X2 | 2核 | 90nm | 首个双核时代 |
| 2007 | Intel Core 2 Quad | 4核 | 65nm | 首个原生4核设计 |
| 2010 | AMD Phenom II X6 / Intel Core i7-980X | 6核 | 32nm | 首款6核桌面CPU |
| 2011 | AMD FX-8150 (Bulldozer) | 8核 | 32nm | 首款8核消费级CPU |
| 2017 | AMD Ryzen Threadripper 1950X | 16核 | 14nm | 掀起核心数军备竞赛 |
| 2020 | AMD Ryzen 9 5950X | 16核 | 7nm | 主流桌面进入16核 |
| 2023 | Intel Core i9-14900K | 24核(8P+16E) | Intel 7 | 混合架构 |
| 2024 | AMD Ryzen 9 9950X | 16核 | 4nm | 统一大核设计 |
| 2025 | AmpereOne | 192核 | 5nm | 云原生服务器 |

**关键趋势**：从2005年的2核到2025年的192核，20年间核心数增长了约96倍。然而，单核性能同期仅提升了约10倍——这意味着现代计算性能的提升越来越依赖并行度而非单核速度。

## 多核架构分类

### 对称多处理（SMP）

SMP（Symmetric Multi-Processing）是最经典的多核/多处理器架构。其核心特征是所有处理单元对等，共享统一的内存地址空间，操作系统可以自由地将任务调度到任意核心。

```
┌─────────────────────────────────────────┐
│             SMP 架构                      │
│                                          │
│  Core 0 ←→ Core 1 ←→ Core 2 ←→ Core 3   │
│     ↑         ↑         ↑         ↑      │
│     └─────────┴─────────┴─────────┘      │
│              共享总线                       │
│                   ↓                        │
│              系统内存                       │
│                                          │
│  特点：所有核心对等，统一内存访问延迟        │
│  瓶颈：共享总线可能成为性能瓶颈              │
└──────────────────────────────────────────┘
```

**SMP的关键特性**：
- **统一地址空间**：所有核心看到相同的内存视图
- **缓存一致性**：通过MESI/MOESI协议保证缓存数据同步
- **操作系统调度**：任何核心可以运行任何线程
- **对等访问**：每个核心访问内存的延迟相同

**SMP的局限性**：当核心数增加时，共享总线和缓存一致性协议的开销呈超线性增长。对于超过16核的系统，SMP的扩展性显著降低。

### 非统一内存访问（NUMA）

NUMA（Non-Uniform Memory Access）将系统划分为多个"节点"（Node），每个节点拥有自己的处理器和本地内存。核心访问本地内存速度远快于访问远程内存。NUMA是当前多插槽服务器和高核数系统的标准架构。

```
┌─────────────────┐     ┌─────────────────┐
│   Node 0        │     │   Node 1        │
│  ┌───────────┐  │     │  ┌───────────┐  │
│  │ Core 0-3  │  │     │  │ Core 4-7  │  │
│  │ L3缓存     │  │     │  │ L3缓存     │  │
│  └─────┬─────┘  │     │  └─────┬─────┘  │
│        │        │     │        │        │
│  本地内存 64GB   │     │  本地内存 64GB   │
│  (延迟 ~80ns)   │     │ (延迟 ~80ns)    │
└────────┬────────┘     └────────┬────────┘
         │                      │
         └─────── 互联 ─────────┘
               (延迟 ~140ns)
```

**NUMA架构的关键指标**：

| 指标 | 本地访问 | 远程访问 | 差异倍数 |
|------|---------|---------|---------|
| 延迟 | 70-100 ns | 130-170 ns | 1.5-2.5x |
| 带宽 | 200-500 GB/s | 40-200 GB/s | 2-5x |
| 功耗 | 1x | 1.2-1.5x（跨芯片访问） | - |

**NUMA感知调度**：操作系统需要感知NUMA拓扑，优先将线程调度到与其数据所在内存同节点的核心上。现代Linux内核（5.x+）已默认启用NUMA感知调度，可通过 `numactl` 工具手动控制。

**实际案例：双路Intel Xeon 4th Gen（Sapphire Rapids）**
- 每颗CPU：56核（112线程）
- 每颗CPU本地内存：2TB DDR5
- UPI（Ultra Path Interconnect）带宽：16 GT/s × 4链路
- 跨CPU访问延迟：本地80ns → 远程155ns（约1.9倍）

### 分布式多处理器

分布式多处理器系统（如集群）中，每个节点拥有独立的内存地址空间，节点间通过网络而非总线通信。这种架构扩展性最高，但编程模型最复杂。

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│ Node 0   │     │ Node 1   │     │ Node 2   │
│ CPU+内存  │ ←─→ │ CPU+内存  │ ←─→ │ CPU+内存  │
│ 本地存储  │     │ 本地存储  │     │ 本地存储  │
└─────┬────┘     └─────┬────┘     └─────┬────┘
      │                │                │
      └────────────────┴────────────────┘
              高速互联网络
            （InfiniBand / NVLink）
```

**分布式架构的特性**：
- 每个节点独立运行操作系统实例
- 节点间通过消息传递（MPI）或远程内存访问（RDMA）通信
- 扩展性理论上无上限（Top500超算已超过800万核）
- 编程复杂度高，需显式处理数据分布和通信

**典型系统对比**：

| 特性 | SMP | NUMA | 分布式 |
|------|-----|------|--------|
| 最大核心数 | ~16核 | ~448核（8路） | 800万+核 |
| 内存模型 | 统一 | 统一（非均匀） | 分布式 |
| 通信延迟 | ~10ns | ~150ns | ~1μs |
| 编程复杂度 | 低 | 中 | 高 |
| 典型应用 | 桌面/笔记本 | 服务器/工作站 | HPC/数据中心 |

### 相较于多核的多处理器

在实际系统中，多处理器（Multi-processor）和多核（Multi-core）往往同时存在：

| 维度 | 多处理器（Multi-socket） | 多核（Multi-core） | 众核（Many-core） |
|------|------------------------|-------------------|-------------------|
| 物理芯片数 | 2-8颗 | 1颗 | 1颗 |
| 单芯片核心数 | 8-96核 | 2-24核 | 64-256+核 |
| 共享资源 | 系统内存 | L3缓存、内存控制器 | Mesh网络、HBM |
| 核心间互连 | UPI / Infinity Fabric | Ring / Mesh Bus | 片上网络(NoC) |
| 实例 | 双路Xeon服务器 | Intel Core i7 | NVIDIA GPU (CUDA核心) |

**多插槽与多核的组合示例**：

```
2-Socket × 56-Core 服务器：
├── Socket 0: 56核 (Intel Xeon 8480+)
│   ├── 56个物理核心（共享30MB L3）
│   ├── 本地内存: 2TB DDR5
│   └── 通过UPI连接到Socket 1
├── Socket 1: 56核 (Intel Xeon 8480+)
│   ├── 56个物理核心
│   ├── 本地内存: 2TB DDR5
│   └── 通过UPI连接到Socket 0
└── 总计: 112核 / 224线程 / 4TB内存
```

## 核心间互联架构

随着核心数量增多，核心间的互联方式成为影响整体性能的关键因素。主流互联架构包括：

### 总线互联

**适用场景**：4-8核，共享L3缓存的小型多核设计。

所有核心通过一条共享总线连接到L3缓存和内存控制器。优点是设计简单，缺点是可扩展性差。

```
Core0 ─┐
Core1 ─┤
Core2 ─┤  ← 共享环状总线  → L3缓存 → 内存控制器
Core3 ─┤
Core4 ─┘
```

- 优点：延迟低（~20ns），设计简单
- 缺点：总线带宽成为瓶颈（8核以上效率骤降）
- 典型应用：Intel Core 2 Quad、早期Core i系列

### 环形总线

**适用场景**：8-16核处理器。

各核心、缓存和内存控制器通过环形链路连接。Intel从Nehalem（2008年）到Rocket Lake（2021年）一直使用环形总线。

```
      ┌───────────────────────────┐
      │                           │
  Core0 ── Core1 ── Core2 ── Core3
    │                              │
    │                              │
 L3$0  ── L3$1  ──  Ring Stop  ── IMC
    │                              │
    │                              │
  Core4 ── Core5 ── Core6 ── Core7
      │                           │
      └───────────────────────────┘
```

**环形总线的关键参数**：
- 带宽 = 环数 × 位宽 × 频率
- 延迟 = 跳数（hops）× 每跳延迟

以Intel Core i9-13900K为例：
- 4个独立的环（数据/地址/应答/侦听）
- 每个环的位宽：32字节
- 环频：4.8GHz
- 每环带宽：32B × 4.8GHz ≈ 153.6 GB/s
- 4环总带宽：约614 GB/s

**环形总线的性能特征**：
| 核心数 | 满负载带宽利用率 | 平均延迟 |
|--------|----------------|---------|
| 4 | ~95% | ~15ns |
| 8 | ~85% | ~25ns |
| 16 | ~60% | ~45ns |
| 32 | ~30% | ~90ns |

对于超过16核的设计，环形总线的跳数过多导致延迟和功耗失控，需要切换为Mesh架构。

### Mesh网络

**适用场景**：16核以上的处理器。

核心排列为二维网格，通过路由节点进行跨片通信。AMD从Zen 2（2019年）开始使用Mesh（Infinity Fabric），Intel从Ice Lake（2021年）开始使用Mesh。

```
     ┌───┬───┬───┬───┐
     │ C │ C │ C │ C │
     │ 0 │ 1 │ 2 │ 3 │
     ├───┼───┼───┼───┤
     │ C │ C │ C │ C │
     │ 4 │ 5 │ 6 │ 7 │
     ├───┼───┼───┼───┤ → L3/MC
     │ C │ C │ C │ C │
     │ 8 │ 9 │10 │11 │
     ├───┼───┼───┼───┤
     │ C │ C │ C │ C │
     │12 │13 │14 │15 │
     └───┴───┴───┴───┘

核心C0到C15的通信路径：
C0 → C5（对角线）：C0 → C1 → C5（2跳）
C0 → C15（最远）：C0 → C3 → C7 → C11 → C15（4跳）
```

**Mesh的延迟模型**：
- 平均跳数：$\frac{2}{3}\sqrt{N}$（N为节点数）
- 16核Mesh：平均2.67跳
- 64核Mesh：平均5.33跳

**3D Mesh（用于众核处理器）**：Intel Xeon Phi（Knights Landing）和部分AI加速器使用3D Mesh，通过垂直方向增加带宽并减少水平跳数。

**三种互联架构的对比**：

| 架构 | 带宽扩展性 | 延迟可预测性 | 面积效率 | 功耗效率 | 典型核心范围 |
|------|-----------|-------------|---------|---------|------------|
| 总线 | 差（O(1)） | 高 | 优 | 优 | 2-8核 |
| 环形 | 中（O(√N)） | 中 | 良 | 良 | 4-16核 |
| Mesh | 优（O(√N)） | 低（取决于跳数）| 中 | 中 | 16-256核 |
| 交叉开关 | 优（O(N²)） | 高 | 差 | 差 | 8-32核 |

## 缓存一致性协议

在多核系统中，每个核心拥有私有的L1/L2缓存，同一个数据可能出现在多个核心的缓存中。缓存一致性协议确保所有核心看到一致的数据视图。

### MESI协议

MESI是最基本的缓存一致性协议，定义四种状态：

| 状态 | 全称 | 含义 | 该缓存行是否有效 | 其他核心是否有副本 |
|------|------|------|---------------|-----------------|
| M | Modified | 已修改，与主存不一致 | ✅ | ❌ |
| E | Exclusive | 独占，与主存一致 | ✅ | ❌ |
| S | Shared | 共享，与主存一致 | ✅ | ✅ |
| I | Invalid | 无效，不包含有效数据 | ❌ | - |

**MESI状态转换示例**：

```
核心0写入地址A（MESI状态机）：
1. 核心0的L1缓存中A为Invalid
2. 核心0发出"Read For Invalidation"请求
3. 核心1的L1缓存中A（若存在）被置为Invalid
4. 核心0加载A到缓存 → 状态为Exclusive
5. 核心0修改A → 状态变为Modified
6. 核心1读取A → 核心0侦听到请求 → 写回主存 → 双方状态变为Shared
```

**MESI的性能影响**：
- 核心间数据传输（Cache-to-Cache Transfer）延迟：约40-60ns
- 等同于数百次ALU操作的延迟
- 不当的缓存共享可能造成"缓存抖动"（Cache Thrashing）

### 协议演进

实际工业实现中对MESI进行了各种优化：

| 协议 | 增加的状态 | 改进点 | 采用者 |
|------|-----------|-------|-------|
| MOESI | O（Owned） | 省去Modified→Shared时的写回操作 | AMD Opteron/Zen |
| MESIF | F（Forward） | 指定转发节点，减少广播 | Intel Nehalem/Sandy Bridge |
| MSI | 无O/E | 简化设计，面积效率高 | ARM早期实现 |
| Dragon | 四种以上 | 使用写广播而非写无效 | Intel Xeon Phi |

### 伪共享（False Sharing）

伪共享是多核编程中最隐蔽的性能陷阱之一。当两个核心频繁修改位于同一缓存行（通常64字节）中的不同变量时，缓存一致性协议会错误地使对方缓存行失效，导致大量无效的缓存同步操作。

```c
// ❌ 伪共享陷阱
struct data {
    int counter_a;  // 被核心0频繁修改
    int counter_b;  // 被核心1频繁修改
    // counter_a和counter_b在同一个缓存行（64字节）内
} __attribute__((aligned(64)));

// ✅ 正确做法：缓存行对齐 + 填充
struct data {
    int counter_a;
    char padding[60];  // 填充到64字节
    int counter_b;
    char padding2[60]; // 填充到64字节
} __attribute__((aligned(64)));
```

**伪共享的性能损失**（4核Intel Xeon实测）：

| 场景 | 吞吐量 | 缓存未命中率 | 说明 |
|------|-------|------------|------|
| 无伪共享（对齐） | 100% | <1% | 基准 |
| 有伪共享（不对齐） | 12% | 82% | 性能下降8倍 |
| 有伪共享（8核） | 5% | 93% | 性能下降20倍 |

## 缓存拓扑

现代多核处理器采用多层缓存架构，不同层级在核心间共享的程度不同：

```
                       核心0                   核心1
                  ┌──────────┐          ┌──────────┐
                  │ L1-I 32KB│          │ L1-I 32KB│
                  │ L1-D 48KB│          │ L1-D 48KB│
                  ├──────────┤          ├──────────┤
                  │ L2 2MB   │          │ L2 2MB   │   ← 每核心私有
                  └────┬─────┘          └────┬─────┘
                       │                     │
                       └──────────┬──────────┘
                                  │
                            ┌─────┴─────┐
                            │  L3 36MB   │   ← 所有核心共享
                            └─────┬─────┘
                                  │
                             内存控制器
```

### Intel vs AMD 缓存拓扑

| 架构 | Intel Raptor Lake | AMD Zen 4 (Ryzen 7950X) |
|------|------------------|------------------------|
| L1-I | 32KB/核 (P-Core), 64KB/核 (E-Core) | 32KB/核 |
| L1-D | 48KB/核 (P-Core), 32KB/核 (E-Core) | 32KB/核 |
| L2 | 2MB/核 (P-Core), 4MB/4核 (E-Core) | 1MB/核 |
| L3 | 36MB (共享, 大核的L2+L3加速) | 64MB (每CCD 32MB, 共享) |
| 拓扑 | 环形总线(大核)+Mesh(小核) | 8核CCD内Mesh + IF互联 |

**缓存拓扑对性能的影响**：
- 共享L3：核心间数据共享高效，但会竞争带宽
- 私有L2：减少缓存冲突，但需额外私有区域面积
- AMD Zen的CCD设计：每个CCD（8核+32MB L3）内部延迟低，跨CCD访问延迟高

### 缓存分区技术

现代处理器引入多种机制缓解缓存竞争：

| 技术 | 描述 | 效果 |
|------|------|------|
| CAT（Cache Allocation Technology） | Intel, 将L3划分为独立的区域，分配 | 隔离关键工作负载，降低抖动 |
| MKTME（Multi-Key Total Memory Encryption） | Intel, 多密钥内存加密 | 云环境中租户缓存隔离 |
| QoS Monitoring | Intel RDT, 检测缓存使用和带宽 | 实时应对资源争用 |
| Cache Coloring | OS级技术，物理地址分区 | 可在软件中实现硬缓存分区效果 |

**实际案例**：在双路Xeon服务器上运行数据库和Web服务的混合负载时，使用CAT将L3缓存的70%分配给数据库（延迟敏感），30%分配给Web服务（吞吐量优先），数据库查询延迟降低约40%。

## 性能模型与定律

### Amdahl定律

Amdahl定律是并行计算中最基础的性能模型，由Gene Amdahl在1967年提出。它定义了并行加速的理论上限。

$$
S(N) = \frac{1}{(1 - P) + \frac{P}{N}}
$$

其中：
- $S(N)$：使用N个核心时的加速比
- $P$：可并行部分占总执行时间的比例
- $(1 - P)$：必须串行执行的部分

**具体数值示例**：

| 串行比例 | 2核 | 4核 | 8核 | 16核 | 64核 | 无限核 |
|---------|-----|-----|-----|------|------|-------|
| 50% (P=0.5) | 1.33x | 1.60x | 1.78x | 1.88x | 1.97x | 2.00x |
| 10% (P=0.9) | 1.82x | 3.08x | 4.74x | 6.40x | 9.14x | 10.0x |
| 1% (P=0.99) | 1.98x | 3.88x | 7.48x | 13.9x | 39.2x | 100x |
| 0.1% (P=0.999) | 2.00x | 3.98x | 7.91x | 15.4x | 48.9x | 1000x |

**关键洞察**：
1. **串行部分主导**：即使只有1%的代码必须串行执行，64个核心的加速比也不超过40倍
2. **收益递减**：从8核到16核的提升远小于2核到4核
3. **实践意义**：优化串行瓶颈比增加更多核心更有效

**实际应用案例**：图像处理管线
- 图像解码（串行）：20%时间
- 滤镜处理（可并行）：50%时间
- 输出编码（串行）：30%时间
- P = 0.5，理论最大加速比 = 2.0x
- 实际8核加速比 = 1.78x（受缓存竞争和调度开销影响）
- 将解码串行部分优化为流水线并行后，P提升到0.7，8核加速比达到2.7x

### Gustafson定律

Gustafson定律（1988年）提供了Amdahl定律的补充视角：现实中，问题规模通常随处理器数量增长而非保持不变。

$$
S(N) = N - (N - 1) \times s
$$

其中 $s$ 是串行部分的执行时间（在单处理器上的归一化值）。

**Gustafson vs Amdahl**：

| 对比维度 | Amdahl定律 | Gustafson定律 |
|---------|-----------|-------------|
| 假设 | 固定问题规模 | 问题规模随处理器数量增长 |
| 结论 | 加速比有上限 | 加速比可接近线性 |
| 适用场景 | 强扩展（固定问题） | 弱扩展（可扩展问题） |
| 典型应用 | 实时系统、固定时间预算 | 科学计算、大数据分析 |

### 多核扩展性模型

实际多核系统的扩展性受多种因素限制：

**强扩展效率** $= \frac{S(N)}{N}$，其中 $S(N)$ 为实际加速比。

**影响扩展效率的因素**：

| 因素 | 描述 | 对效率的影响 |
|------|------|------------|
| 通信开销 | 核心间数据同步延迟 | 每增加一核，通信成本呈O(log N)增长 |
| 负载不均衡 | 部分核心空闲等待 | Amdahl串行部分 + 调度偏差 |
| 缓存竞争 | 共享L3和内存带宽争用 | 核心数翻倍，单核可用带宽减半 |
| 同步开销 | 锁、屏障等同步原语 | 争用时延呈超线性增长 |

**实测数据**（基于OpenMP的N-body模拟，Intel Xeon 8480+ 56核）：

| 核心数 | 理论加速（Amdahl 99%并行） | 实际加速 | 效率 |
|-------|--------------------------|---------|------|
| 1 | 1.00x | 1.00x | 100% |
| 4 | 3.88x | 3.70x | 93% |
| 8 | 7.48x | 6.80x | 85% |
| 16 | 13.9x | 11.2x | 70% |
| 32 | 24.2x | 16.0x | 50% |
| 56 | 35.9x | 18.0x | 32% |

## 线程调度与亲和性

### 操作系统调度策略

现代操作系统为多核环境设计了多种线程调度策略：

| 策略 | 描述 | 优点 | 缺点 |
|------|------|------|------|
| **全局共享队列** | 所有就绪线程放入一个全局运行队列，空闲核心从中取走任务 | 负载均衡最好 | 缓存抖动大，核间迁移频繁 |
| **每核心独立队列** | 每个核心维护自己的就绪队列，操作系统周期性负载均衡 | 缓存亲和性好 | 可能出现不均衡 |
| **工作窃取（Work-stealing）** | 空闲核心从其他核心的队列尾部"窃取"任务 | 动态平衡+缓存友好 | 窃取开销约1000-5000周期 |

**Go调度器的实践**：Go语言的GMP（Goroutine-Machine-Processor）模型本质上是工作窃取的变体：
- 每个P（逻辑处理器）维护本地Goroutine队列
- 当P的本地队列为空时，从其他P或全局队列窃取
- 通过系统调用阻塞时，P可以重新绑定到其他M（系统线程）
- 这种设计使Go可以高效运行数百万Goroutine

### CPU亲和性（Affinity）

CPU亲和性控制线程/进程允许运行的核心集合：

```bash
# Linux亲和性控制命令
taskset -c 0-3 ./myapp              # 绑定到核心0-3
taskset -p 0x0F 1234                 # 设置PID 1234的亲和性掩码
numactl --cpunodebind=0 ./myapp      # 绑定到NUMA节点0
numactl --membind=1 ./myapp          # 内存分配限制到节点1
```

**硬亲和性 vs 软亲和性**：

| 特性 | 硬亲和性（Hard Affinity） | 软亲和性（Soft Affinity） |
|------|------------------------|------------------------|
| 定义 | 强制绑定到指定核心 | 优先但不强制 |
| 实现 | cpuset / taskset | 调度器启发式算法 |
| 迁移条件 | 仅手动解除 | 负载均衡时可能迁移 |
| 适用场景 | 延迟敏感（DPDK、金融交易） | 通用计算 |
| 性能收益 | 缓存命中率提升15-30% | 5-10% |

**实际案例：DPDK网络处理**：
- DPDK应用将控制线程绑定到核心0，数据平面线程绑定到核心1-7
- 通过独占核心和轮询模式，数据包处理延迟从内核态10μs降低到用户态1μs以下
- 单核吞吐量从1M pps提升到14.88M pps（线速）

### Linux的CFS与负载均衡

Linux完全公平调度器（CFS，Completely Fair Scheduler）在2.6.23引入，其多核调度策略：

**负载均衡时机**：
1. **tick触发**（每次时钟中断，通常1ms）
2. **线程唤醒**（新线程/等待结束的线程选择核心）
3. **空闲核心出现**
4. **新任务创建**

**负载均衡算法**：
```
每个runqueue维护加权负载值（load = nice值 × 调度周期）
每200ms执行负载均衡检查：
  1. 计算所有核心的负载标准差
  2. 如果标准差 > 阈值（~25%），触发任务迁移
  3. 迁移优先选择"被唤醒"状态的任务（减少缓存损失）
```

**CFS在NUMA上的扩展**：
- Linux 3.8+引入NUMA感知调度
- Linux 5.0+引入"NUMA balancing"（自动页面迁移）
- 自动检测跨节点访问模式，按需迁移内存页
- 通常将跨NUMA访问延迟降低30-50%

## 并行编程模型

### 多线程共享内存

**OpenMP**是最常用的共享内存并行编程接口：

```c
// OpenMP示例：数值积分 π
#include <omp.h>
#include <stdio.h>

double compute_pi(long long n) {
    double sum = 0.0;
    double h = 1.0 / n;
    
    #pragma omp parallel for reduction(+:sum)
    for (long long i = 0; i < n; i++) {
        double x = (i + 0.5) * h;
        sum += 4.0 / (1.0 + x * x);
    }
    
    return h * sum;
}

int main() {
    double pi = compute_pi(1000000000LL);
    printf("π = %.15f\n", pi);  // 输出: π = 3.141592653589793
    return 0;
}
```

**Intel TBB（Threading Building Blocks）** 提供更高层次的并行抽象：

```cpp
// TBB示例：并行累加
#include <tbb/parallel_reduce.h>
#include <tbb/blocked_range.h>

double compute_pi_tbb(long long n) {
    double h = 1.0 / n;
    return tbb::parallel_reduce(
        tbb::blocked_range<long long>(0, n), 0.0,
        [&](const tbb::blocked_range<long long>& r, double sum) {
            for (long long i = r.begin(); i < r.end(); i++) {
                double x = (i + 0.5) * h;
                sum += 4.0 / (1.0 + x * x);
            }
            return sum;
        },
        [](double a, double b) { return a + b; }
    ) * h;
}
```

### 消息传递（MPI）

MPI（Message Passing Interface）是分布式内存系统的标准编程模型，广泛应用于HPC/超算领域。

```c
// MPI示例：分布式π计算
#include <mpi.h>

double local_pi(int rank, int size, long long n_local) {
    double h = 1.0 / (n_local * size);
    double sum = 0.0;
    long long offset = rank * n_local;
    
    for (long long i = 0; i < n_local; i++) {
        double x = (offset + i + 0.5) * h;
        sum += 4.0 / (1.0 + x * x);
    }
    return sum * h;
}

int main(int argc, char** argv) {
    MPI_Init(&argc, &argv);
    
    int rank, size;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    
    long long n_local = 250000000LL;  // 总计算量: 20亿次迭代
    double local = local_pi(rank, size, n_local);
    double global = 0.0;
    
    MPI_Reduce(&local, &global, 1, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);
    
    if (rank == 0) printf("π ≈ %.15f\n", global);
    MPI_Finalize();
    return 0;
}
```

**MPI常见通信模式性能**（InfiniBand HDR100，100Gb/s）：

| 操作 | 延迟（微秒） | 带宽 |
|------|------------|------|
| 点到点（小消息 4B） | ~1.2 μs | - |
| 点到点（大消息 1MB） | ~8 μs | ~11.6 GB/s |
| AllReduce（16节点） | ~50 μs | - |
| Barrier（16节点） | ~2 μs | - |
| Broadcast（16节点 1MB） | ~15 μs | ~10 GB/s |

### 数据并行模型

**CUDA** 是NVIDIA GPU的并行编程模型：

```cuda
// CUDA示例：向量加法
__global__ void vec_add(float* a, float* b, float* c, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        c[idx] = a[idx] + b[idx];
    }
}

int main() {
    int n = 1000000;
    float *d_a, *d_b, *d_c;
    
    cudaMalloc(&d_a, n * sizeof(float));
    cudaMalloc(&d_b, n * sizeof(float));
    cudaMalloc(&d_c, n * sizeof(float));
    
    // 每个block 256线程，共约3907个blocks
    vec_add<<<(n + 255) / 256, 256>>>(d_a, d_b, d_c, n);
    
    cudaDeviceSynchronize();
    return 0;
}
```

**三种编程模型对比**：

| 模型 | 内存模型 | 同步方式 | 数据分布 | 核心抽象 | 适用规模 |
|------|---------|---------|---------|---------|---------|
| OpenMP | 共享内存 | 隐式（barrier） | 自动 | 并行循环 | 1-56核 |
| MPI | 分布式内存 | 显式（send/recv） | 手动 | 消息传递 | 32-800万核 |
| CUDA/SIMT | 共享+本地 | 隐式（warp级别） | 自动 | 内核函数 | 千-万级线程 |
| 任务并行(TBB) | 共享内存 | 隐式（任务依赖） | 自动 | 任务图 | 1-256核 |

## 同步原语与性能

### 常见同步原语

| 原语 | 描述 | 开销（空载） | 争用时开销 |
|------|------|------------|-----------|
| Spinlock | 忙等待，不睡眠 | ~10 cycles | 取决于等待时间 |
| Mutex | 睡眠等待，内核调用了 | ~50 cycles | ~5000 cycles（上下文切换） |
| RWLock | 读共享，写独占 | ~20 cycles | 写优先时可能饥饿 |
| Barrier | 所有线程到达后才继续 | ~30 cycles | ~1000 cycles（全局同步） |
| Atomic CAS | Compare-and-Swap无锁 | ~5 cycles | ~100 cycles（缓存未命中） |

### 锁竞争与扩展性

**锁竞争对扩展性的影响**（假设10%的代码需要访问一个全局锁）：

```python
# 理论模型
受锁保护的代码比例 = 10%
每个临界区的执行时间 = 1μs
争用时等效串行时间 ≈ 临界区时间 × 核心数
加速比公式 = 1 / (0.9 + 0.1 × N)  
# 注意：这里的0.1 × N是争用导致的串行化开销的简化模型
```

| 核心数 | 理想加速（无锁） | 有全局锁加速 | 效率损失 |
|-------|---------------|------------|---------|
| 1 | 1.0x | 1.0x | 0% |
| 4 | 4.0x | 2.5x | 37.5% |
| 8 | 8.0x | 3.3x | 58.8% |
| 16 | 16.0x | 4.0x | 75.0% |
| 32 | 32.0x | 4.4x | 86.3% |

**实际案例：MySQL的全局锁争用**：
- MySQL 5.6：btr0cur.c中的全局锁导致64核服务器实际吞吐量仅相当于8核水平
- 优化方向：分段锁（sharding）、读写分离、无锁数据结构

### 无锁编程

无锁（Lock-free）编程通过原子操作避免锁争用：

```c
// 无锁栈（Treiber Stack）
struct node {
    void* data;
    struct node* next;
};

struct node* head = NULL;

void push(void* data) {
    struct node* n = malloc(sizeof(struct node));
    n->data = data;
    do {
        n->next = head;
    } while (!__sync_bool_compare_and_swap(&head, n->next, n));
}

void* pop() {
    struct node* n;
    do {
        n = head;
        if (n == NULL) return NULL;
    } while (!__sync_bool_compare_and_swap(&head, n, n->next));
    void* data = n->data;
    free(n);
    return data;
}
```

**ABA问题及其解决**：

ABA问题：线程A读取head → 指向节点N。线程A被调度走，线程B删除了N和N之后的所有节点，线程C重新分配了N（相同地址但内容不同）。线程A恢复，CAS判断head仍是N，但实际上N已经不同。

```c
// 使用带标签的指针（Tagged Pointer）解决ABA问题
struct tagged_ptr {
    uintptr_t ptr : 48;  // 实际地址
    uintptr_t tag : 16;  // 标签，每次CAS时递增
};  // 共64位

// 这样即使ptr相同，tag不同也会拒绝CAS
```

**无锁 vs 有锁性能对比**（Benchmark数据，8核Xeon）：

| 操作 | 有锁Mutex | 无锁CAS | 加速比 |
|------|----------|---------|-------|
| 栈Push (单线程) | 48 ns | 32 ns | 1.5x |
| 栈Push (8线程) | 420 ns | 85 ns | 4.9x |
| 队列Enqueue (8线程) | 560 ns | 120 ns | 4.7x |
| 哈希表Insert (8线程) | 1200 ns | 350 ns | 3.4x |

## 实际应用：顶级处理器的多核设计

### Apple M3 Ultra（2023）

- **核心配置**：24核（16性能核+8能效核）
- **统一内存**：192GB，800GB/s带宽
- **架构**：Apple Interconnect将2颗M3 Max拼接
- **特点**：统一内存架构消除了CPU-GPU间的数据复制开销

**Apple多核架构的创新**：
1. **性能/能效异构**：大核（高频4.05GHz）+ 小核（低频2.8GHz，功耗1/3）
2. **任务调度**：操作系统将前台/交互式任务分配到大核，后台任务分配到小核
3. **动态切换**：亚毫秒级在核间迁移
4. **实际效果**：在8个性能核全开时，总功耗仅约65W，同性能x86需要约150W

### AMD Ryzen 9 9950X（2024）

- **核心配置**：16核 / 32线程，统一大核设计
- **CPU芯片**：2个CCD（Core Complex Die），每个CCD包含8核
- **L3缓存**：64MB（每CCD 32MB共享）
- **互联**：Infinity Fabric，CCD间带宽：36GB/s
- **特点**：统一架构，无大小核，调度复杂度低

### Intel Core i9-14900K（2023）

- **核心配置**：24核（8 P-Core + 16 E-Core），32线程
- **P-Core**：Raptor Cove架构，最高6.0GHz
- **E-Core**：Gracemont架构，最高4.3GHz
- **调度**：Intel Thread Director + Windows 11/ Linux 6.0+

### NVIDIA Grace Hopper（2024）

- **CPU**：72核ARM Neoverse V2（Grace）
- **GPU**：H100 GPU（Hopper），80GB HBM3
- **互联**：NVLink-C2C，900GB/s带宽
- **特点**：CPU-GPU一致性内存模型，消除数据复制

**四种设计哲学对比**：

| 处理器 | 核心哲学 | 灵活性 | 能效 | 编程复杂度 |
|--------|---------|-------|------|-----------|
| Apple M3 Ultra | 统一内存，性能/能效异构 | 高 | 杰出 | 中 |
| AMD Ryzen 9950X | 统一大核，多CCD | 高 | 优秀 | 低 |
| Intel i9-14900K | 异构混合（P+E核） | 高 | 良好 | 高（需调度器支持）|
| Grace Hopper | CPU+GPU统一 | 中（GPU聚焦CUDA） | 优秀 | 中 |

## 挑战与未来方向

### 当前面临的主要挑战

| 挑战 | 描述 | 影响 | 应对策略 |
|------|------|------|---------|
| **暗硅（Dark Silicon）** | 制程微缩后无法同时开启所有核心（功耗限制） | 核心利用率从100%降至50% | 专用加速器、电压频率调节 |
| **存储墙** | 内存带宽增长远慢于计算能力 | 每flop的数据可用带宽下降约30%/代 | HBM、CXL、近存计算 |
| **调度复杂性** | 非对称核心、NUMA多层次缓存 | 性能一致性差 | 硬件辅助调度（Thread Director）|
| **软件生态** | 并行编程仍然困难 | 大量串行代码无法充分利用多核 | 自动并行化、领域特定语言 |

### 未来方向

1. **Chiplet架构**：将大型单芯片拆分为多个小芯片通过先进封装互联，提升良率并降低成本。AMD (Zen 2/3/4)、Intel (Meteor Lake) 均采用此路线
2. **3D堆叠**：将计算、缓存、内存垂直堆叠，如AMD 3D V-Cache (额外64MB SRAM堆叠在CCD上)
3. **异构集成**：CPU + GPU + NPU（神经网络处理器）+ DSP在同一封装中
4. **近存计算（Processing-in-Memory）**：Samsung HBM-PIM、UPMEM等将计算逻辑集成到内存芯片中，消除数据搬运瓶颈
5. **光互联**：用光子器件代替电信号传输，有望将核心间带宽提升10-100倍

## 延伸阅读

- [计算机体系结构概述](/zh/hardware/architecture/index)
- [CPU微架构](/zh/hardware/architecture/microarchitecture)
- [存储层次结构](/zh/hardware/architecture/memory-hierarchy)
- [总线与互联](/zh/hardware/architecture/bus-interconnect)
- [GPU架构原理](/zh/hardware/gpu/architecture)
- [CUDA核心与Tensor核心](/zh/hardware/gpu/cuda-tensor)
- [Chiplet与先进封装](/zh/hardware/emerging/chiplet)
- [近存计算与存算一体](/zh/hardware/emerging/processing-in-memory)

## 参考资料

1. Hennessy, J.L. & Patterson, D.A. "Computer Architecture: A Quantitative Approach" (6th Edition), Morgan Kaufmann, 2018.
2. Amdahl, G.M. "Validity of the Single Processor Approach to Achieving Large-Scale Computing Capabilities." AFIPS, 1967.
3. Gustafson, J.L. "Reevaluating Amdahl's Law." Communications of the ACM, 1988.
4. Intel Corporation. "Intel 64 and IA-32 Architectures Optimization Reference Manual." 2023.
5. AMD Corporation. "AMD Zen 4 Core Architecture." Hot Chips 34, 2022.
6. Lozi, J.P. et al. "The Linux Scheduler: A Decade of Wasted Cores." EuroSys, 2016.
7. McKenney, P.E. "Is Parallel Programming Hard, And, If So, What Can You Do About It?" 2021.
8. NVIDIA Corporation. "NVIDIA Grace Hopper Superchip Architecture." 2023.

