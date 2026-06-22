---
title: "非易失性存储器"
path: "hardware/memory/non-volatile"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:54.322Z"
---
# 非易失性存储器

非易失性存储器（Non-Volatile Memory, NVM）是指在断电后仍能保持存储数据的存储器类型。与 DRAM、SRAM 等易失性存储器不同，NVM 不需要持续的电源供应来维持数据，因此在存储系统、嵌入式设备、消费电子和企业级存储中扮演着不可或缺的角色。从传统的 ROM、Flash，到新兴的 3D XPoint、MRAM、FeRAM、PCM（相变存储器）和 RRAM（电阻式 RAM），NVM 技术正经历一场深刻的变革——它不再仅仅是"慢速"的存储层代名词，而是在性能、耐久性和成本之间逐步逼近甚至超越某些易失性存储的边界。

## NVM 的核心特性与分类

### 易失性 vs 非易失性

| 特性 | 易失性存储器（如 DRAM） | 非易失性存储器（如 NAND Flash） |
|------|------------------------|-------------------------------|
| 数据保持 | 需要持续刷新（~64ms） | 断电后保持 10 年以上 |
| 读取速度 | ~50-100ns | ~10-100µs（NAND）/ ~50-100ns（新型 NVM） |
| 写入速度 | ~50-100ns | ~100µs-1ms（NAND） |
| 写入耐久性 | 无限次 | 有限（10³-10⁷ 次） |
| 功耗（待机） | 需要刷新电流（mW 级） | 零功耗 |
| 密度 | 较低（1T1C 单元大） | 较高（单晶体管浮栅） |
| 成本/GB | 高（~$3-8/GB） | 低（~$0.05-0.15/GB） |

### NVM 的分类体系

NVM 可以按技术原理分为三大类：

```mermaid
graph TD
    NVM["非易失性存储器 NVM"] --> ROM["只读存储器 ROM"]
    NVM --> Flash["闪存 Flash"]
    NVM --> SCNVM["新型存储级 NVM"]
    
    ROM --> MROM["掩模 ROM"]
    ROM --> PROM["可编程 PROM"]
    ROM --> EPROM["紫外可擦除 EPROM"]
    ROM --> EEPROM["电可擦除 EEPROM"]
    
    Flash --> NAND["NAND Flash"]
    Flash --> NOR["NOR Flash"]
    
    SCNVM --> PCM["相变存储器 PCM"]
    SCNVM --> MRAM["磁阻式 MRAM"]
    SCNVM --> FeRAM["铁电 FeRAM"]
    SCNVM --> RRAM["电阻式 RRAM"]
    SCNVM --> 3DXP["3D XPoint"]
```

## 非易失性存储技术的发展简史

NVM 的演进经历了从"仅可读"到"可编程可擦除"再到"存储级内存"的跨越式发展：

| 年代 | 技术 | 关键突破 | 代表产品 |
|------|------|---------|---------|
| 1956 | 磁芯存储器 | 首个非易失性计算机内存 | IBM 305 RAMAC |
| 1971 | EPROM | 浮栅晶体管发明（Dov Frohman） | Intel 1702 |
| 1978 | EEPROM | 电可擦除，无需紫外光 | Intel 2816 |
| 1984 | NOR Flash | Toshiba 发明，快读取 | Intel Boot Block Flash |
| 1987 | NAND Flash | Toshiba 发明，高密度 | 各种存储卡 |
| 1988 | FeRAM | 铁电材料极化存储 | Ramtron FRAM |
| 1989 | MRAM | 磁隧道结（MTJ）存储 | Honeywell，Everspin |
| 2000s | PCM | 硫系化合物相变存储 | Intel Optane（3D XPoint） |
| 2015 | 3D NAND | 垂直堆叠克服缩放极限 | Samsung V-NAND |
| 2018 | 3D XPoint | 存储级内存，比 NAND 快千倍 | Intel Optane DC PMM |
| 2020s | STT-MRAM | 自旋转移转矩，SRAM 替代者 | Everspin，Samsung |

## NOR Flash：代码执行的主力

### 工作原理

NOR Flash 的名称来源于其存储单元阵列的连接方式——每个浮栅晶体管的一端连接到字线（Word Line），另一端直接连接到位线（Bit Line），形成类似 NOR 门的并联结构。

```
位线
  │
  ├─[浮栅管]── 字线 0
  ├─[浮栅管]── 字线 1
  ├─[浮栅管]── 字线 2
  │
  ├─ 地线
```

**读取操作**：当选中某条字线时，对应浮栅管道的导通状态决定了存储的位值。浮栅中存储电荷（编程态）的晶体管阈值电压升高，不导通，读取为"0"；无电荷（擦除态）的晶体管阈值电压低，导通，读取为"1"。

**编程（写"0"）**：通过**沟道热电子注入（CHE, Channel Hot Electron Injection）**机制——在控制栅上施加高电压（~12V），源漏之间施加偏压（~6V），使沟道中的电子获得足够能量穿越绝缘层到达浮栅。

$$
I_{DS} \propto (V_{GS} - V_{TH})^2
$$

当 $V_{GS} >> V_{TH}$ 时，沟道电流增大，电子在接近漏极的高场区域被"热化"，越过 $SiO_2$ 势垒（~3.2eV）注入浮栅。

**擦除（写"1"）**：利用**Fowler-Nordheim（FN）隧穿**——在源极施加高电压，控制栅接地，浮栅中的电子通过隧穿效应穿过氧化层回到沟道。擦除以块（Block）为单位进行。

$$
J_{FN} = A E^2 \exp\left(-\frac{B}{E}\right)
$$

其中 $E$ 为氧化层电场强度，典型值 $E \approx 10\,MV/cm$。

### NOR vs NAND 对比

| 特性 | NOR Flash | NAND Flash |
|------|-----------|------------|
| 读取速度 | 快（~80ns 随机访问） | 较慢（~25µs 首次访问） |
| 写入速度 | 慢（~1MB/s） | 快（~100MB/s） |
| 擦除速度 | 慢（~1s/块） | 较快（~1ms/块） |
| 密度 | 低（单管面积大） | 高（串行结构密度高） |
| 位成本 | 高（~$1/GB） | 低（~$0.08/GB） |
| 随机访问 | 支持（XIP 执行） | 不支持（页读取） |
| 典型用途 | BIOS、固件存储 | 大容量数据存储 |
| 耐用性 | 10⁴-10⁵ 次擦写 | 10³-10⁵ 次（取决于类型） |

### XIP（Execute In Place）

NOR Flash 最独特的优势是支持 XIP——CPU 可以直接从 NOR Flash 读取和执行代码，无需先复制到 RAM 中。这得益于 NOR Flash 的随机访问能力（类似 ROM 的异步读接口）。

$$
t_{XIP} = t_{acc} + t_{burst}
$$

对于 QSPI NOR Flash，典型 $t_{acc}=50-80ns$，支持 133MHz DDR 传输，突发模式带宽可达 532MB/s。

这一特性使 NOR Flash 在嵌入式系统中长期占据启动固件（Bootloader）、BIOS/UEFI 和微控制器的片上闪存市场。

## NAND Flash：大容量存储的基石

### 从 2D 到 3D NAND

![NAND Flash 芯片显微结构图——浮栅晶体管阵列的硅晶圆特写](../../assets/10373a27-42b4-4aa8-90f2-d6900a5b2138.jpg)

*NAND Flash 芯片的显微结构，展示了浮栅晶体管在硅晶圆上的密集排列*

传统 2D NAND 的存储单元排列在平面二维阵列中——每个字线和位线的交叉点对应一个浮栅晶体管。随着制程从 70nm 推进到 15nm，2D NAND 面临严重挑战：

- **单元间干扰**：浮栅间距缩小导致相邻单元的电容耦合增大
- **电荷损失**：氧化层变薄，数据保持时间缩短
- **编程干扰**：相邻单元在编程时互相影响阈值电压

**3D NAND** 通过将存储单元垂直堆叠，在水平方向保持较大尺寸的同时增加单位面积的单元数量。以 Samsung V-NAND 为代表：

```mermaid
graph LR
    subgraph 2D_NAND["2D NAND 平面结构"]
        A["WL₀"] --- B["(FG)"]
        A --- C["(FG)"] 
        A --- D["(FG)"]
    end
    
    subgraph 3D_NAND["3D NAND 垂直结构"]
        E["位线"] --- F["垂直通道"]
        F --- G["层1 WL₀"]
        F --- H["层2 WL₁"]
        F --- I["层3 WL₂"]
        F --- J["层4 WL₃"]
    end
```

![3D NAND 垂直堆叠结构剖面图——多层半导体的彩色截面](../../assets/6c134e23-dc47-4f2f-9bcb-9a735574b104.jpg)

*3D NAND 垂直堆叠结构的剖面示意图，展示了多层字线层的水平排列和垂直通道

3D NAND 代际演进：

| 代际 | 层数 | 厂商 | 发布年份 | 密度（Gb/mm²） |
|------|------|------|---------|---------------|
| 1st Gen | 24 | Samsung | 2013 | 2.0 |
| 2nd Gen | 32 | Samsung/Toshiba | 2014 | 2.8 |
| 3rd Gen | 48 | Samsung | 2015 | 4.0 |
| 4th Gen | 64 | Samsung/WD | 2017 | 5.6 |
| 5th Gen | 92-96 | Samsung/WD | 2019 | 7.8 |
| 6th Gen | 128 | Samsung/YMTC | 2020 | 10.2 |
| 7th Gen | 176 | Micron/Intel | 2021 | 14.5 |
| 8th Gen | 232 | Micron/Samsung | 2022 | 19.2 |
| 9th Gen | 300+ | Samsung/WD | 2024 | ~25 |
| 10th Gen | 400+ | 多家 | 2025+ (预测) | ~33 |

### SLC/MLC/TLC/QLC/PLC

NAND Flash 通过在浮栅中存储多个电荷电平来增加每个单元的位数：

| 类型 | 位/单元 | 电平数 | 阈值电压分布 | 写入耐久性 | 典型用途 |
|------|--------|-------|------------|-----------|---------|
| SLC | 1 | 2 | 清晰分隔 | 5-10 万次 | 企业级缓写/工业 |
| MLC | 2 | 4 | 中等间隔 | 1-3 万次 | 消费级 SSD |
| TLC | 3 | 8 | 窄间隔 | 0.3-1 万次 | 主流 SSD |
| QLC | 4 | 16 | 极窄间隔 | 0.1-0.3 万次 | 大容量存储 |
| PLC | 5 | 32 | 临界状态 | 0.05-0.1 万次 | 归档存储（研发中） |

**耐久性随位/单元增加而下降的根本原因**：

编程时控制栅施加的电压脉冲必须足够精确地调整浮栅中的电荷量。对于 SLC，只有两个状态（"0"和"1"），阈值电压 $V_{TH}$ 只需要大于或小于参考电压 $V_{REF}$。

而对于 QLC，一个单元需要区分 16 个状态：

$$
V_{REF\_i} = V_{REF\_0} + i \times \Delta V
$$

其中 $\Delta V$ 是相邻状态的电平间隔。对于 $V_{DD}=3.3V$，最坏情况下：

$$
\Delta V \approx \frac{3.3V}{16} \approx 0.206V
$$

相比 SLC 的 $\Delta V \approx 1.65V$，QLC 的电平间隔缩小了 8 倍。这意味着芯片的噪声裕量更小，编程时需要更精细的增量步进脉冲（ISPP, Incremental Step Pulse Programming），导致写延迟增大且擦写循环对氧化层的损伤累积更快。

### NAND Flash 关键操作时序

**页读取**：

$$
t_R = t_R_{initial} + t_R_{data\_out}
$$

典型值（TLC NAND Gen5）：$t_R \approx 50\mu s$（初始延迟）+ 约 $2\mu s/4KB$（数据输出）。

**页编程**：

$$
t_{PROG} = t_{PROG_{ISPP}} \times N_{pulses}
$$

典型 $t_{PROG} \approx 500\mu s-1ms$，ISPP 脉冲数随位密度增加（TLC 约 20-40 脉冲，QLC 约 50-80 脉冲）。

**块擦除**：

$$
t_{BERS} \approx 1-4ms
$$

### 写放大因子（WAF）

NAND Flash 的"先擦除再写"特性导致写放大：

$$
WAF = \frac{\text{实际写入 Flash 的数据量}}{\text{主机请求写入的数据量}}
$$

**数值算例**：假设 1 个 4KB 的随机写请求，目标页面所在的块（1MB = 256 页）需要：
1. 读取整个块到缓存（1MB 读取）
2. 在缓存中修改目标页面（4KB 更新）
3. 擦除整个块（块擦除）
4. 将整个块写回（1MB 写入）

$$
WAF = \frac{1MB \,(\text{读取}) + 1MB \,(\text{写入}) + 4KB \,(\text{修改})}{4KB \,(\text{实际需求})} \approx 512
$$

这就是为什么随机小写对 NAND Flash 极其不利——FTL（闪存转换层）通过垃圾回收、磨损均衡等机制可以降低 WAF，典型 SSD 的 WAF 在 1.1-5.0 之间。

## EEPROM：细粒度可擦除

EEPROM（Electrically Erasable Programmable Read-Only Memory）允许逐字节擦除和编程，这与 NAND 的块擦除形成鲜明对比。其核心优势在于灵活性和耐久性。

### 工作原理

每个 EEPROM 单元由两个晶体管构成：一个存储浮栅管+一个选择管。擦除和编程均通过 FN 隧穿实现：

- **编程**：控制栅加高电压（~15-20V），浮栅捕获电子 → 阈值电压升高 → "0"
- **擦除**：控制栅接地或加负压，衬底加高电压 → 电子被拉出浮栅 → "1"

EEPROM 的擦写耐久性通常在 10⁵-10⁶ 次，远高于 NAND 的 10³-10⁵ 次。但由于每个单元需要额外的选择晶体管，EEPROM 的存储密度远低于 NAND，也因此位成本更高。

### 应用场景

| 应用 | 典型容量 | 要求 | 理由 |
|------|---------|------|------|
| 芯片配置寄存器 | 512B-64KB | 耐久性高，字节可擦 | MCU 内嵌 |
| 设备校准参数 | 1KB-16KB | 频繁写入，数据安全 | 传感器校准 |
| 安全密钥存储 | 128B-4KB | 数据保持 10 年+ | TPM/安全芯片 |
| 坏块管理表 | 2KB-32KB | 每天更新 | SSD FTL |

## 新型存储级内存（SCM）

存储级内存（Storage Class Memory）是一类介于 DRAM 和 NAND Flash 之间的新型 NVM，旨在填补存储层次中的"性能-成本"空白。

```mermaid
graph LR
    subgraph 层次["存储层次结构"]
        REG["寄存器 1ns\n~1KB"] --> SRAM["SRAM 3ns\n~10MB"]
        SRAM --> DRAM["DRAM 50ns\n~100GB"]
        DRAM --> SCM["SCM 100ns-1µs\n~1TB"]
        SCM --> NAND["NAND Flash 10-100µs\n~100TB"]
        NAND --> HDD["HDD/磁带 5-20ms\n~PB"]
    end
```

SCM 填补的空白区域：延迟介于 DRAM（~50-100ns）和 NAND（~10-100µs）之间，容量介于两者之间，成本则介于 DRAM 和 NAND 之间。

### 3D XPoint / Intel Optane

Intel 与 Micron 于 2015 年联合发布的 3D XPoint 是最早商用的 SCM 产品。基于相变存储器的改进型，采用**选择管+存储单元**的交叉点阵列（Cross-point Array）。

**技术特性**：
- 单元结构：1T1R（一个选择器 + 一个 PCM 存储元件）
- 存储机制：硫系化合物（GST, Ge₂Sb₂Te₅）在晶态（低阻 ≈10kΩ）和非晶态（高阻 ≈1MΩ）之间切换
- 阵列结构：字线和位线的交叉点——无需晶体管，密度极高
- 20 层堆叠的 3D XPoint 在 2019 年达到 512Gb/die

**性能参数**：

| 参数 | Intel Optane DC PMM | Intel Optane SSD | DRAM (DDR4) | NAND (TLC SSD) |
|------|--------------------|------------------|-------------|----------------|
| 读取延迟 | ~300ns | ~7µs | ~80ns | ~50µs |
| 写入延迟 | ~100ns (清缓存后) | ~15µs | ~80ns | ~200µs |
| 带宽 (读取) | ~6GB/s | ~2.4GB/s | ~20GB/s | ~3.5GB/s |
| 带宽 (写入) | ~2GB/s | ~2.0GB/s | ~18GB/s | ~3.0GB/s |
| 容量 | 128-512GB | 375GB-1.5TB | 64-256GB/DIMM | 1-30TB |
| 耐久性 | 10⁶ 次 | 10⁷ 次 | 无限次 | 10⁴ 次 |

**Intel Optane 工作模式**：

Optane DC PMM 支持两种操作模式：

1. **Memory Mode**：将 Optane 作为系统内存使用，DRAM 作为缓存。适用于内存密集型的虚拟机和工作负载，无需修改应用代码。DRAM 容量变为"不透明"（Optane 操作系统管理），容量可达数 TB。

2. **App Direct Mode**：以字节可寻址的持久内存方式访问，DRAM 和 Optane 同时作为系统内存。应用程序可以直接读写持久化数据，避免将数据写入磁盘的 I/O 开销。

**数值算例**：假设一个内存数据库需要处理 100GB 的数据集，传统方案需要 256GB DRAM（$DDR4 \approx \$3/GB = \$768$）。使用 Optane App Direct Mode，可以配置 64GB DRAM（作为热缓存）+ 256GB Optane（\$1/GB ≈ \$256），总成本降低约 60%，性能仅下降 15-20%。

> Intel 于 2022 年 7 月宣布关闭 Optane 业务，但 3D XPoint 的技术理念深刻影响了后续 SCM 的发展方向。

### MRAM（磁阻式随机存取存储器）

![MTJ 磁隧道结结构图——STT-MRAM 的核心器件截面示意图](../../assets/5de19223-bf63-4028-a97e-d1dc72b1e745.jpg)

*MTJ 磁隧道结的纳米级结构示意图：固定层/势垒层/自由层的三明治结构决定了 MRAM 的存储特性*

MRAM 利用**磁隧道结（MTJ, Magnetic Tunnel Junction）**的隧道磁阻效应（TMR）来存储数据。

**MTJ 结构**：
- 固定层（Reference Layer）：磁化方向固定
- 隧道势垒（MgO，~1nm）
- 自由层（Free Layer）：磁化方向可切换

当自由层与固定层的磁化方向平行时，电阻低（"0"）；反平行时，电阻高（"1"）。

$$
TMR = \frac{R_{AP} - R_P}{R_P} \times 100\%
$$

现代 MgO MTJ 的 TMR 可达 200-600%。

**STT-MRAM（自旋转移转矩 MRAM）**是当前主流技术：

写入电流直接通过 MTJ，利用自旋极化电流翻转自由层的磁化方向。相比早期需要外部磁场的切换方式，STT-MRAM 功耗大幅降低。

$$
I_{SW} \propto \alpha \frac{t_{FL} M_s H_k}{\eta}
$$

其中 $\alpha$ 是吉尔伯特阻尼系数，$t_{FL}$ 是自由层厚度，$M_s$ 是饱和磁化强度，$H_k$ 是各向异性场，$\eta$ 是自旋注入效率。

**STT-MRAM 接口对比**：

| 参数 | eMRAM (嵌入式) | 独立 MRAM | SRAM | eFlash |
|------|---------------|-----------|------|--------|
| 读取延迟 | 2-5ns | 10-35ns | 1-2ns | 20-80ns |
| 写入延迟 | 5-20ns | 35-100ns | 1-2ns | 10µs-1ms |
| 密度 | 8-32Mb | 64Mb-1Gb | — | — |
| 耐久性 | 10¹⁵ 次 | 10¹⁶ 次 | 无限 | 10⁴-10⁵ |
| 工艺节点 | 28nm/22nm | 22nm | 5nm+ | 40nm+ |
| 功耗 (读/写) | 0.05/0.3pJ | 0.1/0.5pJ | 0.1/0.1pJ | 0.1/10pJ |

**加速应用场景**：

- **MCU 嵌入式 NVM**：替代 eFlash，STM 的 STM32 MCU 计划 2025-2026 年推出 eMRAM 版本，读写速度提升 10 倍，功耗降低 50%
- **缓存 SRAM 替代**：AI 加速器的末级缓存（LLC）可用 STT-MRAM 替代 SRAM，容量提升 4-8 倍，相同时钟频率下依然维持可接受的延迟
- **物联网/可穿戴**：零待机功耗，瞬间启动

例如 Samsung 的 28nm FD-SOI eMRAM，在 1.2V 下读延迟 5.8ns，写延迟 16.5ns，嵌入 MCU 后可实现零待机功耗的 Always-on 数据保持。

### FeRAM（铁电随机存取存储器）

FeRAM 利用**铁电材料**（如 PZT：Pb(Zr,Ti)O₃、SBT：SrBi₂Ta₂O₉ 或 HfO₂ 基铁电体）的极化翻转向来存储数据。

**工作原理**：铁电晶体在电场作用下，其中心原子可以从一个稳定位置翻转到另一个稳定位置——外电场移除后，原子因晶格势阱仍保持在原位。两个剩余的极化方向分别表示"0"和"1"。

$$
P_r = \text{剩余极化强度} \ (\mu C/cm^2)
$$

HfO₂ 基铁电体（2020s 重大突破）：
- 与 CMOS 工艺完全兼容（HfO₂ 已是高 k 栅介质材料）
- 可实现 10nm 以下的超薄铁电层
- $P_r = 10-20 \mu C/cm^2$

**FeRAM vs 其他 NVM**：

| 参数 | FeRAM | MRAM | PCRAM | NAND |
|------|-------|------|-------|------|
| 写入速度 | 30-50ns | 10-35ns | 50-100ns | 500µs |
| 写入能量 | 30-50fJ/bit | 0.1-0.5pJ | 10-50pJ | 1-10nJ |
| 耐久性 | 10¹⁴-10¹⁵ | 10¹⁵-10¹⁶ | 10⁶-10⁹ | 10⁴-10⁵ |
| 数据保持 | 10 年+ | 10 年+ | 10 年 | 10 年 |
| 密度 | 中等 | 中等 | 高 | 极高 |
| 关键优势 | 超低功耗写入 | 与 CMOS 兼容好 | 高密度 | 成本最低 |

**FeRAM 的应用**：
- 智能电表/医疗设备：频繁写入的计量数据记录，FeRAM 10¹⁴ 次耐久性意味着 1 秒写入 1 次可持续 300 万+年
- 工业控制：PLC 中需要频繁保存运行状态的参数
- 物联网传感器节点：极低功耗写入，延长电池寿命

### PCM（相变存储器）

PCM 利用硫系化合物（Chalcogenide）在晶态和非晶态之间的可逆相变来存储数据。

**GST 合金**（Ge₂Sb₂Te₅）是最广泛研究的相变材料：
- **晶态**：有序原子排列，电阻低（"SET"态，~10kΩ）
- **非晶态**：无序原子排列，电阻高（"RESET"态，~1MΩ）

**切换机制**：
- **SET（编程为低阻）**：加热到结晶温度以上（~150-200°C），保持一段时间使晶体生长，然后缓慢冷却
- **RESET（编程为高阻）**：快速加热到熔化温度以上（~600°C），然后淬火快速冷却（<10ns 冷却时间），原子来不及有序排列，形成非晶态

$$
P = I^2 R = \frac{V^2}{R}
$$

加热功率由通过 PCM 单元的电流脉冲决定：

**多级存储**：通过控制非晶态区域的体积（部分非晶化），可以实现多级电阻状态。4 个电阻级别对应 2 bit/cell，8 个级别对应 3 bit/cell。

```mermaid
graph LR
    subgraph GST_PCM["GST 相变过程"]
        A["非晶态\n高阻 ~1MΩ"] -->|"加热到 600°C → 淬火"| B["RESET\n（非晶保持）"]
        A -->|"加热到 150-200°C → 退火"| C["SET\n（晶化）"]
        C -->|"加热到 600°C → 淬火"| B
        B -->|"加热到 150-200°C → 退火"| C
    end
```

**PCM 性能特点**：

| 参数 | 值 | 备注 |
|------|-----|------|
| 读取延迟 | 20-50ns | 电阻感应 |
| SET 延迟 | 50-500ns | 结晶过程最慢 |
| RESET 延迟 | 5-20ns | 淬火过程快 |
| 耐久性 | 10⁶-10⁹ | 受热应力限制 |
| 存储窗口 | 10-100× 电阻比 | 读取裕量 |
| 功耗（SET） | ~10-50pJ | 加热主导 |
| 密度 | 4F²-12F² | 交叉点阵列可达 4F² |

**PCM 的数值算例**：

假设一个 PCM 单元的 GST 体积为 $V_{GST} = 100 \times 100 \times 50 \ nm^3 = 5 \times 10^{-22} \ m^3$：

将 GST 从室温加热到熔化温度所需能量：

$$
Q = V_{GST} \cdot \rho \cdot C_p \cdot \Delta T
$$

其中 $\rho_{GST} \approx 6.1 \ g/cm^3$，$C_p \approx 0.2 \ J/g \cdot K$，$\Delta T = 600-25 = 575K$：

$$
Q = 5 \times 10^{-22} \ m^3 \times 6.1 \times 10^6 \ g/m^3 \times 0.2 \ J/g \cdot K \times 575K \approx 3.5 \times 10^{-13} \ J = 0.35 \ pJ
$$

实际功耗由于电路寄生和热损失，约为 10-50pJ/bit，这仍远低于 NAND Flash 的 nJ 级能耗。

### RRAM（电阻式随机存取存储器）

RRAM（也称 ReRAM）利用**电致电阻效应**——在金属-绝缘体-金属（MIM）结构中施加电压改变绝缘体的电阻状态。

**典型材料体系**：
- HfO₂/Ti/TiN：最广泛研究
- TaOₓ/Ta：高耐久性
- SrTiO₃ / PrCaMnO₃：钙钛矿体系

**开关机制—导电细丝（Filament）模型**：

```
初始态 (HRS, 高阻)
    │
    ├── 施加 Forming 电压 (>V_form)
    │
    ├── 导电细丝形成 (HfO₂ 中氧空位迁移)
    │
    ├── 低阻态 (LRS, ~1-100kΩ) → "SET"
    │
    ├── 施加 RESET 电压
    │   └── 导电细丝断裂 (氧与空位复合)
    │
    ├── 高阻态 (HRS, ~100kΩ-1MΩ) → "RESET"
```

**I-V 特性**：

$$
I_{LRS} = V / R_{LRS} \quad (线性欧姆行为，\\sim 1-100k\Omega)
$$

$$
I_{HRS} \propto V \cdot \exp\left(-\frac{\phi_B}{kT}\right) \quad (肖特基发射主导)
$$

**RRAM vs PCM 关键指标**：

| 参数 | RRAM | PCM |
|------|------|-----|
| 开关速度 | 亚 1ns 可能 | 5-50ns |
| 工作电压 | 0.5-3V | 0.5-3V |
| 耐久性 | 10⁶-10¹² | 10⁶-10⁹ |
| 多级 | 4-8 级（较难） | 8-16 级 |
| CMOS 兼容性 | 优秀（后段工艺） | 好（需特殊材料） |
| 集成复杂度 | 简单（1T1R 或交叉点） | 中等（需加热电极） |
| 电流驱动 | 10-100µA | 100-300µA |

### 各新型 NVM 综合对比

| 指标 | STT-MRAM | FeRAM | PCM | RRAM | DRAM | NAND |
|------|---------|-------|-----|------|------|------|
| 写延迟 | 5-20ns | 30-50ns | 50-500ns | <10ns | 10ns | 500µs |
| 写功耗 | 0.1-0.5pJ | 30fJ | 10pJ | 0.1-1pJ | 0.1pJ (刷新) | 1nJ |
| 耐久性 | 10¹⁵ | 10¹⁴ | 10⁸ | 10⁶-10¹² | 无限 | 10⁴ |
| 保持期 | >10年 | >10年 | >10年 | >10年 | 64ms | >10年 |
| 密度挑战 | 小单元尺寸 | 电容器困难 | 热串扰 | 一致性差 | 电容尺寸 | 已成熟 |
| 成熟度 | 量产(22nm) | 量产(130nm) | 量产 | 量产(40nm) | 成熟 | 成熟 |

## 存储级内存（SCM）的架构与应用

### SCM 在存储层次中的定位

```mermaid
graph TD
    CPU["CPU\nL1/L2/L3 Cache\nSRAM <10MB"] --> DRAM["DRAM\n主内存\n~100GB\n~50ns"]
    DRAM --> SCM["SCM\n存储级内存\n~1TB\n~300ns-1µs"]
    SCM --> NAND["NAND Flash\n固态硬盘\n~10TB\n~50µs-100µs"]
    NAND --> HDD["HDD/磁带\n磁盘/磁带\n~PB\n~5-20ms"]
```

### Optane PMem 实战性能

Intel 2020 年发布的第二代 Optane PMem（代号 Barlow Pass）：

**性能测试数据（单路服务器，8 通道 DDR4 + 6 通道 Optane）**：

| 工作负载 | DDR4-2933 | Optane (Memory Mode) | Optane (App Direct) |
|---------|-----------|---------------------|-------------------|
| STREAM Triad | 180 GB/s | 38 GB/s | 37 GB/s |
| 随机读 4KB QD1 | ~8M IOPS | ~2.5M IOPS | ~2.2M IOPS |
| 随机写 4KB QD1 | ~6M IOPS | ~1.8M IOPS | ~1.1M IOPS |
| Redis GET | 1.8M ops/s | 1.2M ops/s | 1.5M ops/s |
| SQL Server TPC-C | 1.0x (baseline) | 0.85x | 1.05x |
| 持久性 | ❌ 无 | ❌ 无 | ✅ 有 |

App Direct 模式下，数据库或应用可以通过 **PMDK（Persistent Memory Development Kit）** 直接进行持久化内存分配（pmem_malloc），无需经过操作系统的 VFS 层，零拷贝写入，延迟节省 >60%。

### 混合内存系统

将 DRAM 和 SCM 组合使用是目前最常见的实用方案：

**Memcached/Redis 混合**：

| 配置 | 容量 | 成本 | 性能（GET QPS） |
|------|------|------|----------------|
| 纯 DRAM 256GB | 256GB | ~$768 | 2.1M |
| DRAM 64GB + Optane 512GB | 576GB | ~$710 | 1.7M |
| DRAM 32GB + NAND SSD 2TB | 2TB | ~$400 | 0.8M |

**通过分层策略优化**：热数据缓存在 DRAM（64GB），温数据存储在 SCM（512GB），冷数据落在 NAND SSD（2TB）。Redis 的 L1+L2 缓存架构：

```mermaid
graph LR
    Client["客户端请求"] --> L1["L1 DRAM\n热点数据\n~40% 请求命中"]
    L1 -->|"未命中"| L2["L2 SCM\n温数据\n~45% 请求命中"]
    L2 -->|"未命中"| SSD["NAND SSD\n冷数据\n~15% 请求命中"]
    L1 -->|"命中返回"| Client
    L2 -->|"命中返回"| Client
    SSD -->|"返回"| Client
```

### 非易失性内存文件系统

以 Linux 的 **PMFS**（Persistent Memory File System）和 **NOVA** 为代表，针对字节可寻址的 SCM 进行了专门优化：

- **DAX（Direct Access）**：跳过页缓存，CPU 直接访问持久内存
- **Copy-on-Write**：保证写入原子性
- **日志/写时拷贝**：避免髒页回写延迟

## NVM 应用场景综述

### 嵌入式系统

| 应用 | 优选 NVM | 原因 |
|------|---------|------|
| MCU 程序存储 | NOR Flash / eFlash | XIP 执行，随机读取快 |
| 传感器数据日志 | FeRAM / MRAM | 频繁写入，高耐久性 |
| 安全密钥 | EEPROM | 字节可擦，高可靠性 |
| AI 边缘推理模型 | MRAM (eMRAM) | 即时启动，低功耗 |

### 企业级存储

| 应用 | 方案 | 优势 |
|------|------|------|
| 数据库日志/缓存 | Optane / SCM | 低延迟持久化，崩溃恢复快 |
| 内存数据库 | DRAM + SCM 混合 | 超大容量，成本下降 |
| SSD 缓存层 | SLC NAND / Optane | 降低写放大 |
| RAID 写缓存 | NVDIMM-N | 电池备份的 DRAM |

### 数据中心/云计算

VMware vSphere 和 Microsoft Azure 已经支持 SCM：

**Azure v2 VM**（2020 年）：
- 每台虚拟机分配部分 SCM 作为"A 类"内存
- 数据库工作负载 QPS 提升 30-50%
- 对比同等性能的纯 DRAM 配置，成本降低 30%

## NVM 面临的挑战与未来方向

### 技术挑战

1. **工艺集成**：新型 NVM 材料可能与标准 CMOS 工艺不兼容，增加制造成本
2. **耐久性提升**：PCM 的 $10^8$ 次耐久性无法满足某些应用需求（如内存级缓存需要 $10^{15}$ 次）
3. **可变性控制**：RRAM 的导电细丝随机性导致器件之间的参数波动（RSD > 30%）
4. **热量管理**：PCM 的加热机制在高密度集成时产生热串扰
5. **多级存储**：PLC NAND 和 4 级以上 PCM 的读取窗口在持续缩小

### 数值算例：读取窗口裕量

对于 4 级 PCM（2 bit/cell），4 个电阻状态及其目标范围：

| 状态 | 目标电阻 | 容许范围 | 相邻间隔 |
|------|---------|---------|---------|
| 00 | 10kΩ | 5-20kΩ | vs 01: 80kΩ |
| 01 | 100kΩ | 50-200kΩ | vs 10: 300kΩ |
| 10 | 500kΩ | 300kΩ-1MΩ | vs 11: 1MΩ |
| 11 | 2MΩ | 1-5MΩ | — |

关键问题：当温度从 25°C 升高到 85°C 时，非晶态 PCM 的电阻下降约 2-3 个数量级（依材料体系），导致高阻态和低阻态之间的边界模糊。这就是为什么 PCM 多级存储面临严重的温度稳定性挑战。

### 未来技术方向

1. **赛道存储器（Racetrack Memory）**：IBM 提出的新型磁畴壁存储，理论上可在单个器件中实现极高密度
2. **铁电晶体管（FeFET）**：基于 HfO₂ 的 FeFET，将铁电材料集成到晶体管栅极中，实现 1T NVM
3. **钙钛矿 NVM**：利用有机-无机杂化钙钛矿的离子迁移效应
4. **神经形态存储**：利用 NVM 的模拟开关特性实现突触权重存储
5. **存算一体（Compute-in-Memory）**：在 RRAM 交叉阵列中直接执行矩阵向量乘法

```mermaid
graph LR
    subgraph CIM["存算一体架构"]
        A["RRAM 交叉阵列\n权重存储"] --> B["ADC\n数模转换"]
        B --> C["数字处理"]
        D["输入向量\nV₁-Vₙ"] --> A
        A -->|"I = V·G 运算"| E["输出电流\nI₁-Iₘ"]
        E --> B
    end
```

存算一体突破冯·诺依曼瓶颈——在 NVM 阵列中直接完成矩阵乘法，避免数据搬运。2023 年已有基于 40nm RRAM 的 AI 加速芯片原型，能效比达到 10-100 TOPS/W，是传统 CMOS 方案的 10-100 倍。

## 选购与部署指南

### 嵌入式系统选型

| 需求场景 | 推荐 NVM | 容量 | 成本/单位 |
|---------|---------|------|---------|
| 大容量代码存储 | NOR Flash (QSPI) | 16-128MB | $0.1-0.5/MB |
| 频繁日志写入 | FeRAM | 64KB-4MB | $0.5-2/MB |
| 即时启动 AI | eMRAM | 4-32MB | $0.8-3/MB |
| 安全/身份认证 | EEPROM | 4-128KB | $0.1-0.5/KB |
| 音视频数据存储 | NAND Flash | 1-256GB | $0.02-0.08/GB |

### 企业级部署建议

| 用途 | 方案 | 注意事项 |
|------|------|---------|
| 内存数据库 | DRAM+SCM 混合 | Optane App Direct 模式 |
| 高速缓存 | SCM SSD (P5800X) | 使用 NVMe 协议，驱动优化 |
| 冷存储 | QLC NAND + HDD | 数据分级，自动迁移 |
| 持久内存应用 | Intel PMem (App Direct) | PMDK 库开发，代码修改 |
| 嵌入式持久存储 | MRAM/FeRAM | 确认数据保持期和温度范围 |

## 参考与延伸阅读

- [存储器层次结构](/zh/hardware/architecture/memory-hierarchy)
- [DRAM 原理](/zh/hardware/memory/dram)
- [固态硬盘 SSD](/zh/hardware/storage/ssd)
- Intel Optane Persistent Memory: PMDK 编程指南 (intel.com/pmem)
- S. Yu, "Resistive Random Access Memory (RRAM): From Devices to Array Architectures", Springer, 2020
- T. Endoh et al., "An Overview of Nonvolatile Emerging Memories — Spintronics, FeRAM, PCM, and RRAM", IEEE JXCDC, 2019
- Samsung V-NAND Technology White Paper (2013-2024)
- J. A. Mandelman et al., "Challenges and future directions for the scaling of dynamic random-access memory (DRAM)", IBM JRD, 2002

