---
title: "真空介电常数 ε₀"
path: "physics/constants/vacuum-permittivity/index"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:58.532Z"
---
# 真空介电常数 $\varepsilon_0$：电磁场度量的基石

> **真空介电常数（vacuum permittivity）**，又称真空电容率或电常数，符号 $\varepsilon_0$，是电磁学中最基本的物理常数之一。它描述了真空对电场的"容受"能力，在库仑定律、麦克斯韦方程组中扮演着关键角色，并与真空磁导率 $\mu_0$、光速 $c$ 通过精确关系 $\varepsilon_0 \mu_0 = 1/c^2$ 紧密相连。本文系统阐述 $\varepsilon_0$ 的定义、物理意义、数值演变、测量方法及其在现代物理学和工程中的应用。

---

## 1. 基本定义与数值

### 1.1 精确定义值

在国际单位制（SI）中，$\varepsilon_0$ 的数值由真空中光速 $c$ 和真空磁导率 $\mu_0$ 通过以下关系确定：

$$
\varepsilon_0 = \frac{1}{\mu_0 c^2}
$$

其中 $c = 299\,792\,458\ \text{m/s}$（精确定义值），$\mu_0 = 4\pi \times 10^{-7}\ \text{N/A}^2$（精确定义值，2019年前）。

因此 $\varepsilon_0$ 的精确值为：

$$
\varepsilon_0 = \frac{1}{4\pi \times 10^{-7} \times (299\,792\,458)^2} \approx 8.854\,187\,817\ldots \times 10^{-12}\ \text{F/m}
$$

**数值速记**：$\varepsilon_0 \approx 8.85 \times 10^{-12}\ \text{F/m}$

### 1.2 常用等价单位

| 单位制 | 数值 | 说明 |
|--------|------|------|
| SI（基础单位） | $8.854\,187\,817\ldots \times 10^{-12}\ \text{F/m}$ | 法拉/米 |
| 高斯单位制 | $1/(4\pi)$ | CGS制中 $\varepsilon_0 = 1$ 经有理化后 |
| 自然单位制 | $1$ | 设 $\varepsilon_0 = 1, c = 1$ |
| 电子伏特体系 | $5.526 \times 10^7\ \text{eV}^2/\text{m}$ | 高能物理常用 |

---

## 2. 物理意义

### 2.1 电场"容纳"能力的度量

$\varepsilon_0$ 的物理本质可以通过两个角度理解：

**宏观视角**：真空介电常数衡量了真空在电场作用下极化（尽管真空无法真正极化）的能力。数值越大，说明相同的电荷分布在真空中产生越弱的电场强度。

**微观视角**：在量子电动力学（QED）中，真空并非绝对空无一物，而是充满了虚粒子对。$\varepsilon_0$ 反映了真空对电磁相互作用的"介质响应"。量子修正表明，真空本身具有非线性极化效应（Schwinger效应），但 $\varepsilon_0$ 是这些效应的经典极限值。

### 2.2 与 $\mu_0$ 和 $c$ 的关系

这一关系揭示了电磁学与光学的深刻联系：

$$
c = \frac{1}{\sqrt{\varepsilon_0 \mu_0}}
$$

> **历史背景**：麦克斯韦在 1864 年推导出电磁波方程时发现，电磁波在真空中的传播速度恰好等于 $\frac{1}{\sqrt{\varepsilon_0 \mu_0}}$。代入当时已知的 $\varepsilon_0$ 和 $\mu_0$ 实验值，得到的数值 $3.107 \times 10^8\ \text{m/s}$ 与菲索实验测定的光速 $3.14 \times 10^8\ \text{m/s}$ 惊人地吻合，促使麦克斯韦大胆预言"光就是电磁波"。

### 2.3 库仑定律中的角色

在真空中两个点电荷 $q_1$、$q_2$ 相距 $r$ 时的静电力为：

$$
F = \frac{1}{4\pi\varepsilon_0} \cdot \frac{|q_1 q_2|}{r^2}
$$

这里的 $1/(4\pi\varepsilon_0)$ 因子源于 SI 单位制的有理化设计——引入 $4\pi$ 是为了让涉及球对称的公式（如高斯定律）不含 $4\pi$，而将 $4\pi$ 集中在库仑定律中。

**具体数值例子**：两个 $1\ \mu\text{C}$ 的电荷相距 $1\ \text{m}$

$$
F = \frac{1}{4\pi \times 8.85 \times 10^{-12}} \cdot \frac{(10^{-6})^2}{1^2}
  = 8.99 \times 10^9 \cdot 10^{-12} \approx 0.009\ \text{N}
$$

这个力大约相当于 $0.9$ 克物体的重力，对于微库仑级别的电荷来说相当可观。

### 2.4 平行板电容器的例子

一个面积为 $A$、间距为 $d$ 的真空平行板电容器的电容为：

$$
C = \varepsilon_0 \frac{A}{d}
$$

**数值计算**：一个 $1\ \text{m}^2$ 的极板，间距 $1\ \text{mm}$

$$
C = 8.85 \times 10^{-12} \times \frac{1}{0.001} = 8.85 \times 10^{-9}\ \text{F} \approx 8.85\ \text{nF}
$$

这个数值直观地告诉你：即使在真空条件下，$1\ \text{m}^2$ 的大面积极板也只能产生纳法级别的电容。

---

## 3. 在麦克斯韦方程组中的核心作用

$\varepsilon_0$ 在麦克斯韦方程组的微分形式中出现了两次：

| 方程 | 数学形式 | $\varepsilon_0$ 的角色 |
|------|----------|----------------------|
| 高斯定律（电场） | $\nabla \cdot \mathbf{E} = \dfrac{\rho}{\varepsilon_0}$ | 将电荷密度与电场散度关联 |
| 安培-麦克斯韦定律 | $\nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0\varepsilon_0 \dfrac{\partial \mathbf{E}}{\partial t}$ | $\mu_0\varepsilon_0$ 出现在位移电流项中 |

### 3.1 高斯定律中的 $\varepsilon_0$

高斯定律表明，闭合曲面上的电通量仅与内部净电荷有关：

$$
\oint_S \mathbf{E} \cdot d\mathbf{A} = \frac{Q_{\text{enc}}}{\varepsilon_0}
$$

**数值例子**：一个点电荷 $Q = 1\ \text{nC}$ 被一个半径为 $10\ \text{cm}$ 的球面包围，球面上的电通量为：

$$
\Phi_E = \frac{10^{-9}}{8.85 \times 10^{-12}} \approx 113\ \text{N·m}^2/\text{C}
$$

### 3.2 位移电流与 $\varepsilon_0$

在安培-麦克斯韦定律中，$\varepsilon_0 \frac{\partial \mathbf{E}}{\partial t}$ 项称为位移电流密度。这是麦克斯韦的最重要贡献之一——它预言了电磁波的存在，也解决了电容器充放电时电流连续性矛盾。

> **经典思想实验**：考虑一个正在充电的平行板电容器。在连接导线上有传导电流 $I$，但电容器极板之间并无传导电流。麦克斯韦指出，极板间的电场变化率 $\partial \mathbf{E} / \partial t$ 会产生位移电流 $\varepsilon_0 \partial \mathbf{E} / \partial t$ 来"接续"电路。正是这一项使安培定律自洽，并推导出波动方程。

---

## 4. $\varepsilon_0$ 与精细结构常数 $\alpha$

$\varepsilon_0$ 通过精细结构常数 $\alpha$ 与量子电动力学相连：

$$
\alpha = \frac{e^2}{4\pi\varepsilon_0 \hbar c} \approx \frac{1}{137.036}
$$

其中 $e$ 是元电荷，$\hbar$ 是约化普朗克常数。

| 量 | 符号 | 数值 |
|----|------|------|
| 元电荷 | $e$ | $1.602\,176\,634 \times 10^{-19}\ \text{C}$ |
| 约化普朗克常数 | $\hbar$ | $1.054\,571\,817\ldots \times 10^{-34}\ \text{J·s}$ |
| 精细结构常数 | $\alpha$ | $7.297\,352\,5693(11) \times 10^{-3}$ |
| $\varepsilon_0$ | | $8.854\,187\,8128(13) \times 10^{-12}\ \text{F/m}$（2019后） |

**数值验证**：代入 $\varepsilon_0 \approx 8.854 \times 10^{-12}\ \text{F/m}$，

$$
\alpha = \frac{(1.602 \times 10^{-19})^2}{4\pi \times 8.854 \times 10^{-12} \times 1.055 \times 10^{-34} \times 3 \times 10^8} \approx \frac{1}{137}
$$

精细结构常数是量子电动力学中最重要的无量纲常数，其精确值来源于 $\varepsilon_0$、$e$、$h$、$c$ 的组合。

---

## 5. 2019 年 SI 重新定义的影响

### 5.1 重新定义前后对比

2019 年 5 月 20 日，国际单位制进行了历史性改革——千克、安培、开尔文、摩尔全部改用基本物理常数定义。

| 时期 | $\varepsilon_0$ 状态 | 定义基础 | 相对标准不确定度 |
|------|---------------------|----------|-----------------|
| 1948-2019 | **精确值** | $\varepsilon_0 = 1/(\mu_0 c^2)$，$\mu_0 = 4\pi\times 10^{-7}$ | 零（定义值） |
| 2019 后 | **实验测量值** | $\varepsilon_0 = \dfrac{e^2}{2 h c \alpha}$，$\alpha$ 由实验测量 | $1.5 \times 10^{-10}$ |

**关键变化**：2019 年之前，$\mu_0$ 是精确定义值，因此 $\varepsilon_0$ 也是精确值。2019 年之后，安培的定义改为基础电荷 $e$，$\mu_0$ 不再是精确值，$\varepsilon_0$ 也随之获得微小但非零的不确定度。

### 5.2 新数值

$$
\varepsilon_0 = 8.854\,187\,8128(13) \times 10^{-12}\ \text{F/m}
$$

括号中的 $(13)$ 表示末两位数字的标准不确定度为 $13$，即：
- 值的范围为：$8.854\,187\,8128 \pm 0.000\,000\,0013 \times 10^{-12}\ \text{F/m}$
- 相对标准不确定度：$1.5 \times 10^{-10}$

这个不确定度极小（约十亿分之一），对绝大多数工程应用没有实际影响，但从理论上 $\varepsilon_0$ 从"精确常数"变成了"测量导出量"。

---

## 6. 历史测量方法

### 6.1 电动力学方法（历史途径）

在 SI 有理化之前，$\varepsilon_0$ 需要通过实验测定。主要方法有三种：

**方法一：电容测量法**

制作精确几何尺寸的平行板电容器或圆柱电容器，测量其电容 $C$，然后从 $C = \varepsilon_0 A/d$（平行板）或 $C = 2\pi\varepsilon_0 L / \ln(b/a)$（圆柱）反推 $\varepsilon_0$。

**具体步骤**：
1. 精密加工两个平行金属板，精确测量面积 $A$ 和间距 $d$
2. 在真空中用电容桥测量电容值 $C$
3. 计算 $\varepsilon_0 = C d / A$

**误差来源**：边缘效应（fringing fields）是主要误差源，需要复杂的修正计算。

**方法二：静电力天平法**

用精密天平直接测量两个带电板之间的静电力：

$$
F = \frac{1}{2\varepsilon_0} \left(\frac{Q}{A}\right)^2 A = \frac{Q^2}{2\varepsilon_0 A}
$$

**方法三：基于 $\mu_0$ 和 $c$ 的间接法**

这是最精确的方法——测量光速 $c$ 和 $\mu_0$，然后用 $\varepsilon_0 = 1/(\mu_0 c^2)$ 计算。

### 6.2 现代测量精度演进

| 年份 | 测量者 | 方法 | $\varepsilon_0$ 值 ($10^{-12}$ F/m) | 不确定度 |
|------|--------|------|-----------------------------------|---------|
| 1873 | Maxwell | 理论推导 | 约 8.85 | 粗估 |
| 1900 | Rosa & Dorsey | 电容桥 | 8.855 | $10^{-4}$ |
| 1940s | 多个实验室 | 改进电容 | 8.854 | $10^{-5}$ |
| 1970s | NBS | 计算电容 | 8.854 187 | $10^{-7}$ |
| 1983 | SI定义 | $c$ 精确化 | 8.854 187 817 | 精确值 |
| 2019 | CODATA | $e$ 重新定义 | 8.854 187 8128(13) | $1.5 \times 10^{-10}$ |

---

## 7. 工程应用中的 $\varepsilon_0$

### 7.1 介电常数与相对介电常数

在工程中更常用的是相对介电常数 $\varepsilon_r$：

$$
\varepsilon = \varepsilon_0 \varepsilon_r
$$

常见材料的相对介电常数：

| 材料 | $\varepsilon_r$ | $\varepsilon = \varepsilon_0 \varepsilon_r$ (F/m) |
|------|----------------|---------------------------------------------------|
| 真空 | 1 | $8.854 \times 10^{-12}$ |
| 空气（1 atm） | 1.00059 | $8.859 \times 10^{-12}$ |
| 聚四氟乙烯（PTFE） | 2.1 | $1.859 \times 10^{-11}$ |
| 玻璃 | 4-10 | $(3.5\text{-}8.9) \times 10^{-11}$ |
| 纯水（20°C） | 80.1 | $7.09 \times 10^{-10}$ |
| 钛酸锶 | 310 | $2.74 \times 10^{-9}$ |
| 钛酸钡 | 1200-10000 | $(1.1\text{-}8.9) \times 10^{-8}$ |

### 7.2 传输线特性阻抗

同轴电缆的特性阻抗 $Z_0$ 由 $\varepsilon_0 \varepsilon_r$ 决定：

$$
Z_0 = \frac{1}{2\pi} \sqrt{\frac{\mu_0 \mu_r}{\varepsilon_0 \varepsilon_r}} \cdot \ln\frac{b}{a}
$$

其中 $a$、$b$ 分别为内外导体半径。

**实例**：标准的 RG-58 同轴电缆，内径 $0.9\ \text{mm}$，外径 $2.95\ \text{mm}$，填充 PE（$\varepsilon_r = 2.3$）：

$$
Z_0 \approx \frac{138}{\sqrt{2.3}} \log_{10}\frac{2.95}{0.9} \approx 50\ \Omega
$$

这就是为什么 $50\ \Omega$ 和 $75\ \Omega$ 成为射频工程中的标准特性阻抗——它们直接源于 $\varepsilon_0$ 和 $\mu_0$ 的组合和实用几何尺寸。

### 7.3 电容器的设计公式

不同几何形状的电容公式：

| 类型 | 公式 | 参数说明 |
|------|------|----------|
| 平行板 | $C = \varepsilon_0 \varepsilon_r \dfrac{A}{d}$ | $A$=面积, $d$=板间距 |
| 圆柱 | $C = 2\pi \varepsilon_0 \varepsilon_r \dfrac{L}{\ln(b/a)}$ | $b$=外径, $a$=内径, $L$=长度 |
| 球形 | $C = 4\pi \varepsilon_0 \varepsilon_r \dfrac{ab}{b-a}$ | $a$=内球径, $b$=外球径 |

**设计例子**：需要制作一个 $10\ \mu\text{F}$ 的电容器。如果使用钛酸钡（$\varepsilon_r = 2000$），极板厚度 $0.1\ \text{mm}$：

$$
A = \frac{Cd}{\varepsilon_0 \varepsilon_r} = \frac{10 \times 10^{-6} \times 0.1 \times 10^{-3}}{8.85 \times 10^{-12} \times 2000} \approx 0.0565\ \text{m}^2
$$

即每层约 $24\ \text{cm} \times 24\ \text{cm}$，多层叠片即可实现小型化。

---

## 8. 不同单位制中的 $\varepsilon_0$

### 8.1 高斯单位制（CGS）

在高斯单位制中，库仑定律的形式不同：

$$
F = \frac{q_1 q_2}{r^2}
$$

这里 $\varepsilon_0 = 1$（无量纲），因此 $\varepsilon_0$ 实际上"消失"了。但代价是电流和电荷的单位与力学单位的关系变复杂——安培的定义不再自然。

### 8.2 Heaviside-Lorentz 单位制

在有理化高斯单位制中：

$$
F = \frac{1}{4\pi} \frac{q_1 q_2}{r^2}
$$

此时 $\varepsilon_0 = 1$，但库仑定律中引入 $4\pi$ 因子。这在高能物理和量子场论中更常用。

### 8.3 三种单位制对比

| 特性 | SI | 高斯（CGS） | Heaviside-Lorentz |
|------|-----|------------|-------------------|
| $\varepsilon_0$ | $8.85\times10^{-12}\ \text{F/m}$ | $1$ | $1$ |
| 库仑定律 | $F = \frac{q_1 q_2}{4\pi\varepsilon_0 r^2}$ | $F = \frac{q_1 q_2}{r^2}$ | $F = \frac{q_1 q_2}{4\pi r^2}$ |
| 麦克斯韦方程 | 包含 $\varepsilon_0, \mu_0$ | 简化形式 | 对称形式 |
| 电荷单位 | 库仑（C） | esu | 混合 |
| 应用领域 | 工程、日常物理 | 理论物理教材 | 高能物理、QED |

---

## 9. 关键公式速查表

| 物理场景 | 公式 | $\varepsilon_0$ 出现位置 |
|----------|------|------------------------|
| 点电荷电场 | $\mathbf{E} = \dfrac{q}{4\pi\varepsilon_0 r^2} \hat{\mathbf{r}}$ | 分母系数 |
| 点电荷电势 | $V = \dfrac{q}{4\pi\varepsilon_0 r}$ | 分母系数 |
| 电偶极子力矩 | $\boldsymbol{\tau} = \mathbf{p} \times \mathbf{E}$ | 隐含在电场中 |
| 静电能密度 | $u = \dfrac{1}{2} \varepsilon_0 E^2$ | 系数 |
| 电磁波波阻抗 | $Z_0 = \sqrt{\dfrac{\mu_0}{\varepsilon_0}} \approx 377\ \Omega$ | 关键参数 |
| 位移电流密度 | $\mathbf{J}_d = \varepsilon_0 \dfrac{\partial \mathbf{E}}{\partial t}$ | 系数 |

**数值计算**：自由空间波阻抗

$$
Z_0 = \sqrt{\frac{\mu_0}{\varepsilon_0}} = \sqrt{\frac{4\pi \times 10^{-7}}{8.854 \times 10^{-12}}} \approx 376.73\ \Omega \approx 377\ \Omega
$$

这就是为什么射频工程中 $377\ \Omega$ 是一个重要的特征阻抗值——它代表了自由空间的电磁波阻抗。

---

## 10. 常见误解澄清

### 误解 1：$\varepsilon_0$ 描述真空的"极化"

真空本质上是空的，不存在原子或分子可极化。$\varepsilon_0$ 是 SI 单位制的**定义性常数**，而非真空性质的度量。在自然单位制中 $\varepsilon_0 = 1$，真空并非失去了"介电"性质，只是度量尺度变了。

### 误解 2：$\varepsilon_0$ 是实验测量值

2019 年之前，$\varepsilon_0$ 是精确定义值（源于 $\mu_0$ 和 $c$ 的定义），并非测量值。2019 年后它有了微小不确定度，但对工程实践没有可察觉的影响。

### 误解 3：真空介电常数一定很小

$8.85 \times 10^{-12}$ 看起来极小，但这是法/米的单位尺度导致的。如果使用另一种单位制（如 CGS），$\varepsilon_0 = 1$。数值的大小取决于你选择的度量体系——法拉本身就定义了非常大的电容单位。

---

## 11. 实验验证与近代精度

### 11.1 CODATA 最新推荐值

根据 CODATA 2018 调整：

```
ε₀ = 8.854 187 8128(13) × 10⁻¹² F·m⁻¹
相对标准不确定度: 1.5 × 10⁻¹⁰
```

### 11.2 与 $\mu_0$、$c$、$\alpha$ 的关系图

```
                     c = 299,792,458 m/s (精确)
                          |
                    ┌─────┴─────┐
                    |           |
                 μ₀ = 4π×10⁻⁷  ε₀ = 1/(μ₀c²)
                 (2019前精确)   (2019前精确)
                    |           |
                    └─────┬─────┘
                          |
                    α = e²/(4πε₀ħc)
                    ──────────────
                 2019年后：
                 e已定义 ⇒ ε₀有不确定度 ⇒ μ₀有不确定度
```

---

## 12. 总结

真空介电常数 $\varepsilon_0$ 虽然只是一个数值约 $8.85 \times 10^{-12}$ 的常数，但它贯穿了整个电磁学大厦：

1. **定义基础**：与 $c$ 和 $\mu_0$ 构成 SI 电磁单位制的三根支柱
2. **核心角色**：出现在库仑定律、麦克斯韦方程组中，是电磁学的基准常数
3. **跨领域连接**：通过精细结构常数 $\alpha$ 将电磁学与量子力学相连
4. **工程价值**：是电容器设计、传输线阻抗、天线理论的直接基础
5. **历史演进**：从实验测量值（1948前）到定义值（1948-2019），再到精密测量值（2019后），反映了计量学的发展轨迹

理解 $\varepsilon_0$，不仅是记住一个数值，更是理解整个电磁理论体系和 SI 单位制的逻辑结构。对于一个从事电子工程、射频通信或物理研究的从业者而言，$\varepsilon_0$ 的物理意义远比它的数值重要得多。

---

## 参考与延伸阅读

- CODATA 2018: Recommended values of the fundamental physical constants
- Jackson, J.D. (1998). *Classical Electrodynamics*, 3rd ed. Wiley
- NIST: The International System of Units (SI) - 2019 redefinition
- Griffiths, D.J. (2017). *Introduction to Electrodynamics*, 4th ed.
- 真空磁导率 $\mu_0$ → 见 [physics/constants/vacuum-permeability](/physics/constants/vacuum-permeability/index)
- 精细结构常数 $\alpha$ → 见 [physics/constants/fine-structure](/physics/constants/fine-structure/index)
- 光速 $c$ → 见 [physics/constants/speed-of-light](/physics/constants/speed-of-light/index)

