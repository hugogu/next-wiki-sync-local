---
title: "代码函数式化：从面向对象到函数式编程的完整指南"
path: "tech/guidance/purify"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:11.569Z"
---
# 代码函数式化：从面向对象到函数式编程的完整指南

> **核心思想**：将副作用从函数执行过程中剥离，使函数变成"纯函数"——确定的输入，一定产出相同的、确定性的结果。

---

## 一、非函数式代码的问题

下图展示了一个常规的面向过程或面向对象风格编写的代码结构：

![objective-code.svg](/tech/functional/objective-code.svg)

最显著的特征是，在代码执行的过程中，可以：

- **随时随地地实施副作用**：修改全局变量、写入数据库、发送网络请求
- **随时从外部读取依赖数据**：直接访问全局配置、数据库连接、外部服务

这种写法的问题在于：**函数的输出不仅取决于输入参数，还取决于外部状态**。同样的输入，在不同时间调用可能产生不同结果，导致代码难以测试、难以推理、难以并发。

---

## 二、函数式风格的核心转换

我们来做如下两步改造：

1. **将所有随意攫取的外部依赖，前置到函数的参数中**
2. **将所有任意应用的对外作用，后置到函数的返回中**

可以得出如下图所示的代码结构：

![make-dependencies-inputs.svg](/tech/functional/make-dependencies-inputs.svg)

于是其中的函数，则变成了一个**纯函数（Pure Function）**：确定的输入，一定产出相同的、确定性的结果。

### 纯函数的优势

| 特性 | 说明 |
|------|------|
| **可预测性** | 相同输入永远得到相同输出 |
| **可测试性** | 无需Mock外部依赖，单元测试变得极其简单 |
| **可缓存性** | 可以用Memoization缓存结果 |
| **可并行性** | 无副作用意味着可以安全地在多线程/多进程环境中执行 |
| **可组合性** | 函数可以像乐高积木一样自由组合 |

---

## 三、多层结构的挑战

上述两个不同代码风格的示例，仅仅展示了单个函数的执行过程，其差别可能并不显著。我们将函数拆解成多个子函数的级联调用，问题就会暴露出来。

### 3.1 面向对象/过程式的多层结构

![multi-level-objective.svg](/tech/functional/multi-level-objective.svg)

从上图中不难看出以下几种问题：

1. **知识隐藏**：上层代码如果不去看下层代码，就无法知道下层代码依赖什么
2. **测试困难**：下层代码有依赖，测试上层逻辑时，也需要把所有依赖准备好，或Mock掉
3. **无法安全重试**：由于副作用穿插在执行过程中，失败时无法简单地重新执行
4. **紧耦合**：上层代码直接调用下层代码的执行逻辑，耦合度高

### 3.2 函数式多层结构

如果我们按函数式的风格将上面的流程进行改造，则整个执行流程将变成：

![multi-level-funtional.svg](/tech/functional/multi-level-funtional.svg)

在这个方式中，每一层的函数，都会把自己所有的依赖声明成函数的参数。同时，也把副作用从函数执行过程中剥离。

**但是这样做的一个后果是**：从上到下的整个调用链路上，所有的依赖和参数，都要一层层地传递，中间层需要额外扮演"中转站"的角色。

这显然并不是一个十分合理的设计，因为：

- 一旦有新增的依赖或应用，就需要从上到下都要改动
- 违反了**开闭原则（OCP）**：对扩展开放，对修改关闭
- 违反了**单一职责原则（SRP）**：中间层函数承担了本不该属于它的参数传递职责

---

## 四、公共上下文模式

当整个调用链上需要的额外依赖或配置项非常多样时，又不希望每次加入新的依赖都需要从头到尾加一遍，一个常见的解决方案是引入一个**上下文对象（Context）**，将代码执行过程中所需要的所有相关依赖项，全部放在这个上下文对象中。

如下图所示：

![multi-level-functional-with-context.svg](/tech/functional/multi-level-functional-with-context.svg)

### 上下文的优点

- 避免了参数层层传递的繁琐
- 将依赖集中管理，便于追踪

### 上下文的局限性

上下文的引入，**只是缓解了这个问题，而没有从根本上解决掉**，因为：

1. **上下文本身承载了过多的责任，边界不清**：一个Context对象可能包含数据库连接、配置项、用户身份、缓存实例等，违反了单一职责原则
2. **知识外泄与滥用**：对每个函数而言，上下文中的东西并不是全部需要，但上下文本身是完全暴露给所有函数的，容易造成：
   - 函数访问了它不应该知道的数据（信息泄露）
   - 函数修改了它不应该修改的状态（副作用扩散）
3. **隐式依赖**：虽然参数传递变少了，但依赖关系变得隐式，代码可读性下降

### 实践建议

如果必须使用上下文模式，建议：

- **按职责拆分上下文**：不要用一个巨大的Context，而是按领域拆分为`DbContext`、`ConfigContext`、`UserContext`等
- **只读上下文**：尽量让上下文不可变，或者提供只读视图
- **最小化暴露**：函数只接收它真正需要的上下文子集，而不是整个上下文

---

## 五、控制权反转（Inversion of Control）

### 5.1 核心洞察

每一个函数调用，其实包含了如下三个层面的细节信息：

1. **要不要做一件事（Decision）**：业务逻辑判断
2. **如何做一件事（How）**：具体的实现细节
3. **执行（Execution）**：实际触发副作用

在传统的程序中，这三件事情常常被放在一起：要么全做，要么全不做。

上文所述，函数式编程中所提倡的延迟副作用及无副作用的要求，本质上仅仅是对**何时执行**及**如何执行**提出了些要求。

**关键洞察**：如果我们能把"事情的执行权"出让给方法的调用方，自己依然保留"决定权"，其实就解决了这个问题。

### 5.2 控制权反转的实现

执行所需要的细节，也不再需要做决定的函数来关心，让函数本身的逻辑更加抽象与通用。其基本形式如下图所示：

![muti-level-functional-with-args.svg](/tech/functional/muti-level-functional-with-args.svg)

在这个方案中：

- **函数2依赖函数3**，但不再负责执行函数3
- **函数3的执行权，交给了上游的调用方**
- **函数2不负责传递执行结果，也不负责准备函数3执行时所需要的信息**

### 5.3 代码示例对比

**传统方式（紧耦合）**：

```python
def process_order(order):
    # 函数2：处理订单
    validated = validate_order(order)  # 直接调用下层函数
    result = save_to_db(validated)      # 直接执行副作用
    return result

def validate_order(order):
    # 函数3：验证订单
    if not order.get("items"):
        raise ValueError("Empty order")
    return order

def save_to_db(order):
    # 副作用：写入数据库
    db.execute("INSERT INTO orders ...", order)
    return order
```

**控制权反转方式（松耦合）**：

```python
from typing import Callable, TypeVar

T = TypeVar('T')
U = TypeVar('U')

# 函数2：处理订单，但不再直接调用下层函数
# 而是接收"如何验证"和"如何保存"作为参数
def process_order(
    order: dict,
    validate: Callable[[dict], dict],
    save: Callable[[dict], dict]
) -> dict:
    # 只做决定：要不要处理
    if not order:
        return None
    
    # 如何做，交给调用方提供的函数
    validated = validate(order)
    
    # 执行权也交给调用方
    return save(validated)

# 调用方掌握执行权
def main():
    order = {"items": ["book", "pen"]}
    
    # 调用方决定：用什么验证逻辑、用什么存储方式
    result = process_order(
        order=order,
        validate=validate_order,      # 注入验证逻辑
        save=lambda x: save_to_db(x, db_pool)  # 注入存储逻辑
    )
```

### 5.4 控制权反转的优势

| 优势 | 说明 |
|------|------|
| **可测试性** | 测试`process_order`时，可以传入Mock的`validate`和`save` |
| **可组合性** | 可以任意组合不同的验证策略和存储策略 |
| **可扩展性** | 新增验证规则或存储方式，无需修改`process_order` |
| **无副作用** | `process_order`本身不执行任何副作用 |
| **延迟执行** | 可以构建执行计划，在合适的时机统一执行 |

---

## 六、高级模式：Reader Monad 与依赖注入

### 6.1 Reader Monad 模式

在函数式编程中，有一种更优雅的方式来处理依赖传递——**Reader Monad**。它本质上是一个包装了"环境读取"逻辑的函数。

```python
from typing import Callable, TypeVar, Generic

T = TypeVar('T')
U = TypeVar('U')
E = TypeVar('E')  # 环境类型

class Reader(Generic[E, T]):
    """Reader Monad：从环境中读取依赖的函数包装器"""
    
    def __init__(self, run: Callable[[E], T]):
        self.run = run
    
    def map(self, f: Callable[[T], U]) -> 'Reader[E, U]':
        """映射：转换结果"""
        return Reader(lambda env: f(self.run(env)))
    
    def flat_map(self, f: Callable[[T], 'Reader[E, U]']) -> 'Reader[E, U]':
        """扁平映射：链式组合"""
        return Reader(lambda env: f(self.run(env)).run(env))
    
    @staticmethod
    def ask() -> 'Reader[E, E]':
        """获取环境本身"""
        return Reader(lambda env: env)
    
    @staticmethod
    def pure(value: T) -> 'Reader[E, T]':
        """包装纯值"""
        return Reader(lambda _: value)

# 使用示例
class AppConfig:
    def __init__(self, db_url: str, api_key: str):
        self.db_url = db_url
        self.api_key = api_key

# 创建依赖环境的函数
def get_db_url() -> Reader[AppConfig, str]:
    return Reader(lambda config: config.db_url)

def get_api_key() -> Reader[AppConfig, str]:
    return Reader(lambda config: config.api_key)

# 组合使用
def create_service() -> Reader[AppConfig, dict]:
    return get_db_url().flat_map(
        lambda db_url: get_api_key().map(
            lambda api_key: {"db": db_url, "key": api_key}
        )
    )

# 执行
config = AppConfig("postgresql://localhost", "secret123")
service = create_service().run(config)
print(service)  # {'db': 'postgresql://localhost', 'key': 'secret123'}
```

### 6.2 依赖注入容器

在工程实践中，更常见的是使用**依赖注入（Dependency Injection, DI）**容器来管理依赖关系。

```python
from typing import Dict, Type, Any
from dataclasses import dataclass

class DIContainer:
    """简易依赖注入容器"""
    
    def __init__(self):
        self._registrations: Dict[Type, Any] = {}
    
    def register(self, interface: Type, implementation: Any):
        """注册实现"""
        self._registrations[interface] = implementation
    
    def resolve(self, interface: Type) -> Any:
        """解析依赖"""
        if interface not in self._registrations:
            raise KeyError(f"No registration for {interface}")
        return self._registrations[interface]
    
    def inject(self, func: Callable) -> Callable:
        """装饰器：自动注入参数"""
        import inspect
        sig = inspect.signature(func)
        
        def wrapper(*args, **kwargs):
            bound = sig.bind_partial(*args, **kwargs)
            for param_name, param in sig.parameters.items():
                if param_name not in bound.arguments and param.annotation in self._registrations:
                    kwargs[param_name] = self.resolve(param.annotation)
            return func(*args, **kwargs)
        
        return wrapper

# 使用示例
from typing import Protocol

class IDatabase(Protocol):
    def query(self, sql: str) -> list: ...

class ICache(Protocol):
    def get(self, key: str) -> Any: ...

@dataclass
class PostgresDB:
    connection_string: str
    def query(self, sql: str) -> list:
        return []

@dataclass
class RedisCache:
    host: str
    def get(self, key: str) -> Any:
        return None

# 配置容器
container = DIContainer()
container.register(IDatabase, PostgresDB("postgresql://localhost"))
container.register(ICache, RedisCache("localhost"))

# 使用注入
@container.inject
def get_user(user_id: int, db: IDatabase, cache: ICache):
    # db和cache会自动注入
    cached = cache.get(f"user:{user_id}")
    if cached:
        return cached
    return db.query(f"SELECT * FROM users WHERE id = {user_id}")
```

---

## 七、函数式编程的核心原则总结

### 7.1 五大核心原则

| 原则 | 含义 | 实践方法 |
|------|------|----------|
| **纯函数** | 相同输入，相同输出，无副作用 | 将外部依赖转为参数，将副作用移至返回 |
| **不可变性** | 数据一旦创建，不可修改 | 使用拷贝/快照，而非原地修改 |
| **高阶函数** | 函数可以作为参数和返回值 | 使用`map`、`filter`、`reduce`等 |
| **函数组合** | 小函数组合成大功能 | 使用`compose`、`pipe`等组合子 |
| **延迟求值** | 只在需要时计算 | 使用生成器、惰性序列 |

### 7.2 代码重构检查清单

将非函数式代码重构为函数式风格时，按以下步骤检查：

- [ ] 所有外部依赖是否都显式声明为参数？
- [ ] 函数内部是否还有隐藏的副作用（打印日志、修改全局变量）？
- [ ] 返回值是否包含了所有需要的信息？
- [ ] 多层调用时，中间层是否只负责"决定"而非"执行"？
- [ ] 是否可以通过高阶函数进一步抽象通用逻辑？

---

## 八、不同语言的函数式化实践

### 8.1 Python

Python 虽然不是纯函数式语言，但提供了丰富的函数式工具：

```python
from functools import reduce, partial
from operator import add

# 函数组合
def compose(*functions):
    """从右到左组合函数"""
    def composed(x):
        result = x
        for f in reversed(functions):
            result = f(result)
        return result
    return composed

# 使用示例
def double(x): return x * 2
def increment(x): return x + 1

transform = compose(double, increment)
print(transform(3))  # (3 + 1) * 2 = 8

# 不可变数据结构
from collections import namedtuple
from typing import Tuple

Point = namedtuple('Point', ['x', 'y'])
p1 = Point(1, 2)
# p1.x = 3  # 错误！namedtuple不可变
p2 = Point(3, p1.y)  # 创建新的实例

# 延迟求值
def fibonacci():
    """无限斐波那契序列生成器"""
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
first_10 = [next(fib) for _ in range(10)]
print(first_10)  # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

### 8.2 TypeScript/JavaScript

```typescript
// 函数组合
const compose = <T>(...fns: Array<(x: T) => T>) => 
    (x: T) => fns.reduceRight((v, f) => f(v), x);

const pipe = <T>(...fns: Array<(x: T) => T>) => 
    (x: T) => fns.reduce((v, f) => f(v), x);

// 使用示例
const add1 = (x: number) => x + 1;
const double = (x: number) => x * 2;

const add1ThenDouble = pipe(add1, double);
console.log(add1ThenDouble(3)); // (3 + 1) * 2 = 8

// 不可变更新（使用展开运算符）
interface User {
    name: string;
    age: number;
}

const user: User = { name: "Alice", age: 30 };
const updatedUser = { ...user, age: 31 }; // 创建新对象，而非修改原对象

// 可选链与空值合并（函数式风格的安全访问）
const getUserCity = (user: any) => 
    user?.address?.city ?? "Unknown";
```

### 8.3 Java

Java 8+ 引入了 Stream API 和 Lambda 表达式，使函数式编程成为可能：

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class FunctionalJava {
    
    // 函数组合
    public static <T> Function<T, T> compose(Function<T, T> f, Function<T, T> g) {
        return x -> f.apply(g.apply(x));
    }
    
    // 使用示例
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        
        // Stream API：声明式数据处理
        List<Integer> result = numbers.stream()
            .filter(n -> n > 2)        // 过滤
            .map(n -> n * 2)           // 映射
            .collect(Collectors.toList()); // 收集
        
        System.out.println(result); // [6, 8, 10]
        
        // Optional：空值安全
        Optional<String> maybeName = Optional.of("Alice");
        String name = maybeName
            .map(String::toUpperCase)
            .orElse("UNKNOWN");
        
        // 不可变集合
        List<String> immutable = List.of("a", "b", "c");
        // immutable.add("d"); // 编译错误！
    }
}
```

### 8.4 C#

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class FunctionalCSharp
{
    // 高阶函数
    public static Func<T, TResult> Compose<T, TResult>(
        Func<T, TResult> f, 
        Func<T, T> g
    ) => x => f(g(x));
    
    public static void Main()
    {
        var numbers = new List<int> { 1, 2, 3, 4, 5 };
        
        // LINQ：声明式查询
        var result = numbers
            .Where(n => n > 2)
            .Select(n => n * 2)
            .ToList();
        
        Console.WriteLine(string.Join(", ", result)); // 6, 8, 10
        
        // 不可变记录（C# 9+）
        var person = new Person("Alice", 30);
        var olderPerson = person with { Age = 31 }; // 创建新记录
    }
    
    public record Person(string Name, int Age);
}
```

---

## 九、函数式编程与面向对象的关系

### 9.1 不是对立，而是互补

函数式编程（FP）和面向对象编程（OOP）并非对立关系，而是**互补的编程范式**：

| 场景 | 推荐范式 | 原因 |
|------|----------|------|
| 业务逻辑编排 | FP | 流程清晰，易于测试 |
| 数据转换管道 | FP | 声明式，无副作用 |
| 领域建模 | OOP | 封装状态，表达实体关系 |
| UI 组件 | OOP/混合 | 状态管理 + 事件处理 |
| 并发处理 | FP | 不可变性避免竞态条件 |

### 9.2 混合范式实践

现代软件开发的趋势是**多范式融合**：

```python
# 混合范式示例：领域对象 + 函数式处理
from dataclasses import dataclass
from typing import List

@dataclass(frozen=True)  # 不可变数据类
class OrderItem:
    product_id: str
    quantity: int
    unit_price: float
    
    def total(self) -> float:
        return self.quantity * self.unit_price

@dataclass(frozen=True)
class Order:
    order_id: str
    items: Tuple[OrderItem, ...]  # 不可变元组
    
    def total_amount(self) -> float:
        # 函数式：使用高阶函数
        return sum(item.total() for item in self.items)
    
    def add_item(self, item: OrderItem) -> "Order":
        # 函数式：返回新实例，不修改原实例
        return Order(
            order_id=self.order_id,
            items=self.items + (item,)
        )

# 使用
order = Order("ORD-001", ())
order = order.add_item(OrderItem("P001", 2, 100.0))
order = order.add_item(OrderItem("P002", 1, 50.0))

print(f"Total: {order.total_amount()}")  # Total: 250.0
```

---

## 十、常见误区与避坑指南

### 10.1 误区一：追求100%纯函数

**问题**：试图消除所有副作用，导致代码过度复杂。

**解决**：接受必要的副作用（I/O、数据库操作），但将其隔离在特定层（如Repository层、Service层）。

### 10.2 误区二：过度使用高阶函数

**问题**：代码中充斥着`map`、`filter`、`reduce`的嵌套，可读性反而下降。

**解决**：适度使用，复杂逻辑拆分为命名良好的中间函数。

### 10.3 误区三：忽视性能

**问题**：不可变性导致大量对象拷贝，内存占用高。

**解决**：
- 使用持久化数据结构（如Clojure的Persistent Vector）
- 在性能关键路径上，允许局部可变
- 使用流式处理（Stream/Lazy Sequence）避免中间集合

### 10.4 误区四：忽略异常处理

**问题**：纯函数难以处理错误场景。

**解决**：使用`Either`、`Option`/`Maybe`、`Result`类型来显式处理错误：

```python
from typing import Generic, TypeVar, Union

T = TypeVar('T')
E = TypeVar('E')

class Result(Generic[T, E]):
    """Result类型：显式处理成功/失败"""
    
    def __init__(self, ok: T = None, err: E = None):
        self._ok = ok
        self._err = err
    
    @property
    def is_ok(self) -> bool:
        return self._err is None
    
    @property
    def is_err(self) -> bool:
        return self._err is not None
    
    def map(self, f: Callable[[T], T]) -> 'Result[T, E]':
        if self.is_ok:
            return Result(ok=f(self._ok))
        return self
    
    def unwrap(self) -> T:
        if self.is_err:
            raise ValueError(f"Called unwrap on Err: {self._err}")
        return self._ok

# 使用
def divide(a: float, b: float) -> Result[float, str]:
    if b == 0:
        return Result(err="Division by zero")
    return Result(ok=a / b)

result = divide(10, 2)
if result.is_ok:
    print(f"Result: {result.unwrap()}")  # Result: 5.0
```

---

## 十一、实战案例：从命令式到声明式

### 11.1 场景：处理用户订单

**命令式风格**：

```python
def process_orders(orders):
    results = []
    for order in orders:
        if order.status == "pending":
            if order.amount > 100:
                order.discount = 0.1
                order.final_amount = order.amount * (1 - order.discount)
            else:
                order.final_amount = order.amount
            
            try:
                db.save(order)
                send_email(order.customer_email, "Order processed")
                results.append({"order_id": order.id, "status": "success"})
            except Exception as e:
                logger.error(f"Failed: {e}")
                results.append({"order_id": order.id, "status": "failed"})
    return results
```

**函数式风格**：

```python
from typing import List, Dict, Callable
from dataclasses import dataclass
from functools import reduce

@dataclass(frozen=True)
class Order:
    id: str
    status: str
    amount: float
    customer_email: str

@dataclass(frozen=True)
class ProcessedOrder:
    order_id: str
    final_amount: float
    discount: float

# 纯函数：计算折扣
def calculate_discount(order: Order) -> float:
    return 0.1 if order.amount > 100 else 0.0

# 纯函数：计算最终金额
def calculate_final_amount(order: Order) -> ProcessedOrder:
    discount = calculate_discount(order)
    return ProcessedOrder(
        order_id=order.id,
        final_amount=order.amount * (1 - discount),
        discount=discount
    )

# 纯函数：过滤待处理订单
def filter_pending(orders: List[Order]) -> List[Order]:
    return [o for o in orders if o.status == "pending"]

# 纯函数：构建处理结果
def build_result(processed: ProcessedOrder, success: bool) -> Dict:
    return {
        "order_id": processed.order_id,
        "status": "success" if success else "failed",
        "final_amount": processed.final_amount
    }

# 副作用隔离：保存订单
def save_order(order: ProcessedOrder, db: Callable) -> bool:
    try:
        db.save(order)
        return True
    except Exception:
        return False

# 副作用隔离：发送邮件
def notify_customer(email: str, order_id: str, send: Callable) -> None:
    send(email, f"Order {order_id} processed")

# 主流程：纯函数组合 + 副作用隔离
def process_orders(
    orders: List[Order],
    db: Callable,
    send_email: Callable
) -> List[Dict]:
    # 纯函数管道
    pending = filter_pending(orders)
    processed = list(map(calculate_final_amount, pending))
    
    # 副作用执行
    results = []
    for p in processed:
        success = save_order(p, db)
        if success:
            notify_customer(
                orders[0].customer_email,  # 简化示例
                p.order_id,
                send_email
            )
        results.append(build_result(p, success))
    
    return results
```

---

## 十二、总结

函数式编程不是银弹，但它提供了一套强大的工具和思想，帮助我们：

1. **写出可预测、可测试的代码**
2. **降低系统复杂度**，通过纯函数隔离副作用
3. **提高代码复用性**，通过高阶函数和函数组合
4. **更好地处理并发**，通过不可变性避免竞态条件

**关键实践路径**：

1. **从纯函数开始**：将函数的外部依赖显式化为参数
2. **隔离副作用**：将I/O、状态修改等副作用集中到特定层
3. **使用控制权反转**：让调用方决定"如何执行"，被调用方只负责"做什么"
4. **渐进式引入**：不必一次性重写，可以逐步将核心逻辑函数式化

> **记住**：函数式编程的终极目标不是消除所有副作用，而是**让副作用变得可见、可控、可测试**。

