---
title: "IntelliJ IDEA 完全使用指南"
path: "tech/man/intellij"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:12.697Z"
---
# IntelliJ IDEA 完全使用指南

IntelliJ IDEA 是 JetBrains 公司开发的 Java 集成开发环境，被公认为业界最优秀的 Java IDE 之一。本指南涵盖从基础操作到高级技巧的全面内容，帮助开发者充分发挥这款强大工具的潜力。

## 目录

1. [IDE 基础架构与核心概念](#1-ide-基础架构与核心概念)
2. [项目与模块管理](#2-项目与模块管理)
3. [编辑器核心操作](#3-编辑器核心操作)
4. [代码导航与搜索](#4-代码导航与搜索)
5. [代码重构利器](#5-代码重构利器)
6. [调试技术深度解析](#6-调试技术深度解析)
7. [版本控制集成](#7-版本控制集成)
8. [构建工具与运行配置](#8-构建工具与运行配置)
9. [代码质量与检查](#9-代码质量与检查)
10. [插件生态系统](#10-插件生态系统)
11. [性能优化与调优](#11-性能优化与调优)
12. [快捷键速查表](#12-快捷键速查表)

---

## 1. IDE 基础架构与核心概念

### 1.1 IntelliJ 平台架构

IntelliJ IDEA 基于 IntelliJ Platform 构建，这是一个模块化的 IDE 框架。理解其架构有助于更好地利用 IDE 的功能：

**核心组件层次：**

```
┌─────────────────────────────────────────┐
│           用户界面层 (UI Layer)          │
│    - 编辑器、工具窗口、对话框、菜单        │
├─────────────────────────────────────────┤
│          语言支持层 (Language Support)    │
│    - PSI (Program Structure Interface)  │
│    - 语法高亮、代码分析、重构引擎         │
├─────────────────────────────────────────┤
│          项目模型层 (Project Model)       │
│    - 模块系统、依赖管理、构建配置         │
├─────────────────────────────────────────┤
│          基础设施层 (Infrastructure)      │
│    - VCS 集成、数据库工具、应用服务器      │
├─────────────────────────────────────────┤
│          平台核心层 (Platform Core)       │
│    - 组件容器、消息总线、持久化存储        │
└─────────────────────────────────────────┘
```

**PSI (Program Structure Interface)** 是 IntelliJ 最独特的技术之一。它将源代码解析为树形结构，使得 IDE 能够深入理解代码语义，而不仅仅是文本处理。PSI 树包含：

- **Lexer 层**：将源代码拆分为 Token 流
- **Parser 层**：将 Token 构建为语法树 (AST)
- **语义层**：添加类型信息、引用解析等语义数据

### 1.2 项目结构核心概念

**Project（项目）**
项目是 IDEA 中的顶级组织单位，对应磁盘上的一个目录。项目包含：
- 源代码文件
- 库依赖
- 构建配置
- IDE 特定的设置（`.idea` 目录）

**Module（模块）**
模块是项目的逻辑分区，具有独立的依赖和设置。一个项目可包含多个模块：
- 多模块 Maven/Gradle 项目
- 前后端分离项目（Java + JavaScript）
- 微服务架构项目

**Content Root（内容根）**
标记源代码、测试代码、资源文件存放位置的目录。每个模块至少有一个内容根，可配置多个：
- **Sources**：生产代码根目录
- **Tests**：测试代码根目录
- **Resources**：资源文件根目录
- **Test Resources**：测试资源根目录
- **Excluded**：排除的目录（如 `target/`、`node_modules/`）

### 1.3 配置文件体系

IntelliJ IDEA 的配置分为多个层次：

| 配置级别 | 存储位置 | 作用范围 | 版本控制 |
|---------|---------|---------|---------|
| IDE 默认 | 安装目录 | 所有项目 | 否 |
| 全局设置 | `~/.config/JetBrains/` | 所有项目 | 否 |
| 项目设置 | `.idea/` 目录 | 当前项目 | 是（建议） |
| 运行配置 | `.idea/runConfigurations/` | 当前项目 | 是（建议） |

**关键配置文件：**

```
.idea/
├── .gitignore              # 忽略部分 IDE 生成的文件
├── misc.xml               # JDK 设置、项目语言级别
├── modules.xml            # 模块列表
├── vcs.xml                # 版本控制配置
├── compiler.xml           # 编译器设置
├── encodings.xml          # 文件编码设置
├── runConfigurations/     # 运行/调试配置
│   ├── Application_main.xml
│   └── SpringBoot_App.xml
└── inspectionProfiles/    # 代码检查配置
    └── Project_Default.xml
```

**版本控制建议：**
- ✅ 提交：`misc.xml`、`modules.xml`、`vcs.xml`、运行配置
- ❌ 忽略：`workspace.xml`、`tasks.xml`、`usage.statistics.xml`

---

## 2. 项目与模块管理

### 2.1 项目创建向导

IntelliJ IDEA 提供多种项目创建方式：

**New Project（新建项目）**
适用于从零开始创建项目，支持：
- Java/Kotlin 项目（Maven/Gradle）
- Spring Initializr 集成
- Java EE / Jakarta EE 项目
- Android 项目
- Empty Project（空项目，后续手动配置）

**Open（打开现有项目）**
识别项目类型并自动配置：
- 检测 `pom.xml` → Maven 项目
- 检测 `build.gradle` → Gradle 项目
- 检测 `.idea/` 目录 → IDEA 项目
- 检测 Eclipse `.project` → 可导入

**Get from VCS（从版本控制获取）**
支持 Git、SVN、Mercurial 等，自动克隆并打开项目。

### 2.2 模块配置详解

**创建新模块：**
```
File → New → Module...
```

**模块设置关键选项：**

1. **Sources（源代码）**
   - 标记源代码根目录（蓝色图标）
   - 标记测试代码根目录（绿色图标）
   - 配置包前缀（Package Prefix）

2. **Paths（路径）**
   - 编译输出路径（默认继承项目设置）
   - 排除目录（Excluded）

3. **Dependencies（依赖）**
   - Module SDK：模块使用的 JDK
   - 模块依赖：依赖其他模块
   - 库依赖：JAR 文件、Maven/Gradle 依赖
   - 依赖范围：Compile、Test、Provided、Runtime

**依赖顺序与导出：**
- 依赖列表顺序影响类加载优先级
- "Export" 选项控制依赖是否传递给依赖本模块的其他模块

### 2.3 多模块项目实战

**典型微服务项目结构：**

```
my-microservices/
├── .idea/
├── pom.xml                    # 父 POM（聚合项目）
├── common-module/             # 公共模块
│   ├── pom.xml
│   └── src/
├── user-service/              # 用户服务
│   ├── pom.xml
│   └── src/
├── order-service/             # 订单服务
│   ├── pom.xml
│   └── src/
└── api-gateway/               # API 网关
    ├── pom.xml
    └── src/
```

**配置步骤：**

1. **创建父项目**（Packaging: pom）
2. **添加子模块**：`File → New → Module`，选择父项目
3. **配置模块依赖**：在 `user-service` 中添加对 `common-module` 的依赖
4. **设置聚合构建**：父 POM 中配置 `<modules>`

**模块间依赖关系可视化：**
```
右键项目 → Diagrams → Show Module Dependencies
```

### 2.4 库管理

**添加 JAR 库：**

1. **项目级库**（Project Library）
   ```
   File → Project Structure → Libraries → + → Java
   ```
   - 库文件存储在项目目录，可版本控制
   - 适用于项目特定的第三方库

2. **全局库**（Global Library）
   ```
   File → Project Structure → Global Libraries
   ```
   - 跨项目共享
   - 适用于常用 SDK（如 JDBC 驱动）

3. **Maven/Gradle 依赖**
   - 自动同步，无需手动管理 JAR
   - 支持依赖树查看：`Maven 工具窗口 → Show Dependencies`

**依赖冲突解决：**
```
Maven 工具窗口 → 右键依赖 → Exclude
```

---

## 3. 编辑器核心操作

### 3.1 编辑器界面解剖

IntelliJ IDEA 的编辑器不仅仅是文本输入区域，它是一个智能代码理解环境：

**编辑器区域组成：**

```
┌─────────────────────────────────────────────┐
│  面包屑导航 (Breadcrumbs)                    │
├─────────────┬───────────────────────────────┤
│             │                               │
│  装订线区    │      编辑区域                 │
│  (Gutter)   │    (Editor Area)              │
│             │                               │
│  • 行号      │                               │
│  • 断点标记  │                               │
│  • 书签标记  │                               │
│  • 代码折叠  │                               │
│  • 变更标记  │                               │
│             │                               │
├─────────────┴───────────────────────────────┤
│  状态栏 (Status Bar)                         │
└─────────────────────────────────────────────┘
```

**面包屑导航 (Breadcrumbs)**
显示当前光标位置的类/方法层级，支持：
- 快速跳转到父级元素
- 查看方法调用链
- 切换显示模式（`Settings → Editor → Breadcrumbs`）

**装订线区 (Gutter)**
- **行号**：点击设置断点
- **折叠标记**：`+` / `-` 展开/折叠代码块
- **变更标记**：绿色（新增）、蓝色（修改）、红色（删除）
- **书签标记**：`F11` 添加，`Ctrl+F11` 带编号

### 3.2 智能代码补全

IntelliJ IDEA 提供三层代码补全机制：

**1. 基础补全 (Basic Completion)**
快捷键：`Ctrl+Space`
- 基于语法和上下文的符号补全
- 类名、方法名、变量名建议
- 关键字补全

**2. 智能补全 (Smart Completion)**
快捷键：`Ctrl+Shift+Space`
- 基于类型推断的上下文感知补全
- 只显示类型兼容的建议
- 链式调用智能提示

**3. 语句补全 (Statement Completion)**
快捷键：`Ctrl+Shift+Enter`
- 自动补全语句结构
- 添加缺失的分号、括号
- 智能跳转（如补全方法体后跳转到其中）

**高级补全技巧：**

**后缀补全 (Postfix Completion)**
输入表达式后追加后缀，按 `Tab` 转换：

| 后缀 | 示例输入 | 转换结果 |
|-----|---------|---------|
| `.var` | `new ArrayList<>().var` | `List<> list = new ArrayList<>();` |
| `.if` | `obj != null.if` | `if (obj != null) { ... }` |
| `.for` | `items.for` | `for (Item item : items) { ... }` |
| `.fori` | `items.fori` | `for (int i = 0; i < items.size(); i++)` |
| `.sout` | `"result: " + value.sout` | `System.out.println("result: " + value);` |
| `.return` | `calculate().return` | `return calculate();` |
| `.try` | ` riskyOperation().try` | `try { riskyOperation(); } catch(...) { ... }` |
| `.cast` | `object.cast` | `(TargetType) object` |
| `.nn` | `obj.nn` | `if (obj != null) { ... }` |
| `.null` | `obj.null` | `if (obj == null) { ... }` |

**模板补全 (Live Templates)**
预定义代码片段，输入缩写后按 `Tab` 展开：

| 缩写 | 描述 | 展开结果 |
|-----|------|---------|
| `psvm` / `main` | 主方法 | `public static void main(String[] args) { ... }` |
| `sout` | 标准输出 | `System.out.println();` |
| `soutv` | 输出变量 | `System.out.println("var = " + var);` |
| `soutm` | 输出方法名 | `System.out.println("ClassName.methodName");` |
| `iter` | 增强 for 循环 | `for (Object o : collection) { ... }` |
| `itco` | 带计数器迭代 | `for (int i = 0; i < collection.size(); i++) { ... }` |
| `ifn` | 空值检查 | `if (var == null) { ... }` |
| `inn` | 非空检查 | `if (var != null) { ... }` |
| `psfi` | 静态 final | `public static final int` |
| `thr` | 抛出异常 | `throw new` |

自定义模板：`Settings → Editor → Live Templates`

### 3.3 代码生成

**Alt+Insert (Generate)**
快速生成常用代码结构：

- **Constructor**：构造函数（可选择字段）
- **Getter/Setter**：访问器方法
- **equals() and hashCode()**：基于字段生成
- **toString()**：字符串表示
- **Override Methods**：重写父类方法
- **Delegate Methods**：委托方法
- **Test Method**：测试方法（在测试类中）
- **Copyright**：版权头

**智能生成示例：**

生成 Builder 模式：
```java
// 在类中按 Alt+Insert → Builder
public class User {
    private String name;
    private int age;
    
    // 自动生成：
    public static Builder builder() { return new Builder(); }
    
    public static class Builder {
        private User target = new User();
        
        public Builder name(String name) {
            target.name = name;
            return this;
        }
        
        public Builder age(int age) {
            target.age = age;
            return this;
        }
        
        public User build() { return target; }
    }
}
```

### 3.4 代码编辑技巧

**列选择模式 (Column Selection)**
- 快捷键：`Alt+Shift+Insert` 切换
- 或：按住 `Alt` 拖动鼠标
- 用途：批量编辑对齐的文本（如多行同时添加前缀）

**多光标编辑**
- `Alt+Click`：在点击位置添加光标
- `Alt+Shift+Click`：拖出矩形选择区域
- `Ctrl+Shift+Alt+J`：选中所有匹配的内容（批量编辑）
- 双击单词 + `Alt+J`：逐个选中相同单词

**代码折叠**
- `Ctrl+NumPad+` / `Ctrl+=`：展开当前区域
- `Ctrl+NumPad-` / `Ctrl+-`：折叠当前区域
- `Ctrl+Shift+NumPad+`：全部展开
- `Ctrl+Shift+NumPad-`：全部折叠
- `Ctrl+Alt+T`：折叠代码块（ surrounds with...）

**意图动作 (Intentions)**
黄色灯泡图标，按 `Alt+Enter`：
- 导入类
- 创建方法/类
- 简化表达式
- 转换代码结构
- 添加注解

---

## 4. 代码导航与搜索

### 4.1 基础导航

**Go to Class（跳转到类）**
- 快捷键：`Ctrl+N`
- 支持驼峰命名匹配（如输入 `FBV` 匹配 `FooBarView`）
- 输入 `/` 跳转到内部类

**Go to File（跳转到文件）**
- 快捷键：`Ctrl+Shift+N`
- 查找任意文件（包括非 Java 文件）
- 支持目录前缀（如 `resources/config.xml`）

**Go to Symbol（跳转到符号）**
- 快捷键：`Ctrl+Shift+Alt+N`
- 查找方法、字段、变量等符号
- 跨项目搜索

**Recent Files（最近文件）**
- 快捷键：`Ctrl+E`
- 显示最近访问的文件列表
- 再次按 `Ctrl+E` 显示最近编辑的文件

### 4.2 代码结构导航

**Structure 工具窗口**
- 快捷键：`Alt+7`
- 显示当前文件的类结构
- 快速跳转到方法/字段
- 支持排序和筛选

**Navigate to Declaration（跳转到声明）**
- 快捷键：`Ctrl+B` 或 `Ctrl+Click`
- 跳转到变量定义、方法声明、类定义

**Navigate to Implementation（跳转到实现）**
- 快捷键：`Ctrl+Alt+B`
- 对于接口方法，跳转到实现类
- 对于抽象方法，跳转到具体实现

**Navigate to Type Declaration（跳转到类型声明）**
- 快捷键：`Ctrl+Shift+B`
- 跳转到变量类型的类定义

**Navigate to Super Method（跳转到父类方法）**
- 快捷键：`Ctrl+U`
- 跳转到当前方法在父类/接口中的定义

### 4.3 调用与继承关系

**Find Usages（查找使用）**
- 快捷键：`Alt+F7`
- 查找符号的所有使用位置
- 结果在 Find 工具窗口显示
- 支持筛选（阅读、写入、继承等）

**Highlight Usages in File（高亮使用）**
- 快捷键：`Ctrl+Shift+F7`
- 在当前文件中高亮所有使用
- `F3` / `Shift+F3` 在匹配项间跳转

**Call Hierarchy（调用层次）**
- 快捷键：`Ctrl+Alt+H`
- 显示方法的调用链
- 双向查看：谁调用了我 / 我调用了谁

**Type Hierarchy（类型层次）**
- 快捷键：`Ctrl+H`
- 显示类的继承关系
- 支持接口实现查看

### 4.4 搜索与替换

**Find in Path（全局搜索）**
- 快捷键：`Ctrl+Shift+F`
- 在项目范围内搜索文本
- 支持正则表达式
- 文件掩码筛选（如 `*.java`）

**Replace in Path（全局替换）**
- 快捷键：`Ctrl+Shift+R`
- 批量替换文本
- 预览变更

**Search Everywhere（随处搜索）**
- 快捷键：双击 `Shift`
- 搜索所有内容：类、文件、符号、动作、设置
- 最快速的入口

---

## 5. 代码重构利器

### 5.1 重构基础

重构是 IntelliJ IDEA 的核心优势。所有重构都保证语义正确性，自动处理关联变更。

**重构菜单**
- 快捷键：`Ctrl+Alt+Shift+T`（Refactor This）
- 或：`右键 → Refactor`

### 5.2 常用重构操作

**Rename（重命名）**
- 快捷键：`Shift+F6`
- 重命名变量、方法、类、包
- 自动更新所有引用
- 可预览变更

**Change Signature（修改签名）**
- 快捷键：`Ctrl+F6`
- 修改方法参数（添加、删除、重排序）
- 修改返回值类型
- 传播变更到实现类和调用者

**Extract Method（提取方法）**
- 快捷键：`Ctrl+Alt+M`
- 将选中代码提取为新方法
- 自动分析参数和返回值
- 检测重复代码并建议替换

**Extract Variable（提取变量）**
- 快捷键：`Ctrl+Alt+V`
- 将表达式提取为局部变量
- 替换所有出现或仅当前位置

**Extract Field（提取字段）**
- 快捷键：`Ctrl+Alt+F`
- 将表达式提取为类字段
- 选择初始化位置（构造函数、字段声明等）

**Extract Constant（提取常量）**
- 快捷键：`Ctrl+Alt+C`
- 将字面量提取为静态常量

**Extract Parameter（提取参数）**
- 快捷键：`Ctrl+Alt+P`
- 将表达式提取为方法参数
- 传播到所有调用者

### 5.3 高级重构

**Inline（内联）**
- 快捷键：`Ctrl+Alt+N`
- 将方法、变量、常量内联到使用处
- 反向操作：取消提取

**Move（移动）**
- 快捷键：`F6`
- 移动类到另一个包
- 移动静态方法/字段到另一个类
- 移动内部类为顶级类
- 自动更新所有引用

**Pull Members Up（成员上移）**
- 将子类成员移动到父类
- 快捷键：`Ctrl+Alt+U`

**Push Members Down（成员下移）**
- 将父类成员移动到子类
- 快捷键：`Ctrl+Alt+D`

**Safe Delete（安全删除）**
- 快捷键：`Alt+Delete`
- 删除前检查所有使用
- 发现使用则提示处理

**Type Migration（类型迁移）**
- 快捷键：`Ctrl+Shift+F6`
- 批量修改变量/方法/字段的类型
- 传播到所有相关代码

---

## 6. 调试技术深度解析

### 6.1 调试基础

**启动调试**
- 快捷键：`Shift+F9`
- 或点击工具栏的 Debug 按钮（带虫子的绿色箭头）

**断点类型**

1. **行断点（Line Breakpoint）**
   - 点击装订线设置
   - 程序执行到该行时暂停

2. **条件断点（Conditional Breakpoint）**
   - 右键断点设置条件
   - 如：`i > 100 && user != null`
   - 仅条件为真时暂停

3. **异常断点（Exception Breakpoint）**
   - `Run → View Breakpoints → + → Java Exception Breakpoints`
   - 捕获特定类型的异常
   - 可设置 On caught / On uncaught

4. **方法断点（Method Breakpoint）**
   - 在方法签名处设置
   - 进入/退出方法时暂停
   - 性能开销较大，谨慎使用

5. **字段观察点（Field Watchpoint）**
   - 在字段声明处设置
   - 字段被读取或修改时暂停

### 6.2 调试操作

**单步执行**
- `F8` (Step Over)：执行当前行，不进入方法
- `F7` (Step Into)：进入方法内部
- `Shift+F8` (Step Out)：执行到方法返回
- `Alt+F9` (Run to Cursor)：执行到光标位置

**断点管理**
- `Ctrl+F8`：切换行断点
- `Ctrl+Shift+F8`：查看所有断点
- `Mute Breakpoints`：临时禁用所有断点

**变量查看**
- **Variables 窗口**：显示当前作用域变量
- **Watches**：添加表达式监控
- **Inline Debugger**：在编辑器中直接显示变量值

**表达式求值**
- 快捷键：`Alt+F8`
- 在断点处执行任意表达式
- 查看结果或修改变量

### 6.3 高级调试技巧

**Stream 调试（Java 8+）**
```java
list.stream()
    .filter(x -> x > 10)      // 点击这里的 trace 图标
    .map(x -> x * 2)
    .collect(Collectors.toList());
```
- 点击 Stream 操作旁的 "Trace Current Stream Chain" 图标
- 可视化展示每个操作的输入输出

**异步堆栈跟踪**
- 自动关联异步操作的调用链
- 适用于 CompletableFuture、RxJava 等

**Memory View（内存视图）**
- 查看对象数量和内存占用
- 识别内存泄漏嫌疑对象

**Force Return（强制返回）**
- 在方法中强制返回指定值
- 跳过剩余代码执行

**Throw Exception（抛出异常）**
- 在任意位置抛出指定异常
- 测试异常处理逻辑

---

## 7. 版本控制集成

### 7.1 Git 集成

IntelliJ IDEA 提供深度 Git 集成，几乎不需要命令行。

**版本控制工具窗口**
- 快捷键：`Alt+9`
- 显示：Local Changes、Log、Console

**提交变更**
- 快捷键：`Ctrl+K`
- 选择要提交的文件
- 编写提交信息
- 选择提交方式：
  - Commit：仅提交到本地
  - Commit and Push：提交并推送

**分支操作**
- 右下角分支图标：查看/切换分支
- `Ctrl+Shift+``：分支操作菜单
- 新建分支、合并、变基、 cherry-pick

**查看历史**
- `VCS → Git → Show History`
- 查看文件/行的变更历史
- 对比任意两个版本

**冲突解决**
- 可视化三路合并工具
- 显示：本地版本、远程版本、合并结果
- 点击箭头选择要保留的变更

### 7.2 代码审查工具

**Annotate（追溯）**
- 快捷键：`右键装订线 → Annotate`
- 显示每行代码的最后修改者和时间

**Compare with...（对比）**
- `Ctrl+D`：对比选中文件与编辑器内容
- `Ctrl+Shift+D`：对比任意两个文件

**Shelve Changes（搁置变更）**
- 临时保存未提交的变更
- 切换分支前自动提示
- 之后可恢复（Unshelve）

### 7.3 其他 VCS 支持

除 Git 外，还支持：
- SVN（Subversion）
- Mercurial
- Perforce
- CVS

---

## 8. 构建工具与运行配置

### 8.1 Maven 集成

**Maven 工具窗口**
- 快捷键：`View → Tool Windows → Maven`
- 显示生命周期、插件、依赖

**生命周期执行**
- 双击生命周期阶段：clean、compile、test、package
- 自动执行前置阶段

**依赖管理**
- 查看依赖树
- 自动下载源码和文档
- 冲突检测与排除

**Maven 设置**
- `Settings → Build → Build Tools → Maven`
- 配置本地仓库路径
- 设置 Maven 版本

### 8.2 Gradle 集成

**Gradle 工具窗口**
- 类似 Maven 工具窗口
- 显示任务、依赖

**Gradle 配置**
- `Settings → Build → Build Tools → Gradle`
- 选择 Gradle 版本（Wrapper/Local）
- 配置 JVM 参数

**任务执行**
- 双击任务运行
- 支持持续构建（`--continuous`）

### 8.3 运行配置 (Run Configurations)

**创建运行配置**
- `Run → Edit Configurations`
- 或点击运行按钮旁的下拉菜单

**配置类型**

1. **Application**：普通 Java 应用
   - 主类、VM 参数、程序参数
   - 工作目录、环境变量

2. **Spring Boot**：Spring Boot 应用
   - 自动检测主类
   - 配置文件选择
   - Active Profiles 设置

3. **JUnit/TestNG**：单元测试
   - 测试类/方法选择
   - 代码覆盖率配置

4. **Remote JVM Debug**：远程调试
   - 配置远程主机和端口
   - 用于调试部署的应用

5. **Docker**：容器化应用
   - Dockerfile 或 Docker Compose
   - 端口映射、卷挂载

**运行配置共享**
- 勾选 "Store as project file"
- 保存到 `.idea/runConfigurations/`
- 可版本控制共享给团队

---

## 9. 代码质量与检查

### 9.1 代码检查 (Inspections)

IntelliJ IDEA 内置 2000+ 代码检查规则。

**检查级别**
- **Error**：编译错误，必须修复
- **Warning**：潜在问题，建议修复
- **Weak Warning**：轻微问题
- **Suggestion**：改进建议
- **Information**：提示信息

**检查配置**
- `Settings → Editor → Inspections`
- 启用/禁用特定检查
- 配置检查严重程度
- 自定义检查规则

### 9.2 实时检查

**编辑器内显示**
- 红色波浪线：错误
- 黄色波浪线：警告
- 灰色高亮：未使用代码

**快速修复**
- `Alt+Enter`：显示修复建议
- 一键应用修复

### 9.3 批量分析

**Analyze → Inspect Code**
- 对整个项目或选定范围运行检查
- 生成检查报告
- 批量应用修复

**Code Cleanup**
- 自动应用所有安全修复
- 格式化代码
- 优化导入

### 9.4 代码覆盖率

**运行带覆盖率**
- 运行配置中选择 "Run with Coverage"
- 或右键测试类 → Run with Coverage

**覆盖率报告**
- 行覆盖率
- 分支覆盖率
- 方法覆盖率

**覆盖率工具窗口**
- 查看每个类/方法的覆盖率
- 跳转到未覆盖的代码

---

## 10. 插件生态系统

### 10.1 插件管理

**插件市场**
- `Settings → Plugins → Marketplace`
- 浏览和安装插件

**插件仓库**
- JetBrains 官方仓库
- 第三方仓库
- 本地插件（从磁盘安装）

### 10.2 推荐插件

**开发效率**
- **.ignore**：.gitignore 文件支持
- **Rainbow Brackets**：彩虹括号匹配
- **Key Promoter X**：快捷键提示
- **String Manipulation**：字符串处理工具

**框架支持**
- **Spring Assistant**：Spring 框架增强
- **Lombok**：Lombok 注解支持
- **MapStruct Support**：MapStruct 支持
- **JPA Buddy**：JPA 开发助手

**前端开发**
- **Vue.js**：Vue 支持
- **Node.js**：Node.js 支持
- **Prettier**：代码格式化

**数据库工具**
- **Database Navigator**：数据库管理
- **MongoDB Plugin**：MongoDB 支持

**其他工具**
- **Docker**：Docker 集成
- **Kubernetes**：K8s 支持
- **JProfiler**：性能分析

### 10.3 插件开发

自定义插件开发：
- 使用 IntelliJ Platform SDK
- 创建自定义语言支持
- 添加新的重构和检查

---

## 11. 性能优化与调优

### 11.1 IDE 性能调优

**内存配置**
编辑 `idea.vmoptions`：
```
-Xms1024m    # 初始堆内存
-Xmx4096m    # 最大堆内存
-XX:ReservedCodeCacheSize=512m
```

**Help → Edit Custom VM Options**

**索引优化**
- 排除不需要索引的目录
- `右键目录 → Mark Directory as → Excluded`
- 大型日志目录、构建输出目录

**省电模式**
- `File → Power Save Mode`
- 禁用后台检查、代码分析
- 适合电池供电场景

### 11.2 项目优化

**减少模块数量**
- 合并相关模块
- 使用 Gradle/Maven 子项目

**延迟加载**
- 卸载不使用的模块
- `右键模块 → Load/Unload Modules`

**构建优化**
- 启用并行编译
- `Settings → Build → Compiler → Build project automatically`
- 使用增量编译

### 11.3 监控与诊断

**任务管理器**
- `Help → Activity Monitor`
- 查看后台任务

**性能报告**
- `Help → Collect Logs and Diagnostic Data`
- 用于问题排查

---

## 12. 快捷键速查表

### 12.1 编辑操作

| 操作 | Windows/Linux | macOS |
|-----|---------------|-------|
| 基础补全 | `Ctrl+Space` | `Ctrl+Space` |
| 智能补全 | `Ctrl+Shift+Space` | `Ctrl+Shift+Space` |
| 语句补全 | `Ctrl+Shift+Enter` | `Cmd+Shift+Enter` |
| 快速修复 | `Alt+Enter` | `Opt+Enter` |
| 生成代码 | `Alt+Insert` | `Cmd+N` |
| 重命名 | `Shift+F6` | `Shift+F6` |
| 提取方法 | `Ctrl+Alt+M` | `Cmd+Opt+M` |
| 提取变量 | `Ctrl+Alt+V` | `Cmd+Opt+V` |
| 内联 | `Ctrl+Alt+N` | `Cmd+Opt+N` |
| 格式化代码 | `Ctrl+Alt+L` | `Cmd+Opt+L` |
| 优化导入 | `Ctrl+Alt+O` | `Cmd+Opt+O` |
| 注释/取消注释 | `Ctrl+/` | `Cmd+/` |
| 块注释 | `Ctrl+Shift+/` | `Cmd+Shift+/` |
| 复制行 | `Ctrl+D` | `Cmd+D` |
| 删除行 | `Ctrl+Y` | `Cmd+Backspace` |
| 上下移动行 | `Alt+Shift+↑/↓` | `Opt+Shift+↑/↓` |

### 12.2 导航操作

| 操作 | Windows/Linux | macOS |
|-----|---------------|-------|
| 随处搜索 | `Double Shift` | `Double Shift` |
| 查找类 | `Ctrl+N` | `Cmd+O` |
| 查找文件 | `Ctrl+Shift+N` | `Cmd+Shift+O` |
| 查找符号 | `Ctrl+Shift+Alt+N` | `Cmd+Opt+O` |
| 跳转到声明 | `Ctrl+B` | `Cmd+B` |
| 跳转到实现 | `Ctrl+Alt+B` | `Cmd+Opt+B` |
| 查找使用 | `Alt+F7` | `Opt+F7` |
| 文件结构 | `Ctrl+F12` | `Cmd+F12` |
| 最近文件 | `Ctrl+E` | `Cmd+E` |
| 后退/前进 | `Ctrl+Alt+←/→` | `Cmd+Opt+←/→` |
| 跳转到行 | `Ctrl+G` | `Cmd+L` |

### 12.3 调试操作

| 操作 | Windows/Linux | macOS |
|-----|---------------|-------|
| 启动调试 | `Shift+F9` | `Ctrl+D` |
| 切换断点 | `Ctrl+F8` | `Cmd+F8` |
| 单步跳过 | `F8` | `F8` |
| 单步进入 | `F7` | `F7` |
| 跳出 | `Shift+F8` | `Shift+F8` |
| 运行到光标 | `Alt+F9` | `Opt+F9` |
| 计算表达式 | `Alt+F8` | `Opt+F8` |
| 恢复运行 | `F9` | `Cmd+Opt+R` |

### 12.4 重构操作

| 操作 | Windows/Linux | macOS |
|-----|---------------|-------|
| 重构菜单 | `Ctrl+Alt+Shift+T` | `Ctrl+T` |
| 重命名 | `Shift+F6` | `Shift+F6` |
| 修改签名 | `Ctrl+F6` | `Cmd+F6` |
| 提取方法 | `Ctrl+Alt+M` | `Cmd+Opt+M` |
| 提取变量 | `Ctrl+Alt+V` | `Cmd+Opt+V` |
| 提取字段 | `Ctrl+Alt+F` | `Cmd+Opt+F` |
| 提取常量 | `Ctrl+Alt+C` | `Cmd+Opt+C` |
| 提取参数 | `Ctrl+Alt+P` | `Cmd+Opt+P` |
| 移动 | `F6` | `F6` |
| 复制 | `F5` | `F5` |
| 安全删除 | `Alt+Delete` | `Cmd+Delete` |

### 12.5 版本控制

| 操作 | Windows/Linux | macOS |
|-----|---------------|-------|
| 提交 | `Ctrl+K` | `Cmd+K` |
| 更新项目 | `Ctrl+T` | `Cmd+T` |
| 推送 | `Ctrl+Shift+K` | `Cmd+Shift+K` |
| 查看变更 | `Alt+9` | `Cmd+9` |
| 下一个差异 | `F7` | `F7` |
| 上一个差异 | `Shift+F7` | `Shift+F7` |

---

## 结语

IntelliJ IDEA 是一款功能极其丰富的 IDE，本指南涵盖了其主要功能和使用技巧。掌握这些技能将显著提升开发效率。

**学习建议：**
1. 从快捷键开始，逐步减少对鼠标的依赖
2. 善用意图动作（Alt+Enter），让 IDE 教你写更好的代码
3. 定期探索新功能，IDEA 每个版本都有改进
4. 配置适合自己的环境，但不要过度定制
5. 与团队共享运行配置和代码风格设置

**资源推荐：**
- [IntelliJ IDEA 官方文档](https://www.jetbrains.com/help/idea/)
- [IntelliJ IDEA 博客](https://blog.jetbrains.com/idea/)
- [快捷键参考卡](https://resources.jetbrains.com/storage/products/intellij-idea/docs/IntelliJIDEA_ReferenceCard.pdf)

---

*本文档持续更新，建议配合实际 IDE 操作学习。*
