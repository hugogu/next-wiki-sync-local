---
title: "矩阵分解"
path: "math/matrix-decomposition"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:23.132Z"
---
# 矩阵分解

矩阵分解（Matrix Decomposition / Matrix Factorization）是将一个矩阵拆解为多个更简单矩阵的乘积或和的过程。通过分解，原本难以直接处理的矩阵运算（如求逆、解线性方程组、特征值计算）可以被转化成对简单结构的操作，极大提升数值稳定性和计算效率。在机器学习、优化算法（尤其是 Preconditioner 预处理器）、信号处理、推荐系统等领域，矩阵分解都是最核心的数学工具之一。

## 为什么需要矩阵分解？

直接处理一个大矩阵通常面临三个问题：

- **计算复杂度高**：对一个 $n \times n$ 矩阵求逆的复杂度为 $O(n^3)$，当 $n=10^5$ 时，这意味着一台现代 CPU 需要数周才能完成一次求逆
- **数值不稳定性**：直接求解 $Ax=b$ 时，如果 $A$ 的条件数很大（病态矩阵），微小输入误差会导致巨大输出偏差
- **存储开销大**：稠密矩阵的存储为 $O(n^2)$，对于高维数据难以承受

矩阵分解通过揭示矩阵的内部结构来解决这些问题。不同类型的分解适用于不同的矩阵性质和不同的应用场景。

| 分解类型 | 适用范围 | 时间复杂度 | 核心用途 |
|----------|----------|-----------|---------|
| LU 分解 | 任意方阵 | $O(n^3)$ | 解线性方程组、求逆 |
| Cholesky 分解 | 对称正定矩阵 | $O(\frac{1}{3}n^3)$ | 更高效地求解正定系统 |
| QR 分解 | 任意矩阵 | $O(mn^2)$ | 最小二乘、特征值计算 |
| 特征值分解 | 可对角化方阵 | $O(n^3)$ | 主成分分析、谱聚类 |
| SVD | 任意矩阵 | $O(mn^2)$ | 降维、降噪、推荐系统 |

## LU 分解

### 定义

LU 分解将一个方阵 $A$ 分解为下三角矩阵 $L$ 和上三角矩阵 $U$ 的乘积：

$$A = LU$$

其中 $L$ 是单位下三角矩阵（对角线元素为 1），$U$ 是上三角矩阵。

### 数值示例

考虑矩阵：

$$A = \begin{pmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 2 & 4 & 9 \end{pmatrix}$$

**步骤 1：消元**
- 第一行乘以 2 减去第二行：$R_2 \leftarrow R_2 - 2R_1$，得到 $l_{21}=2$
- 第一行乘以 1 减去第三行：$R_3 \leftarrow R_3 - 1R_1$，得到 $l_{31}=1$

中间结果矩阵：

$$A^{(1)} = \begin{pmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 3 & 8 \end{pmatrix}$$

**步骤 2：继续消元**
- 第二行乘以 3 减去第三行：$R_3 \leftarrow R_3 - 3R_1$，得到 $l_{32}=3$

最终上三角矩阵：

$$U = \begin{pmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 5 \end{pmatrix}$$

下三角矩阵 $L$ 由消元乘数构成：

$$L = \begin{pmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 1 & 3 & 1 \end{pmatrix}$$

验证：$LU = A$ 成立。

### 应用：解线性方程组

求解 $Ax=b$ 时，先将 $A=LU$ 代入：

$$LUx = b$$

分两步求解：
1. 前向替换：解 $Ly = b$（$O(n^2)$）
2. 后向替换：解 $Ux = y$（$O(n^2)$）

**具体示例**：对于上述 $A$ 和 $b = (4, 10, 15)^T$：

步骤 1 — 解 $Ly = b$：

$$\begin{pmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 1 & 3 & 1 \end{pmatrix} \begin{pmatrix} y_1 \\ y_2 \\ y_3 \end{pmatrix} = \begin{pmatrix} 4 \\ 10 \\ 15 \end{pmatrix}$$

前向代入：$y_1 = 4$, $y_2 = 10 - 2 \times 4 = 2$, $y_3 = 15 - 1 \times 4 - 3 \times 2 = 5$

步骤 2 — 解 $Ux = y$：

$$\begin{pmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 5 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = \begin{pmatrix} 4 \\ 2 \\ 5 \end{pmatrix}$$

后向代入：$x_3 = 5/5 = 1$, $x_2 = 2 - 1 = 1$, $x_1 = (4 - 1 \times 1 - 1 \times 1)/2 = 1$

最终解：$x = (1, 1, 1)^T$，验证 $Ax = (4, 10, 15)^T = b$ ✅

### 什么时候使用 LU 分解？

- **多次求解同一系数矩阵**：一旦分解完成，每次仅需 $O(n^2)$ 的前向/后向替换。对于 $k$ 次求解，总复杂度 $O(n^3 + kn^2)$，远优于直接求逆的 $O(kn^3)$
- **矩阵求逆**：对 $A$ 做 LU 分解后，每列求解依次得到逆矩阵的各列
- **行列式计算**：$\det(A) = \det(L) \cdot \det(U) = 1 \times \prod_{i=1}^n u_{ii}$，即对角元乘积

## Cholesky 分解

### 定义

如果 $A$ 是对称正定矩阵（SPD），则可以分解为：

$$A = LL^T$$

其中 $L$ 是下三角矩阵（对角线元素为正）。相比 LU 分解，Cholesky 利用了对称性，计算量只有 LU 的一半。

### 为什么对称正定矩阵可以享受更高效的分解？

假设 $A$ 是一个 $3 \times 3$ 对称正定矩阵：

$$A = \begin{pmatrix} a_{11} & a_{12} & a_{13} \\ a_{12} & a_{22} & a_{23} \\ a_{13} & a_{23} & a_{33} \end{pmatrix}$$

Cholesky 分解的递推公式为：

$$l_{jj} = \sqrt{a_{jj} - \sum_{k=1}^{j-1} l_{jk}^2}$$

$$l_{ij} = \frac{1}{l_{jj}} \left( a_{ij} - \sum_{k=1}^{j-1} l_{ik} l_{jk} \right), \quad i > j$$

### 数值示例

$$A = \begin{pmatrix} 4 & 2 & 2 \\ 2 & 5 & 3 \\ 2 & 3 & 6 \end{pmatrix}$$

**步骤 1**：$l_{11} = \sqrt{4} = 2$，$l_{21} = 2/2 = 1$，$l_{31} = 2/2 = 1$

**步骤 2**：$l_{22} = \sqrt{5 - 1^2} = \sqrt{4} = 2$，$l_{32} = (3 - 1 \times 1)/2 = 1$

**步骤 3**：$l_{33} = \sqrt{6 - 1^2 - 1^2} = \sqrt{4} = 2$

最终分解：

$$L = \begin{pmatrix} 2 & 0 & 0 \\ 1 & 2 & 0 \\ 1 & 1 & 2 \end{pmatrix}$$

验证 $LL^T = A$ ✅

### 应用场景

- **求解最小二乘问题**：正规方程 $X^T X \beta = X^T y$ 中的 $X^T X$ 是 SPD，可用 Cholesky 高效求解
- **Preconditioner 构建**：不完全 Cholesky 分解（Incomplete Cholesky）是共轭梯度法中最常用的预处理器之一，它在分解时忽略某些小元素来保持稀疏性
- **蒙特卡洛模拟**：对协方差矩阵做 Cholesky 分解，可以从独立正态样本生成相关正态样本

### Cholesky vs LU 对比

| 指标 | LU 分解 | Cholesky 分解 |
|------|---------|--------------|
| 适用条件 | 任意可逆方阵 | 对称正定矩阵 |
| 计算量 | $\frac{2}{3}n^3$ FLOPS | $\frac{1}{3}n^3$ FLOPS |
| 存储 | 同时存 L 和 U | 只存 L（对称性） |
| 数值稳定性 | 通常需要选主元 | 无需选主元（天然稳定） |

## QR 分解

### 定义

QR 分解将一个 $m \times n$ 矩阵 $A$（$m \geq n$）分解为正交矩阵 $Q$ 和上三角矩阵 $R$ 的乘积：

$$A = QR$$

其中 $Q^T Q = I$（$Q$ 的列是标准正交向量），$R$ 是 $n \times n$ 上三角矩阵。

### Gram-Schmidt 正交化

以 $3 \times 3$ 矩阵为例，原始列向量为 $a_1, a_2, a_3$：

**步骤 1**：$q_1 = \frac{a_1}{\|a_1\|}$，$r_{11} = \|a_1\|$

**步骤 2**：$q_2' = a_2 - (a_2 \cdot q_1)q_1$，$q_2 = \frac{q_2'}{\|q_2'\|}$

**步骤 3**：$q_3' = a_3 - (a_3 \cdot q_1)q_1 - (a_3 \cdot q_2)q_2$，$q_3 = \frac{q_3'}{\|q_3'\|}$

**数值示例**：

$$A = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{pmatrix}$$

$\|a_1\| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}$，所以 $q_1 = (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}, 0)^T$

$a_2 \cdot q_1 = 1 \cdot \frac{1}{\sqrt{2}} + 0 \cdot \frac{1}{\sqrt{2}} + 1 \cdot 0 = \frac{1}{\sqrt{2}}$

$q_2' = (1, 0, 1)^T - \frac{1}{\sqrt{2}} \cdot (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}, 0)^T = (\frac{1}{2}, -\frac{1}{2}, 1)^T$

$\|q_2'\| = \sqrt{(\frac{1}{2})^2 + (-\frac{1}{2})^2 + 1^2} = \sqrt{\frac{3}{2}} = \frac{\sqrt{6}}{2}$

$q_2 = (\frac{1}{\sqrt{6}}, -\frac{1}{\sqrt{6}}, \frac{2}{\sqrt{6}})^T$

依此类推得到完整的 QR 分解。

### 改进：修正 Gram-Schmidt (MGS)

经典 Gram-Schmidt 在数值上不稳定。修正 Gram-Schmidt 在每个正交化步骤中使用已经更新过的向量：

```python
def modified_gram_schmidt(A):
    m, n = A.shape
    Q = A.copy().astype(float)
    R = np.zeros((n, n))
    
    for i in range(n):
        R[i, i] = np.linalg.norm(Q[:, i])
        Q[:, i] = Q[:, i] / R[i, i]
        for j in range(i+1, n):
            R[i, j] = Q[:, i] @ Q[:, j]
            Q[:, j] = Q[:, j] - R[i, j] * Q[:, i]
    
    return Q, R
```

### 应用

- **最小二乘问题**（最稳定方法）：求解 $\min \|Ax - b\|_2$ 时，QR 分解不要求 $A^T A$ 正定，且数值稳定性优于正规方程法。转化为 $Rx = Q^T b$
- **特征值计算**：QR 算法是计算稠密矩阵全特征值的最常用方法
- **信号处理**：自适应滤波中的 QR-RLS 算法

## 特征值分解

### 定义

对于可对角化的方阵 $A \in \mathbb{R}^{n \times n}$，特征值分解为：

$$A = V \Lambda V^{-1}$$

其中 $\Lambda = \text{diag}(\lambda_1, \dots, \lambda_n)$ 是特征值组成的对角矩阵，$V = [v_1, \dots, v_n]$ 是对应特征向量组成的矩阵。

几何上，特征值分解将一个线性变换分解为三个步骤：变换到特征向量基（$V^{-1}$）、在各个特征方向上缩放（$\Lambda$）、再变换回原始基（$V$）。

### 数值示例

$$A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$$

求解特征值：$\det(A - \lambda I) = (4-\lambda)(3-\lambda) - 2 = \lambda^2 - 7\lambda + 10 = 0$

特征值：$\lambda_1 = 5$，$\lambda_2 = 2$

特征向量：
- 对于 $\lambda_1 = 5$：$(A - 5I)v_1 = 0$，即 $\begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix}v_1 = 0$，解得 $v_1 = (1, 1)^T$
- 对于 $\lambda_2 = 2$：$(A - 2I)v_2 = 0$，即 $\begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix}v_2 = 0$，解得 $v_2 = (1, -2)^T$

验证：

$$V\Lambda V^{-1} = \begin{pmatrix} 1 & 1 \\ 1 & -2 \end{pmatrix} \begin{pmatrix} 5 & 0 \\ 0 & 2 \end{pmatrix} \frac{1}{-3} \begin{pmatrix} -2 & -1 \\ -1 & 1 \end{pmatrix} = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix} = A$$

### 对称矩阵的特例

如果 $A$ 是对称矩阵，则 $V$ 是正交矩阵（$V^{-1} = V^T$），特征值分解简化为：

$$A = V \Lambda V^T$$

这是谱定理的核心结论，也是 PCA（主成分分析）的数学基础。

### 应用

- **主成分分析**：对协方差矩阵做特征值分解，将前 $k$ 个最大特征值对应的特征向量作为主成分方向
- **谱聚类**：对图的拉普拉斯矩阵做特征值分解，实现非线性聚类
- **动力系统稳定性**：线性系统 $x_{t+1} = Ax_t$ 的稳定性由 $A$ 的最大特征值决定

**动力系统示例**：
$$x_{t+1} = \begin{pmatrix} 0.8 & 0.1 \\ 0.1 & 0.9 \end{pmatrix} x_t$$

特征值 $\lambda_1 = 0.97$，$\lambda_2 = 0.73$，两者都小于 1，系统是稳定的。如果任何特征值的模大于 1，系统就会发散。

### 局限性

并非所有矩阵都可对角化。例如 Jordan 块 $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ 只有一个特征向量，无法进行特征值分解。此时需要更复杂的 Jordan 标准形或使用 SVD。

## SVD — 奇异值分解

### 定义

SVD 是矩阵分解中最通用、最强有力的工具。对于任意矩阵 $A \in \mathbb{R}^{m \times n}$，SVD 将其分解为：

$$A = U \Sigma V^T$$

其中：
- $U \in \mathbb{R}^{m \times m}$ 是正交矩阵（左奇异向量）
- $V \in \mathbb{R}^{n \times n}$ 是正交矩阵（右奇异向量）
- $\Sigma \in \mathbb{R}^{m \times n}$ 是对角矩阵（奇异值 $\sigma_1 \geq \sigma_2 \geq \dots \geq \sigma_{\min(m,n)} \geq 0$）

几何上，$A$ 的 SVD 将一个向量变换分解为：旋转/反射（$V^T$）、在各方向上拉伸（$\Sigma$）、再旋转/反射（$U$）。

### 与特征值分解的关系

对于 $A^T A$ 和 $A A^T$：

$$A^T A = V \Sigma^T \Sigma V^T \quad \text{（$A^T A$ 的特征值分解）}$$

$$A A^T = U \Sigma \Sigma^T U^T \quad \text{（$A A^T$ 的特征值分解）}$$

奇异值 $\sigma_i$ 是 $A^T A$ 特征值的平方根。这使得 SVD 可以看作特征值分解对非对称、非方阵的自然推广。

### 数值示例

$$A = \begin{pmatrix} 3 & 1 \\ 1 & 3 \\ 0 & 0 \end{pmatrix}$$

**步骤 1**：计算 $A^T A = \begin{pmatrix} 10 & 6 \\ 6 & 10 \end{pmatrix}$

**步骤 2**：求解 $A^T A$ 的特征值和特征向量

特征方程：$\det(A^T A - \lambda I) = (10 - \lambda)^2 - 36 = 0$

特征值：$\lambda_1 = 16$，$\lambda_2 = 4$

奇异值：$\sigma_1 = \sqrt{16} = 4$，$\sigma_2 = \sqrt{4} = 2$

特征向量（$V$ 的列）：
- $\lambda_1 = 16$：$v_1 = (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})^T$
- $\lambda_2 = 4$：$v_2 = (-\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})^T$

**步骤 3**：计算 $U$ 的左奇异向量

$u_i = \frac{1}{\sigma_i} A v_i$

$u_1 = \frac{1}{4} A (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})^T = \frac{1}{4} (\frac{4}{\sqrt{2}}, \frac{4}{\sqrt{2}}, 0)^T = (\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}, 0)^T$

$u_2 = \frac{1}{2} A (-\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})^T = \frac{1}{2} (-\frac{2}{\sqrt{2}}, \frac{2}{\sqrt{2}}, 0)^T = (-\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}}, 0)^T$

$u_3$ 可通过扩展正交基得到：$u_3 = (0, 0, 1)^T$

最终分解：

$$A = \begin{pmatrix} \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} & 0 \\ \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} 4 & 0 \\ 0 & 2 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \\ -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \end{pmatrix}^T$$

### 低秩近似

SVD 最重要的应用之一是低秩近似。根据 Eckart-Young 定理，矩阵 $A$ 的秩 $k$ 最佳近似由前 $k$ 个奇异值及其对应向量给出：

$$A_k = U_k \Sigma_k V_k^T$$

**压缩效果示例**：
- 原始矩阵 $A$ 大小 $1000 \times 1000$，需要 $10^6$ 个元素
- 取 $k=50$ 的近似需要存储：$1000 \times 50 + 50 + 50 \times 1000 \approx 10^5$ 个元素
- 压缩率：$10 \times$

以一张灰度图片为例，它本身就是 $m \times n$ 的矩阵。取不同 $k$ 值的重建效果：

| $k$（保留奇异值数） | 存储占比 | 视觉效果 |
|:----:|:-------:|:--------:|
| 1 | 0.2% | 可辨轮廓 |
| 10 | 2% | 清晰轮廓，细节模糊 |
| 50 | 10% | 接近原图 |
| 100 | 20% | 人眼几乎无法区分 |
| 全秩 | 100% | 原始图像 |

### 应用场景

- **推荐系统**：Netflix Prize 的获奖算法基于矩阵分解（SVD），将用户-物品评分矩阵分解为用户特征矩阵和物品特征矩阵
- **降维**：PCA 可以通过 SVD 高效实现（对数据中心化后做 SVD）
- **降噪**：将小于某个阈值的小奇异值置零，可以滤除噪声
- **计算矩阵伪逆**：$A^+ = V \Sigma^+ U^T$，其中 $\Sigma^+$ 是将非零奇异值取倒数
- **Preconditioner 构建**：SVD 可以分析矩阵的奇异值分布，指导预处理器设计

## 不同分解在 Preconditioner 中的应用

Preconditioner 预处理器是迭代求解线性系统时加速收敛的关键技术。其核心思想是将原始系统 $Ax=b$ 转换为等价系统 $M^{-1}Ax = M^{-1}b$，使得 $M^{-1}A$ 的条件数更小。

### 各类分解在预处理器中的角色

| 分解类型 | 预处理器名称 | 原理 | 优缺点 |
|----------|-------------|------|--------|
| LU | ILU (不完全 LU) | 在 LU 分解中忽略某些填充元，保持稀疏性 | 通用性好，但对 SPD 矩阵不如 Cholesky 高效 |
| Cholesky | IC (不完全 Cholesky) | 在不完全 Cholesky 分解的基础上，只保留非零模式的元素 | 对 SPD 矩阵非常高效，是 CG 法的经典选择 |
| SVD | 频谱预处理 | 基于 SVD 分析矩阵的奇异值分布，针对性地压缩频谱 | 理论优美，但计算 SVD 的成本较高 |
| QR | — | QR 可用于分析矩阵的数值秩 | 较少直接用作预处理器 |

### 条件数与收敛速度

对于共轭梯度法，收敛速度受矩阵条件数 $\kappa = \frac{\sigma_{\max}}{\sigma_{\min}}$ 的影响：

$$\|x_k - x\|_A \leq 2 \left( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \right)^k \|x_0 - x\|_A$$

**数值对比**：

设想求解一个 $1000 \times 1000$ 的线性系统：

| 条件数 $\kappa$ | 收敛因子 | 达到 $10^{-6}$ 误差需要迭代次数 |
|:----:|:--------:|:--------------------------:|
| $10^2$ | 0.818 | ≈ 70 |
| $10^3$ | 0.939 | ≈ 220 |
| $10^4$ | 0.980 | ≈ 700 |
| $10^6$（使用预处理器后降至 $10^2$） | 0.818 | ≈ 70（vs 无预处理时约 2200 次） |

### 不完全 Cholesky 预处理器示例

```python
import numpy as np
from scipy.sparse.linalg import LinearOperator
from scipy.linalg import cho_factor, cho_solve

def incomplete_cholesky(A):
    """简化的不完全 Cholesky 分解（丢弃绝对值小于阈值的元素）"""
    n = A.shape[0]
    L = np.tril(A).copy()
    threshold = 1e-3
    
    for j in range(n):
        L[j, j] = np.sqrt(L[j, j])
        for i in range(j+1, n):
            if np.abs(L[i, j]) > threshold:
                L[i, j] /= L[j, j]
                for k in range(j+1, i+1):
                    if np.abs(L[i, k]) > threshold:
                        L[i, k] -= L[i, j] * L[k, j]
            else:
                L[i, j] = 0  # 丢弃小元素
    
    return L

# 使用不完全 Cholesky 作为预处理器
# M = L @ L^T，求解 Mz = r 只需要两次三角求解
```

## 实践对比：在推荐系统中的应用

以协同过滤推荐系统为例，用户-物品评分矩阵通常是大规模、稀疏的。矩阵分解在其中扮演核心角色。

### 方法对比

| 方法 | 数学基础 | 计算复杂度 | 预测准确度 | 可解释性 |
|------|---------|-----------|-----------|---------|
| SVD | 奇异值分解 | $O(\min(m,n)^3)$，需要对缺失值填充 | 中等 | 较好 |
| FunkSVD (隐语义模型) | 梯度下降优化 | $O(k \cdot \text{nnz})$，$k$ 为隐因子数 | 好 | 中等 |
| ALS (交替最小二乘) | QR/Cholesky 交替优化 | $O(k^3 + k \cdot \text{nnz})$ | 好 | 中等 |
| NMF (非负矩阵分解) | 非负约束分解 | $O(k \cdot \text{nnz})$ | 较好（非负数据） | 好 |

**数据集**：Netflix Prize 包含约 1 亿条评分，48 万用户，1.7 万部电影。设置隐因子数 $k=50$：
- SVD 需要先填充缺失值（约 $48 \times 1.7 \times 10^5 = 8.16 \times 10^6$ 个评分），导致存储爆炸
- FunkSVD 只处理已有评分（约 $10^8$ 个），每个 epoch 更新参数 $2k \times 10^8 = 10^{10}$ 次操作
- ALS 每轮交替求解需要解 $k \times k$ 的最小二乘问题，可使用 Cholesky 加速

## 总结

| 分解 | 条件 | 输出 | 复杂度 | 关键应用 |
|------|------|------|--------|---------|
| LU | 可逆方阵 | $L$（下三角），$U$（上三角） | $O(2n^3/3)$ | 解方程组、求逆 |
| Cholesky | 对称正定矩阵 | $L$（下三角） | $O(n^3/3)$ | 正规方程、预处理器 |
| QR | 任意矩阵 | $Q$（正交），$R$（上三角） | $O(2mn^2)$ | 最小二乘、特征值 |
| 特征值分解 | 可对角化方阵 | $V$（特征向量），$\Lambda$（特征值） | $O(n^3)$ | PCA、谱聚类 |
| SVD | 任意矩阵 | $U$、$\Sigma$、$V^T$ | $O(mn^2)$ | 降维、降噪、推荐 |

## 进一步阅读

- [线性代数](/zh/math/algebra/linear)：矩阵分解所需的线性代数基础
- [优化理论](/zh/math/optimization)：Preconditioner 在优化算法中的应用
- [Preconditioner 预处理器](/zh/concepts/ntk)：神经正切核中的 SVD 应用
- [特征工程](/zh/ai/ml/feature-engineering)：SVD 在特征降维中的应用

**参考资料**：
- Golub & Van Loan, *Matrix Computations* (4th ed.), Johns Hopkins University Press, 2013
- Trefethen & Bau, *Numerical Linear Algebra*, SIAM, 1997
- 李航，《统计学习方法》（第 2 版），清华大学出版社，2019

