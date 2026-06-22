---
title: "命名规范"
path: "tech/guidance/naming"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:11.851Z"
---
# 命名规范

命名是软件开发中最频繁、最基础，却也最容易被忽视的活动。一个好的命名能够清晰地传达意图，降低认知负担；而一个糟糕的命名则会在代码库中埋下隐形的债务，随着项目演进不断累积。本文从实践出发，系统性地梳理命名规范的核心原则、具体策略和常见陷阱。

## 一、命名的核心原则

### 1.1 清晰优于简洁

命名时，**宁可长一点，也不要让人猜**。一个需要阅读注释或查看实现才能理解的名字，本身就是失败的。

```java
// ❌ 糟糕：d 是什么？天数？距离？
int d = 30;

// ✅ 清晰：自解释
int daysUntilExpiration = 30;
```

### 1.2 一致性胜过完美

团队内统一的命名风格，其价值往往超过某个"更优"的命名方案。当面临选择时：

- **优先遵循现有约定**：即使现行规范并非最佳，一致性也是首要考量
- **位置即上下文**：被命名对象所处的位置（包、模块、类）本身就是命名环境的一部分

```java
// 如果项目中所有获取方法都叫 getXxx，就不要突然引入 fetchXxx
User getUserById(String id);      // ✅ 符合现有约定
User fetchUserById(String id);    // ❌ 风格突变，增加认知负担
```

### 1.3 意图导向

好的命名应该回答"**为什么**"而不仅是"**是什么**"。

```java
// ❌ 描述手段
void processData(List<Data> data);

// ✅ 描述目的
void enrichCustomerProfiles(List<Customer> customers);
```

---

## 二、词汇选择的艺术

### 2.1 动词：目的 vs 手段

很多词语可以描述同一个操作，但有的更强调**目的和意图**，有的更强调**手段和方式**：

| 目的或意图 | 手段和方式 | 适用场景 |
|-----------|-----------|---------|
| `enrich` | `update` | 补充信息 vs 修改字段 |
| `restrict` | `filter` | 权限控制 vs 数据筛选 |
| `broadcast` | `send` | 群发通知 vs 单发消息 |
| `destroy` | `delete` | 级联清理 vs 移除记录 |
| `shutdown` | `close` | 系统停机 vs 关闭连接 |
| `balance` | `rotate` | 负载均衡 vs 轮询切换 |

#### 层次差异

**业务代码**倾向于使用描述目的的词汇，便于解释"为什么做这件事"，同时更容易限定每个方法的边界：

```java
// 业务层：描述业务意图
void approveLoanApplication(Long applicationId);
void suspendMerchantAccount(Long merchantId);
```

**框架代码**由于与具体业务解耦，根本不知道也不应该知道代码被执行时是为了解决什么问题，因此使用描述手段和方式的动词：

```java
// 框架层：描述技术操作
void serializeToJson(Object target, OutputStream stream);
void dispatchEvent(Event event, List<Listener> listeners);
```

### 2.2 名词：具体 vs 笼统 vs 抽象

使用尽量**具体**的名词，避免过于**笼统**的命名（注意：笼统 ≠ 抽象，抽象名词在特定上下文中是合适的）。

| 具体的 ✅ | 笼统的 ❌ | 抽象的（视场景） |
|-----------|-----------|---------------|
| `onFinished` | `callback` | `tailMonad` |
| `filteredItems` | `list` | - |
| `AccessHistoryContainer` | `AccessManager` | - |
| `upstreamEntityId` | `reference` | `sourceId` |

#### 反例分析

```java
// ❌ 过于笼统：list 没有传达任何语义
List<Order> list = getOrders();

// ✅ 具体：filteredItems 暗示了数据来源和状态
List<Order> filteredItems = getOrders();

// ❌ 过于笼统：Manager 是一个万能后缀
AccessManager accessManager = new AccessManager();

// ✅ 具体：Container 暗示了存储和访问模式
AccessHistoryContainer historyContainer = new AccessHistoryContainer();
```

### 2.3 布尔值命名

布尔变量和返回布尔值的方法，命名应该能够自然回答"是/否"问题：

```java
// ✅ 自然读作"是否已验证"
boolean isVerified;
boolean hasPermission;
boolean canRetry;

// ❌ 需要思考"empty 等于 true 是空还是不空？"
boolean empty;  // 歧义！

// ✅ 明确
boolean isEmpty;
boolean hasContent;
```

### 2.4 集合与复数

集合类型的命名应该明确表达其包含关系和语义：

```java
// ✅ 复数形式 + 具体名词
List<Customer> activeCustomers;
Map<String, Order> ordersById;
Set<String> uniqueEmailAddresses;

// ❌ 单数形式用于集合，造成混淆
List<Customer> customer;  // 是单个还是多个？
```

---

## 三、不同场景的命名策略

### 3.1 变量命名

| 类型 | 策略 | 示例 |
|------|------|------|
| 局部变量 | 简短但有意义，依赖上下文 | `i`, `count`, `buffer` |
| 实例变量 | 完整描述，避免缩写 | `connectionPool`, `retryPolicy` |
| 常量 | 全大写，下划线分隔 | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT_MS` |
| 临时变量 | 标明临时状态 | `tempFilePath`, `cachedResult` |

#### 作用域与长度关系

变量名的长度应与其作用域成正比：

```java
// 局部作用域：短名字可以接受
for (int i = 0; i < items.size(); i++) {
    Item item = items.get(i);
}

// 全局作用域：需要完整描述
private final ConcurrentHashMap<String, ConnectionPool> connectionPoolsByDataSource = new ConcurrentHashMap<>();
```

### 3.2 方法命名

#### 动词 + 名词结构

```java
// ✅ 标准结构
void validateOrder(Order order);
String generateInvoiceNumber(Order order);
List<Customer> findCustomersByRegion(String region);

// ❌ 缺少动词或名词
void handle(Order order);        // 处理什么？
void process();                  // 处理什么？
```

#### 查询 vs 命令

遵循 CQS（命令查询分离）原则：

```java
// 命令：有副作用，返回 void 或结果
void saveCustomer(Customer customer);
Order createOrder(Cart cart);

// 查询：无副作用，返回查询结果
Customer findCustomerById(Long id);
boolean existsByEmail(String email);
int countActiveOrders();
```

#### 常见前缀约定

| 前缀 | 含义 | 示例 |
|------|------|------|
| `get` | 获取属性或简单查询 | `getName()`, `getOrders()` |
| `find` | 条件查询，可能返回 null | `findById()`, `findActiveUsers()` |
| `search` | 复杂条件查询 | `searchByCriteria()` |
| `create` | 创建新对象 | `createOrder()`, `createUser()` |
| `build` | 构建复杂对象 | `buildQuery()`, `buildResponse()` |
| `compute`/`calculate` | 计算得出 | `computeChecksum()`, `calculateTotal()` |
| `convert`/`transform` | 类型转换 | `convertToDTO()`, `transformToJson()` |
| `parse` | 从字符串解析 | `parseDate()`, `parseConfiguration()` |
| `format` | 格式化为字符串 | `formatDate()`, `formatCurrency()` |
| `validate` | 验证合法性 | `validateEmail()`, `validateOrder()` |
| `check` | 检查状态，返回布尔 | `checkAvailability()`, `checkPermission()` |
| `is`/`has`/`can` | 布尔查询 | `isActive()`, `hasPermission()`, `canEdit()` |
| `ensure` | 确保条件成立，必要时操作 | `ensureDirectoryExists()` |
| `setup`/`init` | 初始化 | `setupConnection()`, `initializeCache()` |
| `cleanup`/`destroy` | 清理资源 | `cleanupResources()`, `destroySession()` |

### 3.3 类命名

#### 命名模式

| 模式 | 适用场景 | 示例 |
|------|---------|------|
| 名词 | 实体类 | `Customer`, `Order`, `Payment` |
| 名词 + Service | 业务服务 | `OrderService`, `PaymentService` |
| 名词 + Repository/DAO | 数据访问 | `OrderRepository`, `CustomerDAO` |
| 名词 + Controller/Resource | API 层 | `OrderController`, `UserResource` |
| 名词 + DTO/VO/BO | 数据传输对象 | `OrderDTO`, `CustomerVO` |
| 形容词 + 名词 | 特定类型 | `ActiveOrder`, `PendingPayment` |
| 名词 + Exception | 异常 | `OrderNotFoundException` |
| 名词 + Test | 测试类 | `OrderServiceTest` |
| I + 名词 | 接口（视语言习惯） | `IRepository` (C#), `OrderRepository` (Java) |
| 名词 + Impl | 接口实现 | `OrderRepositoryImpl` |
| 名词 + Builder | 构建器 | `OrderBuilder`, `QueryBuilder` |
| 名词 + Factory | 工厂类 | `OrderFactory`, `ConnectionFactory` |
| 名词 + Listener/Handler | 事件处理 | `OrderEventListener`, `PaymentHandler` |
| 名词 + Task/Job | 异步任务 | `SendEmailTask`, `CleanupJob` |
| 名词 + Config/Properties | 配置类 | `DatabaseConfig`, `AppProperties` |
| 名词 + Utils/Helper | 工具类（谨慎使用） | `DateUtils`, `StringHelper` |

#### 避免使用 Manager

`Manager` 是一个过于笼统的后缀，往往暗示职责不清：

```java
// ❌ 模糊的 Manager
class OrderManager {
    void create();
    void update();
    void delete();
    void search();
    void export();
    void notify();
}

// ✅ 拆分为具体职责
class OrderService {
    Order create(CreateOrderRequest request);
    Order update(Long id, UpdateOrderRequest request);
}

class OrderRepository {
    List<Order> findByCriteria(OrderSearchCriteria criteria);
}

class OrderExporter {
    byte[] exportToExcel(List<Order> orders);
}

class OrderEventPublisher {
    void publishOrderCreated(Order order);
}
```

### 3.4 包/模块命名

```
com.company.project
├── domain              # 核心领域模型
│   ├── order           # 订单领域
│   │   ├── model       # 实体、值对象
│   │   ├── service     # 领域服务
│   │   └── repository  # 仓库接口
│   └── payment         # 支付领域
├── application         # 应用层
│   ├── dto             # 数据传输对象
│   ├── mapper          # 对象映射
│   └── service         # 应用服务
├── infrastructure      # 基础设施
│   ├── persistence     # 数据持久化实现
│   ├── messaging       # 消息队列
│   └── external        # 外部服务调用
└── interfaces          # 接口层
    ├── rest            # REST API
    └── internal        # 内部接口
```

---

## 四、常见命名反模式

### 4.1 语义含糊的命名

```java
// ❌ 问题：data, info, object 过于笼统
void processData(Data data);
void handleInfo(Info info);

// ✅ 改进
void reconcileTransactionRecords(List<TransactionRecord> records);
void processPaymentNotification(PaymentNotification notification);
```

### 4.2 误导性命名

```java
// ❌ 问题：名字与实际行为不符
List<Customer> getCustomers();  // 实际上会修改数据库！

// ✅ 改进
List<Customer> fetchAndActivateCustomers();  // 明确副作用
```

### 4.3 缩写滥用

```java
// ❌ 问题：缩写降低可读性
String custAddr;
int txnAmt;
Date crtDt;

// ✅ 改进：现代 IDE 的自动补全让长名字不再是负担
String customerAddress;
int transactionAmount;
Date createdDate;
```

#### 何时可以使用缩写

仅当缩写是**行业通用**或**团队约定**时：

```java
// ✅ 行业通用缩写
URL, HTTP, HTML, JSON, XML, SQL, DTO, DAO

// ✅ 团队约定（需在文档中定义）
// 例如：项目中统一使用 "Tx" 表示 "Transaction"
String txId;  // 如果团队约定如此
```

### 4.4 匈牙利命名法（现代反模式）

```java
// ❌ 匈牙利命名法：类型信息不应出现在名字中
String strName;
int nCount;
boolean bEnabled;

// ✅ 现代命名：类型由上下文和 IDE 提示
String name;
int count;
boolean enabled;
```

### 4.5 单字母命名（除特定场景外）

```java
// ❌ 避免无意义的单字母
void process(List<Order> o);  // o 是什么？

// ✅ 特定场景允许
for (int i = 0; i < n; i++) {  // 循环索引
    T item = items.get(i);      // 泛型参数
}

// ✅ Lambda 表达式中的短名字
orders.stream()
    .filter(o -> o.isActive())   // 上下文明确
    .map(o -> o.getTotal())
    .reduce(0, (a, b) -> a + b); // 累加器
```

---

## 五、特定领域的命名约定

### 5.1 金融领域

```java
// 金额相关：明确货币单位和精度
BigDecimal transactionAmount;      // 交易金额
BigDecimal feeAmount;                // 手续费
String currencyCode;                 // 货币代码：CNY, USD
int amountInCents;                   // 分单位金额（避免浮点精度问题）

// 账户相关
String accountNumber;                // 账号
String accountHolderName;            // 账户持有人
AccountType accountType;             // 账户类型：SAVINGS, CHECKING
AccountStatus accountStatus;         // 账户状态：ACTIVE, FROZEN, CLOSED

// 交易相关
String transactionId;                // 交易ID
TransactionType transactionType;     // 交易类型：DEBIT, CREDIT
TransactionStatus transactionStatus; // 交易状态：PENDING, COMPLETED, FAILED
LocalDateTime transactionDateTime;   // 交易时间
```

### 5.2 测试代码命名

```java
// ✅ 描述性测试方法名
@Test
void shouldCalculateTotalWithDiscount() { }

@Test
void shouldThrowExceptionWhenOrderIsEmpty() { }

@Test
void shouldSendNotificationWhenPaymentCompleted() { }

// ✅ Given-When-Then 结构
@Test
void givenActiveCustomer_whenPlacingOrder_thenOrderIsAccepted() { }

// ✅ 测试类命名
class OrderServiceTest { }
class PaymentGatewayIntegrationTest { }
```

### 5.3 数据库相关

```sql
-- ✅ 表名：复数形式，下划线分隔
CREATE TABLE customer_orders (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    order_number VARCHAR(32) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP
);

-- ✅ 索引名：表名_列名_idx
CREATE INDEX customer_orders_customer_id_idx ON customer_orders(customer_id);

-- ✅ 约束名：表名_列名_check / 表名_列名_fk
ALTER TABLE customer_orders 
ADD CONSTRAINT customer_orders_status_check 
CHECK (status IN ('PENDING', 'PAID', 'SHIPPED', 'CANCELLED'));
```

---

## 六、命名的持续改进

### 6.1 代码审查中的命名检查

在 Code Review 中，对命名提出疑问应该是常态：

- "这个名字是否准确表达了意图？"
- "是否有更具体的词可以替代？"
- "是否符合团队的命名约定？"
- "是否存在歧义或误导？"

### 6.2 重构时机

当出现以下情况时，应该考虑重命名：

1. **发现更好的名字**：随着对领域理解的深入，可能发现更准确的表达
2. **职责变化**：类或方法的职责发生变化时，名字应该同步更新
3. **引入新概念**：当业务引入新的术语时，代码应该对齐
4. **消除歧义**：当发现名字被误解时

```java
// 重构前
void process();  // 模糊

// 重构后
void validateAndEnrichCustomerData();  // 明确
```

### 6.3 团队约定文档

建议维护一份团队命名约定文档，包括：

- 各层（Controller/Service/Repository）的命名模式
- 常见操作的动词选择（create vs build vs generate）
- 缩写词表（团队认可的缩写）
- 特定领域的术语表（与业务对齐）

---

## 七、快速参考：命名检查清单

在提交代码前，对照以下清单检查命名：

- [ ] 名字是否准确表达了意图？
- [ ] 是否避免了过于笼统的词汇（data, info, manager, handler, process）？
- [ ] 方法名是否以动词开头？
- [ ] 布尔值是否以 is/has/can 开头？
- [ ] 类名是否使用了名词或名词短语？
- [ ] 常量是否使用全大写？
- [ ] 是否避免了无意义的缩写？
- [ ] 名字是否与实现一致（没有误导）？
- [ ] 是否遵循了团队的现有约定？
- [ ] 是否可以在不查看注释的情况下理解名字的含义？

---

## 八、总结

> "There are only two hard things in Computer Science: cache invalidation and naming things."
> — Phil Karlton

命名之所以困难，是因为它不仅仅是给变量起个名字，而是在**用代码表达思想**。好的命名需要：

1. **对领域的深刻理解**：知道业务术语，才能用对名字
2. **对代码上下文的把握**：同样的概念在不同位置可能需要不同的表达
3. **持续打磨的耐心**：第一次起的名字往往不是最好的，重构是常态

记住：**代码被阅读的次数远多于被编写的次数**。为阅读者（包括未来的自己）着想，投资在好的命名上，回报是持续的。

---

## 参考

[^1]: [Phil Karlton - Naming Things](https://www.karlton.org/2017/12/naming-things-hard/)
[^2]: [Clean Code by Robert C. Martin - Meaningful Names](https://www.oreilly.com/library/view/clean-code/9780136083238/)
[^3]: [Google Java Style Guide - Naming](https://google.github.io/styleguide/javaguide.html#s5-naming)
[^4]: [Microsoft .NET Naming Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)

