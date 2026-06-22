---
title: "领域事件设计"
path: "tech/design/event"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:15.053Z"
---
# 领域事件设计 (Domain Events)

_领域事件是领域驱动设计(DDD)中的核心模式，用于解耦业务逻辑、实现异步通信和维护系统一致性。在支付系统中，领域事件广泛应用于交易状态变更、风控通知、对账处理等场景。_

---

## 一、领域事件核心概念

### 1.1 什么是领域事件

领域事件是**领域中发生的具有业务含义的事情**，通常表示状态变更或重要业务动作。它不仅仅是技术层面的消息传递，而是**业务语言的表达**。

**关键特征：**

| 特征 | 说明 | 示例 |
|------|------|------|
| **不可变性** | 事件一旦发生，内容不可更改 | 交易完成事件不能修改金额 |
| **时序性** | 事件带有明确的时间戳 | 记录事件发生的确切时间 |
| **业务语义** | 使用业务语言表达，非技术术语 | "PaymentCompleted" 而非 "UpdateStatus" |
| **自包含** | 携带足够上下文信息 | 包含交易ID、金额、时间等关键信息 |

### 1.2 领域事件 vs 技术事件

```
┌─────────────────────────────────────────────────────────────┐
│                      技术事件 (Technical Events)              │
│  - 数据库变更通知 (CDC)                                       │
│  - 系统日志                                                   │
│  - 消息队列原始消息                                           │
│  → 关注"发生了什么技术操作"                                    │
└─────────────────────────────────────────────────────────────┘
                              ↓ 转换/映射
┌─────────────────────────────────────────────────────────────┐
│                      领域事件 (Domain Events)                 │
│  - PaymentCompleted                                           │
│  - RiskCheckPassed                                            │
│  - SettlementInitiated                                        │
│  → 关注"业务上发生了什么有意义的事情"                           │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、何时使用领域事件

### 2.1 适用场景

#### ✅ 推荐使用

| 场景 | 说明 | 支付系统案例 |
|------|------|-------------|
| **解耦子系统** | 避免直接调用，降低系统耦合 | 支付核心与风控系统解耦 |
| **异步处理** | 不需要实时响应的操作 | 交易成功后的短信通知 |
| **数据一致性** | 分布式事务的最终一致性 | 跨服务的数据同步 |
| **审计追踪** | 记录完整的业务变更历史 | 交易状态变更轨迹 |
| **复杂业务流程** |  Saga 模式协调长事务 | 退款流程涉及多个服务 |

#### ❌ 避免使用

| 场景 | 原因 | 替代方案 |
|------|------|----------|
| **简单CRUD** | 增加不必要的复杂性 | 直接数据库操作 |
| **强一致性要求** | 事件是最终一致性 | 同步RPC调用 |
| **实时性要求极高** | 事件处理有延迟 | 同步处理 |
| **事务内依赖** | 同一事务内的操作 | 直接方法调用 |

### 2.2 支付系统典型应用

```
┌────────────────────────────────────────────────────────────┐
│                        支付交易流程                           │
└────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ PaymentCreated   │───▶│ PaymentSubmitted │───▶│ PaymentProcessed │
│ (交易创建)        │    │ (交易提交)        │    │ (交易处理中)      │
└──────────────────┘    └──────────────────┘    └──────────────────┘
        │                        │                        │
        ▼                        ▼                        ▼
┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ 初始化订单状态    │    │ 风控检查         │    │ 渠道通信         │
│ 冻结资金         │    │ 限额检查         │    │ 银行交互         │
└──────────────────┘    └──────────────────┘    └──────────────────┘
                             │                        │
                             ▼                        ▼
                    ┌──────────────────┐    ┌──────────────────┐
                    │ RiskCheckPassed  │    │ PaymentCompleted │
                    │  (风控通过)       │    │  (支付完成)       │
                    └──────────────────┘    └──────────────────┘
                                                      │
                                                      ▼
                    ┌──────────────────┐    ┌──────────────────┐
                    │ PaymentFailed    │    │ SettlementInitiated
                    │  (支付失败)       │    │  (结算发起)       │
                    └──────────────────┘    └──────────────────┘
```

---

## 三、事件建模与命名规范

### 3.1 事件命名规则

**推荐格式：** `[领域][动作][状态]` 或 `[实体][过去式动词]`

```java
// ✅ 好的命名 - 使用过去式，明确表达已发生的事
PaymentCompleted        // 支付完成
RiskCheckPassed        // 风控检查通过
RefundInitiated        // 退款已发起
AccountFrozen          // 账户已冻结

// ❌ 不好的命名 - 命令式或现在式
CompletePayment        // 命令式，像是要执行动作
ProcessRefund          // 同上
AccountFreeze          // 现在式，不够明确
```

### 3.2 事件结构设计

```java
public abstract class DomainEvent {
    private final String eventId;           // 事件唯一ID
    private final String aggregateId;       // 聚合根ID
    private final String aggregateType;     // 聚合类型
    private final long version;             // 版本号（乐观锁）
    private final Instant occurredOn;       // 事件发生时间
    private final Map<String, Object> metadata; // 元数据
}

public class PaymentCompleted extends DomainEvent {
    private final String transactionId;     // 交易ID
    private final BigDecimal amount;        // 交易金额
    private final String currency;          // 币种
    private final String merchantId;        // 商户ID
    private final String channelCode;       // 支付渠道
    private final String bankTransactionId; // 银行流水号
    private final Instant paidAt;           // 实际支付时间
    // ... 其他必要字段
}
```

### 3.3 事件版本管理

```java
// 事件版本控制 - 支持向后兼容
public class PaymentCompletedV1 extends DomainEvent {
    // 版本1的字段
}

public class PaymentCompletedV2 extends DomainEvent {
    // 版本2新增字段：结算信息
    private final String settlementBatchNo;
    private final Instant settlementTime;
}

// 升级策略：Upcaster 模式
public class PaymentCompletedUpcaster {
    public DomainEvent upcast(DomainEvent event) {
        if (event instanceof PaymentCompletedV1) {
            return convertToV2((PaymentCompletedV1) event);
        }
        return event;
    }
}
```

---

## 四、事件发布与订阅机制

### 4.1 发布模式

#### 模式一：聚合根直接发布

```java
public class Payment {
    private List<DomainEvent> domainEvents = new ArrayList<>();
    
    public void complete(String channelTxId, Instant paidAt) {
        // 业务逻辑...
        this.status = PaymentStatus.COMPLETED;
        
        // 注册领域事件
        domainEvents.add(new PaymentCompleted(
            this.id,
            this.amount,
            this.merchantId,
            channelTxId,
            paidAt
        ));
    }
    
    public List<DomainEvent> getDomainEvents() {
        return Collections.unmodifiableList(domainEvents);
    }
    
    public void clearDomainEvents() {
        domainEvents.clear();
    }
}
```

#### 模式二：通过领域服务发布

```java
@Service
public class PaymentService {
    @Autowired
    private PaymentRepository paymentRepository;
    
    @Autowired
    private DomainEventPublisher eventPublisher;
    
    @Transactional
    public void completePayment(String paymentId, CompletePaymentRequest request) {
        Payment payment = paymentRepository.findById(paymentId)
            .orElseThrow(() -> new PaymentNotFoundException(paymentId));
        
        // 执行业务操作
        payment.complete(request.getChannelTxId(), request.getPaidAt());
        
        // 保存聚合根
        paymentRepository.save(payment);
        
        // 发布领域事件
        payment.getDomainEvents().forEach(eventPublisher::publish);
        payment.clearDomainEvents();
    }
}
```

### 4.2 订阅处理模式

#### 模式一：EventHandler 注解

```java
@Component
public class PaymentEventHandler {
    
    @Autowired
    private NotificationService notificationService;
    
    @Autowired
    private SettlementService settlementService;
    
    // 支付完成事件处理
    @EventHandler
    public void on(PaymentCompleted event) {
        // 发送支付成功通知
        notificationService.sendPaymentSuccessNotification(
            event.getMerchantId(),
            event.getTransactionId(),
            event.getAmount()
        );
        
        // 触发结算流程
        settlementService.initiateSettlement(
            event.getTransactionId(),
            event.getAmount(),
            event.getMerchantId()
        );
    }
    
    // 支付失败事件处理
    @EventHandler
    public void on(PaymentFailed event) {
        // 解冻资金
        // 发送失败通知
        // 记录失败原因
    }
}
```

#### 模式二：Process Manager（Saga 协调器）

```java
@Component
public class RefundProcessManager {
    
    @Autowired
    private RefundRepository refundRepository;
    
    // 退款申请接收
    @EventHandler
    public void on(RefundRequested event) {
        Refund refund = Refund.create(event);
        refundRepository.save(refund);
    }
    
    // 原支付完成，开始退款
    @EventHandler
    public void on(PaymentCompleted event) {
        Refund refund = refundRepository.findByOriginalPaymentId(event.getTransactionId());
        if (refund != null && refund.isPending()) {
            refund.startProcessing();
            refundRepository.save(refund);
            // 发送退款指令到渠道
        }
    }
    
    // 渠道退款完成
    @EventHandler
    public void on(RefundProcessed event) {
        Refund refund = refundRepository.findById(event.getRefundId());
        refund.complete(event.getChannelRefundId());
        refundRepository.save(refund);
    }
}
```

---

## 五、支付系统实战案例

### 5.1 案例：交易状态变更通知

**场景：** 用户支付完成后，需要通知商户、更新订单、发送短信、触发结算

```java
// 聚合根内部
public class Payment {
    
    public void complete(String channelTxId, Instant paidAt) {
        validateStateTransition(PaymentStatus.COMPLETED);
        
        this.status = PaymentStatus.COMPLETED;
        this.channelTransactionId = channelTxId;
        this.completedAt = paidAt;
        
        // 注册领域事件
        registerEvent(new PaymentCompleted(
            this.id,
            this.amount,
            this.currency,
            this.merchantId,
            this.userId,
            this.channelCode,
            channelTxId,
            paidAt
        ));
    }
}

// 事件处理器
@Component
public class PaymentCompletedHandler {
    
    @EventHandler
    public void handle(PaymentCompleted event) {
        // 1. 异步通知商户（Webhook）
        notifyMerchant(event);
        
        // 2. 更新订单状态
        updateOrderStatus(event);
        
        // 3. 发送用户通知（短信/推送）
        sendUserNotification(event);
        
        // 4. 触发结算
        initiateSettlement(event);
        
        // 5. 积分发放（异步）
        issueRewardPoints(event);
    }
    
    private void notifyMerchant(PaymentCompleted event) {
        MerchantWebhook webhook = webhookService.getWebhook(event.getMerchantId());
        WebhookPayload payload = WebhookPayload.builder()
            .eventType("payment.completed")
            .transactionId(event.getTransactionId())
            .amount(event.getAmount())
            .timestamp(event.getOccurredOn())
            .build();
        
        webhookClient.send(webhook.getUrl(), payload);
    }
}
```

### 5.2 案例：风控异步检查

**场景：** 大额交易需要异步风控检查，避免阻塞用户支付流程

```java
// 支付提交时
public class Payment {
    
    public void submit() {
        this.status = PaymentStatus.PENDING_RISK_CHECK;
        
        registerEvent(new PaymentSubmitted(
            this.id,
            this.amount,
            this.userId,
            this.merchantId,
            this.riskLevel
        ));
    }
}

// 风控服务监听
@Component
public class RiskCheckHandler {
    
    @Autowired
    private RiskEngineClient riskEngine;
    
    @EventHandler
    public void on(PaymentSubmitted event) {
        // 异步风控检查
        RiskCheckResult result = riskEngine.check(
            event.getTransactionId(),
            event.getAmount(),
            event.getUserId(),
            event.getMerchantId()
        );
        
        if (result.isPassed()) {
            eventPublisher.publish(new RiskCheckPassed(
                event.getTransactionId(),
                result.getRiskScore()
            ));
        } else {
            eventPublisher.publish(new RiskCheckFailed(
                event.getTransactionId(),
                result.getRejectReason()
            ));
        }
    }
}

// 支付核心监听风控结果
@Component
public class RiskResultHandler {
    
    @EventHandler
    public void on(RiskCheckPassed event) {
        Payment payment = paymentRepository.findById(event.getTransactionId());
        payment.proceedToChannel();
        paymentRepository.save(payment);
    }
    
    @EventHandler
    public void on(RiskCheckFailed event) {
        Payment payment = paymentRepository.findById(event.getTransactionId());
        payment.fail(event.getRejectReason());
        paymentRepository.save(payment);
    }
}
```

### 5.3 案例：退款 Saga 流程

```java
// Saga 协调器
@Component
public class RefundSaga {
    
    @Autowired
    private RefundRepository refundRepository;
    
    @Autowired
    private PaymentRepository paymentRepository;
    
    @Autowired
    private ChannelService channelService;
    
    // 退款申请
    @EventHandler
    public void on(RefundRequested event) {
        Refund refund = Refund.create(event);
        
        // Step 1: 检查原支付是否可退款
        Payment payment = paymentRepository.findById(event.getOriginalPaymentId());
        if (!payment.isRefundable()) {
            refund.reject("原交易不可退款");
            refundRepository.save(refund);
            return;
        }
        
        // Step 2: 冻结退款额度
        payment.freezeRefundAmount(event.getAmount());
        paymentRepository.save(payment);
        
        // Step 3: 提交渠道退款
        refund.submitToChannel();
        refundRepository.save(refund);
        
        channelService.submitRefund(refund);
    }
    
    // 渠道退款成功
    @EventHandler
    public void on(ChannelRefundSucceeded event) {
        Refund refund = refundRepository.findById(event.getRefundId());
        
        // Step 4: 完成退款
        refund.complete(event.getChannelRefundId());
        refundRepository.save(refund);
        
        // Step 5: 更新原支付
        Payment payment = paymentRepository.findById(refund.getOriginalPaymentId());
        payment.confirmRefund(event.getAmount());
        paymentRepository.save(payment);
        
        // 发布退款完成事件
        eventPublisher.publish(new RefundCompleted(
            refund.getId(),
            refund.getOriginalPaymentId(),
            refund.getAmount()
        ));
    }
    
    // 渠道退款失败 - 补偿事务
    @EventHandler
    public void on(ChannelRefundFailed event) {
        Refund refund = refundRepository.findById(event.getRefundId());
        
        // 补偿：解冻退款额度
        Payment payment = paymentRepository.findById(refund.getOriginalPaymentId());
        payment.unfreezeRefundAmount(refund.getAmount());
        paymentRepository.save(payment);
        
        // 标记退款失败
        refund.fail(event.getErrorCode(), event.getErrorMessage());
        refundRepository.save(refund);
    }
}
```

---

## 六、最佳实践与常见问题

### 6.1 设计原则

| 原则 | 说明 | 实践建议 |
|------|------|----------|
| **单一职责** | 一个事件只表示一件事 | PaymentCompleted 不要包含结算信息 |
| **完整上下文** | 事件携带必要信息，减少查询 | 包含金额、时间、参与方等 |
| **幂等设计** | 消费者需要支持幂等 | 使用事件ID去重 |
| **顺序保证** | 同一聚合的事件有序 | 使用版本号或序列号 |
| **异步处理** | 避免同步等待 | 使用消息队列异步消费 |

### 6.2 幂等性实现

```java
@Component
public class IdempotentEventHandler {
    
    @Autowired
    private EventRecordRepository eventRecordRepository;
    
    @EventHandler
n    public void handle(PaymentCompleted event) {
        // 幂等性检查
        if (eventRecordRepository.existsByEventId(event.getEventId())) {
            log.info("Event already processed: {}", event.getEventId());
            return;
        }
        
        // 业务处理
        processPaymentCompleted(event);
        
        // 记录已处理
        eventRecordRepository.save(EventRecord.from(event));
    }
}

@Entity
public class EventRecord {
    @Id
    private String eventId;
    private String eventType;
    private Instant processedAt;
    private String handlerName;
    // ...
}
```

### 6.3 事件顺序保证

```java
public class OrderedEventHandler {
    
    // 使用版本号保证顺序
    @EventHandler
    public void handle(DomainEvent event) {
        Payment payment = paymentRepository.findById(event.getAggregateId());
        
        // 检查版本号
        if (event.getVersion() != payment.getVersion() + 1) {
            // 版本不匹配，等待或重试
            throw new EventOutOfOrderException(event);
        }
        
        // 处理事件
        applyEvent(payment, event);
        
        // 更新版本号
        payment.incrementVersion();
        paymentRepository.save(payment);
    }
}
```

### 6.4 常见问题

**Q1: 事件丢失怎么办？**
- 使用可靠消息队列（RocketMQ、RabbitMQ）
- 实现事件发布确认机制
- 定期对账检查

**Q2: 事件重复消费怎么办？**
- 消费者实现幂等性
- 使用事件ID去重
- 数据库唯一索引保护

**Q3: 事件处理失败怎么办？**
- 实现重试机制（指数退避）
- 记录死信队列（DLQ）
- 人工介入处理

**Q4: 如何追踪事件链路？**
- 使用 TraceId 贯穿全链路
- 记录事件传播路径
- 可视化事件流

---

## 七、技术选型对比

| 方案 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **Spring Events** | 简单、无外部依赖 | 进程内、不支持分布式 | 单体应用内部 |
| **RocketMQ** | 高吞吐、顺序消息 | 运维复杂 | 大规模分布式系统 |
| **Kafka** | 高吞吐、生态丰富 | 延迟相对较高 | 大数据量场景 |
| **RabbitMQ** | 功能丰富、灵活路由 | 吞吐量相对较低 | 复杂路由需求 |
| **Axon Framework** | DDD专用、Event Sourcing | 学习曲线陡峭 | 复杂DDD项目 |

---

## 八、参考资源

- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/)
- [Microsoft: Domain Events Pattern](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation)
- [Event Storming](https://www.eventstorming.com/)

---

*最后更新：2025-03-22*  
*适用场景：支付系统、金融交易系统*  
*维护人：Hugo Gu*
