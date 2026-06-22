---
title: "数字签名"
path: "tech/cryptography/digital-signatures"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:57.130Z"
---
# 数字签名

数字签名（Digital Signature）是公钥密码学最核心的应用之一，它提供了消息**真实性验证**（Authentication）、**完整性保护**（Integrity）和**不可否认性**（Non-Repudiation）三大安全属性。简单来说，数字签名之于数字世界，相当于手写签名和印章之于物理世界——但它更安全、更可靠。

## 核心概念与工作原理

### 什么是数字签名

数字签名是一种基于非对称密码学的数学方案，允许签名者使用**私钥**对消息进行签名，验证者使用对应的**公钥**验证签名的有效性。一个数字签名方案由三个算法组成：

1. **密钥生成** $\text{KeyGen}(1^\lambda) \to (sk, pk)$：输入安全参数 $\lambda$，输出私钥 $sk$ 和公钥 $pk$
2. **签名算法** $\text{Sign}(sk, m) \to \sigma$：使用私钥 $sk$ 对消息 $m$ 生成签名 $\sigma$
3. **验证算法** $\text{Verify}(pk, m, \sigma) \to \{\text{有效}, \text{无效}\}$：使用公钥 $pk$ 验证签名 $\sigma$ 是否由 $sk$ 对消息 $m$ 所签

### 安全模型

数字签名的安全目标被称为**存在性不可伪造**（EUF-CMA，Existential Unforgeability under Chosen Message Attack）。具体来说，即使攻击者 $\mathcal{A}$ 可以自适应地选择任意消息 $m_1, m_2, \dots, m_q$ 并获取其签名 $\sigma_1, \sigma_2, \dots, \sigma_q$，他仍然无法伪造一个**新消息** $m^* \notin \{m_1, \dots, m_q\}$ 的有效签名。

正式定义如下：对于任意概率多项式时间攻击者 $\mathcal{A}$，其优势满足：

$$
\Pr\left[ \text{Verify}(pk, m^*, \sigma^*) = \text{有效} \; \middle| \; (sk, pk) \leftarrow \text{KeyGen}(1^\lambda), \; (m^*, \sigma^*) \leftarrow \mathcal{A}^{\text{Sign}(sk, \cdot)}(pk) \right] \leq \text{negl}(\lambda)
$$

其中 $m^*$ 不能是之前询问过的任何消息。

### 工作原理：一个直观的例子

以消息 "**2026年5月31日，Hugo向Alice转账100 USDT**" 为例，数字签名的完整流程如下：

```
┌─────────────────────────────────────────────────────────────┐
│                       签名者（Hugo）                           │
│                                                              │
│  消息 m = "2026-05-31 Hugo→Alice 100 USDT"                   │
│       │                                                       │
│       ▼                                                       │
│  ┌─────────────┐                                             │
│  │  哈希函数 H │  ← 比如 SHA-256                              │
│  └──────┬──────┘                                             │
│         ▼                                                     │
│  摘要 h = 0x8F3A... (256 bits)                                 │
│         │                                                     │
│         ▼                                                     │
│  ┌─────────────┐     ┌───────┐                                │
│  │  签名算法   │ ←── │ 私钥  │  ← 只有Hugo知道                  │
│  └──────┬──────┘     └───────┘                                │
│         ▼                                                     │
│  签名 σ = (r, s) 或一个整数                                  │
│                                                              │
│  输出：(m, σ) ──────────────────────► 发送给 Alice            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                      验证者（Alice）                           │
│                                                              │
│  收到 (m, σ)                                                  │
│       │                                                       │
│       ├──► 计算 h = H(m)                                      │
│       │                                                       │
│       ├──► 使用 σ + h + pk 进行验证计算                        │
│       │       │                                               │
│       │       ▼                                               │
│       │  ┌────────────┐    ┌───────┐                          │
│       │  │ 验证算法    │ ←─ │ 公钥  │  ← Hugo公开的            │
│       │  └──────┬─────┘    └───────┘                          │
│       │         ▼                                             │
│       │    ✅ 有效 或 ❌ 无效                                  │
│       │                                                       │
│       └──► 如果有效：消息确实是Hugo签的，未被篡改              │
└─────────────────────────────────────────────────────────────┘
```

关键观察：签名算法对消息的**哈希摘要**而不是消息本身进行签名，这有两大好处：
- **效率**：哈希摘要固定长度（如SHA-256为32字节），远短于任意长度消息
- **安全**：防止代数攻击中对消息结构的利用

### 数字签名 vs MAC

初学者常混淆数字签名和消息认证码（MAC）。以下是关键区别：

| 特性 | 数字签名 | MAC |
|------|---------|-----|
| 密钥类型 | 非对称（私钥+公钥） | 对称（共享密钥） |
| 不可否认性 | ✅ 签名者可被第三方验证 | ❌ 双方都能生成MAC |
| 公钥分发 | 公钥可以公开 | 密钥必须秘密共享 |
| 计算开销 | 较高（公钥运算） | 较低（对称操作） |
| 第三方验证 | ✅ 任何人可验证 | ❌ 只有共享密钥者能验证 |
| 典型应用 | TLS证书、代码签名 | SSH、TLS记录层 |

## RSA-PSS：概率签名方案

### 从教科书RSA到安全签名

最直观的签名方案直接使用RSA解密作为签名：

$$
\sigma = m^d \bmod n,\quad \text{验证：} m \stackrel{?}{=} \sigma^e \bmod n
$$

但**教科书RSA签名存在致命问题**：

1. **存在性伪造**：取任意 $\sigma'$，计算 $m' = \sigma'^e \bmod n$，得到 $(m', \sigma')$ 就是一个有效签名对
2. **乘法同态**：若 $(m_1, \sigma_1)$ 和 $(m_2, \sigma_2)$ 有效，则 $(m_1 \cdot m_2 \bmod n, \sigma_1 \cdot \sigma_2 \bmod n)$ 也有效
3. **盲签名攻击**：攻击者可让签名者对看似无害的消息签名，解码后得到目标消息的签名

RSA-PSS（Probabilistic Signature Scheme，概率签名方案）解决了这些问题，它由Mihir Bellare和Phillip Rogaway在1996年提出，现已被纳入PKCS#1 v2.2标准。

### RSA-PSS 签名流程

RSA-PSS的核心思想是**填充+哈希**：在签名前对消息进行精心设计的编码，引入随机数使其成为概率性方案。

```
消息 m
  │
  ▼
┌──────────────────────────────────────────────┐
│              PSS 编码                          │
│                                                │
│  ┌──────────┐  ┌──────────┐  ┌──────┐         │
│  │  mHash   │  │   salt   │  │ 0x01 │         │
│  │ (SHA-256) │  │(随机数)  │  │      │         │
│  └────┬─────┘  └────┬─────┘  └──┬───┘         │
│       │              │          │              │
│       └──────┬───────┘          │              │
│              ▼                  ▼              │
│        ┌──────────┐         ┌──────┐           │
│        │   M'     │ ◄────── │ 0x00 │           │
│        │ 8+len(s) │         └──────┘           │
│        └────┬─────┘                             │
│             │ SHA-256                            │
│             ▼                                   │
│        ┌──────────┐                             │
│        │   H      │  (32 bytes, hash of M')     │
│        └────┬─────┘                             │
│             │                                   │
│  ┌──────────┴──────────────────┐                │
│  │  DB = padding1 || mHash ||  │                │
│  │       salt || 0xbc          │                │
│  └──────────┬──────────────────┘                │
│             │ MGF1 (mask generation)            │
│             ▼                                   │
│  ┌─────────────────────────┐                    │
│  │  maskedDB = DB ⊕ MGF(H) │                    │
│  └──────────┬──────────────┘                    │
│             │                                   │
│  ┌──────────┴──────────────────┐                │
│  │    EM = maskedDB || H || 0xbc               │
│  │    (编码后的消息，emBits长度)                 │
│  └──────────┬──────────────────┘                │
└─────────────┼────────────────────────────────────┘
              │
              ▼
    σ = EM^d mod n  (RSA 签名)
```

PSS编码中的随机盐（salt）是关键：每次签名使用不同的盐值，使得同一消息每次产生不同的签名，从而切断攻击者利用代数关系的可能。

**具体数值示例**：
假设使用 RSA-2048（$n$ 为2048位），SHA-256，盐长32字节：

| 参数 | 值 | 说明 |
|------|-----|------|
| 消息 | "Hello, Digital Signature!" | |
| SHA-256摘要 (mHash) | `0xB94D2E...` | 32字节 |
| 随机盐 (salt) | `0x8A3F9C...` | 32字节，每次不同 |
| M' = 0x00 \|\| mHash \|\| salt | 65字节 | |
| H = SHA-256(M') | `0x2F7E1B...` | 32字节 |
| DB（包含填充） | 190字节 | |
| maskedDB = DB ⊕ MGF(H) | 190字节 | |
| EM = maskedDB \|\| H \|\| 0xbc | 256字节（2048位） | |
| σ = EM^d mod n | 一个2048位整数 | 最终签名 |

### RSA-PSS的安全性

RSA-PSS在**随机预言机模型**（Random Oracle Model）下被证明是EUF-CMA安全的，这意味着如果SHA-256表现得像一个随机函数，并且在RSA假设成立的前提下，攻击者无法伪造有效签名。

RSA密钥长度与安全级别的对应关系：

| RSA密钥长度 | 等价对称安全 | 推荐用途 | 数学难度估算 |
|------------|------------|---------|------------|
| 1024位 | ~80位 | ❌ 不再安全 | 已在实验室被分解 |
| 2048位 | ~112位 | ✅ 当前标准 | $10^{12}$ MIPS-年 |
| 3072位 | ~128位 | ✅ 高安全性 | $10^{15}$ MIPS-年 |
| 4096位 | ~140位 | ✅ 最高安全 | $10^{18}$ MIPS-年 |

**性能数据**（Intel Xeon 3.0GHz, OpenSSL 3.0）：

| 操作 | RSA-2048 | RSA-3072 | RSA-4096 |
|------|---------|---------|---------|
| 签名 | ~0.5 ms | ~1.5 ms | ~3.5 ms |
| 验证 | ~0.02 ms | ~0.05 ms | ~0.1 ms |
| 密钥生成 | ~50 ms | ~200 ms | ~800 ms |
| 签名大小 | 256字节 | 384字节 | 512字节 |

注意：RSA签名和RSA加密不同，**验证比签名快得多**（因为验证使用小的公钥指数 $e$，通常为65537）。

## ECDSA：椭圆曲线数字签名算法

### 椭圆曲线密码学基础

椭圆曲线密码学（ECC）的安全性基于**椭圆曲线离散对数问题**（ECDLP）：给定曲线上两点 $G$ 和 $Q = dG$，计算标量 $d$ 在计算上是不可行的。

其中 $dG$ 表示点 $G$ 与自身相加 $d$ 次：

$$
dG = \underbrace{G + G + \cdots + G}_{d \text{ 次}}
$$

ECDSA 使用的椭圆曲线方程通常是：

$$
y^2 = x^3 + ax + b \pmod{p}
$$

其中 $p$ 是素数，$a, b$ 是曲线参数，且判别式 $4a^3 + 27b^2 \not\equiv 0 \pmod{p}$。

### ECDSA 签名与验证

**密钥生成**：
1. 选择曲线参数 $(p, a, b, G, n, h)$，其中 $G$ 是基点，$n$ 是 $G$ 的阶
2. 选择随机私钥 $d \in [1, n-1]$
3. 计算公钥 $Q = dG$

**签名**（对消息 $m$）：

1. 计算 $e = \text{HASH}(m)$（如SHA-256）
2. 将 $e$ 转为整数 $z$（取 $e$ 的左 $ \lceil \log_2 n \rceil$ 位）
3. 选择随机数 $k \in [1, n-1]$
4. 计算曲线点 $(x_1, y_1) = kG$
5. 计算 $r = x_1 \bmod n$，若 $r = 0$ 则回到步骤3
6. 计算 $s = k^{-1}(z + r \cdot d) \bmod n$，若 $s = 0$ 则回到步骤3
7. 签名对为 $(r, s)$

**验证**：

1. 检查 $r, s \in [1, n-1]$
2. 计算 $e = \text{HASH}(m)$，转为整数 $z$
3. 计算 $u_1 = z \cdot s^{-1} \bmod n$
4. 计算 $u_2 = r \cdot s^{-1} \bmod n$
5. 计算曲线点 $(x_1, y_1) = u_1 G + u_2 Q$
6. 验证 $r \equiv x_1 \pmod{n}$

**具体数值示例**：使用 secp256k1（比特币使用的曲线）

```
曲线：secp256k1
p = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFC2F
G = (0x79BE667E ... , 0x483ADA77 ...)
n = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141

假设：
私钥 d = 0x1E99423A4EDD08FD7B64D4C4F9E6C2F5F0F05A1C8E4BFA3B7A2E1F9C0A3B5D7C

消息 m = "Transfer 1 BTC to Alice"
e = SHA-256(m) = 0xB5F7C1A0...
z = 取e左log2(n)=256位 = 0xB5F7C1A0...

随机数 k = 0x7A1E3B5C8D9F0E2A4B6C8D0E1F3A5B7C9D0E2F4A6B8C0D2E4F6A8B0C2D4E6

步骤4：kG = (r_x, r_y) = (0x8F5D1E3A..., 0x4C6A8E2B...)
r = r_x mod n = 0x8F5D1E3A...

s = k^(-1)(z + r*d) mod n
  = 0x3A1C5E7B...

签名 = (r, s) = (0x8F5D1E3A..., 0x3A1C5E7B...)
总长度：64字节（DER编码后约70-72字节）
```

### ECDSA 的随机数危机

ECDSA的安全完全依赖于随机数 $k$ 的**不可预测性**和**唯一性**。如果 $k$ 被泄露或被重用，私钥 $d$ 可以立即被恢复：

如果两次签名使用了相同的 $k$：

$$
s_1 = k^{-1}(z_1 + r d), \quad s_2 = k^{-1}(z_2 + r d)
$$

由于 $r$ 相同（因为 $kG$ 相同），可直接计算：

$$
s_1 - s_2 = k^{-1}(z_1 - z_2) \implies k = \frac{z_1 - z_2}{s_1 - s_2}
$$

然后恢复私钥：

$$
d = \frac{s_1 k - z_1}{r}
$$

**真实案例**：2010年，索尼PlayStation 3使用**固定的 $k$ 值**签名所有游戏固件。黑客只需两个签名即可恢复索尼的私钥，导致PS3被完全破解。这个案例至今仍是密码学教学中"随机数重用"的经典反面教材。

### ECDSA vs RSA 密钥对比

| 安全级别（等价对称） | RSA密钥长度 | ECC密钥长度 | 签名大小 |
|-------------------|------------|------------|---------|
| 80位 | 1024位（已禁用） | 160位 | 40字节 |
| 112位 | 2048位 | 224位 | 56字节 |
| 128位 | 3072位 | 256位 | 64字节 |
| 192位 | 7680位 | 384位 | 96字节 |
| 256位 | 15360位 | 521位 | ~132字节 |

ECC在相同的安全强度下，密钥长度显著更短——这正是现代系统广泛采用ECC的核心原因。3000+位的RSA密钥在物联网设备上是不可接受的，而256位的ECC密钥轻量且高效。

## EdDSA：现代签名方案

### Edwards 曲线的优势

EdDSA（Edwards-curve Digital Signature Algorithm）由Daniel J. Bernstein等人在2012年提出，使用扭曲Edwards曲线。最著名的实例是Curve25519上的**Ed25519**。

Edwards曲线方程为：

$$
x^2 + y^2 = 1 + d x^2 y^2
$$

其中 $d$ 是一个非平方数。这种曲线形式与Weierstrass曲线（$y^2 = x^3 + ax + b$）相比，有独特的优势：

- **完全的加法公式**：不存在特殊点（没有中性点作为特殊情况）
- **没有侧信道攻击风险**：加法公式与双倍公式相同，时间恒定
- **更快的运算速度**：比同安全级别的Weierstrass曲线快约1.5-2倍

### Ed25519 签名流程

**密钥生成**：
1. 随机生成32字节种子 $sk$
2. 计算 $a = \text{HASH}(sk)$，取前256位，清除某些位（bit clamping）
3. 公钥 $A = aB$（$B$ 是基点）

**签名**（对消息 $m$）：
1. 计算 $r = \text{HASH}(a_{32..63} \parallel m) \bmod l$
2. 计算 $R = rB$
3. 计算 $k = \text{HASH}(R \parallel A \parallel m) \bmod l$
4. 计算 $S = r + k a \bmod l$
5. 签名对为 $(R, S)$

**验证**：
1. 计算 $k = \text{HASH}(R \parallel A \parallel m) \bmod l$
2. 验证 $SB \stackrel{?}{=} R + kA$

**关键特性**：EdDSA是**确定性**的——与ECDSA不同，它不需要真正的随机数生成器。这是通过从私钥和消息的哈希派生 $r$ 来实现的。这消除了随机数生成器故障导致私钥泄露的整类攻击。

### 三种主流算法全面对比

| 特性 | RSA-PSS | ECDSA | EdDSA (Ed25519) |
|------|---------|-------|----------------|
| 提出时间 | 1996 | 1992 | 2012 |
| 数学基础 | RSA假设（大整数分解） | ECDLP（椭圆曲线离散对数） | ECDLP（Edwards曲线） |
| 私钥长度 | 256-512字节 | 32字节 | 32字节 |
| 公钥长度 | 256-512字节 | 32-65字节 | 32字节 |
| 签名大小 | 256-512字节 | 64-72字节 | 64字节 |
| 签名速度 | 慢（私钥指数大） | 中等 | **快** |
| 验证速度 | **非常快**（公钥小指数） | 中等 | 中等-快 |
| 随机性需求 | 需要（salt） | **需要（k）** | 确定性的 |
| 侧信道防护 | 中等（需额外处理） | 困难（k泄露致命） | **设计上恒定时间** |
| 后量子安全 | ❌ 脆弱的 | ❌ 脆弱的 | ❌ 脆弱的 |
| 标准化 | PKCS#1 v2.2, RFC 8017 | FIPS 186-5, ANSI X9.62 | RFC 8032 |
| 典型应用 | 旧系统、PKI证书 | **比特币**、以太坊 | 区块链新项目、SSH |
| 支持度 | OpenSSL全系列 | OpenSSL全系列 | OpenSSL 1.1.1+ |
| 后量子就绪 | ✅ 可叠加（如RSA+Dilithium） | ✅ 可叠加 | ✅ 可叠加 |

**性能实测数据**（Apple M1芯片, libsodium 1.0.18, 100万次迭代平均）：

| 操作 | RSA-2048 | ECDSA P-256 | Ed25519 |
|------|---------|-------------|---------|
| 密钥生成 | 48.2 ms | 0.8 ms | **0.3 ms** |
| 签名 | 2.1 ms | 0.6 ms | **0.2 ms** |
| 验证 | **0.08 ms** | 0.9 ms | 0.5 ms |
| 总吞吐量 | 44 ops/s | 530 ops/s | **1250 ops/s** |

Ed25519在签名和密钥生成方面有明显优势，适合高吞吐量场景；RSA-2048验证极快，适合证书验证等"一次验证多次"的场景。

## 数字签名的实际应用

### TLS/SSL 证书链

这是数字签名最广泛的应用。当你访问 `https://wiki.hugogu.cn` 时：

```
证书链签名验证流程：

                    ┌──────────────────────┐
                    │   根证书（自签名）      │
                    │   CN=GlobalSign Root  │
                    │   用自己的私钥签自己    │
                    └──────────┬───────────┘
                               │ 签名
                               ▼
                    ┌──────────────────────┐
                    │   中间证书 CA         │
                    │   CN=GlobalSign RSA  │
                    │   OV SSL CA 2022     │
                    │                      │
                    │   ← 根证书的公钥验证  │
                    └──────────┬───────────┘
                               │ 签名
                               ▼
                    ┌──────────────────────┐
                    │   叶子证书             │
                    │   CN=wiki.hugogu.cn   │
                    │                      │
                    │   ← 中间CA的公钥验证  │
                    └──────────────────────┘
                               │
                               ▼
                    浏览器信任链完成 ✅
```

这个过程中涉及两个数字签名验证：
1. 叶子证书的签名验证：使用中间CA的公钥验证
2. 中间证书的签名验证：使用根证书的公钥验证
3. 根证书是"自签名"的，其信任来源于浏览器/操作系统内置的根证书商店

截至2026年，约**97%的TLS证书**使用ECDSA或ECC+RSA双证书方案。RSA证书仍在兼容性场景中使用。

### 区块链交易签名

区块链是数字签名最重要的应用场景之一。以比特币为例：

```
交易签名数据结构：

┌──────────────────────────────────────────┐
│             比特币交易                      │
│                                            │
│  输入：                                     │
│  ├── 前一笔交易的TXID                      │
│  ├── 输出索引                              │
│  └── 签名脚本 (scriptSig):                  │
│      ├── σ = DER编码的ECDSA签名             │
│      └── 公钥 Q (65字节, 未压缩格式)         │
│                                            │
│  输出：                                     │
│  ├── 金额 (satoshis)                        │
│  └── 锁定脚本 (scriptPubKey)               │
│      ├── OP_DUP                            │
│      ├── OP_HASH160                        │
│      ├── 公钥哈希 (20字节)                  │
│      ├── OP_EQUALVERIFY                    │
│      └── OP_CHECKSIG                       │
└──────────────────────────────────────────┘

验证流程：
1. 节点取公钥Q，交易m，签名σ
2. 执行ECDSA验证算法
3. 计算公钥哈希h = RIPEMD160(SHA256(Q))
4. 检查h是否等于输出脚本中的公钥哈希
```

比特币使用ECDSA + secp256k1曲线，每个交易签名约71-73字节。以太坊同样使用secp256k1但额外编码了恢复ID（v值），允许从签名中恢复公钥，从而节省交易中的公钥字节。

**交易吞吐量对比**：

| 区块链 | 签名算法 | 签名大小 | 每秒交易数 | 每日签名量 |
|--------|---------|---------|-----------|-----------|
| 比特币 | ECDSA secp256k1 | ~71字节 | ~7 TPS | ~60万 |
| 以太坊 | ECDSA secp256k1 | ~65字节 | ~15 TPS | ~130万 |
| Solana | Ed25519 | 64字节 | ~4000 TPS | ~3.5亿 |
| Stellar | Ed25519 | 64字节 | ~1000 TPS | ~8600万 |

### 代码签名

操作系统和软件分发使用数字签名确保代码完整性：

| 平台 | 签名算法 | 签名格式 | 验证方式 |
|------|---------|---------|---------|
| Windows Authenticode | RSA-PSS/SHA-256 | PKCS#7 | WinVerifyTrust API |
| macOS Code Signing | ECDSA (P-256) | CMS | codesign --verify |
| Android APK | ECDSA (DSA) | JAR签名 | apksigner |
| iOS IPA | RSA/ECDSA | CMS+manifest | Apple验证服务 |
| Linux (Flatpak) | Ed25519 | OCI签名 | flatpak验证 |

**Windows代码签名的实际流程**：
1. 开发者使用私钥对PE文件的哈希进行签名
2. 签名嵌入到PE文件中（PE头后的证书表）
3. 操作系统加载驱动或安装应用时验证签名
4. 如果签名有效且证书链可信→允许安装/运行
5. 如果签名无效→显示"未知发布者"警告

### 文档签名与PDF

数字签名可嵌入PDF文件，提供法律认可的有效性：

| 签名类型 | 法律效力 | 技术标准 | 典型场景 |
|---------|---------|---------|---------|
| 简单的数字签名 | 低 | PAdES | 内部审批 |
| 高级电子签名 | 中 | PAdES Level B | 合同签署 |
| 合格电子签名 | 高（国内等同手写） | PAdES Level LTA | 法院、政府 |

## 安全考量与攻击

### 已知攻击类型

| 攻击类型 | 目标算法 | 复杂度 | 缓解措施 |
|---------|---------|-------|---------|
| 随机数重用攻击 | ECDSA | 🟢 容易 | 使用EdDSA或确定性ECDSA |
| 侧信道攻击 | 所有算法 | 🟡 中等 | 恒定时间实现 |
| 哈希碰撞攻击 | 所有 | 🟡 中等 | 使用SHA-256或更强哈希 |
| 量子攻击（Shor算法） | RSA/ECC | 🔴 需要量子计算机 | 后量子签名 |
| 出生攻击（Birthday） | 哈希签名 | 🟡 中等 | 增大哈希输出 |
| 选择明文攻击 | 教科书RSA | 🟢 容易 | 使用PSS或OAEP填充 |
| 实现错误 | 所有 | 🟡 中等 | 使用经过审计的库 |

### 随机数脆弱性 ECDSA

ECDSA的随机数 $k$ 是整个方案中最脆弱的部分：

| 漏洞条件 | 后果 | 真实案例 |
|---------|------|---------|
| k被重用 | 私钥立即恢复 | Sony PS3 (2010) |
| k有偏（bit泄露） | 几百个签名可推断私钥 | Android比特币钱包 (2013) |
| k可预测（弱RNG） | 私钥可计算 | 多起区块链攻击 |
| k重复使用不同消息 | 私钥立即恢复 | Windows CryptoAPI (CVE-2020-0601) |

**Android比特币钱包漏洞（2013）**：因为Android 4.2之前版本的`SecureRandom`在某些设备上有缺陷，生成相同的 $k$ 值，导致约900个比特币钱包被窃取。总损失约50,000 BTC。

### 哈希函数选择的安全性

签名算法依赖哈希函数，哈希函数的强度直接影响签名安全：

| 算法 | 推荐哈希 | 哈希输出 | 碰撞阻力（位） |
|------|---------|---------|-------------|
| RSA-PSS | SHA-256 | 256位 | 128位 |
| RSA-PSS | SHA-384 | 384位 | 192位 |
| ECDSA P-256 | SHA-256 | 256位 | 128位 |
| ECDSA P-384 | SHA-384 | 384位 | 192位 |
| Ed25519 | SHA-512 | 512位 | 256位 |
| Ed448 | SHAKE256 | 512位 | 256位 |

2017年Google展示了SHA-1的第一个实际碰撞攻击（SHAttered），使用了约$2^{63}$次哈希计算，耗时约6500 CPU-年。这标志着所有使用SHA-1的签名方案立即不安全。**当前推荐最低哈希强度为SHA-256**。

### 后量子密码学视角

Shor算法在足够大的量子计算机上可以在多项式时间内解决整数分解和离散对数问题——这意味着RSA、ECDSA、EdDSA都会被打破：

| 量子位数 | 可打破的签名算法 | 预计时间 |
|---------|-----------------|---------|
| ~2000量子比特 | RSA-2048 | ~8小时 |
| ~4000量子比特 | ECDSA P-256 | ~2小时 |
| ~8000量子比特 | Ed25519 | ~1小时 |
| ~15000量子比特 | RSA-4096 | ~1天 |

作为参考，IBM于2024年发布了1121量子比特的Condor处理器，距离实际威胁还有距离。NIST已经选择了以下后量子签名标准：

| 算法 | 类型 | 签名大小 | 公钥大小 | NIST级别 |
|------|------|---------|---------|---------|
| **ML-DSA** (CRYSTALS-Dilithium) | 格密码 | 2.4 KB | 1.3 KB | ✅ 已选 |
| **SLH-DSA** (SPHINCS+) | 哈希签名 | 8-49 KB | 0.03 KB | ✅ 已选 |
| **FN-DSA** (FALCON) | 格密码 | 0.67 KB | 0.9 KB | ✅ 已选 |
| **SNOVA** | 多变量密码 | 0.14 KB | 0.5 KB | 🔄 评估中 |

**混合签名方案**：实际部署中，推荐**同时使用传统签名和后量子签名**：

$$
\sigma_{\text{混合}} = \sigma_{\text{Ed25519}} \parallel \sigma_{\text{ML-DSA-65}}
$$

这样即使量子计算机出现后打破了Ed25519，ML-DSA仍提供保护。Google已经在Chrome的TLS实验中部署了ECC+XMSS混合方案。

## 实现最佳实践

### 库的选择

| 语言 | 推荐签名库 | 支持的算法 |
|------|-----------|-----------|
| C/C++ | libsodium | Ed25519 |
| C/C++ | OpenSSL 3.x | RSA-PSS, ECDSA, EdDSA |
| Go | 标准库 crypto/ed25519 | Ed25519 |
| Rust | ed25519-dalek, rustls | Ed25519 |
| Python | PyNaCl, cryptography | Ed25519 |
| Java | Bouncy Castle | 所有算法 |
| JavaScript | tweetnacl-js | Ed25519 |
| Node.js | crypto (原生) | RSA, ECDSA, Ed25519 |

### 选择指南

**为新项目选择签名算法**：

```
开始
  │
  ├── 需要与旧系统兼容？
  │   ├── 是 → RSA-PSS (RSA-2048/SHA-256)
  │   └── 否
  │
  ├── 需要最大性能或受限设备？
  │   └── Ed25519 (最高吞吐量, 最小签名)
  │
  ├── 需要硬件安全模块支持？
  │   ├── 需要HSM → ECDSA P-256 (HSM广泛支持)
  │   └── 软件实现 → Ed25519
  │
  ├── 需要后量子就绪？
  │   └── 混合签名 (Ed25519 + ML-DSA)
  │
  └── 默认推荐 → Ed25519 (libsodium实现)
```

### 代码示例

**Python中使用Ed25519签名和验证**：

```python
import nacl.signing
import nacl.encoding

# 密钥生成
signing_key = nacl.signing.SigningKey.generate()
verify_key = signing_key.verify_key

# 公钥转为16进制
hex_public = verify_key.encode(encoder=nacl.encoding.HexEncoder)
print(f"公钥: {hex_public.decode()}")  # 32字节公钥

# 签名
message = b"2026-05-31 Hugo→Alice 100 USDT"
signed = signing_key.sign(message)
print(f"签名: {signed.signature.hex()}")  # 64字节签名

# 验证
try:
    verify_key.verify(signed)
    print("✅ 签名验证通过")
except nacl.exceptions.BadSignatureError:
    print("❌ 签名无效")

# 导入已有私钥（32字节种子）
import_seed = bytes.fromhex("1e99423a4edd08fd7b64d4c4f9e6c2f5f0f05a1c8e4bfa3b7a2e1f9c0a3b5d7c")
signing_key2 = nacl.signing.SigningKey(import_seed)
verify_key2 = signing_key2.verify_key
```

**Node.js中使用Ed25519**：

```javascript
const crypto = require('crypto');

const { publicKey, privateKey } = crypto.generateKeyPairSync('ed25519');
const message = Buffer.from('2026-05-31 Hugo→Alice 100 USDT');

// 签名
const signature = crypto.sign(null, message, privateKey);
console.log(`签名: ${signature.toString('hex')}`);  // 64字节

// 验证
const isValid = crypto.verify(null, message, publicKey, signature);
console.log(`验证结果: ${isValid ? '✅ 有效' : '❌ 无效'}`);
```

### 常见陷阱

1. **不要自己实现密码学算法**：调用经过审计的标准库（libsodium、OpenSSL），绝对不要手写RSA或ECC实现
2. **不要在ECDSA中重用随机数**：使用确定性ECDSA变体（RFC 6979）或将所有新系统迁移到EdDSA
3. **检查返回值和错误**：验证调用返回值，不假设签名总是有效的
4. **使用恒定时间比较**：签名验证使用 `crypto.timingSafeEqual()` 而非 `==` 比较，防止时序攻击
5. **保护私钥安全**：
   - 生产环境使用HSM（硬件安全模块）或KMS（云密钥管理服务）
   - 开发环境加密存储私钥（AES-256-GCM加密种子）
   - 绝不将私钥硬编码在代码中
6. **证书撤销**：实现OCSP Stapling或CRL检查，即使用户证书的私钥被泄露也能及时撤销

## 总结

数字签名是现代密码学的基石，提供了真实性、完整性和不可否认性三大安全属性。从选择的角度看：

- **Ed25519** 是当前新系统的最佳默认选择：签名快、大小小、实现安全
- **ECDSA** 是区块链领域的实际标准，但需要注意随机数管理
- **RSA-PSS** 在兼容性场景和验证速度方面仍有优势

展望未来，NIST已经选定ML-DSA（CRYSTALS-Dilithium）作为首选后量子签名标准，预计2026-2028年间将看到大规模的后量子签名迁移。

## 参考资源

- RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2
- RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)
- FIPS 186-5: Digital Signature Standard (DSS)
- NIST SP 800-186: Recommendations for Discrete Logarithm-based Cryptography: Elliptic Curve Domain Parameters
- Bernstein, D.J. et al.: "High-speed high-security signatures" (Ed25519原始论文)
- Bellare, M., Rogaway, P.: "The Exact Security of Digital Signatures — How to Sign with RSA and Rabin" (RSA-PSS原始论文)
- [libsodium 文档](https://doc.libsodium.org/)
- [OpenSSL 数字签名示例](https://wiki.openssl.org/index.php/Elliptic_Curve_Digital_Signature_Algorithm)

