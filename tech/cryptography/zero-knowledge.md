---
title: "零知识证明"
path: "tech/cryptography/zero-knowledge"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:57.412Z"
---
# 零知识证明

零知识证明（Zero-Knowledge Proof，ZKP）是一种密码学协议，允许证明者（Prover）向验证者（Verifier）证明某个陈述为真，而不泄露该陈述之外的任何额外信息。这一概念由 Goldwasser、Micali 和 Rackoff 在 1985 年的开创性论文中首次提出，此后成为密码学最活跃的研究方向之一。zk-SNARKs、zk-STARKs 和 Bulletproofs 等具体构造在区块链隐私保护、可验证计算和身份验证等领域展现出巨大潜力，是密码学前沿研究的热点。

## 核心概念

### 零知识证明的三要素

一个零知识证明协议必须满足以下三个性质：

| 性质 | 定义 | 类比 |
|------|------|------|
| **完备性（Completeness）** | 如果陈述为真，诚实的证明者总能说服诚实的验证者 | 说实话的人总能证明自己说的是真话 |
| **可靠性（Soundness）** | 如果陈述为假，不诚实的证明者几乎不可能欺骗诚实的验证者 | 撒谎的人几乎不可能让人信服 |
| **零知识性（Zero-Knowledge）** | 验证者除了"陈述为真"外学不到任何其他信息 | 验证者只知道结论，不知道任何中间信息 |

### 交互式与非交互式

零知识证明分为两大类：

| 类型 | 特点 | 代表方案 |
|------|------|---------|
| **交互式（Interactive）** | 证明者和验证者之间需要多轮通信 | 经典图同构证明、Sigma 协议 |
| **非交互式（Non-Interactive）** | 证明者可生成单个证明，任何验证者都可独立验证 | zk-SNARKs、zk-STARKs、Bulletproofs |

非交互式零知识证明（NIZK）通过 **Fiat-Shamir 变换** 将交互式协议转为非交互式：用哈希函数模拟验证者的随机挑战，使得证明者可以自己生成完整证明。

### 具体案例：阿里巴巴洞穴

> 一个经典类比帮助理解零知识证明的本质。

假设有一个环形洞穴，有 A、B 两个入口，内部有一条秘密通道连接两者，只有知道咒语的人才能穿过。证明者 Peggy 想向验证者 Victor 证明她知道咒语，但不想泄露咒语内容：

1. Peggy 从 A 或 B 随机进入洞穴，Victor 看不到她走哪边
2. Victor 随机喊出 "从 A 出来！" 或 "从 B 出来！"
3. 如果 Peggy 知道咒语，她总能从指定出口出来（穿过秘密通道或原路返回）
4. 如果 Peggy 不知道咒语，她有 50% 概率碰巧蒙对

重复 20 次后，Peggy 蒙对的概率为 $0.5^{20} \approx 0.000001$，Victor 可以确信她知道咒语，但对秘密通道位置一无所知。

**数学意义：** 完备性——诚实的 Peggy 总能通过验证。可靠性——骗子只能以指数级小的概率蒙混过关。零知识——Victor 只听到出口指令和结果，对咒语一无所知。

## 代数基础

零知识证明依赖深层的代数与计算复杂性理论。以下基础概念对理解后续构造至关重要。

### 椭圆曲线配对

zk-SNARKs 的技术基础之一是椭圆曲线上的**双线性配对**（Bilinear Pairing）。设 $G_1$、$G_2$、$G_T$ 是三个循环群（阶为素数 $p$），双线性映射定义为：

$$
e: G_1 \times G_2 \to G_T
$$

满足以下性质：

- **双线性（Bilinearity）**：对任意 $a, b \in \mathbb{Z}_p$，有 $e(a \cdot g_1, b \cdot g_2) = e(g_1, g_2)^{ab}$
- **非退化性（Non-Degeneracy）**：$e(g_1, g_2) \neq 1$
- **可计算性**：存在高效算法计算 $e$

**数值示例：** 假设使用 BLS12-381 曲线（广泛用于区块链 ZKP），$p \approx 2^{381}$。取 $a=3, b=7$，则 $e(3g_1, 7g_2) = e(g_1, g_2)^{21}$。验证者不需要知道 $a$ 和 $b$，通过检查配对关系即可确认约束成立。

### 多项式承诺

多项式承诺允许证明者承诺一个多项式 $f(x)$，随后在任意点 $z$ 打开承诺，证明 $f(z) = y$ 而不泄露多项式本身。

给定阶为 $d$ 的多项式 $f(x) = \sum_{i=0}^{d} a_i x^i$，承诺值为 $C = \sum_{i=0}^{d} a_i \cdot g_i$，其中 $g_i$ 是群中的公共参考串。

证明的关键在于验证以下等式：

$$
f(z) - y = (x - z) \cdot q(x)
$$

其中 $q(x)$ 是商多项式。验证者通过配对检查确认存在这样的 $q(x)$。

## zk-SNARKs

zk-SNARKs（Zero-Knowledge Succinct Non-Interactive Arguments of Knowledge）是应用最广泛的零知识证明系统。

### 核心特性

| 特征 | 含义 | 量化指标 |
|------|------|---------|
| **简洁性（Succinct）** | 证明体积小，验证速度快 | 通常 < 1KB，验证时间 < 10ms |
| **非交互性** | 单轮消息即可完成证明 | 无通信开销 |
| **论证** | 仅计算可靠性（非统计可靠性） | 仍具有抗量子攻击风险 |

### 工作原理

zk-SNARKs 的工作流程分为三个阶段：

```
┌──────────────────────────────────────────────────────────────────┐
│                      zk-SNARKs 工作流程                          │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. 问题 → 算术电路 → R1CS → QAP                               │
│     (程序)    (门电路)  (约束)  (多项式)                          │
│         ↓         ↓        ↓        ↓                            │
│  "Alice知道x²=16" → 乘法门 → 约束矩阵 → 多项式组合               │
│                                                                  │
│  2. 可信设置（Trusted Setup）                                     │
│     生成 proving key 和 verification key                          │
│     (CRS: Common Reference String)                                │
│                                                                  │
│  3. 证明生成与验证                                                 │
│     证明者: Prove(C, w, x) → π                                   │
│     验证者: Verify(VK, x, π) → 0/1                               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

#### 具体示例：证明知道某个数 $x$ 满足 $x^2 = 16$

**步骤 1：转换为 R1CS 约束**

算术电路只有一个乘法门：$x \cdot x = 16$。

R1CS 形式：$A \cdot s \circ B \cdot s = C \cdot s$

其中 $s = (1, x, 16, out)$（见证向量）。

约束表示：$[0, 1, 0, 0] \cdot s \circ [0, 1, 0, 0] \cdot s = [0, 0, 0, 1] \cdot s$
即：$x \cdot x = out$，且 $out - 16 = 0$。

**步骤 2：可信设置**

生成公共参考串，包含用于编码约束的椭圆曲线点。以 BLS12-381 曲线为例，设置过程需销毁有毒废料（toxic waste），防止伪造证明。

**步骤 3：证明生成**

假设 $x = 4$（私密输入）：
- 证明者计算多项式 $p(x)$，在 $x=4$ 处满足所有约束
- 使用 QAP（Quadratic Arithmetic Program）将约束编码为多项式等式
- 生成证明 $\pi$，包含三个群元素（约 192 字节）

**步骤 4：验证**

验证者使用 verification key 检查配对等式：
$e(\pi_A, \pi_B) = e(\pi_C, g_2)$

如果等式成立，验证通过，确信证明者知道 $x=4$ 使得 $x^2=16$。

### 性能对比

| 指标 | Groth16 | PLONK | Marlin |
|------|---------|-------|--------|
| 证明大小 | 192 B | ~2 KB | ~2 KB |
| 验证时间 | ~3 ms | ~5 ms | ~6 ms |
| 是否需要可信设置 | 每个电路一次 | 通用一次性 | 通用一次性 |
| 设置可信度 | 需摧毁有毒废料 | 需摧毁有毒废料 | 需摧毁有毒废料 |
| 证明生成时间（1M 约束） | ~10s | ~30s | ~35s |

**数据来源：** 以上为基于 Bellman 和 Arkworks 库在 4 核 Intel Xeon 上的实测近似值。

### 可信设置与毒废料问题

Groth16 协议要求为每个算术电路进行可信设置。在设置过程中，参数生成者必须销毁随机种子（称为"有毒废料"），否则任何人可用它伪造证明。

**真实案例：**
- 2018 年，Zcash 的 Sapling 升级采用了多方计算仪式（Powers of Tau），87 位参与者共同生成参数，只要至少有一位诚实地销毁了其部分随机数，系统就是安全的
- 2020 年，Filecoin 也完成了类似的仪式

PLONK 的通用可信设置只需进行一次，可用于任意电路，大大降低了安全风险。

## zk-STARKs

zk-STARKs（Zero-Knowledge Scalable Transparent Arguments of Knowledge）由 Eli Ben-Sasson 等人于 2018 年提出，旨在解决 zk-SNARKs 的两个主要问题：可信设置和量子攻击风险。

### 核心优势

| 特性 | zk-SNARKs | zk-STARKs |
|------|-----------|-----------|
| 可信设置 | 需要（Groth16） | **无需** |
| 证明大小 | ~192 B | 45-200 KB |
| 验证时间 | ~3 ms | ~10-50 ms |
| 证明生成时间 | 快 | **慢（约 10x）** |
| 抗量子 | **否**（依赖椭圆曲线） | **是**（仅使用哈希） |
| 透明度 | 依赖设置仪式 | **完全透明** |

### 核心思想：算术化 + IOP + 哈希

zk-STARKs 不依赖椭圆曲线配对，而是使用哈希函数和交互式预言机证明（IOP）：

```
原始计算 → 执行迹 → 多项式插值 → 低度测试 → 哈希承诺 → 开放证明
```

**具体流程：**

1. **算术化（Arithmetization）**：将计算转化为执行迹（Execution Trace）

**举例：** 证明已知 Fibonacci 数列第 1000 项 $F_{1000}$。执行迹为：

| 步骤 | $a_i$ | $b_i$ |
|------|-------|-------|
| 0 | 1 | 1 |
| 1 | 1 | 2 |
| 2 | 2 | 3 |
| 3 | 3 | 5 |
| ... | ... | ... |
| 999 | $F_{999}$ | $F_{1000}$ |

约束：$a_{i+1} = b_i,\ b_{i+1} = a_i + b_i$

2. **多项式承诺**：通过 Merkle 树对执行迹进行承诺，每个叶节点是迹数据。
3. **FRI 低度测试**：验证多项式确实是低度的，从而证明所有约束成立。

### FRI 协议原理

FRI（Fast Reed-Solomon Interactive Oracle Proof of Proximity）是 zk-STARKs 的核心组件。

假设有一个长度为 $n = 2^k$ 的函数 $f: \{0,1\}^k \to \mathbb{F}$。FRI 验证 $f$ 是否与某个度数 $< d$ 的多项式足够接近：

1. **承诺**：证明者对 $f$ 的值做 Merkle 承诺
2. **折叠**：构建 $f_0(x) = f(x)$，然后递归折叠：
   $$
   f_{i+1}(x) = \frac{f_i(x) + f_i(-x)}{2} + \alpha_i \cdot \frac{f_i(x) - f_i(-x)}{2x}
   $$
   每次折叠将多项式度数减半
3. **查询**：验证者抽查少量路径并验证递归关系

**数值示例：** 对于 $n=1024$ 行的执行迹，低度测试需要约 $\log_2(1024) = 10$ 轮折叠，每轮抽查约 3-5 个路径。这意味着验证者只需检查约 50 个 Merkle 路径，而非全部 1024 行。

### 性能分析

| 约束数量 | STARK 证明大小 | 证明时间 | 验证时间 |
|----------|---------------|----------|---------|
| $2^{10}$ | ~50 KB | ~1s | ~10ms |
| $2^{15}$ | ~100 KB | ~10s | ~25ms |
| $2^{20}$ | ~200 KB | ~3 min | ~50ms |

zk-STARKs 的主要瓶颈是证明生成时间，但验证时间随计算规模增长缓慢（对数级别），使其适合大型计算的公开验证场景。

## Bulletproofs

Bulletproofs 由斯坦福大学 Benedikt Bünz 等人于 2017 年提出，特点是不需要可信设置，且证明大小在 $O(\log n)$ 级别。

### 核心特点

| 特性 | 说明 |
|------|------|
| **无需可信设置** | 仅需公共随机串 |
| **证明大小** | $O(\log n)$，其中 $n$ 是约束数量 |
| **验证时间** | $O(n)$ |
| **主要用途** | 范围证明（Range Proofs）、机密交易 |

### 范围证明示例

Bulletproofs 最著名的应用是**范围证明**：证明某个值 $v$ 落在 $[0, 2^n)$ 范围内，而不泄露 $v$ 的具体值。

**应用场景：** 在机密交易中，交易金额被加密为 $C = g^v h^r$（Pedersen 承诺），验证者需要确信 $v \geq 0$ 且 $v \leq \text{total\_supply}$，否则可能产生凭空增发。

证明过程：
1. 将 $v$ 按位分解：$v = \sum_{i=0}^{n-1} a_i \cdot 2^i$，其中 $a_i \in \{0, 1\}$
2. 承诺每个 $a_i$
3. 使用内积论证（Inner Product Argument）证明所有 $a_i \cdot (a_i - 1) = 0$（确保是二进制位）
4. 验证 $\sum a_i \cdot 2^i = v$

**性能对比：**

| 范围 | Bulletproofs 证明大小 | 传统方法（环签名）大小 |
|-----|----------------------|---------------------|
| 0-2^32 | ~1.3 KB | ~33 KB |
| 0-2^64 | ~1.5 KB | ~65 KB |

Bulletproofs 在 Monero 等隐私币中取代了原来的 Borromean 环签名，将机密交易的证明体积从 8 KB+ 降低到约 1.3 KB。

### 主要方案对比总结

| 方案 | 证明大小 | 验证时间 | 设置要求 | 抗量子 | 关键应用 |
|------|---------|---------|---------|--------|---------|
| Groth16 | 192 B | ~3 ms | 每电路可信设置 | 否 | Zcash、Filecoin |
| PLONK | ~2 KB | ~5 ms | 通用设置 | 否 | Aztec、zkSync |
| zk-STARKs | 50-200 KB | ~10-50 ms | 无需 | 是 | StarkNet、zkBridge |
| Bulletproofs | 1.3-1.5 KB | ~2-10 ms | 无需 | 否 | Monero、Mimblewimble |

## 应用场景

### 区块链隐私保护

零知识证明在加密货币中最成熟的应用是隐私交易。

**Zcash：** 使用 Groth16 证明隐藏交易中的发送方、接收方和金额。每笔交易生成约 192 字节的证明，验证约需 3 ms。截至 2025 年，Zcash 网络已生成超过 2 亿个 Shielded 交易证明。

**Monero：** 使用 Bulletproofs 作为范围证明，验证交易金额的合法性。2024 年升级后，Bulletproofs+ 将证明体积又减少了约 25%。

**Mina 协议：** 整个区块链压缩为单个 ~22 KB 的零知识证明，而非完整链的数百 GB。新区块只需验证这个恒定大小的证明。

### 可验证计算（Verifiable Computation）

零知识证明使客户端可以将计算外包给服务器，并验证结果的正确性。

**zk-Rollups（Layer 2 扩展）：**

| 方案 | 类型 | 每日交易量 | 每笔成本 | 确认时间 |
|------|------|-----------|---------|---------|
| zkSync Era | zk-SNARKs | ~500 万 | ~$0.03 | ~10 min |
| StarkNet | zk-STARKs | ~200 万 | ~$0.05 | ~15 min |
| Scroll | zk-SNARKs | ~300 万 | ~$0.04 | ~10 min |

*以上为 2025 年 Q1 平均数据。*

zk-Rollup 的工作原理：
1. 用户将交易提交到 Layer 2 操作员
2. 操作员批量处理数千笔交易，生成单个零知识证明
3. 证明和状态根一起提交到以太坊主网
4. 智能合约验证证明，确认所有交易正确执行

### 身份验证

零知识证明允许用户证明自己的身份属性而不泄露敏感信息。

**实际用例：**
- **年龄验证：** 用户向网站证明 $age \geq 18$，而不泄露具体生日
- **凭证验证：** 证明持有政府颁发的数字驾照，但不泄露姓名和地址
- **信用评分：** 证明信用评分 $\geq 700$，不泄露具体分数

**流程示意：**

```
用户 (Prover)                   验证者 (Verifier)
    │                                 │
    │  zk-proof(age >= 18)            │
    ├────────────────────────────────►│
    │                                 │
    │  证明: ~1.5 KB                   │  Verify(proof) → true
    │  可包含: 生日哈希 + 范围证明      │  仅知道: "年龄 >= 18"
    │  不包含: 具体生日                 │  不知道: 具体多少岁
    │                                 │
```

### 可扩展区块链（zk-EVM）

zk-EVM（零知识以太坊虚拟机）是以太坊扩展的核心技术方向之一。它通过为 EVM 执行生成零知识证明，使 Layer 2 能安全地扩展。

**zk-EVM 类型对比（Vitalik 分类）：**

| 类型 | EVM 兼容性 | 性能 | 证明时间 | 代表项目 |
|------|-----------|------|---------|---------|
| Type 1 | 完全一致 | 慢 | ~30 min | Scroll |
| Type 2 | 绝大多数一致 | 中 | ~10 min | Polygon zkEVM |
| Type 3 | 部分一致 | 快 | ~5 min | zkSync Era |
| Type 4 | 语言级兼容 | 最快 | ~2 min | StarkNet |

## 挑战与前沿

### 当前主要挑战

1. **证明生成速度**：对于大型计算（如百万约束级别），证明生成仍需数分钟至数小时。优化方向包括 GPU 加速（NVIDIA A100 可将证明时间缩短 10-20x）和专用硬件（ASIC）。

2. **量子威胁**：虽然 zk-STARKs 抗量子，但 zk-SNARKs 依赖的椭圆曲线配对易受 Shor 算法攻击。后量子 ZKP 设计仍是活跃研究领域。

3. **开发复杂度**：编写 ZKP 电路需要专业知识。新兴语言如 Circom、Leo、Noir 试图降低门槛。

| 语言 | 类型 | 特性 | 代表项目 |
|------|------|------|---------|
| Circom | DSL | 成熟生态，Groth16 原生支持 | Tornado Cash、MACI |
| Noir | 通用语言 | Rust 风格，自动优化 | Aztec |
| Leo | 通用语言 | 类 Rust，面向 Aleo 链 | Aleo |
| Cairo | 通用语言 | 类 Python，STARK 原生 | StarkNet |

### 前沿方向

**递归证明（Recursive Proof）：** 证明一个证明的验证是正确的。这使得：
- 在单个链上无限扩展
- 证明压缩（将多个证明聚合为一个）
- 跨链验证

**递进证明（IVC - Incrementally Verifiable Computation）：** 最著名的方案是 Nova，由微软研究院 Srinath Setty 于 2022 年提出。Nova 将折叠方案（Folding Scheme）引入 IVC，证明生成速度比 Halo 2 快 4 到 5 倍。

**Lookup 参数：** 从 plookup 到 cq（cached quotients），支持高效的表格查找证明，对 zk-EVM 中验证哈希函数（如 Keccak-256）至关重要。plookup 将证明大小从原始方案的 O(n) 降低到 O(log n) 级别。

## 参考与延伸阅读

- **Goldwasser, S., Micali, S., Rackoff, C.** (1985). The Knowledge Complexity of Interactive Proof Systems. *STOC'85*. —— 零知识证明的开创性论文。
- **Ben-Sasson, E., et al.** (2018). Scalable, transparent, and post-quantum secure computational integrity. *zk-STARKs 论文*。
- **Bünz, B., et al.** (2018). Bulletproofs: Short Proofs for Confidential Transactions and More. *IEEE S&P 2018*。
- **Groth, J.** (2016). On the Size of Pairing-Based Non-Interactive Arguments. *Groth16 论文*。
- **Gabizon, A., Williamson, Z., Ciobotaru, O.** (2019). PLONK: Permutations over Lagrange-bases for Oecumenical Noninteractive Arguments of Knowledge。

**相关技术：** [零知识证明（ZKP）的数学基础](/zh/cryptography/index) | [椭圆曲线密码学](/zh/cryptography/asymmetric) | [哈希函数](/zh/cryptography/hashing)

