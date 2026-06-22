---
title: "网络接口"
path: "hardware/io/network"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:49.350Z"
---
# 网络接口

网络接口是计算机系统与外部网络通信的硬件通道，涵盖从物理层传输介质到协议栈底层的完整链路。有线网络接口（以太网）从最初的 10 Mbps 发展到现今的 800 GbE，采用 PAM-4 信号编码和相干光通信等尖端技术；无线网络接口（Wi-Fi）从 802.11b 的 11 Mbps 演进到 Wi-Fi 7 的 46 Gbps，融合了 OFDMA、MU-MIMO 和 320 MHz 超宽信道。在网络架构向 800G 和 AI 数据中心演进的过程中，网络接口的性能和智能程度正在被重新定义。

## 有线网络接口

### 以太网技术演进

以太网（Ethernet）自 1973 年由 Robert Metcalfe 在 Xerox PARC 发明以来，经历了近 50 年的持续演进。其核心思想——带冲突检测的载波监听多路访问——已从最初的共享总线拓扑演变为今天的全双工交换网络。

```mermaid
timeline
    title 以太网速度演进
    1980 : 10BASE5 (10 Mbps) : 粗同轴电缆
    1995 : 快速以太网 (100 Mbps) : Cat5 双绞线
    1998 : 千兆以太网 (1 Gbps) : Cat5e / 光纤
    2003 : 10GbE (10 Gbps) : Cat6a / 光纤
    2010 : 40/100GbE : 多模光纤
    2016 : 25/50/200GbE : 单通道 25G
    2020 : 400GbE : 8x50G PAM-4
    2024 : 800GbE : 8x112G PAM-4
```

#### 以太网速度演进详解

| 标准 | 速度 | 编码方式 | 物理介质 | 最大距离 | 典型应用 |
|------|------|---------|---------|---------|---------|
| 10BASE-T | 10 Mbps | Manchester | Cat3 UTP | 100 m | 早期局域网 |
| 100BASE-TX | 100 Mbps | 4B/5B + MLT-3 | Cat5 UTP | 100 m | 办公室网络 |
| 1000BASE-T | 1 Gbps | PAM-5 4D | Cat5e UTP | 100 m | 家庭/企业桌面 |
| 10GBASE-T | 10 Gbps | PAM-16 + LDPC | Cat6a UTP | 100 m | 服务器连接 |
| 10GBASE-SR | 10 Gbps | 64B/66B | 多模光纤 (OM3) | 300 m | 数据中心 |
| 25GBASE-SR | 25 Gbps | NRZ | 多模光纤 (OM4) | 100 m | ToR 交换机 |
| 40GBASE-SR4 | 40 Gbps | NRZ 4通道 | 多模光纤 (OM3) | 150 m | 汇聚层 |
| 100GBASE-LR4 | 100 Gbps | PAM-4 4通道 CWDM | 单模光纤 (OS2) | 10 km | 城域网 |
| 400GBASE-DR4 | 400 Gbps | PAM-4 4通道 | 单模光纤 (OS2) | 500 m | 数据中心 |
| 800GBASE-DR8 | 800 Gbps | PAM-4 8通道 | 单模光纤 (OS2) | 500 m | AI/ML 集群 |

#### 信号编码与物理层技术

**NRZ vs PAM-4：**

数据速率与波特率的关系：

```
$Baud = BitRate / log_2(M)$
```

其中 $M$ 为信号电平数。

对于 100 GbE：

| 编码方式 | 电平数 $M$ | 通道数 | 基线符号率 |
|----------|-----------|--------|-----------|
| NRZ (PAM-2) | 2 | 4 | 25 GBaud |
| PAM-4 | 4 | 2 | 26.5625 GBaud |

**PAM-4 编码详解：** PAM-4 使用 4 个电压电平（00、01、10、11）在单个符号周期内传输 2 bit。相比 NRZ 的 2 电平（0、1），PAM-4 在相同波特率下带宽翻倍，但代价是信噪比损失约 9.5 dB，因为眼图垂直开度仅为 NRZ 的 1/3。

实际编码效率示例——400GBASE-DR4 使用 4 对光纤（8 根），每对采用 53.125 GBaud PAM-4，单纤速率 106.25 Gbps（53.125 × 2），4 纤合计：

```
$Total\;Rate = 4 \times 53.125 \times 2 = 425\;Gbps$
```

去除 RS-FEC 开销后净荷为 400 Gbps。

#### 各类双绞线规格

| 类别 | 最高频率 | 最大速度（100m） | 带宽支持 | 典型用途 |
|------|---------|----------------|---------|---------|
| Cat5 | 100 MHz | 100 Mbps | 快速以太网 | 已淘汰 |
| Cat5e | 100 MHz | 1 Gbps | 千兆以太网 | 家庭使用 |
| Cat6 | 250 MHz | 5 Gbps（55m）/1 Gbps（100m） | 5GBASE-T | 企业桌面 |
| Cat6a | 500 MHz | 10 Gbps | 10GBASE-T | 数据中心 |
| Cat7 | 600 MHz | 10 Gbps | 10GBASE-T（S/FTP屏蔽） | 音视频（不普及） |
| Cat8 | 2000 MHz | 25-40 Gbps（30m） | 25GBASE-T/40GBASE-T | 数据中心短距 |

### 光纤接口类型

| 接口类型 | 芯数 | 光纤模式 | 最大速率 | 连接方式 |
|---------|------|---------|---------|---------|
| LC | 单/双 | 单模/多模 | 400 Gbps+（双纤） | 插拔式 |
| MPO/MTP | 12/24 | 多模 | 400 Gbps（并口） | 多光纤插拔 |
| SC | 单 | 单模 | 100 Gbps | 推拉式 |
| CS | 双 | 单模 | 800 Gbps（紧凑型） | 双 LC 替代 |

**光模块可插拔标准演进：**

| 标准 | 宽度 | 最大速率 | 功耗限制 | 端口密度（1U） |
|------|------|---------|---------|--------------|
| SFP+ | 8.5 mm | 16 Gbps | <1.5 W | 48 |
| SFP28 | 8.5 mm | 25 Gbps | <2.5 W | 48 |
| QSFP+ | 18.35 mm | 40 Gbps | <3.5 W | 36 |
| QSFP28 | 18.35 mm | 100 Gbps | <5 W | 36 |
| QSFP56-DD | 18.35 mm | 200 Gbps | <8 W | 36 |
| QSFP-DD | 18.35 mm | 400 Gbps | <12 W | 36 |
| OSFP | 22.6 mm | 800 Gbps | <25 W | 32 |
| QSFP-DD800 | 18.35 mm | 800 Gbps | <14 W | 36 |

## 无线网络接口

### Wi-Fi 代际对比

```mermaid
timeline
    title Wi-Fi 标准演进（1999-2024）
    1999 : 802.11b (Wi-Fi 1) : 11 Mbps / 2.4 GHz
    2009 : 802.11n (Wi-Fi 4) : 600 Mbps / MIMO 引入
    2013 : 802.11ac Wave 1 (Wi-Fi 5) : 1.3 Gbps / 5 GHz
    2019 : 802.11ax (Wi-Fi 6) : 9.6 Gbps / OFDMA
    2021 : 802.11ax 6GHz (Wi-Fi 6E) : 新增6 GHz频段
    2024 : 802.11be (Wi-Fi 7) : 46 Gbps / 320 MHz / 4096-QAM
```

#### 完整技术参数对比

| 代际 | 协议 | 发布 | 频段 | 最大空间流 | 最大带宽 | 信道宽度 | 调制方式 |
|------|------|------|------|-----------|---------|---------|---------|
| Wi-Fi 1 | 802.11b | 1999 | 2.4 GHz | 1 | 11 Mbps | 22 MHz | DSSS (DBPSK/DQPSK) |
| Wi-Fi 2 | 802.11a | 1999 | 5 GHz | 1 | 54 Mbps | 20 MHz | OFDM (64-QAM) |
| Wi-Fi 3 | 802.11g | 2003 | 2.4 GHz | 1 | 54 Mbps | 20 MHz | OFDM |
| Wi-Fi 4 | 802.11n | 2009 | 2.4/5 GHz | 4 | 600 Mbps | 20/40 MHz | OFDM (64-QAM) |
| Wi-Fi 5 | 802.11ac | 2013 | 5 GHz | 8 | 3.5 Gbps | 20/40/80/160 MHz | OFDM (256-QAM) |
| Wi-Fi 6 | 802.11ax | 2019 | 2.4/5 GHz | 8 | 9.6 Gbps | 20/40/80/160 MHz | OFDMA (1024-QAM) |
| Wi-Fi 6E | 802.11ax 6GHz | 2021 | 6 GHz | 8 | 9.6 Gbps | 同上+6G | OFDMA (1024-QAM) |
| Wi-Fi 7 | 802.11be | 2024 | 2.4/5/6 GHz | 16 | 46 Gbps | 20-320 MHz | OFDMA (4096-QAM + MRU) |

### Wi-Fi 核心技术详解

#### OFDMA（正交频分多址）

Wi-Fi 6 最重要的物理层改进是将信道划分为更小的资源单元（Resource Unit, RU），允许多个用户在同一个传输时机内并行传输。

**OFDMA vs OFDM 对比：**

| 特性 | OFDM (Wi-Fi 5) | OFDMA (Wi-Fi 6/7) |
|------|---------------|-------------------|
| 子载波分配 | 整个信道分配给一个用户 | 信道分割为 RU，多用户共享 |
| 最小分配单位 | 整个信道（20 MHz） | 26 子载波 RU (~2 MHz) |
| MU 效率 | 低（需时分） | 高（同时传输） |
| 小包场景 | 严重浪费 | 高效利用 |
| 下行 MU | 可选的 MU-MIMO | 标准 OFDMA + MU-MIMO |
| 上行 MU | 不支持 | OFDMA + MU-MIMO |

**OFDMA 实际效果算例：** 假设 20 MHz 信道有 100 个 IoT 传感器各需发送 100 字节数据：

- **OFDM (Wi-Fi 5)：** 每次只服务 1 个传感器，发送 100 个一次。总时间约 100 × (DIFS + backoff + 数据) ≈ 20-30 ms
- **OFDMA (Wi-Fi 6)：** 将 20 MHz 分割为 37 个 26-tone RU，每轮服务 37 个传感器，仅需 3 轮即可完成，总时间约 3-5 ms，效率提升 5-10 倍

#### MU-MIMO

```mermaid
graph TD
    AP[Wi-Fi 6 AP<br>4天线]
    STA1[客户端 1<br>2天线]
    STA2[客户端 2<br>2天线]
    STA3[客户端 3<br>2天线]
    
    AP -->|波束1| STA1
    AP -->|波束2| STA2
    AP -->|波束3| STA3
    
    subgraph 空间复用
        direction LR
        s1[流1] --> STA1
        s2[流2] --> STA2
        s3[流3] --> STA3
    end

    style AP fill:#4a90d9,color:#fff
    style STA1 fill:#e67e22,color:#fff
    style STA2 fill:#2ecc71,color:#fff
    style STA3 fill:#e74c3c,color:#fff
```

**关键参数：**

| 特性 | Wi-Fi 5 (802.11ac) | Wi-Fi 6 (802.11ax) | Wi-Fi 7 (802.11be) |
|------|-------------------|-------------------|-------------------|
| 最大空间流 | 8 | 8 | 16 |
| 下行 MU-MIMO | 支持（需显式波束成形） | 支持 | 支持（增强） |
| 上行 MU-MIMO | 不支持 | 支持 | 支持 |
| OFDMA 并行 | 不支持 | 支持（双 OFDMA/MU-MIMO） | 支持 |
| MU-MIMO + OFDMA | 不兼容 | 兼容 | 完全集成 |

#### 4096-QAM 与 Wi-Fi 7

Wi-Fi 7 引入 4096-QAM 调制，每个符号携带 12 bit（相比 Wi-Fi 6 的 1024-QAM 的 10 bit 提升 20%）：

```
理论速率增益 = 12 / 10 = 1.2 （即 +20%）
```

配合 320 MHz 超宽信道（在 6 GHz 频段使用），单流速率计算：

```
$DataRate_{single} = (Symbols/s) \times (Bits/Symbol) \times (CodingRate) \times (SpatialStreams)$

单流符号率：约 48828 符号/秒 × 12 bit × 5/6 编码率 ≈ 488 Mbps

16 流合计：488 × 16 ≈ 7.8 Gbps（实际协议开销后约 46 Gbps）
```

### 蓝牙技术

蓝牙（Bluetooth）作为短距无线通信的主力技术，与 Wi-Fi 互补共存。

| 版本 | 发布 | 速率 | 关键技术 | 典型应用 |
|------|------|------|---------|---------|
| 蓝牙 2.1 + EDR | 2007 | 2.1 Mbps | 增强数据率、安全简单配对 | 耳机 |
| 蓝牙 4.0 (BLE) | 2010 | 1 Mbps | 低功耗蓝牙（BLE） | IoT 传感器 |
| 蓝牙 4.2 | 2014 | 1 Mbps | LE 数据包扩展、隐私增强 | 信标 |
| 蓝牙 5.0 | 2016 | 2 Mbps (LE) | 4x 距离、2x 速度、8x 广播 | 定位 |
| 蓝牙 5.2 | 2020 | 2 Mbps (LE) | LE Audio、LC3 编码 | 音频新标准 |
| 蓝牙 5.3 | 2021 | 2 Mbps (LE) | 低延迟增强、信道分类 | 游戏外设 |
| 蓝牙 5.4 | 2023 | 2 Mbps (LE) | 周期性广播、响应协议 | 电子货架标签 |

## 网络接口卡（NIC）

### NIC 架构与工作原理

```mermaid
graph LR
    subgraph 网络接口卡
        MAC[MAC 控制器]
        PHY[PHY 物理层]
        DMA[DMA 引擎]
        FIFO[数据缓冲]
        PCIe[PCIe 接口]
    end
    subgraph 系统
        CPU[CPU]
        MEM[系统内存]
        DRV[网卡驱动]
    end

    PHY <-->|串行数据| RJ45[Rj45 / SFP]
    PHY <--> MAC
    MAC <--> FIFO
    FIFO <--> DMA
    DMA <--> PCIe
    PCIe <-->|DMA 传输| MEM
    CPU <--> MEM
    CPU <--> DRV
    DRV -.->|控制| MAC

    style NIC fill:#e8e8e8,stroke:#666
    style SYSTEM fill:#d4e8f7,stroke:#2980b9
```

### NIC 类型对比

| 类型 | 接口 | 典型速率 | CPU 卸载 | 延迟 | 价格范围 | 适用场景 |
|------|------|---------|---------|------|---------|---------|
| 集成网卡 | LOM（主板） | 1-10 GbE | 低 | 5-10 µs | ~$0（含在主板上） | 桌面、通用服务器 |
| 标准 PCIe NIC | PCIe Gen3/4 x4-x16 | 10-100 GbE | 中（TSO/GRO/LRO） | 3-8 µs | $50-$2000 | 企业服务器 |
| 智能 NIC | PCIe Gen4/5 | 25-200 GbE | 高（OVS/隧道卸载） | 2-5 µs | $500-$5000 | 虚拟化/云 |
| DPU | PCIe Gen5 | 100-400 GbE | 极高（全可编程） | <2 µs | $2000-$15000 | 数据中心/AI |
| SmartSwitch NIC | 内嵌 | 25-200 GbE | 中高（可编程 Pipeline） | 1-3 µs | $1000-$8000 | 存算分离 |

### 网卡卸载技术（Offload）

现代网卡通过硬件卸载大幅降低 CPU 负担，PPS（每秒包数）性能对比：

| 卸载特性 | 无卸载 | 硬件卸载 | 提升倍数 |
|---------|-------|---------|---------|
| TSO（TCP 分段卸载） | 2 MPPS @ 10 GbE | 14.88 MPPS | ~7x |
| LRO（大包接收合并） | 与 TSO 类似 | 与 TCP-HW 结合 | ~5x |
| RSS（接收端缩放） | 单核处理 | 多核分担 | N 核 ×N |
| VXLAN 卸载 | ~6 MPPS | ~30 MPPS | ~5x |
| OVS 流表硬件 | ~800 Kpps | ~50 Mpps | ~60x |

### DPU（数据处理单元）

DPU 是网络接口卡的最新演进方向，集成了网络、存储和安全三个维度的可编程加速。

```mermaid
graph TB
    DPU[DPU 架构]
    DPU --> NIC[高速网络接口<br>100-400 GbE]
    DPU --> ACCEL[硬件加速引擎<br>加密/压缩/正则]
    DPU --> ARM[ARM 处理器<br>Control Plane]
    DPU --> PCIE[PCIe Root Complex<br>Host / NVMe 直连]
    
    ACCEL --> CRYPTO[Crypto/IPSEC]
    ACCEL --> COMPRESS[压缩/解压缩]
    ACCEL --> REGEX[正则匹配 DPI]
    
    NIC --> ETH[以太网端口]
    NIC --> VF[SR-IOV VF]
    NIC --> REP[REST API/管理]
    
    ARM --> SWITCH[OVS 流表]
    ARM --> STORAGE[NVMe-oF 目标]
    ARM --> SEC[防火墙/IDS]

    style DPU fill:#2c3e50,color:#fff
    style NIC fill:#27ae60,color:#fff
    style ACCEL fill:#2980b9,color:#fff
    style ARM fill:#8e44ad,color:#fff
    style PCIE fill:#e67e22,color:#fff
```

**NIC 卸载性能算例：** 在 25 GbE 链路上传输 64 字节小包，无卸载时 PPS 计算：

```
25 Gbps ÷ (64 × 8 + 20 × 8) 字节/包 ≈ 37 MPPS
```

其中 20 字节为帧间隙（IFG = 96 bits ÷ 8 = 12 bytes）+ 前导码（8 bytes）= 20 bytes。

若 CPU 单核仅能处理 2 MPPS，需要约 19 个核专用于网络 I/O。卸载到 NIC 后，CPU 开销降至约 5%，只需 1 核处理控制面和异常。

### 虚拟化网络接口

| 技术 | 类型 | 性能 | 特点 |
|------|------|------|------|
| e1000 (QEMU) | 软件模拟 | <1 Gbps | 通用兼容，性能差 |
| virtio-net | 半虚拟化 | ~10 Gbps | KVM 默认标准 |
| SR-IOV VF | 硬件直通 | 线速 | 需硬件支持 |
| vDPA | 虚拟 DPU | 线速 + virtio 兼容 | 融合 SR-IOV 和 virtio |
| AF_XDP | 内核旁路 | 20+ MPPS | XDP 程序直接访问 NIC |

## 网络接口性能指标体系

### 核心指标

| 指标 | 定义 | 单位 | 典型范围 |
|------|------|------|---------|
| 带宽（Bandwidth） | 理论最大数据传输速率 | Gbps | 1-800 Gbps |
| 吞吐量（Throughput） | 实际有效数据传输速率 | Gbps | 带宽的 70-95% |
| PPS（Packets Per Second） | 每秒处理包数 | 百万包/秒 | 1-100 MPPS |
| 延迟（Latency） | 包从 NIC 到应用的处理时间 | µs | <1-100 µs |
| 抖动（Jitter） | 延迟的方差 | µs | 越小越好 |
| 丢包率（Packet Loss） | 丢失包的比例 | ppm 或 % | 0-0.1% |

### 延迟分解

**实际延迟算例：** 10 GbE 网络，数据从 NIC 到用户态应用：

| 延迟阶段 | RTT (µs) | 说明 |
|---------|---------|------|
| 物理层传播 | 0.005 | 光纤 1 km 约 5 ns |
| MAC + PHY 处理 | 0.1-0.5 | 帧校验、编码解码 |
| DMA 传输 | 0.3-0.8 | PCIe Gen3 x8 |
| 内核协议栈 | 5-15 | 软中断、sk_buff 分配 |
| 上下文切换 | 3-10 | 中断 → 内核 → 用户态 |
| 应用处理 | 0.5-5 | 由应用复杂度决定 |
| **标准路径合计** | **10-30** | 标准 Linux 网络栈 |
| DPDK 旁路路径 | **1-3** | 绕过内核 + 轮询模式 |

### TCP/IP 协议栈加速

| 技术 | 原理 | 延迟 | PPS | CPU 开销 | 兼容性 |
|------|------|------|-----|---------|--------|
| 标准内核栈 | 内核软中断 + NAPI | 20-40 µs | 2-5 MPPS | 高 | 100% |
| SO_BUSY_POLL | 忙等减少中断 | 10-20 µs | 3-8 MPPS | 中高 | 标准 socket |
| XDP (eXpress Data Path) | BPF 旁路内核 | 2-5 µs | 10-30 MPPS | 低 | 需驱动支持 |
| DPDK | 用户态轮询 PMD | <1-3 µs | 30-80 MPPS | 极低 | 应用需改造 |
| RDMA (InfiniBand/RoCE) | 内核旁路 + 零拷贝 | <1 µs | 50+ MPPS | 几乎为零 | 特殊 NIC 和软件栈 |

## 网络布线架构

### 数据中心网络拓扑

```mermaid
graph TB
    SPINE1[Spine 交换机]
    SPINE2[Spine 交换机]
    LEAF1[Leaf 交换机]
    LEAF2[Leaf 交换机]
    LEAF3[Leaf 交换机]
    SERVER1[服务器]
    SERVER2[服务器]
    SERVER3[服务器]
    SERVER4[服务器]
    
    SPINE1 --- LEAF1
    SPINE1 --- LEAF2
    SPINE1 --- LEAF3
    SPINE2 --- LEAF1
    SPINE2 --- LEAF2
    SPINE2 --- LEAF3
    
    LEAF1 --- SERVER1
    LEAF1 --- SERVER2
    LEAF2 --- SERVER3
    LEAF2 --- SERVER4
    
    subgraph Spine Layer
        SPINE1
        SPINE2
    end
    subgraph Leaf Layer
        LEAF1
        LEAF2
        LEAF3
    end
    subgraph Server Layer
        SERVER1
        SERVER2
        SERVER3
        SERVER4
    end

    style SPINE1 fill:#e74c3c,color:#fff
    style SPINE2 fill:#e74c3c,color:#fff
    style LEAF1 fill:#3498db,color:#fff
    style LEAF2 fill:#3498db,color:#fff
    style LEAF3 fill:#3498db,color:#fff
```

### 布线类型对比

| 类型 | 介质 | 最大速率 | 最大距离 | 典型功耗/端口 | 成本 |
|------|------|---------|---------|-------------|------|
| 直连铜缆（DAC） | 无源铜线 | 100 Gbps | 3-7 m | 0.1 W | 最低 |
| 有源铜缆（ACC） | 有源铜线 | 400 Gbps | 5-7 m | 1-3 W | 低 |
| 有源光缆（AOC） | 多模光纤 | 800 Gbps | 50-100 m | 2-5 W | 中 |
| 可插拔光模块（SR） | 多模光纤 | 400 Gbps | 100 m | 4-8 W | 中高 |
| 可插拔光模块（LR） | 单模光纤 | 400 Gbps | 10 km | 5-12 W | 高 |
| 相干光模块（ZR） | 单模光纤 | 400 Gbps | 120 km | 15-25 W | 极高 |

## 网络接口发展趋势

### 800 GbE 与前向纠错（FEC）

400 GbE 及以上速率必须依赖 FEC 维持链路可靠性。FEC 用概率换现实——引入少量开销换取大幅降低的误码率：

**FEC 增益对比：**

| FEC 类型 | 开销 | 纠错能力 | 编码增益（dB） | 标准 |
|---------|------|---------|-------------|------|
| RS-FEC (528,514) | 2.7% | 单符号纠错 | ~6 dB | 25/100 GbE |
| RS-FEC (544,514) | 5.8% | 15 符号纠错 | ~8 dB | 400 GbE |
| OFEC | 6.25% | 协同编码 | ~9 dB | 800 GbE |

**误码率改善算例：**

假设原始信道的 BER 为 $10^{-5}$（未经 FEC），使用 RS-FEC (544,514) 后可校正至：

```
$BER_{after} \approx 10^{-12}\;to\;10^{-15}$
```

即每传输 $10^{15}$ 位仅错 1 位，相当于在 400 Gbps 满负载下约 40 分钟出现一次不可恢复错误。

### Co-Packaged Optics (CPO)

传统可插拔光模块在 800 G 以上面临功耗和密度的双重瓶颈。CPO 将光学引擎和交换芯片封装在同一基板上，通过硅光技术缩短电信号路径。

| 方面 | 传统可插拔 | CPO |
|------|-----------|-----|
| 信号连接长度 | 100-300 mm（PCB 走线） | 5-15 mm（片上波导） |
| 串口功耗 | 15-25 W/module | 5-10 W |
| 端口密度（1 RU） | 32 x 800 GbE | 64 x 800 GbE+ |
| 信号完整性 | 需重定时器 | 无 PCB 损耗 |
| 维护 | 现场可替换 | 需整体更换 |
| 标准化进度 | 成熟 | OIF CPO 标准推进中 |

### AI 数据中心网络

AI 训练网络对网络接口有特殊要求——大规模并行训练（数据并行、模型并行、流水线并行）产生大量集合通信流量。

**AI 网络典型流量特征：**

| 特性 | 传统数据中心 | AI 数据中心 |
|------|------------|------------|
| 流量模式 | 南北向为主 | 东西向 > 90%（AllReduce） |
| 包大小 | 混合（64-1500 B） | 大包为主（4 KB+） |
| 延迟要求 | 1-100 ms | <10 µs（同步屏障） |
| 流量突发性 | 一般 | 极高（AllReduce 同步） |
| 丢包容忍度 | 中 | 零容忍（单一丢包导致训练失败） |

**NVIDIA InfiniBand 与 RoCE 对比：**

| 特性 | InfiniBand NDR400 | RoCE v2 (400 GbE) |
|------|------------------|-------------------|
| 原始带宽 | 400 Gbps | 400 Gbps |
| 有效带宽（AllReduce） | >95% | 85-90% |
| 往返延迟 | <0.7 µs | <1.5 µs |
| 拥塞控制 | 硬件 BECN | DCQCN / RTTCC |
| 丢包恢复 | Go-Back-N + 硬件 | 超时重传 |
| 适配器价格 | ~$5000 | ~$1500 |
| 交换机价格 | ~$30000/端口 | ~$5000/端口 |
| 市场份额（AI） | ~60% | ~30% |

## 网络接口选型指南

### 场景化推荐

| 使用场景 | 推荐速率 | 接口类型 | NIC 类型 | 预算参考 |
|---------|---------|---------|---------|---------|
| 家庭宽带 | 1-2.5 GbE | RJ45 | 集成网卡 | 免费（主板集成） |
| 家庭 NAS | 2.5-10 GbE | RJ45/SFP+ | 标准 PCIe NIC | $50-$200 |
| SMB 服务器 | 10-25 GbE | SFP+/SFP28 | 标准 NIC | $100-$500 |
| 企业数据中心 | 25-100 GbE | SFP28/QSFP28 | 智能 NIC | $300-$2000 |
| 云虚拟化 | 25-100 GbE | QSFP/QSFP-DD | SmartNIC/DPU | $500-$3000 |
| AI 训练集群 | 400-800 GbE | OSFP/QSFP-DD800 | ConnectX-8/BlueField-4 | $3000+ |
| 高性能计算 | NDR 400 | InfiniBand | HCA | $5000+ |

### 购买检查清单

- 确认 PCIe 通道数满足带宽需求（400 GbE 需要 PCIe 5.0 x16）
- 确认端口类型与交换机匹配（DAC/AOC/光模块）
- 确认操作系统驱动支持（Linux / Windows / ESXi）
- 确认电缆长度不超过限制（DAC 最长 7 m，AOC 最长 100 m）
- 确认散热方向与机箱风道匹配
- 确认 FEC 设置一致（端到端要求相同 FEC 模式）
- 确认功耗不超过 PCIe 槽位的供电限制（通常 75 W）

## 常见问题与故障排查

### 诊断命令

```bash
# 查看网络接口信息
ip link show
ethtool eth0

# 检查协商速度和双工模式
ethtool eth0 | grep -E "Speed|Duplex|Link detected"

# 查看统计计数器
ethtool -S eth0 | grep -E "error|crc|drop|fifo"

# 检查 PCIe 完整性
lspci -s 02:00.0 -vvv | grep -E "LinkSta|LnkCap|Speed|Width"

# 检测丢包
ip -s link show eth0
netstat -s | grep -E "segments retransmited|packet receive errors"

# 检查中断均衡
cat /proc/interrupts | grep eth0
```

### 常见问题对照

| 症状 | 可能原因 | 解决方向 |
|------|---------|---------|
| 协商到 1 Gbps（期望 10 Gbps） | 线缆质量不达标或被误判 | 换 Cat6a+ 线缆或强制协商 |
| 大量 CRC 错误 | 信号完整性差、电缆过长 | 更换线缆、缩短距离或降速 |
| FIFO 溢出 | 驱动缓冲区不足 | 调大 `rx_ring` 参数 |
| RSS 分布不均 | 哈希算法不匹配 | 检查 indirection table |
| 核占用 100% (ksoftirqd) | LRO/GRO 未开启 | ethtool -K eth0 gro on |
| 双向速率不对等 | 半双工误协商 | 强制全双工 |
| TCP 重传 > 0.1% | 交换机缓冲区不足 | 开启 PFC 或调整缓冲区 |
| DPDK 丢包 | mbuf 池不足 | 增大 mempool |

## 延伸阅读

- [I/O系统概述](/zh/hardware/io/index)
- [PCIe总线](/zh/hardware/io/pcie)
- [以太网标准](https://ieee802.org/3/)
- [Wi-Fi Alliance 标准页面](https://www.wi-fi.org/)
- [NVIDIA Networking 文档](https://docs.nvidia.com/networking/)
- [Linux 网络栈指南](https://docs.kernel.org/networking/)

