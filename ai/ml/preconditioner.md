---
title: "Preconditioner"
path: "ai/ml/preconditioner"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:25.117Z"
---
# Preconditioner

**预处理器**（Preconditioner）是优化算法中的关键技术，用于改善问题的条件数，加速收敛或平衡不同方向的学习速度。

## 基本思想

在标准梯度下降中：

$$\theta_{t+1} = \theta_t - \eta \nabla L(\theta_t)$$

不同参数方向的收敛速度可能差异巨大（如 spectral bias 所述）。Preconditioner 通过引入矩阵 $P$ 来修正：

$$\theta_{t+1} = \theta_t - \eta P^{-1} \nabla L(\theta_t)$$

## 金融量化中的应用

### 目标：拉平 NTK 谱上学习速度

在 NTK 框架下，理想情况下希望所有特征方向的学习速度相同：

$$P = K^{1/2}$$

使得变换后的 NTK：

$$\tilde{K} = P^{-1/2} K P^{-1/2} = I$$

所有特征值变为 1，学习速度完全均衡。

### 实际挑战

1. **计算成本**：精确计算 $K^{1/2}$ 对于大规模网络不可行
2. **在线估计**：需要实时估计 preconditioner，因为市场 drift 导致最优 $P$ 时变
3. **噪声鲁棒性**：梯度噪声会影响 preconditioner 的估计

### 近似方法

| 方法 | 公式 | 优缺点 |
|------|------|--------|
| 对角近似 | $P = \text{diag}(\nabla^2 L)$ | 计算简单，但忽略方向耦合 |
| Adam/AdamW | $P \approx \text{diag}(\mathbb{E}[g^2])$ | 自适应，但非 spectrally-aware |
| 自然梯度 | $P = \mathbb{E}[\nabla f \nabla f^T]$ | 考虑方向耦合，计算昂贵 |
| Spectrally-Aware | $P = K^{1/2}$ | 理想但需近似 |

## 量化交易中的特殊需求

### 1. 在线估计（Online Estimation）

市场 regime 变化快，preconditioner 必须实时更新：

$$P_t = \alpha P_{t-1} + (1-\alpha) \hat{K}_t$$

### 2. 噪声投影

梯度噪声主导方向需要被投影掉：

$$\tilde{g} = g - \text{proj}_{\text{noise}}(g)$$

### 3. 交易成本约束

preconditioner 不能导致过度交易（考虑 slippage）：

$$\text{trading cost} \leq \text{expected alpha}$$

## 与标准优化的对比

| 场景 | 标准 SGD | Preconditioned SGD |
|------|----------|-------------------|
| 图像识别 | 足够 | 加速收敛 |
| NLP | Adam 足够 | 可能过拟合 |
| 金融量化 | **失效**（spectral bias） | **必要**（拉平学习速度） |

## 相关概念

- [NTK (Neural Tangent Kernel)](/zh/concepts/ntk)
- [Spectral Bias](/zh/concepts/spectral-bias)
- [Online Estimation](/zh/concepts/online-estimation)

---

*创建于：2026-06-11*
*来源：栀染《量化交易的深度学习困境》
