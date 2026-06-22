---
title: "GEMM (General Matrix Multiply)"
path: "financial/gemm"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:19.153Z"
---
# GEMM (General Matrix Multiply)

**通用矩阵乘法**（General Matrix Multiply，GEMM）是线性代数中的基本运算，也是深度学习和高性能计算的核心操作。

## 定义

对于矩阵 $A \in \mathbb{R}^{m \times k}$ 和 $B \in \mathbb{R}^{k \times n}$，GEMM 计算：

$$C = \alpha AB + \beta C$$

其中：
- $C \in \mathbb{R}^{m \times n}$ 是结果矩阵
- $\alpha$ 和 $\beta$ 是标量系数
- 当 $\alpha=1, \beta=0$ 时，即为标准矩阵乘法 $C = AB$

## 计算复杂度

标准矩阵乘法的时间复杂度：

$$O(m \cdot k \cdot n)$$

对于方阵（$m=k=n=N$）：

$$O(N^3)$$

## 优化技术

### 1. 分块算法（Tiling/Blocking）

将大矩阵分解为适合缓存的小块：

```
for i in 0..M-1 step BM:
  for j in 0..N-1 step BN:
    for k in 0..K-1 step BK:
      C[i:i+BM, j:j+BN] += A[i:i+BM, k:k+BK] * B[k:k+BK, j:j+BN]
```

### 2. Strassen 算法

通过分治降低复杂度：

$$O(N^{\log_2 7}) \approx O(N^{2.81})$$

### 3. 硬件加速

| 硬件 | 库/框架 | 特点 |
|------|---------|------|
| CPU | BLAS/MKL/OpenBLAS | 多线程、SIMD |
| GPU | cuBLAS/rocBLAS | Tensor Core、大规模并行 |
| TPU | XLA | 脉动阵列、专用架构 |

## 深度学习中的 GEMM

### 全连接层

$$\mathbf{y} = W\mathbf{x} + \mathbf{b}$$

其中 $W\mathbf{x}$ 就是 GEMM。

### 卷积层

卷积通过 im2col 转换为 GEMM：

$$\text{im2col}(X) \cdot \text{reshape}(W)$$

### Transformer

注意力机制中的 Q/K/V 计算：

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

其中 $QK^T$ 是 GEMM。

## 量化交易中的相关性

### 为什么 PM 看不懂 GEMM

- GEMM 是底层数值计算原语
- 量化 PM 通常关注策略逻辑，不深入底层实现
- spectrally-aware preconditioner 需要修改 GEMM 的核心计算流程
- 这导致"数学推导过不了投委会"

### 高性能计算成本

| 操作 | 计算量 | 典型时间（A100） |
|------|--------|-----------------|
| 矩阵乘法 $4096^3$ | 68.7 G FLOPs | ~1 ms |
| 前向传播（ResNet-50） | 4 G FLOPs | ~1 ms |
| 反向传播 | ~2× 前向 | ~2 ms |

## 相关概念

- [NTK (Neural Tangent Kernel)](/zh/financial/ntk)
- [Preconditioner](/zh/financial/preconditioner)
- [Online Estimation](/zh/financial/online-estimation)

---

*创建于：2026-06-11*
*来源：栀染《量化交易的深度学习困境》
