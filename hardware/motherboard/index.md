---
title: "主板概述"
path: "hardware/motherboard/index"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:47.702Z"
---
# 主板概述

## 什么是主板

主板（Motherboard，又称 Mainboard、系统板）是计算机中最核心的印刷电路板（PCB），它提供了物理结构来容纳和连接中央处理器（CPU）、内存、存储设备、扩展卡以及各种外设接口。作为计算机的"骨架"和"神经系统"，主板不仅完成了所有硬件组件之间的电气连接，还通过芯片组（Chipset）协调数据传输、电源分配和资源管理。

![主板全景解剖图——各核心组件布局与接口标注](../../assets/7653b7c4-5f2e-4441-9758-c58e503806d1.jpg)

*上图展示了一块标准 ATX 主板上各组件的典型布局：CPU 插槽位于中部偏上，其右侧和上方为 DIMM 内存插槽，左侧为 I/O 背板接口，下方为 PCH 芯片组和 PCIe 扩展插槽区域*

如果把计算机比作一座城市，CPU 是"大脑"（市长办公室），内存是"工作台"（办公桌），存储是"仓库"（档案室），那么主板就是整座城市的"道路网络"和"市政设施"——它决定了各个组件之间能有多快的通信速度、能接入多少个设备、以及系统的稳定性和扩展能力。

主板的性能和质量直接影响整个系统的稳定性、性能和升级潜力。一块设计不当的主板可能导致 CPU 降频运行、内存无法达到标称频率、甚至因供电不足引发系统崩溃。

### 主板的定位与分类

根据应用场景，主板可以分为以下几个大类：

| 分类 | 目标用户 | 核心特征 | 典型示例 |
|------|---------|---------|---------|
| 消费级台式主板 | 普通消费者/游戏玩家 | DIMM插槽2-4个、PCIe x16 1-3个、中端供电 | ASUS ROG STRIX、MSI MAG |
| 工作站主板 | 专业创作者/科学家 | 多CPU支持、ECC内存、PCIe多路扩展 | ASUS Pro WS、Supermicro X13 |
| 服务器主板 | 数据中心/企业 | 多路CPU、大容量内存槽、远程管理 | Intel M50FCP、Supermicro H13 |
| 工业主板 | 嵌入式/工业控制 | 宽温设计、长供货周期、特殊外形 | Advantech AIMB、研华系列 |
| 迷你主板 | HTPC/家用小主机 | 小尺寸、低功耗、I/O精简 | ASRock DeskMini、Intel NUC |

---

## 主板核心组件

一块典型主板上包含几十个电子组件和接口。理解这些组件的布局和功能是选择和使用主板的基础。

```mermaid
graph TD
    subgraph ATX主板全景
        direction TB
        CPU_S[CPU插槽] --> RAM[内存插槽×4]
        CPU_S <--> CHIP[芯片组/PCH]
        CHIP --> PCIE[PCIe插槽]
        CHIP --> SATA[SATA接口]
        CHIP --> USB[USB接口]
        CHIP --> AUDIO[音频编解码]
        CHIP --> LAN[有线网卡]
        CHIP --> M2[M.2插槽]
        PWR[24pin主供电] --> VRM[VRM供电模组]
        VRM --> CPU_S
        CPU_PWR[8pin CPU供电] --> CPU_S
        IO[I/O背板] --> USB
        IO --> LAN
        IO --> AUDIO
        IO --> DISPLAY[显示接口]
    end
```

### CPU 插槽

CPU 插槽是主板上最关键的机械接口，决定了支持的 CPU 型号和代际。不同品牌（Intel 和 AMD）使用完全不同的插槽设计，同一品牌不同代际之间通常也不兼容。

**主流 CPU 插槽对比（截至2025年）**：

| 制造商 | 插槽名称 | 引脚数 | 支持的 CPU 代际 | 首发年份 |
|--------|---------|--------|----------------|---------|
| Intel | LGA 1700 | 1700 | 12/13/14代 Core | 2021 |
| Intel | LGA 1851 | 1851 | Arrow Lake（15代 Ultra） | 2024 |
| Intel | LGA 4677 | 4677 | Xeon W-2400/3400 | 2023 |
| AMD | AM5 | 1718 | Ryzen 7000/8000/9000 系列 | 2022 |
| AMD | sTR5 | 6096 | Threadripper 7000/8000 | 2023 |
| AMD | SP5 | 6096 | EPYC 9004/9005 系列 | 2022 |

- **LGA（Land Grid Array）**：Intel 目前采用的方案，引脚在插槽上，CPU 底部为触点。优点是引脚不易弯曲，但插槽本身损坏后需要更换整个主板。
- **PGA（Pin Grid Array）**：早期 AMD 使用的方案（如 AM4），引脚在 CPU 底部。优点是在插槽损坏时只需换 CPU，但引脚容易弯折。
- **LGA 的变体**：AMD 的 AM5 也采用了 LGA 设计，与 Intel 不同之处在于针脚布局和信号定义完全不同。

### 内存插槽

内存插槽（DIMM，Dual Inline Memory Module 插槽）用于安装内存条。现代主板通常提供 2-4 个 DIMM 插槽。

**内存插槽类型与安装规则**：

```mermaid
graph LR
    subgraph 双通道安装示例
        A[插槽A1<br/>Bank 0] --> CPU[CPU内存控制器]
        B[插槽A2<br/>Bank 1] --> CPU
        C[插槽B1<br/>Bank 0] --> CPU
        D[插槽B2<br/>Bank 1] --> CPU
    end

    style A fill:#4a90d9,color:#fff
    style C fill:#4a90d9,color:#fff
    style B fill:#d9d9d9,color:#333
    style D fill:#d9d9d9,color:#333
```

- **双通道（Dual Channel）**：当两根内存插入对应颜色的插槽（通常为 A2 和 B2）时，CPU 可以同时访问两根内存，实现内存带宽翻倍
- **内存插满 vs 空槽**：4 插槽主板上插满 4 根内存时，由于信号反射增加，可能需要在 BIOS 中降低频率
- **DIMM 类型**：DDR4 使用 288 针 DIMM，DDR5 也使用 288 针但防呆缺口位置不同，两者互不兼容

### 芯片组

芯片组（Chipset）是主板上的核心控制芯片，负责管理 I/O 设备之间的数据通信。关于芯片组的详细内容，请参见 [芯片组](/zh/hardware/motherboard/chipset)。

### PCIe 扩展插槽

PCI Express（PCIe）插槽是连接显卡、NVMe SSD、网卡等高速设备的通道。关于 PCIe 总线的详细介绍，请参见 [PCIe 总线](/zh/hardware/io/pcie)。

### M.2 插槽

M.2 是一种紧凑型扩展接口，主要用于固态硬盘（SSD）和无线网卡。M.2 插槽位于主板上，通常提供 1-4 个。

**M.2 标准与兼容性**：

| 键位 | 缺口位置 | 支持协议 | 理论带宽 | 典型用途 |
|------|---------|---------|---------|---------|
| M Key | 右侧缺口 | PCIe 3.0/4.0/5.0 x4 | 最高 16 GT/s ×4 | NVMe SSD |
| B Key | 左侧缺口 | SATA 6Gb/s 或 PCIe x2 | 最高 8 GT/s ×2 | SATA SSD/WiFi卡 |
| B+M Key | 两侧缺口 | SATA 或 PCIe | 取决于主板设计 | 兼容性 SSD |
| E Key | 窄口（尾部） | USB/PCIe x1 | 最高 16 GT/s | WiFi/蓝牙模块 |

一个常见的性能误区：虽然 M.2 插槽物理形状相同，但不同主板上的 M.2 插槽可能连接不同的芯片——有的直连 CPU（延迟最低、带宽最高），有的通过 PCH 连接（会有额外的延迟，尤其在 PCIe 通道资源争用时）。高端主板通常会标注哪个 M.2 插槽是"直连 CPU"的（如"CPU M.2"或"PCIe 5.0 M.2_1"）。

### 供电系统（VRM）

电压调节模块（VRM，Voltage Regulator Module）是将电源输入的 12V 电压转换为 CPU、内存、芯片组等组件所需低电压的核心电路。VRM 的质量直接决定了 CPU 能否在高负载下稳定运行。

![主板VRM供电模组特写——CPU插槽周围的MOSFET、电感与固态电容](../../assets/6bc8cc8b-8620-42ca-add2-692eea7bed37.jpg)

*上图展示了高端主板上围绕 CPU 插槽的 VRM 供电组件：密集排列的 DrMOS 与电感构成多相供电，配合大容量固态电容提供稳定的电压输出。通常 CPU 插槽左侧和上方的 VRM 为 CPU 核心供电，右侧的为 VCCIO/VCCSA 供电*

**VRM 的完整工作流程**：

```mermaid
graph LR
    PSU[ATX电源<br/>12V输出] --> PWM[PWM控制器<br/>产生PWM信号]
    PWM --> PHASE1[供电相1<br/>High-side MOSFET]
    PWM --> PHASE2[供电相2<br/>High-side MOSFET]
    PWM --> PHASEn[供电相n<br/>High-side MOSFET]
    PHASE1 --> PHASE1_L[Low-side MOSFET] --> CHOKE1[电感] --> CAP[输出电容] --> CPU_V[CPU核心电压<br/>0.6-1.5V]
    PHASE2 --> PHASE2_L --> CHOKE2 --> CAP
    PHASEn --> PHASEn_L --> CHOKEn --> CAP
    CPU_V -.-> FB[反馈] -.-> PWM
```

**VRM 关键指标**：

- **供电相数**：6相（入门）、8-12相（主流）、16-20相（高端）。更多相数意味着更平滑的电压输出和更低的单相发热
- **DrMOS**：将 High-side MOSFET、Low-side MOSFET、驱动器集成在同一封装中，效率更高、体积更小、发热更低。用于中高端主板
- **输出电容**：固态电容（105°C 寿命 2,000-10,000 小时）优于传统电解电容。高端主板使用日系（NCC、Nichicon）或台系（TEAPO）固态电容
- **PWM 控制器**：核心控制芯片，需能提供足够的 PWM 信号通道。冗余通道用于倍相（Doubler）或 DrMOS 设计

一个实际的计算例子：一颗英特尔 Core i9-14900K 在满载时可达 253W 功耗。如果主板采用 16 相 VRM（每相约 15W 负载能力），还需要考虑约 30% 的降额以应对散热和寿命，实际可用容量为 16 × 15 × 0.7 = 168W，对于 253W 的 CPU 来说就捉襟见肘了。这也是为什么高端主板采用 20 相 VRM 来应对旗舰 CPU 的极端功耗需求。

### I/O 背板

I/O 背板（I/O Shield / Rear I/O）位于主板的后方，提供了连接到机箱外部的各种接口。标准 ATX 主板的 I/O 区域通常包含：

- **USB 接口**：2-10个 USB-A，0-2个 USB-C（USB 2.0 黑色、USB 3.2 Gen1 蓝色、USB 3.2 Gen2 红色、USB4 或 Thunderbolt 通常为 Type-C）
- **网络接口**：1-2 个 RJ45 以太网口（1G/2.5G/5G/10G），部分型号内置 WiFi 天线底座
- **显示接口**：HDMI、DisplayPort、部分老型号有 DVI/VGA（使用核显时必须连接对应接口）
- **音频接口**：3-6 个 3.5mm 音频插孔（Line In/Line Out/Mic/环绕声道）、S/PDIF 光纤输出
- **其他**：Clear CMOS 按钮、BIOS Flashback 按钮、天线连接器（WiFi 版本）

---

## 主板芯片组架构演进

芯片组（Chipset）架构经历了从"南北桥"到"单芯片"的重大变革，深刻影响了主板的布局、性能和可扩展性。

### 传统南北桥架构

在 Intel Core 2 和 AMD K10 时代之前，主板芯片组分成了两个独立的芯片：北桥（Northbridge）和南桥（Southbridge）。

```mermaid
graph TB
    CPU[CPU] <--> NB[北桥<br/>Northbridge]
    NB <--> RAM[内存]
    NB <--> PCIE[x16显卡]
    NB <--> SB[南桥<br/>Southbridge]
    SB <--> SATA[SATA存储]
    SB <--> USB[USB设备]
    SB <--> PCI[PCI插槽]
    SB <--> AUDIO[音频]
    SB <--> LAN[网卡]
    SB <--> BIOS[BIOS ROM]
```

**北桥（Northbridge）**负责高速通信：
- CPU ↔ 内存（内存控制器）
- CPU ↔ 显卡（PCIe/AGP 控制器）

**南桥（Southbridge）**负责低速 I/O：
- SATA/IDE 存储接口
- USB 控制器
- PCI 总线
- 音频编解码器
- Super I/O（PS/2、串口、并口、LPC）

南北桥通过 DMI（Direct Media Interface）或 HT（HyperTransport）总线连接。北桥的负载非常高，因此通常配备单独的散热片甚至主动风扇。

### 现代集成架构

随着制造工艺的进步，CPU 制造商开始将传统北桥的功能集成到 CPU 内部，使芯片组简化为单一芯片。

**Intel 平台现代架构**：

```mermaid
graph TB
    CPU[CPU<br/>集成内存控制器<br/>集成PCIe控制器] <--> RAM[内存DDR4/DDR5]
    CPU <--> PCIE_x16[PCIe 5.0<br/>直连显卡/SSD]
    CPU <--> DMI[DMI 4.0 x8<br/>≈32 GB/s]
    DMI <--> PCH[PCH<br/>平台控制器中枢]
    PCH <--> SATA[SATA 6Gb/s]
    PCH <--> USB[USB 3.2/2.0]
    PCH <--> M2[PCIe M.2<br/>通过PCH通道]
    PCH <--> LAN[2.5G网卡]
    PCH <--> AUDIO[音频]
```

**AMD 平台现代架构**：

```mermaid
graph TB
    CPU[AMD CPU<br/>集成内存控制器<br/>集成PCIe 5.0] <--> RAM[内存DDR5]
    CPU <--> PCIE_x16[PCIe 5.0 x16<br/>显卡+SSD]
    CPU <--> M2_CPU[M.2直连<br/>PCIe 5.0 x4]
    CPU <--> PCIE_GPU[PCIe 5.0 x4<br/>连接芯片组]
    PCIE_GPU <--> CHIPSET[Promontory 21<br/>芯片组]
    CHIPSET <--> SATA[SATA 6Gb/s]
    CHIPSET <--> USB[USB 3.2/4]
    CHIPSET <--> M2_PCH[M.2/PCH通道]
    CHIPSET <--> LAN[2.5G网卡]
```

**现代 PCH/芯片组的核心变化**：

| 特性 | 传统南北桥 | 现代 PCH |
|------|-----------|---------|
| 芯片数量 | 2 个（北桥+南桥） | 1 个（PCH 或芯片组） |
| 内存控制器 | 北桥中 | CPU 内部集成 |
| 显卡接口 | 北桥控制 AGP/PCIe | CPU 直连 PCIe |
| CPU-芯片组连接 | DMI 2.0（~4 GB/s） | DMI 4.0 x8（~32 GB/s） |
| 互连带宽增长 | 每代提升约 50% | 每代提升约 100% |
| 功耗 | 北桥 15-25W + 南桥 3-5W | 单芯片 5-8W |

### 芯片组代际对比（以 Intel 为例）

| 芯片组 | 发布年份 | CPU 插槽 | DMI 版本 | PCIe 通道数 | USB 3.2 Gen2 | SATA 端口 | WiFi 集成 |
|--------|---------|---------|---------|------------|-------------|----------|----------|
| Z690 | 2021 | LGA 1700 | DMI 4.0 x8 | 28（PCIe 4.0） | 10 | 8 | CNVi 集成 |
| Z790 | 2022 | LGA 1700 | DMI 4.0 x8 | 28（PCIe 4.0） | 10（更多 Gen2x2） | 8 | CNVi 集成 |
| Z890 | 2024 | LGA 1851 | DMI 4.0 x8 | 24（PCIe 4.0/5.0） | 10（Thunderbolt 4） | 8 | Wi-Fi 7 原生 |
| X299 | 2017 | LGA 2066 | DMI 3.0 x4 | 24（PCIe 3.0） | 6 | 8 | 外挂芯片 |
| W790 | 2023 | LGA 4677 | DMI 4.0 x8 | 36（PCIe 5.0） | 10 | 8 | 可选 |

---

## 主板规格（Form Factors）

主板的物理尺寸直接决定了它能装入什么样的机箱、提供多少扩展插槽以及供电设计的强弱。

### 主流规格尺寸对比

![ATX、Micro-ATX、Mini-ITX主板尺寸对比示意图](../../assets/9dc52cad-a8d3-41cc-8118-fd9144ca3e55.jpg)

*上图直观展示三种主流主板规格的尺寸差异：ATX（最大，标准全长）、Micro-ATX（缩短但保持宽度）、Mini-ITX（最小，正方形）。图片来自实体板卡并排对比拍摄*

```mermaid
graph TB
    subgraph 尺寸对比
        EATX[E-ATX<br/>305×330mm] --> ATX[ATX<br/>305×244mm]
        ATX --> MATX[Micro-ATX<br/>244×244mm]
        MATX --> MITX[Mini-ITX<br/>170×170mm]
        MITX --> NITX[Nano-ITX<br/>120×120mm]
    end
    
    subgraph 扩展能力
        EATX_E["PCIe: 7-8槽<br/>内存: 8槽<br/>M.2: 4-5"]
        ATX_E["PCIe: 6-7槽<br/>内存: 4槽<br/>M.2: 3-4"]
        MATX_E["PCIe: 3-4槽<br/>内存: 2-4槽<br/>M.2: 2-3"]
        MITX_E["PCIe: 1槽<br/>内存: 2槽<br/>M.2: 1-2"]
        NITX_E["PCIe: 0槽<br/>内存: 2槽<br/>M.2: 0-1"]
    end
```

**各规格的用途与限制**：

| 规格 | 典型用户 | 优势 | 限制 |
|------|---------|------|------|
| **E-ATX** | 工作站/HEDT | 极致扩展性、多路显卡、大内存 | 需要超大机箱、贵 |
| **ATX** | 游戏/高端台式 | 扩展性好、兼容性最广 | 机箱较大、不适合 HTPC |
| **Micro-ATX** | 主流家用/办公 | 价格实惠、扩展性够用 | PCIe 插槽有限 |
| **Mini-ITX** | HTPC/小钢炮 | 极致紧凑、可装小机箱 | 单 PCIe 槽、散热受限 |
| **Nano-ITX** | 嵌入式/工控 | 超小尺寸、低功耗 | 几乎无扩展、性能有限 |

### 规格选择决策

**选择 ATX 的情况**：
- 需要多块显卡（SLI/CrossFire，虽有淘汰趋势但 AI 推理仍需要多 GPU）
- 需要多张 PCIe 扩展卡（采集卡、万兆网卡、RAID 卡）
- 重度超频用户需要顶级 VRM 散热
- 安装大量 3.5 英寸硬盘

**选择 Micro-ATX 的情况**：
- 单显卡游戏主机
- 中端家用/办公电脑
- 对机箱尺寸有一定要求
- 不需要超过 3 个 PCIe 插槽

**选择 Mini-ITX 的情况**：
- 追求最小机身尺寸
- 桌面空间有限
- 便携（如 LAN Party、出差用游戏机）
- 轻度游戏或 HTPC 使用

---

## 主板选择指南

选择合适的板需要综合考虑 CPU 兼容性、扩展需求、供电能力和预算。

### 选择决策流程

```mermaid
graph TD
    START[开始] --> CPU{选择CPU品牌}
    CPU -->|Intel| SOCKET_I{确定插槽}
    CPU -->|AMD| SOCKET_A{确定插槽}
    SOCKET_I -->|LGA 1700| CHIP_I[选择Z790/B760/H610]
    SOCKET_I -->|LGA 1851| CHIP_I2[选择Z890/B860]
    SOCKET_A -->|AM5| CHIP_A[选择X870/B850/B650]
    CHIP_I --> FORM{选择尺寸}
    CHIP_I2 --> FORM
    CHIP_A --> FORM
    FORM -->|ATX| VRM_I{需要多块显卡/高性能?}
    FORM -->|MATX| VRM_M{供电VRM够用?}
    FORM -->|ITX| VRM_S{散热空间能压住CPU?}
    VRM_I -->|是| EATX_ATX[选高端ATX/E-ATX<br/>16+相VRM]
    VRM_I -->|否| VRM_ATX[选主流ATX<br/>10-14相VRM]
    VRM_M -->|是| MATX_G[选中端MATX<br/>8-12相VRM]
    VRM_M -->|否| FORM_UP[升级到ATX]
    VRM_S -->|是| ITX_G[选ITX<br/>注意散热限高]
    VRM_S -->|否| FORM_UP_2[考虑MATX小机箱]
```

### 关键决策因素对比

| 考虑因素 | 入门（<¥600） | 中端（¥600-¥1500） | 高端（¥1500-¥4000） | 旗舰（>¥4000） |
|---------|-------------|------------------|------------------|--------------|
| VRM 相数 | 4-6相 | 8-12相 | 14-18相 | 18-24相 |
| 内存支持 | DDR4/DDR5 2槽 | DDR5 4槽 6400+ | DDR5 4槽 7200+ | DDR5 4槽 8000+ |
| PCIe 5.0 | 无 | 可能 1个插槽 | 1-2个 M.2 + 插槽 | 全部通道 |
| M.2 数量 | 1-2个 | 2-3个 | 3-4个 | 4-5个 |
| 有线网卡 | 1GbE | 2.5GbE | 2.5GbE | 2.5GbE + 万兆 |
| WiFi | 无 | WiFi 6 | WiFi 6E/7 | WiFi 7 |
| 音频 | ALC897 | ALC1200 | ALC1220/ALC4080 | ESS ES9218+独立DAC |
| BIOS 功能 | 基础 | 主流超频 | 完整超频+Profile | 双BIOS+Flashback |
| 典型品牌 | H610M | B760/B650 | Z790/X870 | Z890/X870E/TRX50 |

### 常见品牌对比

| 品牌 | 定位 | 优势 | 不足 |
|------|------|------|------|
| **华硕 ASUS** | 全线覆盖 | BIOS 最好用、ROG 系列生态完整 | 价格偏高、中低端性价比一般 |
| **微星 MSI** | 中高端 | 供电扎实、BIOS 更新积极、内存超频强 | I/O 配置偶有缩水 |
| **技嘉 Gigabyte** | 全线覆盖 | 高端用料扎实、双BIOS 安全 | BIOS 界面相对复杂、售后口碑波动 |
| **华擎 ASRock** | 性价比 | 功能丰富、价格合理、ITX 选择多 | BIOS 稳定性略逊、低端品控一般 |
| **七彩虹 Colorful** | 中端 | 国内性价比高、中端产品稳定 | 旗舰型号与一线差距明显 |
| **铭瑄 Maxsun** | 入门 | 极低价格、基础功能齐全 | BIOS 简陋、高端缺位 |

---

## 供电系统深度分析

### VRM 效率分析

VRM 的转换效率并非恒定值，它随着负载电流大小而变化：

| 负载状态 | 输出电流 | 转换效率 | 损耗（假设300W负载） |
|---------|---------|---------|-------------------|
| 空闲 | 1-5A | 60-70% | 低但基数小 |
| 轻度负载 | 10-30A | 85-92% | 约 20-40W |
| 中负载 | 50-100A | 88-94% | 约 15-30W |
| 满载 | 150-250A+ | 85-90% | 约 30-50W |

高效的 VRM（采用 DrMOS + 高端电感+ 日系电容）在满载时效率可达 92-94%，而廉价 VRM（传统分离元件 + 低端电容）仅 85-88%。对于 300W 的 CPU，效率差 6 个百分点意味着 VRM 自身多产生 18W 的额外热量——这对于紧凑型机箱来说是非常显著的散热压力。

### 供电散热

VRM 的散热设计通常包括：

1. **被动散热片**：覆盖 MOSFET 区域的铝制或铜制散热片，用于增加热容和散热面积。散热片越大、鳍片越密，散热效果越好。
2. **热管辅助**：高端主板在 VRM 散热片和芯片组散热片之间连接热管，均衡热点温度。
3. **主动散热**：少数旗舰主板配备小风扇为 VRM 主动散热（如 ASUS ROG Maximus Z790 Extreme），但对静音用户不友好。
4. **背板散热**：部分主板在 PCB 背面为高功耗 DrMOS 增加背板散热——这对于 ITX 空间受限的情况特别有价值。

**VRM 温度对性能的影响**：当 VRM 温度超过 95°C 时，PWM 控制器会降低开关频率或减少供电相数（相位抖动），导致 CPU 降频。这是个典型的"慢热型"性能瓶颈——CPU 在前几分钟表现正常，但随着 VRM 温度爬升，性能逐渐缩水。

---

## 主板新技术趋势

### PCIe 5.0 与 6.0

PCIe 5.0 将单通道带宽翻倍至 32 GT/s（约 3.94 GB/s），x16 配置的理论带宽约 63 GB/s。PCIe 6.0 更进一步至 64 GT/s（约 7.56 GB/s per lane），首次引入 PAM-4 脉冲幅度调制和 FEC（前向纠错），显著提升了信号效率。

对主板设计的影响：
- **PCB 布线难度急剧增加**：PCIe 5.0 的信号频率是 4.0 的两倍，对走线长度匹配、阻抗控制、信号完整性要求极高
- **需要更高质量的 PCB 材料**：低端主板使用 4 层或 6 层 PCB 时，PCIe 5.0 信号完整性很难达标
- **M.2 插槽需加装散热片**：PCIe 5.0 SSD 的主控发热量显著高于 4.0，很多主板为直连 CPU 的 M.2 插槽配备了独立散热装甲

### DDR5 内存支持

DDR5 将电压从 1.2V 降至 1.1V，同时将基频从 3200MHz 起步。DDR5 的主要变化：
- **片内 ECC（On-die ECC）**：每颗 DDR5 芯片内部集成 ECC 纠正能力，但**不是系统级 ECC**——不能替代服务器平台的 ECC 内存
- **双 32-bit 子通道**：一根内存条内部实际上是两个独立的 32-bit 通道，而非传统的单 64-bit 通道
- **PMIC（电源管理芯片）**：每根内存条自带 PMIC，将电压调节从主板转移到内存条上，降低主板供电复杂度但增加内存成本

### Wi-Fi 7 原生集成

最新芯片组（如 Intel Z890）开始原生支持 Wi-Fi 7（802.11be），提供以下改进：
- **320MHz 超宽信道**：是 Wi-Fi 6 的 2 倍，在支持 6GHz 频段的地区提供极大速度提升
- **4096-QAM 调制**：相比 Wi-Fi 6 的 1024-QAM，每个信号符号携带 12 bit 而非 10 bit
- **MLO（多链路操作）**：同时连接 2.4/5/6GHz 三个频段，显著提升稳定性和吞吐量
- **母板集成**：内置天线底座直接固定在 I/O 背板，信号质量和安装便利性优于独立网卡

### USB4 与 Thunderbolt 4

高端主板开始集成 USB4（80Gbps 模式）或 Thunderbolt 4 控制器：
- **带宽**：40 Gbps（与 Thunderbolt 3 相同，但最低要求提升至 32 Gbps 强制）
- **显示输出**：支持 DisplayPort 2.0 Alt Mode，可驱动 8K@60Hz
- **菊花链**：最多可串联 6 个 Thunderbolt 设备
- **供电**：支持最高 100W 的 USB PD 充电输出（对笔记本兼容性极佳）

---

## 常见问题与排查

### 主板故障信号对照

大多数主板通过蜂鸣器或 LED Debug 灯（Q-Code 或 Q-LED）指示故障位置：

| 蜂鸣码 | 含义 | 常见原因 | 排查步骤 |
|--------|------|---------|---------|
| 1 短 | 系统正常 | — | — |
| 1 长 2 短 | 显卡故障 | 显卡未插好、供电不足 | 重新插拔显卡、检查 PCIe 供电线 |
| 不断短响 | 电源故障 | 电源不稳定、主板短路 | 检查 24pin/8pin 接线、尝试替换电源 |
| 连续长响 | 内存故障 | 内存未插好、不兼容 | 重新插拔内存、擦金手指、单根测试 |
| 无蜂鸣、无显示 | CPU/主板问题 | CPU 不兼容、主板短路 | 检查 CPU 安装方向、检查是否有短路点 |

### 主板常见故障排查

**故障：电脑无法开机**
1. 确认电源开关已开启，插座通电
2. 检查 24pin 主供电和 8pin CPU 供电是否插紧
3. 用螺丝刀短接主板上的 Power SW 引脚（排除机箱开关故障）
4. 移除所有非必要硬件，仅保留 CPU+一根内存+集显（如有）测试
5. 如果仍然无法点亮，尝试 Clear CMOS（短接 CLR_CMOS 跳线或取出纽扣电池 30 秒）

**故障：蓝屏或随机重启**
1. 检查内存 XMP/EXPO 是否稳定——关闭再测试
2. 检查 CPU 温度是否正常——异常高温时自动降频/关机
3. 更新 BIOS 到最新版本（主板厂商通常在新 BIOS 中修复兼容性问题）
4. 检查主板供电连接是否过热（高负载下触摸 VRM 散热片）

**故障：开机后循环重启**
1. 典型标志：风扇转 1-3 秒停，再次启动，反复循环
2. 最常见原因：内存兼容性或安装问题
3. 其次：BIOS 设置导致（尝试 CLR_CMOS）
4. 最后：CPU 或主板硬件损坏

---

## 延伸阅读

- [芯片组](/zh/hardware/motherboard/chipset) — 芯片组架构与代际对比
- [BIOS与UEFI](/zh/hardware/motherboard/bios-uefi) — 固件类型与配置指南
- [电源管理](/zh/hardware/motherboard/power) — 主板供电与能耗管理
- [扩展插槽](/zh/hardware/motherboard/slots) — PCIe、M.2、DIMM 插槽详解
- [主板规格](/zh/hardware/motherboard/form-factors) — ATX/Micro-ATX/Mini-ITX 规格对比
- [超频平台](/zh/hardware/motherboard/overclocking) — 超频主板选择与设置
- [PCIe 总线](/zh/hardware/io/pcie) — PCI Express 总线架构详解
- [CPU 概述](/zh/hardware/cpu/index) — 处理器选择与主板搭配
- [内存概述](/zh/hardware/memory/index) — 内存与主板兼容性

## 参考资源

1. Intel. "Z890 Chipset Datasheet." Intel Corporation, 2024.
2. AMD. "B850/Promontory 21 Chipset Technical Reference." AMD Inc., 2023.
3. ASUS. "ROG Motherboard VRM Design Guide." ASUSTeK, 2024.
4. Gamers Nexus. "VRM Thermal Testing: Methodology and Data." YouTube/Gamers Nexus, 2023.
5. Puget Systems. "Workstation Motherboard Selection Guide." Puget Systems, 2024.
6. Tom's Hardware. "Best Motherboards 2025: CPU Socket Comparison." Tom's Hardware Guide, 2025.
7. Intel. "ATX Form Factor Specification v2.2." Intel Corp., 2004 (still current).
8. PCI-SIG. "PCI Express Base Specification Revision 5.0, Version 1.0." PCI-SIG, 2019.

