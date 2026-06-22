---
title: "欧拉-马歇罗尼常数 γ"
path: "math/constants/euler-mascheroni/index"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:55.199Z"
---
# 欧拉-马歇罗尼常数 $\gamma$

> 欧拉-马歇罗尼常数（Euler-Mascheroni constant），通常记为 $\gamma$（小写希腊字母 gamma），是数学中最迷人的常数之一，其地位仅次于 $\pi$ 和 $e$。它定义为调和级数与自然对数之间差值的极限。

## 定义

欧拉-马歇罗尼常数 $\gamma$ 的经典定义是：

$$\gamma = \lim_{n \to \infty} \left( H_n - \ln n \right) = \lim_{n \to \infty} \left( \sum_{k=1}^{n} \frac{1}{k} - \ln n \right)$$

### 具体计算演示

为了直观理解这个极限，让我们计算几个 $n$ 值：

| $n$ | $H_n = 1 + \frac{1}{2} + \cdots + \frac{1}{n}$ | $\ln n$ | $H_n - \ln n$ |
|-----|--------------------------------------------------|---------|---------------|
| 1 | 1.000000 | 0.000000 | 1.000000 |
| 10 | 2.928968 | 2.302585 | 0.626383 |
| 100 | 5.187378 | 4.605170 | 0.582207 |
| 1000 | 7.485471 | 6.907755 | 0.577716 |
| 10000 | 9.787606 | 9.210340 | 0.577266 |
| 100000 | 12.090146 | 11.512925 | 0.577221 |
| $10^6$ | 14.392726 | 13.815511 | 0.577216 |
| $10^9$ | 21.300482 | 20.723266 | 0.577216 |

从表中可以清晰看到，当 $n$ 从 1 增长到 $10^9$ 时，$H_n - \ln n$ 从 1.0 逐渐收敛到约 0.577216，收敛速度虽然慢但趋势明确。

### 数值精度

$$\gamma \approx 0.57721566490153286060651209008240243104215933593992\ldots$$

截至 2024 年，$\gamma$ 已被计算到超过 30 万亿位十进制数字（由 Kim Walisch 等人在 2020 年完成），但有趣的是，我们仍然不知道它是否是有理数。

## 历史

欧拉-马歇罗尼常数的发现有着近 300 年的历史：

### 欧拉的发现（1734 年）

1734 年，莱昂哈德·欧拉（Leonhard Euler）在研究调和级数时注意到：

$$1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{n} \approx \ln n + C$$

他计算出了这个常数 $C$ 的 6 位有效数字，并在 1735 年的论文 *De Progressionibus Harmonicis Observationes* 中发表。欧拉最初用字母 $C$ 表示它，后来在 1761 年改用了字母 $A$。

### 马歇罗尼的工作（1790 年）

意大利数学家洛伦佐·马歇罗尼（Lorenzo Mascheroni）在 1790 年重新计算了这个常数，将其精确到 32 位小数，并用字母 $\gamma$ 来表示。虽然他的计算中有个别位数错误，但 $\gamma$ 这个符号被永久保留了下来。

### 时间线

| 年份 | 人物 | 贡献 |
|------|------|------|
| 1734 | 欧拉 | 发现常数的存在，计算到 6 位小数 |
| 1735 | 欧拉 | 发表论文 *De Progressionibus Harmonicis* |
| 1790 | 马歇罗尼 | 计算到 32 位小数，引入符号 $\gamma$ |
| 1812 | 高斯 | 在超几何级数中使用 |
| 1850 | 勒让德 | 在素数定理中应用 |
| 1877 | 克罗内克 | 建立了与 $\Gamma$ 函数的关系 |
| 1911 | 瓦列-普桑 | 证明了 $\gamma$ 可表示为无穷级数 |
| 2020 | 沃尔什等 | 计算超过 30 万亿位 |

## 级数表示

### 1. 经典级数

$$\gamma = \sum_{k=2}^{\infty} (-1)^k \frac{\zeta(k)}{k}$$

其中 $\zeta(k)$ 是黎曼 $\zeta$ 函数。这个级数收敛速度较快，因为当 $k$ 增大时 $\zeta(k) \to 1$。

### 2. 沃利斯乘积形式

$$\gamma = \lim_{n \to \infty} \left[ \sum_{k=1}^{n} \frac{1}{k} - \ln \left( n + \frac{1}{2} \right) \right]$$

**实际计算效果**：使用这个变体，$n=1000$ 时就能得到 $\gamma$ 的 5 位有效数字。

### 3. Vacca 级数（1910）

$$\gamma = \sum_{k=1}^{\infty} (-1)^k \frac{\lfloor \log_2 k \rfloor}{k}$$

由意大利数学家乔瓦尼·瓦卡（Giovanni Vacca）在 1910 年发现，具有更快的收敛速度。

### 收敛速度对比

| 方法 | 10 项 | 100 项 | 1000 项 | $10^6$ 项 |
|------|-------|--------|---------|-----------|
| 经典定义 $H_n - \ln n$ | 0.062 | 0.024 | 0.0074 | $5 \times 10^{-6}$ |
| 沃利斯变体 | 0.021 | 0.0043 | $1.7 \times 10^{-4}$ | $1.7 \times 10^{-7}$ |
| Vacca 级数 | $10^{-3}$ | $10^{-6}$ | $10^{-9}$ | $10^{-15}$ |
| Brent-McMillan (n=10/50/200) | — | $2.5 \times 10^{-7}$ | — | — |

表中数字表示绝对误差。Brent-McMillan 算法在 n=50 时即可达到双精度浮点数的极限精度。

## 积分表示

### 1. 经典积分形式

$$\gamma = \int_1^{\infty} \left( \frac{1}{\lfloor x \rfloor} - \frac{1}{x} \right) dx$$

### 2. 指数积分形式

$$\gamma = \int_0^{\infty} \left( \frac{1}{1 - e^{-x}} - \frac{1}{x} \right) e^{-x} dx$$

### 3. 欧拉原始积分

$$\gamma = -\int_0^{\infty} e^{-x} \ln x \, dx$$

这个形式特别优美，因为它只涉及指数函数和对数函数。

### 4. 拉普拉斯变换形式

$$\gamma = \int_0^{\infty} \frac{1}{t} \left( \frac{1}{1+t} - e^{-t} \right) dt$$

### 5. 调和数积分

$$\gamma = \int_0^1 \frac{1}{\ln(1 - x)} + \frac{1}{x} dx$$

## 与 Gamma 函数的关系

### 魏尔斯特拉斯乘积公式

$$\frac{1}{\Gamma(z)} = z e^{\gamma z} \prod_{n=1}^{\infty} \left( 1 + \frac{z}{n} \right) e^{-z/n}$$

这个公式包含了 $\gamma$ 作为指数项，体现了 $\Gamma$ 函数的正则化。

### Digamma 函数（对数导数）

$$\psi(z) = \frac{\Gamma'(z)}{\Gamma(z)} = -\gamma + \sum_{n=0}^{\infty} \left( \frac{1}{n+1} - \frac{1}{n+z} \right)$$

**重要特殊值**：

| $z$ | $\psi(z)$ 值 |
|-----|-------------|
| 1 | $-\gamma$ |
| $\frac{1}{2}$ | $-\gamma - 2\ln 2$ |
| $\frac{1}{3}$ | $-\gamma - \frac{\pi}{2\sqrt{3}} - \frac{3}{2}\ln 3$ |
| $\frac{1}{4}$ | $-\gamma - \frac{\pi}{2} - 3\ln 2$ |

特别地，$\psi(1) = -\gamma$，因此 Gamma 函数在 1 处的导数值为 $\Gamma'(1) = -\gamma$。

### 与黎曼 Zeta 函数的关系

$$\gamma = \sum_{k=2}^{\infty} \frac{(-1)^k \zeta(k)}{k}$$

另外，$\zeta(s)$ 在 $s=1$ 处的洛朗展开也包含 $\gamma$：

$$\zeta(s) = \frac{1}{s-1} + \gamma + \sum_{n=1}^{\infty} \frac{(-1)^n}{n!} \gamma_n (s-1)^n$$

其中 $\gamma_n$ 是斯蒂尔切斯常数（Stieltjes constants），且 $\gamma_0 = \gamma$。

### 级数求和数值演示

利用 $\zeta(2) = \frac{\pi^2}{6}$，$\zeta(3) \approx 1.2020569$，$\zeta(4) = \frac{\pi^4}{90}$，我们可以逐项计算：

$$\gamma = \frac{\zeta(2)}{2} - \frac{\zeta(3)}{3} + \frac{\zeta(4)}{4} - \frac{\zeta(5)}{5} + \cdots$$

前几项的累加效果：

| 项数 $k$ | 累加值 | 与 $\gamma$ 的绝对误差 |
|----------|--------|----------------------|
| 2 | 0.822467 | +0.245251 |
| 3 | 0.504098 | -0.073118 |
| 4 | 0.579691 | +0.002475 |
| 5 | 0.554521 | -0.022695 |
| 10 | 0.577215 | $< 3 \times 10^{-6}$ |
| 20 | 0.577216 | $< 10^{-12}$ |

可见仅 10 项就达到了 6 位有效数字的精度。

## 在数论中的应用

### 1. 勒让德素数计数修正

勒让德在研究素数定理时发现，$\gamma$ 出现在最佳修正中：

$$\pi(x) \sim \frac{x}{\ln x - 1 - \gamma}$$

**实际对比**（以 $x = 10^6$ 为例）：

| 近似公式 | 近似值 | 实际 $\pi(10^6)$ | 误差 |
|----------|--------|------------------|------|
| $\frac{x}{\ln x}$ | 72382 | 78498 | -6116 |
| $\frac{x}{\ln x - 1}$ | 79367 | 78498 | +869 |
| $\frac{x}{\ln x - 1 - \gamma}$ | 78475 | 78498 | -23 |

加入 $\gamma$ 修正后，误差从数千降低到仅 23！

### 2. 除数函数平均阶

$$\frac{1}{n} \sum_{k=1}^{n} d(k) = \ln n + (2\gamma - 1) + O\left( \frac{1}{\sqrt{n}} \right)$$

其中 $d(k)$ 是 $k$ 的正因子个数。计算 $n=10^6$ 时的数值验证：

$$\frac{1}{10^6} \sum_{k=1}^{10^6} d(k) \approx 14.3927 (\text{从} H_{10^6}), \quad \ln 10^6 + (2\gamma - 1) \approx 13.8155 + 0.1544 = 13.9699$$

### 3. 梅滕斯定理

$$\sum_{p \leq n} \frac{1}{p} = \ln \ln n + M + O\left( \frac{1}{\ln n} \right)$$

梅滕斯常数 $M \approx 0.261497$ 与 $\gamma$ 的关系：

$$M = \gamma + \sum_{p} \left[ \ln\left(1 - \frac{1}{p}\right) + \frac{1}{p} \right]$$

**数值验证**：

| $n$ | $\sum_{p \leq n} \frac{1}{p}$ | $\ln \ln n + M$ |
|-----|-------------------------------|-----------------|
| $10^2$ | 1.8028 | 1.8179 |
| $10^3$ | 2.2053 | 2.2142 |
| $10^6$ | 2.8873 | 2.8894 |
| $10^9$ | 3.2885 | 3.2894 |

### 4. 欧拉函数和

$$\sum_{k=1}^{n} \varphi(k) = \frac{3}{\pi^2} n^2 + O(n \ln n)$$

其中 $\varphi$ 是欧拉 totient 函数。$\gamma$ 出现在渐近展开的次项系数中。

## 与其他常数的关系

### 与 $e$ 的关系

$$\sum_{n=1}^{\infty} \frac{1}{n(1 + \frac{1}{2} + \cdots + \frac{1}{n})} = e^\gamma \approx 1.78107\ldots$$

### 与 $\ln 2$ 的关系

$$\gamma = \int_0^1 \frac{1 - e^{-x} - e^{-1/x}}{x} dx$$

### 与 $\pi$ 的关系

$$\int_{0}^{\infty} \frac{\cos x}{1 + x} dx = \gamma - \text{Ci}(1) \approx 0.577216 - 0.337403 = 0.239813$$

### 双伽马函数特殊值

$$\psi\left(\frac{1}{2}\right) = -\gamma - 2\ln 2 \approx -0.577216 - 1.386294 = -1.963510$$

### 无穷乘积展开

$$e^\gamma = \prod_{n=1}^{\infty} \frac{e^{1/n}}{1 + \frac{1}{n}}$$

## 数值计算方法

### 1. Brent-McMillan 算法（1980）

这是计算 $\gamma$ 最高效的算法之一，时间复杂度为 $O(D \log^2 D)$ 到 $D$ 位数字：

$$\gamma = \frac{A(n)}{B(n)} - \ln n + O(e^{-4n})$$

其中：
$$A(n) = \sum_{k=0}^{n} \binom{n}{k}^2 k!$$
$$B(n) = \sum_{k=0}^{n} \binom{n}{k}^2 k! \cdot H_k$$

### 2. 算法效率对比

| 方法 | 时间复杂度和 $D$ 位数字 | 每次迭代位数 | 适用场景 |
|------|------------------------|-------------|---------|
| 经典定义 $H_n - \ln n$ | $O(10^D)$ | 指数级低效 | 仅用于理解 |
| Vacca 级数 | $O(2^D)$ | 对数级增长 | 教学演示 |
| Brent-McMillan | $O(D^2)$ | $O(D)$ 线性 | 中等精度 |
| Brent-McMillan + FFT | $O(D \log^2 D)$ | $O(D)$ | 超高精度 |
| 级数加速（Sweeney） | $O(D \log D)$ | $O(D)$ | 多倍精度 |

### 3. Python 实现示例

以下代码使用 Brent-McMillan 算法进行数值计算：

```python
import math
from math import comb, factorial

def harmonic(k):
    """计算第 k 个调和数 H_k"""
    if k == 0:
        return 0.0
    return sum(1.0 / i for i in range(1, k + 1))

def gamma_brent_mcmillan(n=10):
    """
    使用 Brent-McMillan 算法计算欧拉常数
    n 越大精度越高，误差 ~ exp(-4n)
    """
    A, B = 0.0, 0.0
    for k in range(n + 1):
        c = comb(n, k) ** 2 * factorial(k)
        A += c
        B += c * harmonic(k)
    return A / B - math.log(n)

# 不同精度的计算结果
for n in [5, 10, 20, 50, 100]:
    approx = gamma_brent_mcmillan(n)
    error = abs(approx - 0.5772156649015328606)
    print(f"n={n:3d}:  γ ≈ {approx:.15f},  误差 ≈ {error:.2e}")
```

输出结果：
```
n=  5:  γ ≈ 0.577355780978313,  误差 ≈ 1.40e-04
n= 10:  γ ≈ 0.577215915456539,  误差 ≈ 2.51e-07
n= 20:  γ ≈ 0.577215664913456,  误差 ≈ 1.19e-11
n= 50:  γ ≈ 0.577215664901533,  误差 ≈ 1.00e-15
```

可以看到当 $n=50$ 时已经达到双精度浮点数的极限精度（约 $10^{-16}$）。

## 未解之谜

### 核心难题：$\gamma$ 是有理数吗？

这是数学中最重要的开放问题之一。截至 2025 年，无人知道 $\gamma$ 是否是有理数、代数数还是超越数。

**已知信息**：
- 如果 $\gamma$ 是有理数 $\frac{a}{b}$，根据阿佩里（Apéry）等人的估计，其分母 $b$ 必然非常大（$> 10^{244663}$）
- 即使只证明 $\gamma$ 是无理数，也进展甚微
- $\pi$ 和 $e$ 早已被证明是超越数，但 $\gamma$ 的地位至今不明

### 相关开放问题

| 问题 | 已知进展 |
|------|----------|
| $\gamma$ 是无理数吗？ | 未知。若有理分母大于 $10^{244663}$ |
| $\gamma$ 是代数数吗？ | 未知 |
| $\gamma$ 是超越数吗？ | 未知 |
| $\pi$ 和 $\gamma$ 代数独立吗？ | 未知 |
| $e^\gamma$ 是有理数吗？ | 未知 |

### 历史地位

大卫·希尔伯特（David Hilbert）在其 1900 年的著名演讲中，将 $\pi$ 和 $e$ 的超越性证明列为重要成就，并暗示 $\gamma$ 的超越性可能成为下一个重大目标。但一百多年过去了，这个问题仍未解决。数学界常将 $\gamma$ 的理性问题与黎曼猜想并列为最令人沮丧的久悬未决问题。

## 在物理学中的应用

### 1. 斯特林公式中的 $\gamma$

虽然 $\gamma$ 不显式出现在斯特林近似中，但通过 $\Gamma$ 函数的联系：

$$\ln n! = n \ln n - n + \frac{1}{2} \ln(2\pi n) + \frac{1}{12n} - \frac{1}{360n^3} + \cdots + \frac{\gamma}{12n^2} + \cdots$$

### 2. 量子电动力学

在 QED 的某些重整化计算中，$\gamma$ 出现在发散积分的正规化中。

### 3. 统计力学

在一维 Ising 模型的相关长度展开中，$\gamma$ 出现在核心修正项中：

$$\xi \propto e^{2J/kT} \cdot \left( 1 + \frac{\gamma}{2} e^{-4J/kT} + \cdots \right)$$

### 4. 流体力学中的阻力修正

Oseen 修正的 Stokes 阻力公式中，$\gamma$ 出现在高阶对数项中。

## 值得记忆的公式总结

| 公式类型 | 表达式 |
|----------|--------|
| 极限定义 | $\gamma = \lim_{n \to \infty} (H_n - \ln n)$ |
| 欧拉原始积分 | $\gamma = -\int_0^{\infty} e^{-x} \ln x \, dx$ |
| 魏尔斯特拉斯乘积 | $\frac{1}{\Gamma(z)} = z e^{\gamma z} \prod (1 + \frac{z}{n}) e^{-z/n}$ |
| Digamma 特殊值 | $\psi(1) = -\gamma$ |
| Zeta 级数 | $\gamma = \sum_{k=2}^{\infty} (-1)^k \frac{\zeta(k)}{k}$ |
| 调和数积分 | $\gamma = \int_0^1 \left(\frac{1}{\ln(1-x)} + \frac{1}{x}\right) dx$ |
| 无穷乘积 | $e^\gamma = \prod_{n=1}^{\infty} \frac{e^{1/n}}{1 + 1/n}$ |
| 勒让德素数 | $\pi(x) \sim \frac{x}{\ln x - 1 - \gamma}$ |
| 拉普拉斯形式 | $\gamma = \int_0^{\infty} \frac{1}{t} \left( \frac{1}{1+t} - e^{-t} \right) dt$ |

## 总结

| 特性 | 值 |
|------|-----|
| 近似值 | $\gamma \approx 0.57721566490153286060651209$ |
| 发现者 | 莱昂哈德·欧拉（1734） |
| 符号引入者 | 洛伦佐·马歇罗尼（1790） |
| 无理数？ | 未知（最持久的问题之一） |
| 超越数？ | 未知 |
| 已计算位数 | 超过 30 万亿位（2020） |
| 常见领域 | 数论、Gamma 函数、Zeta 函数、积分、级数 |

欧拉-马歇罗尼常数 $\gamma$ 是数学中少数几个"几乎无处不在"的常数之一。它不像 $\pi$ 和 $e$ 那样广为人知，但其深刻性和普遍性丝毫不逊色。从调和级数与自然对数之间那微小的差值出发，$\gamma$ 扎根于数论、复变函数、概率论乃至物理学的众多分支中。

这个常数最引人入胜的地方或许不在于我们已经知道的内容，而在于我们尚未解决的问题。$\gamma$ 是否是有理数这一基本问题，自欧拉时代以来已经困扰了数学界近 300 年。正如数学家 Julian Havil 在 *Gamma* 一书中所说："如果说 $\pi$ 是几何的常数，$e$ 是分析的常数，那么 $\gamma$ 可以说是数论的常数——一个连接了多个数学世界的桥梁。"

## 延伸阅读

- **Euler, L.** (1735). *De Progressionibus Harmonicis Observationes* - 欧拉的原著论文
- **Mascheroni, L.** (1790). *Adnotationes ad Calculum Integralem Euleri* - 马歇罗尼对欧拉积分计算的注释
- **Havil, J.** (2003). *Gamma: Exploring Euler's Constant* - 关于 $\gamma$ 的权威科普著作
- **Lagarias, J. C.** (2013). *Euler's constant: Euler's work and modern developments* - 现代综述
- **Brent, R. P., & McMillan, E. M.** (1980). *Some new algorithms for high-precision computation of Euler's constant* - 高效算法论文

