---
title: "Sagas模式：分布式事务协调的完整指南"
path: "tech/patterns/sagas"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:08.382Z"
---
# Sagas模式：分布式事务协调的完整指南

Sagas模式是一种在分布式系统中管理长时间运行事务的设计模式。它将一个大型事务拆分为一系列较小的本地事务，每个本地事务更新数据库并发布消息或事件来触发下一个本地事务。如果某个本地事务失败，Sagas会执行补偿事务（Compensating Transactions）来撤销之前已完成的本地事务，从而保证系统最终一致性。

## 1. Sagas模式的核心概念

### 1.1 为什么需要Sagas模式

在单体应用中，ACID事务（原子性、一致性、隔离性、持久性）由数据库保证，开发者只需使用BEGIN、COMMIT、ROLLBACK即可。但在分布式系统中，尤其是微服务架构下，一个业务操作可能涉及多个服务的多个数据库，传统的两阶段提交（2PC）存在严重问题：

- **性能瓶颈**：2PC需要锁定资源直到所有参与者确认，导致长时间阻塞
- **单点故障**：协调者宕机会导致整个事务挂起
- **扩展性差**：随着服务数量增加，协调开销呈指数增长
- **技术耦合**：要求所有参与者支持XA协议，限制技术选型

Sagas模式通过放弃强一致性，追求最终一致性，解决了上述问题。它允许每个服务独立提交本地事务，通过补偿机制处理失败场景。

### 1.2 Sagas的基本结构

一个Saga由以下要素组成：

- **本地事务（Local Transaction）**：每个服务执行的独立事务，直接提交到本地数据库
- **补偿事务（Compensating Transaction）**：当Saga中某个步骤失败时，用于撤销已完成步骤的事务
- **编排器（Orchestrator）**或**协调逻辑**：控制Saga执行顺序的组件
- **事件/消息**：步骤间通信的媒介，触发下一个步骤或补偿操作

### 1.3 Sagas与ACID的关系

Sagas放弃了ACID中的隔离性（Isolation），保留了：

- **原子性（Atomicity）**：通过补偿机制保证，要么全部完成，要么全部补偿
- **一致性（Consistency）**：最终一致性，中间状态对外可见
- **持久性（Durability）**：每个本地事务独立持久化

这种权衡是分布式系统的核心设计哲学：在可接受的业务场景下，用最终一致性换取可用性和分区容错性（AP in CAP theorem）。

## 2. Sagas的实现方式

### 2.1 编排式Saga（Orchestration）

编排式Saga由一个中央协调器（Saga Orchestrator）控制整个流程。协调器向各个服务发送命令，等待响应后决定下一步操作。

#### 工作流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Order Service│     │ Payment Service│     │ Inventory Service│
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                    ┌────────▼────────┐
                    │ Saga Orchestrator│
                    └─────────────────┘
```

1. 协调器发送"创建订单"命令给订单服务
2. 订单服务完成本地事务，返回成功
3. 协调器发送"扣款"命令给支付服务
4. 支付服务完成本地事务，返回成功
5. 协调器发送"扣减库存"命令给库存服务
6. 库存服务完成本地事务，返回成功
7. 协调器标记Saga完成

#### 失败处理流程

如果在步骤5库存服务失败：

1. 协调器发送"退款"命令给支付服务（补偿事务）
2. 协调器发送"取消订单"命令给订单服务（补偿事务）
3. 协调器标记Saga已补偿

#### 代码示例（伪代码）

```java
public class OrderSagaOrchestrator {
    
    public void executeOrderSaga(OrderRequest request) {
        SagaExecutionState state = new SagaExecutionState();
        
        try {
            // Step 1: Create Order
            Order order = orderService.createOrder(request);
            state.setOrderId(order.getId());
            
            // Step 2: Process Payment
            Payment payment = paymentService.charge(order);
            state.setPaymentId(payment.getId());
            
            // Step 3: Reserve Inventory
            inventoryService.reserve(order);
            
            // Step 4: Ship Order
            shippingService.createShipment(order);
            
            sagaRepository.markCompleted(state.getSagaId());
            
        } catch (Exception e) {
            // Compensate in reverse order
            compensate(state);
        }
    }
    
    private void compensate(SagaExecutionState state) {
        if (state.getShipmentId() != null) {
            shippingService.cancelShipment(state.getShipmentId());
        }
        if (state.getInventoryReserved()) {
            inventoryService.releaseReservation(state.getOrderId());
        }
        if (state.getPaymentId() != null) {
            paymentService.refund(state.getPaymentId());
        }
        if (state.getOrderId() != null) {
            orderService.cancelOrder(state.getOrderId());
        }
        sagaRepository.markCompensated(state.getSagaId());
    }
}
```

#### 优点

- **集中控制**：业务流程清晰可见，易于理解和维护
- **依赖管理**：协调器明确知道步骤间的依赖关系
- **易于测试**：可以单元测试协调逻辑
- **事务顺序控制**：可以灵活调整执行顺序

#### 缺点

- **单点风险**：协调器成为潜在瓶颈和故障点
- **耦合增加**：服务间通过协调器间接耦合
- **分布式复杂性**：协调器本身需要高可用设计

### 2.2 协同式Saga（Choreography）

协同式Saga没有中央协调器，各服务通过监听事件来决定自己的行动。每个服务完成本地事务后发布事件，感兴趣的服务订阅这些事件并执行相应操作。

#### 工作流程

```
Order Service        Payment Service      Inventory Service    Shipping Service
     │                     │                     │                    │
     │  OrderCreated       │                     │                    │
     ├────────────────────►│                     │                    │
     │                     │  PaymentProcessed   │                    │
     │                     ├────────────────────►│                    │
     │                     │                     │  InventoryReserved │
     │                     │                     ├───────────────────►│
     │                     │                     │                    │ OrderShipped
     │                     │                     │◄───────────────────┤
```

1. 订单服务创建订单，发布"OrderCreated"事件
2. 支付服务订阅"OrderCreated"事件，扣款后发布"PaymentProcessed"事件
3. 库存服务订阅"PaymentProcessed"事件，扣减库存后发布"InventoryReserved"事件
4. 物流服务订阅"InventoryReserved"事件，创建发货单后发布"OrderShipped"事件
5. 订单服务订阅"OrderShipped"事件，更新订单状态为已发货

#### 失败处理流程

如果支付失败，支付服务发布"PaymentFailed"事件：

1. 订单服务订阅"PaymentFailed"事件，取消订单
2. 无需库存和物流操作

如果库存扣减失败，库存服务发布"InventoryReservationFailed"事件：

1. 支付服务订阅该事件，执行退款（补偿事务）
2. 订单服务订阅该事件，取消订单

#### 代码示例（伪代码）

```java
// Order Service
@EventListener
public class OrderEventHandler {
    
    @Transactional
    public void handleCreateOrderCommand(CreateOrderCommand cmd) {
        Order order = orderRepository.save(new Order(cmd));
        eventPublisher.publish(new OrderCreatedEvent(order.getId(), order.getAmount()));
    }
    
    @EventListener
    public void onPaymentFailed(PaymentFailedEvent event) {
        Order order = orderRepository.findById(event.getOrderId());
        order.cancel();
        orderRepository.save(order);
    }
}

// Payment Service
@EventListener
public class PaymentEventHandler {
    
    @EventListener
    @Transactional
    public void onOrderCreated(OrderCreatedEvent event) {
        try {
            Payment payment = paymentService.charge(event.getOrderId(), event.getAmount());
            eventPublisher.publish(new PaymentProcessedEvent(event.getOrderId(), payment.getId()));
        } catch (PaymentException e) {
            eventPublisher.publish(new PaymentFailedEvent(event.getOrderId(), e.getMessage()));
        }
    }
    
    @EventListener
    @Transactional
    public void onInventoryReservationFailed(InventoryReservationFailedEvent event) {
        paymentService.refund(event.getOrderId());
        eventPublisher.publish(new PaymentRefundedEvent(event.getOrderId()));
    }
}

// Inventory Service
@EventListener
public class InventoryEventHandler {
    
    @EventListener
    @Transactional
    public void onPaymentProcessed(PaymentProcessedEvent event) {
        try {
            inventoryService.reserve(event.getOrderId());
            eventPublisher.publish(new InventoryReservedEvent(event.getOrderId()));
        } catch (InsufficientInventoryException e) {
            eventPublisher.publish(new InventoryReservationFailedEvent(event.getOrderId(), e.getMessage()));
        }
    }
}
```

#### 优点

- **去中心化**：无单点故障，服务自治
- **松耦合**：服务间仅通过事件耦合，不知道彼此存在
- **易于扩展**：新增服务只需订阅相关事件
- **独立部署**：各服务可独立开发、测试、部署

#### 缺点

- **流程不透明**：业务逻辑分散在各服务中，难以全局把握
- **循环依赖风险**：事件处理不当可能导致循环依赖
- **调试困难**：追踪跨服务的事务流需要分布式追踪
- **事件风暴**：大量事件可能导致系统难以管理

### 2.3 两种方式的对比

| 特性 | 编排式（Orchestration） | 协同式（Choreography） |
|------|------------------------|----------------------|
| 控制方式 | 中央协调器 | 事件驱动，去中心化 |
| 耦合度 | 服务间通过协调器耦合 | 松耦合，仅依赖事件 |
| 可理解性 | 流程集中，易于理解 | 逻辑分散，需要工具辅助 |
| 单点故障 | 协调器是潜在风险 | 无单点故障 |
| 扩展性 | 受限于协调器容量 | 天然支持水平扩展 |
| 回滚复杂度 | 协调器统一处理 | 各服务自行处理补偿 |
| 适用场景 | 复杂流程、强顺序依赖 | 简单流程、高可用要求 |

### 2.4 混合模式

实践中，许多系统采用混合模式：

- **核心流程用编排**：订单处理主流程使用编排式，保证关键路径可控
- **旁路流程用协同**：通知、日志、统计等非核心流程使用协同式
- **分层编排**：顶层用编排控制大阶段，每个阶段内部用协同处理细节

## 3. 补偿事务的设计

### 3.1 补偿事务的本质

补偿事务不是传统意义上的"回滚"，因为本地事务已经提交，无法通过数据库ROLLBACK撤销。补偿事务是一个**新的业务操作**，其语义效果与原始操作相反。

例如：
- 原始操作：扣减库存100件
- 补偿操作：增加库存100件
- 原始操作：扣款$500
- 补偿操作：退款$500

### 3.2 补偿事务的设计原则

#### 3.2.1 幂等性（Idempotency）

补偿事务必须幂等，因为网络不可靠可能导致补偿命令重复执行。

```java
public class PaymentService {
    
    // 幂等退款实现
    public void refund(String paymentId) {
        Payment payment = paymentRepository.findById(paymentId);
        
        // 检查是否已退款，避免重复操作
        if (payment.getStatus() == PaymentStatus.REFUNDED) {
            log.info("Payment {} already refunded, skipping", paymentId);
            return;
        }
        
        // 执行退款
        paymentGateway.refund(payment.getTransactionId());
        payment.setStatus(PaymentStatus.REFUNDED);
        paymentRepository.save(payment);
    }
}
```

#### 3.2.2 可重试性（Retryability）

补偿事务可能因临时故障失败，需要支持重试。

```java
@Retryable(
    value = {TransientException.class},
    maxAttempts = 3,
    backoff = @Backoff(delay = 1000, multiplier = 2)
)
public void compensateInventory(String orderId) {
    inventoryService.releaseReservation(orderId);
}
```

#### 3.2.3 顺序性（Ordering）

补偿必须按**相反顺序**执行。如果原始顺序是A→B→C，补偿顺序必须是C→B→A。

```java
private void compensateInReverseOrder(SagaState state) {
    // 假设执行顺序: createOrder → chargePayment → reserveInventory → shipOrder
    // 补偿顺序必须反向
    
    List<CompensatingAction> compensations = new ArrayList<>();
    
    if (state.isOrderShipped()) {
        compensations.add(() -> shippingService.cancelShipment(state.getShipmentId()));
    }
    if (state.isInventoryReserved()) {
        compensations.add(() -> inventoryService.releaseReservation(state.getOrderId()));
    }
    if (state.isPaymentCharged()) {
        compensations.add(() -> paymentService.refund(state.getPaymentId()));
    }
    if (state.isOrderCreated()) {
        compensations.add(() -> orderService.cancelOrder(state.getOrderId()));
    }
    
    // 按添加顺序执行（即反向）
    for (CompensatingAction action : compensations) {
        action.execute();
    }
}
```

#### 3.2.4 最终一致性保证

补偿事务本身也可能失败，需要持续重试直到成功，或进入人工干预流程。

```java
public class SagaCompensationMonitor {
    
    @Scheduled(fixedRate = 60000) // 每分钟检查
    public void retryFailedCompensations() {
        List<FailedCompensation> failed = compensationRepository.findByStatus(FAILED);
        
        for (FailedCompensation fc : failed) {
            try {
                executeCompensation(fc);
                compensationRepository.markResolved(fc.getId());
            } catch (Exception e) {
                if (fc.getRetryCount() > MAX_RETRIES) {
                    alertOperationsTeam(fc); // 人工介入
                } else {
                    compensationRepository.incrementRetryCount(fc.getId());
                }
            }
        }
    }
}
```

### 3.3 不可补偿的操作

某些操作本质上是不可逆的，设计Saga时必须识别这些操作：

- **发送邮件/短信**：已发送的消息无法撤回
- **物理世界操作**：已发出的快递无法召回（或成本极高）
- **第三方API调用**：某些外部系统不支持撤销

**应对策略**：

1. **延迟执行**：将不可逆操作放在Saga最后一步
2. **预检查**：在执行前进行充分验证，降低失败概率
3. **人工兜底**：设计人工干预流程处理无法自动补偿的情况
4. **业务容忍**：与业务方确认某些失败场景可接受

## 4. Saga的状态管理

### 4.1 为什么需要状态管理

Saga是长时间运行的事务（可能持续数秒到数天），期间可能经历：

- 服务重启
- 网络分区
- 协调器故障
- 消息丢失或重复

状态管理确保Saga在这些情况下仍能正确完成或补偿。

### 4.2 状态机的定义

Saga可以建模为状态机：

```
                    ┌─────────────┐
         ┌─────────│   STARTED   │◄────────┐
         │         └──────┬──────┘         │
         │                │                 │
         │                ▼                 │
         │         ┌─────────────┐          │
         │         │  IN_PROGRESS │          │
         │         └──────┬──────┘          │
         │                │                 │
    ┌────┴────┐          │          ┌─────┴─────┐
    │         │          │          │           │
    ▼         ▼          ▼          ▼           ▼
┌───────┐ ┌───────┐ ┌─────────┐ ┌────────┐ ┌──────────┐
│FAILED │ │COMPENSATING│ │COMPLETED│ │ABORTED │ │SUSPENDED │
└───┬───┘ └────┬───┘ └─────────┘ └────────┘ └──────────┘
    │          │
    │          ▼
    │    ┌───────────┐
    └────►│COMPENSATED│
         └───────────┘
```

### 4.3 状态持久化

Saga状态必须持久化到数据库，推荐独立的状态表：

```sql
CREATE TABLE saga_instances (
    id              VARCHAR(36) PRIMARY KEY,
    saga_type       VARCHAR(100) NOT NULL,
    current_state   VARCHAR(50) NOT NULL,
    payload         JSON,                    -- Saga输入参数
    step_results    JSON,                    -- 各步骤执行结果
    compensation_log JSON,                   -- 补偿执行记录
    started_at      TIMESTAMP NOT NULL,
    completed_at    TIMESTAMP,
    last_updated_at TIMESTAMP NOT NULL,
    version         INT NOT NULL DEFAULT 0,   -- 乐观锁
    
    INDEX idx_state (current_state),
    INDEX idx_started_at (started_at)
);

CREATE TABLE saga_steps (
    id              VARCHAR(36) PRIMARY KEY,
    saga_id         VARCHAR(36) NOT NULL,
    step_name       VARCHAR(100) NOT NULL,
    step_order      INT NOT NULL,
    status          VARCHAR(20) NOT NULL,      -- PENDING, SUCCESS, FAILED, COMPENSATED
    input_data      JSON,
    output_data     JSON,
    error_info      JSON,
    executed_at     TIMESTAMP,
    compensated_at TIMESTAMP,
    
    FOREIGN KEY (saga_id) REFERENCES saga_instances(id),
    INDEX idx_saga_step (saga_id, step_order)
);
```

### 4.4 恢复机制

当系统从故障中恢复时，需要扫描未完成的Saga：

```java
@Component
public class SagaRecoveryService {
    
    @PostConstruct
    public void recoverIncompleteSagas() {
        // 查找所有未完成的Saga
        List<SagaInstance> incomplete = sagaRepository.findByStateIn(
            Arrays.asList(SagaState.STARTED, SagaState.IN_PROGRESS, SagaState.COMPENSATING)
        );
        
        for (SagaInstance saga : incomplete) {
            try {
                resumeSaga(saga);
            } catch (Exception e) {
                log.error("Failed to resume saga {}", saga.getId(), e);
                // 进入人工处理队列
                alertOperationsTeam(saga);
            }
        }
    }
    
    private void resumeSaga(SagaInstance saga) {
        SagaOrchestrator orchestrator = orchestratorFactory.get(saga.getSagaType());
        
        switch (saga.getCurrentState()) {
            case IN_PROGRESS:
                // 从上次成功的步骤继续
                orchestrator.continueFromLastStep(saga);
                break;
            case COMPENSATING:
                // 继续补偿流程
                orchestrator.resumeCompensation(saga);
                break;
            default:
                log.warn("Unexpected saga state: {}", saga.getCurrentState());
        }
    }
}
```

## 5. 消息传递与可靠性

### 5.1 消息传递语义

Saga依赖消息传递协调步骤，消息系统必须保证：

- **至少一次投递（At-least-once delivery）**：消息不丢失，但可能重复
- **顺序保证（Ordering）**：同一Saga的消息按顺序处理
- **持久化（Durability）**：消息在确认前持久化存储

### 5.2 消息重复处理

由于至少一次投递，消费者必须幂等：

```java
@Service
public class OrderEventHandler {
    
    @Transactional
    public void handleOrderCreated(OrderCreatedEvent event) {
        // 使用事件ID去重
        if (processedEventRepository.existsByEventId(event.getEventId())) {
            log.info("Event {} already processed, skipping", event.getEventId());
            return;
        }
        
        // 处理事件
        processOrderCreation(event);
        
        // 记录已处理
        processedEventRepository.save(new ProcessedEvent(event.getEventId()));
    }
}
```

### 5.3 消息顺序保证

对于编排式Saga，协调器可以按顺序发送命令。对于协同式Saga，需要确保消费者按顺序处理：

```java
// 使用分区保证顺序
@KafkaListener(topics = "order-events", groupId = "payment-service",
               concurrency = "3") // 3个并发消费者
public void handleOrderEvent(OrderEvent event) {
    // Kafka保证同一分区内的消息顺序
    // 使用orderId作为分区键，确保同一订单的事件顺序处理
}

// 生产时指定分区键
kafkaTemplate.send("order-events", event.getOrderId(), event);
```

### 5.4 消息超时与死信队列

```java
@KafkaListener(topics = "saga-commands")
public void handleSagaCommand(SagaCommand command) {
    try {
        executeCommand(command);
    } catch (RetryableException e) {
        // 重试，延迟投递到死信队列
        throw e; // 让Kafka自动重试
    } catch (NonRetryableException e) {
        // 直接送入死信队列
        deadLetterQueue.send(command, e);
    }
}
```

## 6. 实际应用场景

### 6.1 电商订单处理

```
创建订单 → 扣减库存 → 处理支付 → 创建物流单 → 发送通知
   │         │         │          │          │
   │         │         │          │          └─ 不可逆（已发送）
   │         │         │          └─ 可补偿（取消物流单）
   │         │         └─ 可补偿（退款）
   │         └─ 可补偿（释放库存）
   └─ 可补偿（取消订单）
```

**设计要点**：
- 将"发送通知"放在最后，因为不可逆
- 支付前进行库存预占，避免超卖
- 支付超时自动释放库存

### 6.2 金融转账

```
冻结转出金额 → 扣减转出账户 → 增加转入账户 → 解冻金额 → 发送通知
```

**设计要点**：
- 使用"冻结"机制，避免资金长时间锁定
- 转账操作记录详细日志，满足审计要求
- 补偿操作同样记录审计日志

### 6.3 旅游预订

```
预订航班 → 预订酒店 → 预订租车 → 购买保险 → 发送确认邮件
```

**设计要点**：
- 各预订独立，任一失败可单独补偿
- 保险和租车可能有依赖关系（需要知道航班信息）
- 确认邮件最后发送

### 6.4 微服务拆分后的数据迁移

```
创建新表 → 双写数据 → 校验一致性 → 切换读流量 → 停止双写 → 删除旧表
```

**设计要点**：
- 每个步骤可独立回滚
- 校验步骤是关键检查点
- 切换流量需要渐进式（灰度发布）

## 7. 框架与工具

### 7.1 Java生态

#### 7.1.1 Axon Framework

Axon提供完整的CQRS/Event Sourcing/Saga支持：

```java
@SagaEventHandler(associationProperty = "orderId")
public class OrderSaga {
    
    @StartSaga
    @SagaEventHandler(associationProperty = "orderId")
    public void handle(OrderCreatedEvent event) {
        SagaLifecycle.associateWith("payment", event.getPaymentId());
        commandGateway.send(new ProcessPaymentCommand(event.getPaymentId()));
    }
    
    @SagaEventHandler(associationProperty = "payment", keyName = "paymentId")
    public void on(PaymentProcessedEvent event) {
        commandGateway.send(new ReserveInventoryCommand(event.getOrderId()));
    }
    
    @EndSaga
    @SagaEventHandler(associationProperty = "orderId")
    public void on(OrderShippedEvent event) {
        // Saga完成
    }
    
    @SagaEventHandler(associationProperty = "orderId")
    public void on(PaymentFailedEvent event) {
        // 触发补偿
        commandGateway.send(new CancelOrderCommand(event.getOrderId()));
    }
}
```

**特点**：
- 与Spring深度集成
- 内置Saga状态持久化
- 支持编排和协同两种模式
- 提供分布式追踪

#### 7.1.2 Seata (Alibaba)

Seata是阿里巴巴开源的分布式事务解决方案，支持Saga模式：

```json
// 状态机定义（JSON）
{
    "startState": "CreateOrder",
    "states": {
        "CreateOrder": {
            "type": "service",
            "serviceName": "orderService.create",
            "next": "DeductInventory",
            "catch": [{ "error": "*", "next": "CompensateOrder" }]
        },
        "DeductInventory": {
            "type": "service", 
            "serviceName": "inventoryService.deduct",
            "next": "ProcessPayment",
            "catch": [{ "error": "*", "next": "CompensateInventory" }]
        },
        "ProcessPayment": {
            "type": "service",
            "serviceName": "paymentService.process",
            "next": "Succeed",
            "catch": [{ "error": "*", "next": "CompensatePayment" }]
        },
        "CompensatePayment": {
            "type": "service",
            "serviceName": "paymentService.refund",
            "next": "CompensateInventory"
        },
        "CompensateInventory": {
            "type": "service",
            "serviceName": "inventoryService.release",
            "next": "CompensateOrder"
        },
        "CompensateOrder": {
            "type": "service",
            "serviceName": "orderService.cancel",
            "next": "Fail"
        },
        "Succeed": { "type": "succeed" },
        "Fail": { "type": "fail" }
    }
}
```

**特点**：
- 可视化状态机设计器
- 支持注解和JSON两种定义方式
- 与Spring Cloud集成
- 提供事务监控和运维界面

#### 7.1.3 Camunda

Camunda是工作流引擎，也可用于Saga编排：

```java
// BPMN流程定义
public class OrderSagaProcess {
    
    @Autowired
    private RuntimeService runtimeService;
    
    public void startOrderSaga(OrderRequest request) {
        Map<String, Object> variables = new HashMap<>();
        variables.put("orderId", request.getOrderId());
        variables.put("amount", request.getAmount());
        
        runtimeService.startProcessInstanceByKey("orderSaga", variables);
    }
}

// BPMN中定义补偿边界事件
// <boundaryEvent id="compensatePayment" attachedToRef="processPayment">
//   <compensateEventDefinition />
// </boundaryEvent>
```

**特点**：
- 基于BPMN标准
- 可视化流程设计
- 完善的监控和运维
- 适合复杂业务流程

### 7.2 .NET生态

#### 7.2.1 MassTransit

```csharp
public class OrderSaga : MassTransitStateMachine<OrderState>
{
    public State Created { get; private set; }
    public State InventoryReserved { get; private set; }
    public State Paid { get; private set; }
    
    public Event<OrderCreated> OrderCreated { get; private set; }
    public Event<InventoryReserved> InventoryReserved { get; private set; }
    public Event<PaymentProcessed> PaymentProcessed { get; private set; }
    
    public OrderSaga()
    {
        InstanceState(x => x.CurrentState);
        
        Initially(
            When(OrderCreated)
                .Then(context => context.Instance.OrderId = context.Data.OrderId)
                .Publish(context => new ReserveInventoryCommand(context.Data.OrderId))
                .TransitionTo(Created));
        
        During(Created,
            When(InventoryReserved)
                .Publish(context => new ProcessPaymentCommand(context.Instance.OrderId))
                .TransitionTo(InventoryReserved));
        
        During(InventoryReserved,
            When(PaymentProcessed)
                .Then(context => context.Instance.Completed = DateTime.UtcNow)
                .Finalize());
    }
}
```

### 7.3 Go生态

#### 7.3.1 Temporal

Temporal是新兴的工作流平台，支持多语言：

```go
func OrderSaga(ctx workflow.Context, order Order) error {
    // 设置重试策略
    ao := workflow.ActivityOptions{
        StartToCloseTimeout: 10 * time.Second,
        RetryPolicy: &temporal.RetryPolicy{
            MaximumAttempts: 3,
        },
    }
    ctx = workflow.WithActivityOptions(ctx, ao)
    
    // 执行步骤
    var orderID string
    err := workflow.ExecuteActivity(ctx, CreateOrder, order).Get(ctx, &orderID)
    if err != nil {
        return err // 第一步失败，无需补偿
    }
    
    // 注册补偿函数
    compensation := NewCompensationStack()
    compensation.Push(func() error {
        return workflow.ExecuteActivity(ctx, CancelOrder, orderID).Get(ctx, nil)
    })
    
    var paymentID string
    err = workflow.ExecuteActivity(ctx, ProcessPayment, order).Get(ctx, &paymentID)
    if err != nil {
        compensation.Compensate(ctx) // 执行补偿
        return err
    }
    compensation.Push(func() error {
        return workflow.ExecuteActivity(ctx, RefundPayment, paymentID).Get(ctx, nil)
    })
    
    err = workflow.ExecuteActivity(ctx, ReserveInventory, order).Get(ctx, nil)
    if err != nil {
        compensation.Compensate(ctx)
        return err
    }
    
    return nil
}
```

**特点**：
- 持久化工作流状态
- 自动故障恢复
- 支持长时间运行（天/月/年）
- 多语言SDK

## 8. 设计最佳实践

### 8.1 Saga设计 checklist

- [ ] **识别业务边界**：明确哪些操作属于同一Saga
- [ ] **定义补偿策略**：每个步骤是否有对应的补偿操作
- [ ] **处理不可逆操作**：将邮件发送等操作放在最后
- [ ] **保证幂等性**：所有操作和补偿都能安全重试
- [ ] **设置超时**：每个步骤和整个Saga都需要超时机制
- [ ] **持久化状态**：Saga执行状态必须持久化
- [ ] **监控与告警**：建立Saga执行监控和异常告警
- [ ] **人工干预流程**：设计无法自动补偿时的处理流程
- [ ] **测试策略**：单元测试、集成测试、混沌测试
- [ ] **文档化**：Saga流程和补偿逻辑必须文档化

### 8.2 常见陷阱

#### 8.2.1 补偿遗漏

**问题**：某些步骤没有设计补偿操作。

**案例**：发送优惠券后无法撤回。

**解决**：设计时强制要求每个步骤都有补偿方案，或标记为不可逆。

#### 8.2.2 补偿顺序错误

**问题**：补偿未按相反顺序执行。

**案例**：先释放了库存，但支付还未退款，导致超卖。

**解决**：使用栈结构管理补偿顺序。

#### 8.2.3 忽略网络分区

**问题**：假设网络总是可靠的。

**案例**：补偿命令在网络分区期间丢失。

**解决**：使用可靠消息队列，保证至少一次投递。

#### 8.2.4 状态不一致窗口

**问题**：补偿执行期间，系统处于不一致状态。

**案例**：退款处理中，用户查询订单显示已支付但库存已释放。

**解决**：设计状态机，明确中间状态的业务含义。

#### 8.2.5 级联失败

**问题**：一个服务的故障导致大量Saga补偿。

**案例**：支付服务故障，所有进行中的订单都开始退款。

**解决**：
- 设置补偿速率限制
- 区分可重试错误和不可恢复错误
- 使用熔断器防止级联

### 8.3 性能优化

#### 8.3.1 并行执行

没有依赖关系的步骤可以并行：

```
创建订单
    │
    ├─► 扣减库存 ──┐
    │              │
    ├─► 验证地址 ──┼─► 处理支付 ──► 创建物流单 ──► 发送通知
    │              │
    └─► 检查风控 ──┘
```

#### 8.3.2 异步补偿

补偿不需要实时完成，可以异步处理：

```java
// 同步标记失败，异步执行补偿
public void failSagaAsync(SagaInstance saga) {
    sagaRepository.markCompensating(saga.getId());
    
    // 发送到补偿队列，异步处理
    compensationQueue.send(new CompensationTask(saga.getId()));
}
```

#### 8.3.3 批量补偿

相似Saga的补偿可以批量处理：

```java
@Scheduled(fixedRate = 300000) // 每5分钟
public void batchCompensate() {
    List<SagaInstance> toCompensate = sagaRepository
        .findByStateAndCompensateBefore(SagaState.COMPENSATING, Instant.now());
    
    // 按服务分组，批量调用
    Map<String, List<String>> grouped = toCompensate.stream()
        .collect(Collectors.groupingBy(
            SagaInstance::getFailedService,
            Collectors.mapping(SagaInstance::getId, Collectors.toList())
        ));
    
    grouped.forEach((service, sagaIds) -> {
        compensationClient.batchCompensate(service, sagaIds);
    });
}
```

## 9. 监控与运维

### 9.1 关键指标

| 指标 | 说明 | 告警阈值 |
|------|------|---------|
| Saga成功率 | 成功完成的Saga占比 | < 95% |
| 平均完成时间 | Saga从启动到完成的耗时 | > P99阈值 |
| 补偿率 | 需要补偿的Saga占比 | > 5% |
| 补偿成功率 | 补偿操作成功占比 | < 99% |
| 挂起Saga数 | 长时间未完成的Saga | > 100 |
| 死信队列深度 | 无法处理的消息数 | > 1000 |

### 9.2 分布式追踪

使用OpenTelemetry等工具追踪Saga执行：

```java
@SagaEventHandler
public void handleOrderCreated(OrderCreatedEvent event) {
    Span span = tracer.spanBuilder("saga.order.create")
        .setParent(Context.current().with(Span.current()))
        .setAttribute("saga.id", event.getSagaId())
        .setAttribute("order.id", event.getOrderId())
        .startSpan();
    
    try (Scope scope = span.makeCurrent()) {
        processOrderCreation(event);
        span.setStatus(StatusCode.OK);
    } catch (Exception e) {
        span.setStatus(StatusCode.ERROR, e.getMessage());
        span.recordException(e);
        throw e;
    } finally {
        span.end();
    }
}
```

### 9.3 告警设计

```yaml
# Prometheus告警规则
alerts:
  - alert: SagaCompensationRateHigh
    expr: rate(saga_compensations_total[5m]) / rate(saga_started_total[5m]) > 0.1
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Saga补偿率过高"
      
  - alert: SagaHanging
    expr: saga_in_progress_duration_seconds > 3600
    for: 0m
    labels:
      severity: critical
    annotations:
      summary: "Saga执行超时"
      
  - alert: CompensationFailure
    expr: rate(compensation_failures_total[5m]) > 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "补偿操作失败，需要人工介入"
```

## 10. 与其他模式的比较

### 10.1 Sagas vs 两阶段提交（2PC）

| 特性 | 2PC | Sagas |
|------|-----|-------|
| 一致性 | 强一致性 | 最终一致性 |
| 性能 | 低（锁定资源） | 高（无全局锁） |
| 可用性 | 协调器故障时不可用 | 服务可用性不受影响 |
| 复杂度 | 协议复杂 | 业务逻辑复杂 |
| 适用场景 | 短事务、强一致要求 | 长事务、高可用要求 |

### 10.2 Sagas vs TCC（Try-Confirm-Cancel）

TCC是另一种分布式事务模式：

- **Try**：预留资源
- **Confirm**：确认执行
- **Cancel**：取消预留

| 特性 | TCC | Sagas |
|------|-----|-------|
| 资源锁定 | Try阶段锁定 | 无锁定，直接执行 |
| 侵入性 | 需要业务改造（3个接口） | 补偿逻辑即可 |
| 一致性 | 更接近强一致 | 最终一致 |
| 复杂度 | 业务实现复杂 | 补偿设计复杂 |
| 适用场景 | 金融等高一致场景 | 一般业务场景 |

### 10.3 Sagas vs 事件溯源（Event Sourcing）

事件溯源将状态变化记录为事件序列，与Sagas天然契合：

- **Saga状态**：可以用事件溯源持久化
- **补偿操作**：可以发布补偿事件
- **审计追踪**：事件日志天然支持审计

但两者关注点不同：
- **Sagas**：关注跨服务事务协调
- **Event Sourcing**：关注单一服务内的状态管理

## 11. 总结

Sagas模式是分布式系统中管理长时间运行事务的核心模式。它通过以下设计哲学解决分布式事务难题：

1. **接受最终一致性**：在业务可接受范围内，允许短暂的不一致状态
2. **补偿而非回滚**：本地事务已提交，通过补偿操作撤销语义效果
3. **状态显式管理**：Saga的执行状态必须显式持久化和管理
4. **消息驱动协调**：通过可靠消息传递协调各服务步骤

选择编排式还是协同式，取决于具体场景：

- **编排式**：适合复杂流程、需要强控制、团队规模较小的场景
- **协同式**：适合简单流程、高可用要求、服务自治的场景

无论选择哪种方式，都必须关注：

- 补偿事务的幂等性和可重试性
- 不可逆操作的识别和处理
- 完善的监控和告警机制
- 人工干预的兜底方案

Sagas模式不是银弹，它增加了系统的复杂性，但在微服务架构下，它是处理跨服务事务最实用的方案之一。正确理解和实施Sagas模式，是构建可靠分布式系统的关键能力。

---

**参考资源**：
- [Original Saga Pattern Paper by Hector Garcia-Molina](http://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
- [Microservices Patterns by Chris Richardson](https://microservices.io/patterns/data/saga.html)
- [Microsoft Docs: Saga distributed transactions pattern](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/saga)
- [Axon Framework Documentation](https://docs.axoniq.io/)
- [Seata Documentation](https://seata.io/)
- [Temporal Documentation](https://docs.temporal.io/)

