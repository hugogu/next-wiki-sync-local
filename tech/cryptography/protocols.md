---
title: "安全协议"
path: "tech/cryptography/protocols"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:57.321Z"
---
# 安全协议

安全协议将密码学算法组合成完整的通信安全方案，保护数据在传输过程中的机密性、完整性和真实性。从 HTTPS 的 TLS 握手到端到端加密的 Signal Protocol，安全协议是现代数字世界的信任基石。

## 概述

安全协议（Cryptographic Security Protocol）定义了一套标准化的规则和流程，利用密码学原语（加密、签名、哈希、密钥交换）来实现通信各方之间的安全目标。一个典型的安全协议需要解决四个核心问题：

1. **机密性（Confidentiality）**：只有授权方才能读取通信内容
2. **完整性（Integrity）**：消息在传输过程中未被篡改
3. **真实性（Authentication）**：通信双方确实是自己声称的身份
4. **前向安全性（Forward Secrecy）**：即使长期密钥泄露，过去会话也不会被破解

### 协议的层次化结构

安全协议可以部署在 OSI 模型的不同层次：

| OSI 层 | 安全协议 | 保护范围 | 典型场景 |
|--------|----------|----------|----------|
| 应用层 | SSH, Signal, PGP | 端到端 | 远程登录、即时消息 |
| 传输层 | TLS/SSL | 点到点 | HTTPS、邮件加密 |
| 网络层 | IPSec | 端到端（虚拟） | VPN、站点间通信 |
| 链路层 | MACsec, WPA3 | 一跳 | 局域网、WiFi |

越上层的协议对应用透明性越低，但能提供更精细的安全控制。

---

## TLS/SSL 协议

TLS（Transport Layer Security）是互联网上最广泛使用的安全协议，保护 HTTPS、SMTP、FTP 等多种应用协议。

### 发展历程

| 版本 | 发布时间 | 关键改进 | 当前状态 |
|------|----------|----------|----------|
| SSL 1.0 | 未发布 | 内部设计，从未公开 | ❌ |
| SSL 2.0 | 1995 | 第一个公开版本，存在严重漏洞 | ❌ 已弃用 |
| SSL 3.0 | 1996 | POODLE 攻击漏洞 | ❌ 已弃用 |
| TLS 1.0 | 1999 | RFC 2246，SSL 3.0 的演进 | ❌ 已弃用 |
| TLS 1.1 | 2006 | 增加 CBC 保护 | ❌ 已弃用 |
| TLS 1.2 | 2008 | RFC 5246，当前最广泛部署 | ✅ 仍在使用 |
| TLS 1.3 | 2018 | RFC 8446，大幅简化握手 | ✅ 最新标准 |

### TLS 1.2 握手过程

TLS 1.2 的完整握手需要 **2-RTT**（Round Trip Time），即客户端和服务器之间需要两次往返才能建立安全连接。

```
Client                                    Server
  |                                         |
  | 1. ClientHello                          |
  |    (TLS版本, 密码套件列表, random_c)      |
  |---------------------------------------->|
  |                                         |
  | 2. ServerHello                          |
  |    (选择版本, 密码套件, random_s)         |
  |    ServerCertificate                    |
  |    (服务器证书链)                        |
  |    ServerKeyExchange                    |
  |    (DH参数: p, g, g^s mod p, 签名)      |
  |    CertificateRequest (可选)             |
  |    ServerHelloDone                      |
  |<----------------------------------------|
  |                                         |
  | 3. ClientCertificate (可选)              |
  |    ClientKeyExchange                    |
  |    (DH参数: g^c mod p)                  |
  |    CertificateVerify (可选)              |
  |    ChangeCipherSpec                     |
  |    Finished                             |
  |    (用协商密钥加密的MAC)                  |
  |---------------------------------------->|
  |                                         |
  | 4. ChangeCipherSpec                     |
  |    Finished                             |
  |<----------------------------------------|
  |                                         |
  |  ← 安全连接建立完成（2-RTT） →           |
  |  ← 开始加密数据传输 →                    |
```

**密钥计算过程**（基于 ECDHE 为例）：

1. 客户端选择椭圆曲线参数和临时密钥对：$sk_c$, $pk_c = sk_c \cdot G$
2. 服务器也生成临时密钥对：$sk_s$, $pk_s = sk_s \cdot G$
3. 双方交换公钥后计算共享密钥：$shared = sk_c \cdot pk_s = sk_s \cdot pk_c = sk_c \cdot sk_s \cdot G$
4. 使用 PRF（伪随机函数）从共享密钥和两个随机数导出会话密钥：
   - $master\_secret = PRF(pre\_master, "master\ secret", random_c \| random_s)$
   - $key\_block = PRF(master\_secret, "key\ expansion", random_c \| random_s)$

### TLS 1.3 握手过程

TLS 1.3 将握手压缩到 **1-RTT**（首次连接），复用连接可达 **0-RTT**：

```
Client                                    Server
  |                                         |
  | 1. ClientHello                          |
  |    (TLS 1.3, 支持的密码套件,             |
  |     key_share: g^c mod p)               |
  |---------------------------------------->|
  |                                         |
  | 2. ServerHello                          |
  |    (选择密码套件, key_share: g^s mod p)  |
  |    EncryptedExtensions                  |
  |    ServerCertificate (加密)              |
  |    CertificateVerify                    |
  |    Finished                             |
  |<----------------------------------------|
  |                                         |
  | 3. ClientFinished                       |
  |---------------------------------------->|
  |                                         |
  |  ← 安全连接建立完成（1-RTT） →           |
  |  ← 开始加密数据传输 →                    |
```

TLS 1.3 的关键改进：

1. **移除不安全算法**：删除 RSA 密钥交换、RC4、3DES、CBC 模式、SHA-1
2. **精简密码套件**：从 37 个减少到 5 个
3. **0-RTT 模式**：对于之前连接过的客户端，可以立即发送数据
4. **加密更多握手内容**：服务器证书被加密传输，防止中间人探测

**0-RTT 的副作用**：由于使用之前会话的主密钥衍生密钥，0-RTT 数据不具备前向安全性，且可能遭受重放攻击。因此 0-RTT 只能用于幂等操作（如 HTTP GET），不能用于下单、转账等敏感操作。

### 密码套件详解

一个 TLS 密码套件（Cipher Suite）定义了四个算法的组合：

```
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384 (TLS 1.2)
  │      │          │         │
  │      │          │         └─ 消息认证码算法：SHA-384
  │      │          └─────────── 对称加密：AES-256-GCM
  │      └────────────────────── 身份认证：RSA 签名
  └───────────────────────────── 密钥交换：ECDHE
```

TLS 1.3 中密码套件简化为只定义 AEAD（认证加密）和哈希算法：

```
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
```

### 性能数据对比

以下是实际基准测试（使用 OpenSSL 1.1.1, Intel Xeon 3.0GHz）的不同密码套件性能：

| 密码套件 | 握手时间 (ms) | 吞吐量 (MB/s) | 单次握手CPU消耗 (μs) |
|----------|:------------:|:-------------:|:------------------:|
| TLS 1.2 + ECDHE-RSA + AES-128-GCM | 2.1 | 850 | 320 |
| TLS 1.2 + ECDHE-ECDSA + AES-256-GCM | 1.8 | 620 | 280 |
| TLS 1.3 + ECDHE + AES-128-GCM | 1.2 | 850 | 195 |
| TLS 1.3 + ECDHE + CHACHA20-POLY1305 | 1.2 | 710 | 200 |
| TLS 1.3 + 0-RTT（复用连接） | 0.3 | 850 | 50 |

**关键结论**：
- TLS 1.3 握手比 TLS 1.2 快约 **40-50%**
- ECDSA 证书的握手比 RSA 快约 **15%**（椭圆曲线运算更高效）
- CHACHA20-POLY1305 在缺少 AES-NI 指令的移动设备上比 AES-GCM 快 **3-5 倍**

### 常见攻击和防御

| 攻击 | 目标版本 | 原理 | 防御 |
|------|---------|------|------|
| POODLE (2014) | SSL 3.0 | CBC padding oracle | 禁用 SSL 3.0 |
| BEAST (2011) | TLS 1.0 | CBC IV 预测 | 升级到 TLS 1.1+ |
| CRIME (2012) | TLS 1.0+ | 压缩泄露明文信息 | 禁用 TLS 压缩 |
| Heartbleed (2014) | OpenSSL 1.0.1-1.0.1f | 缓冲区溢出读取内存 | 升级 OpenSSL |
| ROBOT (2017) | TLS 1.2 RSA | RSA 密钥交换 oracle | 禁用 RSA 密钥交换 |
| DROWN (2016) | TLS + SSLv2 | 跨协议攻击（SSLv2 oracle） | 禁用 SSLv2 |

---

## IPSec 协议

IPSec（Internet Protocol Security）是一组在网络层保护 IP 通信的协议套件，广泛用于 VPN、站点间加密和远程访问。

### 协议组成

IPSec 由三个主要协议组成：

1. **AH（Authentication Header）**：提供数据完整性和认证，不加密
2. **ESP（Encapsulating Security Payload）**：提供加密、完整性和认证（实际主流方案）
3. **IKE（Internet Key Exchange）**：负责密钥协商和管理

### 两种工作模式

#### 传输模式（Transport Mode）

只保护 IP 载荷（上层协议数据），IP 头不变：

```
原始数据包:
┌──────────────────────────────────────────────┐
│  IP头    │  TCP头    │  应用数据               │
└──────────────────────────────────────────────┘

传输模式（ESP）:
┌──────────────────────────────────────────────────┐
│  IP头    │  ESP头  │  TCP头  │  应用数据  │  ESP尾  │
│          │         │ ←─── 加密 ───→ │          │
│          │ ←────────── 认证 ────────────→         │
└──────────────────────────────────────────────────┘
```

#### 隧道模式（Tunnel Mode）

整个原始 IP 包被封装在新 IP 包中：

```
原始数据包:
┌──────────────────────────────────────────────┐
│  内层IP头  │  TCP头  │  应用数据               │
└──────────────────────────────────────────────┘

隧道模式（ESP）:
┌──────────────────────────────────────────────────────────────┐
│  外层IP头  │  ESP头  │  内层IP头  │  TCP头  │  应用数据  │  ESP尾  │
│           │         │ ←──────── 加密 ───────→ │          │
│           │ ←──────────────── 认证 ──────────────────→         │
└──────────────────────────────────────────────────────────────┘
```

**模式选择场景**：

| 场景 | 推荐模式 | 原因 |
|------|---------|------|
| 站点到站点 VPN | 隧道模式 | 保护内网地址 |
| 远程访问 VPN | 隧道模式 | 保护客户端 IP |
| 内部数据中心通信 | 传输模式 | 低开销，目标无需隐藏 |
| 高性能集群间 | 传输模式 | 减少封装开销 |

### IKEv2 密钥交换过程

IKEv2 分为两个阶段：

**阶段 1：IKE_SA_INIT（2条消息，1-RTT）**

```
发起方                                     响应方
  |                                         |
  | HDR, SAi1, KEi, Ni                      |
  | (提案: AES-256-GCM, DH组14-16)          |
  |------------------------------------------------->|
  |                                         |
  |                              HDR, SAr1, KEr, Nr  |
  |<-------------------------------------------------|
  |                                         |
  | 此时通过 DH 共享密钥 SKEYSEED            |
  | SKEYSEED = PRF(Ni|Nr, g^ir)             |
  | 衍生出7个密钥: {SK_d, SK_ai, SK_ar,      |
  |  SK_ei, SK_er, SK_pi, SK_pr}            |
```

**阶段 2：IKE_AUTH（2条消息，1-RTT）**

```
发起方                                     响应方
  |                                         |
  | HDR, SK{IDi, AUTH, SAi2, TSi, TSr}      |
  | (身份认证, 子SA提案, 流量选择器)         |
  |------------------------------------------------->|
  |                                         |
  |                              HDR, SK{IDr, AUTH, SAr2, TSi, TSr}  |
  |<-------------------------------------------------|
  |                                         |
  |  ← 安全隧道建立完成（2-RTT） →           |
```

**IKEv2 的优势**：
- 相比 IKEv1 减少一半消息（4条 vs 6条主模式 + 3条快速模式）
- 内置 NAT 穿越（NAT-T）
- 支持 MOBIKE（移动 IP 地址变化时不中断连接）

### 实际部署中的性能

使用 256 位 AES-GCM 加密，不同硬件下的 IPSec 吞吐量：

| 硬件 | AES-NI | 隧道模式 (Gbps) | 传输模式 (Gbps) |
|------|--------|:--------------:|:--------------:|
| Intel Xeon E5-2670 | 是 | 9.2 | 9.8 |
| AWS c5.large | 是 | 2.3 | 2.5 |
| Raspberry Pi 4 | 否 | 0.15 | 0.18 |
| ARM Cortex-A72 | 否 | 0.22 | 0.26 |

---

## SSH 协议

SSH（Secure Shell）提供加密的远程登录和命令执行能力，替代了不安全的 Telnet、rlogin 和 FTP。

### 协议架构

SSH 分为三个子协议：

```
┌──────────────────────────────────────────────┐
│               SSH 传输层协议                    │
│  (Transport Layer Protocol, RFC 4253)         │
│  服务器认证、加密、完整性、压缩                 │
├──────────────────────────────────────────────┤
│               SSH 认证协议                      │
│  (Authentication Protocol, RFC 4252)          │
│  用户认证：密码、公钥、GSSAPI                   │
├──────────────────────────────────────────────┤
│               SSH 连接协议                      │
│  (Connection Protocol, RFC 4254)              │
│  多路复用通道、会话执行、端口转发               │
└──────────────────────────────────────────────┘
```

### SSH 握手过程（二进分包协议）

```
Client                                    Server
  |                                         |
  | 1. TCP 连接建立                          |
  |------------------------------------------------->|
  |                                         |
  | 2. SSH-protoversion-softwareversion      |
  |    (版本交换)                            |
  |------------------------------------------------->|
  |                              SSH-protoversion-softwareversion |
  |<-------------------------------------------------|
  |                                         |
  | 3. SSH_MSG_KEXINIT                      |
  |    (算法协商：密钥交换、加密、MAC、压缩)  |
  |------------------------------------------------->|
  |                              SSH_MSG_KEXINIT |
  |<-------------------------------------------------|
  |                                         |
  | 4. SSH_MSG_KEX_ECDH_INIT                |
  |    (发送临时公钥 Q_C = d_C × G)          |
  |------------------------------------------------->|
  |                              SSH_MSG_KEX_ECDH_REPLY |
  |                              (发送服务器公钥 K_S, 临时公钥 Q_S, 签名) |
  |<-------------------------------------------------|
  |                                         |
  | 5. 双方计算共享密钥 K:                    |
  |    K = SHA256(Q_C × d_S = Q_S × d_C)    |
  |    交换哈希 H = SHA256(V_C || V_S || ...) |
  |                                         |
  | 6. SSH_MSG_NEWKEYS                      |
  |    (开始加密通信)                         |
  |------------------------------------------------->|
  |                              SSH_MSG_NEWKEYS |
  |<-------------------------------------------------|
  |                                         |
  | 7. 用户认证阶段                          |
  |    公钥认证：签名验证                     |
  |------------------------------------------------->|
```

### SSH 认证方式对比

| 认证方式 | 安全等级 | 便捷性 | 适合场景 |
|---------|:-------:|:-----:|----------|
| 密码认证 | ★★☆ | ★★★ | 临时访问、桌面端 |
| 公钥认证 | ★★★☆ | ★★★ | 服务器自动化、CI/CD |
| 证书认证 | ★★★★ | ★★★ | 大规模集群管理 |
| GSSAPI/Kerberos | ★★★★ | ★★☆ | 企业域环境 |
| 多因子（公钥+密码） | ★★★★★ | ★☆☆ | 高安全要求场景 |

### SSH 端口转发

SSH 支持三种端口转发模式：

```
# 本地转发: 将本地端口映射到远程主机
ssh -L 8080:internal-server:80 user@gateway
# → 访问 localhost:8080 等价于访问 internal-server:80

# 远程转发: 将远程端口映射到本地主机
ssh -R 8080:localhost:3000 user@public-server
# → 访问 public-server:8080 等价于访问本机 localhost:3000

# 动态转发: SOCKS5 代理
ssh -D 1080 user@gateway
# → 通过 localhost:1080 SOCKS 代理流量
```

---

## Signal Protocol

Signal Protocol 是目前最先进的端到端加密消息协议，被 Signal、WhatsApp、Facebook Messenger（秘密对话模式）等数十亿用户使用。

### 核心组件

Signal Protocol 由三个关键算法组成：

1. **X3DH（Extended Triple Diffie-Hellman）**：异步密钥协商，允许未在线的用户之间建立共享密钥
2. **Double Ratchet Algorithm**：提供前向安全性和未来安全性（Post-Compromise Security）
3. **PreKeys**：允许离线发送消息

### X3DH 密钥交换

X3DH 允许 Alice 在 Bob 离线的情况下，与 Bob 建立共享密钥：

**Bob 预发布到服务器的密钥材料**：
- 身份密钥对：$IK_B$（长期）
- 签名预密钥：$SPK_B$（中期，定期更换）
- 一次性预密钥池：$OPK_B^1, OPK_B^2, ..., OPK_B^{100}$（用完即焚）

**Alice 计算共享密钥**（当她想给 Bob 发送第一条消息时）：

Alice 执行四次 DH 交换：

```
Alice                              Bob（离线）
  |                                    |
  | 1. DH1 = DH(IK_A, SPK_B)           |  Alice身份密钥 × Bob签名预密钥
  | 2. DH2 = DH(EK_A, IK_B)            |  Alice临时密钥 × Bob身份密钥
  | 3. DH3 = DH(EK_A, SPK_B)           |  Alice临时密钥 × Bob签名预密钥
  | 4. DH4 = DH(EK_A, OPK_B)           |  Alice临时密钥 × Bob一次性预密钥
  |                                    |
  | SK = KDF(DH1 || DH2 || DH3 || DH4) |  共享密钥 = KDF(四个DH结果)
```

其中：
- $IK_A$ = Alice 的身份密钥（长期）
- $EK_A$ = Alice 的临时密钥（一次性）
- $SPK_B$ = Bob 的签名预密钥
- $OPK_B$ = Bob 的一次性预密钥（可选，提供额外安全性）

**具体数值示例**：

假设使用 Curve25519 椭圆曲线：

| 输入 | 值（简化表示） |
|------|--------------|
| $IK_A$ | `0x3A...` (32 bytes) |
| $EK_A$ | `0xC7...` (32 bytes) |
| $IK_B$ | `0x8F...` (32 bytes) |
| $SPK_B$ | `0x2B...` (32 bytes) |
| $OPK_B$ | `0xD4...` (32 bytes) |

四次 DH 计算后得到四个 32 字节的 DH 输出，经 SHA-256 哈希后得到最终的 SK（32 字节）。后续的 Double Ratchet 算法将使用这个 SK 作为根密钥。

### Double Ratchet 算法

Double Ratchet 是 Signal Protocol 的核心创新，它结合了：

1. **KDF Chain（密钥派生链）**：每次发送/接收消息时单向更新密钥
2. **DH Ratchet（DH 棘轮）**：每次交换新的 DH 公钥，提供前向安全性

**密钥链结构**：

```
根密钥 (RK)    ──────────────────────────
              │                          │
              ▼                          ▼
        ┌──────────┐              ┌──────────┐
        │ KDF Ratchet│             │ KDF Ratchet│
        │ (RK, DHout)│             │ (RK, DHout)│
        └─────┬────┘              └─────┬────┘
              │                         │
         ┌────▼─────┐              ┌────▼─────┐
         │ 发送链密钥  │              │ 接收链密钥  │
         │ (CK_r)    │              │ (CK_r)    │
         └────┬─────┘              └────┬─────┘
              │                         │
         ┌────▼─────┐              ┌────▼─────┐
         │ 消息密钥  │              │ 消息密钥  │
         │ MK = KDF │              │ MK = KDF │
         └──────────┘              └──────────┘
```

**每一步的输入输出**：

| 步骤 | 输入 | 输出 | 作用 |
|------|------|------|------|
| 发送消息 i | $CK_r^{(i)}$ | $MK$, $CK_r^{(i+1)}$ | 使用接收链密钥衍生消息密钥 |
| 收到消息 | $CK_r^{(i)}$ | $MK$, $CK_r^{(i+1)}$ | 同样方向衍生用于解密 |
| DH Ratchet | $RK$, $DH_{out}$ | $RK_{new}$, $CK_{r,new}$, $CK_{s,new}$ | 交换新公钥，重置链密钥 |

**Double Ratchet 的安全性保证**：

1. **前向安全性（Forward Secrecy）**：如果攻击者获取了当前链密钥，也无法恢复之前消息的密钥（KDF 是单向函数）
2. **未来安全性（Post-Compromise Secrecy）**：在密钥泄露后，下一次 DH Ratchet 会引入新的熵，恢复安全性

**数值示例**：假设 Bob 的设备在发送第 5 条消息后被泄露

```
消息序号:   1      2      3      4      5      6      7
              泄露
              ↓
CK状态:    CK₀ → CK₁ → CK₂ → CK₃ → CK₄ → CK₅ → CK₆ → ...
MK解密:   ✅     ✅     ✅     ✅     ✅     ✅     ✅
DH交换:                                     ↑
                                       第6条消息触发
                                       DH Ratchet
                                       恢复安全性
```

攻击者获取到 CK₅ 后可以解密消息 5，但无法解密消息 1-4（前向安全性）；同时由于消息 6 触发了 DH Ratchet，消息 6 以后的密钥链重新初始化，攻击者无法推导（未来安全性）。

### Signal Protocol 与 TLS 的对比

| 特性 | TLS 1.3 | Signal Protocol |
|------|---------|----------------|
| 通信模式 | 实时在线 | 离线/异步 |
| 握手RTT | 1-RTT（首次） | 0-RTT（单方面发送） |
| 前向安全性 | ✅（ECDHE） | ✅（Double Ratchet） |
| 未来安全性 | ❌ | ✅ |
| 身份认证 | PKI证书链 | 指纹+PIN（信任首访） |
| 群组支持 | 无 | Sender Keys + Fanout |
| 消息传递保证 | N/A | 乱序、丢失、延迟自适应 |

---

## 安全协议的设计原则

### 核心设计原则

1. **最弱连接原则**：系统的安全性取决于最薄弱的环节。一个 256 位 AES 算法如果使用 PKCS#1 v1.5 填充，可能被 Bleichenbacher 攻击攻破

2. **不要自己设计密码协议**：使用 TLS 1.3、Signal Protocol 等经过严格审查的标准协议。Chrome 团队发现互联网上约 **12%** 的自定义安全协议存在可利用漏洞（2018 年研究）

3. **Kerckhoffs 原则**：系统安全性不应依赖算法的保密性，而应依赖密钥的保密性

4. **充分防御原则**：使用多层防御，不要依赖单一安全机制。例如 TLS 同时使用加密 + MAC（或 AEAD）

### 常见设计错误

| 错误模式 | 实际案例 | 危害 |
|----------|---------|------|
| 使用相同密钥加密和认证 | SSL 3.0 的相同 IV 问题 | BEAST 攻击 |
| 不校验解密结果 | Lucky13 攻击 | CBC padding oracle |
| 使用弱随机数 | Debian OpenSSL bug (2008) | 仅 32767 种可能的密钥 |
| 不验证证书链 | 各种 MITM 攻击 | 中间人攻击 |
| 不正确的签名验证 | 各种证书伪造 | 身份假冒 |
| 允许降级攻击 | POODLE (SSL 3.0降级) | 强制使用弱版本 |
| 时间侧信道 | SSH 密码长度推断 | 泄露密码长度 |

### 协议的防御层次

一个健壮的安全协议应该构建多层次防御：

```
第1层：传输安全
├── 加密（AES-256-GCM、CHACHA20-POLY1305）
├── 完整性（HMAC、GMAC）
├── 防重放（序列号、时间戳、nonce）
└── 前向安全性（ECDHE）

第2层：身份认证
├── 证书链（PKI、X.509）
├── 指纹验证（SSH Host Key、Signal Safety Number）
└── 多因子认证

第3层：协议健壮性
├── 版本协商保护
├── 参数验证
├── 常量时间比较（防止时序攻击）
└── 状态机严格性

第4层：实现安全
├── 内存安全（使用 Rust/Go 等安全语言）
├── 模糊测试（OSS-Fuzz, AFL）
├── 形式化验证（ProVerif, Tamarin）
└── 审计和漏洞奖励
```

---

## 安全协议的比较分析

### 综合对比

| 特性 | TLS 1.3 | IPSec (IKEv2) | SSH-2 | Signal Protocol |
|------|:-------:|:-------------:|:-----:|:--------------:|
| OSI 层 | 传输层 | 网络层 | 应用层 | 应用层 |
| 加密 | ✅ AEAD | ✅ AEAD | ✅ AEAD | ✅ AEAD |
| 前向安全性 | ✅ | ✅ | ✅ | ✅ ✅ |
| 未来安全性 | ❌ | ❌ | ❌ | ✅ |
| 身份认证 | PKI | 预共享密钥/证书 | 公钥/密码 | 指纹 |
| 防重放 | ✅ | ✅ | ✅ | ✅ |
| 延迟 | 1-RTT | 2-RTT | 2-RTT | 0-RTT |
| 密钥管理 | 会话级 | SA 级 | 会话级 | 异步 |
| 适用规模 | 数十亿 | 数百万 | 数千万 | 数十亿 |

### 性能对比（建立安全连接）

| 协议 | 时间 (ms) | 消息数 | 计算量 (CPU μs) |
|------|:--------:|:------:|:--------------:|
| TLS 1.3 (1-RTT) | 1-3 | 3 | 150-300 |
| IPSec IKEv2 | 5-15 | 4 | 500-1000 |
| SSH-2 | 5-10 | 6 | 400-800 |
| Signal (首次) | <1 | 1 | 100-200 |
| Signal (后续) | <0.1 | 0 | 1-5 |

---

## 实际应用案例

### HTTPS 部署状态（2024 年数据）

根据 SSL Labs 和 Let's Encrypt 的统计数据：

| 指标 | 数据 |
|------|:----:|
| 全球 HTTPS 覆盖率 | ~93% |
| TLS 1.3 支持率 | ~65% |
| TLS 1.2 支持率 | ~99% |
| TLS 1.1 及以下 | ~3%（且快速下降） |
| 使用 Let's Encrypt 证书的站点 | ~3亿 |
| 平均证书有效期 | 90天（Let's Encrypt）/ 1年（商业CA） |
| HSTS 预加载列表中的站点 | ~15万 |

### VPN 部署模式对比

| 模式 | 加密 | 性能损耗 | 部署复杂度 | 推荐场景 |
|------|:----:|:-------:|:---------:|----------|
| IPSec IKEv2 | AES-256-GCM | 5-10% | 高 | 站点到站点 |
| WireGuard | CHACHA20-POLY1305 | 1-3% | 低 | 个人/小型团队 |
| OpenVPN (TLS) | AES-256-GCM | 10-15% | 中 | 企业远程访问 |
| Tailscale (基于 WireGuard) | CHACHA20-POLY1305 | 1-3% | 极低 | 零信任网络 |

---

## 参考资源

### 标准文档

- RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3
- RFC 4301: Security Architecture for the Internet Protocol (IPSec)
- RFC 4251: The Secure Shell (SSH) Protocol Architecture
- Signal Protocol Specification: https://signal.org/docs/

### 推荐阅读

- 《SSL/TLS 与密码学基础》- 深入理解 HTTPS 协议栈
- 《Applied Cryptography》- Bruce Schneier
- 《Real-World Cryptography》- David Wong
- 《Serious Cryptography》- Jean-Philippe Aumasson

### 工具

- **SSL Labs**: https://www.ssllabs.com/ (在线 TLS 配置评估)
- **testssl.sh**: 命令行 TLS 测试工具
- **Wireshark**: 协议分析和抓包
- **OpenSSL speed**: 基准测试工具

