---
title: "特征工程"
path: "ai/ml/feature-engineering"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:20.041Z"
---
# 特征工程

特征工程（Feature Engineering）是将原始数据转化为更能代表问题本质、更能提升机器学习模型性能的特征的过程。它被认为是机器学习中最重要也是最耗时的环节之一——有研究表明，数据科学家和机器学习工程师 60%-80% 的时间都花在特征工程和数据准备上。在金融量化、推荐系统、自然语言处理等实际应用中，好的特征工程往往比复杂的模型更能带来性能提升。

> "Coming up with features is difficult, time-consuming, requires expert knowledge. 'Applied machine learning' is basically feature engineering."
> — Andrew Ng (吴恩达)

## 特征工程的核心价值

为什么特征工程如此重要？我们从模型信息论的视角来看：

### 信息瓶颈与特征质量

一个机器学习模型本质上是一个信息处理系统。根据信息瓶颈（Information Bottleneck）理论，模型的性能受限于输入特征中关于目标变量的信息量 $I(X;Y)$。特征工程的目标就是最大化这个互信息：

$$
I(X_{\text{engineered}}; Y) \geq I(X_{\text{raw}}; Y)
$$

其中 $X_{\text{raw}}$ 是原始特征，$X_{\text{engineered}}$ 是工程化后的特征，$Y$ 是目标变量。好的特征工程能提取原始数据中隐藏的信号，压缩噪声，使模型能更高效地学习。

### 实际案例：房价预测

假设我们要预测房价，原始数据中只有"建筑面积"和"房间数"两个特征：

| 原始特征 | 值 |
|---------|-----|
| 建筑面积 | 120 m² |
| 房间数 | 3 |

通过特征工程，我们可以构造：

- **每平方米价格**：这是目标变量 $y$ 的一个近似代理
- **人均居住面积**：如果知道家庭人数
- **房间密度**：房间数 / 面积
- **是否为大户型**：面积 > 150m² 的布尔特征
- **面积平方项**：捕捉规模效应（房价与面积可能非线性）

这些新特征大大提升了模型的表达能力和预测精度。

## 数据预处理

数据预处理是特征工程的基础步骤，包括清洗、缩放和异常值处理。

### 缺失值处理

缺失值处理是特征工程的第一步。常见方法包括：

| 方法 | 适用场景 | 优点 | 缺点 |
|------|---------|------|------|
| 删除缺失行 | 缺失比例 < 5% | 简单直接 | 可能丢失有效数据 |
| 均值/中位数填充 | 数值型特征 | 保留样本量 | 降低方差 |
| 众数填充 | 类别型特征 | 保留样本量 | 可能引入偏差 |
| KNN 插补 | 中小规模数据 | 利用特征间相关性 | 计算成本高 |
| 模型预测填充 | 有缺失的模式明显 | 精度高 | 可能过拟合 |
| 标记 + 填充 | 缺失本身有信息 | 不丢失缺失信息 | 增加维度 |

一个实用的技巧是：对于缺失值本身可能包含信息的场景（如"是否回答了某个问题"），可以同时添加一个布尔指示特征 `is_missing`：

```python
# 缺失值标记法示例
import pandas as pd
import numpy as np

df['income_missing'] = df['income'].isna().astype(int)
df['income'] = df['income'].fillna(df['income'].median())
```

### 异常值处理

异常值（Outliers）会严重影响模型的训练，特别是对基于距离的模型（如 KNN、SVM）和线性模型。

**识别方法：**

1. **Z-score 方法**：假设数据服从正态分布，$|z| > 3$ 的点视为异常
   $$z_i = \frac{x_i - \mu}{\sigma}$$

2. **IQR 方法**：基于四分位数，超出 $[Q_1 - 1.5 \times IQR, Q_3 + 1.5 \times IQR]$ 的点视为异常

3. **孤立森林（Isolation Forest）**：基于树的集成异常检测方法

4. **DBSCAN 聚类**：将不在任何高密度区域的点标记为异常

**处理策略：**

| 策略 | 方法 | 适用场景 |
|------|------|---------|
| 截断（Clipping） | $x = \min(\max(x, lower), upper)$ | 极端值明显是噪声 |
| 变换 | 对数变换、Box-Cox | 长尾分布 |
| 分箱 | 离散化为分类特征 | 特征实际是分级的 |
| 保留但标记 | 添加 is_outlier 特征 | 异常值本身可能是信号（如欺诈检测） |

### 特征缩放

特征缩放使不同量纲的特征处于相近的数值范围，这对梯度下降优化的模型（神经网络、SVM、逻辑回归）至关重要。

| 方法 | 公式 | 输出范围 | 适用场景 |
|------|------|---------|---------|
| 标准化（Z-score） | $x' = \frac{x - \mu}{\sigma}$ | 近似 $[-3, 3]$ | 通用，不假设分布 |
| Min-Max 缩放 | $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$ | $[0, 1]$ | 特征有明确边界 |
| 稳健缩放（Robust） | $x' = \frac{x - Q_2}{Q_3 - Q_1}$ | 受异常值影响小 | 数据含异常值 |
| L2 归一化 | $x' = \frac{x}{\|x\|_2}$ | $[0, 1]$ | 文本分类、高维稀疏数据 |

**量化金融中的缩放注意点：** 在量化交易中，使用未来信息进行缩放会导致**未来数据泄漏（Look-ahead Bias）**。务必使用"滚动窗口"或"扩展窗口"方式进行缩放：

```python
# 正确：滚动标准化
def rolling_zscore(series, window=60):
    rolling_mean = series.rolling(window=window, min_periods=1).mean()
    rolling_std = series.rolling(window=window, min_periods=1).std()
    return (series - rolling_mean) / rolling_std.replace(0, 1)
```

## 特征编码

### 类别型特征编码

类别型特征（Categorical Features）是机器学习中最常见的特征类型之一，需要转换为数值形式供模型使用。

**常用编码方法对比：**

| 编码方法 | 维度 | 优点 | 缺点 | 适用模型 |
|---------|------|------|------|---------|
| Label Encoding | 1 列 | 内存占用小 | 暗示序关系 | 树模型（LightGBM, XGBoost） |
| One-Hot Encoding | K 列 | 无偏序假设 | 高基数时维度爆炸 | 线性模型、神经网络 |
| Target Encoding | 1 列 | 捕获类别与目标的关系 | 容易过拟合 | 树模型 |
| Frequency Encoding | 1 列 | 简单有效 | 无法区分同频类别 | 通用 |
| Ordinal Encoding | 1 列 | 保留序信息 | 仅适用于有序类别 | 通用 |

**Target Encoding 的正确实现：**

Target Encoding 用目标变量的均值替换类别，但直接应用会导致严重的过拟合。正确做法是使用交叉验证方式：

```python
from sklearn.model_selection import KFold
import numpy as np

def target_encoding(X, y, col, n_folds=5):
    """带交叉验证的目标编码"""
    encoded = np.zeros(len(X))
    kf = KFold(n_splits=n_folds, shuffle=True, random_state=42)
    
    for train_idx, val_idx in kf.split(X):
        # 在训练集上计算每个类别的均值
        means = X.iloc[train_idx].groupby(col)[y.name].mean()
        # 对验证集应用
        encoded[val_idx] = X.iloc[val_idx][col].map(means).fillna(y.mean())
    
    return encoded
```

**高基数类别（High-Cardinality Features）的处理：**

当类别数超过数百甚至数千时（如用户 ID、IP 地址、邮政编码），One-Hot 编码不再可行。推荐方案：

1. **Target Encoding**（如上所述）
2. **Count Encoding**：用类别出现频次作为编码
3. **Hash Encoding**：使用哈希函数将高维稀疏向量映射到低维稠密向量
4. **Embedding**：使用神经网络学习的嵌入层（适用于深度学习）

### 数值型特征的分箱

分箱（Binning）将连续数值离散化，可以捕获非线性关系，提高模型鲁棒性：

```python
# 等宽分箱
df['age_bin'] = pd.cut(df['age'], bins=5, labels=['Very Young', 'Young', 'Middle', 'Senior', 'Elderly'])

# 等频分箱（每个箱有相同样本数）
df['income_quantile'] = pd.qcut(df['income'], q=5, labels=['Q1', 'Q2', 'Q3', 'Q4', 'Q5'])

# 自定义分箱（基于领域知识）
bins = [0, 18, 30, 45, 60, 100]
df['age_group'] = pd.cut(df['age'], bins=bins)
```

分箱效果的**数值示例**：假设预测信用卡违约，原始特征"收入"线性模型权重的 $w = 0.001$，分箱后每个区间的权重可能为 $[-0.2, 0.1, 0.3, 0.5, 0.8]$，能更好地捕捉"收入越高违约率越低"的非线性趋势。

### 时间特征编码

时间特征有丰富的结构信息可以被提取：

**基础分解：**
- 年、月、日、星期几、小时、分钟
- 是否是周末、是否是节假日
- 一年中的第几天、一月中的第几天

**循环编码（Cyclic Encoding）：**

对于小时、月份等循环特征，直接编码为 0-23 或 1-12 会丢失"23 点"和"0 点"的邻近关系。正弦-余弦编码可以保留这种循环关系：

$$
\sin\left(\frac{2\pi \times hour}{24}\right), \quad \cos\left(\frac{2\pi \times hour}{24}\right)
$$

**滑动窗口统计：**
- 过去 N 天的均值、标准差、最大值、最小值
- 与历史均值的差值（偏离程度）
- 时间滞后的值（Lag 特征），如 $x_{t-1}, x_{t-7}, x_{t-30}$

## 特征变换

### 数学变换

很多机器学习模型假设特征与目标之间存在线性关系，或特征服从某种分布。当数据偏离这些假设时，数学变换可以改善模型效果。

| 变换 | 公式 | 效果 | 应用场景 |
|------|------|------|---------|
| 对数变换 | $x' = \ln(x + c)$ | 压缩右偏分布 | 收入、价格、交易量 |
| 平方根 | $x' = \sqrt{x}$ | 中等压缩 | 计数数据 |
| Box-Cox | $x' = \frac{x^\lambda - 1}{\lambda}$ | 参数化，自动优化 | 通用 |
| Yeo-Johnson | 类似 Box-Cox，支持负数 | 处理负值数据 | 通用 |
| 倒数变换 | $x' = 1/x$ | 强压缩 | 速度转化为时间 |

**Box-Cox 变换详解：**

Box-Cox 变换是一个参数化变换族，通过最大似然估计自动选择最优的 $\lambda$ 值：

$$
x^{(\lambda)} = \begin{cases}
\frac{x^\lambda - 1}{\lambda}, & \lambda \neq 0 \\[4pt]
\ln(x), & \lambda = 0
\end{cases}
$$

实际应用示例：假设某金融因子原始分布偏度 $S = 3.2$（严重右偏），应用 Box-Cox 变换后偏度降至 $S' = 0.15$，使其更接近正态分布，有利于线性模型和 PCA 的使用。

### 多项式特征

多项式特征通过引入特征的幂次和交叉项来捕获非线性关系：

$$
\text{原始特征: } x_1, x_2
$$

$$
\text{二次多项式: } x_1, x_2, x_1^2, x_2^2, x_1 x_2
$$

```python
from sklearn.preprocessing import PolynomialFeatures

poly = PolynomialFeatures(degree=2, interaction_only=False, include_bias=False)
X_poly = poly.fit_transform(X)
# 新增特征: x1^2, x2^2, x1*x2
print(poly.get_feature_names_out())
```

**注意：** 多项式特征会爆炸式增加维度。对于 $n$ 个原始特征，$d$ 次多项式的特征数为 $\binom{n+d}{d}$。当 $n=10, d=3$ 时已有 286 个特征。建议使用 `interaction_only=True` 限制为交叉项。

## 特征构造

特征构造（Feature Construction）是特征工程中最具创造性的环节，需要领域知识和数据洞察。

### 基于统计的特征

**聚合特征（Aggregation Features）：**

对于分组数据（如每个用户的多次交易记录），可以构造：

| 聚合函数 | 含义 | 应用场景 |
|---------|------|---------|
| `count` | 计数 | 用户活跃度 |
| `mean`, `median` | 中心趋势 | 平均消费额 |
| `std`, `var` | 波动性 | 收入稳定性 |
| `min`, `max` | 极值 | 最大交易额 |
| `skew`, `kurt` | 分布形状 | 偏态特征 |
| `nunique` | 多样性 | 浏览类目数 |
| `first`, `last` | 时间序列端点 | 最新行为 |

**分组聚合的量化金融示例（股票因子）：**

对于每只股票，过去 20 个交易日的价格数据可以构造：

```python
import numpy as np

def stock_features(prices_series):
    return {
        'returns_20d': prices_series.pct_change(20).iloc[-1],
        'volatility_20d': prices_series.pct_change().std() * np.sqrt(252),  # 年化波动率
        'max_drawdown_20d': (prices_series / prices_series.cummax() - 1).min(),
        'skew_20d': prices_series.pct_change().dropna().skew(),
        'kurt_20d': prices_series.pct_change().dropna().kurt(),
        'ma_ratio_5_20': prices_series.rolling(5).mean().iloc[-1] / prices_series.rolling(20).mean().iloc[-1],
        'volume_ratio': df['volume'].pct_change(5).iloc[-1],
    }
```

### 基于领域知识的特征

**金融量化特征示例：**

| 特征名称 | 构造公式 | 含义 |
|---------|---------|------|
| 动量 | $R_{t-k:t}$ | 过去 k 日的累计收益 |
| 波动率 | $\sqrt{\frac{1}{n-1}\sum(r_i - \bar{r})^2}$ | 价格波动程度 |
| 夏普比 | $\frac{\bar{r} - r_f}{\sigma}$ | 风险调整后收益 |
| 相对强弱 | $\frac{\text{上涨天数}}{\text{总天数}}$ | 最近趋势强度 |
| 乖离率 | $\frac{P - MA_n}{MA_n}$ | 价格偏离均线的程度 |
| 换手率 | $\text{成交量} / \text{流通股本}$ | 交易活跃度 |

**文本特征示例：**

| 特征名称 | 构造方法 |
|---------|---------|
| TF-IDF | 词频-逆文档频率 |
| N-gram | 连续的 N 个词作为特征 |
| 词嵌入均值 | 词向量的平均池化 |
| 情感得分 | 基于词典或模型的情感分析 |
| 文本复杂度 | 平均句长、词长、词汇多样性 |

### 交叉特征

交叉特征（Interaction Features）捕获两个或多个特征之间的交互效应。

**离散-离散交叉：** 如"性别 × 年龄段"构造新的类别组合。

**离散-连续交叉：** 如按"城市"分组的"收入均值"。

**连续-连续交叉：** 如"面积 × 楼层数"。

在量化交易中，交叉特征的典型例子是"市值 × 动量"，即在大市值和小市值股票中分别考察动量因子的效果——这其实就是 Fama-French 因子模型的思路：

$$
R_i - R_f = \alpha + \beta_1(R_m - R_f) + \beta_2 \text{SMB} + \beta_3 \text{HML} + \epsilon_i
$$

其中 SMB（Small Minus Big）就是"市值"和"收益"的交叉特征。

## 特征选择

特征选择（Feature Selection）从高维特征集中找出最相关的子集，降低过拟合风险、减少训练时间、提高模型可解释性。

### 三类特征选择方法

| 类别 | 代表方法 | 优点 | 缺点 |
|------|---------|------|------|
| **Filter**（过滤法） | 方差阈值、卡方检验、互信息、相关系数 | 计算快，独立于模型 | 忽略特征交互 |
| **Wrapper**（包裹法） | 递归特征消除（RFE）、前向/后向搜索 | 考虑特征交互 | 计算开销大 |
| **Embedded**（嵌入法） | Lasso（L1 正则化）、树模型特征重要性 | 效率与效果平衡 | 依赖特定模型 |

### 互信息特征选择

互信息（Mutual Information）衡量一个特征 $X$ 对目标 $Y$ 的"信息贡献"，能捕获非线性关系：

$$
I(X; Y) = \sum_{x \in X} \sum_{y \in Y} p(x, y) \log\frac{p(x, y)}{p(x)p(y)}
$$

对比相关系数和互信息的**数值示例**：

| 特征 | Pearson 相关系数 | 互信息 | 说明 |
|------|----------------|--------|------|
| $x_1$ | 0.85 | 0.72 | 强线性相关 |
| $x_2$ | 0.02 | 0.68 | 非线性相关（如 $y = \sin(x)$），相关系数无法检测 |
| $x_3$ | 0.45 | 0.12 | 较弱的相关性 |
| $x_4$ | 0.01 | 0.01 | 噪声特征 |

### Lasso 正则化

Lasso 回归在损失函数中添加 L1 正则化项，自动将不重要的特征系数压缩为 0：

$$
\min_{\beta} \frac{1}{2n} \sum_{i=1}^n (y_i - X_i\beta)^2 + \lambda \sum_{j=1}^p |\beta_j|
$$

$\lambda$ 越大，被惩罚为 0 的特征越多。这种特性使 Lasso 成为天然的特征选择器。

```python
from sklearn.linear_model import Lasso
from sklearn.preprocessing import StandardScaler

# 先标准化
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Lasso 特征选择
lasso = Lasso(alpha=0.01, random_state=42)
lasso.fit(X_scaled, y)
selected_features = X.columns[lasso.coef_ != 0]
print(f'从 {X.shape[1]} 个特征中选择了 {len(selected_features)} 个')
```

## 降维

降维（Dimensionality Reduction）将高维特征映射到低维空间，常用于可视化、去噪、和加速训练。

### PCA（主成分分析）

PCA 通过线性变换将原始特征投影到方差最大的方向上，是一种无监督降维方法。

**数学本质：** PCA 找到一个正交变换矩阵 $W$，使得投影后的数据方差最大化：

$$
\max_{W} \frac{1}{n} \|XW\|_F^2, \quad \text{s.t. } W^T W = I
$$

这等价于对协方差矩阵 $\Sigma = \frac{1}{n}X^T X$ 做特征值分解。

**量化金融中的 PCA 应用：**

在量化中，PCA 常用于**因子模型**构造。以美股为例，对全市场股票收益率协方差矩阵做 PCA，前几个主成分通常对应：

| 主成分 | 解释方差比例 | 实际含义 |
|-------|-------------|---------|
| PC1 | ~35% | 市场整体走势（市场因子） |
| PC2 | ~12% | 行业轮动 |
| PC3 | ~8% | 大小盘风格 |
| PC4 | ~6% | 价值/成长风格 |
| PC5 | ~5% | 波动率因子 |

前 20 个主成分通常能解释 80% 以上的收益率方差，这为特征降维提供了理论依据。

```python
from sklearn.decomposition import PCA

# 保留 95% 方差的 PCA
pca = PCA(n_components=0.95)
X_pca = pca.fit_transform(X_scaled)
print(f'原始维度: {X_scaled.shape[1]}, PCA后维度: {X_pca.shape[1]}')
print(f'解释方差比例累计: {pca.explained_variance_ratio_.cumsum()[-1]:.2%}')
```

### t-SNE 与 UMAP

这些是非线性降维方法，特别适合高维数据的可视化：

| 方法 | 核心思想 | 适合 | 缺点 |
|------|---------|------|------|
| t-SNE | 保持高维邻域分布 | 可视化（2D/3D） | 计算慢，随机性大 |
| UMAP | 保持拓扑结构 | 大规模数据可视化 | 超参敏感 |

## 自动化特征工程

近年来，自动化特征工程工具减轻了手工构造特征的负担：

| 工具 | 核心方法 | 适用场景 |
|------|---------|---------|
| Featuretools | 深度特征合成（DFS） | 关系型数据、时间序列 |
| AutoFeat | 数学变换 + 特征选择 | 表格数据 |
| tsfresh | 时间序列特征自动提取 | 时间序列 |
| Sklearn Pipeline | 组合转换器、列变换器 | 通用流程 |

### Featuretools 示例

```python
import featuretools as ft

# 定义实体
es = ft.EntitySet(id='transactions')
es = es.add_dataframe(
    dataframe_name='transactions',
    dataframe=transactions_df,
    index='transaction_id',
    time_index='timestamp'
)
es = es.add_dataframe(
    dataframe_name='customers',
    dataframe=customers_df,
    index='customer_id'
)
es = es.add_relationship('customers', 'customer_id', 'transactions', 'customer_id')

# 自动构造特征
feature_matrix, feature_defs = ft.dfs(
    entityset=es,
    target_dataframe_name='customers',
    max_depth=2,
    agg_primitives=['sum', 'mean', 'std', 'count', 'max', 'min'],
    trans_primitives=['day', 'month', 'weekday']
)
print(f'自动生成了 {len(feature_defs)} 个特征')
```

## 金融量化中的特征工程实践

在量化交易中，特征工程直接关系到策略的收益和稳定性。

### A 股市场常见特征类别

**价量特征：**
- 不同周期的收益率（1日、5日、20日、60日）
- 成交量变化率
- 价格与成交量的背离指标
- VWAP（成交量加权平均价格）相关的偏离度

**基本面特征：**
- PE、PB、PS 等估值指标
- ROE、ROA 等盈利能力指标
- 营收增长率、净利润增长率
- 资产负债率、流动比率

**另类数据特征：**
- 新闻情感得分
- 机构调研频次
- 龙虎榜资金流向
- 社交媒体热度

### 因子有效性检验

构造完特征后，需要通过严格的回测验证其有效性：

**Rank IC（秩相关系数）检验：**

$$
\text{Rank IC} = \frac{\sum (r_{x_i} - \bar{r}_x)(r_{y_i} - \bar{r}_y)}{\sqrt{\sum (r_{x_i} - \bar{r}_x)^2 \sum (r_{y_i} - \bar{r}_y)^2}}
$$

其中 $r_{x_i}$ 和 $r_{y_i}$ 分别是特征值和未来收益的秩。

典型的因子有效性判断标准：

| Rank IC 均值 | 标准差 | ICIR | 评价 |
|-------------|-------|------|------|
| > 0.05 | < 0.1 | > 0.5 | 优秀因子 |
| 0.02 ~ 0.05 | < 0.15 | > 0.2 | 可用因子 |
| < 0.02 | — | < 0.1 | 弱因子，考虑淘汰 |

### 避免特征工程中的常见陷阱

**1. 未来数据泄漏（Look-ahead Bias）**

这是量化中最致命的错误。例如，用当天的收盘价计算因子来预测当天的涨跌——收盘价本身就包含了当天的涨跌信息。

✅ 正确做法：使用截断数据的滚动窗口计算

**2. 幸存者偏差（Survivorship Bias）**

只使用当前仍在交易的股票构建特征，忽略了已经退市的股票。这会导致特征高估收益。

✅ 正确做法：使用全样本历史数据，包括已退市股票

**3. 多重比较偏差（Multiple Comparison Bias）**

测试 1000 个随机特征，期望能找到 50 个"显著"的特征（在 5% 显著性水平下）。

✅ 正确做法：使用 Bonferroni 校正、FDR 控制，或在独立数据集上验证

**4. 特征与目标的相关性过强**

如果特征本身就是目标变量的某种变换（如用"今天收盘价"预测"明天收盘价"），模型会过拟合噪声。

✅ 正确做法：使用滞后特征，确保特征在目标之前可获得

## 常用工具与库

| 工具 | 主要功能 | 入门难度 |
|------|---------|---------|
| [Scikit-learn](https://scikit-learn.org/) | 标准化的特征工程 Pipeline | ⭐ |
| [Pandas](https://pandas.pydata.org/) | 数据清洗、聚合、变换 | ⭐ |
| [Feature-engine](https://feature-engine.example.org) | 专门的特征工程库 | ⭐⭐ |
| [Featuretools](https://www.featuretools.com/) | 自动化特征合成 | ⭐⭐ |
| [tsfresh](https://tsfresh.readthedocs.io/) | 时间序列特征提取 | ⭐⭐ |
| [Category Encoders](https://contrib.scikit-learn.org/category_encoders/) | 多种类别编码 | ⭐ |

## 工作流程总结

一个典型的特征工程项目流程：

```
原始数据 → 数据清洗 → EDA → 基础特征构造 → 特征变换
     ↓
特征选择 ← 特征重要性排序 ← 特征评估 ← 交叉验证
     ↓
模型训练 → 模型评估 → 特征重要性回溯 → 迭代优化
```

**关键原则：**
1. **先简单后复杂**：从基础统计特征开始，逐步引入复杂构造
2. **验证驱动**：每次添加新特征后，在验证集上评估效果提升
3. **可解释性优先**：尽量使用可解释的特征，避免"黑箱特征"
4. **领域知识为王**：最好的特征往往来自领域专家的洞察，而非自动化工具
5. **防止数据泄漏**：在时间序列和量化场景中尤其谨慎

## 参考文献

- Zheng, A., & Casari, A. (2018). *Feature Engineering for Machine Learning*. O'Reilly Media.
- Kuhn, M., & Johnson, K. (2019). *Feature Engineering and Selection: A Practical Approach for Predictive Models*. CRC Press.
- Ng, A. (2017). "Machine Learning Yearning." Deeplearning.ai.
- Tibshirani, R. (1996). "Regression Shrinkage and Selection via the Lasso." *Journal of the Royal Statistical Society*.
- Tishby, N., & Zaslavsky, N. (2015). "Deep learning and the information bottleneck principle." *IEEE Information Theory Workshop*.
- Fama, E. F., & French, K. R. (1993). "Common risk factors in the returns on stocks and bonds." *Journal of Financial Economics*.

