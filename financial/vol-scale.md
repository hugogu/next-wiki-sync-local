---
title: "Vol-Scale (Volatility Scaling)"
path: "financial/vol-scale"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:19.278Z"
---
# Vol-Scale (Volatility Scaling)

**波动率缩放**（Volatility Scaling，简称 Vol-Scale）是量化交易中常用的风险管理技术，通过调整仓位大小来标准化不同资产或策略的风险暴露。

## 核心思想

不同资产的波动率差异巨大：

- 科技股：年化波动率 30-50%
- 国债：年化波动率 2-5%
- 加密货币：年化波动率 80-150%

直接等金额投资会导致风险暴露极度不均衡。Vol-Scale 通过反向调整仓位，使得各资产/策略的**风险贡献**相等。

## 数学定义

### 基本公式

$$w_i = \frac{\sigma_{target}}{\sigma_i} \cdot \frac{1}{\sum_j \frac{\sigma_{target}}{\sigma_j}}$$

其中：
- $w_i$：资产 $i$ 的权重
- $\sigma_i$：资产 $i$ 的已实现波动率
- $\sigma_{target}$：目标波动率（如 10%）

### 简化版本

$$\text{Position}_i = \text{BasePosition} \times \frac{\sigma_{target}}{\sigma_i}$$

## 波动率估计方法

| 方法 | 公式 | 特点 |
|------|------|------|
| 简单移动平均 | $\sigma_t = \sqrt{\frac{1}{N} \sum_{i=0}^{N-1} r_{t-i}^2}$ | 简单，滞后大 |
| EWMA | $\sigma_t^2 = \lambda \sigma_{t-1}^2 + (1-\lambda) r_t^2$ | 指数衰减，更灵敏 |
| GARCH(1,1) | $\sigma_t^2 = \omega + \alpha r_{t-1}^2 + \beta \sigma_{t-1}^2$ | 考虑波动率聚类 |
| 高频实现波动率 | $RV_t = \sum_{i=1}^{M} r_{t,i}^2$ | 日内数据，更精确 |

## 应用场景

### 1. 多资产组合

$$\text{Vol-Scaled Return} = \sum_i w_i \cdot r_i \cdot \frac{\sigma_{target}}{\sigma_i}$$

使得各资产对组合风险的贡献相等。

### 2. 策略组合

不同策略的波动率差异：

| 策略类型 | 典型年化波动率 |
|----------|-------------|
| 趋势跟踪 | 15-25% |
| 均值回归 | 10-15% |
| 统计套利 | 5-10% |
| 高频做市 | 3-8% |

Vol-Scale 后，各策略风险贡献均衡。

### 3. 杠杆控制

$$\text{Leverage}_t = \frac{\sigma_{target}}{\sigma_{realized}}$$

- 高波动时期 → 降低杠杆
- 低波动时期 → 提高杠杆

## 案例：Long Apple, Short Tesla

原文案例：

> "long apple，short tesla，然后根据历史 volatility 简单做个 vol-scale"

假设：
- Apple 波动率：25%
- Tesla 波动率：60%
- 目标波动率：10%

则：
- Apple 仓位：$10\% / 25\% = 0.4$（40% 名义本金）
- Tesla 仓位：$10\% / 60\% = 0.167$（16.7% 名义本金）

**注意**：这是名义本金比例，实际做空需要保证金。

## 优点与局限

### 优点

- 风险均衡：各资产/策略风险贡献相等
- 防止单一资产主导组合风险
- 适应波动率变化（动态调整）

### 局限

- 波动率估计滞后：使用历史波动率预测未来存在偏差
- 波动率聚类：高波动后往往继续高波动，导致频繁调整
- 交易成本：频繁再平衡增加交易成本
- 极端事件：历史波动率无法预测黑天鹅

## 改进方法

### 1. 波动率预测

使用 GARCH 或机器学习预测未来波动率：

$$\hat{\sigma}_{t+1} = f(\sigma_t, r_t, \text{news}_t, \ldots)$$

### 2. 波动率上限

设置最大杠杆限制：

$$\text{Leverage}_t = \min\left(\frac{\sigma_{target}}{\sigma_{realized}}, L_{max}\right)$$

### 3. 渐进调整

避免频繁大幅调整：

$$w_{t+1} = w_t + \alpha (w_{target} - w_t)$$

## 相关概念

- [Slippage](/zh/financial/slippage)
- [Paper Alpha](/zh/financial/paper-alpha)
- [Regime Shift](/zh/financial/regime-shift)
- [Online Estimation](/zh/financial/online-estimation)

---

*创建于：2026-06-11*
*来源：栀染《量化交易的深度学习困境》
