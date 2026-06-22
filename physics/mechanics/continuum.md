---
title: "连续介质力学"
path: "physics/mechanics/continuum"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:46.460Z"
---
# 连续介质力学

> 连续介质力学是物理学与工程学的核心分支，研究物质在宏观尺度下的运动与变形行为。它将物质视为连续填充空间的介质，通过场方程描述其力学行为，广泛应用于流体力学、固体力学、地球物理学和生物力学等领域。

## 概述

### 什么是连续介质力学

连续介质力学（Continuum Mechanics）是研究物质在连续介质假设下的力学行为的学科。它不关注物质的微观粒子结构（如分子、原子），而是将物质理想化为**连续填充整个空间**的介质，用连续函数描述其物理量（密度、速度、应力、温度等）的分布与变化。

这一学科的核心思想是：当观察尺度远大于分子平均自由程时，物质的离散分子结构可以被忽略，物质可视为连续的整体。连续介质力学因此成为连接微观物理与宏观工程的桥梁。

### 发展简史

| 时期 | 代表人物 | 贡献 |
|------|---------|------|
| 17世纪 | 牛顿 (Newton) | 提出粘性流体模型（牛顿流体） |
| 18世纪 | 欧拉 (Euler) | 建立理想流体运动方程 |
| 19世纪 | 纳维 (Navier)、斯托克斯 (Stokes) | 推导粘性流体运动方程（Navier-Stokes方程） |
| 19世纪 | 柯西 (Cauchy) | 建立应力与应变理论，提出柯西应力张量 |
| 19世纪 | 圣维南 (Saint-Venant) | 发展弹性力学理论 |
| 20世纪 | 普朗特 (Prandtl) | 提出边界层理论，连接粘性流体与理想流体 |
| 20世纪 | 里夫林 (Rivlin)、特鲁斯德尔 (Truesdell) | 建立理性力学框架 |

### 连续介质假设

**连续介质假设**是连续介质力学的基石。该假设认为物质在空间中是连续分布的，每个空间点对应一个物质点，物质点的物理性质（密度、速度、应力等）是空间位置和时间的连续函数。

**假设的有效性条件**：当特征尺度 $L$ 远大于分子平均自由程 $\lambda$ 时成立，即：

$$\text{Kn} = \frac{\lambda}{L} \ll 1$$

其中 $\text{Kn}$ 为克努森数（Knudsen number）。

**具体例子**：在标准大气压下，空气的分子平均自由程 $\lambda \approx 68\text{ nm}$。对于一个直径 $10\text{ cm}$ 的管道流动：

$$\text{Kn} = \frac{68 \times 10^{-9}}{0.1} = 6.8 \times 10^{-7} \ll 1$$

连续介质假设完全适用。但在地球大气层边缘（海拔 $100\text{ km}$ 以上），分子平均自由程可达数米，此时连续介质假设失效，需要改用分子动力学方法（如玻尔兹曼方程）。

| 场景 | 特征尺度 $L$ | 平均自由程 $\lambda$ | Kn | 连续介质假设？ |
|------|-------------|---------------------|----|--------------|
| 水杯中水流 | 0.1 m | $\sim 0.1\text{ nm}$ | $10^{-9}$ | ✅ 完全成立 |
| 管道空气流动 | 0.1 m | 68 nm | $6.8\times10^{-7}$ | ✅ 成立 |
| 微流控芯片 | 10 µm | 68 nm | $6.8\times10^{-3}$ | ⚠️ 边界滑移需修正 |
| 高真空系统 | 1 cm | 1 m | 100 | ❌ 失效 |

### 连续介质力学的研究框架

```text
┌──────────────────────────────────────────────────┐
│                  连续介质力学                       │
├───────────────────────┬──────────────────────────┤
│    运动学 (Kinematics) │ 动力学 (Dynamics) / 平衡律 │
│  • 变形梯度           │  • 质量守恒                │
│  • 应变张量           │  • 动量守恒 (柯西运动方程)  │
│  • 速度梯度           │  • 能量守恒                │
│  • 旋度与散度         │  • 熵不等式 (热力学第二定律) │
├───────────────────────┴──────────────────────────┤
│              本构关系 (Constitutive Relations)     │
│  • 线弹性 (胡克定律)   • 粘性 (牛顿粘性定律)       │
│  • 塑性 (屈服准则)     • 粘弹性                    │
├──────────────────────────────────────────────────┤
│              具体分支与应用领域                      │
│  ┌─────────┐  ┌──────────┐  ┌───────────────────┐ │
│  │ 固体力学 │  │ 流体力学  │  │ 交叉学科           │ │
│  │ 弹性力学 │  │ 理想流体  │  │ 生物力学           │ │
│  │ 塑性力学 │  │ 粘性流体  │  │ 地球物理学         │ │
│  │ 断裂力学 │  │ 可压缩流  │  │ 材料科学           │ │
│  └─────────┘  └──────────┘  └───────────────────┘ │
└──────────────────────────────────────────────────┘
```

## 数学基础：张量分析

连续介质力学的数学语言是**张量分析**。由于物理量（应力、应变、应变率等）不依赖于坐标系的选择，张量提供了描述这些物理量的自然框架。

### 张量的基本概念

| 阶数 | 名称 | 例子 | 分量数量 (3D) |
|------|------|------|:------------:|
| 0 | 标量 (Scalar) | 温度 $T$、密度 $\rho$、压力 $p$ | 1 |
| 1 | 向量 (Vector) | 位移 $\mathbf{u}$、速度 $\mathbf{v}$、力 $\mathbf{f}$ | 3 |
| 2 | 二阶张量 (2nd-order tensor) | 应力 $\boldsymbol{\sigma}$、应变 $\boldsymbol{\varepsilon}$ | 9 |
| 4 | 四阶张量 (4th-order tensor) | 弹性刚度张量 $\mathbb{C}$ | 81 |

### 指标记法

在笛卡尔坐标系中，向量 $\mathbf{v}$ 的分量记为 $v_i$（$i=1,2,3$）。二阶张量 $\mathbf{T}$ 的分量记为 $T_{ij}$。

**求和约定**：重复指标表示求和：

$$\mathbf{a} \cdot \mathbf{b} = a_i b_i = \sum_{i=1}^{3} a_i b_i$$

**张量运算**：

- 点积：$(\mathbf{A} \cdot \mathbf{B})_{ij} = A_{ik} B_{kj}$
- 双点积：$\mathbf{A} : \mathbf{B} = A_{ij} B_{ij}$
- 散度：$(\nabla \cdot \boldsymbol{\sigma})_i = \frac{\partial \sigma_{ij}}{\partial x_j}$

### 坐标变换

张量的本质特征是其在坐标变换下的行为。当从坐标系 $\{x_i\}$ 变换到 $\{x'_i\}$ 时，变换矩阵为 $Q_{ij} = \frac{\partial x'_i}{\partial x_j}$：

- 一阶张量：$v'_i = Q_{ij} v_j$
- 二阶张量：$T'_{ij} = Q_{ik} Q_{jl} T_{kl}$

**具体数值例子**：设二维应力张量：

$$\boldsymbol{\sigma} = \begin{bmatrix} 100 & 50 \\ 50 & 0 \end{bmatrix} \text{ MPa}$$

绕 $z$ 轴旋转 $30^\circ$ 后，$Q = \begin{bmatrix} \cos 30^\circ & \sin 30^\circ \\ -\sin 30^\circ & \cos 30^\circ \end{bmatrix} = \begin{bmatrix} 0.866 & 0.5 \\ -0.5 & 0.866 \end{bmatrix}$

$$\sigma'_{11} = Q_{1k} Q_{1l} \sigma_{kl}$$
$$= 0.866^2 \times 100 + 0.866 \times 0.5 \times 50 + 0.5 \times 0.866 \times 50 + 0.5^2 \times 0$$
$$= 75.0 + 21.65 + 21.65 + 0 = 118.3 \text{ MPa}$$

旋转后应力分布发生变化，这说明应力是张量而非标量——它的值依赖于观察方向。

## 运动学：描述变形与运动

### 物质描述与空间描述

连续介质力学有两种描述运动的方式：

| 描述方式 | 拉格朗日描述 (Lagrangian) | 欧拉描述 (Eulerian) |
|---------|-------------------------|-------------------|
| 关注点 | 追踪**物质点**的运动 | 观察**空间点**的物理量变化 |
| 自变量 | 初始坐标 $\mathbf{X}$，时间 $t$ | 空间坐标 $\mathbf{x}$，时间 $t$ |
| 典型应用 | 固体力学 | 流体力学 |
| 加速度 | $\mathbf{a} = \frac{\partial^2 \mathbf{u}(\mathbf{X},t)}{\partial t^2}$ | $\mathbf{a} = \frac{\partial \mathbf{v}}{\partial t} + \mathbf{v} \cdot \nabla \mathbf{v}$ |

**物质导数**（Material Derivative）是连接两种描述的关键概念：

$$\frac{D(\cdot)}{Dt} = \frac{\partial(\cdot)}{\partial t} + \mathbf{v} \cdot \nabla(\cdot)$$

**具体数值例子**：考虑管道中的水流，速度场 $\mathbf{v} = (v_x, 0, 0)$，其中 $v_x = 2 + 0.1x$ (m/s)。在某点 $x=5\text{ m}$ 处，温度场 $T(x,t) = 20 + 2t$ (°C)，则温度的物质导数为：

$$\frac{DT}{Dt} = \frac{\partial T}{\partial t} + v_x \frac{\partial T}{\partial x} = 2 + (2 + 0.5) \times 0 = 2 \text{ °C/s}$$

即随流体运动的观察者感受到 $2\text{ °C/s}$ 的温升。如果温度场同时有空间梯度，比如 $T(x,t) = 20 + 0.5x$，则：

$$\frac{DT}{Dt} = 0 + (2 + 0.1 \times 5) \times 0.5 = 2.5 \times 0.5 = 1.25 \text{ °C/s}$$

### 变形梯度

变形梯度张量 $\mathbf{F}$ 描述了物质点从初始构型到当前构型的映射：

$$F_{ij} = \frac{\partial x_i}{\partial X_j}$$

**极分解**：$\mathbf{F} = \mathbf{R} \mathbf{U} = \mathbf{V} \mathbf{R}$，其中 $\mathbf{R}$ 是旋转张量，$\mathbf{U}$ 和 $\mathbf{V}$ 分别是右和左伸长张量。

### 应变度量

| 应变张量 | 定义 | 适用场景 |
|---------|------|---------|
| 无穷小应变 | $\varepsilon_{ij} = \frac{1}{2}(\frac{\partial u_i}{\partial x_j} + \frac{\partial u_j}{\partial x_i})$ | 小变形（$\ll 1\%$应变） |
| Green-Lagrange应变 | $E_{ij} = \frac{1}{2}(F_{ki}F_{kj} - \delta_{ij})$ | 有限变形（橡胶、生物组织） |
| 变形率张量 | $D_{ij} = \frac{1}{2}(\frac{\partial v_i}{\partial x_j} + \frac{\partial v_j}{\partial x_i})$ | 流体力学 |

**具体数值例子——立方体单向拉伸**：一个边长为 $1\text{ m}$ 的立方体，沿 $x$ 方向拉伸至 $1.1\text{ m}$，$y$ 和 $z$ 方向收缩至 $0.95\text{ m}$。

变形梯度：
$$\mathbf{F} = \begin{bmatrix} 1.1 & 0 & 0 \\ 0 & 0.95 & 0 \\ 0 & 0 & 0.95 \end{bmatrix}$$

无穷小应变（适用于小变形）：
$$\boldsymbol{\varepsilon} = \begin{bmatrix} 0.1 & 0 & 0 \\ 0 & -0.05 & 0 \\ 0 & 0 & -0.05 \end{bmatrix}$$

Green-Lagrange应变（适用于大变形）：
$$E_{11} = \frac{1}{2}(F_{11}^2 - 1) = \frac{1}{2}(1.21 - 1) = 0.105$$
$$E_{22} = \frac{1}{2}(F_{22}^2 - 1) = \frac{1}{2}(0.9025 - 1) = -0.04875$$

两者的差异在应变较大时开始显著。

### 速度梯度与变形率

速度梯度张量 $\mathbf{L} = \nabla \mathbf{v}$，可分解为对称部分和反对称部分：

$$\mathbf{L} = \mathbf{D} + \mathbf{W}$$

- **变形率张量** $\mathbf{D} = \frac{1}{2}(\mathbf{L} + \mathbf{L}^T)$：描述形状变化速率
- **旋度张量** $\mathbf{W} = \frac{1}{2}(\mathbf{L} - \mathbf{L}^T)$：描述刚性旋转

## 动力学：守恒律与平衡方程

### 质量守恒（连续性方程）

质量既不能创生也不能消灭。在欧拉描述下：

$$\frac{\partial \rho}{\partial t} + \nabla \cdot (\rho \mathbf{v}) = 0$$

或等价地用物质导数表示：

$$\frac{D\rho}{Dt} + \rho \nabla \cdot \mathbf{v} = 0$$

对于**不可压缩流体**（密度恒定），简化为：

$$\nabla \cdot \mathbf{v} = 0$$

**具体数值例子**：考虑一个圆管收缩段，入口直径 $D_1 = 0.2\text{ m}$，出口直径 $D_2 = 0.1\text{ m}$，入口速度 $v_1 = 1\text{ m/s}$。假设不可压缩流动，由质量守恒：

$$A_1 v_1 = A_2 v_2$$
$$\pi(0.1)^2 \times 1 = \pi(0.05)^2 \times v_2$$
$$v_2 = \frac{0.01\pi}{0.0025\pi} = 4\text{ m/s}$$

出口速度是入口的4倍，这与日常经验（捏住水管口水流加速）一致。

### 动量守恒（柯西运动方程）

牛顿第二定律应用于连续介质：

$$\rho \frac{D\mathbf{v}}{Dt} = \nabla \cdot \boldsymbol{\sigma} + \rho \mathbf{b}$$

其中 $\boldsymbol{\sigma}$ 为柯西应力张量，$\mathbf{b}$ 为单位质量体力（如重力）。

在笛卡尔坐标系中展开（$i$方向）：

$$\rho \frac{D v_i}{Dt} = \frac{\partial \sigma_{ij}}{\partial x_j} + \rho b_i$$

#### 小知识：应力张量的对称性

角动量守恒要求应力张量是对称的：$\sigma_{ij} = \sigma_{ji}$。这意味着9个应力分量中只有6个是独立的。物理意义上，这排除了连续介质中存在"体力矩"的可能性。

### 能量守恒（热力学第一定律）

$$\rho \frac{De}{Dt} = \boldsymbol{\sigma} : \mathbf{D} + \rho r - \nabla \cdot \mathbf{q}$$

其中 $e$ 是单位质量内能，$r$ 是热源项，$\mathbf{q}$ 是热通量向量，$\boldsymbol{\sigma} : \mathbf{D} = \sigma_{ij} D_{ij}$ 是应力功率（单位体积的功率输入）。

### 熵不等式（热力学第二定律）

$$\rho \frac{Ds}{Dt} + \nabla \cdot \left(\frac{\mathbf{q}}{T}\right) - \frac{\rho r}{T} \geq 0$$

其中 $s$ 是单位质量熵，$T$ 是温度。这约束了本构关系的可能形式。

## 本构关系：材料行为模型

本构关系（Constitutive Relations）是描述材料响应（应力或热流）与变形/温度之间关系的数学方程。不同材料具有截然不同的本构行为。

### 线弹性材料（胡克定律）

各向同性线弹性材料的本构关系：

$$\boldsymbol{\sigma} = \lambda (\text{tr} \boldsymbol{\varepsilon}) \mathbf{I} + 2\mu \boldsymbol{\varepsilon}$$

或用分量形式：

$$\sigma_{ij} = \lambda \varepsilon_{kk} \delta_{ij} + 2\mu \varepsilon_{ij}$$

其中 $\lambda$ 和 $\mu$（也称为 $G$）是拉梅常数（Lamé constants）。

**完整的弹性常数对照表**：

| 常数名称 | 符号 | 与 $E$, $\nu$ 的关系 | 典型值（钢材） |
|----------|------|---------------------|:------------:|
| 杨氏模量 | $E$ | $E$ | 200 GPa |
| 泊松比 | $\nu$ | $\nu$ | 0.3 |
| 剪切模量 | $\mu$ (或 $G$) | $\frac{E}{2(1+\nu)}$ | 76.9 GPa |
| 体积模量 | $K$ | $\frac{E}{3(1-2\nu)}$ | 166.7 GPa |
| 拉梅第一常数 | $\lambda$ | $\frac{E\nu}{(1+\nu)(1-2\nu)}$ | 115.4 GPa |

**具体数值例子——钢棒拉伸**：一根钢棒（$E=200\text{ GPa}$，$\nu=0.3$）受轴向应力 $\sigma_{11} = 100\text{ MPa}$。

轴向应变为：
$$\varepsilon_{11} = \frac{\sigma_{11}}{E} = \frac{100\times10^6}{200\times10^9} = 0.0005 = 0.05\%$$

横向应变为：
$$\varepsilon_{22} = \varepsilon_{33} = -\nu \varepsilon_{11} = -0.3 \times 0.0005 = -0.00015 = -0.015\%$$

一根 $1\text{ m}$ 长的钢棒在 $100\text{ MPa}$ 应力下伸长 $0.5\text{ mm}$，直径减少 $0.015\%$。

### 牛顿粘性流体

对于牛顿流体（如空气、水、甘油），应力与变形率张量成正比：

$$\boldsymbol{\sigma} = -p\mathbf{I} + 2\mu \mathbf{D} + \lambda_v (\nabla \cdot \mathbf{v}) \mathbf{I}$$

其中 $p$ 是静水压力，$\mu$ 是动力粘度，$\lambda_v$ 是体积粘度。 

**几种常见流体的粘度对比**：

| 流体 | 动力粘度 $\mu$ (Pa·s) | 运动粘度 $\nu$ (m²/s) |
|------|:--------------------:|:--------------------:|
| 空气 (20°C) | $1.8 \times 10^{-5}$ | $1.5 \times 10^{-5}$ |
| 水 (20°C) | $1.0 \times 10^{-3}$ | $1.0 \times 10^{-6}$ |
| 发动机油 (SAE 30, 20°C) | 0.29 | $3.2 \times 10^{-4}$ |
| 甘油 (20°C) | 1.41 | $1.12 \times 10^{-3}$ |
| 蜂蜜 (20°C) | $\sim 10$ | $\sim 7 \times 10^{-3}$ |

**牛顿内摩擦定律的数值例子**：两块平行平板，间距 $h = 1\text{ mm}$，下板固定，上板以 $U = 0.5\text{ m/s}$ 运动。板间充满水（$\mu = 10^{-3}\text{ Pa·s}$）。速度梯度近似为：

$$\frac{dv}{dy} \approx \frac{U}{h} = \frac{0.5}{0.001} = 500 \text{ s}^{-1}$$

剪切应力：
$$\tau = \mu \frac{dv}{dy} = 10^{-3} \times 500 = 0.5 \text{ Pa}$$

如果换用机油（$\mu = 0.29\text{ Pa·s}$），剪切应力变为：

$$\tau = 0.29 \times 500 = 145 \text{ Pa}$$

是水中的290倍——这就是为什么机油比水"粘稠"得多。

### 塑性力学基础

当应力超过弹性极限时，材料发生不可逆的塑性变形。常用的屈服准则：

**冯·米塞斯屈服准则 (von Mises)**：

$$\sqrt{\frac{3}{2} \mathbf{s} : \mathbf{s}} = \sigma_y$$

其中 $\mathbf{s} = \boldsymbol{\sigma} - \frac{1}{3}(\text{tr}\boldsymbol{\sigma})\mathbf{I}$ 是偏应力张量，$\sigma_y$ 是屈服应力。

**具体数值例子**：一根纯铝棒受到轴向拉伸应力 $\sigma_{11} = 150\text{ MPa}$，且 $\sigma_{22} = \sigma_{33} = 0$。铝的屈服应力 $\sigma_y = 100\text{ MPa}$。

偏应力张量为：
$$s_{11} = 150 - \frac{150}{3} = 150 - 50 = 100\text{ MPa}$$
$$s_{22} = s_{33} = 0 - 50 = -50\text{ MPa}$$

冯·米塞斯等效应力：
$$\sigma_{\text{vm}} = \sqrt{\frac{3}{2}(s_{11}^2 + s_{22}^2 + s_{33}^2)} = \sqrt{\frac{3}{2}(100^2 + 50^2 + 50^2)} = \sqrt{\frac{3}{2} \times 15000} = \sqrt{22500} = 150\text{ MPa}$$

由于 $\sigma_{\text{vm}} = 150\text{ MPa} > \sigma_y = 100\text{ MPa}$，铝棒将发生不可逆的塑性变形（屈服）。

### 本构关系对比总结

| 材料类型 | 本构关系 | 特征参数 | 典型现象 |
|---------|----------|---------|---------|
| 线弹性固体 | $\boldsymbol{\sigma} = \mathbb{C} : \boldsymbol{\varepsilon}$ | $E$, $\nu$, $\lambda$, $\mu$ | 弹簧变形（可恢复） |
| 牛顿流体 | $\boldsymbol{\sigma} = -p\mathbf{I} + 2\mu\mathbf{D}$ | $\mu$, $\lambda_v$ | 水的流动（剪切阻抗） |
| 弹塑性固体 | 屈服准则+流动法则 | $\sigma_y$, $E_t$ | 金属塑性成形（不可恢复） |
| 粘弹性材料 | / | 松弛模量 $G(t)$ | 聚合物蠕变（时间相关） |
| 非牛顿流体 | $\boldsymbol{\tau} = \mu(\dot{\gamma})\boldsymbol{\dot{\gamma}}$ | 幂律指数 $n$ | 牙膏、血液（剪切变稀） |

## 流体力学核心方程：Navier-Stokes

将牛顿流体的本构关系代入柯西运动方程，得到著名的Navier-Stokes方程：

$$\rho \left(\frac{\partial \mathbf{v}}{\partial t} + \mathbf{v} \cdot \nabla \mathbf{v}\right) = -\nabla p + \mu \nabla^2 \mathbf{v} + \left(\lambda_v + \frac{\mu}{3}\right) \nabla (\nabla \cdot \mathbf{v}) + \rho \mathbf{b}$$

对于**不可压缩牛顿流体**（$\nabla \cdot \mathbf{v} = 0$），方程简化为：

$$\rho \left(\frac{\partial \mathbf{v}}{\partial t} + \mathbf{v} \cdot \nabla \mathbf{v}\right) = -\nabla p + \mu \nabla^2 \mathbf{v} + \rho \mathbf{b}$$

**各项的物理意义**：

$$
\underbrace{\rho \frac{\partial \mathbf{v}}{\partial t}}_{\text{局部加速度}} +
\underbrace{\rho \mathbf{v} \cdot \nabla \mathbf{v}}_{\text{对流加速度}} =
\underbrace{-\nabla p}_{\text{压力梯度}} +
\underbrace{\mu \nabla^2 \mathbf{v}}_{\text{粘性耗散}} +
\underbrace{\rho \mathbf{b}}_{\text{体力}}
$$

### 无量纲化与雷诺数

对Navier-Stokes方程进行无量纲化，引入特征速度 $U$、特征长度 $L$：

$$\frac{\partial \mathbf{v}^*}{\partial t^*} + \mathbf{v}^* \cdot \nabla^* \mathbf{v}^* = -\nabla^* p^* + \frac{1}{\text{Re}} \nabla^{*2} \mathbf{v}^*$$

其中**雷诺数** (Reynolds number) 是流体力学中最重要的无量纲参数：

$$\text{Re} = \frac{\rho U L}{\mu} = \frac{U L}{\nu}$$

雷诺数表示惯性力与粘性力的比值。

**不同流动场景的雷诺数**：

| 流动场景 | 特征速度 $U$ | 特征长度 $L$ | 运动粘度 $\nu$ | Re | 流动特征 |
|---------|:-----------:|:-----------:|:--------------:|:--:|:--------:|
| 细菌游动 | 30 µm/s | 1 µm | $10^{-6}$ | $3 \times 10^{-5}$ | 层流，粘性主导 |
| 毛细血管血流 | 1 mm/s | 10 µm | $3.5 \times 10^{-6}$ | $3 \times 10^{-3}$ | 层流 |
| 汽车行驶 (50 km/h) | 14 m/s | 2 m (车长) | $1.5 \times 10^{-5}$ | $1.9 \times 10^6$ | 湍流 |
| 飞机巡航 (900 km/h) | 250 m/s | 50 m (翼展) | $3.5 \times 10^{-5}$ | $3.6 \times 10^8$ | 湍流，边界层效应 |
| 高尔夫球飞行 | 80 m/s | 0.043 m | $1.5 \times 10^{-5}$ | $2.3 \times 10^5$ | 临界区（表面凹坑诱导转捩） |

**圆管层流（泊肃叶流动）**：当 Re < 2000 时，圆管流动保持层流。速度分布为抛物线形：

$$v_z(r) = \frac{R^2}{4\mu} \frac{dp}{dz} \left(1 - \frac{r^2}{R^2}\right)$$

其中 $R$ 是管径，$\frac{dp}{dz}$ 是压力梯度。

**数值计算示例**：一根直径 $D = 2\text{ mm}$ 的毛细管，长 $L = 10\text{ cm}$，两端压差 $\Delta p = 500\text{ Pa}$，流过水（$\mu = 10^{-3}\text{ Pa·s}$）。

压力梯度：$\frac{dp}{dz} = -\frac{500}{0.1} = -5000\text{ Pa/m}$

中心线速度（$r=0$）：
$$v_{\text{max}} = \frac{(0.001)^2}{4 \times 10^{-3}} \times 5000 = \frac{10^{-6}}{4 \times 10^{-3}} \times 5000 = 2.5 \times 10^{-4} \times 5000 = 1.25\text{ m/s}$$

流量：
$$Q = \frac{\pi R^4}{8\mu} \frac{dp}{dz} = \frac{\pi \times (0.001)^4}{8 \times 10^{-3}} \times 5000 = \frac{\pi \times 10^{-12}}{8 \times 10^{-3}} \times 5000 = 1.96 \times 10^{-6}\text{ m}^3/\text{s} \approx 2\text{ mL/s}$$

## 弹性力学核心方程

### 纳维方程

将线弹性本构关系（胡克定律）代入平衡方程，得到以位移表示的纳维方程（Navier's equation）：

$$(\lambda + \mu) \nabla(\nabla \cdot \mathbf{u}) + \mu \nabla^2 \mathbf{u} + \rho \mathbf{b} = \rho \frac{\partial^2 \mathbf{u}}{\partial t^2}$$

**静力平衡**的特殊情况（忽略惯性项）：

$$(\lambda + \mu) \nabla(\nabla \cdot \mathbf{u}) + \mu \nabla^2 \mathbf{u} + \rho \mathbf{b} = 0$$

### 弹性波传播

从纳维方程可以推导出弹性体中波的传播。将位移场分解为 $\mathbf{u} = \nabla \phi + \nabla \times \boldsymbol{\psi}$（标量势 + 向量势）：

- **P波（纵波）**：$\frac{\partial^2 \phi}{\partial t^2} = c_p^2 \nabla^2 \phi$，波速 $c_p = \sqrt{\frac{\lambda + 2\mu}{\rho}}$
- **S波（横波）**：$\frac{\partial^2 \boldsymbol{\psi}}{\partial t^2} = c_s^2 \nabla^2 \boldsymbol{\psi}$，波速 $c_s = \sqrt{\frac{\mu}{\rho}}$

**具体数值例子——钢材中的波速**：钢材 $\rho = 7800\text{ kg/m}^3$，$E = 200\text{ GPa}$，$\nu = 0.3$。

$$\mu = \frac{E}{2(1+\nu)} = \frac{200}{2 \times 1.3} = 76.9\text{ GPa}$$
$$\lambda = \frac{E\nu}{(1+\nu)(1-2\nu)} = \frac{200 \times 0.3}{1.3 \times 0.4} = 115.4\text{ GPa}$$

P波波速：
$$c_p = \sqrt{\frac{115.4\times10^9 + 2 \times 76.9\times10^9}{7800}} = \sqrt{\frac{269.2\times10^9}{7800}} = \sqrt{34.5\times10^6} \approx 5870\text{ m/s}$$

S波波速：
$$c_s = \sqrt{\frac{76.9\times10^9}{7800}} = \sqrt{9.86\times10^6} \approx 3140\text{ m/s}$$

这解释了为什么地震时P波总是先于S波到达——P波在钢（和地壳岩石）中的传播速度约为S波的1.87倍。

**常见材料的弹性波速**：

| 材料 | $\rho$ (kg/m³) | $E$ (GPa) | $\nu$ | $c_p$ (m/s) | $c_s$ (m/s) |
|------|:-------------:|:---------:|:-----:|:----------:|:----------:|
| 钢 | 7800 | 200 | 0.3 | 5870 | 3140 |
| 铝 | 2700 | 70 | 0.33 | 5320 | 3120 |
| 混凝土 | 2400 | 30 | 0.2 | 3800 | 2280 |
| 橡胶 | 1100 | 0.01 | 0.49 | ~140 | ~2 |
| 水 | 1000 | — | — | 1480 (压缩波) | 0 (无剪切) |

## 边界层理论

### 普朗特的突破性发现

1904年，普朗特（Ludwig Prandtl）在海德堡国际数学大会上提出了**边界层概念**，这是流体力学史上最重要的突破之一。他认识到：对于高雷诺数流动（$\text{Re} \gg 1$），粘性效应只集中在固体壁面附近的一个薄层内——这就是边界层。

### 边界层厚度估计

边界层厚度 $\delta$ 随位置 $x$ 和雷诺数变化：

**层流边界层**（Blasius解）：
$$\delta(x) \approx \frac{5.0 x}{\sqrt{\text{Re}_x}}$$

**湍流边界层**：
$$\delta(x) \approx \frac{0.37 x}{\text{Re}_x^{1/5}}$$

其中 $\text{Re}_x = \frac{Ux}{\nu}$ 是基于距前缘距离 $x$ 的雷诺数。

**数值例子**：空气（$\nu = 1.5 \times 10^{-5}\text{ m}^2/\text{s}$）以 $U = 10\text{ m/s}$ 流过一块平板。

在 $x = 0.1\text{ m}$ 处：$\text{Re}_x = \frac{10 \times 0.1}{1.5\times10^{-5}} = 6.7\times10^4$

层流边界层厚度：
$$\delta(0.1\text{ m}) = \frac{5.0 \times 0.1}{\sqrt{6.7\times10^4}} = \frac{0.5}{259} \approx 0.0019\text{ m} = 1.9\text{ mm}$$

在 $x = 1.0\text{ m}$ 处：$\text{Re}_x = \frac{10 \times 1.0}{1.5\times10^{-5}} = 6.7\times10^5$

此时 $\text{Re}_x > 5\times10^5$，边界层已转捩为湍流：

湍流边界层厚度：
$$\delta(1.0\text{ m}) = \frac{0.37 \times 1.0}{(6.7\times10^5)^{1/5}} = \frac{0.37}{14.6} \approx 0.025\text{ m} = 25\text{ mm}$$

如果仍用层流公式计算：$\delta = \frac{5.0 \times 1.0}{\sqrt{6.7\times10^5}} = \frac{5.0}{819} = 0.0061\text{ m} = 6.1\text{ mm}$

湍流边界层厚度约为层流的4倍——湍流混合更剧烈，将动量更深入地输运到主流中。

### 边界层分离

当逆压梯度存在时，边界层可能从壁面分离，形成尾流区。分离条件是壁面处速度梯度为零：

$$\left.\frac{\partial v_x}{\partial y}\right|_{y=0} = 0$$

分离导致压差阻力急剧增加，这在钝体绕流中特别重要——高尔夫球的凹坑正是为了延迟分离、减小尾流区。

## 连续介质力学的应用

### 工程结构分析

连续介质力学的有限元方法（FEM）是工程结构分析的基石。从桥梁、建筑到飞机机翼、汽车车身，结构工程师使用连续介质力学方程计算应力分布和变形。

**桥梁荷载分析**：一座简支钢梁桥，跨度 $L = 30\text{ m}$，承受均布荷载 $w = 50\text{ kN/m}$（包括自重和活载）。I型截面钢梁的惯性矩 $I = 0.02\text{ m}^4$。

最大弯矩（跨中）：
$$M_{\text{max}} = \frac{wL^2}{8} = \frac{50 \times 10^3 \times 30^2}{8} = 5.625 \times 10^6 \text{ N·m}$$

跨中截面顶部最大正应力：
$$\sigma_{\text{max}} = \frac{M_{\text{max}} y}{I} = \frac{5.625\times10^6 \times 0.5}{0.02} = 140.6\text{ MPa}$$

对于Q345钢（屈服强度345 MPa），安全系数约为2.45，设计合理。

### 地球物理学与地震学

地震波传播（P波和S波）的分析完全基于连续介质力学。地壳结构探测利用地震波的反射和折射数据反演地球内部材料性质。

**地壳分层速度模型**（典型值）：

| 层位 | 深度 (km) | $c_p$ (km/s) | $c_s$ (km/s) | 密度 (g/cm³) |
|------|:---------:|:-----------:|:-----------:|:-----------:|
| 沉积层 | 0-2 | 2.0-4.0 | 1.0-2.3 | 2.1-2.5 |
| 上地壳花岗岩 | 2-15 | 5.5-6.0 | 3.2-3.5 | 2.6-2.7 |
| 下地壳玄武岩 | 15-35 | 6.5-7.0 | 3.6-3.9 | 2.8-3.0 |
| 地幔顶部 | 35-70 | 8.0-8.2 | 4.5-4.7 | 3.3-3.4 |

地震定位（震源确定）就是通过各台站P波和S波到达时间差，反演波速结构中的震源位置。

### 生物力学

人体组织（血管壁、皮肤、肌肉、软骨）的力学行为需要复杂的本构模型来描述：

- **血管壁**：非线性粘弹性材料，在脉压作用下周期性扩张
- **软骨**：双相介质（固体基质+孔隙水），应力由固液两相共同承担
- **红细胞**：在毛细血管中变形通过，需要超弹性膜模型

**动脉血压与血管膨胀**：主动脉直径 $D = 2.5\text{ cm}$，壁厚 $h = 2\text{ mm}$，弹性模量 $E = 0.5\text{ MPa}$。收缩压（120 mmHg = 16 kPa）和舒张压（80 mmHg = 10.7 kPa）之间的压力变化 $\Delta p = 5.3\text{ kPa}$。

环向应力变化（薄壁简近似）：
$$\Delta \sigma_h = \frac{\Delta p \cdot D}{2h} = \frac{5330 \times 0.025}{2 \times 0.002} = 33.3\text{ kPa}$$

环向应变变化：
$$\Delta \varepsilon_h = \frac{\Delta \sigma_h}{E} = \frac{33300}{5\times10^5} = 0.0666 = 6.66\%$$

血管直径变化：
$$\Delta D = D \cdot \Delta \varepsilon_h = 0.025 \times 0.0666 = 1.67\text{ mm}$$

即每个心跳周期，主动脉直径从2.5 cm膨胀到约2.67 cm——这就是我们感受到的脉搏！

### 气象学与海洋学

大气和海洋的运动由连续介质力学方程描述，在大尺度上需要考虑科里奥利力（地球自转效应）。

**地转平衡**：在大尺度大气运动中，压力梯度力与科里奥利力平衡：

$$-\frac{1}{\rho} \frac{\partial p}{\partial x} + f v = 0$$
$$-\frac{1}{\rho} \frac{\partial p}{\partial y} - f u = 0$$

其中 $f = 2\Omega \sin \phi$ 是科里奥利参数，$\Omega$ 是地球自转角速度（$7.27\times10^{-5}\text{ rad/s}$），$\phi$ 是纬度。

在北纬 $30^\circ$ 处：
$$f = 2 \times 7.27\times10^{-5} \times \sin 30^\circ = 7.27\times10^{-5}\text{ s}^{-1}$$

## 数值计算方法

连续介质力学方程（偏微分方程组）在大多数实际问题中无法解析求解，因此数值方法至关重要。

### 主要数值方法对比

| 方法 | 原理 | 适用场景 | 优点 | 缺点 |
|------|------|---------|------|------|
| 有限差分法 (FDM) | 用差分代替微分 | 简单几何形状 | 实现简单，理论成熟 | 复杂边界处理困难 |
| 有限元法 (FEM) | 变分原理+单元插值 | 固体力学，复杂结构 | 几何适应性强 | 对流占优问题不适用 |
| 有限体积法 (FVM) | 控制体积分 | 流体力学 | 天然守恒 | 高精度格式复杂 |
| 边界元法 (BEM) | 将偏微分方程转化为边界积分方程 | 无限域、断裂力学 | 降维，计算效率高 | 仅适用线性问题 |
| 光滑粒子法 (SPH) | 粒子无网格离散 | 大变形、自由表面流 | 无网格，自然处理大变形 | 精度和稳定性较差 |
| 格子玻尔兹曼法 (LBM) | 玻尔兹曼方程离散 | 多相流、渗流 | 并行性好 | 可压缩效应限制 |

### 有限元原理

以静力弹性问题为例，有限元法将连续域 $\Omega$ 离散为 $N$ 个单元，在每个单元内用形函数 $N_i$ 插值位移：

$$\mathbf{u}^{(e)} = \sum_{i=1}^{n} N_i \mathbf{u}_i^{(e)}$$

单元刚度矩阵：

$$\mathbf{K}^{(e)} = \int_{\Omega^{(e)}} \mathbf{B}^T \mathbf{C} \mathbf{B} d\Omega$$

其中 $\mathbf{B}$ 是应变-位移矩阵，$\mathbf{C}$ 是弹性刚度矩阵。整体刚度矩阵由单元刚度矩阵装配而成：

$$\mathbf{K} \mathbf{U} = \mathbf{F}$$

对于有100,000个节点的3D模型，每个节点3个自由度，$\mathbf{K}$ 是 $300,000 \times 300,000$ 的稀疏矩阵。现代FEM求解器利用稀疏矩阵技术可在几分钟内求解。

## 总结与前沿方向

### 本领域的关键概念回顾

| 核心概念 | 描述 |
|---------|------|
| 连续介质假设 | 将物质视为连续体，忽略微观结构 |
| 变形梯度 | 描述物质点从初始到当前构型的映射 |
| 应力张量 | 描述内力分布的二阶对称张量 |
| 守恒律 | 质量、动量、能量的守恒方程 |
| 本构关系 | 材料响应的数学模型 |
| 雷诺数 | 惯性力与粘性力的比值 |
| 边界层 | 壁面附近粘性效应显著的薄层 |
| 有限元法 | 偏微分方程的数值求解方法 |

### 当前研究前沿

1. **多尺度连续介质力学**：将微观结构信息（晶粒尺寸、位错密度）耦合到宏观连续模型中，桥接分子动力学与连续介质力学

2. **广义连续介质理论**：引入偶应力、微极理论等非经典连续介质模型，解释尺度效应（如微梁的尺寸依赖性刚度）

3. **数据驱动计算力学**：使用机器学习直接从实验数据中学习本构关系，替代传统的解析本构模型

4. **软物质力学**：研究凝胶、泡沫、液晶等软材料的非线性大变形行为，需要超弹性-粘弹性耦合本构模型

5. **湍流的高精度模拟**：直接数值模拟（DNS）和大涡模拟（LES）的算法改进，推动湍流基础理论发展

### 学习路径建议

| 阶段 | 学习内容 | 推荐资源 |
|------|---------|---------|
| 基础 | 向量分析、线性代数、偏微分方程 | 本科数学教材 |
| 入门 | 弹性力学、流体力学基础 | Timoshenko《弹性理论》、White《流体力学》 |
| 进阶 | 连续介质力学系统理论 | Lai & Krempl《连续介质力学》 |
| 高级 | 非线性连续介质力学 | Truesdell & Noll《理性力学》 |
| 计算 | 有限元方法、CFD | Hughes《有限元方法》、Ferziger《CFD》 |

---

> 连续介质力学作为连接宏观与微观的力学桥梁，是材料科学、结构工程、流体力学和多个交叉学科的理论基石。掌握其核心概念和数学工具，对于深入理解自然现象和解决工程问题具有不可替代的价值。

