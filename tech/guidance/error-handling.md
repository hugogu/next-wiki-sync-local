---
title: "异常处理规范"
path: "tech/guidance/error-handling"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:08.823Z"
---
# 异常处理规范

异常处理是软件工程中最重要的基础能力之一。良好的异常处理机制能够显著提升服务的稳定性、可维护性和用户体验。本文档从设计原则、分类体系、实现规范到最佳实践，提供一套完整的异常处理指南。

---

## 1. 异常处理的目的

异常处理的根本目的在于：

1. **提高服务稳定性** —— 在异常情况下，系统能够优雅降级，避免级联故障
2. **保障用户体验** —— 只将具有业务含义的异常暴露给用户，系统自身的问题不应让用户感知
3. **确保数据一致性** —— 在异常场景下，通过事务、补偿等机制保证数据状态正确
4. **提供诊断信息** —— 为运维和开发人员提供足够的上下文，便于快速定位和修复问题

> **核心原则**：异常处理不是"掩盖问题"，而是"优雅地处理问题"。

---

## 2. 基本原则

### 2.1 区分业务异常与系统异常

| 维度 | 业务异常 | 系统异常 |
|------|---------|---------|
| 产生原因 | 违反业务规则 | 系统运行故障 |
| 用户感知 | 需要明确告知用户 | 原则上不让用户感知 |
| 处理方式 | 返回明确的错误码和提示 | 记录日志、触发告警、自动恢复 |
| 示例 | 余额不足、参数校验失败 | 数据库连接断开、内存溢出 |

**关键决策**：只将具有业务含义的异常暴露给用户。系统自身的问题，原则上不要让用户有感知。

### 2.2 不要用异常处理正常业务逻辑

> **反模式警示**：不要使用异常处理机制处理正常情况下就会出现的业务情况。

**❌ 错误示例**：
```java
try {
    withdraw(account, amount);
} catch (InsufficientBalanceException e) {
    // 余额不足是正常业务场景，不应该用异常处理
    return Result.fail("余额不足");
}
```

**✅ 正确做法**：
```java
BalanceCheckResult result = account.canWithdraw(amount);
if (!result.isAllowed()) {
    return Result.fail(result.getReason()); // 正常业务流程分支
}
withdraw(account, amount);
```

**判断标准**：如果该"异常"在业务上预期会发生（如余额不足、库存不足），则不应使用异常机制处理。

### 2.3 分离异常检查与正常流程

异常情况的检查与发现，应与正常业务流程分离。这体现了**关注点分离（Separation of Concerns）**的设计原则。

**✅ 推荐做法**：
- 使用前置校验（Guard Clauses）提前排除异常情况
- 使用返回值或 Optional 表达可能的失败
- 将异常处理逻辑抽取到专门的异常处理器中

### 2.4 尽快失败（Fail Fast）

> 一但发现不太符合当下场景的情况，直接终止当前方法的执行，并抛出异常。

**好处**：
- 避免错误状态在系统中传播，减少排查范围
- 防止脏数据产生
- 降低系统资源浪费

**❌ 延迟失败的危害**：
```java
public void processOrder(Order order) {
    validateOrder(order); // 如果这里不抛异常...
    saveToDatabase(order);  // ...数据可能已经部分写入
    sendNotification(order); // ...通知可能已经发出
    // 最后才发现问题，回滚成本极高
}
```

---

## 3. 异常分类体系

### 3.1 业务异常（Business Exception）

"业务异常"常常被用来泛指所有非正向主流程的业务场景。但是这些场景的处理，在实现上，是否需要异常机制处理这些场景，需要谨慎判断，避免出现使用异常机制处理正常业务的情况。

**典型案例分析**：

> **案例：提现余额不足**
> 
> 对于"提现"操作，账户余额不足时，会提现失败。这种场景，一般并不建议使用异常来处理，而建议把这种场景做为常规业务流程中的一种。即使使用异常机制来处理，也应当与系统异常严格区分出来。

**业务异常的核心要求**：

一个业务异常需要达成如下几个要求：

1. **承载业务含义** —— 异常名称和消息应清晰表达业务语义
2. **明确定义的 ErrorCode** —— 使用 ErrorCode 或其它能把每个业务异常明确区分出来的机制
3. **明确用户操作指引** —— 告知用户需要执行的操作
4. **明确运营支持需求** —— 告知运营团队所需要提供的支持与协助

**业务异常的实现形式**：

业务异常通常表现为自定义的异常类（因为需要携带自定义的信息及异常发生的上下文）：

```java
public class BusinessException extends RuntimeException {
    private final ErrorCode errorCode;
    private final Map<String, Object> context;
    
    public BusinessException(ErrorCode errorCode, String message, Map<String, Object> context) {
        super(message);
        this.errorCode = errorCode;
        this.context = context;
    }
    
    // Getters...
}
```

### 3.2 技术异常（Technical Exception）

技术异常可以分为两类：

#### 3.2.1 可预见的技术异常

可预见的技术异常应当在系统设计时，通过预先设计的异常处理机制进行规避。避免异常的发生。

**常见可预见异常**：

| 异常类型 | 预防措施 | 监控告警 |
|---------|---------|---------|
| 磁盘满 | 磁盘容量监控、日志轮转 | 磁盘使用率 > 80% |
| FileDescriptor 用尽 | 连接池配置、资源限制 | FD 使用率监控 |
| 网络中断 | 重试机制、熔断降级 | 网络连通性监控 |
| 第三方服务不可用 | 熔断器、降级策略 | 服务健康检查 |

**处理原则**：
- 尽量以编程语言内置的异常的形式表现出来
- 通过架构设计提前规避（如连接池、限流、熔断）
- 配置完善的监控告警，在异常发生前预警

#### 3.2.2 不可预见的技术异常

不可预见的异常，应当能在服务内，以统一的方式全局地进行处理，避免巴洛克式异常处理（即，每个地方都做自己的异常处理，每个地方的异常处理方式又非常相似。）

**常见不可预见异常**：
- 运行时的 `NullPointerException`
- `IllegalArgumentException`
- `IndexOutOfBoundsException`
- 并发修改异常

**解决策略**：

1. **添加充分的测试** —— 在集成测试时提前捕捉
2. **统一全局异常处理** —— 通过 AOP 或中间件统一捕获未知异常
3. **为未知异常添加告警规则** —— 在系统发生未知异常时，能第一时间发现

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnknownException(Exception ex, WebRequest request) {
        // 1. 记录详细日志
        log.error("Unknown exception occurred", ex);
        
        // 2. 发送告警通知
        alertService.sendAlert("UNKNOWN_EXCEPTION", ex.getMessage());
        
        // 3. 返回用户友好的错误信息（不暴露技术细节）
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(new ErrorResponse("SYSTEM_ERROR", "系统繁忙，请稍后重试"));
    }
}
```

---

## 4. 实现规范

### 4.1 自定义异常设计

> 自定义异常尽量从问题本身的性质出发定义异常，避免以具体场景、发送方、处理方的不同而定义不同的异常类型，以避免异常数量的膨胀。

**❌ 反模式：按场景定义异常**
```java
// 异常数量膨胀，难以管理
public class WithdrawInsufficientBalanceException extends Exception {}
public class TransferInsufficientBalanceException extends Exception {}
public class PaymentInsufficientBalanceException extends Exception {}
```

**✅ 正确做法：按性质定义异常**
```java
// 统一的余额不足异常，通过上下文区分场景
public class InsufficientBalanceException extends BusinessException {
    public InsufficientBalanceException(String operationType, BigDecimal required, BigDecimal available) {
        super(ErrorCode.INSUFFICIENT_BALANCE, 
              String.format("%s 操作需要 %s，当前可用余额 %s", operationType, required, available),
              Map.of("operation", operationType, "required", required, "available", available));
    }
}
```

**异常命名规范**：

| 命名模式 | 示例 | 适用场景 |
|---------|------|---------|
| `[性质]Exception` | `ValidationException` | 通用异常 |
| `[性质]Error` | `ConfigurationError` | 严重错误 |
| `[动作][性质]Exception` | `PaymentTimeoutException` | 特定动作异常 |

### 4.2 异常的传递

异常传递应遵循以下原则：

1. **不吞没异常** —— 捕获异常后至少记录日志，不要空 catch 块
2. **不丢失堆栈** —— 包装异常时保留原始异常（`new Exception("msg", original)`）
3. **适时转换** —— 将底层异常转换为业务异常，避免暴露实现细节
4. **避免过度包装** —— 不要层层包装，每层的异常应增加有价值的上下文

**✅ 正确的异常转换**：
```java
public void createOrder(OrderRequest request) {
    try {
        database.save(order);
    } catch (SQLException e) {
        // 转换异常，增加业务上下文
        throw new OrderCreationException("订单创建失败，订单号: " + request.getOrderNo(), e);
    }
}
```

**❌ 错误的异常处理**：
```java
try {
    // 某些操作
} catch (Exception e) {
    // ❌ 吞没异常，问题被隐藏
}

try {
    // 某些操作
} catch (Exception e) {
    throw new RuntimeException("出错了"); // ❌ 丢失原始堆栈
}
```

### 4.3 异常日志规范

异常日志是排查问题的重要依据，应遵循以下规范：

**必须记录的信息**：
- 异常类型和消息
- 完整堆栈跟踪
- 发生时间
- 请求上下文（用户 ID、请求 ID、业务单号等）
- 相关参数（注意脱敏）

**日志级别选择**：

| 异常类型 | 日志级别 | 说明 |
|---------|---------|------|
| 业务异常（预期内） | WARN | 用户操作导致的异常 |
| 可预见的系统异常 | ERROR | 系统问题，需要关注 |
| 不可预见的异常 | ERROR + 告警 | 可能代表 Bug，需要立即处理 |

**日志格式示例**：
```
[2024-01-15 10:23:45] [ERROR] [requestId=abc123] [userId=10086]
Payment failed for order: ORDER_20240115001
Exception: InsufficientBalanceException: 支付需要 1000.00，当前余额 500.00
    at com.example.PaymentService.process(PaymentService.java:45)
    ...
```

### 4.4 异常与事务

异常处理与事务管理密切相关：

**规则**：
- 业务异常通常需要回滚事务（数据状态不一致）
- 某些业务异常可能不需要回滚（如部分成功场景）
- 系统异常通常需要回滚，避免脏数据

**Spring 示例**：
```java
@Transactional(rollbackFor = BusinessException.class, noRollbackFor = PartialSuccessException.class)
public void processOrder(Order order) {
    // 业务逻辑
}
```

---

## 5. 最佳实践

### 5.1 异常设计 checklist

在设计异常体系时，检查以下要点：

- [ ] 异常是否按"性质"而非"场景"定义？
- [ ] 每个异常是否有明确的 ErrorCode？
- [ ] 异常消息是否对用户友好（业务异常）或对开发友好（系统异常）？
- [ ] 是否保留了完整的异常上下文？
- [ ] 异常处理是否避免了空 catch 块？
- [ ] 包装异常时是否保留了原始堆栈？
- [ ] 是否配置了全局异常处理器？
- [ ] 是否为未知异常配置了告警？

### 5.2 错误码设计规范

错误码是异常体系的重要组成部分：

**推荐格式**：`[系统标识]_[模块]_[错误类型]_[序号]`

示例：
- `PAY_001_001` —— 支付系统-账户模块-余额不足
- `ORD_002_003` —— 订单系统-创建模块-商品已下架

**错误码分类**：

| 类型 | 范围 | 说明 |
|------|------|------|
| 系统级错误 | `SYS_xxx` | 基础设施问题 |
| 业务级错误 | `[业务]_xxx` | 业务规则违反 |
| 参数错误 | `PARAM_xxx` | 输入校验失败 |
| 权限错误 | `AUTH_xxx` | 认证授权问题 |

### 5.3 跨服务异常处理

在微服务架构中，异常需要在服务间传递：

**策略**：
1. **统一错误响应格式** —— 所有服务使用相同的错误响应结构
2. **错误码映射** —— 下游服务的错误码映射为上游业务的错误码
3. **上下文传递** —— 通过 Trace ID 串联跨服务的异常链路

**示例**：
```json
{
  "success": false,
  "errorCode": "PAY_001_001",
  "errorMessage": "余额不足",
  "traceId": "abc123-def456",
  "timestamp": "2024-01-15T10:23:45Z",
  "details": {
    "required": 1000.00,
    "available": 500.00
  }
}
```

### 5.4 异常监控与告警

建立完善的异常监控体系：

**监控维度**：
- 异常发生频率（按类型、服务、时间分布）
- 异常恢复时间（MTTR）
- 异常影响范围（受影响用户数、交易数）

**告警策略**：
- 新业务异常出现 → 立即告警（可能代表新场景未处理）
- 已知异常频率突增 → 立即告警（可能代表系统故障）
- 异常持续未恢复 → 升级告警（可能代表严重问题）

---

## 6. 语言特定规范

### 6.1 Java 异常处理

**受检异常 vs 非受检异常**：
- 业务异常：使用非受检异常（RuntimeException 子类）
- 系统异常：使用非受检异常
- 仅在需要强制调用方处理时使用受检异常

**推荐模式**：
```java
// 使用 Optional 避免 NullPointerException
Optional<User> user = userRepository.findById(id);

// 使用 Result 类型处理业务失败
Result<Order> result = orderService.create(request);
if (result.isFailure()) {
    return ResponseEntity.badRequest().body(result.getError());
}
```

### 6.2 Python 异常处理

**EAFP vs LBYL**：
- Python 哲学倾向于 "Easier to Ask for Forgiveness than Permission"
- 但业务场景建议先校验（LBYL），避免异常开销

**自定义异常**：
```python
class BusinessError(Exception):
    def __init__(self, code: str, message: str, context: dict = None):
        self.code = code
        self.context = context or {}
        super().__init__(message)

# 使用
raise BusinessError("PAY_001_001", "余额不足", {"required": 1000, "available": 500})
```

### 6.3 Go 错误处理

Go 没有异常机制，使用 error 返回值：

**规范**：
- 错误应包含完整上下文
- 使用 `fmt.Errorf("...: %w", err)` 包装错误
- 定义哨兵错误（Sentinel Errors）用于判断

```go
var ErrInsufficientBalance = errors.New("余额不足")

func Withdraw(account string, amount decimal.Decimal) error {
    balance, err := getBalance(account)
    if err != nil {
        return fmt.Errorf("查询余额失败: %w", err)
    }
    if balance.LessThan(amount) {
        return fmt.Errorf("%w: 需要 %s, 可用 %s", ErrInsufficientBalance, amount, balance)
    }
    // ...
}
```

---

## 7. 总结

良好的异常处理是系统稳定性的基石。核心要点：

1. **区分业务异常和系统异常** —— 不同异常，不同处理策略
2. **不用异常处理正常业务** —— 异常是例外，不是流程分支
3. **尽快失败** —— 发现问题立即终止，避免错误扩散
4. **全局统一处理** —— 避免巴洛克式异常处理
5. **保留完整上下文** —— 异常信息要足够诊断问题
6. **建立监控告警** —— 异常是系统健康的晴雨表

> **记住**：异常处理的目标不是"消灭异常"，而是"优雅地处理异常"。一个从不抛出异常的系统，可能是一个从不检查错误的系统。

