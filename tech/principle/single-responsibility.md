---
title: "单一责任原则（Single Responsibility Principle）"
path: "tech/principle/single-responsibility"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:10.255Z"
---
# 单一责任原则（Single Responsibility Principle）

> **一个类应该只有一个，且只有一个引起它变化的原因。**
> —— Robert C. Martin

单一责任原则（Single Responsibility Principle，简称 SRP）是 SOLID 设计原则中的第一个字母 "S"，也是最常被提及、但同时也是最容易被误解的原则之一。它看似直觉——"一个东西只做一件事"——但在实际工程中，"一件事"的边界在哪里，往往是最困难的问题。

本文将从定义出发，通过大量真实代码示例，深入探讨 SRP 的核心思想、识别方法、常见误区，以及在实际项目中如何把握分解的粒度。

---

## 1. 定义与起源

### 1.1 原始定义

SRP 由 Robert C. Martin（Uncle Bob）在 2003 年的著作《敏捷软件开发：原则、模式与实践》中正式提出。其原始表述为：

> **"There should never be more than one reason for a class to change."**
> 
> 一个类应该只有一个，且只有一个引起它变化的原因。

这个定义看似简单，但蕴含着深刻的工程智慧。要理解它，需要先理解两个关键概念：

- **"类"（Class）**：在当代软件工程中，这个概念的范畴已经扩展。它不仅可以指面向对象中的一个类，也可以是函数、模块、服务、甚至是一个数据库字段。
- **"变化的原因"（Reason to change）**：这是 SRP 的核心。如果一个类因为需求 A 需要修改，又因为需求 B 需要修改，那么它就有两个变化的原因，就违反了 SRP。

### 1.2 与 SOLID 的关系

SRP 是 SOLID 五大原则的基石：

| 原则 | 含义 | 解决的问题 |
|------|------|-----------|
| **S**RP | 单一责任原则 | 类的职责过于庞大 |
| **O**CP | 开闭原则 | 修改导致连锁反应 |
| **L**SP | 里氏替换原则 | 继承体系被破坏 |
| **I**SP | 接口隔离原则 | 接口过于臃肿 |
| **D**IP | 依赖倒置原则 | 高层依赖低层实现 |

SRP 之所以排在第一位，是因为它是其他原则的前提。如果一个类承担了太多责任，它自然难以对扩展开放（违反 OCP），也难以被正确继承（违反 LSP），更不可能有干净的接口（违反 ISP）。

---

## 2. 为什么需要 SRP

### 2.1 现实问题：一个类的"多面人生"

在实际项目中，我们经常会遇到这样的类：

```java
public class OrderManager {
    public void createOrder(OrderDTO dto) { ... }
    public void cancelOrder(String orderId) { ... }
    public void sendNotification(Order order) { ... }
    public void generateInvoice(Order order) { ... }
    public void updateInventory(Order order) { ... }
    public void logOrderActivity(Order order) { ... }
    public OrderReport generateReport() { ... }
}
```

这个 `OrderManager` 看起来"功能强大"，但它至少承担了以下责任：

1. **订单生命周期管理**（创建、取消）
2. **通知发送**（邮件、短信、推送）
3. **财务处理**（发票生成）
4. **库存管理**（库存扣减、释放）
5. **日志记录**（操作审计）
6. **报表生成**（数据统计）

这意味着，**至少六个不同领域的需求变化**都会导致这个类需要修改。当业务需求发生变化时——比如：

- 财务部门要求发票格式调整
- 运营部门要求新增一种通知渠道
- 法务部门要求增加审计日志的字段
- 产品经理要求报表增加新的维度

这些变更都会落到同一个类上。结果是：

- **频繁的代码冲突**：多个开发者同时修改同一个文件
- **回归风险**：修改通知逻辑时，不小心破坏了订单创建
- **测试负担**：任何小的改动都需要运行全部相关测试
- **理解成本**：新加入的开发者需要理解全部六个领域才能安全地修改代码

### 2.2 高内聚，低耦合

SRP 的本质目标是实现**高内聚**（High Cohesion）和**低耦合**（Low Coupling）：

- **高内聚**：一个模块内部的元素彼此紧密相关，共同完成一个明确的目标
- **低耦合**：模块之间尽可能独立，一个模块的变更不应影响其他模块

当类遵循 SRP 时，每个类都是高内聚的——它的所有方法都围绕一个核心概念展开。同时，由于责任被清晰分割，类与类之间的耦合自然降低。

---

## 3. 如何识别"单一责任"

理解 SRP 的定义容易，但**判断一个类是否只有一个责任**是实际工程中最困难的部分。以下是几种常用的识别方法：

### 3.1 用类名描述责任

尝试用一句话描述这个类的职责。如果这句话中出现了 "和"、"或"、"以及" 等连接词，很可能就违反了 SRP。

| 类名 | 描述 | 问题 |
|------|------|------|
| `UserManager` | "管理用户的创建、验证、权限和通知" | ❌ 四个责任 |
| `UserRepository` | "负责用户数据的持久化" | ✅ 单一责任 |
| `EmailService` | "负责发送电子邮件" | ✅ 单一责任 |

### 3.2 变更原因分析法

问自己：**哪些需求变化会导致这个类修改？**

如果一个类可能因为以下不同类型的需求而修改，它就违反了 SRP：

- **业务需求变化**：新增一种订单类型
- **技术需求变化**：更换数据库
- **合规需求变化**：增加数据脱敏
- **性能需求变化**：添加缓存层

每一种"变化的原因"都对应一个潜在的责任。

### 3.3 "如果...那么..."测试

对于类中的每一对方法，问自己：

> "如果我因为原因 A 需要修改方法 X，是否**必然**需要同时修改方法 Y？"

如果答案是"不一定"，那么方法 X 和方法 Y 可能属于不同的责任。

---

## 4. 类级别的 SRP：从示例中学习

### 4.1 反例：混合了多个概念的类

#### 示例 1：时区与国家混合

```kotlin
// ❌ 违反 SRP：这个枚举混合了"时区"和"国家"两个概念
enum class TimeZoneOfCountry {
    Beijing_CN,      // 北京，中国
    NewYork_US,      // 纽约，美国
    LosAngeles_US,   // 洛杉矶，美国
    London_UK,       // 伦敦，英国
    Tokyo_JP,        // 东京，日本
    Sydney_AU        // 悉尼，澳大利亚
}
```

**问题分析**：

这个类把两个正交的概念绑定在了一起：

1. **地理时区**：Beijing、NewYork、LosAngeles 等是具体的地理位置
2. **国家归属**：CN、US、UK 等是国家代码

**变化原因分析**：

- 如果业务需要支持同一国家的多个时区（如美国有东部、中部、山区、太平洋四个时区），当前的枚举无法表达
- 如果需要按照国家分组统计，当前的命名方式让解析变得困难
- 如果国家代码标准变更（如 UK 改为 GB），所有相关代码都需要修改

**重构方案**：

```kotlin
// ✅ 将两个概念解耦

data class City(
    val name: String,
    val countryCode: String,
    val timeZone: ZoneId
)

object CityRepository {
    val supportedCities = listOf(
        City("Beijing", "CN", ZoneId.of("Asia/Shanghai")),
        City("New York", "US", ZoneId.of("America/New_York")),
        City("Los Angeles", "US", ZoneId.of("America/Los_Angeles")),
        City("London", "GB", ZoneId.of("Europe/London")),
        City("Tokyo", "JP", ZoneId.of("Asia/Tokyo")),
        City("Sydney", "AU", ZoneId.of("Australia/Sydney"))
    )
    
    fun findByCountry(countryCode: String): List<City> = 
        supportedCities.filter { it.countryCode == countryCode }
    
    fun findByTimeZone(timeZone: ZoneId): List<City> = 
        supportedCities.filter { it.timeZone == timeZone }
}
```

现在，"城市列表管理"和"时区计算"可以被独立修改和测试。

#### 示例 2：数据库字段的多重含义

```sql
-- ❌ last_update 承载了多个概念
CREATE TABLE order (
    id          UUID PRIMARY KEY,
    data        JSONB     NOT NULL,
    create_time TIMESTAMP NOT NULL,
    last_update TIMESTAMP NOT NULL  -- 由触发器自动更新
);
```

在这个设计中，`last_update` 字段通过数据库触发器在 `data` 变化时自动更新。表面上看很方便，但实际上它同时承载了：

1. **技术语义**：数据行的最后一次物理修改时间（用于数据同步、缓存失效等技术场景）
2. **业务语义**：订单状态的最后一次业务变更时间（用于用户界面展示、业务逻辑判断）

**问题场景**：

当运营团队跑脚本批量修正历史订单数据时，触发器会自动更新 `last_update`。从业务角度看，这些订单并没有发生"业务变更"，但 `last_update` 却被修改了。如果前端按 `last_update` 排序展示"最近活跃的订单"，这批被修正的历史订单会错误地出现在列表顶部。

**重构方案**：

```sql
-- ✅ 将两个概念显式分离
CREATE TABLE order (
    id                  UUID PRIMARY KEY,
    data                JSONB     NOT NULL,
    create_time         TIMESTAMP NOT NULL,
    last_modified       TIMESTAMP NOT NULL,  -- 物理修改时间（技术语义）
    last_status_change  TIMESTAMP,            -- 业务状态变更时间（业务语义）
    version             INTEGER   NOT NULL DEFAULT 1
);
```

- `last_modified`：仍然由触发器维护，用于技术层面的数据同步
- `last_status_change`：由应用代码在业务状态真正变化时显式更新

> **关键洞察**：小到一个数据库字段，其含义也应当是明确且唯一的。

### 4.2 正例：清晰分离的类设计

#### 示例：订单处理系统

```java
// ✅ 每个类只负责一个明确的职责

// 1. 负责订单的生命周期管理
public class OrderService {
    private final OrderRepository repository;
    private final OrderValidator validator;
    private final EventPublisher eventPublisher;
    
    public Order createOrder(CreateOrderCommand command) {
        validator.validate(command);
        Order order = Order.create(command);
        repository.save(order);
        eventPublisher.publish(new OrderCreatedEvent(order));
        return order;
    }
    
    public void cancelOrder(String orderId, String reason) {
        Order order = repository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
        order.cancel(reason);
        repository.save(order);
        eventPublisher.publish(new OrderCancelledEvent(order));
    }
}

// 2. 负责通知发送（邮件、短信、推送）
public class NotificationService {
    private final EmailSender emailSender;
    private final SmsSender smsSender;
    private final PushNotificationSender pushSender;
    private final UserPreferenceRepository preferenceRepo;
    
    public void sendOrderConfirmation(Order order) {
        UserPreference pref = preferenceRepo.findByUser(order.getUserId());
        
        if (pref.isEmailEnabled()) {
            emailSender.sendOrderConfirmation(order);
        }
        if (pref.isSmsEnabled()) {
            smsSender.sendOrderConfirmation(order);
        }
        if (pref.isPushEnabled()) {
            pushSender.sendOrderConfirmation(order);
        }
    }
}

// 3. 负责发票生成
public class InvoiceService {
    private final InvoiceTemplateEngine templateEngine;
    private final TaxCalculator taxCalculator;
    private final InvoiceRepository invoiceRepository;
    
    public Invoice generateInvoice(Order order) {
        BigDecimal tax = taxCalculator.calculate(order);
        Invoice invoice = Invoice.builder()
            .orderId(order.getId())
            .items(order.getItems())
            .subtotal(order.getTotal())
            .tax(tax)
            .total(order.getTotal().add(tax))
            .build();
        
        invoiceRepository.save(invoice);
        return invoice;
    }
}

// 4. 负责库存管理
public class InventoryService {
    private final InventoryRepository inventoryRepository;
    private final ReservationRepository reservationRepository;
    
    public void reserveInventory(Order order) {
        for (OrderItem item : order.getItems()) {
            Inventory inventory = inventoryRepository.findBySku(item.getSku());
            inventory.reserve(item.getQuantity());
            inventoryRepository.save(inventory);
            
            reservationRepository.save(new Reservation(order.getId(), item));
        }
    }
    
    public void releaseInventory(String orderId) {
        List<Reservation> reservations = reservationRepository.findByOrderId(orderId);
        for (Reservation reservation : reservations) {
            Inventory inventory = inventoryRepository.findBySku(reservation.getSku());
            inventory.release(reservation.getQuantity());
            inventoryRepository.save(inventory);
        }
        reservationRepository.deleteByOrderId(orderId);
    }
}
```

**对比分析**：

| 维度 | 混合的 OrderManager | 分离的 Service 设计 |
|------|-------------------|-------------------|
| 代码行数 | 一个类 500+ 行 | 每个类 100-150 行 |
| 变更影响范围 | 修改通知可能影响订单创建 | 修改通知不影响其他模块 |
| 测试复杂度 | 需要Mock全部依赖 | 只需Mock相关依赖 |
| 团队分工 | 只能一个人维护 | 不同人可以并行开发 |
| 理解成本 | 需要理解全部业务 | 只需理解一个领域 |

---

## 5. 方法级别的 SRP

SRP 不仅适用于类，也适用于方法。一个方法应该只做一件事，而且把它做好。

### 5.1 反例：一个方法做了太多事

```java
// ❌ 这个方法混合了验证、转换、持久化、通知等多个职责
public void processUserRegistration(String email, String password, String phone) {
    // 1. 验证输入
    if (email == null || !email.contains("@")) {
        throw new IllegalArgumentException("Invalid email");
    }
    if (password == null || password.length() < 8) {
        throw new IllegalArgumentException("Password too short");
    }
    
    // 2. 检查邮箱是否已存在
    if (userRepository.existsByEmail(email)) {
        throw new DuplicateEmailException(email);
    }
    
    // 3. 密码加密
    String hashedPassword = passwordEncoder.encode(password);
    
    // 4. 创建用户
    User user = new User();
    user.setEmail(email);
    user.setPassword(hashedPassword);
    user.setPhone(phone);
    user.setCreatedAt(LocalDateTime.now());
    user.setStatus(UserStatus.PENDING_VERIFICATION);
    
    // 5. 保存到数据库
    userRepository.save(user);
    
    // 6. 发送验证邮件
    String token = UUID.randomUUID().toString();
    verificationTokenRepository.save(new VerificationToken(token, user.getId()));
    emailService.sendVerificationEmail(email, token);
    
    // 7. 记录日志
    auditLog.info("User registered: {} at {}", email, LocalDateTime.now());
    
    // 8. 更新统计
    metrics.counter("user.registration").increment();
}
```

### 5.2 重构：将职责分离到不同方法

```java
// ✅ 主流程方法只负责编排，每个子职责由独立方法处理
public User registerUser(RegistrationRequest request) {
    validateRegistrationRequest(request);
    ensureEmailNotExists(request.getEmail());
    
    User user = createUser(request);
    saveUser(user);
    sendVerificationEmail(user);
    recordRegistrationAudit(user);
    
    return user;
}

private void validateRegistrationRequest(RegistrationRequest request) {
    if (request.getEmail() == null || !request.getEmail().contains("@")) {
        throw new IllegalArgumentException("Invalid email");
    }
    if (request.getPassword() == null || request.getPassword().length() < 8) {
        throw new IllegalArgumentException("Password too short");
    }
}

private void ensureEmailNotExists(String email) {
    if (userRepository.existsByEmail(email)) {
        throw new DuplicateEmailException(email);
    }
}

private User createUser(RegistrationRequest request) {
    return User.builder()
        .email(request.getEmail())
        .password(passwordEncoder.encode(request.getPassword()))
        .phone(request.getPhone())
        .createdAt(LocalDateTime.now())
        .status(UserStatus.PENDING_VERIFICATION)
        .build();
}

private void sendVerificationEmail(User user) {
    String token = verificationTokenService.createToken(user.getId());
    emailService.sendVerificationEmail(user.getEmail(), token);
}

private void recordRegistrationAudit(User user) {
    auditLog.info("User registered: {} at {}", user.getEmail(), LocalDateTime.now());
    metrics.counter("user.registration").increment();
}
```

**好处**：

1. **可读性**：主方法像一份"清单"，清晰展示了注册流程的各个步骤
2. **可测试性**：每个子方法可以独立测试
3. **可复用性**：`validateRegistrationRequest` 可以在其他地方复用
4. **可维护性**：修改验证逻辑不会影响发送邮件的逻辑

---

## 6. 模块与服务级别的 SRP

在微服务架构中，SRP 的概念从类扩展到了服务边界。一个微服务应该只负责一个业务能力。

### 6.1 反例："上帝服务"

```
❌ monolith-service（单体服务）
├── 用户管理
├── 订单管理
├── 支付处理
├── 库存管理
├── 物流跟踪
├── 消息通知
├── 报表统计
└── ......
```

这种"上帝服务"的问题是：

- 任何小改动都需要部署整个服务
- 不同模块的负载特征不同（订单是写密集型，报表是读密集型），无法独立扩容
- 团队之间因为代码耦合而产生频繁的冲突
- 技术栈被锁定，无法针对特定模块选择最优技术

### 6.2 正例：按业务能力拆分

```
✅ 微服务架构
├── user-service（用户服务）
│   └── 负责：用户注册、认证、 profile 管理
├── order-service（订单服务）
│   └── 负责：订单创建、状态管理、历史查询
├── payment-service（支付服务）
│   └── 负责：支付处理、退款、对账
├── inventory-service（库存服务）
│   └── 负责：库存查询、预留、释放
├── notification-service（通知服务）
│   └── 负责：邮件、短信、推送
└── report-service（报表服务）
    └── 负责：数据统计、报表生成
```

每个服务只有一个变化的原因。当支付渠道需要新增时，只需修改 `payment-service`。

---

## 7. 常见误区：SRP 不是让你过度分解

SRP 是最容易被过度应用的原则。很多开发者在追求"单一责任"的过程中，把本来内聚的逻辑强行拆开，创造出大量微小而无意义的类，反而增加了系统的复杂度。

### 7.1 误区一：为了分解而分解

```java
// ❌ 过度分解：三个类其实表达的是同一个概念
public class UserName {
    private String value;
}

public class UserEmail {
    private String value;
}

public class UserPhone {
    private String value;
}
```

除非这些字段有各自独立的验证规则、业务逻辑或变化频率，否则这种分解是徒增复杂度。

### 7.2 误区二：把实现细节当成独立责任

```java
// ❌ 错误：把"验证"和"保存"拆成两个类，但它们属于同一业务操作
public class UserValidator {
    public void validate(User user) { ... }
}

public class UserSaver {
    public void save(User user) { ... }
}
```

更好的做法是：验证是用户创建过程的内部步骤，不应该暴露为独立的类。

### 7.3 误区三：混淆"责任"与"功能数量"

SRP 不是说一个类只能有一个方法，而是说它应该只有一个**变化的原因**。

```java
// ✅ 这个类有多个方法，但都围绕"支付处理"这一个责任
public class PaymentProcessor {
    public PaymentResult processCreditCardPayment(PaymentRequest request) { ... }
    public PaymentResult processPayPalPayment(PaymentRequest request) { ... }
    public PaymentResult processBankTransfer(PaymentRequest request) { ... }
    public PaymentResult processCryptoPayment(PaymentRequest request) { ... }
    
    private void validatePaymentRequest(PaymentRequest request) { ... }
    private void recordTransaction(Transaction transaction) { ... }
    private void notifyPaymentResult(PaymentResult result) { ... }
}
```

这个类有多个公共方法和多个私有方法，但它们的**变化原因是一致的**：支付渠道的增减。这是符合 SRP 的。

### 7.4 实际场景："水性笔"的比喻

想象你在会议室记录笔记，有人问："你手上拿的是什么？"

❌ **过度分解的回答**："我拿的是一个塑料外壳封装的，内置弹簧自动伸缩装置的，可由前置滚球装置引导流出的液体油墨储藏器。"

✅ **正确的回答**："水性笔。"

在当前的上下文中，对方想了解的是物品的功能类别，而不是它的工业构造。分解的粒度必须与**当前的讨论上下文**匹配。

在代码中也是一样：

```java
// ❌ 过度分解的CSV解析
public class CsvFileOpener {
    public File open(String path) { ... }
}

public class CsvLineSplitter {
    public List<String> split(String line) { ... }
}

public class CsvFieldParser {
    public Object parse(String field, Class<?> type) { ... }
}

public class CsvRecordAssembler {
    public <T> T assemble(List<String> fields, Class<T> type) { ... }
}
```

对于大部分应用场景，一个 `CsvParser` 类就足够了：

```java
// ✅ 适度的抽象
public class CsvParser {
    public <T> List<T> parse(File file, Class<T> type) { ... }
    public <T> List<T> parse(InputStream stream, Class<T> type) { ... }
    
    private List<String> splitLine(String line) { ... }
    private Object parseField(String field, Class<?> type) { ... }
}
```

只有当 CSV 解析的需求变得极其复杂（如需要支持多种分隔符、编码、转义规则、流式处理等），才需要考虑进一步拆分。

---

## 8. SRP 与其他设计原则的关系

### 8.1 SRP 与 OCP（开闭原则）

SRP 是 OCP 的基础。如果一个类有多个责任，当新增需求时，很难做到"对扩展开放，对修改关闭"——因为任何扩展都可能影响到其他责任。

```java
// ❌ 违反 SRP，也难以满足 OCP
public class ReportGenerator {
    public String generate(String type) {
        if (type.equals("PDF")) {
            // 生成 PDF
        } else if (type.equals("Excel")) {
            // 生成 Excel
        }
        return "";
    }
}

// ✅ 满足 SRP，也自然满足 OCP
public interface ReportGenerator {
    String generate(ReportData data);
}

public class PdfReportGenerator implements ReportGenerator { ... }
public class ExcelReportGenerator implements ReportGenerator { ... }
// 新增格式只需新增类，无需修改现有代码
public class HtmlReportGenerator implements ReportGenerator { ... }
```

### 8.2 SRP 与 ISP（接口隔离原则）

ISP 本质上是 SRP 在接口层面的应用。一个接口如果强迫实现类实现它们不需要的方法，就说明这个接口承载了多个责任。

```java
// ❌ 违反 ISP： forced Worker 类实现 eat() 即使它不需要
public interface Worker {
    void work();
    void eat();
}

// ✅ 满足 ISP：将两个责任拆分为独立接口
public interface Workable {
    void work();
}

public interface Feedable {
    void eat();
}
```

### 8.3 SRP 与 DRY（不要重复自己）

SRP 和 DRY 有时会产生张力。当两个类共享一部分逻辑时，提取公共逻辑会创建一个被多方依赖的模块，这可能让这个模块承担多个责任。

**解决策略**：提取的公共模块应该有自己独立的、清晰的单一责任。如果无法定义这样的责任，可能说明两个类的相似只是巧合，不应该强行提取。

---

## 9. 真实项目中的权衡

### 9.1 何时应该合并

以下情况，适度违反 SRP 是可以接受的：

1. **领域天然紧密耦合**：订单和订单项（Order 和 OrderItem）通常是分开的，但在简单场景中可以内聚
2. **变化频率一致**：如果两个责任总是同时变化，保持在一起可以减少分散的修改
3. **过度分解的代价大于收益**：创建大量微小类带来的认知负担超过了分离带来的好处

### 9.2 何时应该拆分

以下情况，应该严格执行 SRP：

1. **不同团队维护**：如果两个责任由不同团队维护，必须拆分
2. **不同的部署周期**：如果一个责任需要频繁发布，另一个需要稳定，必须拆分
3. **不同的技术栈需求**：如果一个责任需要特定技术（如机器学习模型），另一个不需要
4. **测试困难**：如果一个类的测试需要准备大量不相关的依赖，说明它承载了太多

### 9.3 渐进式重构

不需要一次性做到完美。可以采用渐进式策略：

1. **识别痛苦点**：哪个类的修改最频繁、冲突最多？
2. **提取最独立的职责**：先提取与其他部分耦合最少的责任
3. **验证收益**：观察提取后是否减少了冲突、提高了测试覆盖率
4. **继续迭代**：逐步提取剩余的责任

---

## 10. 总结

单一责任原则不是关于"一个类只有一个方法"，而是关于**"一个类只有一个变化的原因"**。它是 SOLID 原则的基石，也是高内聚、低耦合设计的基础。

### 核心要点

1. **用一句话描述类的职责**：如果出现"和"、"或"，考虑拆分
2. **关注变化原因**：不是功能数量，而是需求变化的来源
3. **避免过度分解**：分解的粒度要与业务复杂度匹配
4. **从痛点出发**：优先重构修改最频繁、冲突最多的类
5. **上下文决定粒度**：同样的概念，在不同上下文中可能需要不同的分解粒度

### 自检清单

在审视一个类的设计时，问自己：

- [ ] 我能用一句话清晰描述这个类的职责吗？
- [ ] 这个类的方法是否都围绕同一个核心概念？
- [ ] 不同业务领域的需求变化会影响这个类吗？
- [ ] 修改这个类的一个功能时，会意外影响其他功能吗？
- [ ] 这个类的测试是否需要在无关的依赖上打很多桩？

如果以上任何一个问题的答案是"是"，那么这个类可能违反了单一责任原则，值得重新审视。

---

> **最后的话**：SRP 的目标不是创造出无数微小类，而是让每个类都有清晰、稳定的边界。好的设计是在"过度集中"和"过度分散"之间找到平衡点——而这个平衡点，只有在深入理解业务领域之后才能找到。

---

*参考阅读*：
- Robert C. Martin,《敏捷软件开发：原则、模式与实践》
- Robert C. Martin,《代码整洁之道》（Clean Code）
- Robert C. Martin,《架构整洁之道》（Clean Architecture）

