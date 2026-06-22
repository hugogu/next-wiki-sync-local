---
title: "金融行业常见缩略词"
path: "financial/acronyms"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:11.101Z"
---
# 金融行业常见缩略词完全指南

> 本文系统梳理金融行业核心缩略词，涵盖反洗钱、支付清算、银行监管、国际贸易四大领域，为金融从业者和技术人员提供快速参考。

---

## 目录

1. [反洗钱与合规监管](#一-反洗钱与合规监管)
2. [支付清算体系](#二-支付清算体系)
3. [银行与国际组织](#三-银行与国际组织)
4. [支付技术与标准](#四-支付技术与标准)
5. [制裁与风险管理](#五-制裁与风险管理)
6. [缩略词速查表](#六-缩略词速查表)
7. [参考资源](#七-参考资源)

---

## 一、反洗钱与合规监管

### 1.1 AML / BSA — 反洗钱与银行保密法

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **AML** | Anti-Money Laundering | 反洗钱。指金融机构为防止洗钱活动而建立的一系列政策、程序和控制措施。 |
| **BSA** | Bank Secrecy Act of 1970 | 银行保密法。美国1970年通过的法律，要求金融机构协助政府侦查和防止洗钱活动。 |
| **FinCEN** | Financial Crimes Enforcement Network | 金融犯罪执法网络。美国财政部下属机构，负责执行BSA、收集和分析金融情报。 |

**AML/BSA 核心要求：**

- **客户身份识别（CDD）**：验证客户身份，了解业务性质
- **交易监控**：对可疑交易进行实时监控和报告
- **可疑活动报告（SAR）**：发现可疑交易后向FinCEN报告
- **记录保存**：保留交易记录至少5年

> 💡 **实践提示**：在设计金融系统时，AML模块必须与核心交易系统深度集成，确保每笔交易都能追溯到客户身份和资金来源。AML规则引擎需要支持实时风控评分和动态阈值调整。

### 1.2 KYC — 了解你的客户

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **KYC** | Know Your Customer | 了解你的客户。金融机构在建立业务关系前必须完成的客户尽职调查流程。 |

**KYC 的三个层次：**

1. **基础KYC（CIP）**：验证客户身份（姓名、地址、证件号码）
2. **标准尽职调查（CDD）**：了解客户业务性质、资金来源、交易目的
3. **强化尽职调查（EDD）**：针对高风险客户（政治敏感人物、高风险国家等）进行更深入的调查

**KYC 在技术系统中的落地：**

- 身份验证接口：对接政府数据库、第三方身份验证服务
- 风险评分模型：基于客户国籍、职业、交易模式计算风险等级
- 持续监控：客户信息变更时自动触发重新评估
- 文档管理：安全存储KYC文档，支持审计追踪

### 1.3 FATF — 反洗钱金融行动特别工作组

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **FATF** | Financial Action Task Force | 反洗钱金融行动特别工作组。成立于1989年的政府间组织，制定国际反洗钱和反恐融资标准。 |

**FATF 核心职能：**

- 发布《40项建议》和《9项特别建议》，构成国际反洗钱标准框架
- 对成员国进行互评估，检查标准执行情况
- 发布高风险国家/地区名单（"灰名单"和"黑名单"）
- 推动全球反洗钱监管趋同

> ⚠️ **踩坑记录**：与FATF灰名单国家（如缅甸、叙利亚等）的金融机构进行交易时，必须启动强化尽职调查，否则可能面临监管处罚。系统设计时应内置国家风险等级自动识别功能。

---

## 二、支付清算体系

### 2.1 RTGS — 实时全额结算系统

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **RTGS** | Real Time Gross Settlement | 实时全额结算。每笔交易单独实时结算，不与其他交易轧差，消除结算风险。 |

**RTGS 的核心特征：**

- **实时性**：交易发起后立即结算，无延迟
- **全额结算**：逐笔结算，不进行净额轧差
- **最终性**：一旦结算完成，不可撤销
- **央行参与**：通常由中央银行运营，使用央行货币结算

**主要国家RTGS系统：**

| 国家/地区 | RTGS系统名称 | 运营机构 |
|-----------|-------------|---------|
| 美国 | Fedwire | 美联储 |
| 欧盟 | TARGET2 | 欧洲央行 |
| 英国 | CHAPS | 英格兰银行 |
| 中国 | HVPS（大额支付系统） | 中国人民银行 |
| 日本 | BOJ-NET | 日本银行 |
| 新加坡 | MEPS+ | 新加坡金融管理局 |

**RTGS vs DNS（净额结算系统）对比：**

| 维度 | RTGS | DNS |
|------|------|-----|
| 结算方式 | 逐笔全额 | 多笔轧差净额 |
| 结算速度 | 实时 | 定时（通常日终） |
| 流动性需求 | 高 | 低 |
| 结算风险 | 无 | 存在对手方风险 |
| 适用场景 | 大额、紧急支付 | 小额、批量支付 |

> 💡 **架构设计经验**：在跨境支付系统设计中，RTGS用于大额资金转移（如银行间拆借、证券交易结算），而DNS用于日常零售支付。混合架构可以同时满足效率和安全性需求。

### 2.2 ACH — 自动清算所

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **IAT** | International ACH Transaction | 国际ACH交易。通过ACH网络进行的跨境电子资金转账。 |
| **PE-ACH** | Pan European ACH | 泛欧洲自动清算所。覆盖多个欧洲国家的ACH网络，支持跨境零售支付。 |

**ACH 系统工作原理：**

1. **发起阶段**：付款方银行提交ACH文件（包含批量交易指令）
2. **清算阶段**：ACH运营商（如NACHA）对交易进行排序和分发
3. **结算阶段**：通过央行系统或双边账户进行资金结算

**ACH 交易类型：**

- **借记（Debit）**：从收款方账户扣款（如水电费自动扣款）
- **贷记（Credit）**：向收款方账户存入资金（如工资发放）

> 💡 **实践提示**：ACH系统通常采用批量处理模式，日终结算。在设计系统时，需要考虑T+N的到账时效，并在用户界面明确展示预计到账时间。

### 2.3 CHIPS — 清算所银行间支付系统

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **CHIPS** | Clearing House Interbank Payments System | 清算所银行间支付系统。美国最大的私营大额美元支付系统，处理全球约95%的国际美元交易。 |

**CHIPS 核心特点：**

- **净额结算**：采用实时净额结算（RTNS）模式，大幅降低流动性需求
- **日终结算**：通过Fedwire与美联储进行最终结算
- **全球覆盖**：连接全球主要银行，是美元跨境支付的核心基础设施
- **日均交易量**：超过50万笔，金额超过1.5万亿美元

**CHIPS 运作流程：**

```
付款银行 → CHIPS → 收款银行
                ↓
         日终通过Fedwire结算净额
```

> ⚠️ **踩坑记录**：CHIPS的营业时间为美国东部时间工作日9:00-17:00（夏令时）/9:00-16:30（冬令时）。跨时区系统设计时必须考虑CHIPS的营业窗口，避免在非营业时间提交美元大额支付指令。

### 2.4 SEPA — 单一欧元支付区

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **SEPA** | Single Euro Payments Area | 单一欧元支付区。欧盟建立的统一零售支付区，使欧元跨境支付与境内支付一样便捷廉价。 |

**SEPA 核心方案：**

| 方案 | 用途 | 特点 |
|------|------|------|
| SEPA Credit Transfer (SCT) | 欧元贷记转账 | 1个工作日内到账 |
| SEPA Instant Credit Transfer (SCT Inst) | 即时转账 | 10秒内到账，24/7/365 |
| SEPA Direct Debit (SDD) | 直接借记 | 支持Core和B2B两种方案 |

**SEPA 的技术标准：**

- **IBAN**：国际银行账户号码，用于唯一标识SEPA区域内的银行账户
- **BIC**：银行识别码，用于路由支付指令
- **ISO 20022**：统一的XML消息格式标准

> 💡 **架构设计经验**：SEPA Instant（SCT Inst）要求支付系统在10秒内完成端到端处理，这对系统架构提出了极高要求。需要采用异步消息队列、分布式缓存和预验证机制来确保SLA。

### 2.5 SWIFT — 环球银行金融电信协会

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **SWIFT** | Society for Worldwide Interbank Financial Telecommunication | 环球银行金融电信协会。全球银行间金融消息传递网络，不直接处理资金，而是传递支付指令。 |

**SWIFT 的核心作用：**

- **消息传递**：提供安全、标准化的金融消息传输服务
- **标准制定**：定义MT和ISO 20022消息标准
- **全球覆盖**：连接200多个国家的11,000多家金融机构
- **不结算资金**：仅传递指令，实际结算通过央行或 correspondent banking 完成

**SWIFT MT vs ISO 20022：**

| 标准 | 消息类型 | 格式 | 现状 |
|------|---------|------|------|
| MT | MT103（单笔客户汇款） | 固定长度字段 | 逐步迁移中 |
| MT | MT202（银行间头寸调拨） | 固定长度字段 | 逐步迁移中 |
| ISO 20022 | pacs.008（客户贷记转账） | 结构化XML | 新标准 |
| ISO 20022 | pacs.009（头寸调拨） | 结构化XML | 新标准 |

> ⚠️ **踩坑记录**：SWIFT报文中的字段有严格的格式和长度限制。例如MT103的71A栏（费用明细）只能填OUR/BEN/SHA，填错会导致报文被退回。系统集成时必须严格校验字段格式。

---

## 三、银行与国际组织

### 3.1 BIS — 国际清算银行

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **BIS** | Bank for International Settlement | 国际清算银行。成立于1930年的国际金融机构，被称为"央行的央行"。 |

**BIS 核心职能：**

- **促进央行合作**：为各国央行提供对话和协调平台
- **金融稳定研究**：发布巴塞尔协议等国际金融监管标准
- **央行服务**：为央行提供银行服务（如外汇储备管理）
- **巴塞尔委员会**：制定银行资本充足率标准（Basel I/II/III）

### 3.2 OECD — 经济合作与发展组织

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **OECD** | Organization for Economic Co-operation and Development | 经济合作与发展组织。由38个市场经济体组成的政府间组织，致力于促进经济增长和贸易。 |

**OECD 在金融领域的作用：**

- **税收标准**：制定国际税收透明度标准（CRS共同申报准则）
- **反贿赂公约**：《反贿赂外国公职人员公约》
- **经济分析**：发布全球经济展望和金融稳定评估
- **白名单**：OECD税务合作合规名单影响金融机构的合规要求

### 3.3 ISO — 国际标准化组织

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **ISO** | International Standards Organization | 国际标准化组织。制定国际标准，金融领域的重要标准包括ISO 20022、ISO 4217（货币代码）等。 |

**金融领域核心ISO标准：**

| 标准编号 | 名称 | 应用 |
|---------|------|------|
| ISO 20022 | 金融业通用报文方案 | 支付、证券、贸易金融 |
| ISO 4217 | 货币代码 | 货币标识（如CNY、USD、EUR） |
| ISO 9362 | SWIFT/BIC代码 | 银行识别 |
| ISO 13616 | IBAN | 国际银行账户号码 |
| ISO 8583 | 金融交易卡消息 | 银行卡支付 |

### 3.4 UN/CEFACT — 联合国贸易便利化和电子业务中心

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **UN/CEFACT** | United Nations Centre for Trade Facilitation and Electronic Business | 联合国贸易便利化和电子业务中心。制定国际贸易和电子商务标准。 |

**UN/CEFACT 贡献：**

- **UN/EDIFACT**：联合国行政、商业和运输电子数据交换标准
- **ebXML**：电子商务XML标准
- **贸易便利化**：简化跨境贸易流程的国际标准

---

## 四、支付技术与标准

### 4.1 IBAN / BIC — 国际银行账户识别

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **IBAN** | International Bank Account Number | 国际银行账户号码。标准化的国际银行账户标识符，最多34个字符。 |
| **BIC** | Bank Identification Code | 银行识别码。又称SWIFT Code，用于唯一标识金融机构。 |

**IBAN 结构解析（以德国为例）：**

```
DE89 3704 0044 0532 0130 00
│  │  │         │
│  │  │         └── 账号（最多30位）
│  │  └──────────── 银行代码
│  └─────────────── 校验码（MOD-97-10算法）
└────────────────── 国家代码（ISO 3166-1 alpha-2）
```

**BIC 结构：**

```
4位银行代码 + 2位国家代码 + 2位地区代码 + 3位分行代码（可选）
示例：CHASUS33XXX（摩根大通纽约总行）
```

> 💡 **开发经验**：IBAN校验必须使用MOD-97-10算法，不能简单用正则表达式。错误的IBAN校验会导致支付指令被接收行拒绝，产生额外费用。建议在后端和前端都实现校验。

### 4.2 STP — 直通式处理

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **STP** | Straight Through Processing | 直通式处理。从交易发起到结算全程自动化，无需人工干预。 |

**STP 的核心价值：**

- **效率提升**：交易处理时间从数天缩短到数分钟
- **成本降低**：减少人工操作和纸质单据
- **错误减少**：消除人工录入错误
- **实时可见**：交易状态实时可查

**实现STP的技术要求：**

1. **标准化消息格式**：统一使用ISO 20022或FIX协议
2. **数据质量**：确保参考数据（如LEI、ISIN）的准确性
3. **系统互联**：API优先架构，支持实时消息交换
4. **异常处理**：自动识别异常并路由到人工处理队列

> 💡 **架构设计经验**：STP率（直通处理率）是衡量运营效率的关键指标。优秀系统的STP率应达到95%以上。提高STP率的关键是前端数据质量控制和参考数据管理（RDM）。

### 4.3 FX — 外汇

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **FX** | Foreign Exchange | 外汇。不同货币之间的兑换交易，是全球最大的金融市场。 |

**FX 市场的核心概念：**

- **即期交易（Spot）**：T+2交割的标准外汇交易
- **远期交易（Forward）**：约定未来日期按预定汇率交割
- **掉期交易（Swap）**：同时买入和卖出不同交割日的同种货币对
- **货币对（Currency Pair）**：如EUR/USD、USD/CNY

**FX 在支付系统中的应用：**

- **汇率管理**：实时获取市场汇率，支持即期、远期、掉期
- **货币兑换**：多币种账户之间的自动兑换
- **汇率锁定**：为客户提供汇率锁定服务（FX Forward）
- **风险对冲**：通过衍生品对冲汇率风险

### 4.4 XML — 可扩展标记语言

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **XML** | eXtensible Mark-up Language | 可扩展标记语言。金融行业广泛使用的数据交换格式，ISO 20022标准基于XML Schema。 |

**XML 在金融领域的应用：**

- **ISO 20022报文**：pacs、pain、camt等系列报文
- **SWIFT MX报文**：基于XML的新一代SWIFT报文
- **监管报送**：央行、监管机构要求的XML格式报告
- **合同文档**：ISDA主协议等法律文档的XML表示

> 💡 **开发经验**：处理ISO 20022 XML时，建议使用XML Schema验证（XSD）确保报文格式正确。Java生态中JAXB和XmlBeans是常用工具，Python中可用lxml和xmlschema库。

---

## 五、制裁与风险管理

### 5.1 OFAC — 外国资产控制办公室

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **OFAC** | Office of Foreign Assets Control | 外国资产控制办公室。美国财政部下属机构，负责执行经济和贸易制裁。 |

**OFAC 核心制裁名单：**

| 名单 | 说明 |
|------|------|
| **SDN List** | 特别指定国民名单。被制裁的个人、实体和船舶。 |
| **SSI List** | 行业制裁识别名单。特定行业的俄罗斯、委内瑞拉等实体。 |
| **FSE List** | 外国制裁规避者名单。帮助SDN规避制裁的外国个人和实体。 |
| **PLC List** | 被封锁人员名单。与恐怖主义和贩毒相关的个人。 |

**OFAC 合规的技术实现：**

1. **名单筛查**：实时比对交易对手、受益人、汇款人是否在制裁名单上
2. **模糊匹配**：处理姓名变体、拼写差异、别名等
3. **风险评分**：对匹配结果进行风险评分，减少误报
4. **人工复核**：高风险命中必须人工复核后才能放行
5. **审计记录**：保留所有筛查记录，支持监管检查

> ⚠️ **踩坑记录**：OFAC制裁名单更新频繁（有时每天多次），系统必须支持实时或准实时更新。使用静态名单副本进行筛查存在严重合规风险。建议使用专业制裁筛查服务（如Refinitiv World-Check、Dow Jones Risk & Compliance）。

### 5.2 SDN — 特别指定国民

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **SDN** | Specially Designated National | 特别指定国民。OFAC制裁名单上的个人、实体、组织和船舶，美国人士禁止与其交易。 |
| **FTO** | Foreign Terrorist Organization | 外国恐怖组织。美国国务院认定的恐怖组织名单。 |
| **SDNT** | Specially Designated Narcotics Traffickers | 特别指定毒品贩运者。与毒品贩运相关的制裁对象。 |

**SDN 筛查的关键技术点：**

- **多语言支持**：制裁名单包含多种语言的姓名变体
- **模糊匹配算法**：Levenshtein距离、Jaro-Winkler、Soundex等
- **实体解析**：区分同名不同人（如"John Smith"可能对应多个实体）
- **实时更新**：名单更新后必须在业务时间窗口内同步到生产系统

### 5.3 USA PATRIOT ACT — 美国爱国者法案

| 缩略词 | 全称 | 说明 |
|--------|------|------|
| **USA PATRIOT ACT** | Uniting and Strengthening America by Providing Appropriate Tools to Intercept and Obstruct Terrorism Act of 2001 | 2001年美国爱国者法案。911事件后通过的反恐法律，大幅扩展了政府监控和金融监管权力。 |

**USA PATRIOT ACT 对金融机构的影响：**

- **第311条**：赋予财政部禁止外国银行接入美国金融体系的权力
- **第312条**：要求对海外代理账户进行强化尽职调查
- **第313条**：禁止与空壳银行建立代理关系
- **第314条**：促进金融机构之间的信息共享
- **第326条**：规定客户身份验证（CIP）要求

---

## 六、缩略词速查表

### 按领域分类

#### 反洗钱与合规

| 缩略词 | 全称 | 中文 |
|--------|------|------|
| AML | Anti-Money Laundering | 反洗钱 |
| BSA | Bank Secrecy Act of 1970 | 银行保密法 |
| KYC | Know Your Customer | 了解你的客户 |
| FATF | Financial Action Task Force | 反洗钱金融行动特别工作组 |
| FinCEN | Financial Crimes Enforcement Network | 金融犯罪执法网络 |

#### 支付清算

| 缩略词 | 全称 | 中文 |
|--------|------|------|
| RTGS | Real Time Gross Settlement | 实时全额结算 |
| ACH | Automated Clearing House | 自动清算所 |
| IAT | International ACH Transaction | 国际ACH交易 |
| PE-ACH | Pan European ACH | 泛欧洲自动清算所 |
| CHIPS | Clearing House Interbank Payments System | 清算所银行间支付系统 |
| SEPA | Single Euro Payments Area | 单一欧元支付区 |
| STP | Straight Through Processing | 直通式处理 |

#### 银行识别与国际组织

| 缩略词 | 全称 | 中文 |
|--------|------|------|
| BIC | Bank Identification Code | 银行识别码 |
| IBAN | International Bank Account Number | 国际银行账户号码 |
| BIS | Bank for International Settlement | 国际清算银行 |
| OECD | Organization for Economic Co-operation and Development | 经济合作与发展组织 |
| ISO | International Standards Organization | 国际标准化组织 |
| UN/CEFACT | United Nations Centre for Trade Facilitation and Electronic Business | 联合国贸易便利化和电子业务中心 |

#### 通信与消息

| 缩略词 | 全称 | 中文 |
|--------|------|------|
| SWIFT | Society for Worldwide Interbank Financial Telecommunication | 环球银行金融电信协会 |
| XML | eXtensible Mark-up Language | 可扩展标记语言 |

#### 制裁与风险管理

| 缩略词 | 全称 | 中文 |
|--------|------|------|
| OFAC | Office of Foreign Assets Control | 外国资产控制办公室 |
| SDN | Specially Designated National | 特别指定国民 |
| FTO | Foreign Terrorist Organization | 外国恐怖组织 |
| SDNT | Specially Designated Narcotics Traffickers | 特别指定毒品贩运者 |
| USA PATRIOT ACT | Uniting and Strengthening America by Providing Appropriate Tools Required to Intercept and Obstruct Terrorism Act of 2001 | 美国爱国者法案 |

#### 其他

| 缩略词 | 全称 | 中文 |
|--------|------|------|
| FX | Foreign Exchange | 外汇 |
| GO | Gateway Operator | 网关运营商 |
| FGO | Foreign Gateway Operator | 外国网关运营商 |

---

## 七、参考资源

- [NACHA International Payments Acronyms](https://www.nacha.org/content/international-payments-acronyms)
- [SWIFT Standards](https://www.swift.com/standards)
- [FATF Recommendations](https://www.fatf-gafi.org/recommendations.html)
- [BIS Basel Framework](https://www.bis.org/basel_framework/)
- [ISO 20022 Universal Financial Industry Message Scheme](https://www.iso20022.org/)
- [OFAC Sanctions Programs](https://home.treasury.gov/policy-issues/financial-sanctions/sanctions-programs-and-country-information)
- [SEPA - European Payments Council](https://www.europeanpaymentscouncil.eu/)
- [CHIPS - The Clearing House](https://www.theclearinghouse.org/payments/chips)

---

> 📌 **最后更新**：2026年4月 | **维护者**：Hugo Gu | **分类**：金融知识库

