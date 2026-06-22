---
title: "可观测性体系概述"
path: "tech/observability/overview"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:17.343Z"
---
# 可观测性体系概述

可观测性（Observability）是指通过系统的外部输出（指标、日志、追踪）推断其内部状态的能力。在分布式系统中，可观测性是**诊断问题、优化性能、保障可靠性**的核心手段。可观测性不是"监控的升级版"，而是**理解系统行为的方式**——好的可观测性设计让你在问题发生前感知风险，在问题发生时快速定位，在问题发生后复盘改进。

本文系统性地介绍可观测性的三大支柱（Metrics/Logs/Traces）、技术栈选型、黄金信号、告警设计、成本优化以及 Hugo 在实际项目中的踩坑经验与内部约定。

---

## 一、可观测性的三大支柱

### 1.1 指标（Metrics）

指标的特质是**可聚合**——将大量原始数据压缩为统计量，便于趋势分析和告警触发。

#### 核心指标类型

| 类型 | 说明 | 示例 |
|------|------|------|
| **计数器（Counter）** | 单调递增，只增不减 | 请求总数、错误总数、处理订单数 |
| **仪表盘（Gauge）** | 当前瞬时值，可上下波动 | CPU 使用率、内存占用、队列深度、连接数 |
| **直方图（Histogram）** | 分布统计，分桶计数 | 请求延迟分布、响应体大小分布 |
| **汇总（Summary）** | 客户端计算的滑动窗口分位数 | P50/P95/P99 延迟（客户端预计算） |

**Hugo 的踩坑记录**：早期项目使用 Summary 类型计算 P99，发现不同实例的滑动窗口不一致，导致聚合后的 P99 偏差很大。后来统一改用 Histogram + 服务端聚合，虽然存储成本略高，但数据一致性更好。

#### 标签维度设计原则

标签（Label/Tag）是指标的多维分析基础，设计不当会导致"指标爆炸"（Cardinality Explosion）。

**推荐的三维标签体系**：

```
what  →  指标名称（http_requests_total）
where →  位置维度（service=payment, region=ap-southeast-1）
which →  细分维度（method=POST, endpoint=/api/v1/pay, status=200）
```

**高基数陷阱**：
- ❌ 用户 ID、订单 ID、IP 地址作为标签 → 每个唯一值产生一条时间序列
- ❌ 时间戳作为标签 → 无限基数
- ❌ 未限制的 URL 路径 → `/users/12345/profile` 和 `/users/67890/profile` 变成不同序列

**Hugo 的内部约定**：
- 用户相关维度使用**分桶标签**：`user_tier=free|premium|enterprise` 而非 `user_id=xxx`
- URL 路径规范化：将动态 ID 替换为占位符 `/users/{id}/profile`
- 基数上限监控：单个指标的序列数超过 10,000 自动触发告警

#### 采样策略

高频场景下需要权衡精度与成本：

| 策略 | 适用场景 | 实现方式 |
|------|---------|---------|
| **全量采集** | 核心业务指标（订单、支付） | 无采样，100% 上报 |
| **时间分片** | 高频计数器（HTTP 请求） | 每 10 秒聚合为 1 个数据点 |
| **概率采样** | 非关键指标（健康检查） | 只采集 1% 样本 |
| **自适应采样** | 流量波动大的场景 | 低流量时全量，高流量时降采样 |

### 1.2 日志（Logs）

日志的特质是**不可聚合但高维度**——保留最丰富的上下文信息，适合根因分析。

#### 结构化日志规范

**Hugo 团队强制要求 JSON 格式结构化日志**，示例：

```json
{
  "timestamp": "2026-04-20T10:15:30.123Z",
  "level": "ERROR",
  "service": "payment-service",
  "trace_id": "abc123def456",
  "span_id": "span-789",
  "thread": "http-worker-3",
  "message": "订单支付处理失败",
  "context": {
    "order_id": "ORD-2026-001",
    "user_id": "USR-8888",
    "amount": 199.99,
    "currency": "CNY",
    "payment_method": "alipay"
  },
  "error": {
    "type": "PaymentGatewayTimeout",
    "message": "Gateway response timeout after 30s",
    "stack_trace": "..."
  }
}
```

#### 日志级别使用规范

| 级别 | 使用场景 | 生产环境保留策略 |
|------|---------|----------------|
| **ERROR** | 需要人工介入的异常 | 永久保留 |
| **WARN** | 潜在问题但不影响主流程 | 保留 90 天 |
| **INFO** | 关键业务事件 | 保留 30 天 |
| **DEBUG** | 开发调试信息 | 默认不采集，问题排查时动态开启 |
| **TRACE** | 最详细的调用链信息 | 仅开发环境使用 |

**Hugo 的踩坑记录**：
- 曾有一个服务在循环中打 DEBUG 日志，生产环境忘记关闭，一天产生 2TB 日志，导致日志系统雪崩。现在所有服务的日志级别通过配置中心统一管控，禁止代码中硬编码日志级别。
- 另一个教训：日志中打印了完整的 SQL 语句（含参数），导致敏感数据泄露。现在所有 SQL 参数在日志中统一脱敏处理。

#### 上下文传播与关联

同一线程/请求内的所有日志必须共享以下上下文：

```
请求级上下文（贯穿全链路）：
  - trace_id: 链路追踪 ID
  - request_id: 请求唯一标识
  - user_id: 用户标识（脱敏）
  - session_id: 会话标识

服务级上下文（单次调用内）：
  - service_name: 服务名
  - instance_id: 实例标识
  - version: 服务版本
```

**实现方式**：使用 MDC（Mapped Diagnostic Context）或 ThreadLocal 存储，在日志框架中自动注入。

#### 敏感信息脱敏规则

| 数据类型 | 脱敏方式 | 示例 |
|---------|---------|------|
| 身份证号 | 保留前3后4 | `110***********1234` |
| 银行卡号 | 保留前6后4 | `622202****8888` |
| 手机号 | 保留前3后4 | `138****8888` |
| 密码/Token | 完全替换 | `[REDACTED]` |
| 邮箱 | 保留域名 | `***@gmail.com` |

**Hugo 的内部约定**：脱敏逻辑在日志输出层统一处理，不允许业务代码自行处理，避免遗漏。

### 1.3 追踪（Traces）

追踪的特质是**因果关联**——还原请求的完整执行路径，定位延迟瓶颈和失败节点。

#### 核心概念

| 概念 | 说明 |
|------|------|
| **Trace** | 一个端到端请求的完整链路 |
| **Span** | 链路中的一个工作单元，包含起止时间、操作名、标签、日志 |
| **Span Context** | 跨服务传递的上下文（Trace ID、Span ID、采样标志） |
| **Baggage** | 随追踪上下文传递的键值对数据（慎用，有传播开销） |

#### 采样策略详解

| 策略 | 原理 | 适用场景 |
|------|------|---------|
| **头部采样（Head-based）** | 请求入口处决定是否采样 | 简单、低开销，适合均匀采样 |
| **尾部采样（Tail-based）** | 收集完整链路后根据规则过滤 | 保留异常链路，丢弃正常链路 |
| **概率采样** | 按固定比例随机采样 | 通用场景，如 1% 采样率 |
| **速率限制采样** | 每秒最多采集 N 条 | 突发流量场景 |

**Hugo 的项目经验**：
- 支付链路使用**尾部采样**——只保留错误、超时、延迟 > 2s 的链路，正常请求不采集追踪。这样存储成本降低 95%，但问题链路 100% 保留。
- 普通 API 服务使用**头部概率采样 1%** + **错误强制采样**（任何错误自动全量采集）。

#### 自动埋点与关键路径覆盖

**必须追踪的关键路径**：
1. 外部 HTTP/gRPC 调用
2. 数据库访问（SQL 执行时间）
3. 消息队列发送/接收
4. 缓存访问（Redis/Memcached）
5. 第三方 API 调用

**Hugo 的踩坑记录**：
- 早期只追踪了 HTTP 调用，忽略了数据库查询，导致一个 N+1 查询问题花了 4 小时才定位。现在数据库访问强制埋点，且慢查询（> 500ms）自动标记为错误 Span。
- 另一个教训：消息队列消费没有传递 Trace Context，导致异步流程成为追踪盲区。现在所有消息格式强制包含 `trace_id` 和 `span_id` 字段。

### 1.4 三大支柱的协同工作模型

```
          ┌─────────────┐
          │   告警触发    │
          └──────┬──────┘
                 │
    ┌────────────┼────────────┐
    ↓            ↓            ↓
┌───────┐   ┌────────┐   ┌─────────┐
│ Metrics │   │  Logs   │   │ Traces  │
│ (什么)  │   │ (哪里)  │   │ (哪个)  │
│ 发生了  │   │ 发生在  │   │ 具体是  │
│ 问题？  │   │ 哪里？  │   │ 哪个请求 │
└───┬───┘   └───┬────┘   └────┬────┘
    │           │            │
    └───────────┴────────────┘
                ↓
          ┌─────────────┐
          │  根因定位     │
          └─────────────┘
```

**典型排查流程（Hugo 实战案例）**：

1. **Metrics 告警**：`payment-service` 错误率从 0.1% 突增到 15%，触发 P1 告警
2. **Logs 定位**：查询 ERROR 级别日志，发现大量 `PaymentGatewayTimeout` 异常，集中在 `alipay-gateway` 实例
3. **Traces 追踪**：查看一条失败链路的 Trace，发现 `alipay-gateway` → `alipay-api` 的 HTTP 调用耗时从 200ms 增加到 35s
4. **根因确认**：支付宝网关侧网络抖动，连接池耗尽导致级联超时
5. **处置**：扩容连接池、增加熔断降级、切换备用支付渠道

---

## 二、技术栈选型指南

### 2.1 指标存储方案对比

| 方案 | 架构模式 | 查询语言 | 扩展性 | 适用场景 |
|------|---------|---------|--------|---------|
| **Prometheus** | 拉模式、单机/联邦 | PromQL | 中等（联邦集群） | Kubernetes 云原生标配 |
| **InfluxDB** | 推模式、TSDB | InfluxQL/Flux | 高（企业版集群） | 自定义指标、IoT 场景 |
| **VictoriaMetrics** | 兼容 Prometheus | PromQL | 很高（原生集群） | 大规模 Prometheus 替代 |
| **M3DB** | 分布式、分片 | M3QL | 超高（Uber 规模） | 超大规模指标存储 |
| **Thanos** | Prometheus + 对象存储 | PromQL | 高 | 长期存储 + 全局查询 |

**Hugo 的选择**：
- 云原生环境（K8s）→ **Prometheus + Thanos**，长期存储到 S3
- 传统虚拟机环境 → **VictoriaMetrics**，单机性能是 Prometheus 的 10 倍
- 金融交易系统（超高精度）→ **InfluxDB 企业版**，支持纳秒级时间戳

### 2.2 日志存储方案对比

| 方案 | 索引策略 | 存储成本 | 查询性能 | 适用场景 |
|------|---------|---------|---------|---------|
| **ELK Stack** | 全文索引 | 高 | 中等 | 通用日志分析、安全审计 |
| **Loki** | 标签索引（无全文） | 低 | 标签查询快 | Kubernetes 日志、成本敏感 |
| **Splunk** | 全文索引 | 很高 | 强 | 企业级、合规要求 |
| **ClickHouse** | 稀疏索引 | 很低 | 分析极强 | 结构化日志、OLAP 分析 |
| **Grafana Tempo** | 追踪ID索引 | 很低 | 追踪查询快 | 与追踪系统联动 |

**Hugo 的选择**：
- 开发/测试环境 → **Loki**（轻量、与 Grafana 集成好）
- 生产环境结构化日志 → **ClickHouse**（成本是 ELK 的 1/5，查询快 10 倍）
- 安全审计日志 → **ELK**（全文检索能力强）

### 2.3 追踪存储方案对比

| 方案 | 协议支持 | 存储后端 | 特色功能 | 适用场景 |
|------|---------|---------|---------|---------|
| **Jaeger** | OpenTelemetry、Zipkin | Cassandra/ES/Badger | CNCF 项目、生态完善 | 开源首选 |
| **Zipkin** | Zipkin 协议 | Cassandra/MySQL/ES | 轻量、简单 | 简单追踪需求 |
| **SkyWalking** | 自有协议 + OTel | ES/H2/MySQL/TiDB | APM 全功能、中文社区 | 国产 APM 替代 |
| **Tempo** | OpenTelemetry | S3/GCS/MinIO | Grafana 生态、对象存储 | 与 Grafana 集成 |
| **Honeycomb** | OpenTelemetry | SaaS | 高性能分析、事件驱动 | 商业方案 |

**Hugo 的选择**：
- 开源自建 → **Jaeger + Cassandra**，稳定可靠
- 云原生 → **Tempo + S3**，存储成本极低
- 需要 APM 功能（性能剖析、拓扑图）→ **SkyWalking**

### 2.4 统一采集层：OpenTelemetry

OpenTelemetry（OTel）正在成为可观测性领域的事实标准，提供统一的采集层：

```
┌─────────────────────────────────────────────────────────────┐
│                      应用层（自动/手动埋点）                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Metrics │  │   Logs   │  │  Traces  │  │ Baggage  │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       └─────────────┴─────────────┴─────────────┘            │
│                         ↓                                   │
│                   OpenTelemetry SDK                          │
└─────────────────────────┬───────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│              OpenTelemetry Collector（采集代理）               │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  Receiver  │  │  Processor │  │  Exporter  │            │
│  │  (接收数据) │  │ (处理转换) │  │ (输出后端) │            │
│  └────────────┘  └────────────┘  └────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

**OTel Collector 的核心能力**：
- **Receiver**：接收多种协议（OTLP、Prometheus、Jaeger、Zipkin）
- **Processor**：批处理、采样、过滤、属性 enrich
- **Exporter**：输出到任意后端（Prometheus、Jaeger、Kafka、云厂商）

**Hugo 的部署模式**：
- DaemonSet 模式：每个节点一个 Collector，接收同节点所有服务的 OTLP 数据
- Gateway 模式：集群级别 Collector，负责数据路由、采样、格式转换

---

## 三、关键设计模式与方法论

### 3.1 黄金信号（Golden Signals）

Google SRE 提出的四个关键指标，适用于任何服务的监控：

| 信号 | 说明 | 典型指标 | 告警阈值建议 |
|------|------|---------|------------|
| **延迟（Latency）** | 服务响应时间 | P50/P95/P99 响应时间 | P99 > 500ms 告警 |
| **流量（Traffic）** | 服务负载量 | QPS、并发连接数、带宽 | 容量规划的 80% 预警 |
| **错误（Errors）** | 失败请求比例 | 错误率、HTTP 5xx 比例 | 错误率 > 1% 告警 |
| **饱和度（Saturation）** | 资源使用程度 | CPU、内存、磁盘、连接池 | CPU > 80%、连接池 > 90% |

**Hugo 的实践**：
- 每个服务必须暴露这 4 个信号，缺少任何一个不允许上线
- 延迟指标区分**业务延迟**（用户感知）和**系统延迟**（内部调用）
- 饱和度监控不仅看当前值，还要看**增长趋势**（预测 1 小时后是否过载）

### 3.2 RED 方法（面向微服务）

| 指标 | 说明 | 计算公式 |
|------|------|---------|
| **Rate** | 每秒请求数 | `sum(rate(http_requests_total[1m]))` |
| **Errors** | 每秒错误数 | `sum(rate(http_requests_total{status=~"5.."}[1m]))` |
| **Duration** | 请求处理时间分布 | `histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[1m]))` |

**RED 方法 Dashboard 模板**：

```promql
# Rate
sum(rate(http_requests_total{service="$service"}[1m]))

# Errors
sum(rate(http_requests_total{service="$service",status=~"5.."}[1m])) 
/ sum(rate(http_requests_total{service="$service"}[1m]))

# Duration (P99)
histogram_quantile(0.99, 
  sum(rate(http_request_duration_seconds_bucket{service="$service"}[1m])) by (le)
)
```

### 3.3 USE 方法（面向资源）

| 指标 | 说明 | 监控对象 |
|------|------|---------|
| **Utilization** | 资源使用率 | CPU、内存、磁盘、网络带宽 |
| **Saturation** | 资源饱和/排队程度 | CPU 负载、IO 等待、连接队列长度 |
| **Errors** | 资源错误数 | 磁盘 IO 错误、网卡丢包、内存 OOM |

**Hugo 的扩展**：在 USE 基础上增加了 **A（Availability，可用性）**，形成 **USEA** 方法：
- 资源是否可用（如磁盘是否只读、网络是否连通）

### 3.4 日志与追踪的整合模式

#### Trace ID 传播机制

```
HTTP Request Headers:
  traceparent: 00-abc123def456789-xyz789abc123def-01
    └─ version └─ trace-id      └─ parent-id    └─ sampled
  tracestate: vendor1=abc,vendor2=def

→ 网关 → 服务A → 服务B → 数据库
   ↓       ↓       ↓
 日志中   日志中   日志中
 都包含   都包含   都包含
 trace-id trace-id trace-id
```

**W3C Trace Context 标准**：使用 `traceparent` 和 `tracestate` Header，已被 OpenTelemetry 采纳。

#### 日志嵌入追踪的最佳实践

```json
{
  "timestamp": "2026-04-20T10:15:30.123Z",
  "level": "ERROR",
  "trace_id": "abc123def456789",
  "span_id": "span-789",
  "trace_flags": "01",
  "service": "payment-service",
  "message": "订单处理失败",
  "attributes": {
    "order_id": "ORD-2026-001",
    "error_type": "PaymentGatewayTimeout",
    "duration_ms": 35000
  }
}
```

**查询联动**：在 Grafana 中点击一个异常 Span，自动跳转到 Loki 查询该 `trace_id` 的所有日志。

---

## 四、告警设计与运维

### 4.1 告警分级体系

| 级别 | 名称 | 响应要求 | 通知渠道 | 典型场景 |
|------|------|---------|---------|---------|
| **P0** | 紧急 | 立即响应，5分钟内 | 电话 + 短信 + IM | 核心服务不可用、资金损失、数据丢失 |
| **P1** | 高 | 30分钟内响应 | 短信 + IM | 非核心服务不可用、性能严重下降 |
| **P2** | 中 | 2小时内响应 | IM | 非关键功能异常、容量预警 |
| **P3** | 低 | 工作日内处理 | 邮件/IM | 异常趋势、优化建议、容量规划 |

**Hugo 的内部约定**：
- P0 告警必须绑定**值班人员手机号**，不允许只发 IM
- 每个告警必须有**处置手册（Runbook）**链接，没有 Runbook 的告警不允许上线
- 告警触发后 30 分钟未恢复，自动升级（P1→P0，P2→P1）

### 4.2 告警质量原则

避免告警疲劳的 5 个关键原则：

| 原则 | 说明 | 实现方式 |
|------|------|---------|
| **可行动（Actionable）** | 每个告警都有明确的处置步骤 | 告警描述中嵌入 Runbook 链接 |
| **去重降噪** | 相同根因的告警聚合为一条 | 使用 Alertmanager 的 grouping |
| **分级路由** | 不同级别发送到不同渠道 | P0→电话，P1→短信，P2→IM |
| **静默期** | 维护窗口、已知问题自动静默 | 定时静默规则 + 手动静默 API |
| **自动恢复** | 问题恢复后自动发送恢复通知 | 使用 Prometheus 的 `for` 子句 |

**Hugo 的踩坑记录**：
- 早期告警规则过于敏感，一个网络抖动触发 200+ 条告警，导致值班人员"告警麻木"。现在实行"告警评审制度"：每周 review 告警触发记录，误报率 > 20% 的告警必须优化或下线。
- 另一个教训：告警只发通知不记录状态，导致无法统计 MTTR（平均恢复时间）。现在所有告警状态写入数据库，自动生成 MTTR 报表。

### 4.3 告警规则模板

```yaml
# Prometheus Alerting Rule 示例
groups:
  - name: payment_service
    rules:
      # P0: 服务不可用
      - alert: PaymentServiceDown
        expr: up{job="payment-service"} == 0
        for: 1m
        labels:
          severity: p0
          team: payment
        annotations:
          summary: "支付服务不可用"
          description: "支付服务 {{ $labels.instance }} 已宕机超过 1 分钟"
          runbook_url: "https://wiki.hugogu.cn/runbooks/payment-service-down"
          
      # P1: 错误率突增
      - alert: PaymentErrorRateHigh
        expr: |
          (
            sum(rate(http_requests_total{job="payment-service",status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total{job="payment-service"}[5m]))
          ) > 0.05
        for: 2m
        labels:
          severity: p1
          team: payment
        annotations:
          summary: "支付服务错误率超过 5%"
          description: "当前错误率: {{ $value | humanizePercentage }}"
          
      # P2: 延迟升高
      - alert: PaymentLatencyHigh
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket{job="payment-service"}[5m])) by (le)
          ) > 0.5
        for: 5m
        labels:
          severity: p2
          team: payment
        annotations:
          summary: "支付服务 P99 延迟超过 500ms"
```

---

## 五、成本优化策略

可观测性数据量巨大，成本控制是生产环境必须面对的挑战。

### 5.1 数据生命周期管理

| 数据类型 | 热数据（实时查询） | 温数据（近线查询） | 冷数据（归档） |
|---------|------------------|------------------|--------------|
| 指标 | 15 天（SSD） | 3 个月（HDD） | 1 年（对象存储） |
| 日志 | 7 天（SSD） | 30 天（HDD） | 90 天（对象存储） |
| 追踪 | 3 天（SSD） | 7 天（HDD） | 30 天（对象存储） |

### 5.2 降本策略矩阵

| 策略 | 适用数据 | 效果 | 实现方式 |
|------|---------|------|---------|
| **采样** | Traces、Logs | 降低 90%+ 存储 | Traces 1% 采样，日志按级别分天数 |
| **压缩** | 全部 | 降低 70% 存储 | 列式压缩（Parquet）、字典编码 |
| **聚合** | Metrics | 降低 95% 长期存储 | 原始 15 天，1 分钟粒度 3 个月，5 分钟粒度 1 年 |
| **过滤** | Traces、Logs | 降低 50% 存储 | 健康检查不采集，静态资源不追踪 |
| **分层存储** | 全部 | 降低 80% 成本 | 热数据 SSD → 温数据 HDD → 冷数据 S3 |

**Hugo 的实战数据**：
- 一个日均 10 亿请求的系统，追踪全量存储每天需要 5TB
- 采用"1% 头部采样 + 错误全量采样 + 慢请求全量采样"后，每天仅需 150GB，成本降低 97%
- 日志使用 ClickHouse + ZSTD 压缩，原始 2TB/天压缩到 200GB

### 5.3 云厂商成本对比（参考）

| 方案 | 每日 1TB 日志成本 | 每日 10 亿指标点成本 | 备注 |
|------|------------------|---------------------|------|
| 自建 ELK | ~$500 | ~$200 | 需运维人力 |
| 自建 Loki | ~$100 | ~$200 | 轻量但功能有限 |
| Datadog | ~$3,000 | ~$1,500 | SaaS，功能全 |
| Splunk | ~$5,000 | ~$2,000 | 企业级，贵 |
| AWS CloudWatch | ~$2,000 | ~$500 | 与 AWS 集成好 |
| Grafana Cloud | ~$1,000 | ~$300 | 开源生态 |

---

## 六、Hugo 的可观测性架构实践

### 6.1 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                          应用层                                  │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│  │  Service A  │ │  Service B  │ │  Service C  │ │  Gateway    │ │
│  │  (Java)     │ │  (Go)       │ │  (Python)   │ │  (Nginx)    │ │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ │
│         └───────────────┴───────────────┴───────────────┘        │
│                              ↓                                   │
│                    OpenTelemetry SDK                             │
└──────────────────────────────┬───────────────────────────────────┘
                               ↓ OTLP/gRPC
┌─────────────────────────────────────────────────────────────────┐
│                    OpenTelemetry Collector                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │  Receiver   │  │  Processor  │  │       Exporter           │ │
│  │  OTLP       │→ │  Batch      │→ │  Prometheus (Metrics)   │ │
│  │  Prometheus │  │  Filter     │  │  Kafka → ClickHouse     │ │
│  │  Jaeger     │  │  Sample     │  │  (Logs)                 │ │
│  └─────────────┘  └─────────────┘  │  Jaeger (Traces)        │ │
│                                     └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                               ↓
┌─────────────────────────────────────────────────────────────────┐
│                         存储与可视化层                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │ Prometheus  │  │ ClickHouse  │  │      Jaeger             │ │
│  │ + Thanos    │  │  (Logs)     │  │   (Traces)              │ │
│  │ (Metrics)   │  │             │  │                         │ │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘ │
│         └────────────────┴─────────────────────┘                 │
│                              ↓                                  │
│                         Grafana                                 │
│         (统一 Dashboard：Metrics + Logs + Traces 联动)            │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 内部约定清单

**Hugo 团队的可观测性开发规范**：

1. **所有服务必须暴露 `/health`、`/metrics`、`/ready` 端点**
2. **HTTP 调用必须记录**：请求方法、URL、状态码、耗时、请求/响应体大小
3. **数据库调用必须记录**：SQL 语句（脱敏）、执行时间、返回行数
4. **错误必须包含**：错误类型、错误消息、堆栈跟踪、相关实体 ID
5. **日志必须结构化**：JSON 格式，禁止纯文本日志
6. **追踪必须覆盖**：所有外部调用、数据库访问、消息发送
7. **告警必须有 Runbook**：没有处置手册的告警不上线
8. **敏感数据必须脱敏**：身份证号、银行卡号、密码、Token
9. **日志级别必须通过配置中心管控**：禁止代码中硬编码
10. **可观测性数据视为生产数据**：同样需要备份、监控、权限控制

### 6.3 踩坑记录汇总

| 踩坑场景 | 影响 | 解决方案 |
|---------|------|---------|
| DEBUG 日志未关闭 | 一天 2TB 日志，系统雪崩 | 配置中心统一管控日志级别 |
| SQL 参数未脱敏 | 敏感数据泄露 | 日志层统一脱敏，禁止业务代码处理 |
| 高基数标签 | Prometheus 内存 OOM | 基数上限监控，动态 ID 替换为占位符 |
| 消息队列无 Trace | 异步流程成追踪盲区 | 消息格式强制包含 trace_id |
| 告警过于敏感 | 200+ 条告警，值班麻木 | 告警评审制度，误报率 > 20% 下线 |
| Summary 类型聚合偏差 | P99 数据不一致 | 统一使用 Histogram + 服务端聚合 |
| 只追踪 HTTP 忽略 DB | N+1 问题定位 4 小时 | 数据库访问强制埋点，慢查询标记错误 |
| 告警无状态记录 | 无法统计 MTTR | 告警状态写入数据库，自动生成报表 |

---

## 七、可观测性的未来趋势

### 7.1 从三大支柱到统一信号

OpenTelemetry 正在推动 Metrics、Logs、Traces 的统一采集和关联：
- **Exemplars**：在 Metrics 中嵌入 Trace 样本，实现从指标到链路的跳转
- **Log-based Metrics**：从日志中实时提取指标，无需双写
- **Trace-derived Metrics**：从追踪中自动生成 RED 指标

### 7.2 eBPF 革命

eBPF（Extended Berkeley Packet Filter）正在改变可观测性的采集方式：
- **无需埋点**：内核级采集，零代码侵入
- **更高精度**：纳秒级精度，无采样盲区
- **更低开销**：内核态处理，减少用户态切换

**代表项目**：Pixie（New Relic）、Grafana Beyla、Cilium Hubble

### 7.3 AI 驱动的可观测性

- **异常检测**：基于历史模式自动识别异常，减少阈值告警的维护成本
- **根因分析**：AI 自动关联 Metrics/Logs/Traces，推荐根因
- **容量预测**：基于趋势预测资源需求，提前扩容

**Hugo 的观点**：AI 辅助可观测性很有前景，但目前还不能替代人工判断。最佳实践是"AI 推荐 + 人工确认"，而非完全自动化。

---

## 八、总结与行动清单

### 核心要点回顾

1. **可观测性 = Metrics（什么）+ Logs（哪里）+ Traces（哪个）**
2. **三大支柱必须协同**：Metrics 告警 → Logs 定位 → Traces 追踪 → 根因确认
3. **OpenTelemetry 是统一标准**：一套 SDK 采集所有信号，一套 Collector 路由到任意后端
4. **告警质量比数量重要**：可行动的告警 > 100 条噪音告警
5. **成本控制是必修课**：采样、压缩、分层、过滤，四大降本策略

### 团队行动清单

| 阶段 | 行动项 | 优先级 |
|------|--------|--------|
| **立即** | 所有服务暴露 `/metrics` 端点 | P0 |
| **立即** | 结构化日志改造（JSON 格式） | P0 |
| **本周** | 接入 OpenTelemetry SDK | P1 |
| **本周** | 定义黄金信号 Dashboard | P1 |
| **本月** | 部署 Collector 和统一后端 | P1 |
| **本月** | 建立告警分级和 Runbook 制度 | P1 |
| **本季度** | 实现 Metrics/Logs/Traces 联动查询 | P2 |
| **本季度** | 成本优化（采样策略、分层存储） | P2 |

---

*相关页面：*
- [监控告警规范](/tech/guidance/monitoring) — 告警设计与值班制度
- [Prometheus使用手册](/tech/man/prometheus) — Prometheus 详细配置指南
- [Grafana面板定制与监控可视化完全指南](/tech/man/Grafana) — Dashboard 设计与可视化技巧
- [分布式追踪](/tech/patterns/distributed-tracing) — Jaeger/Zipkin 深度实践
- [日志聚合与分析](/tech/patterns/log-aggregation) — 日志系统架构与优化
- [指标设计与采集](/tech/guidance/metrics) — Metrics 设计规范与最佳实践

