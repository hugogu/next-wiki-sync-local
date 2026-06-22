---
title: "领域驱动设计规范"
path: "tech/guidance/ddd"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:12.794Z"
---
# 领域驱动设计规范

## 概述

领域驱动设计（Domain-Driven Design，简称DDD）是一种以业务领域为核心的软件设计方法论，由Eric Evans在其2003年的同名著作中首次系统阐述。DDD强调通过深入理解业务领域来指导软件设计和开发，使软件结构能够真实反映业务领域的复杂性和内在逻辑。

本文档旨在为技术团队提供一套完整的领域驱动设计实施规范，涵盖从战略设计到战术设计的各个层面，帮助团队在复杂业务场景中构建高内聚、低耦合、易于演进的软件系统。

## 核心概念

### 领域（Domain）

领域是指软件系统所要解决的业务问题空间，是业务知识、规则和流程的集合。在DDD中，领域是设计的核心，所有技术决策都应服务于领域的准确表达。

#### 领域的层次结构

```
领域 (Domain)
├── 子域 (Subdomain)
│   ├── 核心域 (Core Domain) - 竞争优势所在
│   ├── 支撑子域 (Supporting Subdomain) - 辅助核心域
│   └── 通用子域 (Generic Subdomain) - 可外包或购买
└── 限界上下文 (Bounded Context) - 领域模型的边界
```

### 限界上下文（Bounded Context）

限界上下文是DDD战略设计的核心概念，它定义了领域模型的适用范围和语义边界。在同一个限界上下文内，领域术语具有唯一且明确的含义。

#### 限界上下文的特征

| 特征 | 说明 |
|------|------|
| **语义一致性** | 上下文内的术语含义统一，避免一词多义 |
| **模型独立性** | 每个上下文拥有独立的领域模型，不直接依赖其他上下文的内部实现 |
| **边界清晰** | 通过明确的接口与其他上下文交互，隐藏内部复杂性 |
| **团队自治** | 通常对应一个独立的开发团队，拥有技术栈选择的自主权 |

#### 限界上下文的识别方法

1. **语义分析法**：识别业务术语在不同场景下的含义差异
2. **业务流程法**：根据业务流程的自然分段划分边界
3. **团队组织法**：结合康威定律，根据团队结构反推上下文边界
4. **变化频率法**：将变化频率不同的业务概念分离到不同上下文

### 领域模型（Domain Model）

领域模型是对业务领域的抽象表示，它捕获了业务的核心概念、规则和关系。一个好的领域模型应该：

- **准确反映业务**：模型中的每个元素都对应业务中的真实概念
- **易于理解**：业务专家能够看懂并验证模型的正确性
- **可演进**：能够随着业务的发展而平滑演进

## 战略设计

战略设计关注系统的宏观架构，解决"大问题如何分解为小问题"的问题。

### 子域划分

#### 核心域（Core Domain）

核心域是企业竞争优势的来源，包含最复杂的业务逻辑和最高的业务价值。

**设计原则：**
- 投入最优秀的开发人员
- 采用最严格的质量标准
- 持续迭代优化，保持技术领先
- 避免过度工程化，聚焦业务价值

**识别标准：**
- 直接支撑企业的差异化竞争能力
- 包含复杂的业务规则和决策逻辑
- 变化频繁，需要快速响应市场
- 业务专家深度参与设计和验证

#### 支撑子域（Supporting Subdomain）

支撑子域为核心域提供必要的支持功能，虽然重要但不构成竞争优势。

**设计原则：**
- 保证功能完整性和可靠性
- 可以适当简化设计，避免过度投入
- 关注与核心域的集成效率

#### 通用子域（Generic Subdomain）

通用子域解决的是行业通用的业务问题，如用户认证、通知服务、文件存储等。

**设计策略：**
- 优先考虑购买或采用成熟解决方案
- 使用SaaS服务或开源组件
- 仅在特殊需求无法满足时自行开发

### 上下文映射（Context Mapping）

上下文映射描述了不同限界上下文之间的关系和集成方式。

#### 集成模式

| 模式 | 描述 | 适用场景 |
|------|------|----------|
| **合作关系（Partnership）** | 两个上下文团队协作演进 | 核心域之间的紧密协作 |
| **共享内核（Shared Kernel）** | 共享部分模型和代码 | 高度耦合的紧密协作场景 |
| **客户-供应商（Customer-Supplier）** | 上游优先满足下游需求 | 供应链式的依赖关系 |
| **遵奉者（Conformist）** | 下游完全接受上游模型 | 上游模型成熟且稳定 |
| **防腐层（Anti-Corruption Layer）** | 隔离外部模型影响 | 集成遗留系统或第三方服务 |
| **开放主机服务（Open Host Service）** | 提供标准化服务接口 | 对外提供公共服务 |
| **发布语言（Published Language）** | 定义明确的交换格式 | 跨上下文数据交换 |
| **各行其道（Separate Ways）** | 完全独立不集成 | 集成成本高于收益时 |

#### 防腐层设计

防腐层是保护领域模型免受外部系统影响的关键机制。

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│   领域层        │ ◄──────► │    防腐层       │ ◄──────► │   外部系统      │
│  (Domain Layer) │         │  (ACL)          │         │ (External System)│
└─────────────────┘         └─────────────────┘         └─────────────────┘
        │                           │                           │
        │ 领域对象                  │ 适配器/转换器              │ DTO/协议
        │ (Entity/Value Object)     │ (Adapter/Translator)      │ (DTO/Protocol)
```

**防腐层组件：**

1. **服务适配器**：将外部服务调用封装为领域服务接口
2. **数据转换器**：在外部数据格式与领域对象之间转换
3. **异常转换器**：将外部异常映射为领域异常

**实现示例：**

```typescript
// 外部系统接口（第三方支付）
interface ExternalPaymentAPI {
  processPayment(request: ExternalPaymentRequest): Promise<ExternalPaymentResponse>;
}

// 防腐层 - 支付适配器
class PaymentAdapter implements DomainPaymentService {
  constructor(
    private externalAPI: ExternalPaymentAPI,
    private translator: PaymentTranslator
  ) {}

  async execute(payment: Payment): Promise<PaymentResult> {
    try {
      // 转换为外部格式
      const externalRequest = this.translator.toExternal(payment);
      
      // 调用外部服务
      const externalResponse = await this.externalAPI.processPayment(externalRequest);
      
      // 转换回领域对象
      return this.translator.toDomain(externalResponse);
    } catch (externalError) {
      // 异常转换
      throw this.translator.translateError(externalError);
    }
  }
}
```

## 战术设计

战术设计关注限界上下文内部的模型构建，解决"如何在单个上下文中组织代码"的问题。

### 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                    用户界面层 (UI Layer)                     │
│              控制器 / 视图 / 前端组件                         │
├─────────────────────────────────────────────────────────────┤
│                    应用层 (Application Layer)                │
│         应用服务 / 用例 / 事务边界 / 权限检查                 │
├─────────────────────────────────────────────────────────────┤
│                    领域层 (Domain Layer)    ★ 核心          │
│      实体 / 值对象 / 领域服务 / 领域事件 / 仓库接口            │
├─────────────────────────────────────────────────────────────┤
│                    基础设施层 (Infrastructure Layer)         │
│         数据库 / 消息队列 / 外部API / 框架实现                 │
└─────────────────────────────────────────────────────────────┘
```

#### 分层职责

| 层级 | 职责 | 禁止事项 |
|------|------|----------|
| **用户界面层** | 接收用户输入，展示数据，调用应用层 | 直接访问领域层或数据库 |
| **应用层** | 编排用例流程，事务管理，权限控制 | 包含业务规则，直接操作数据库 |
| **领域层** | 核心业务逻辑，领域模型，业务规则 | 依赖基础设施，访问外部资源 |
| **基础设施层** | 技术实现细节，数据持久化，外部通信 | 包含业务逻辑 |

#### 依赖方向

```
UI Layer ──────► Application Layer ──────► Domain Layer ◄────── Infrastructure Layer
                      │                         ▲                      │
                      │                         │                      │
                      └───────────────────────────┴──────────────────────┘
                                    (依赖倒置原则)
```

领域层不依赖任何其他层，通过接口定义所需的服务，由基础设施层实现这些接口。

### 领域对象类型

#### 实体（Entity）

实体是具有唯一标识的对象，即使属性相同，只要标识不同就是不同的对象。

**特征：**
- 拥有唯一标识（ID）
- 标识在生命周期中保持不变
- 通过标识判断相等性
- 可以包含值对象和其他实体

**设计规范：**

```typescript
// 实体基类
abstract class Entity<TId> {
  protected constructor(public readonly id: TId) {}

  equals(other: Entity<TId>): boolean {
    if (!(other instanceof this.constructor)) return false;
    return this.id === other.id;
  }

  hashCode(): number {
    return hash(this.id);
  }
}

// 具体实体示例
class Order extends Entity<OrderId> {
  private _items: OrderItem[] = [];
  private _status: OrderStatus;
  private _customerId: CustomerId;
  private _shippingAddress: Address; // 值对象
  private _createdAt: DateTime;

  constructor(
    id: OrderId,
    customerId: CustomerId,
    shippingAddress: Address
  ) {
    super(id);
    this._customerId = customerId;
    this._shippingAddress = shippingAddress;
    this._status = OrderStatus.PENDING;
    this._createdAt = DateTime.now();
  }

  // 业务方法 - 封装领域逻辑
  addItem(product: Product, quantity: number, price: Money): void {
    if (quantity <= 0) {
      throw new DomainError('Quantity must be positive');
    }
    
    const item = new OrderItem(
      generateId(),
      product.id,
      quantity,
      price
    );
    
    this._items.push(item);
    this.recordEvent(new OrderItemAdded(this.id, item));
  }

  removeItem(itemId: OrderItemId): void {
    const index = this._items.findIndex(i => i.id.equals(itemId));
    if (index === -1) {
      throw new DomainError('Item not found in order');
    }
    
    if (this._items.length === 1) {
      throw new DomainError('Cannot remove the last item from order');
    }
    
    const removed = this._items.splice(index, 1)[0];
    this.recordEvent(new OrderItemRemoved(this.id, removed));
  }

  confirm(): void {
    if (this._status !== OrderStatus.PENDING) {
      throw new DomainError('Only pending orders can be confirmed');
    }
    if (this._items.length === 0) {
      throw new DomainError('Cannot confirm empty order');
    }
    
    this._status = OrderStatus.CONFIRMED;
    this.recordEvent(new OrderConfirmed(this.id, DateTime.now()));
  }

  // 计算属性
  get totalAmount(): Money {
    return this._items.reduce(
      (sum, item) => sum.add(item.subtotal),
      Money.zero(this.currency)
    );
  }

  // 访问器
  get status(): OrderStatus { return this._status; }
  get items(): readonly OrderItem[] { return [...this._items]; }
  get customerId(): CustomerId { return this._customerId; }
}
```

**实体设计原则：**

1. **聚焦业务行为**：实体应该封装业务逻辑，不只是数据容器
2. **保护不变量**：通过构造函数和业务方法维护对象的一致性
3. **避免贫血模型**：不要在实体中只有getter/setter，要包含业务方法
4. **控制修改入口**：所有状态变更都应通过有意义的业务方法

#### 值对象（Value Object）

值对象是通过属性值判断相等性的对象，没有概念上的唯一标识。

**特征：**
- 通过属性值判断相等性
- 不可变性（Immutable）
- 可以组合形成更复杂的值对象
- 生命周期依附于实体

**设计规范：**

```typescript
// 值对象基类
abstract class ValueObject {
  abstract equals(other: ValueObject): boolean;
  abstract hashCode(): number;

  protected static areEqual(a: unknown, b: unknown): boolean {
    if (a === b) return true;
    if (a === null || b === null) return false;
    if (Array.isArray(a) && Array.isArray(b)) {
      return a.length === b.length && a.every((v, i) => this.areEqual(v, b[i]));
    }
    if (a instanceof ValueObject && b instanceof ValueObject) {
      return a.equals(b);
    }
    return false;
  }
}

// 具体值对象示例
class Money extends ValueObject {
  constructor(
    public readonly amount: number,
    public readonly currency: Currency
  ) {
    super();
    if (amount < 0) {
      throw new DomainError('Money amount cannot be negative');
    }
    if (!currency) {
      throw new DomainError('Currency is required');
    }
  }

  // 业务方法
  add(other: Money): Money {
    this.assertSameCurrency(other);
    return new Money(this.amount + other.amount, this.currency);
  }

  subtract(other: Money): Money {
    this.assertSameCurrency(other);
    const result = this.amount - other.amount;
    if (result < 0) {
      throw new DomainError('Insufficient funds');
    }
    return new Money(result, this.currency);
  }

  multiply(factor: number): Money {
    if (factor < 0) {
      throw new DomainError('Cannot multiply by negative factor');
    }
    return new Money(this.amount * factor, this.currency);
  }

  // 工厂方法
  static zero(currency: Currency): Money {
    return new Money(0, currency);
  }

  // 相等性判断
  equals(other: ValueObject): boolean {
    if (!(other instanceof Money)) return false;
    return this.amount === other.amount && this.currency === other.currency;
  }

  hashCode(): number {
    return hash(`${this.amount}:${this.currency}`);
  }

  toString(): string {
    return `${this.currency.symbol}${this.amount.toFixed(2)}`;
  }

  private assertSameCurrency(other: Money): void {
    if (this.currency !== other.currency) {
      throw new DomainError(
        `Currency mismatch: ${this.currency.code} vs ${other.currency.code}`
      );
    }
  }
}

// 复合值对象示例
class Address extends ValueObject {
  constructor(
    public readonly country: string,
    public readonly province: string,
    public readonly city: string,
    public readonly district: string,
    public readonly street: string,
    public readonly postalCode: PostalCode
  ) {
    super();
    // 验证逻辑
    if (!country || !city || !street) {
      throw new DomainError('Country, city and street are required');
    }
  }

  equals(other: ValueObject): boolean {
    if (!(other instanceof Address)) return false;
    return this.country === other.country &&
           this.province === other.province &&
           this.city === other.city &&
           this.district === other.district &&
           this.street === other.street &&
           this.postalCode.equals(other.postalCode);
  }

  hashCode(): number {
    return hash(`${this.country}:${this.city}:${this.street}`);
  }

  // 格式化输出
  format(format: 'full' | 'short' = 'full'): string {
    if (format === 'short') {
      return `${this.city} ${this.district}`;
    }
    return `${this.country} ${this.province} ${this.city} ${this.district} ${this.street}`;
  }
}
```

**值对象设计原则：**

1. **强制不可变**：创建后不可修改，修改操作返回新对象
2. **自验证**：在构造函数中验证数据有效性
3. **丰富行为**：封装相关的业务逻辑和计算
4. **组合使用**：通过组合构建复杂的值对象

#### 实体 vs 值对象的选择

| 维度 | 实体 | 值对象 |
|------|------|--------|
| **相等性** | 基于标识 | 基于属性值 |
| **可变性** | 可变 | 不可变 |
| **生命周期** | 独立 | 依附于实体 |
| **典型例子** | 用户、订单、产品 | 金额、地址、日期范围 |
| **数据库映射** | 独立表，有主键 | 可嵌入或独立存储 |

**决策流程：**

```
是否需要跟踪对象的变化历史？
├── 是 → 实体（如：订单状态变更历史）
└── 否 → 属性值变化是否产生新概念？
    ├── 是 → 实体（如：同一地址的不同租户）
    └── 否 → 值对象（如：地址、金额）
```

#### 聚合（Aggregate）

聚合是一组相关对象的集合，作为数据修改的单元。每个聚合都有一个根实体（Aggregate Root），外部对象只能通过根实体访问聚合内部。

**特征：**
- 聚合根是聚合的唯一外部访问点
- 聚合内部对象可以相互引用
- 跨聚合引用只能通过标识（ID）
- 一个事务只能修改一个聚合

**设计规范：**

```typescript
// 聚合根标识
class OrderId extends Identifier<string> {}
class OrderItemId extends Identifier<string> {}

// 聚合根
class Order extends AggregateRoot<OrderId> {
  private _items: OrderItem[] = []; // 聚合内部实体
  private _status: OrderStatus;
  private _customerId: CustomerId; // 跨聚合引用：使用ID
  private _shippingAddress: Address; // 值对象
  private _paymentId?: PaymentId; // 跨聚合引用

  constructor(
    id: OrderId,
    customerId: CustomerId,
    shippingAddress: Address
  ) {
    super(id);
    this._customerId = customerId;
    this._shippingAddress = shippingAddress;
    this._status = OrderStatus.PENDING;
  }

  // 聚合内部实体的创建必须通过聚合根
  addItem(productId: ProductId, quantity: number, price: Money): void {
    this.assertCanModify();
    
    // 业务规则验证
    if (quantity > 100) {
      throw new DomainError('Maximum 100 items per product');
    }
    
    const existingItem = this._items.find(i => i.productId.equals(productId));
    if (existingItem) {
      existingItem.increaseQuantity(quantity);
    } else {
      const item = new OrderItem(
        new OrderItemId(generateId()),
        productId,
        quantity,
        price
      );
      this._items.push(item);
    }
    
    this.recordEvent(new OrderModified(this.id));
  }

  // 聚合内部实体的修改必须通过聚合根
  removeItem(itemId: OrderItemId): void {
    this.assertCanModify();
    
    const index = this._items.findIndex(i => i.id.equals(itemId));
    if (index === -1) {
      throw new DomainError('Item not found');
    }
    
    if (this._items.length === 1) {
      throw new DomainError('Cannot remove the last item');
    }
    
    this._items.splice(index, 1);
    this.recordEvent(new OrderModified(this.id));
  }

  // 状态流转
  confirm(): void {
    if (this._status !== OrderStatus.PENDING) {
      throw new DomainError('Only pending orders can be confirmed');
    }
    if (this._items.length === 0) {
      throw new DomainError('Cannot confirm empty order');
    }
    
    this._status = OrderStatus.CONFIRMED;
    this.recordEvent(new OrderConfirmed(this.id));
  }

  ship(trackingNumber: TrackingNumber): void {
    if (this._status !== OrderStatus.CONFIRMED) {
      throw new DomainError('Only confirmed orders can be shipped');
    }
    
    this._status = OrderStatus.SHIPPED;
    this.recordEvent(new OrderShipped(this.id, trackingNumber));
  }

  // 跨聚合关联
  attachPayment(paymentId: PaymentId): void {
    if (this._paymentId) {
      throw new DomainError('Payment already attached');
    }
    this._paymentId = paymentId;
  }

  // 私有方法
  private assertCanModify(): void {
    if (this._status !== OrderStatus.PENDING) {
      throw new DomainError('Cannot modify non-pending order');
    }
  }

  // 访问器
  get items(): readonly OrderItem[] { return Object.freeze([...this._items]); }
  get status(): OrderStatus { return this._status; }
  get customerId(): CustomerId { return this._customerId; }
  get totalAmount(): Money {
    return this._items.reduce(
      (sum, item) => sum.add(item.subtotal),
      Money.zero(Currency.CNY)
    );
  }
}

// 聚合内部实体
class OrderItem extends Entity<OrderItemId> {
  constructor(
    id: OrderItemId,
    public readonly productId: ProductId,
    private _quantity: number,
    public readonly unitPrice: Money
  ) {
    super(id);
  }

  increaseQuantity(amount: number): void {
    if (amount <= 0) {
      throw new DomainError('Amount must be positive');
    }
    this._quantity += amount;
  }

  get quantity(): number { return this._quantity; }
  get subtotal(): Money { return this.unitPrice.multiply(this._quantity); }
}
```

**聚合设计原则：**

1. **保持小而专注**：一个聚合应该只包含真正需要一致性保证的对象
2. **通过ID引用其他聚合**：避免直接对象引用，降低耦合
3. **一个事务一个聚合**：事务边界应与聚合边界一致
4. **聚合根负责不变量**：所有业务规则验证应在聚合根中完成

#### 领域服务（Domain Service）

领域服务封装不适合放在实体或值对象中的领域逻辑，通常涉及多个领域对象的操作。

**使用场景：**
- 跨多个聚合的业务操作
- 涉及外部资源的领域逻辑
- 不适合归属到特定实体的计算

**设计规范：**

```typescript
// 领域服务接口
interface PricingService {
  calculateOrderPrice(
    items: OrderItem[],
    customer: Customer,
    promotionCode?: PromotionCode
  ): PriceCalculationResult;
}

// 领域服务实现
class DefaultPricingService implements PricingService {
  constructor(
    private productRepository: ProductRepository,
    private promotionRepository: PromotionRepository,
    private pricingStrategyFactory: PricingStrategyFactory
  ) {}

  calculateOrderPrice(
    items: OrderItem[],
    customer: Customer,
    promotionCode?: PromotionCode
  ): PriceCalculationResult {
    // 1. 获取产品当前价格
    const productPrices = await this.loadProductPrices(items);
    
    // 2. 计算小计
    let subtotal = Money.zero(Currency.CNY);
    const itemPrices: ItemPrice[] = [];
    
    for (const item of items) {
      const product = productPrices.get(item.productId);
      const strategy = this.pricingStrategyFactory.getStrategy(product.category);
      const price = strategy.calculatePrice(product, customer);
      
      itemPrices.push({
        itemId: item.id,
        originalPrice: product.basePrice,
        finalPrice: price,
        quantity: item.quantity
      });
      
      subtotal = subtotal.add(price.multiply(item.quantity));
    }
    
    // 3. 应用促销
    let discount = Money.zero(Currency.CNY);
    if (promotionCode) {
      const promotion = await this.promotionRepository.findByCode(promotionCode);
      if (promotion && promotion.isValidFor(customer, subtotal)) {
        discount = promotion.apply(subtotal);
      }
    }
    
    // 4. 计算税费
    const tax = this.calculateTax(subtotal.subtract(discount), customer.address);
    
    // 5. 返回结果
    return {
      itemPrices,
      subtotal,
      discount,
      tax,
      total: subtotal.subtract(discount).add(tax)
    };
  }

  private async loadProductPrices(
    items: OrderItem[]
  ): Promise<Map<ProductId, Product>> {
    const productIds = items.map(i => i.productId);
    const products = await this.productRepository.findByIds(productIds);
    return new Map(products.map(p => [p.id, p]));
  }

  private calculateTax(amount: Money, address: Address): Money {
    const taxRate = TaxRate.forRegion(address.country, address.province);
    return amount.multiply(taxRate.value);
  }
}
```

**领域服务设计原则：**

1. **无状态**：领域服务应该是无状态的，不保存业务数据
2. **命名表达意图**：使用动词短语命名，如`TransferService`、`PricingService`
3. **避免贫血**：不要将实体的所有业务逻辑都移到服务中
4. **接口抽象**：定义接口，由基础设施层实现具体技术细节

#### 领域事件（Domain Event）

领域事件表示领域中发生的具有业务意义的事情，用于在聚合之间传播变更。

**设计规范：**

```typescript
// 领域事件基类
abstract class DomainEvent {
  public readonly occurredOn: DateTime;
  public readonly eventId: string;

  constructor() {
    this.occurredOn = DateTime.now();
    this.eventId = generateUUID();
  }

  abstract getAggregateId(): Identifier<unknown>;
}

// 具体领域事件
class OrderConfirmed extends DomainEvent {
  constructor(
    public readonly orderId: OrderId,
    public readonly confirmedAt: DateTime
  ) {
    super();
  }

  getAggregateId(): OrderId {
    return this.orderId;
  }
}

class OrderShipped extends DomainEvent {
  constructor(
    public readonly orderId: OrderId,
    public readonly trackingNumber: TrackingNumber,
    public readonly shippedAt: DateTime
  ) {
    super();
  }

  getAggregateId(): OrderId {
    return this.orderId;
  }
}

class InventoryReserved extends DomainEvent {
  constructor(
    public readonly productId: ProductId,
    public readonly quantity: number,
    public readonly reservationId: string,
    public readonly expiresAt: DateTime
  ) {
    super();
  }

  getAggregateId(): ProductId {
    return this.productId;
  }
}
```

**事件发布机制：**

```typescript
// 聚合根基类中的事件支持
abstract class AggregateRoot<TId> extends Entity<TId> {
  private _domainEvents: DomainEvent[] = [];

  protected recordEvent(event: DomainEvent): void {
    this._domainEvents.push(event);
  }

  getDomainEvents(): DomainEvent[] {
    return [...this._domainEvents];
  }

  clearDomainEvents(): void {
    this._domainEvents = [];
  }
}

// 应用层的事件分发
class OrderApplicationService {
  constructor(
    private orderRepository: OrderRepository,
    private eventPublisher: DomainEventPublisher,
    private unitOfWork: UnitOfWork
  ) {}

  async confirmOrder(orderId: OrderId): Promise<void> {
    const order = await this.orderRepository.findById(orderId);
    if (!order) {
      throw new NotFoundError('Order not found');
    }

    order.confirm(); // 领域逻辑，同时记录事件

    await this.unitOfWork.begin();
    try {
      await this.orderRepository.save(order);
      
      // 发布领域事件
      const events = order.getDomainEvents();
      for (const event of events) {
        await this.eventPublisher.publish(event);
      }
      order.clearDomainEvents();
      
      await this.unitOfWork.commit();
    } catch (error) {
      await this.unitOfWork.rollback();
      throw error;
    }
  }
}
```

**领域事件设计原则：**

1. **命名使用过去时**：表示已经发生的事情，如`OrderConfirmed`
2. **包含完整上下文**：事件应携带足够的信息供订阅者使用
3. **不变性**：事件一旦创建不可修改
4. **顺序保证**：同一聚合的事件应保持发布顺序

#### 仓库（Repository）

仓库是聚合的持久化抽象，为领域层提供聚合的存储和检索接口。

**设计规范：**

```typescript
// 仓库接口（领域层）
interface OrderRepository {
  findById(id: OrderId): Promise<Order | null>;
  findByCustomerId(customerId: CustomerId, pagination: Pagination): Promise<PagedResult<Order>>;
  findPendingOrders(before: DateTime): Promise<Order[]>;
  save(order: Order): Promise<void>;
  delete(order: Order): Promise<void>;
  exists(id: OrderId): Promise<boolean>;
  nextId(): OrderId;
}

// 仓库实现（基础设施层）
class OrderRepositoryImpl implements OrderRepository {
  constructor(
    private db: Database,
    private eventStore: EventStore,
    private mapper: OrderMapper
  ) {}

  async findById(id: OrderId): Promise<Order | null> {
    const record = await this.db.orders.findUnique({
      where: { id: id.value },
      include: { items: true }
    });
    
    if (!record) return null;
    
    return this.mapper.toDomain(record);
  }

  async findByCustomerId(
    customerId: CustomerId,
    pagination: Pagination
  ): Promise<PagedResult<Order>> {
    const [records, total] = await Promise.all([
      this.db.orders.findMany({
        where: { customerId: customerId.value },
        include: { items: true },
        skip: pagination.offset,
        take: pagination.limit,
        orderBy: { createdAt: 'desc' }
      }),
      this.db.orders.count({
        where: { customerId: customerId.value }
      })
    ]);

    return {
      data: records.map(r => this.mapper.toDomain(r)),
      total,
      ...pagination
    };
  }

  async save(order: Order): Promise<void> {
    const data = this.mapper.toPersistence(order);
    
    await this.db.orders.upsert({
      where: { id: order.id.value },
      create: data,
      update: data
    });

    // 保存领域事件到事件存储（用于事件溯源）
    const events = order.getDomainEvents();
    if (events.length > 0) {
      await this.eventStore.appendEvents(order.id, events);
    }
  }

  async delete(order: Order): Promise<void> {
    await this.db.orders.delete({
      where: { id: order.id.value }
    });
  }

  async exists(id: OrderId): Promise<boolean> {
    const count = await this.db.orders.count({
      where: { id: id.value }
    });
    return count > 0;
  }

  nextId(): OrderId {
    return new OrderId(generateUUID());
  }
}
```

**仓库设计原则：**

1. **一个聚合一个仓库**：每个聚合根对应一个仓库接口
2. **仅对聚合根**：仓库只存储和检索聚合根，不直接操作聚合内部对象
3. **接口在领域层**：仓库接口定义在领域层，实现放在基础设施层
4. **支持查询规范**：可以定义查询方法，但避免过度复杂的查询

#### 工厂（Factory）

工厂封装复杂对象的创建逻辑，特别是当对象创建涉及多个步骤或复杂验证时。

**设计规范：**

```typescript
// 复杂对象的工厂
class OrderFactory {
  constructor(
    private idGenerator: IdGenerator,
    private productRepository: ProductRepository,
    private inventoryService: InventoryService
  ) {}

  async createOrder(
    customerId: CustomerId,
    shippingAddress: Address,
    items: OrderItemRequest[]
  ): Promise<Order> {
    // 1. 验证输入
    if (items.length === 0) {
      throw new DomainError('Order must contain at least one item');
    }

    // 2. 创建订单ID
    const orderId = new OrderId(this.idGenerator.generate());

    // 3. 创建订单
    const order = new Order(orderId, customerId, shippingAddress);

    // 4. 添加商品项
    for (const item of items) {
      const product = await this.productRepository.findById(item.productId);
      if (!product) {
        throw new DomainError(`Product ${item.productId} not found`);
      }

      // 检查库存
      const available = await this.inventoryService.checkAvailability(
        item.productId,
        item.quantity
      );
      if (!available) {
        throw new DomainError(`Product ${product.name} is out of stock`);
      }

      order.addItem(product, item.quantity, product.currentPrice);
    }

    // 5. 记录创建事件
    order.recordEvent(new OrderCreated(orderId, customerId, DateTime.now()));

    return order;
  }
}
```

### 规范模式（Specification Pattern）

规范模式用于封装业务规则，使规则可以被组合和复用。

```typescript
// 规范接口
interface Specification<T> {
  isSatisfiedBy(candidate: T): boolean;
  and(other: Specification<T>): Specification<T>;
  or(other: Specification<T>): Specification<T>;
  not(): Specification<T>;
}

// 抽象基类
abstract class AbstractSpecification<T> implements Specification<T> {
  abstract isSatisfiedBy(candidate: T): boolean;

  and(other: Specification<T>): Specification<T> {
    return new AndSpecification(this, other);
  }

  or(other: Specification<T>): Specification<T> {
    return new OrSpecification(this, other);
  }

  not(): Specification<T> {
    return new NotSpecification(this);
  }
}

// 组合规范
class AndSpecification<T> extends AbstractSpecification<T> {
  constructor(
    private left: Specification<T>,
    private right: Specification<T>
  ) {
    super();
  }

  isSatisfiedBy(candidate: T): boolean {
    return this.left.isSatisfiedBy(candidate) && 
           this.right.isSatisfiedBy(candidate);
  }
}

// 业务规则规范示例
class PremiumCustomerSpecification extends AbstractSpecification<Customer> {
  isSatisfiedBy(customer: Customer): boolean {
    return customer.totalPurchaseAmount.amount >= 10000 ||
           customer.membershipLevel === MembershipLevel.PREMIUM;
  }
}

class ActiveCustomerSpecification extends AbstractSpecification<Customer> {
  constructor(private withinDays: number = 90) {
    super();
  }

  isSatisfiedBy(customer: Customer): boolean {
    const cutoffDate = DateTime.now().minusDays(this.withinDays);
    return customer.lastPurchaseDate?.isAfter(cutoffDate) ?? false;
  }
}

// 使用示例
const eligibleForPromotion = new PremiumCustomerSpecification()
  .or(new ActiveCustomerSpecification(30));

if (eligibleForPromotion.isSatisfiedBy(customer)) {
  // 提供促销优惠
}
```

## 实现模式

### CQRS（命令查询职责分离）

CQRS将读操作和写操作分离到不同的模型中，优化各自的数据结构和访问模式。

```
┌─────────────────────────────────────────────────────────────┐
│                        客户端                                │
└─────────────────────────────────────────────────────────────┘
                              │
           ┌──────────────────┴──────────────────┐
           ▼                                       ▼
┌─────────────────────┐                 ┌─────────────────────┐
│     命令端           │                 │      查询端          │
│   (Command Side)    │                 │    (Query Side)     │
├─────────────────────┤                 ├─────────────────────┤
│ 应用服务            │                 │ 查询服务            │
│  → 验证输入         │                 │  → 优化查询          │
│  → 加载聚合         │                 │  → 投影转换          │
│  → 执行业务逻辑     │                 │  → 返回DTO           │
│  → 保存变更         │                 │                     │
│  → 发布事件         │                 │                     │
├─────────────────────┤                 ├─────────────────────┤
│ 领域模型            │                 │ 查询模型/投影         │
│  → 实体/聚合        │                 │  → 物化视图          │
│  → 领域事件         │                 │  → 扁平化结构        │
├─────────────────────┤                 ├─────────────────────┤
│ 写数据库            │                 │ 读数据库            │
│  → 规范化结构       │                 │  → 反规范化结构      │
│  → 事务一致性       │                 │  → 最终一致性        │
└─────────────────────┘                 └─────────────────────┘
           │                                       ▲
           │         领域事件同步                    │
           └───────────────────────────────────────┘
```

**适用场景：**
- 读写比例严重失衡（如读多写少）
- 查询需要特殊的数据结构优化
- 需要为不同场景提供定制化的数据视图
- 团队规模较大，读写团队可以分离

### 事件溯源（Event Sourcing）

事件溯源将对象的状态变化存储为一系列事件，而不是存储最终状态。

```
传统方式:          事件溯源:
┌──────────┐       ┌──────────┐
│ 当前状态  │       │ 事件流    │
│  Order   │       │  Created │
│  status  │       │  ItemAdded│
│  items   │       │  ItemAdded│
│  ...     │       │  Confirmed│
└──────────┘       │  Shipped  │
                   └──────────┘
                          │
                          ▼
                   ┌──────────┐
                   │ 重放重建  │
                   │ 当前状态  │
                   └──────────┘
```

**核心组件：**

```typescript
// 事件存储接口
interface EventStore {
  appendEvents(
    aggregateId: string,
    expectedVersion: number,
    events: DomainEvent[]
  ): Promise<void>;
  
  getEvents(aggregateId: string): Promise<DomainEvent[]>;
  getEventsSince(version: number): Promise<DomainEvent[]>;
}

// 事件溯源聚合根
abstract class EventSourcedAggregate<TId> extends AggregateRoot<TId> {
  private _version: number = 0;

  // 通过事件重建状态
  loadFromHistory(events: DomainEvent[]): void {
    for (const event of events) {
      this.applyEvent(event, false);
      this._version++;
    }
  }

  // 应用事件（内部状态变更）
  protected abstract applyEvent(event: DomainEvent, isNew: boolean): void;

  // 记录新事件
  protected recordEvent(event: DomainEvent): void {
    this.applyEvent(event, true);
    super.recordEvent(event);
    this._version++;
  }

  get version(): number {
    return this._version;
  }
}

// 事件溯源订单实现
class Order extends EventSourcedAggregate<OrderId> {
  private _status: OrderStatus = OrderStatus.PENDING;
  private _items: OrderItem[] = [];
  private _customerId?: CustomerId;

  // 工厂方法：创建新订单
  static create(id: OrderId, customerId: CustomerId, address: Address): Order {
    const order = new Order(id);
    order.recordEvent(new OrderCreated(id, customerId, address, DateTime.now()));
    return order;
  }

  // 业务方法
  addItem(productId: ProductId, quantity: number, price: Money): void {
    this.assertCanModify();
    this.recordEvent(new OrderItemAdded(
      this.id,
      new OrderItemId(generateId()),
      productId,
      quantity,
      price,
      DateTime.now()
    ));
  }

  confirm(): void {
    this.assertCanModify();
    if (this._items.length === 0) {
      throw new DomainError('Cannot confirm empty order');
    }
    this.recordEvent(new OrderConfirmed(this.id, DateTime.now()));
  }

  // 事件处理器（状态重建）
  protected applyEvent(event: DomainEvent, isNew: boolean): void {
    if (event instanceof OrderCreated) {
      this._customerId = event.customerId;
    } else if (event instanceof OrderItemAdded) {
      this._items.push(new OrderItem(
        event.itemId,
        event.productId,
        event.quantity,
        event.unitPrice
      ));
    } else if (event instanceof OrderConfirmed) {
      this._status = OrderStatus.CONFIRMED;
    }
    // ... 其他事件处理
  }

  private assertCanModify(): void {
    if (this._status !== OrderStatus.PENDING) {
      throw new DomainError('Cannot modify non-pending order');
    }
  }
}
```

**事件溯源优势：**
- 完整的审计日志
- 支持时间旅行（查看任意时刻状态）
- 便于调试和问题追踪
- 天然支持CQRS的写模型

**注意事项：**
- 事件模式演进需要谨慎处理
- 快照机制优化重建性能
- 事件存储需要备份策略

## 实施规范

### 项目结构

```
src/
├── modules/                    # 按限界上下文划分
│   └── order/                  # 订单上下文
│       ├── application/        # 应用层
│       │   ├── commands/       # 命令处理器
│       │   ├── queries/        # 查询服务
│       │   ├── dto/            # 数据传输对象
│       │   └── events/         # 事件处理器
│       ├── domain/             # 领域层 ★
│       │   ├── model/          # 领域模型
│       │   │   ├── order/      # 订单聚合
│       │   │   ├── order-item/ # 订单项实体
│       │   │   └── value-objects/ # 值对象
│       │   ├── events/         # 领域事件
│       │   ├── services/       # 领域服务
│       │   ├── repositories/   # 仓库接口
│       │   └── specifications/ # 规范
│       ├── infrastructure/     # 基础设施层
│       │   ├── persistence/    # 持久化实现
│       │   │   ├── repositories/ # 仓库实现
│       │   │   ├── mappers/    # ORM映射
│       │   │   └── entities/   # ORM实体
│       │   ├── messaging/      # 消息队列
│       │   ├── external/       # 外部服务适配器
│       │   └── config/         # 配置
│       └── interface/          # 接口层
│           ├── http/           # HTTP控制器
│           ├── graphql/        # GraphQL解析器
│           └── cli/            # 命令行接口
└── shared/                     # 共享组件
    ├── kernel/                 # 共享内核
    └── infrastructure/         # 共享基础设施
```

### 命名规范

| 类型 | 命名约定 | 示例 |
|------|----------|------|
| 实体 | 名词，单数 | `Order`, `Customer` |
| 值对象 | 名词，描述属性 | `Money`, `Address`, `DateRange` |
| 聚合根 | 名词，与实体相同 | `Order`（既是实体也是聚合根） |
| 领域服务 | 动词 + Service | `PricingService`, `TransferService` |
| 仓库 | 聚合名 + Repository | `OrderRepository` |
| 领域事件 | 过去时态 | `OrderConfirmed`, `PaymentReceived` |
| 规范 | 条件 + Specification | `PremiumCustomerSpecification` |

### 代码审查清单

#### 领域模型检查

- [ ] 实体具有唯一标识，通过ID判断相等性
- [ ] 值对象不可变，通过属性值判断相等性
- [ ] 聚合边界清晰，聚合根是唯一的对外访问点
- [ ] 跨聚合引用使用ID，避免直接对象引用
- [ ] 领域对象包含业务方法，不只是数据容器
- [ ] 业务规则在领域层实现，不在应用层

#### 架构检查

- [ ] 分层清晰，依赖方向正确
- [ ] 领域层不依赖基础设施
- [ ] 仓库接口在领域层，实现在基础设施层
- [ ] 应用层编排用例，不包含业务逻辑
- [ ] 防腐层隔离外部系统影响

#### 事务与一致性

- [ ] 一个事务只修改一个聚合
- [ ] 跨聚合一致性通过领域事件实现
- [ ] 领域事件在事务提交后发布

## 常见问题

### Q1: DDD是否适合所有项目？

**不是。** DDD适用于：
- 业务逻辑复杂的系统
- 需要长期演进的核心业务系统
- 团队具备一定技术能力

**不适合：**
- 简单的CRUD应用
- 技术验证原型
- 生命周期短暂的项目

### Q2: 如何避免贫血领域模型？

1. **将业务逻辑放入实体**：验证、计算、状态流转
2. **使用有意义的业务方法名**：`confirm()`而非`setStatus('confirmed')`
3. **限制setter访问**：属性修改通过业务方法
4. **领域服务补充而非替代**：复杂跨对象逻辑用服务，单对象逻辑放实体

### Q3: 聚合边界如何确定？

**经验法则：**
- 一起创建、一起删除的对象应在同一聚合
- 聚合内对象的生命周期由聚合根管理
- 聚合尽量小，大的聚合影响性能和并发

**检查方法：**
如果两个对象经常被不同用户同时修改，它们可能应该在不同聚合中。

### Q4: 如何处理复杂查询？

**策略：**
1. **简单查询**：仓库接口支持，返回聚合或DTO
2. **复杂查询**：使用CQRS，查询端独立优化
3. **报表查询**：绕过领域模型，直接查询数据视图

### Q5: 遗留系统集成如何应用DDD？

1. **识别限界上下文**：将遗留系统视为外部上下文
2. **建立防腐层**：隔离遗留模型对新系统的影响
3. **渐进式演进**：新功能用DDD实现，逐步替换遗留代码
4. **上下文映射**：明确新系统与遗留系统的集成模式

## 参考资源

### 核心书籍

1. **《领域驱动设计》** - Eric Evans（DDD奠基之作）
2. **《实现领域驱动设计》** - Vaughn Vernon（实践指南）
3. **《领域驱动设计精粹》** - Vaughn Vernon（快速入门）

### 扩展阅读

- **《复杂软件设计之道》** - 领域驱动设计中文实践
- **《微服务设计》** - 与DDD结合的系统拆分
- **《事件溯源》** - 事件溯源模式深入讲解

### 在线资源

- [DDD Reference](https://domainlanguage.com/ddd/reference/) - Eric Evans的DDD模式摘要
- [DDD Community](https://dddcommunity.org/) - 领域驱动设计社区
- [EventStorming](https://www.eventstorming.com/) - 领域探索协作方法

---

*本文档基于DDD社区最佳实践和实际项目经验编写，建议团队根据具体业务场景进行调整和补充。*

