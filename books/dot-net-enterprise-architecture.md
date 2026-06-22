---
title: ".NET企业级应用架构设计"
path: "books/dot-net-enterprise-architecture"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:34.312Z"
---
# .NET企业级应用架构设计

## 基本信息

- **书名**: .NET企业级应用架构设计
- **英文名**: *Microsoft .NET: Architecting Applications for the Enterprise*
- **作者**: Dino Esposito, Andrea Saltarello
- **出版社**: 人民邮电出版社
- **版本**: 第2版
- **分类**: 软件架构 / .NET技术栈

---

## 一、书籍背景与定位

### 1.1 为什么需要这本书

在.NET生态系统中，大多数初学者关注的是具体框架的使用——ASP.NET MVC如何写Controller、Entity Framework如何映射数据库、Web API如何设计端点。但实际的企业级开发远比这些复杂：当系统需要支撑多个团队协作、处理复杂的业务逻辑、应对不断变化的需求时，缺乏架构指导的代码很快就会陷入混乱。

这本书填补了一个关键空白：**将通用软件架构理论（分层架构、领域驱动设计、CQRS、事件溯源等）与.NET具体技术栈结合起来**，为.NET开发者提供了一条从编码到架构的进阶路径。

### 1.2 目标读者

- 有2-5年.NET开发经验的工程师，希望在架构层面提升
- 团队技术负责人，需要设计或评估.NET系统架构
- 从其他平台（Java、Go等）转入.NET的技术人员
- 对DDD、CQRS感兴趣但不知如何在.NET中落地的开发者

### 1.3 核心主题

书籍围绕四个核心架构主题展开：

| 主题 | 核心问题 | 解决思路 |
|------|---------|---------|
| 分层架构 | 如何分离关注点，保持代码整洁 | 经典三层 + 领域层增强 |
| 领域驱动设计 | 如何用代码表达复杂业务逻辑 | 聚合、实体、值对象、领域服务 |
| CQRS | 如何优化读写分离的复杂场景 | 命令与查询的职责分离 |
| 事件溯源 | 如何记录和回溯业务状态变化 | 事件存储 + 投影重建 |

---

## 二、分层架构的 .NET 实现

### 2.1 经典三层架构回顾

传统的.NET应用常采用三层架构：

```
┌─────────────────────┐
│   Presentation      │  ASP.NET MVC / Web API / Blazor
├─────────────────────┤
│   Business Logic    │  Service Layer / Business Logic
├─────────────────────┤
│   Data Access       │  Entity Framework / ADO.NET
└─────────────────────┘
┌─────────────────────┐
│     Database        │  SQL Server / PostgreSQL
└─────────────────────┘
```

这个模式在中小型项目中工作良好，但在企业级应用中暴露出几个问题：

1. **业务逻辑层容易膨胀**——所有业务规则都塞进Service层，最终变成"上帝类"
2. **数据访问层泄漏到上层**——Entity Framework的IQueryable在Service层被随意使用，导致底层变更影响上层
3. **测试困难**——各层耦合紧密，单元测试需要大量mock

### 2.2 改进的分层架构

书中提出的改进方案是引入**领域层**（Domain Layer）和**应用层**（Application Layer）：

```
┌─────────────────────────┐
│   Presentation Layer    │  ASP.NET Core Controllers
├─────────────────────────┤
│   Application Layer     │  Use Cases / Application Services
├─────────────────────────┤
│   Domain Layer          │  Entities, Aggregates, Value Objects
├─────────────────────────┤
│   Infrastructure Layer  │  EF Core, Repositories, External Services
└─────────────────────────┘
┌─────────────────────────┐
│      Database / Storage │
└─────────────────────────┘
```

#### 2.2.1 各层职责

**Presentation Layer（表现层）**
- 处理HTTP请求、用户输入验证
- 将请求转换为应用层的命令/查询
- 将结果渲染为视图或JSON响应
- **不应该包含**任何业务逻辑

**Application Layer（应用层）**
- 编排用户用例（Use Cases）
- 事务管理、权限检查
- 调用领域层接口
- **不包含**领域规则

**Domain Layer（领域层）**
- 业务实体、聚合根
- 值对象、领域服务
- 领域事件
- 仓库接口定义
- **核心业务逻辑所在**

**Infrastructure Layer（基础设施层）**
- 数据持久化（EF Core DbContext）
- 外部服务调用
- 消息队列实现
- 缓存实现
- **实现**领域层定义的接口

### 2.3 依赖反转原则在 .NET 中的实践

实现上述分层架构的关键是**依赖反转**（Dependency Inversion Principle）。在.NET中，通过依赖注入实现：

```csharp
// Domain Layer 定义接口
public interface IOrderRepository
{
    Task<Order> GetByIdAsync(Guid id);
    Task SaveAsync(Order order);
}

// Infrastructure Layer 实现接口
public class EfOrderRepository : IOrderRepository
{
    private readonly AppDbContext _context;
    
    public EfOrderRepository(AppDbContext context)
    {
        _context = context;
    }
    
    public async Task<Order> GetByIdAsync(Guid id)
    {
        return await _context.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == id);
    }
    
    public async Task SaveAsync(Order order)
    {
        // EF Core 的变更追踪会自动处理
        await _context.SaveChangesAsync();
    }
}

// Application Layer 使用接口
public class PlaceOrderHandler : IRequestHandler<PlaceOrderCommand, OrderDto>
{
    private readonly IOrderRepository _orderRepo;
    private readonly IPaymentService _paymentService;
    
    public PlaceOrderHandler(
        IOrderRepository orderRepo,
        IPaymentService paymentService)
    {
        _orderRepo = orderRepo;
        _paymentService = paymentService;
    }
    
    public async Task<OrderDto> Handle(PlaceOrderCommand command, CancellationToken ct)
    {
        // 应用层编排业务逻辑，不实现业务规则
        var order = await _orderRepo.GetByIdAsync(command.OrderId);
        var payment = await _paymentService.ChargeAsync(order.TotalAmount);
        order.MarkAsPaid(payment.TransactionId);
        await _orderRepo.SaveAsync(order);
        return MapToDto(order);
    }
}

// 在 Startup / Program 中注册
services.AddScoped<IOrderRepository, EfOrderRepository>();
services.AddScoped<IPaymentService, StripePaymentService>();
```

这样，Application Layer 只依赖于 Domain Layer 定义的接口，不依赖 Infrastructure Layer 的具体实现。更换数据库或支付服务提供商时，只需要修改注册代码。

### 2.4 .NET 6/8 的新架构特性

虽然书中主要基于 .NET Core/5，但 .NET 6/8 带来了新的架构选项：

- **Minimal API**：适合微服务和简单的CRUD场景，架构更扁平
- **Primary Constructors**：简化依赖注入的构造函数写法
- **Source Generators**：减少反射和运行时代码生成
- **Native AOT**：适合云原生场景的极致启动速度

在架构设计中，这些新特性可以与传统分层架构共存——Minimal API 可以作为表现层的另一选择，与 MVC Controller 配合使用。

---

## 三、领域驱动设计（DDD）在 .NET 中的落地

### 3.1 DDD的核心概念

领域驱动设计（Domain-Driven Design）由Eric Evans在2003年提出，核心思想是**让代码模型反映业务模型**，而不是让业务去适应技术实现。

#### 3.1.1 实体（Entity）

有唯一标识且会改变状态的对象。在.NET中：

```csharp
public class Order : Entity<Guid>
{
    public Guid Id { get; private set; }
    public string OrderNumber { get; private set; }
    public decimal TotalAmount { get; private set; }
    public OrderStatus Status { get; private set; }
    public DateTime CreatedAt { get; private set; }
    private List<OrderItem> _items = new();
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();
    
    public Order(string orderNumber)
    {
        Id = Guid.NewGuid();
        OrderNumber = orderNumber;
        Status = OrderStatus.Pending;
        CreatedAt = DateTime.UtcNow;
    }
    
    public void AddItem(Product product, int quantity, decimal unitPrice)
    {
        var item = new OrderItem(product.Id, product.Name, quantity, unitPrice);
        _items.Add(item);
        RecalculateTotal();
    }
    
    public void MarkAsPaid(string transactionId)
    {
        if (Status != OrderStatus.Pending)
            throw new InvalidOperationException("Only pending orders can be paid");
        Status = OrderStatus.Paid;
        AddDomainEvent(new OrderPaidEvent(Id, transactionId));
    }
    
    private void RecalculateTotal()
    {
        TotalAmount = _items.Sum(i => i.Subtotal);
    }
}
```

#### 3.1.2 值对象（Value Object）

没有唯一标识，由属性值决定相等性的对象：

```csharp
public class Address : ValueObject
{
    public string Street { get; }
    public string City { get; }
    public string ZipCode { get; }
    public string Country { get; }
    
    public Address(string street, string city, string zipCode, string country)
    {
        Street = street;
        City = city;
        ZipCode = zipCode;
        Country = country;
    }
    
    protected override IEnumerable<object> GetAtomicValues()
    {
        yield return Street;
        yield return City;
        yield return ZipCode;
        yield return Country;
    }
}

// EF Core 值对象映射（Owned Entity）
modelBuilder.Entity<Order>().OwnsOne(
    o => o.ShippingAddress, a => {
        a.Property(p => p.Street).HasColumnName("ShippingStreet");
        a.Property(p => p.City).HasColumnName("ShippingCity");
        // ...
    });
```

#### 3.1.3 聚合（Aggregate）

将多个实体和值对象组合为一个**一致性边界**。聚合根（Aggregate Root）是外部访问的唯一入口：

```csharp
// Order 是聚合根，OrderItem 只能在 Order 内部修改
public class OrderItem : Entity<Guid>
{
    public Guid Id { get; private set; }
    public Guid ProductId { get; private set; }
    public string ProductName { get; private set; }
    public int Quantity { get; private set; }
    public decimal UnitPrice { get; private set; }
    public decimal Subtotal => Quantity * UnitPrice;
    
    internal OrderItem(Guid productId, string productName, int quantity, decimal unitPrice)
    {
        Id = Guid.NewGuid();
        ProductId = productId;
        ProductName = productName;
        Quantity = quantity;
        UnitPrice = unitPrice;
    }
}
```

### 3.2 仓库模式在 .NET 中的实现

仓库（Repository）模式是聚合的持久化接口。需要注意：**EF Core 的 DbContext 本身就是一个工作单元 + 仓库**，不需要对每个实体都创建一个仓库接口。

```csharp
// 通用仓库基类
public class RepositoryBase<T> where T : class
{
    protected readonly AppDbContext Context;
    
    public RepositoryBase(AppDbContext context)
    {
        Context = context;
    }
    
    public async Task<T> GetByIdAsync(params object[] id)
    {
        return await Context.Set<T>().FindAsync(id);
    }
    
    public void Add(T entity)
    {
        Context.Set<T>().Add(entity);
    }
    
    public void Update(T entity)
    {
        Context.Set<T>().Update(entity);
    }
    
    public void Remove(T entity)
    {
        Context.Set<T>().Remove(entity);
    }
}
```

### 3.3 领域事件

领域事件用于在聚合之间进行通信，而不引入耦合。在 .NET 8 中，可以使用 `MediatR` 或 .NET 内置的 `Channel<T>` 来实现：

```csharp
public record OrderPaidEvent(Guid OrderId, string TransactionId) : IDomainEvent;

// 领域事件处理
public class OrderPaidHandler : INotificationHandler<OrderPaidEvent>
{
    private readonly IEmailService _emailService;
    private readonly IInventoryService _inventoryService;
    
    public OrderPaidHandler(IEmailService emailService, IInventoryService inventoryService)
    {
        _emailService = emailService;
        _inventoryService = inventoryService;
    }
    
    public async Task Handle(OrderPaidEvent notification, CancellationToken cancellationToken)
    {
        // 发送确认邮件
        await _emailService.SendOrderConfirmationAsync(notification.OrderId);
        // 更新库存
        await _inventoryService.ReserveItemsAsync(notification.OrderId);
    }
}
```

### 3.4 实战建议

#### 在 .NET 中实践 DDD 的常见误区

1. **过度设计**：不是所有项目都需要DDD。CRUD为主、业务逻辑简单的项目使用传统三层架构更适合。
2. **Anemic Domain Model（贫血领域模型）**：把业务逻辑放到Service层，Entity只包含属性和getter/setter，这是最常犯的错误。
3. **忽略聚合边界**：所有实体都变成聚合根，导致数据一致性难以保证。
4. **仓库模式过度抽象**：为每个实体都创建IRepository接口，在简单的CRUD场景中造成不必要的复杂性。

#### 合理的DDD引入策略

1. **从核心业务模块开始**：识别系统中业务规则最复杂的部分（定价、订单、账单等）
2. **保持边界清晰**：DDD模块与非DDD模块通过应用层或防腐层（Anti-Corruption Layer）隔离
3. **渐进式实施**：不一定要一次性全部采用DDD，可以在一个Bounded Context中使用DDD，其余部分保持原有风格
4. **结合CQRS**：对于复杂的查询需求，将读取模型与写入模型分离

---

## 四、CQRS 模式在 .NET 中的实现

### 4.1 CQRS 的基本概念

命令查询职责分离（Command Query Responsibility Segregation）由Greg Young提出，核心思想是：**读操作和写操作使用不同的模型**。

```
┌──────────────────────────────────────┐
│              Client                   │
└────┬────────────────────┬─────────────┘
     │ Command            │ Query
     ▼                    ▼
┌──────────┐      ┌──────────────┐
│ Command   │      │ Query        │
│ Handler   │      │ Handler      │
│ (Write)   │      │ (Read)       │
└────┬─────┘      └──────┬───────┘
     │                    │
     ▼                    ▼
┌──────────┐      ┌──────────────┐
│ Domain   │      │ Read-only    │
│ Database │      │ Denormalized │
│ (Write)  │      │ Database     │
└──────────┘      └──────────────┘
     │
     │ Sync (Eventual Consistency)
     └────────────────────────►
```

### 4.2 为什么在 .NET 中需要 CQRS

传统分层架构中，读写使用同一模型，在复杂业务场景下会产生矛盾：

- 写操作需要完整的实体图和聚合约束
- 读操作需要优化的扁平结构、聚合查询
- 同一个模型难以同时满足两者的需求

**典型场景**：订单列表页面需要显示订单号、用户姓名、商品名称、价格、状态等，但Order聚合可能只包含ID引用。如果通过Order聚合来查询，需要 Join 多个表，性能差且复杂度高。

### 4.3 .NET 中的 CQRS 实现

使用 `MediatR` 作为命令/查询分发器：

```csharp
// === Command 定义 ===
public record PlaceOrderCommand(
    Guid CustomerId,
    List<OrderItemDto> Items,
    Address ShippingAddress
) : IRequest<OrderDto>;

// === Command Handler ===
public class PlaceOrderCommandHandler : IRequestHandler<PlaceOrderCommand, OrderDto>
{
    private readonly ICustomerRepository _customerRepo;
    private readonly IUnitOfWork _unitOfWork;
    
    public PlaceOrderCommandHandler(
        ICustomerRepository customerRepo,
        IUnitOfWork unitOfWork)
    {
        _customerRepo = customerRepo;
        _unitOfWork = unitOfWork;
    }
    
    public async Task<OrderDto> Handle(PlaceOrderCommand command, CancellationToken ct)
    {
        var customer = await _customerRepo.GetByIdAsync(command.CustomerId);
        var order = customer.PlaceOrder(command.Items, command.ShippingAddress);
        await _unitOfWork.SaveChangesAsync();
        return MapOrderToDto(order);
    }
}

// === Query 定义 ===
public record GetOrdersQuery(
    Guid CustomerId,
    int Page,
    int PageSize
) : IRequest<PagedResult<OrderListDto>>;

// === Query Handler ===
// 直接查询读模型（可能是内存快照、视图表、或者独立的读数据库）
public class GetOrdersQueryHandler : IRequestHandler<GetOrdersQuery, PagedResult<OrderListDto>>
{
    private readonly OrderReadDbContext _readDb;
    
    public GetOrdersQueryHandler(OrderReadDbContext readDb)
    {
        _readDb = readDb;
    }
    
    public async Task<PagedResult<OrderListDto>> Handle(GetOrdersQuery query, CancellationToken ct)
    {
        var orders = await _readDb.OrderViews
            .Where(o => o.CustomerId == query.CustomerId)
            .OrderByDescending(o => o.CreatedAt)
            .Skip((query.Page - 1) * query.PageSize)
            .Take(query.PageSize)
            .ToListAsync(ct);
            
        return new PagedResult<OrderListDto>(orders, query.Page, query.PageSize);
    }
}

// === Program.cs 注册 ===
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));
builder.Services.AddScoped<IOrderRepository, EfOrderRepository>();
builder.Services.AddScoped<IUnitOfWork, EfUnitOfWork>();
builder.Services.AddDbContext<OrderDbContext>(options => ...);
builder.Services.AddDbContext<OrderReadDbContext>(options => ...);
```

### 4.4 读模型同步策略

#### 策略一：数据库级同步（同一数据库）
使用 SQL View、Materialized View 或触发器将写模型同步到读模型。

**优点**：实时一致，无需额外组件
**缺点**：无法解耦，数据库成为瓶颈

#### 策略二：应用级同步（事件驱动）
在写操作完成后发布事件，异步更新读模型：

```csharp
// 写操作完成后
await _mediator.Publish(new OrderPlacedEvent(order.Id));

// 事件处理器更新读模型
public class OrderPlacedHandler : INotificationHandler<OrderPlacedEvent>
{
    private readonly OrderReadDbContext _readDb;
    
    public async Task Handle(OrderPlacedEvent evt, CancellationToken ct)
    {
        var view = new OrderView
        {
            OrderId = evt.OrderId,
            Status = "Pending",
            CreatedAt = DateTime.UtcNow,
            // 预计算显示字段
        };
        _readDb.OrderViews.Add(view);
        await _readDb.SaveChangesAsync(ct);
    }
}
```

**优点**：解耦，读模型可以灵活优化
**缺点**：最终一致性，需要处理消息丢失和重复

#### 策略三：事件驱动 + 消息队列
使用 RabbitMQ、Azure Service Bus 或 Kafka 作为事件传输：

```
写操作 → 发布事件到消息队列 → 消费者更新读模型
```

这是最推荐的方案，适合需要高可用、可扩展的.NET企业应用。

### 4.5 CQRS的最佳实践

- **不要对简单CRUD使用CQRS**：CQRS增加了复杂度，只有当读写模型差异显著时才值得
- **查询层可以不使用ORM**：对于复杂的只读查询，Dapper 或 ADO.NET 性能更好
- **预计算查询结果**：将复杂的聚合查询结果存储为读模型，避免运行时计算
- **分页查询不要使用Skip/Take**：对大型数据集使用Keyset Pagination（游标分页）

---

## 五、事件溯源（Event Sourcing）

### 5.1 基本概念

事件溯源（Event Sourcing）将状态变化存储为一系列事件，而不是存储当前状态：

| 传统持久化 | 事件溯源 |
|-----------|---------|
| `UPDATE Orders SET Status='Paid'` | `INSERT INTO OrderEvents (OrderId, EventType, Data) VALUES (...) ` |
| 只保留最终状态 | 保留所有更改历史 |
| 状态变更不可追溯 | 可回溯到任意时间点 |
| 审计需要额外实现 | 天然审计日志 |

### 5.2 .NET 中的事件存储实现

```csharp
// 领域事件基类
public abstract class DomainEvent
{
    public Guid EventId { get; } = Guid.NewGuid();
    public DateTime OccurredAt { get; } = DateTime.UtcNow;
    public int Version { get; set; }
}

// 聚合根基类
public abstract class EventSourcedAggregate : Entity<Guid>
{
    private readonly List<DomainEvent> _uncommittedEvents = new();
    public IReadOnlyCollection<DomainEvent> UncommittedEvents => _uncommittedEvents;
    public int Version { get; protected set; }
    
    protected void ApplyEvent(DomainEvent @event)
    {
        Apply(@event);
        _uncommittedEvents.Add(@event);
    }
    
    protected abstract void Apply(DomainEvent @event);
    
    public void LoadFromHistory(IEnumerable<DomainEvent> history)
    {
        foreach (var @event in history)
        {
            Apply(@event);
            Version = @event.Version;
        }
    }
    
    public void ClearUncommittedEvents()
    {
        _uncommittedEvents.Clear();
    }
}

// 具体聚合
public class Order : EventSourcedAggregate
{
    public string OrderNumber { get; private set; }
    public OrderStatus Status { get; private set; }
    
    public Order(IEnumerable<DomainEvent> history) : base()
    {
        LoadFromHistory(history);
    }
    
    public static Order Create(string orderNumber)
    {
        var order = new Order(Enumerable.Empty<DomainEvent>());
        order.ApplyEvent(new OrderCreatedEvent(order.Id, orderNumber));
        return order;
    }
    
    public void MarkAsPaid(string transactionId)
    {
        if (Status != OrderStatus.Pending)
            throw new InvalidOperationException("Already paid");
        ApplyEvent(new OrderPaidEvent(Id, transactionId));
    }
    
    protected override void Apply(DomainEvent @event)
    {
        switch (@event)
        {
            case OrderCreatedEvent e:
                Id = e.OrderId;
                OrderNumber = e.OrderNumber;
                Status = OrderStatus.Pending;
                Version = e.Version;
                break;
            case OrderPaidEvent e:
                Status = OrderStatus.Paid;
                Version = e.Version;
                break;
        }
    }
}
```

### 5.3 投影（Projection）与读模型

事件溯源的读模型通过**投影**（Projection）构建：

```csharp
// 订单列表投影
public class OrderListProjection : IProjection
{
    private readonly OrderReadDbContext _db;
    
    public OrderListProjection(OrderReadDbContext db)
    {
        _db = db;
    }
    
    public async Task ProjectAsync(DomainEvent @event)
    {
        switch (@event)
        {
            case OrderCreatedEvent e:
                _db.OrderViews.Add(new OrderView 
                { 
                    Id = e.OrderId,
                    OrderNumber = e.OrderNumber,
                    Status = "Pending",
                    TotalAmount = 0
                });
                break;
            case OrderPaidEvent e:
                var order = await _db.OrderViews.FindAsync(e.OrderId);
                if (order != null) order.Status = "Paid";
                break;
        }
        await _db.SaveChangesAsync();
    }
}
```

### 5.4 何时使用事件溯源

**适合场景**：
- 需要完整的审计日志（金融、合规）
- 复杂的业务流程，需要回滚或重做
- 需要时间旅行调试（重现历史状态）
- 事件驱动架构中事件可作为领域事件自然使用

**不适合场景**：
- 简单CRUD应用
- 高性能要求且对事件查询响应时间敏感
- 团队不熟悉事件驱动架构

### 5.5 事件溯源的技术选型

| 存储方案 | 适用场景 | .NET 生态 |
|---------|---------|----------|
| SQL Server（事件表） | 小规模，已有SQL基础设施 | EF Core / Dapper |
| EventStoreDB | 专注事件溯源的数据库 | 有官方.NET客户端 |
| Azure Cosmos DB | 云原生，自动扩展 | Cosmos SDK |
| Marten | .NET开发者友好 | PostgreSQL + 文档存储 |
| Kafka | 高吞吐事件流 | Confluent Kafka .NET |

**推荐**：对于大多数.NET项目，从 **Marten** 或 **SQL Server事件表** 开始足够。EventStoreDB 适合对事件溯源有深度需求的场景。

---

## 六、模块化设计与微服务

### 6.1 模块化单体（Modular Monolith）

书中强调了**从模块化单体开始**的理念。与其一开始就拆分为微服务，不如先保持单体但做好模块化：

```
┌──────────────────────────────────────────┐
│              Monolith App                 │
│  ┌─────────┐ ┌─────────┐ ┌───────────┐  │
│  │ Orders  │ │ Catalog │ │ Billing   │  │
│  │ Module  │ │ Module  │ │ Module    │  │
│  └────┬────┘ └────┬────┘ └─────┬─────┘  │
│       │           │            │         │
│  ┌────┴───────────┴────────────┴─────┐   │
│  │      Shared Kernel / API          │   │
│  └────────────────────────────────────┘   │
└──────────────────────────────────────────┘
```

**模块边界规则**：
1. 每个模块有自己的数据库表（或Schema）
2. 模块间只能通过接口/事件通信
3. 不允许直接引用其他模块的内部类
4. 共享数据通过专用接口访问

### 6.2 .NET 模块化具体实现

```csharp
// 每个模块是一个独立的类库
// OrderModule.csproj
// CatalogModule.csproj
// BillingModule.csproj

// 模块注册
public static class OrderModuleRegistration
{
    public static IServiceCollection AddOrderModule(this IServiceCollection services, 
        IConfiguration configuration)
    {
        services.AddDbContext<OrderDbContext>(options => 
            options.UseSqlServer(configuration.GetConnectionString("OrdersDb")));
        services.AddScoped<IOrderRepository, EfOrderRepository>();
        services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(OrderModuleRegistration).Assembly));
        return services;
    }
}

// 在Program.cs中
builder.Services
    .AddOrderModule(builder.Configuration)
    .AddCatalogModule(builder.Configuration)
    .AddBillingModule(builder.Configuration);
```

当模块化单体无法满足独立部署和扩展需求时，再按模块边界拆分为微服务，这个迁移路径会非常平滑。

### 6.3 从模块到微服务的迁移

```
阶段1: 模块化单体
→ 所有模块在一个进程中
→ 共享数据库（不同Schema）
→ 模块间方法调用

阶段2: 进程内拆分
→ 模块拆分为独立进程
→ 通过gRPC/HTTP通信
→ 独立数据库

阶段3: 正式微服务
→ 独立部署流水线
→ 独立数据库
→ 事件驱动通信
→ 服务发现、API网关
```

---

## 七、实际项目中的架构评估

### 7.1 如何评估一个.NET项目的架构健康度

```
检查清单
┌────────────────────────────────────────────┐
│ 🔴 危险信号                                  │
│ - Controllers 中直接调用 EF Core            │
│ - Service 层超过500行的方法                   │
│ - 没有接口层，直接引用具体实现                │
│ - 数据库迁移脚本混乱，缺乏版本管理             │
│ - 单元测试需要启动数据库                      │
│                                              │
│ 🟢 健康信号                                  │
│ - 依赖注入统一管理                            │
│ - 业务逻辑在领域模型中                        │
│ - 模块之间有清晰的接口定义                    │
│ - 数据库变更通过Migration管理                 │
│ - 有合理的错误处理和日志策略                  │
└────────────────────────────────────────────┘
```

### 7.2 .NET 架构选型决策树

```
项目规模？
├── 小型 / 原型
│   └── Minimal API + EF Core + 简单的三层
├── 中型 / B2B SaaS
│   ├── 传统三层 → ASP.NET Core + EF Core + AutoMapper
│   └── DDD → 加上领域层 + MediatR
└── 大型 / 企业级
    ├── DDD + CQRS → 事件驱动架构
    ├── 事件溯源 → 需要完整的审计追踪
    └── 微服务 → 多团队协作，独立部署需求
```

### 7.3 架构演进的经验法则

> **"架构不是设计出来的，是演进出来的"**

在实践中，过度设计是比设计不足更常见的问题。合理的做法是：

1. **从简单开始**：对于新项目，从三层架构 + Repository模式起步
2. **识别痛点**：当Service层开始膨胀、测试变得困难时，引入领域层
3. **按需引入CQRS**：当读性能成为瓶颈，且读写模型差异明显时
4. **谨慎引入事件溯源**：如果不需要审计回溯，不要为潮流而用
5. **模块化是底线**：无论用什么架构，模块化设计始终重要

---

## 八、个人点评与总结

### 8.1 评价

这本书是.NET开发者从"会用框架"到"理解架构"的必读进阶之作。它的最大价值在于：

- **桥梁作用**：将Eric Evans（DDD）、Martin Fowler（企业应用架构）、Greg Young（CQRS/ES）等大师的理论，第一次系统地与.NET技术栈结合
- **实践导向**：每一章都包含具体的代码示例和架构决策分析
- **适度超前**：不盲目追求最新技术，而是在实践中验证的理论基础上给出推荐

### 8.2 局限

- 示例基于 .NET Framework/.NET Core 早期版本，部分代码需要适配 .NET 6/8
- 对微服务和云原生架构的覆盖较浅
- 对Entity Framework的性能优化讨论不够深入

### 8.3 配套学习资源

- **DDD的基础理论**：Eric Evans《领域驱动设计》、Vaughn Vernon《实现领域驱动设计》
- **CQRS/ES深入**：Greg Young的演讲和文章
- **.NET实战**：Jimmy Bogard的博客（MediatR作者，CQRS with MediatR系列）

---

> 📚 读书笔记 | 架构师书架系列

*本文是对《.NET企业级应用架构设计》（Dino Esposito, Andrea Saltarello 著）的读书笔记，在保留原书核心框架的基础上进行了扩展和完善，补充了基于 .NET 6/8 的实践示例和架构决策分析。*

