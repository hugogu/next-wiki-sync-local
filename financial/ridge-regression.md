---
title: "Ridge Regression"
path: "financial/ridge-regression"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:19.343Z"
---
# Ridge Regression

**岭回归**（Ridge Regression）是一种正则化的线性回归方法，通过 L2 正则化防止过拟合，是量化交易中最常用的简单模型之一。

## 定义

标准线性回归：

$$\min_{\beta} \sum_{i=1}^n (y_i - \mathbf{x}_i^T \beta)^2$$

岭回归（L2 正则化）：

$$\min_{\beta} \sum_{i=1}^n (y_i - \mathbf{x}_i^T \beta)^2 + \lambda \|\beta\|_2^2$$

其中：
- $\beta$：回归系数
- $\lambda \geq 0$：正则化强度（超参数）
- $\|\beta\|_2^2 = \sum_{j=1}^p \beta_j^2$：L2 范数

## 解析解

$$\hat{\beta}_{ridge} = (X^T X + \lambda I)^{-1} X^T y$$

与标准 OLS 解对比：

$$\hat{\beta}_{OLS} = (X^T X)^{-1} X^T y$$

岭回归通过添加 $\lambda I$ 改善矩阵条件数，解决多重共线性问题。

## 几何解释

### 约束形式

等价于：

$$\min_{\beta} \sum_{i=1}^n (y_i - \mathbf{x}_i^T \beta)^2 \quad \text{s.t.} \quad \|\beta\|_2^2 \leq t$$

### 可视化

- 损失函数：椭圆（等高线）
- 约束区域：圆形（L2 球）
- 解：椭圆与圆的切点

## 正则化路径

随着 $\lambda$ 增大：

| $\lambda$ | 效果 |
|-----------|------|
| $\lambda = 0$ | 标准 OLS，无正则化 |
| $\lambda \to \infty$ | 所有系数趋于 0 |
| 最优 $\lambda$ | 偏差-方差权衡最优 |

### 选择最优 $\lambda$

常用方法：
- 交叉验证（Cross-Validation）
- 留一法（Leave-One-Out）
- GCV（Generalized Cross-Validation）

## 量化交易中的应用

### 1. 因子模型

$$r_i = \beta_0 + \beta_1 \text{MKT}_i + \beta_2 \text{HML}_i + \beta_3 \text{SMB}_i + \epsilon_i$$

岭回归防止因子间多重共线性导致的系数不稳定。

### 2. 统计套利

配对交易中的价差回归：

$$\text{Spread}_t = \alpha + \beta \cdot \text{Price}_t^{(A)} - \text{Price}_t^{(B)} + \epsilon_t$$

### 3. 收益率预测

$$r_{t+1} = \beta_0 + \sum_{j=1}^p \beta_j f_{j,t} + \epsilon_{t+1}$$

其中 $f_{j,t}$ 是第 $j$ 个因子在时刻 $t$ 的值。

## 优点与局限

### 优点

- **简单**：闭式解，计算高效
- **稳定**：正则化防止过拟合
- **可解释**：系数直接反映因子重要性
- **快速**：适合高频实时计算

### 局限

- **线性假设**：无法捕捉非线性关系
- **特征选择**：不能自动筛选特征（所有特征保留）
- **结构性缺陷**：只能看见大特征值方向（macro beta）
- ** regime shift 敏感**：系数不稳定

## 与 Lasso 的对比

| 特性 | Ridge (L2) | Lasso (L1) |
|------|-----------|-----------|
| 正则化 | $\lambda \|\beta\|_2^2$ | $\lambda \|\beta\|_1$ |
| 解的形状 | 圆形约束 | 菱形约束 |
| 特征选择 | 否（所有系数非零） | 是（部分系数为零） |
| 多重共线性 | 处理良好 | 处理一般 |
| 计算 | 闭式解 | 需要迭代优化 |
| 量化适用性 | 高（因子共存） | 中（特征筛选） |

## 原文案例

> "去，给老子整一个 ridge regression，只要做一件事：long apple，short tesla，然后根据历史 volatility 简单做个 vol-scale。"

这个 lazy QR 用 10 行 Python 的 ridge regression 上线，刚好赶上 tech sector 暴涨，躺赚 5%。

**为什么能赢？**

不是因为 ridge regression 正确，而是因为：
1. 足够简单，简单到连犯错都显得平庸且安全
2. 刚好赶上市场 beta 方向
3. 黑天鹅亏了可以说"这是 systemic risk"

## 相关概念

- [Vol-Scale](/zh/financial/vol-scale)
- [SNR (Signal-to-Noise Ratio)](/zh/financial/snr)
- [Regime Shift](/zh/financial/regime-shift)
- [Preconditioner](/zh/financial/preconditioner)

---

*创建于：2026-06-11*
*来源：栀染《量化交易的深度学习困境》
