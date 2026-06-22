---
title: "ALU 算术逻辑单元"
path: "hardware/fundamentals/alu"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:51.702Z"
---
# ALU 算术逻辑单元

## 概述

ALU（Arithmetic Logic Unit，算术逻辑单元）是 CPU 中执行算术运算和逻辑运算的核心组合电路。它是处理器"计算能力"的基石——所有加、减、乘、除等算术操作，以及与、或、非、异或等逻辑操作，最终都由 ALU 完成。ALU 的输出不仅包含运算结果，还包括一组**标志位**（Flags），用于指示结果的零、负、进位、溢出等状态，供后续的条件分支指令使用。

在现代处理器中，ALU 已从简单的 4 位单元演变为包含 64 位整数运算、SIMD 向量处理、浮点运算等多种计算单元的复杂子系统。本文将从基础原理出发，深入 ALU 的内部结构、设计方法、性能优化及在现代处理器中的应用。

![ALU 结构框图——展示输入 A/B、操作码、结果和标志位的功能示意](../../assets/e9a78ce2-e156-43a7-9c57-878d79a09828.jpg)

*上图：ALU 作为 CPU 计算核心的输入输出结构，操作码控制选择具体运算类型*

## 发展历史

ALU 的概念可以追溯到计算机科学的早期：

| 时期 | 里程碑 | 关键特征 |
|------|--------|----------|
| 1940s | Z3（Konrad Zuse） | 首个机电式二进制 ALU，支持浮点 |
| 1945 | ENIAC | 电子管 ALU，10 位十进制运算 |
| 1945 | 冯·诺依曼架构 | 规定 ALU 作为 CPU 核心组件 |
| 1960s | IBM System/360 | 8 位 ALU 微架构，支持十进制算术 |
| 1970 | Intel 4004 | 首个微处理器，4 位 ALU |
| 1974 | Intel 8080 | 8 位 ALU，支持 BCD 运算 |
| 1978 | Intel 8086 | 16 位 ALU，标志寄存器标准化 |
| 1985 | Intel 80386 | 32 位 ALU，硬件乘法器 |
| 1997 | AMD K6 | 多个 ALU 并行执行 |
| 2000s | Intel Core | 多个 ALU + SIMD 单元 |
| 2010s | ARM Cortex-A | 乱序执行，多个 ALU 端口 |
| 2020s | Apple M1/M2 | 宽发射，多 ALU + NEON 单元 |

```mermaid
timeline
    title ALU 发展时间线
    1940s : 机电式 & 电子管 ALU
           : ENIAC 十进制定位
    1960s : IBM 微程序 ALU
           : 8 位商用化
    1970s : Intel 4004 4位 ALU
           : 8080 8位 BCD 支持
    1980s : 80386 32位
           : 硬件乘除法
    1990s : 超标量多 ALU
           : 乱序执行
    2000s : 64位 + SIMD
           : 低功耗设计
    2020s : 宽发射乱序
           : AI 加速集成
```

## ALU 的基本结构

### 功能框图

```mermaid
graph TD
    A[操作数 A - n 位] --> ALU
    B[操作数 B - n 位] --> ALU
    OP[操作码 OP] --> ALU
    ALU --> R[结果 - n 位]
    ALU --> F[标志位输出]
    subgraph ALU [ALU 内部]
        ADD[加法器]
        SUB[减法器]
        AND[与门]
        OR[或门]
        XOR[异或门]
        SHIFT[移位器]
        CMP[比较器]
    end
    ADD --> R
    SUB --> R
    AND --> R
    OR --> R
    XOR --> R
    SHIFT --> R
    CMP --> R
```

ALU 是典型的**组合逻辑电路**——输出仅取决于当前输入，没有寄存器存储状态。其核心输入输出包括：

- **输入 A**：n 位操作数
- **输入 B**：n 位操作数
- **操作码（OP）**：m 位控制信号，选择执行哪种运算（2^m 种操作）
- **结果输出**：n 位运算结果
- **标志输出**：若干位状态信号

### 操作码编码

以 4 位操作码（支持 16 种操作）为例：

| OP[3:0] | 操作 | 符号 | 说明 |
|---------|------|------|------|
| 0000 | 加 | A + B | 加法 |
| 0001 | 减 | A - B | 减法 |
| 0010 | 增量 | A + 1 | 自增 |
| 0011 | 减量 | A - 1 | 自减 |
| 0100 | 与 | A & B | 按位与 |
| 0101 | 或 | A \| B | 按位或 |
| 0110 | 异或 | A ^ B | 按位异或 |
| 0111 | 取反 | ~A | 按位取反 |
| 1000 | 左移 | A << 1 | 逻辑左移 |
| 1001 | 右移 | A >> 1 | 逻辑右移 |
| 1010 | 算术右移 | A >>> 1 | 符号位扩展 |
| 1011 | 比较 | A == B | 相等判断 |
| 1100 | 传送 | A | 直通 A |
| 1101 | 传送 | B | 直通 B |
| 1110 | 清零 | 0 | 输出 0 |
| 1111 | 全 1 | -1 | 输出 -1 |

### 数值算例：4 位 ALU 运算

假设 $A = 6$（二进制 0110），$B = 3$（二进制 0011）：

| 操作 | A | B | 结果（二进制） | 结果（十进制） | 标志 |
|------|---|---|----------------|---------------|------|
| A + B | 0110 | 0011 | 1001 | 9 | Z=0, C=0, S=1, V=1 |
| A - B | 0110 | 0011 | 0011 | 3 | Z=0, C=1, S=0, V=0 |
| A & B | 0110 | 0011 | 0010 | 2 | Z=0, S=0 |
| A \| B | 0110 | 0011 | 0111 | 7 | Z=0, S=0 |
| A ^ B | 0110 | 0011 | 0101 | 5 | Z=0, S=0 |
| ~A | — | — | 1001 | 9 | Z=0, S=1 |

注意：A + B = 0110 + 0011 = 1001（9），但在 4 位有符号表示中，1001 表示 -7，且溢出标志 V=1，表示发生了有符号溢出。

## 算术运算的硬件实现

### 加法器

加法是 ALU 最基础的运算，其他算术操作（减法、乘法、除法）都可以基于加法实现。

#### 半加器（Half Adder）

半加器是两个 1 位二进制数相加的最基本电路：

$$
S = A \oplus B, \quad C_{\text{out}} = A \cdot B
$$

| A | B | S（和） | C_out（进位） |
|---|---|---------|--------------|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

#### 全加器（Full Adder）

全加器增加了进位输入 $C_{\text{in}}$，可以级联构成多位加法器：

$$
S = A \oplus B \oplus C_{\text{in}}, \quad C_{\text{out}} = (A \cdot B) + (A \cdot C_{\text{in}}) + (B \cdot C_{\text{in}})
$$

| A | B | C_in | S | C_out |
|---|---|------|----|-------|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

#### 行波进位加法器（Ripple Carry Adder, RCA）

将 n 个全加器串联，每个加法器的进位输出连接到下一个的进位输入：

```mermaid
graph LR
    subgraph RCA [32 位行波进位加法器]
        FA0[FA0] -->|C1| FA1[FA1]
        FA1 -->|C2| FA2[FA2]
        FA2 -->|...| FA30[FA30]
        FA30 -->|C31| FA31[FA31]
    end
    A0 --> FA0
    B0 --> FA0
    C0[C_in] --> FA0
    S0[S0] --> FA0
    A1 --> FA1
    B1 --> FA1
    S1[S1] --> FA1
    A31 --> FA31
    B31 --> FA31
    S31[S31] --> FA31
    FA31 --> C32[C_out]
```

**性能分析**：每个全加器的进位传播延迟为 $t_{\text{carry}}$，则 n 位 RCA 的关键路径延迟为：

$$
t_{\text{RCA}}(n) = t_{\text{FA}} + (n-1) \cdot t_{\text{carry}}
$$

其中 $t_{\text{FA}}$ 是第一个全加器的和延迟（约 2-3 个门延迟），$t_{\text{carry}}$ 是每个后续级联的进位延迟（约 1-2 个门延迟）。

**数值算例**：假设每个门延迟为 10ps（7nm 工艺典型值），32 位 RCA 的延迟：

$$
t_{\text{RCA}}(32) = 3 \times 10\text{ps} + 31 \times 2 \times 10\text{ps} = 30\text{ps} + 620\text{ps} = 650\text{ps}
$$

对应最大时钟频率 $f_{\text{max}} = 1 / 650\text{ps} \approx 1.54\text{GHz}$，这对于现代 4-5GHz 处理器是不够的。因此，现代处理器使用更快的加法器设计。

#### 超前进位加法器（Carry Lookahead Adder, CLA）

为了解决 RCA 进位链过长的问题，CLA 通过并行计算所有进位，大幅缩短关键路径。

**基本原理**：定义两个辅助信号：

- **进位产生（Generate）**：$G_i = A_i \cdot B_i$（第 i 位无条件产生进位）
- **进位传播（Propagate）**：$P_i = A_i \oplus B_i$（第 i 位可以传播进位）

则进位递推关系为：

$$
C_1 = G_0 + P_0 \cdot C_0
$$
$$
C_2 = G_1 + P_1 \cdot G_0 + P_1 \cdot P_0 \cdot C_0
$$
$$
C_3 = G_2 + P_2 \cdot G_1 + P_2 \cdot P_1 \cdot G_0 + P_2 \cdot P_1 \cdot P_0 \cdot C_0
$$

**数值算例**：32 位 CLA 的超前进位逻辑通常按 4 位一组分块，每组内部超前进位，组间使用二级超前进位或行波进位。

CLA 延迟约为：

$$
t_{\text{CLA}}(32) \approx t_{\text{pg}} + t_{\text{pg\_block}} + (N_{\text{groups}} - 1) \cdot t_{\text{group}} + t_{\text{sum}}
$$

其中 $t_{\text{pg}}$ 是 P/G 生成延迟（1 级），$t_{\text{pg\_block}}$ 是组内 P/G 组合延迟（2 级），$t_{\text{group}}$ 是组间进位（1 级），$t_{\text{sum}}$ 是和计算延迟（1 级）。总延迟约 5 级门延迟：

$$
t_{\text{CLA}}(32) \approx 5 \times 10\text{ps} = 50\text{ps}
$$

对应 $f_{\text{max}} \approx 20\text{GHz}$，比 RCA 快 13 倍。实际设计中考虑走线延迟和扇出，CLA 加法器的延迟通常为 2-3 个周期（约 300-500ps）。

#### 加法器性能对比

| 类型 | 门延迟（32 位） | 面积 | 功耗 | 适用场景 |
|------|----------------|------|------|---------|
| 行波进位（RCA） | ~65 级 | 最小 | 最低 | 低功耗嵌入式 |
| 超前进位（CLA） | ~5 级 | 中等 | 中等 | 通用 CPU |
| 跳跃进位（SKA） | ~10 级 | 小面积 | 低 | 面积敏感设计 |
| 选择进位（CSA） | ~8 级 | 大 | 中等 | 高速 DSP |
| 前缀加法器（Kogge-Stone） | ~$\log_2 n$ 级 | 最大 | 最高 | 顶级高性能 CPU |
| 前缀加法器（Brent-Kung） | ~$2\log_2 n$ 级 | 中等 | 低 | 平衡设计 |

### 减法器

减法 $A - B$ 通过**补码加法**实现：

$$
A - B = A + (-B) = A + (\bar{B} + 1)
$$

硬件实现上，只需要在加法器前加一组异或门（对 B 取反）和将 C_in 置 1：

```mermaid
graph TD
    A[A] --> ALU_ADD[加法器]
    B[B] --> XOR[XOR 门阵列]
    XOR --> ALU_ADD
    OP[Add/Sub 控制] --> XOR
    OP --> CIN[C_in = 1 时做减法]
    CIN --> ALU_ADD
    ALU_ADD --> R[结果]
    ALU_ADD --> F[标志位]
```

**数值算例**：$5 - 3$ 的 4 位补码计算：

1. $A = 5$（0101），$B = 3$（0011）
2. $\bar{B} = 1100$
3. $A + \bar{B} + 1 = 0101 + 1100 + 1 = 0010 = 2$

### 乘法器

#### 加法器阵列乘法器（Array Multiplier）

最简单的硬件乘法器使用加法和移位的原理：

$$
A \times B = \sum_{i=0}^{n-1} (A \cdot b_i) \cdot 2^i
$$

其中 $b_i$ 是 B 的第 i 位。每项 $A \cdot b_i$ 要么是 A（$b_i = 1$），要么是 0（$b_i = 0$），左移 i 位后相加。

**4 位乘法示例**：$6 \times 5 = 30$

```
   0110  (A = 6)
×  0101  (B = 5)
--------
   0110   (b0=1, A×1, 不移位)
  0000    (b1=0, 左移1位)
 0110     (b2=1, 左移2位)
+0000     (b3=0, 左移3位)
--------
 0011110  (结果 = 30)
```

**性能分析**：n 位阵列乘法器需要 n-1 个加法器，关键路径包含 n-1 个加法器级联。对于 32 位乘法，这意味着约 0.7ns 延迟（7nm 工艺）。

#### 改进的乘法器

| 类型 | 延迟 | 面积 | 原理 |
|------|------|------|------|
| 加法器阵列 | $O(n)$ | $O(n^2)$ | 最基础，逐位相加 |
| Wallace Tree | $O(\log n)$ | $O(n^2 \log n)$ | 树形压缩部分积 |
| Booth 编码 | — | 减小面积 | 减少部分积数量（约一半） |
| Dadda Tree | $O(\log n)$ | 小于 Wallace | 更优的压缩树 |
| 分布式算法 | — | 小面积 | 适合 FPGA，查找表加速 |

**Wallace Tree 乘法器**使用进位保留加法器（Carry Save Adder, CSA）将部分积并行压缩：

```mermaid
graph TD
    subgraph Input [32 个部分积]
        PP0[PP0]
        PP1[PP1]
        PP2[PP2]
        PP31[... PP31]
    end
    subgraph Stage1 [第一级：4→2 压缩]
        W1[CAS 树 1]
        W2[CAS 树 2]
        W3[... ]
    end
    subgraph Stage2 [第二级：4→2 压缩]
        W4[CSA]
        W5[CSA]
    end
    subgraph Stage3 [最终加法]
        CLA[CLA 超前进位加法器]
    end
    PP0 --> W1
    PP1 --> W1
    PP2 --> W2
    PP3 --> W2
    W1 --> W4
    W2 --> W5
    W4 --> CLA
    W5 --> CLA
    CLA --> R[最终结果]
```

**Wallace Tree 延迟计算**（32 位）：

- 部分积数：32（不经 Booth 编码）
- 压缩级数：$\log_{1.5}(32/2) \approx 7$ 级
- 每级 CSA 延迟：约 1 级门延迟
- 最终 CLA 加法：约 5 级门延迟
- 总延迟：约 $7 + 5 = 12$ 级门延迟 ≈ 120ps

这比阵列乘法器的约 0.7ns 快了近 6 倍。

### 除法器

除法是 ALU 中最慢的算术运算，通常需要多个周期完成。

#### 恢复除法（Restoring Division）

算法流程（以 4 位为例）：

```
被除数 D = 14（1110），除数 d = 3（0011）

初始化：余数 R = 0，商 Q = D
循环 4 次（n 位）：
  1. R[3:0] <<= 1, 装入 Q[3]
  2. R -= d
  3. 如果 R < 0：R += d, Q[3] = 0
  4. Q <<= 1

步骤：
R = 0000, Q = 1110
i=0: R = 0001, R-d = 1110(R<0), R = 0001, Q=1100(商0)
i=1: R = 0011, R-d = 0000(R≥0), R = 0000, Q=1000(商1)
i=2: R = 0000, R-d = 1101(R<0), R = 0000, Q=0000(商0)
i=3: R = 0001, R-d = 1110(R<0), R = 0001, Q=0000(商0)

结果：Q = 0100(4), R = 0010(2)
验证：14÷3 = 4 余 2 ✓
```

#### 非恢复除法（Non-Restoring Division）

不恢复余数，每次迭代的规则不同：

```
初始化：余数 R = 0, 商 Q = D
循环 n 次：
  如果 R ≥ 0：R = 2R - d, Q[0] = 1
  如果 R < 0：R = 2R + d, Q[0] = 0
  Q <<= 1
修正：如果 R < 0, R += d
```

非恢复除法省去了"判断恢复"的步骤，每次迭代固定一次加或减，速度更快。

#### 现代除法技术

| 方法 | 周期数（32 位） | 说明 |
|------|----------------|------|
| 恢复除法 | 32 | 每次迭代可能两次减 |
| 非恢复除法 | 32 | 每次迭代固定一次加/减 |
| SRT 除法 | ~13 | 冗余表示，一次 2 位商 |
| 高基数 SRT | ~7 | 基数 4，一次 2 位 |
| 牛顿-拉夫逊 | ~5 | 乘法替代除法，平方收敛 |
| Goldschmidt | ~5 | 乘法替代，流水线友好 |

**数值算例：牛顿-拉夫逊除法**

计算 $a / b = 1 / b \times a$，先求 $1 / b$ 的近似值：

$$
x_{i+1} = x_i \cdot (2 - b \cdot x_i)
$$

收敛速度是二次的（每次迭代有效位数翻倍）。

求 $1 / 7 \approx 0.142857$：

- 初始值 $x_0 = 0.125$（2^-3 查表）
- $x_1 = 0.125 \times (2 - 7 \times 0.125) = 0.125 \times 1.125 = 0.140625$
- $x_2 = 0.140625 \times (2 - 7 \times 0.140625) = 0.140625 \times 1.015625 \approx 0.142822$
- $x_3 = 0.142822 \times (2 - 7 \times 0.142822) \approx 0.142857$

3 次迭代即收敛到单精度精度（约 7 位有效数字）。

## 逻辑运算的硬件实现

逻辑运算使用基本门电路直接实现，没有进位链，延迟极低（1-2 级门延迟）。

```mermaid
graph TD
    subgraph Logic [逻辑运算单元]
        AND[AND &] --> MUX[MUX]
        OR[OR |] --> MUX
        XOR[XOR ^] --> MUX
        NOT[NOT ~A] --> MUX
        MUX --> R[结果]
    end
    OP[操作码] --> MUX
    A[A] --> AND
    A --> OR
    A --> XOR
    A --> NOT
    B[B] --> AND
    B --> OR
    B --> XOR
```

### 典型逻辑运算示例

**数值算例**：$A = 0x5A$（90，二进制 01011010），$B = 0x3C$（60，二进制 00111100）

| 操作 | A | B | 结果（二进制） | 结果（十六进制） | 结果（十进制） |
|------|---|---|----------------|-----------------|---------------|
| A & B | 01011010 | 00111100 | 00011000 | 0x18 | 24 |
| A \| B | 01011010 | 00111100 | 01111110 | 0x7E | 126 |
| A ^ B | 01011010 | 00111100 | 01100110 | 0x66 | 102 |
| ~A | 01011010 | — | 10100101 | 0xA5 | 165 |

### 位操作的实际应用

位操作在许多领域有高效应用：

**1. 位掩码（Bit Mask）**
```python
# 检查第 3 位是否为 1
if value & (1 << 3):
    print("第 3 位为 1")

# 设置第 3 位为 1
value |= (1 << 3)

# 清除第 3 位
value &= ~(1 << 3)
```

**2. 快速乘除 2 的幂**
```python
x * 2^k = x << k
x / 2^k = x >> k   (无符号)
x // 2^k = x >>> k  (有符号，算术右移)

# 数值例：7 * 8 = 7 << 3 = 56
# 数值例：100 / 4 = 100 >> 2 = 25
```

**3. 异或交换（无需临时变量）**
```python
# 交换 a 和 b
a ^= b  # a = a ^ b
b ^= a  # b = b ^ (a ^ b) = a
a ^= b  # a = (a ^ b) ^ a = b
```

**4. 奇偶校验**
```python
# 检测奇偶性
parity = 0
while x:
    parity ^= 1
    x &= x - 1  # 清除最低位的 1

# 或者使用硬件支持的 POPCNT 指令
parity = POPCNT(x) & 1
```

## 标志位与状态寄存器

标志位是 ALU 输出的状态信号，存储在 CPU 的**状态寄存器**（Status Register）或称**标志寄存器**（Flag Register）中，供条件分支指令判断使用。

### 主要标志位

| 标志 | 符号 | 生成条件 | 示例（4 位） |
|------|------|---------|-------------|
| 零标志 | ZF (Zero) | 结果为全 0 | $4 - 4$: 0000 → ZF=1 |
| 符号标志 | SF (Sign) | 结果最高位为 1 | $-3$: 1101 → SF=1 |
| 进位标志 | CF (Carry) | 无符号溢出 | $9+8=17_{10}$: 10001 → CF=1 |
| 溢出标志 | OF (Overflow) | 有符号溢出 | $7+1=8_{10}$: 1000(4位) → OF=1 |
| 辅助进位 | AF (Aux) | 低 4 位进位 | BCD 运算用 |
| 奇偶标志 | PF (Parity) | 结果中 1 的个数 |
| 中断标志 | IF (Interrupt) | 中断使能（非 ALU 产生） |

### 标志位的生成逻辑

**零标志**：
```
ZF = NOR(结果位[n-1:0])
```

**符号标志**：
```
SF = 结果[n-1]  // 直接取最高位
```

**进位标志**（加法）：
```
CF = C_out[n-1]  // 最高位进位
```

**溢出标志**：
```
OF = C_out[n-1] XOR C_out[n-2]
```
或等价地：
```
OF = (A[n-1] XOR 结果[n-1]) AND (B[n-1] == A[n-1])
```
即：两个同号数相加得到异号结果时发生溢出。

### 数值算例：标志位分析

以 4 位有符号数（范围 -8~7）为例：

**情况 1：无溢出加法** $3 + 2 = 5$

```
  0011 (3)
+ 0010 (2)
------
  0101 (5)
```
SF=0（正数），ZF=0，CF=0（无进位），OF=0

**情况 2：有符号溢出** $7 + 1 = 8 \rightarrow -8$（4 位截断）

```
  0111 (7)
+ 0001 (1)
------
  1000 (-8, 错误)
```
SF=1，ZF=0，CF=0（最高位 C_out=0），OF=1（C_out[3]=0, C_out[2]=1, 异或=1）

**情况 3：无符号溢出** $12 + 5 = 17$

```
  1100 (12，无符号)
+ 0101 (5)
------
 10001 (17，但 4 位结果是 0001)
```
SF=0，ZF=0，CF=1（最高位有进位），OF=C_out[3] XOR C_out[2] = 1 XOR 1 = 0（有符号计算正确：-4+5=1）

### 标志位的典型用途

```assembly
; x86 汇编示例：条件分支
CMP EAX, EBX    ; 执行 EAX - EBX，设置标志位
JE equal_label   ; ZF=1 时跳转（EAX == EBX）
JG greater_label ; ZF=0 且 SF=OF 时跳转（EAX > EBX，有符号）
JA above_label   ; CF=0 且 ZF=0 时跳转（EAX > EBX，无符号）
```

## ALU 的完整设计

### 4 位 ALU 设计示例（类似 74181）

经典的 74181 是 4 位 ALU 芯片，支持 16 种算术运算和 16 种逻辑运算。



![经典 74181 ALU 芯片——4位 ALU 的里程碑设计](../../assets/9027102d-a19b-4e6e-9fb9-24e5c6fda4d0.jpg)

*上图：74181 是第一款广泛使用的 4 位 ALU 芯片，支持 16 种算术运算和 16 种逻辑运算*

```mermaid
graph TD
    subgraph ALU_74181 [74181 ALU 内部结构]
        MUX0[功能选择 MUX]
        ADD_SUB[加/减逻辑]
        LOGIC[逻辑运算]
        SHIFT[移位器]
        COMP[比较器]
        FLAG[标志生成]
    end
    A[A[3:0]] --> ALU_74181
    B[B[3:0]] --> ALU_74181
    S[S[3:0] 选择] --> ALU_74181
    M[M 模式控制] --> ALU_74181
    CN[C_in 进位入] --> ALU_74181
    ALU_74181 --> F[F[3:0] 结果]
    ALU_74181 --> CN4[C_out 进位出]
    ALU_74181 --> G[G 进位产生]
    ALU_74181 --> P[P 进位传播]
    ALU_74181 --> EQ[A=B 相等]
```

**74181 的典型操作**（S 选择、M 模式控制）：

| S[3:0] | M=0（算术模式，C_in=1 时） | M=1（逻辑模式） |
|--------|--------------------------|---------------|
| 0000 | F = A（传送 A） | F = ~A |
| 0001 | F = A + 1 | F = ~(A \| B) |
| 0010 | F = A + B | F = ~A & B |
| 0011 | F = A + B + 1 | F = 0 |
| 0101 | F = A + ~B | F = ~(A & B) |
| 0110 | F = A - B - 1 | F = A ^ B |
| 0111 | F = A - B | F = A & ~B |
| 1000 | F = A + A | F = ~A \| B |
| 1010 | F = A \| B + A | F = B |
| 1100 | F = A + A | F = A |
| 1111 | F = A - 1 | F = A \| ~B |

### 32 位 ALU 架构

现代 32 位 ALU 通常由 8 个 4 位 ALU 块级联（或 4 个 8 位块），并使用 CLA 组间进位逻辑：

```mermaid
graph TD
    subgraph ALU32 [32 位 ALU]
        subgraph Block0 [4 位 ALU 块 0]
            ALU0[位 0-3]
        end
        subgraph Block1 [4 位 ALU 块 1]
            ALU1[位 4-7]
        end
        subgraph Block2 [...]
            ALU2[位 28-31]
        end
        CLA[组间 CLA 逻辑]
    end
    ALU0 --> CLA
    ALU1 --> CLA
    ALU2 --> CLA
    CLA -->|组进位| ALU1
    CLA -->|组进位| ALU2
    F0[F[3:0]] --> ALU0
    F1[F[7:4]] --> ALU1
    F31[F[31:28]] --> ALU2
```

关键路径分析：

- P/G 生成：1 级
- 4 位 CLA 组内：2 级
- 8 个组间 CLA：$\log_2 8 = 3$ 级
- 最终和生成：1 级
- 总延迟：约 7 级门延迟 ≈ 70ps（7nm）

## 现代 CPU 中的 ALU

### 超标量多 ALU

现代处理器通常包含多个 ALU，可在单个周期内执行多条指令：

```mermaid
graph TD
    subgraph CPU_Core [CPU 核心]
        DEC[译码器]
        RS[保留站/发射队列]
        ALU0[ALU 0 - 整数 ALU]
        ALU1[ALU 1 - 整数 ALU]
        ALU2[ALU 2 - 分支 ALU]
        ALU3[ALU 3 - 简单 ALU]
        SIMD[SIMD ALU / Vector]
        FP[FPU 浮点单元]
        AGU[AGU 地址生成]
    end
    DEC --> RS
    RS --> ALU0
    RS --> ALU1
    RS --> ALU2
    RS --> ALU3
    RS --> SIMD
    RS --> FP
    RS --> AGU
```

### Intel/AMD 处理器中的 ALU 配置

| 处理器 | ALU 数量 | 特殊功能 | 工艺 |
|--------|---------|---------|------|
| Intel Core i9-13900K (Raptor Cove) | 6 整数 ALU | 3 个执行端口 | Intel 7 |
| AMD Ryzen 9 7950X (Zen 4) | 4 整数 ALU | 4 个 256 位执行端口 | TSMC 5nm |
| Apple M2 (Avalanche) | 4 整数 ALU | 6 个执行端口 | TSMC 5nm |
| ARM Cortex-X3 | 4 整数 ALU | 3 个算术端口 | TSMC N4 |
| IBM Power10 | 4 定点单元 | 2 个加载/存储 | Samsung 7nm |
| Intel Xeon Sapphire Rapids | 4 整数 ALU | 2 个 FMA 端口 | Intel 7 |

### 各个 ALU 的分工

不同 ALU 处理不同类型的指令：

| ALU 类型 | 处理指令 | 延迟（周期） | 说明 |
|---------|---------|------------|------|
| 简单 ALU（Int 0/1） | 加/减/逻辑/移位 | 1 | 快速整数运算 |
| 复杂 ALU（Int 2） | 乘/除 | 3-8 | 需要多周期 |
| 分支 ALU | 条件码计算 | 1 | 分支预测用 |
| 地址生成（AGU） | 地址计算 | 1 | 加载/存储地址 |
| SIMD ALU | 向量运算 | 1-5 | SSE/AVX/NEON |
| 浮点（FPU） | 浮点运算 | 3-15 | 独立流水线 |

### 执行端口与发射宽度

```mermaid
graph LR
    subgraph Port_0 [Port 0]
        ALU0[ALU 0]
        VEC[Vector ALU]
    end
    subgraph Port_1 [Port 1]
        ALU1[ALU 1]
        FP[FPU]
    end
    subgraph Port_2 [Port 2]
        AGU0[AGU 0 - Load]
    end
    subgraph Port_3 [Port 3]
        AGU1[AGU 1 - Load]
    end
    subgraph Port_4 [Port 4]
        AGU2[AGU 2 - Store]
    end
    subgraph Port_5 [Port 5]
        ALU2[ALU 2]
        JMP[Branch]
    end
    RS[保留站] -->|6 条/周期| Port_0
    RS --> Port_1
    RS --> Port_2
    RS --> Port_3
    RS --> Port_4
    RS --> Port_5
```

### 延迟与吞吐量

典型 Intel Core 架构的 ALU 指令延迟：

| 指令 | 延迟（周期） | 吞吐量（/周期） | 执行端口 |
|------|------------|----------------|---------|
| ADD/SUB | 1 | 3 | 0, 1, 5 |
| AND/OR/XOR | 1 | 3 | 0, 1, 5 |
| SHL/SHR | 1 | 2 | 0, 5 |
| IMUL | 3 | 1 | 1 |
| IDIV | 9-12 | 1 | 0 |
| POPCNT | 1 | 1 | 1 |
| LZCNT | 1 | 1 | 1 |

**吞吐量计算示例**：

一个 ALU-heavy 的代码片段：
```python
# 循环 100 万次，每次 4 次 ADD + 3 次 LOGIC
for i in range(1000000):
    a = b + c      # ADD
    d = e & f      # AND
    g = h | i      # OR
    j = k ^ l      # XOR
    m = n - o      # SUB
    p = q + r      # ADD
    s = t << 2     # SHL
```

在不考虑数据依赖和缓存缺失的理想情况下：
- 每个周期可发射 3 条整数 ALU 指令（3 个 ALU 端口可用）
- 7 条指令需要约 2.33 个周期
- 100 万次迭代约 233 万个周期
- 在 5GHz 下：$233 \times 10^4 / 5 \times 10^9 \approx 0.47\text{ms}$

实际中由于数据依赖、重排序等原因，延迟通常会增加到 2-3 倍。

## 特殊 ALU 技术

### 标志位条件执行

ARM 处理器支持**条件执行**（Conditional Execution），每条指令都可以根据 ALU 标志位决定是否执行：

```assembly
; ARM 条件执行示例
CMP r0, #10     ; 比较 r0 与 10
ADDGT r1, r2, #5  ; 如果 r0 > 10（GT=Z=0, N=V），则 r1 = r2 + 5
SUBLE r1, r2, #5  ; 如果 r0 <= 10，则 r1 = r2 - 5
```

这避免了分支，减少了分支预测失败的开销。

### 饱和运算（Saturation Arithmetic）

饱和运算在结果溢出时取最大值或最小值，而不是回绕。常用于 DSP 和多媒体处理：

```python
# 饱和加法示例（8 位无符号）
def saturating_add(a, b):
    result = a + b
    if result > 255:  # 无符号 8 位最大值
        return 255
    return result

# 例：200 + 100 = 255（而不是 44）
# 普通回绕：200 + 100 = 300 mod 256 = 44（错误）
# 饱和加法：200 + 100 = 255（正确截断）

# 饱和加法的硬件实现
# 如果 OF=1（有符号溢出），结果取最大值/最小值
```

x86 的 MMX/SSE 指令集提供了饱和算术指令：`PADDSB`（8 位有符号饱和加）、`PADDUSB`（8 位无符号饱和加）。

### 乘累加（MAC）

乘累加是现代 DSP 和 AI 加速的核心操作：

$$
\text{ACC} \leftarrow \text{ACC} + A \times B
```

```mermaid
graph TD
    A[A] --> MUL[乘法器]
    B[B] --> MUL
    MUL --> ADD[加法器]
    ACC[累加器寄存器] --> ADD
    ADD --> ACC
```

**数值算例**：向量点积

$$
\mathbf{x} = [1, 2, 3, 4], \quad \mathbf{y} = [5, 6, 7, 8]
$$

$$
\mathbf{x} \cdot \mathbf{y} = 1 \times 5 + 2 \times 6 + 3 \times 7 + 4 \times 8 = 5 + 12 + 21 + 32 = 70
$$

在单个 MAC 单元上：
- 周期 1：1 × 5 = 5，ACC = 5
- 周期 2：2 × 6 = 12，ACC = 5 + 12 = 17
- 周期 3：3 × 7 = 21，ACC = 17 + 21 = 38
- 周期 4：4 × 8 = 32，ACC = 38 + 32 = 70

### 向量/SIMD ALU

现代处理器支持 SIMD（单指令多数据）操作，一个 ALU 可以同时处理多个数据元素：

```mermaid
graph TD
    subgraph SIMD_ALU [128 位 SIMD ALU]
        ALU0[16 位 ALU 0]
        ALU1[16 位 ALU 1]
        ALU2[16 位 ALU 2]
        ALU3[16 位 ALU 3]
        ALU4[16 位 ALU 4]
        ALU5[16 位 ALU 5]
        ALU6[16 位 ALU 6]
        ALU7[16 位 ALU 7]
    end
    VEC_A[128 位向量 A] --> SIMD_ALU
    VEC_B[128 位向量 B] --> SIMD_ALU
    ALU0 --> R0[R0]
    ALU1 --> R1[R1]
    ALU7 --> R7[R7]

```

**性能收益**：

标量处理 8 个 16 位整数加法：

```assembly
; x86 标量
ADD r0, a0, b0
ADD r1, a1, b1
ADD r2, a2, b2
; ... 共 8 条指令
```

SIMD 一次完成：

```assembly
; x86 SSE2 向量
MOVDQA xmm0, [a_array]  ; 加载 8 个 16 位值
MOVDQA xmm1, [b_array]
PADDW  xmm0, xmm1       ; 一次完成 8 个 16 位加法
MOVDQA [result], xmm0
```

SIMD 版本只需 4 条指令（2 次加载 + 1 次运算 + 1 次存储），而标量需要至少 10 条，加速比约 2.5 倍（不考虑取指带宽）。

## ALU 的性能指标与优化

### 关键参数

| 参数 | 说明 | 典型值（5nm，32 位） |
|------|------|---------------------|
| 延迟（Latency） | 单次运算时间 | 50-100ps |
| 吞吐量（Throughput） | 每秒操作数 | 10-20 GOPS |
| 面积 | 硅片面积 | 500-2000 $\mu$m² |
| 功耗 | 每操作能耗 | 10-50 fJ |
| 最高频率 | 最大时钟频率 | 5-10 GHz |

### 优化技术

**1. 逻辑优化**

| 技术 | 效果 | 原理 |
|------|------|------|
| 布尔代数简化 | 减少门数 | $A + A \cdot B = A$ |
| 资源共享 | 减少面积 | 加法和减法共享加法器 |
| 操作合并 | 减少延迟 | $A \oplus \bar{B}$ 代替 NOT + XOR |
| 技术映射 | 匹配目标库 | 使用 3 输入 NAND 代替 2 输入 |

**2. 电路级优化**

- **多米诺逻辑**（Domino Logic）：比静态 CMOS 快 1.5-2 倍，但功耗高
- **传输门逻辑**（Pass Transistor Logic）：面积小，适合 XOR/MUX
- **差分逻辑**（Differential Logic）：抗噪声好，适合 CLA
- **电压缩放**（Voltage Scaling）：降低电压减少功耗，但增加延迟

**3. 微架构优化**

- **操作数转发**（Operand Bypass）：ALU 结果直接转发给下一个 ALU，无需写回寄存器
- **流水线化**：将 ALU 拆分为多个流水级，提高吞吐量
- **多版本 ALU**：不同延迟版本的 ALU 用于不同功耗场景
- **可配置位宽**：低功耗模式使用窄 ALU

### 功耗分析

CMOS 电路的动态功耗：

$$
P_{\text{dynamic}} = \alpha \cdot C_L \cdot V_{DD}^2 \cdot f
$$

其中 $\alpha$ 是开关活动因子，$C_L$ 是负载电容，$V_{DD}$ 是供电电压，$f$ 是频率。

**数值算例**：32 位 ALU 的功耗估算

```
动态功耗
C_L = 0.2pF（32 位 ALU 总负载电容）
V_DD = 0.9V（5nm 工艺典型值）
f = 4GHz
α = 0.3（ALU 平均开关因子）

P_dyn = 0.3 × 0.2pF × 0.81 × 4GHz
      = 0.3 × 0.2 × 10^-12 × 0.81 × 4 × 10^9
      = 0.194mW

漏电功耗（5nm 工艺）
P_leak ≈ 0.05mW（估算）

总功耗 ≈ 0.244mW
```

CPU 通常有 4-6 个 ALU，所以 ALU 子系统总功耗约 1-1.5mW，约占 CPU 核心功耗（约 5-10W 的 1%-2%）。

## ALU 在现代处理器中的演进趋势

### 更宽的 ALU

| 时期 | 典型位宽 | 代表处理器 |
|------|---------|-----------|
| 1970s | 4 位 | Intel 4004 |
| 1980s | 16 位 | Intel 8086, 80286 |
| 1990s | 32 位 | Pentium, PowerPC |
| 2000s | 64 位整数 + 128 位 SIMD | Core 2, K8 |
| 2010s | 64 位 + 256 位 SIMD | Haswell, Zen |
| 2020s | 64 位 + 512 位 SIMD + 矩阵 | Sapphire Rapids, Zen 4 |

### 专用加速单元

现代处理器趋向于集成专用计算单元，而非通用 ALU：

```mermaid
graph TD
    subgraph Modern_CPU [现代 CPU Core]
        INT[整数 ALU x 4-6]
        FP[FPU x 0-2]
        SIMD[SIMD / Vector x 1-4]
        MATRIX[Matrix / Tensor x 0-2]
        CRYPTO[Crypto / AES]
        CRC[CRC / Hash]
    end
```

| 加速单元 | 操作 | 代表指令集 | 是否存在通用 ALU |
|---------|------|-----------|----------------|
| AES 引擎 | AES 加密/解密 | AES-NI | 否，专用硬件 |
| SHA 引擎 | SHA-1/256/512 | SHA-NI | 否，专用硬件 |
| CRC 引擎 | CRC-32C | CRC32 | 否，专用硬件 |
| Galois Field | GF(2^p) 乘法 | PCLMULQDQ | 否，专用硬件 |
| 矩阵引擎 | 矩阵乘 | AMX/TILE | 否，专用硬件 |
| 浮点加速 | 浮点运算 | AVX-512 | FPU 独立于整数 ALU |

### AI/ML 对 ALU 的影响

AI 推理工作负载对 ALU 提出了新的要求：

1. **低精度计算**：FP16、BF16、INT8、INT4 精度需求增加
2. **矩阵运算**：传统 ALU 不支持，需要专门的矩阵乘法单元
3. **稀疏计算**：需要跳过零值元素的 ALU
4. **近似计算**：允许精度损失以换取功耗和速度

```python
# AI 推理中的典型精度需求
# FP32: 训练用
# FP16/BF16: 推理用，精度损失 < 1%
# INT8: 推理用，精度损失 1-3%
# INT4: 推理用，精度损失 3-8%

# INT8 矩阵乘对比 FP32
# 吞吐量比：4 倍（因为同样硬件可处理更多元素）
# 功耗比：约 10 倍（更窄的数据通路）
# 精度损失：约 1-2%（对于训练后的网络）
```

## 实际应用场景

### 场景 1：排序算法的 ALU 指令分析

快速排序（Quicksort）对 100 万个整数的 ALU 指令使用：

```python
import random

# 模拟快速排序的指令混合
def quicksort_ops(n=1000000):
    comparisons = n * np.log2(n)  # 约 2000 万次
    swaps = comparisons * 0.25    # 约 500 万次
    return {
        'comparisons (CMP)': int(comparisons),
        'swaps (MOV)': int(swaps),
        'index add': int(n * np.log2(n) * 3),
        'index shift': int(n * np.log2(n) * 0.5),
    }

ops = quicksort_ops()
print("快速排序 100 万整数 ALU 指令分布：")
for k, v in ops.items():
    print(f"  {k}: {v:,} 次")
```

在 5GHz CPU 上，假设 IPC=2（每次周期 2 条指令）：

- 总指令：约 5,000 万
- 耗时：5,000 万 / (5×10^9 × 2) ≈ 5ms

### 场景 2：图像处理中的 ALU 使用

对 4K 图像（3840×2160）应用高斯模糊的 ALU 操作：

```
像素数：3840 × 2160 ≈ 830 万
每个像素的乘加操作：5×5 卷积核 = 25 次 MAC
每次 MAC：1 次乘法 + 1 次加法
总 ALU 操作：830 万 × 25 × 2 = 4.15 亿次

SIMD 加速（使用 256 位 AVX2，一次处理 8 个 32 位浮点数）：
SIMD 操作数：4.15 亿 / 8 ≈ 5200 万次
耗时（5GHz, IPC=2）：5200 万 / 100 亿 ≈ 0.52ms
```

### 场景 3：加密中的 ALU 使用

AES-256 加密 1GB 数据：

```
每个 16 字节块：14 轮 × 每轮约 50 个 ALU 操作 = 700 次
总块数：1GB / 16B = 6700 万
总 ALU 操作：6700 万 × 700 ≈ 470 亿次

AES-NI 硬件加速：
每个块：约 7 条 AES 指令
总指令：6700 万 × 7 = 4.7 亿条
耗时（5GHz, IPC=2）：4.7 亿 / 100 亿 ≈ 4.7ms

对比纯软件 ALU 实现：
耗时：约 500-1000ms（普通整数 ALU 实现 AES 很慢）
加速比：100-200 倍（专用硬件 vs 通用 ALU）
```

## 总结

| 方面 | 要点 |
|------|------|
| 核心功能 | 算术（加减乘除）+ 逻辑（与或非异或）+ 移位 + 比较 |
| 基础构建 | 全加器是最基本单元，多位加法通过级联实现 |
| 性能优化 | CLA/Wallace Tree 等并行设计大幅缩短关键路径 |
| 标志位 | ZF/SF/CF/OF 为条件分支提供状态信息 |
| 现代实现 | 多 ALU 超标量设计，每个周期可执行 3-6 条指令 |
| 专用趋势 | SIMD/矩阵/加密等专用单元补充通用 ALU 的不足 |
| 经典芯片 | 74181 是 4 位 ALU 的经典设计，至今仍有教育价值 |
| 设计权衡 | 速度 vs 面积 vs 功耗的三角关系决定 ALU 架构的选择 |

现代处理器的 ALU 已从简单的运算单元演变为包含多种专用加速器的复杂子系统。理解 ALU 的原理，不仅有助于 CPU 微架构设计，也对优化代码性能——特别是在编译器优化、SIMD 向量化和低精度计算方面——具有重要意义。

## 参见

- [数字逻辑](/zh/hardware/fundamentals/digital-logic) — 组合逻辑与时序逻辑基础
- [控制器](/zh/hardware/fundamentals/control-unit) — 指令译码与 CPU 控制
- [CPU 微架构](/zh/hardware/architecture/microarchitecture) — 流水线与执行单元
- [流水线与冒险](/zh/hardware/fundamentals/pipeline) — 数据冒险与转发
- [CPU 性能指标](/zh/hardware/cpu/performance) — IPC 与吞吐量分析

