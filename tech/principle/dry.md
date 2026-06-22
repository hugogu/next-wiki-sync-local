---
title: "DRY原则：从理论到实践的完整指南"
path: "tech/principle/dry"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:11.179Z"
---
# DRY原则：从理论到实践的完整指南

DRY（Don't Repeat Yourself，不要重复自己）是软件工程中最基础也最重要的原则之一。它看似简单——"不要重复代码"——但在实际应用中却包含着深刻的工程智慧和丰富的实践细节。本文将从理论根源、判定标准、实践模式、常见误区、与其他原则的权衡等多个维度，全面解析DRY原则，帮助开发者建立系统性的认知框架。

---

## 一、DRY原则的理论根基

### 1.1 原则的起源与定义

DRY原则由Andy Hunt和Dave Thomas在1999年出版的《程序员修炼之道》（The Pragmatic Programmer）中首次系统性地提出。其核心定义是：

> **"Every piece of knowledge must have a single, unambiguous, authoritative representation within a system."**
> （系统中的每一条知识都必须有单一的、无歧义的、权威的表示。）

这个定义远比"不要重复代码"深刻。关键在于理解"知识"（knowledge）的含义——DRY针对的不是代码文本的重复，而是**业务逻辑、领域概念、系统规则的重复表达**。

### 1.2 知识的本质与分类

在软件系统中，"知识"可以表现为多种形式：

| 知识类型 | 具体表现 | 重复风险 |
|---------|---------|---------|
| **业务规则** | 验证逻辑、计算公式、状态流转 | 散落在多个服务中 |
| **数据结构** | 实体定义、DTO、数据库Schema | 前后端不一致 |
| **配置信息** | 超时时间、重试策略、阈值参数 | 硬编码在多处 |
| **流程定义** | 审批流程、状态机、业务编排 | 代码与文档不一致 |
| **技术决策** | 架构约束、编码规范、接口契约 | 口头约定未文档化 |

### 1.3 重复的危害：为什么DRY如此重要

代码重复带来的问题远不止"看起来不优雅"这么简单：

**1. 维护成本指数级增长**

当同一知识在N处重复时，任何变更都需要修改N处。假设每处修改的成功率是90%，那么整体成功率就是0.9^N。当N=10时，成功率已经降至35%。

**2. 不一致性风险**

人类天生不擅长机械地重复相同操作。多处实现必然产生细微差异，这些差异在初期可能无害，但随着系统演进，会成为难以追踪的bug源头。

**3. 认知负担**

开发者需要理解"这几处代码是否真的相同"还是"看似相同实则不同"。这种不确定性增加了代码审查的难度，也提高了新成员上手的门槛。

**4. 测试膨胀**

重复的代码需要重复的测试。测试代码本身也需要维护，形成恶性循环。

---

## 二、DRY的判定标准：识别真正的重复

### 2.1 语法重复 vs 语义重复

这是理解DRY最关键的区别：

**语法重复（Syntactic Duplication）**
- 代码文本的字符级相似
- 可以通过代码 diff 工具检测
- 示例：两个方法有相同的5行参数校验逻辑

**语义重复（Semantic Duplication）**
- 概念、意图、知识的重复
- 代码可能看起来完全不同
- 示例：订单折扣计算和优惠券计算使用了相同的"满减规则"业务逻辑

**DRY原则关注的是语义重复，而非语法重复。**

### 2.2 重复识别的四象限模型

我们可以用"变化频率"和"变化同步性"两个维度来评估重复的风险：

```
                    变化同步性
                 必须同步    可能独立
              ┌─────────┬─────────┐
    高变化频率 │  危险区   │  机会区   │
              │ (必须DRY) │ (适度抽象)│
变化频率 ─────┼─────────┼─────────┤
    低变化频率 │  安全区   │  过度区   │
              │ (可容忍)  │ (避免过度)│
              └─────────┴─────────┘
```

**危险区（高频率 + 必须同步）**：这是最危险的情况。例如支付金额计算逻辑，任何变更都必须全局生效，且经常因业务调整而变化。必须立即DRY。

**安全区（低频率 + 必须同步）**：虽然必须同步，但很少变化。例如国家代码ISO标准映射，可以容忍一定程度的重复。

**机会区（高频率 + 可能独立）**：变化频繁但可能独立演进。例如两个业务线的用户注册流程，当前相似但未来可能分化。需要谨慎抽象，保留扩展点。

**过度区（低频率 + 可能独立）**：这是过度设计的温床。强行抽象会增加不必要的耦合。

### 2.3 判定检查清单

在决定是否消除重复前，问自己以下问题：

1. **知识一致性**：这两处代码表达的是同一个业务概念吗？
2. **变化同步性**：当业务规则变化时，这两处必须同时修改吗？
3. **变化频率**：这个知识预计多久会变化一次？
4. **错误成本**：如果这两处出现不一致，会产生什么后果？
5. **抽象成本**：消除重复会引入什么复杂性？是否值得？

只有当问题1、2的回答是"是"，且问题4的成本足够高时，才应该优先消除重复。

---

## 三、DRY的实践模式与技法

### 3.1 代码层面的DRY实践

#### 3.1.1 提取方法/函数（Extract Method）

最基础的DRY技法。当发现多段代码执行相同操作时，提取为共享函数。

**示例：参数校验逻辑的提取**

```kotlin
// ❌ 重复：多处相同的校验逻辑
fun createOrder(request: CreateOrderRequest) {
    if (request.userId.isBlank()) throw ValidationException("userId不能为空")
    if (request.amount <= 0) throw ValidationException("amount必须大于0")
    if (request.currency !in SUPPORTED_CURRENCIES) throw ValidationException("不支持的货币类型")
    // ... 业务逻辑
}

fun updateOrder(request: UpdateOrderRequest) {
    if (request.userId.isBlank()) throw ValidationException("userId不能为空")
    if (request.amount <= 0) throw ValidationException("amount必须大于0")
    if (request.currency !in SUPPORTED_CURRENCIES) throw ValidationException("不支持的货币类型")
    // ... 业务逻辑
}

// ✅ DRY：提取共享校验逻辑
object OrderValidation {
    fun validate(request: OrderRequest) {
        require(request.userId.isNotBlank()) { "userId不能为空" }
        require(request.amount > 0) { "amount必须大于0" }
        require(request.currency in SUPPORTED_CURRENCIES) { "不支持的货币类型" }
    }
}

fun createOrder(request: CreateOrderRequest) {
    OrderValidation.validate(request)
    // ... 业务逻辑
}
```

#### 3.1.2 模板方法模式（Template Method）

当多个算法有相同的骨架但具体步骤不同时，使用模板方法模式。

```kotlin
// 抽象骨架
abstract class PaymentProcessor {
    fun process(payment: Payment): PaymentResult {
        validate(payment)           // 通用步骤
        val prepared = prepare(payment)  // 通用步骤
        val result = execute(prepared)   // 抽象步骤 - 子类实现
        return finalize(result)     // 通用步骤
    }
    
    private fun validate(payment: Payment) { /* 通用校验 */ }
    private fun prepare(payment: Payment): PreparedPayment { /* 通用准备 */ }
    private fun finalize(result: RawResult): PaymentResult { /* 通用收尾 */ }
    
    protected abstract fun execute(prepared: PreparedPayment): RawResult
}

// 具体实现
class AlipayProcessor : PaymentProcessor() {
    override fun execute(prepared: PreparedPayment): RawResult {
        // 支付宝特定逻辑
    }
}

class WechatPayProcessor : PaymentProcessor() {
    override fun execute(prepared: PreparedPayment): RawResult {
        // 微信支付特定逻辑
    }
}
```

#### 3.1.3 策略模式（Strategy Pattern）

当需要根据不同条件执行不同算法，且这些算法可能独立变化时。

```kotlin
interface DiscountStrategy {
    fun calculateDiscount(order: Order): BigDecimal
}

class PercentageDiscount(private val percentage: BigDecimal) : DiscountStrategy {
    override fun calculateDiscount(order: Order): BigDecimal {
        return order.amount * percentage
    }
}

class FixedAmountDiscount(private val amount: BigDecimal) : DiscountStrategy {
    override fun calculateDiscount(order: Order): BigDecimal {
        return amount.min(order.amount)
    }
}

class OrderService(private val discountStrategy: DiscountStrategy) {
    fun calculateFinalAmount(order: Order): BigDecimal {
        val discount = discountStrategy.calculateDiscount(order)
        return order.amount - discount
    }
}
```

### 3.2 数据层面的DRY实践

#### 3.2.1 单一数据源（Single Source of Truth）

确保每个数据元素在系统中只有一个权威来源。

**反模式：多处维护用户信息**

```kotlin
// ❌ 重复：用户信息在多个服务中维护
class OrderService {
    fun createOrder(userId: String) {
        val user = userRepository.findById(userId)  // 本地缓存的用户表
        // ...
    }
}

class PaymentService {
    fun processPayment(userId: String) {
        val user = userClient.getUser(userId)  // 调用用户服务
        // ...
    }
}
```

**正确做法：用户服务是用户信息的唯一权威来源**

```kotlin
class UserService {
    fun getUser(userId: String): User {
        // 唯一的数据访问入口，包含缓存策略、权限控制等
    }
}

// 其他服务通过UserService获取用户信息
class OrderService(private val userService: UserService) {
    fun createOrder(userId: String) {
        val user = userService.getUser(userId)
        // ...
    }
}
```

#### 3.2.2 代码生成与DTO共享

前后端数据结构的重复是常见痛点。解决方案：

1. **OpenAPI/Swagger 契约优先**：定义一次，生成多处
2. **共享DTO库**：将数据定义打包为共享库
3. **GraphQL Schema**：单一Schema定义，多端消费

```yaml
# OpenAPI 定义（单一来源）
openapi: 3.0.0
components:
  schemas:
    Order:
      type: object
      properties:
        id:
          type: string
        amount:
          type: number
        status:
          $ref: '#/components/schemas/OrderStatus'

# 通过代码生成器生成：
# - TypeScript interfaces（前端）
# - Kotlin/Java classes（后端）
# - Python dataclasses（数据分析）
```

### 3.3 架构层面的DRY实践

#### 3.3.1 共享库与公共组件

将跨服务的通用能力下沉为共享基础设施：

| 层级 | 内容 | 示例 |
|-----|------|------|
| **基础设施层** | 技术无关的通用能力 | 日志、监控、配置中心 |
| **业务基础层** | 领域无关的业务能力 | 支付网关抽象、消息通知 |
| **领域共享层** | 特定领域的通用概念 | 订单状态机、风控规则引擎 |

#### 3.3.2 领域驱动设计中的DRY

在DDD中，DRY体现在多个层面：

**限界上下文（Bounded Context）内的DRY**：
- 聚合根确保业务规则的一致性
- 领域服务封装跨实体的业务逻辑
- 值对象消除对原始类型的滥用

**跨限界上下文的DRY**：
- 共享内核（Shared Kernel）处理交集领域
- 防腐层（Anti-Corruption Layer）隔离外部变化
- 发布-订阅模式传播领域事件

```kotlin
// 值对象：消除原始类型的重复校验
@JvmInline
value class Email(val value: String) {
    init {
        require(value.matches(EMAIL_PATTERN)) { "Invalid email format" }
    }
}

// 在多处使用，校验逻辑只需定义一次
class User(val email: Email)
class Contact(val email: Email)
class NotificationTarget(val email: Email)
```

---

## 四、DRY的反模式与常见误区

### 4.1 过早抽象（Premature Abstraction）

这是违反DRY最常见的错误——在还没有看清变化模式时就强行抽象。

**症状**：
- 抽象代码比原始重复代码更难理解
- 为了处理"未来可能出现"的差异，引入大量参数和条件分支
- 抽象层与具体实现层频繁双向修改

**案例**：

```kotlin
// ❌ 过早抽象：为了2个相似但不同的需求创建复杂抽象
interface DataExporter {
    fun export(data: List<Data>, options: ExportOptions): ExportResult
}

class CsvExporter : DataExporter { /* ... */ }
class ExcelExporter : DataExporter { /* ... */ }

// 实际上CSV和Excel的导出逻辑差异很大，
// 强行统一导致ExportOptions类膨胀，包含大量互斥参数
```

**原则**：
> "三法则"（Rule of Three）：当同一代码出现第三次时，才考虑抽象。

### 4.2 错误的抽象层次（Wrong Level of Abstraction）

抽象得太高或太低都会导致问题。

**抽象过高**：丢失领域语义

```kotlin
// ❌ 过度泛化：丢失了业务语义
fun <T> process(items: List<T>, 
                validator: (T) -> Boolean,
                transformer: (T) -> T,
                saver: (T) -> Unit) {
    items.filter(validator).map(transformer).forEach(saver)
}

// ✅ 保留领域语义
fun approvePendingOrders(orders: List<Order>) {
    orders.filter { it.status == PENDING }
          .map { it.copy(status = APPROVED, approvedAt = now()) }
          .forEach { orderRepository.save(it) }
}
```

**抽象过低**：无法消除真正的重复

```kotlin
// ❌ 抽象不足：只提取了语法重复，语义重复仍然存在
fun validateNotBlank(value: String, field: String) {
    if (value.isBlank()) throw ValidationException("$field不能为空")
}

fun validatePositive(value: BigDecimal, field: String) {
    if (value <= 0) throw ValidationException("$field必须大于0")
}

// 调用处仍然重复：校验逻辑散落各处
fun createOrder(request: CreateOrderRequest) {
    validateNotBlank(request.userId, "userId")
    validatePositive(request.amount, "amount")
    validateNotBlank(request.currency, "currency")
    // ...
}
```

### 4.3 强制DRY导致的耦合

强行消除不相关的重复，会引入不必要的耦合。

**案例：工具方法的滥用**

```kotlin
// ❌ 将不相关的逻辑强行放入Utils类
object StringUtils {
    // 用于订单号生成
    fun generateRandomCode(length: Int): String { /* ... */ }
    
    // 用于密码重置令牌
    fun generateSecureToken(): String { /* ... */ }
    
    // 用于日志追踪ID
    fun generateTraceId(): String { /* ... */ }
}

// 问题：这三者虽然都是"生成字符串"，但变化原因完全不同
// - 订单号格式可能随业务调整
// - 密码令牌需要安全升级
// - 追踪ID格式可能随监控系统变化
```

**正确做法**：按变化原因分离

```kotlin
object OrderCodeGenerator {
    fun generate(): String { /* 订单号特定逻辑 */ }
}

object SecurityTokenGenerator {
    fun generate(): String { /* 安全令牌特定逻辑 */ }
}

object TraceIdGenerator {
    fun generate(): String { /* 追踪ID特定逻辑 */ }
}
```

### 4.4 跨边界的不当DRY

在不同限界上下文之间强行共享代码，是微服务架构中的常见错误。

```kotlin
// ❌ 错误：订单服务和库存服务共享领域模型
// 位于共享库中
class OrderItem(
    val productId: String,
    val quantity: Int,
    val unitPrice: BigDecimal
)

// 订单服务使用OrderItem计算订单金额
// 库存服务使用OrderItem扣减库存

// 问题：
// 1. 订单和库存对"订单项"的理解不同（价格vs可用性）
// 2. 一方的需求变化会影响另一方
// 3. 破坏了服务自治
```

**正确做法**：每个上下文有自己的模型，通过防腐层转换

```kotlin
// 订单服务内部模型
class OrderItem {
    val productId: ProductId
    val quantity: Quantity
    val unitPrice: Money
    fun calculateSubtotal(): Money = unitPrice * quantity
}

// 库存服务内部模型
class StockReservation {
    val productId: ProductId
    val quantity: Quantity
    val reservationTime: Instant
}

// 防腐层转换
class InventoryAntiCorruptionLayer {
    fun toStockReservation(orderItem: OrderItem): StockReservation {
        return StockReservation(
            productId = ProductId(orderItem.productId.value),
            quantity = Quantity(orderItem.quantity.value),
            reservationTime = now()
        )
    }
}
```

---

## 五、DRY与其他原则的权衡

### 5.1 DRY vs KISS（Keep It Simple, Stupid）

当消除重复会显著增加复杂性时，宁可保留简单的重复。

**决策框架**：

```
if (抽象复杂度 > 重复维护成本 × 重复次数) {
    保留重复（遵循KISS）
} else {
    消除重复（遵循DRY）
}
```

**案例**：简单的CRUD操作

```kotlin
// 两个几乎相同的查询，但强行抽象后难以理解
// ❌ 过度抽象
abstract class EntityQuery<T, ID, F> {
    abstract fun buildSpec(filter: F): Specification<T>
    abstract fun buildSort(sort: Sort): Sort
    fun execute(filter: F, page: Pageable): Page<T> { /* ... */ }
}

// ✅ 保留简单重复
class OrderRepository {
    fun findByStatusAndDateRange(status: OrderStatus, start: LocalDate, end: LocalDate): List<Order>
    fun findByCustomerAndAmountRange(customerId: String, min: BigDecimal, max: BigDecimal): List<Order>
}
```

### 5.2 DRY vs YAGNI（You Aren't Gonna Need It）

不要为了"未来可能的复用"而创建抽象。只有当重复真实存在且带来实际问题时，才消除它。

**反模式**：

```kotlin
// ❌ YAGNI违反：为"可能"的复用创建复杂框架
abstract class WorkflowEngine<T> {
    abstract fun validate(input: T): ValidationResult
    abstract fun execute(input: T): ExecutionResult
    abstract fun compensate(result: ExecutionResult): CompensationResult
    
    fun run(input: T): Result {
        // 通用工作流编排逻辑
        // 支持重试、补偿、状态持久化等
    }
}

// 实际上目前只有一个工作流，且短期内不会有第二个
```

### 5.3 DRY vs 性能

有时消除重复会引入性能开销（如额外的函数调用、数据转换）。在性能关键路径上，可以有控制地违反DRY。

**案例**：内联展开

```kotlin
// 通用实现（DRY但多一次函数调用）
fun calculateDiscount(order: Order): BigDecimal {
    return discountStrategy.calculate(order)
}

// 性能关键路径的内联版本（违反DRY但减少开销）
fun calculateDiscountFast(order: Order): BigDecimal {
    // 直接将最常用的策略内联展开
    if (order.customerType == VIP) {
        return order.amount * 0.15.toBigDecimal()
    }
    return BigDecimal.ZERO
}
```

**重要**：这种优化应该有明确的性能测试支撑，并添加详细注释说明。

### 5.4 DRY vs 可读性

有时完全消除重复会降低代码的可读性。

**案例**：测试代码

```kotlin
// ❌ 过度DRY的测试 - 难以理解具体测试什么
class OrderServiceTest {
    private fun testOrderCreation(
        customerType: CustomerType,
        expectedDiscount: BigDecimal,
        expectedStatus: OrderStatus
    ) {
        // 通用测试逻辑
    }
    
    @Test fun `create order for regular customer`() = testOrderCreation(REGULAR, 0BD, PENDING)
    @Test fun `create order for vip customer`() = testOrderCreation(VIP, 15BD, PENDING)
    @Test fun `create order for wholesale customer`() = testOrderCreation(WHOLESALE, 20BD, PENDING)
}

// ✅ 适度重复但清晰的测试
class OrderServiceTest {
    @Test fun `regular customer gets no discount`() {
        val order = orderService.createOrder(regularCustomer(), sampleItems())
        assertThat(order.discount).isEqualTo(0BD)
        assertThat(order.status).isEqualTo(PENDING)
    }
    
    @Test fun `vip customer gets 15 percent discount`() {
        val order = orderService.createOrder(vipCustomer(), sampleItems())
        assertThat(order.discount).isEqualTo(15BD)
        assertThat(order.status).isEqualTo(PENDING)
    }
}
```

---

## 六、DRY在特定场景中的应用

### 6.1 前端开发中的DRY

**组件复用**：

```typescript
// ❌ 重复：每个页面都复制粘贴相同的表单验证
function UserForm() {
    const [email, setEmail] = useState('');
    const [error, setError] = useState('');
    
    const validate = () => {
        if (!email.includes('@')) setError('Invalid email');
        // ...
    };
    // ...
}

function ProfileForm() {
    const [email, setEmail] = useState('');
    const [error, setError] = useState('');
    
    const validate = () => {
        if (!email.includes('@')) setError('Invalid email');
        // ...
    };
    // ...
}

// ✅ 提取自定义Hook
function useEmailValidation() {
    const [email, setEmail] = useState('');
    const [error, setError] = useState('');
    
    const validate = useCallback(() => {
        if (!email.includes('@')) {
            setError('Invalid email');
            return false;
        }
        setError('');
        return true;
    }, [email]);
    
    return { email, setEmail, error, validate };
}

// 多处复用
function UserForm() {
    const { email, setEmail, error, validate } = useEmailValidation();
    // ...
}
```

**样式复用**：

```typescript
// 使用CSS-in-JS或Tailwind的@apply提取公共样式
// 而非复制粘贴CSS规则
const ButtonBase = styled.button`
    padding: 0.5rem 1rem;
    border-radius: 0.25rem;
    font-weight: 600;
`;

const PrimaryButton = styled(ButtonBase)`
    background: blue;
    color: white;
`;

const SecondaryButton = styled(ButtonBase)`
    background: gray;
    color: black;
`;
```

### 6.2 数据工程中的DRY

**ETL管道**：

```python
# ❌ 重复：每个数据源都复制相同的清洗逻辑
def process_orders_data(raw_data):
    df = pd.DataFrame(raw_data)
    df = df.dropna(subset=['order_id', 'amount'])
    df['amount'] = df['amount'].astype(float)
    df['created_at'] = pd.to_datetime(df['created_at'])
    return df

def process_refunds_data(raw_data):
    df = pd.DataFrame(raw_data)
    df = df.dropna(subset=['refund_id', 'amount'])
    df['amount'] = df['amount'].astype(float)
    df['created_at'] = pd.to_datetime(df['created_at'])
    return df

# ✅ 提取通用清洗步骤
class DataCleaner:
    def __init__(self, required_fields: List[str], numeric_fields: List[str], 
                 date_fields: List[str]):
        self.required_fields = required_fields
        self.numeric_fields = numeric_fields
        self.date_fields = date_fields
    
    def clean(self, raw_data: List[Dict]) -> pd.DataFrame:
        df = pd.DataFrame(raw_data)
        df = df.dropna(subset=self.required_fields)
        
        for field in self.numeric_fields:
            df[field] = pd.to_numeric(df[field], errors='coerce')
        
        for field in self.date_fields:
            df[field] = pd.to_datetime(df[field], errors='coerce')
        
        return df

# 配置化使用
order_cleaner = DataCleaner(
    required_fields=['order_id', 'amount'],
    numeric_fields=['amount', 'discount'],
    date_fields=['created_at', 'paid_at']
)
```

### 6.3 基础设施即代码中的DRY

**Terraform模块**：

```hcl
# ❌ 重复：为每个环境复制相同的资源配置
# production/main.tf
resource "aws_instance" "api" {
    ami           = "ami-12345678"
    instance_type = "t3.large"
    # ... 20+ 行配置
}

# staging/main.tf
resource "aws_instance" "api" {
    ami           = "ami-12345678"
    instance_type = "t3.medium"
    # ... 相同的20+ 行配置
}

# ✅ 提取模块
# modules/api-server/main.tf
variable "instance_type" {}
variable "environment" {}

resource "aws_instance" "api" {
    ami           = var.ami
    instance_type = var.instance_type
    tags = {
        Environment = var.environment
    }
    # ... 共享配置
}

# production/main.tf
module "api_server" {
    source        = "../modules/api-server"
    instance_type = "t3.large"
    environment   = "production"
}

# staging/main.tf
module "api_server" {
    source        = "../modules/api-server"
    instance_type = "t3.medium"
    environment   = "staging"
}
```

---

## 七、DRY原则的实施策略

### 7.1 代码审查中的DRY检查

**审查清单**：

1. **新增代码是否与现有代码重复？**
   - 检查相同或相似的逻辑是否已存在
   - 搜索关键业务术语，看是否有相关实现

2. **修改是否需要在多处进行？**
   - 如果改A必须改B，说明存在隐性重复
   - 考虑提取共享抽象

3. **抽象是否恰当？**
   - 抽象是否隐藏了重要的细节？
   - 抽象是否引入了不必要的耦合？

4. **测试是否重复？**
   - 相似的测试设置是否可以提取为fixture？
   - 测试断言是否可以参数化？

### 7.2 技术债管理

**识别DRY债务**：

```kotlin
// 标记需要重构的重复代码
// TODO-DRY: 与PaymentService.validateAmount重复，待提取到共享库
fun validateAmount(amount: BigDecimal) {
    require(amount > 0) { "Amount must be positive" }
}
```

**优先级评估**：

| 优先级 | 条件 | 处理策略 |
|-------|------|---------|
| **P0** | 核心业务逻辑重复，频繁变化 | 立即重构 |
| **P1** | 工具方法重复，影响多个团队 | 排入下个迭代 |
| **P2** | 测试代码重复 | 技术债日处理 |
| **P3** | 配置/文档重复 | 随下次变更处理 |

### 7.3 团队规范与工具

**编码规范**：

```markdown
## DRY原则团队规范

1. 发现重复时，先判断是语法重复还是语义重复
2. 语义重复必须消除，语法重复可酌情保留
3. 提取抽象前，确保已有3处或以上的重复
4. 抽象必须位于正确的层次（领域层 vs 基础设施层）
5. 跨服务的代码复用必须通过共享库，禁止复制粘贴
```

**静态分析工具**：

```yaml
# SonarQube配置示例
# 检测代码重复
sonar.cpd.exclusions: 
  - "**/test/**"  # 测试代码允许适度重复
  - "**/generated/**"  # 生成的代码不检查

# 设置重复阈值
sonar.cpd.minimumTokens: 100  # 最小token数
sonar.cpd.minimumLines: 10     # 最小行数
```

---

## 八、DRY原则的哲学思考

### 8.1 知识的本质与表达

DRY原则触及了软件工程的一个根本问题：**知识如何在代码中表达**。

代码不仅是给机器执行的指令，更是给人类阅读的知识载体。DRY追求的是"每一个知识点都有唯一的权威表达"，这实际上是在追求：

1. **一致性**：同一知识不会自相矛盾
2. **可维护性**：修改知识只需改一处
3. **可理解性**：知识的结构清晰，没有噪音

### 8.2 抽象的艺术

DRY原则的实践本质上是一门抽象的艺术。好的抽象：

- **提取共性，保留差异**：抽象层处理共性，具体实现处理差异
- **提升语义层次**：从"怎么做"上升到"做什么"
- **建立概念体系**：形成团队共享的领域语言

坏的抽象则：

- **隐藏关键细节**：让使用者难以理解实际行为
- **强制不自然的统一**：将本质上不同的事物硬塞进同一框架
- **增加认知负担**：抽象本身比重复更难理解

### 8.3 权衡的智慧

DRY原则不是绝对的教条。在实践中，我们需要不断权衡：

- 现在 vs 未来：为未来的变化预留空间，但不要过度设计
- 局部 vs 全局：局部的简洁可能导致全局的复杂
- 开发者 vs 用户：开发者的便利不应损害用户体验（性能）

这种权衡没有标准答案，需要依赖经验、上下文判断和团队共识。

---

## 九、总结与行动指南

### 9.1 核心要点回顾

1. **DRY针对的是知识重复，而非代码文本重复**
2. **消除重复前先判断变化频率和同步性**
3. **抽象需要恰当的分层，过高或过低都有问题**
4. **跨边界（服务、上下文）的DRY要谨慎**
5. **DRY需要与其他原则（KISS、YAGNI）权衡**

### 9.2 行动检查清单

**日常编码**：
- [ ] 写代码时留意"这里是否与别处重复？"
- [ ] 复制粘贴前先考虑是否值得抽象
- [ ] 修改代码时检查是否需要在多处同步修改

**代码审查**：
- [ ] 检查PR中是否有与现有代码的重复
- [ ] 评估新抽象的复杂度是否合理
- [ ] 确认跨服务的复用通过共享库实现

**技术债管理**：
- [ ] 定期扫描代码库识别重复
- [ ] 建立DRY债务的优先级评估机制
- [ ] 在技术债日集中处理低优先级重复

**团队建设**：
- [ ] 建立DRY原则的团队共识
- [ ] 分享好的和坏的抽象案例
- [ ] 将DRY检查纳入CI/CD流程

---

## 参考资源

1. **《程序员修炼之道》** - Andy Hunt & Dave Thomas（DRY原则的起源）
2. **《重构：改善既有代码的设计》** - Martin Fowler（消除重复的具体技法）
3. **《领域驱动设计》** - Eric Evans（DDD中的DRY实践）
4. **《代码整洁之道》** - Robert C. Martin（Clean Code原则）
5. **《软件架构模式》** - Mark Richards（架构层面的复用模式）

---

*本文档遵循DRY原则编写，所有概念、案例、模式均经过精心设计，力求成为DRY原则实践的权威参考。*

