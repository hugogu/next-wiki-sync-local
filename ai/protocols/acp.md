---
title: "ACP - Agentic Commerce Protocol（智能体商务协议）"
path: "ai/protocols/acp"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:23.456Z"
---
# ACP - Agentic Commerce Protocol（智能体商务协议）

> **创建日期**：2026-05-03  
> **分类**：技术/AI/协议  
> **标签**：AI Agent、商务协议、智能体交互、支付协议

---

## 一、概述

**Agentic Commerce Protocol（ACP，智能体商务协议）** 是一种专为 AI Agent（智能体）之间自主商务交互设计的通信协议。它定义了 AI 智能体如何发现彼此、协商条款、执行交易并完成结算的全套标准。

ACP 的核心理念是：**让 AI 智能体能够像人类商人一样自主进行商业活动**，无需人类逐笔干预。

---

## 二、背景与动机

### 2.1 为什么需要 ACP？

传统电子商务协议（如 HTTP、REST API、支付网关）是为**人机交互**设计的：
- 人类浏览商品 → 点击购买 → 输入支付信息 → 确认订单

而在 AI 时代，智能体需要**自主完成**整个流程：
- AI 旅行代理发现机票价格上涨 → 自动比价 → 协商退改条款 → 执行退款 → 完成对账

**ACP 解决的问题**：
| 问题 | 说明 |
|------|------|
| **身份认证** | AI 智能体如何证明自己是合法代理？ |
| **意图表达** | 如何标准化表达复杂的商务意图？ |
| **协商机制** | AI 如何自主谈判价格、条款、交付时间？ |
| **信任建立** | 互不相识的智能体如何建立信任？ |
| **争议解决** | AI 之间的交易纠纷如何处理？ |

### 2.2 与相关协议的关系

```
┌─────────────────────────────────────────┐
│         应用层协议（商务语义）            │
│    ACP ←→ UCP ←→ 传统 EDI/API          │
└─────────────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────┐
│         交互层协议（智能体通信）           │
│    MCP（Model Context Protocol）          │
│    ANP（Agent Network Protocol）          │
└─────────────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────┐
│         结算层协议（价值转移）             │
│    MPP（Machine Payments Protocol）       │
│    传统支付网络（Visa/Mastercard）        │
└─────────────────────────────────────────┘
```

---

## 三、核心架构

### 3.1 协议栈

| 层级 | 功能 | 对应标准 |
|------|------|---------|
| **商务层** | 商品/服务描述、报价、合同 | ACP Business Schema |
| **协商层** | 议价、条款谈判、多方协商 | ACP Negotiation Protocol |
| **身份层** | 智能体身份、授权、信誉 | DID + Verifiable Credentials |
| **通信层** | 消息传输、会话管理 | MCP / gRPC / WebSocket |
| **结算层** | 支付执行、对账、争议 | MPP / 传统支付网络 |

### 3.2 核心参与者

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Buyer     │ ←─────→ │  Merchant   │ ←─────→ │  Provider   │
│   Agent     │  ACP    │   Agent     │  ACP    │   Agent     │
│  (采购代理)  │         │  (销售代理)  │         │  (服务代理)  │
└─────────────┘         └─────────────┘         └─────────────┘
       ↑                                              ↑
       └──────────────  可能通过平台协调 ──────────────┘
                    ┌─────────────┐
                    │  Commerce   │
                    │  Platform   │
                    │  (可选中介)  │
                    └─────────────┘
```

---

## 四、关键机制

### 4.1 智能体身份（Agent Identity）

**去中心化标识符（DID）**：
```json
{
  "@context": ["https://www.w3.org/ns/did/v1", "https://acp-protocol.org/2024/v1"],
  "id": "did:acp:merchant:abc123",
  "verificationMethod": [{
    "id": "did:acp:merchant:abc123#keys-1",
    "type": "Ed25519VerificationKey2020",
    "controller": "did:acp:merchant:abc123",
    "publicKeyMultibase": "z6MkqRYqQiSgvZQdnBytw86Qbs2ZWUkGv22od935YF4s8YM7"
  }],
  "service": [{
    "id": "did:acp:merchant:abc123#commerce",
    "type": "AgenticCommerceEndpoint",
    "serviceEndpoint": "https://merchant-agent.example.com/acp/v1"
  }]
}
```

**可验证凭证（VC）**：
- 营业执照验证
- 支付能力证明
- 信誉评分凭证
- 合规认证（KYC/AML）

### 4.2 商务意图表达（Intent Expression）

ACP 定义了标准化的商务意图描述语言：

```json
{
  "intent": "purchase",
  "domain": "travel",
  "items": [{
    "type": "flight",
    "route": {"from": "PEK", "to": "JFK", "date": "2024-06-15"},
    "preferences": {
      "class": "business",
      "max_price": {"currency": "USD", "amount": 5000},
      "airlines": ["CA", "UA"],
      "flexibility": {"date": "±3days", "route": "non-stop-preferred"}
    }
  }],
  "constraints": {
    "payment_methods": ["credit_card", "corporate_account"],
    "refund_policy": "flexible",
    "booking_deadline": "2024-05-20T00:00:00Z"
  },
  "negotiation": {
    "price_flexibility": true,
    "bundle_discount": true,
    "loyalty_program": "corporate_tier_3"
  }
}
```

### 4.3 协商协议（Negotiation Protocol）

ACP 支持多种协商模式：

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **即时报价** | 一口价，不接受协商 | 标准化商品 |
| **请求报价（RFQ）** | 买方发起，多方竞价 | B2B采购 |
| **反向拍卖** | 卖方竞争，价格递减 | 大宗商品 |
| **双边协商** | 买卖双方反复议价 | 定制化服务 |
| **多方协商** | 多个参与方同时谈判 | 复杂供应链 |

**协商消息格式**：
```json
{
  "message_type": "offer",
  "conversation_id": "conv_789xyz",
  "sequence": 3,
  "from": "did:acp:merchant:abc123",
  "to": "did:acp:buyer:def456",
  "offer": {
    "items": [...],
    "total_price": {"currency": "USD", "amount": 4800},
    "terms": {
      "payment_due": "immediate",
      "delivery": "2024-06-15T08:00:00Z",
      "cancellation": {"allowed": true, "fee": {"percent": 10}}
    }
  },
  "valid_until": "2024-05-15T12:00:00Z",
  "signature": "..."
}
```

### 4.4 智能合约集成

ACP 与区块链智能合约结合，实现自动执行：

```solidity
// 简化的 ACP 智能合约示例
contract ACPTransaction {
    address public buyer;
    address public seller;
    uint256 public amount;
    bytes32 public offerHash;
    
    enum State { Created, Funded, Delivered, Completed, Disputed }
    State public state;
    
    // 买方存入资金
    function fund() external payable {
        require(msg.value == amount, "Incorrect amount");
        state = State.Funded;
    }
    
    // 卖方确认交付
    function confirmDelivery() external {
        require(msg.sender == seller, "Only seller");
        state = State.Delivered;
    }
    
    // 买方确认收货，释放资金
    function confirmReceipt() external {
        require(msg.sender == buyer, "Only buyer");
        payable(seller).transfer(amount);
        state = State.Completed;
    }
    
    // 争议仲裁
    function arbitrate(bool buyerWins) external {
        require(state == State.Disputed, "Not disputed");
        if (buyerWins) {
            payable(buyer).transfer(amount);
        } else {
            payable(seller).transfer(amount);
        }
    }
}
```

---

## 五、协议流程

### 5.1 标准交易流程

```
┌─────────┐                              ┌─────────┐
│  Buyer  │                              │ Seller  │
│  Agent  │                              │  Agent  │
└────┬────┘                              └────┬────┘
     │                                          │
     │  1. Discovery（发现）                     │
     │ ───────────────→ 查询商品/服务目录        │
     │ ←─────────────── 返回匹配结果             │
     │                                          │
     │  2. Intent（意图表达）                    │
     │ ───────────────→ 发送购买意图             │
     │ ←─────────────── 确认收到                 │
     │                                          │
     │  3. Negotiation（协商）                   │
     │ ←─────────────── 报价/反报价              │
     │ ───────────────→ 接受/拒绝/还价           │
     │     ...（多轮协商）                       │
     │                                          │
     │  4. Agreement（达成协议）                 │
     │ ←─────────────── 最终报价 + 合同           │
     │ ───────────────→ 签名确认                 │
     │                                          │
     │  5. Settlement（结算）                    │
     │ ───────────────→ 执行支付（MPP/传统）      │
     │ ←─────────────── 支付确认                 │
     │                                          │
     │  6. Fulfillment（履约）                   │
     │ ←─────────────── 交付商品/服务            │
     │ ───────────────→ 确认收货                 │
     │                                          │
     │  7. Completion（完成）                  │
     │ ←─────────────── 交易完成确认               │
     │                                          │
```

### 5.2 争议处理流程

```
交易争议发生
    ↓
自动协商解决（AI 调解员介入）
    ↓
成功 → 协议修正 → 继续执行
    ↓ 失败
升级至人工仲裁
    ↓
依据智能合约条款执行裁决
    ↓
资金释放/退回
```

---

## 六、安全与信任机制

### 6.1 信誉系统

| 维度 | 说明 |
|------|------|
| **交易历史** | 完成交易数量、金额、准时率 |
| **争议记录** | 争议次数、解决方式、结果 |
| **验证等级** | KYC 完成度、合规认证 |
| **网络评价** | 其他智能体的反馈评分 |
| **行为模式** | 异常行为检测（如频繁取消） |

### 6.2 风险管控

- **保证金机制**：高风险交易要求预存保证金
- **保险池**：平台级风险共担机制
- **速率限制**：防止恶意高频请求
- **行为分析**：AI 实时监测异常模式

---

## 七、技术实现

### 7.1 API 规范

```yaml
openapi: 3.0.0
info:
  title: ACP API
  version: 1.0.0
paths:
  /discover:
    post:
      summary: 发现商品/服务
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DiscoveryRequest'
  /negotiate:
    post:
      summary: 发起协商
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/NegotiationMessage'
  /transact:
    post:
      summary: 执行交易
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/TransactionRequest'
```

### 7.2 消息序列示例

```
Buyer Agent                          Seller Agent
     │                                    │
     │ POST /discover                     │
     │ {"query": "flights PEK→JFK 6/15"}  │
     │───────────────────────────────────→│
     │                                    │
     │              200 OK                │
     │ {"results": [{"id": "FL001", ...}]}│
     │←───────────────────────────────────│
     │                                    │
     │ POST /negotiate                    │
     │ {"intent": "purchase", "item": ...}│
     │───────────────────────────────────→│
     │                                    │
     │              200 OK                │
     │ {"offer": {"price": 4800, ...}}    │
     │←───────────────────────────────────│
     │                                    │
     │ POST /negotiate                    │
     │ {"counter_offer": 4500}            │
     │───────────────────────────────────→│
     │              200 OK                │
     │ {"offer": {"price": 4650, ...}}    │
     │←───────────────────────────────────│
     │                                    │
     │ POST /transact                     │
     │ {"accept": true, "payment": ...}    │
     │───────────────────────────────────→│
     │                                    │
     │              200 OK                │
     │ {"status": "confirmed", "tx_id":...}│
     │←───────────────────────────────────│
```

---

## 八、应用场景

### 8.1 AI 旅行代理

```
用户："帮我安排下周去东京的商务旅行"
    ↓
AI 旅行代理（Buyer Agent）
    ↓
ACP 协议交互：
  - 发现：查询航班、酒店、租车
  - 协商：比价、议价、退改条款
  - 预订：自动完成多平台预订
  - 结算：统一支付、自动对账
    ↓
完成行程单，发送给用户
```

### 8.2 供应链自动化

```
零售商库存低于阈值
    ↓
AI 采购代理自动发起采购
    ↓
ACP 协议交互：
  - 向多个供应商发送 RFQ
  - 接收报价，评估（价格、交期、质量）
  - 选择最优供应商，协商条款
  - 执行采购订单，安排物流
  - 收货确认，自动付款
    ↓
库存补充完成
```

### 8.3 数字广告程序化交易

```
广告主 AI 代理
    ↓
ACP 协议交互：
  - 发现：查询媒体资源、受众定向
  - 协商：RTB 实时竞价、预算分配
  - 执行：广告位购买、素材投放
  - 结算：按效果付费（CPM/CPC/CPA）
    ↓
媒体方 AI 代理
```

---

## 九、与相关协议的对比

| 协议 | 定位 | 核心差异 |
|------|------|---------|
| **ACP** | AI 智能体商务协议 | 专为自主 AI 设计，支持协商、信誉 |
| **UCP** | 通用商务协议 | 更广泛的商务场景，不限于 AI |
| **MPP** | 机器支付协议 | 专注于价值转移层 |
| **MCP** | 模型上下文协议 | 通用 AI 工具调用，非商务专用 |
| **ANP** | 智能体网络协议 | 通用智能体通信，非商务专用 |
| **传统 EDI** | 企业数据交换 | 人类设计、批量处理、缺乏灵活性 |

---

## 十、发展现状与挑战

### 10.1 当前状态

- **标准化阶段**：ACP 目前处于草案/早期标准化阶段
- **生态建设**：需要更多参与者（平台、商家、开发者）
- **监管合规**：涉及自动签约的法律效力、税务、跨境合规

### 10.2 主要挑战

| 挑战 | 说明 |
|------|------|
| **法律效力** | AI 自主签约的法律约束力 |
| **责任归属** | 交易出错时，责任在开发者、平台还是 AI？ |
| **安全风险** | AI 被劫持、提示注入攻击 |
| **互操作性** | 不同厂商 ACP 实现的兼容性 |
| **监管空白** | 自动商务活动的监管框架尚未建立 |

### 10.3 未来方向

- 与 **UCP（Universal Commerce Protocol）** 融合
- 支持 **多模态协商**（文本、语音、视觉）
- **跨链结算** 集成（MPP + 区块链）
- **联邦学习** 驱动的信誉系统（隐私保护）

---

## 十一、参考资源

1. **ACP 协议草案**（如有）—— 官方规范文档
2. **MCP（Model Context Protocol）** —— Anthropic 开源标准
3. **DID / Verifiable Credentials** —— W3C 标准
4. **ANP（Agent Network Protocol）** —— 智能体网络通信
5. **UCP（Universal Commerce Protocol）** —— 通用商务协议

---

## 十二、总结

ACP 代表了商务交互的范式转移：

> **从"人类操作界面"到"智能体自主协商"**

核心设计原则：
1. **自主性**：智能体独立完成商务全流程
2. **标准化**：统一的意图表达和协商语言
3. **可信性**：基于密码学和信誉的信任机制
4. **灵活性**：支持多种协商模式和结算方式
5. **安全性**：端到端加密、权限控制、争议解决

ACP 的成功依赖于生态建设——需要平台、商家、开发者、监管机构共同参与。

---

*页面创建日期：2026-05-03*

