---
title: "函数式编程规范（Kotlin）"
path: "tech/guidance/func-style"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:06.856Z"
---
# 函数式编程规范（Kotlin）

函数式编程（Functional Programming, FP）并非一种特殊的语法风格，而是一套区别于命令式编程的思维范式。它强调**无副作用的数据变换**、**不可变的数据结构**和**声明式的表达方式**。在 Kotlin 中，函数式编程与面向对象编程可以无缝混合使用——这让 Kotlin 成为学习与应用 FP 的理想语言。

本文将系统介绍函数式编程的核心概念，并以 Kotlin 代码展示从命令式到函数式的渐进式演变，探讨副作用延迟、数据结构设计、执行流程控制等实践话题，最后总结常见反模式与最佳实践。

## 核心概念

函数式编程的三大支柱是**不可变性**、**引用透明性**和**无副作用**。理解这三者，才能理解为什么函数式代码更容易测试、推理和并行化。

### 不可变性

不可变性（Immutability）指一个对象一旦被创建，就不再发生变化。对其所有"修改"操作都返回新对象，而非改变原对象。

**核心好处：**

| 优势 | 说明 | 实际收益 |
|------|------|---------|
| 线程安全 | 不可变对象可被任意线程共享，无需锁 | 高并发场景不需要同步开销 |
| 易于推理 | 对象状态不会在函数调用间意外变化 | 代码逻辑透明，调试简单 |
| 防止篡改 | 调用方无法有意或无意修改传入数据 | 接口契约更严格 |

不可变对象上的所有方法必须是无副作用的。对比以下两种定义：

```kotlin
// 可变对象（命令式风格）
class MutableStats {
    var lineCount: Int = 0
    var methodCount: Int = 0
    var classCount: Int = 0
}

// 不可变对象（函数式风格）
data class ImmutableStats(
    val lineCount: Int = 0,
    val methodCount: Int = 0,
    val classCount: Int = 0,
)
```

在 Kotlin 中，`data class` 天然支持不可变设计——所有字段用 `val` 声明，`copy()` 方法提供"修改"能力。

### 引用透明性

引用透明性（Referential Transparency）的含义是：一个表达式如果能被其计算结果值替换而不改变程序行为，则称该表达式是引用透明的。

> An expression is called referentially transparent if it can be replaced with its corresponding value (and vice-versa) without changing the program's behavior. — Wikipedia

**推论：** 无副作用 + 确定性。所谓"确定性"，指相同输入重复执行总是产生相同输出。下面以一个订单 ID 生成器为例：

```kotlin
// ❌ 非函数式：每次执行结果不同
fun createOrderID(): String {
    return "${LocalDate.now()}${UUID.randomUUID()}"
}
// 不能将 createOrderID() 替换为其返回值——每次执行结果都不同
```

```kotlin
// ✅ 函数式：相同参数总是产生相同结果
fun createOrderId(date: LocalDate, seed: String): String {
    return date.format(DateTimeFormatter.ISO_DATE) +
        UUID.nameUUIDFromBytes(seed.toByteArray(Charsets.UTF_8))
}
// createOrderId(date, seed) 可被具体返回值替换而不改变程序行为
```

引用透明性带来的可替换性，是编译器优化（记忆化、惰性求值、并行执行）的理论基础。当你的函数满足引用透明时，编译器可以安全地缓存结果、改变执行顺序或并行执行。

### 无副作用

副作用（Side Effect）是指除了返回值以外，对函数外部环境产生的任何可观测影响。

> A side effect is an operation that modifies some state variable value(s) outside its local environment, that is to say has an observable effect besides returning a value. — Wikipedia

**常见副作用种类：**

| 类型 | 示例 | 测试影响 |
|------|------|---------|
| 写数据库 | `repository.save(entity)` | 需要 mock 数据库 |
| 发送消息 | `messageBroker.publish(event)` | 需要 mock 消息队列 |
| 写文件 | `fileWriter.write(data)` | 需要 mock 文件系统 |
| 修改全局变量 | `counter++` | 执行顺序影响结果 |
| 修改线程局部存储 | `ThreadLocal.set(value)` | 并发测试困难 |

**边界情况：** 某些读操作也有副作用。例如读文件时操作系统会更新最后访问时间——但如果应用不在意该字段，可视为无副作用。

## 延迟副作用

在面向对象代码中，副作用通常与业务逻辑交织。而在函数式风格中，我们尽量将副作用**后置**到处理管道的末端。

### 为什么延迟副作用？

多数 Web 服务的请求处理流程如下：

![procedure.svg](/tech/procedure.svg)

传统风格中，每个步骤都可能产生副作用。而在函数式风格中，流程转变为：

![functional.svg](/tech/functional.svg)

核心思想：**先纯计算，再执行副作用。**

### 代码对比

以一个笔记服务为例，对比过程式与函数式的实现：

```kotlin
// ❌ 过程式：副作用穿插在业务逻辑中
class NoteService(
    private val noteRepo: NoteRepo,
    private val messageBroker: Channel,
) {
    fun handleRequest(notes: List<NoteDTO>): AddNoteResponse {
        val response = AddNoteResponse()
        for (note in notes) {
            processNote(note, response)
        }
        return response
    }

    private fun processNote(note: NoteDTO, response: AddNoteResponse) {
        val entity = noteRepo.save(note.toEntity())      // side effect
        messageBroker.publish(note.toEvent())             // side effect
        response.Ids.add(entity.id)                       // mutation
    }
}
```

问题：`processNote` 难以单独测试——需要 mock `noteRepo` 和 `messageBroker`。

```kotlin
// ✅ 函数式：副作用统一后置
class NoteService(
    private val noteRepo: NoteRepo,
    private val messageBroker: Channel,
) {
    fun handleRequest(notes: List<NoteDTO>): AddNoteResponse {
        val results = notes.map(this::processNote)
        // 副作用集中在一处统一执行
        results.map { it.entity }.forEach(noteRepo::save)
        results.map { it.event }.forEach(messageBroker::publish)
        return AddNoteResponse(results.map { it.entity.id })
    }

    // 纯函数：无副作用，只做数据变换
    fun processNote(note: NoteDTO): NoteProcessResult {
        return NoteProcessResult(note.toEntity(), note.toEvent())
    }

    internal data class NoteProcessResult(
        val entity: NoteEntity,
        val event: NoteEvent,
    )
}
```

**收益：** 业务逻辑 `processNote` 是纯函数，可独立测试。集成测试仅关注副作用部分。两者的边界清晰。

### 延迟副作用的副作用

延迟副作用也有代价：

| 代价 | 原因 | 缓解方式 |
|------|------|---------|
| 更多内存占用 | 所有中间结果需全量保留到处理结束 | 引入响应式/流式处理 |
| 失败回滚成本高 | 中间过程未持久化，失败需全部重做 | 检查点 + 事件溯源 |

> 这两个问题都可以通过引入响应式编程（如 Kotlin Flow、RxJava）来缓解，但响应式编程本身也会引入新的复杂性——学习曲线陡峭、调试困难。

## 函数定义：从命令式到函数式的渐进演变

以"计算字符串列表中所有字符的总长度"为例，展示不同风格：

### 命令式（过程式）

```kotlin
fun computeTotalSize(list: List<String>): Int {
    var count: Int = 0
    for (value in list) {
        count += value.length
    }
    return count
}
```

### 伪函数式（仅语法改变，本质仍是过程式）

```kotlin
fun computeTotalSize(list: List<String>): Int {
    var count: Int = 0
    list.forEach { value ->
        count += value.length
    }
    return count
}
```

> 使用 Lambda 不等于函数式。上述代码仍是命令式的：它有可变变量 `count`，`forEach` 只是"语法糖"。

### 真正的函数式风格

```kotlin
// 递归实现（纯函数式）
fun computeTotalSize(list: List<String>) = computeTotalSize(0, list)

private tailrec fun computeTotalSize(size: Int, list: List<String>): Int =
    if (list.isEmpty()) size
    else computeTotalSize(size + list.first().length, list.drop(1))

// 或：使用 fold（最推荐的函数式风格）
fun computeTotalSize(list: List<String>): Int {
    return list.fold(0) { acc, value -> acc + value.length }
}

// 或：组合 map + sum
fun computeTotalSize(list: List<String>) = list.map { it.length }.sum()

// 或：Kotlin 标准库便捷方法
fun computeTotalSize(list: List<String>) = list.sumBy { it.length }
```

> ![🔔](/_assets/svg/twemoji/1f514.svg) 使用函数不需要关心函数的内部实现细节。以上代码示例，在不考虑内部实现细节的情况下，单单从行为上讲，都可视为纯函数。

**四种函数式风格的对比：**

| 风格 | 适用场景 | 性能 | 可读性 |
|------|---------|------|--------|
| 递归+tailrec | 数据结构嵌套遍历 | ✅ 尾递归优化后与循环等价 | 中（需熟悉递归） |
| fold | 列表聚合计算 | ✅ O(n) | 高（经典 FP 风格） |
| map + sum | 简单映射后求和 | ✅ O(n) | 高（语义清晰） |
| sumBy | 单字段求和 | ✅ O(n) | 最高（标准库方法） |

## 不可变数据结构设计

在命令式编程中，我们习惯定义可变数据结构。在函数式风格下，应倾向使用不可变数据结构。

以一个代码静态分析统计器为例，对比四种定义方式：

### 1. 过程式：直接暴露可变成员

```kotlin
class CodeStatistics {
    var lineCount: Int = 0
    var methodCount: Int = 0
    var classCount: Int = 0
}
```

**问题：** 任何外部代码都可以随意修改内部状态，无法保证数据一致性。

### 2. 对象式：封装在预定义操作中

```kotlin
class CodeStatistics {
    private var lineCount: Int = 0

    fun addLineCount(count: Int) {
        lineCount = count + lineCount
    }

    fun getLineCount(): Int {
        return lineCount
    }
}
```

**优点：** 封装了修改操作。**缺点：** 仍然有内部可变状态。

### 3. 函数式：纯不可变数据类

```kotlin
data class CodeStatistics(
    val lineCount: Int = 0,
    val methodCount: Int = 0,
    val classCount: Int = 0,
)
```

**特点：** 所有字段都是 `val`，对象创建后不可改变。要产生新值只能通过 `copy()`。

### 4. 函数式领域模型：行为与数据绑定

```kotlin
data class CodeStatistics(
    val lineCount: Int = 0,
    val methodCount: Int = 0,
    val classCount: Int = 0,
) {
    fun withExtraLine(count: Int): CodeStatistics {
        return copy(lineCount = lineCount + count)
    }
}
```

**特点：** 数据不可变，但通过 `copy()` 方法创建新的修改副本。行为方法与数据绑定在一起，避免贫血模型。

**实战建议：** 在 Kotlin 项目中，优先使用 `data class` + `val` + `copy()`。只有在高频修改的热点代码中才考虑可变对象（如 Android Compose 的 `mutableStateOf`）。

## 执行过程的函数式控制

在函数式编程中，执行流程不再仅仅由函数调用顺序控制，还可以通过参数和返回值来控制。

### 四种控制模式

以数据存储后发送审计消息为例：

#### 模式一：顺序式（过程式）

```kotlin
@PostMapping("/note/new")
fun saveNote(note: NoteEntity): UUID {
    repo.save(note)
    return note.id!!
}

class NoteRepo(
    private val messenger: Messenger
) {
    fun save(entity: NoteEntity): NoteEntity {
        saveAndFlush(entity)
        val auditEvent = entity.toAuditEvent()
        messenger.send(auditEvent)         // 隐式依赖
        return entity
    }
}
```

问题：`NoteRepo` 对 `Messenger` 的依赖是隐式的，`save` 方法内部决定发送消息。

#### 模式二：显式依赖

```kotlin
class NoteRepo {
    fun save(messenger: Messenger, entity: NoteEntity): NoteEntity {
        saveAndFlush(entity)
        val auditEvent = entity.toAuditEvent()
        messenger.send(auditEvent)
        return entity
    }
}
```

改进：依赖显式化，`save` 方法签名清楚表达需要 `Messenger`。

#### 模式三：反转执行权（延迟执行）

```kotlin
class NoteRepo {
    fun save(entity: NoteEntity): (Messenger) -> NoteEntity {
        saveAndFlush(entity)
        val auditEvent = entity.toAuditEvent()
        return { it.send(auditEvent) }    // 返回函数而非执行结果
    }
}
```

改进：`save` 不再直接执行副作用，而是返回一个"待执行的函数"。调用方可以决定何时以及是否执行。

#### 模式四：反转决定权

```kotlin
class NoteRepo {
    fun <U> save(entity: NoteEntity, callback: (AuditEvent) -> U): U {
        saveAndFlush(entity)
        val auditEvent = entity.toAuditEvent()
        return callback(auditEvent)       // 调用方决定如何处理
    }
}
```

改进：连是否需要发送消息的决定权也出让给调用方。`NoteRepo` 彻底摆脱了对 `Messenger` 的依赖。

**四种模式的适用场景：**

| 模式 | 解耦程度 | 适用场景 |
|------|---------|---------|
| 顺序式 | 低 | 简单的 CRUD 操作 |
| 显式依赖 | 中 | 需要明确依赖关系的场景 |
| 反转执行权 | 高 | 需要延迟执行、批处理的场景 |
| 反转决定权 | 最高 | 需要高度灵活性的框架代码 |

## 反模式：强行表达式化

> YAGNI（You Aren't Gonna Need It）——不要为了"看起来函数式"而引入不必要的复杂度。

### ❌ 反例：为函数式而函数式

```kotlin
repo.save(entity).also { savedRows ->
    when (savedRows) {
        0 -> logger.error("Failed to save entity: $entity")
    }
}
```

问题：使用 `also` + `when` 仅仅为了减少一行代码，反而降低了可读性。

### ✅ 正确做法：可读性优先

```kotlin
if (repo.save(entity) == 0) {
    logger.error("Failed to save entity: $entity")
}
```

或：

```kotlin
val savedRows = repo.save(entity)
if (savedRows == 0) {
    logger.error("Failed to save entity: $entity")
}
```

**核心原则：** 函数式编程的目的是让代码更易于理解和维护。如果某种函数式写法降低了可读性却没有带来对应的收益，就应该放弃它。

## Kotlin 函数式特性速查

Kotlin 为函数式编程提供了丰富的语言特性，下面依次介绍。

### 高阶函数

以函数为参数或返回值的函数：

```kotlin
fun <T, R> List<T>.transform(transform: (T) -> R): List<R> {
    val result = mutableListOf<R>()
    for (item in this) {
        result.add(transform(item))
    }
    return result
}

// 使用
val lengths = listOf("apple", "banana").transform { it.length }
```

### 扩展函数（Extension Functions）

Kotlin 的扩展函数可以为已有类型添加方法，是实现函数式链式调用的基础：

```kotlin
fun String.isEmail(): Boolean = this.contains("@")

// 配合标准库函数链式使用
val emails = listOf("a@b.com", "bad")
    .filter { it.isEmail() }
    .map { it.lowercase() }
```

### 不可变集合优先

Kotlin 标准库区分可变和不可变集合：

| 不可变 | 可变 | 说明 |
|--------|------|------|
| `listOf()` | `mutableListOf()` | 不可变列表 |
| `setOf()` | `mutableSetOf()` | 不可变集合 |
| `mapOf()` | `mutableMapOf()` | 不可变映射 |

**建议：** 默认使用不可变版本（`listOf`、`setOf`、`mapOf`），仅在性能敏感的内循环中使用可变集合。

### 标准库常用函数式操作

```kotlin
val nums = listOf(1, 2, 3, 4, 5, 6)

// 过滤
nums.filter { it % 2 == 0 }        // [2, 4, 6]

// 映射
nums.map { it * 2 }                // [2, 4, 6, 8, 10, 12]

// 扁平化
val nested = listOf(listOf(1,2), listOf(3,4))
nested.flatten()                   // [1, 2, 3, 4]

// 折叠（左折叠）
nums.fold(0) { acc, i -> acc + i } // 21

// 分组
nums.groupBy { it % 3 }            // {1=[1,4], 2=[2,5], 0=[3,6]}

// 关联
nums.associateWith { it * it }     // {1=1, 2=4, 3=9, ...}
```

## 何时使用函数式编程？

并非所有场景都适合函数式编程。以下是实用指南：

| 场景 | 推荐风格 | 原因 |
|------|---------|------|
| 数据管道/ETL | 函数式 | 数据流清晰，易于测试 |
| 并发/并行计算 | 函数式 | 不可变数据天然线程安全 |
| 简单 CRUD | 过程式即可 | 过度抽象增加复杂度 |
| 性能热点 | 过程式 | 可变对象分配更少 |
| 复杂业务逻辑 | 混合 | 核心逻辑用 FP，IO 边界用 OOP |

**团队采用策略：**
1. 先从不可变数据类开始（`data class` + `val`）
2. 在简单数据管道中使用 `map`/`filter`/`fold`
3. 逐步引入副作用延迟模式
4. 最后在高并发模块全面应用 FP 风格

## 参考

- [Wikipedia: Immutable Object](https://en.wikipedia.org/wiki/Immutable_object)
- [Wikipedia: Side Effect (Computer Science)](https://en.wikipedia.org/wiki/Side_effect_(computer_science))
- [Kotlin 官方文档：高阶函数与 Lambda](https://kotlinlang.org/docs/lambdas.html)
- [Kotlin 官方文档：集合操作](https://kotlinlang.org/docs/collection-operations.html)
- 《Functional Programming in Kotlin》— Marco Vermeulen, Rúnar Bjarnason, Paul Chiusano

