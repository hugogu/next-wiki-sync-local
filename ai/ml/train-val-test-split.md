---
title: "数据划分"
path: "ai/ml/train-val-test-split"
locale: "zh"
version: 1
publishedAt: "2026-06-21T12:00:21.034Z"
---
# 数据划分

数据划分（Data Splitting）是机器学习流程中最基础且最重要的步骤之一。其核心目标是将有限的数据集合理划分为训练集、验证集和测试集，使得模型训练能够有效学习数据中的模式，同时能够真实评估模型的泛化能力。不正确的数据划分会导致模型评估结果偏差，甚至产生严重的数据泄露（Data Leakage）问题。

## 为什么需要数据划分

在机器学习中，模型的目标不仅是记住训练数据中的模式（这称为过拟合），而是能够对从未见过的新数据做出准确预测。这就需要通过数据划分来模拟"真实世界"的评估场景。

### 三种数据集的角色

| 数据集 | 角色 | 使用频率 | 是否参与训练 |
|--------|------|---------|------------|
| 训练集（Training Set） | 用于模型学习参数，例如神经网络权重、线性回归系数 | 每个训练步骤都使用 | 是 |
| 验证集（Validation Set） | 用于超参数调优、模型选择、早停判断 | 每个评估周期使用 | 间接（通过超参数） |
| 测试集（Test Set） | 最终评估模型的泛化性能 | 仅在最终评估时使用一次 | 否 |

### 一个具体的数值例子

假设你正在构建一个房价预测模型，数据集包含 10,000 个样本。一个常见的划分是：

- **训练集**：7,000 个样本（70%），用于训练模型
- **验证集**：1,500 个样本（15%），用于选择最佳超参数
- **测试集**：1,500 个样本（15%），仅在最后评估

如果错误地将测试集信息"泄露"到模型选择中（例如根据测试集表现反复调整模型），测试集就失去了评估泛化能力的作用。

## 常见划分比例与选择策略

### 经典划分比例

| 数据集规模 | 训练集 | 验证集 | 测试集 | 说明 |
|-----------|-------|-------|-------|------|
| 小规模（<10K） | 60-80% | 10-20% | 10-20% | 验证集/测试集需要足够样本保证统计意义 |
| 中等规模（10K-1M） | 98-99% | 0.5-1% | 0.5-1% | 大数据集下少量验证/测试数据即可 |
| 极大规模（>1M） | 99-99.5% | 0.25-0.5% | 0.25-0.5% | 例如 ImageNet 使用约 130 万训练 + 5 万验证 + 10 万测试 |

### 如何选择划分比例

选择划分比例时需要考虑以下因素：

1. **数据集总量**：数据量越大，用于验证和测试的比例可以越小
2. **模型复杂度**：复杂模型通常需要更多训练数据
3. **评估稳定性要求**：需要更稳定评估时，应增加验证/测试集规模

**案例分析**：假设数据只有 500 个样本，用 70/15/15 划分意味着验证集只有 75 个样本。这会导致验证集上的评估结果方差很大——同样的模型，换一个随机种子划分，验证精度可能波动 5-10%。此时可以考虑使用 K 折交叉验证（见下文）来获得更稳定的评估。

## 划分方法详解

### 1. 随机划分（Random Split）

最简单的划分方法，将数据随机打乱后按比例分配。适用于独立同分布数据。

```python
import numpy as np
from sklearn.model_selection import train_test_split

X = np.random.randn(1000, 10)  # 1000个样本，10个特征
y = np.random.randint(0, 2, 1000)  # 二分类标签

# 先分出测试集
X_temp, X_test, y_temp, y_test = train_test_split(
    X, y, test_size=0.15, random_state=42
)

# 再从剩余数据中分出验证集
X_train, X_val, y_train, y_val = train_test_split(
    X_temp, y_temp, test_size=0.15 / 0.85, random_state=42
)

print(f"训练集: {len(X_train)}, 验证集: {len(X_val)}, 测试集: {len(X_test)}")
```

### 2. 分层划分（Stratified Split）

保证划分后各个子集中类别分布与原始数据一致。在分类问题中，如果类别不平衡，随机划分可能导致某些子集中没有少数类样本。

**举例**：一个二分类数据集中 90% 是负类、10% 是正类。随机划分 100 个样本中可能有 30 个测试样本，理论上期望 3 个正类样本，但运气不好可能一个都没有。分层划分则确保测试集中也恰好有 10% 的正类样本。

```python
from sklearn.model_selection import StratifiedShuffleSplit

strat_split = StratifiedShuffleSplit(n_splits=1, test_size=0.2, random_state=42)
for train_idx, test_idx in strat_split.split(X, y):
    X_train_fold, X_test_fold = X[train_idx], X[test_idx]
    y_train_fold, y_test_fold = y[train_idx], y[test_idx]

# 验证分层效果
print(f"原始正类比例: {y.mean():.3f}")
print(f"训练集正类比例: {y_train_fold.mean():.3f}")
print(f"测试集正类比例: {y_test_fold.mean():.3f}")
```

### 3. 时间序列划分（Temporal Split）

对于股票价格、气温变化等时间序列数据，绝不能使用随机划分，因为未来数据不能用于预测过去。必须保证训练集的时间在所有测试集时间之前。

```
❌ 错误方式：随机打乱时间序列
训练集: [t=10, t=3, t=8, t=1]  → 模型学到了未来的信息
测试集: [t=9, t=2]

✅ 正确方式：按时间顺序切分
训练集: [t=1, t=2, t=3, ..., t=800]
验证集: [t=801, t=802, ..., t=900]
测试集: [t=901, t=902, ..., t=1000]
```

```python
# 时间序列划分示例
import pandas as pd

# 假设数据按日期排序
df = pd.DataFrame({
    'date': pd.date_range('2020-01-01', periods=1000, freq='D'),
    'value': np.random.randn(1000)
})

train = df[df['date'] < '2022-04-01']
val = df[(df['date'] >= '2022-04-01') & (df['date'] < '2022-08-01')]
test = df[df['date'] >= '2022-08-01']

print(f"训练期: {train['date'].min()} ~ {train['date'].max()}")
print(f"验证期: {val['date'].min()} ~ {val['date'].max()}")
print(f"测试期: {test['date'].min()} ~ {test['date'].max()}")
```

### 4. 分组划分（Group Split）

当数据中存在组结构关系时，同一组的数据必须全部划分到同一个子集中，避免信息泄露。

**常见场景**：
- **医疗数据**：同一患者可能有多次就诊记录，划分时必须以患者为单位划分
- **用户行为数据**：同一用户的多条行为记录不能分到不同子集
- **图像数据**：同一场景的不同角度照片必须在一起

```python
from sklearn.model_selection import GroupShuffleSplit

# 示例：1000 条记录来自 200 个用户
groups = np.random.randint(0, 200, 1000)
X = np.random.randn(1000, 5)
y = np.random.randint(0, 2, 1000)

gss = GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)
for train_idx, test_idx in gss.split(X, y, groups=groups):
    # 验证：同一个用户不会出现在训练和测试两个集合中
    train_groups = set(groups[train_idx])
    test_groups = set(groups[test_idx])
    print(f"训练组与测试组交集: {len(train_groups & test_groups)}")  # 应该为 0
```

| 划分方法 | 适用场景 | 优势 | 劣势 |
|---------|---------|------|------|
| 随机划分 | 独立同分布数据 | 简单快速 | 类别分布可能不均匀 |
| 分层划分 | 分类问题、不平衡数据 | 保持类别分布 | 仅适用于分类问题 |
| 时间序列划分 | 股票、天气、传感器 | 避免未来信息泄露 | 无法交叉验证 |
| 分组划分 | 患者数据、用户数据 | 避免组间泄露 | 组大小不一影响划分 |

## 金融领域中的特殊处理

金融时间序列数据的数据划分比其他领域复杂得多。量化交易模型如果使用不正确的划分方式，极易产生虚假的回测结果。

### 时间依赖性与指标泄露

金融数据的核心特征是**低信噪比**和**时间依赖性**。两个看似不相关的观察值，如果时间上接近，实际上高度相关。使用随机划分会严重高估模型的性能。

**示例**：在分钟级高频数据上，t 时刻和 t+1 时刻的价格几乎相同。如果将这两个样本分到训练集和测试集，模型相当于在"偷看"未来——测试精度会虚高。

### Purged Walk-Forward Cross-Validation

Marcos López de Prado 在他的著作 *Advances in Financial Machine Learning* 中提出了 Purged Walk-Forward Cross-Validation，专门解决金融时间序列的划分问题：

```
训练集 1:  [t=1...t=100]  | 间隙 | 测试 1: [t=120]
训练集 2:  [t=21...t=120] | 间隙 | 测试 2: [t=140]
训练集 3:  [t=41...t=140] | 间隙 | 测试 3: [t=160]
```

关键设计：
1. **按时间推进**：依次向后滚动
2. **清洗间隙（Purge）**：在训练集和测试集之间保留间隙，避免数据重叠导致的泄露
3. **消除双重计算（Embargo）**：测试集之后的若干样本也暂时不进入训练集，因为与测试集样本的价格变化相关

### 金融划分对比实验

| 划分方法 | 样本内 R² | 样本外 R² | 真实交易夏普比 | 说明 |
|---------|-----------|-----------|-------------|------|
| 随机划分 | 0.89 | 0.85 | 0.35 | 严重高估——存在时间泄露 |
| 时序划分（无间隙） | 0.85 | 0.12 | 0.18 | 仍然存在边际泄露 |
| Purged 交叉验证 | 0.82 | 0.08 | 0.05 | 最真实的评估 |
| Purged + Embargo | 0.81 | 0.06 | 0.03 | 纠正了微观结构泄露 |

> 上表显示了不同划分方法对同一策略的影响。随机划分给出的样本外 R² 高达 0.85，但实际交易中夏普比仅 0.35——这个差距就是数据泄露造成的虚高评估。

### 具体代码实现

```python
import numpy as np
import pandas as pd
from sklearn.model_selection import KFold

def purged_walk_forward(X, y, n_splits=5, test_size=0.2, purge_pct=0.1):
    """
    Purged Walk-Forward Cross-Validation
    
    参数:
        X: 特征矩阵（假设已按时间排序）
        y: 标签
        n_splits: 折叠数
        test_size: 每个折叠的测试集比例
        purge_pct: 清洗间隙占训练集的比例
    """
    n = len(X)
    test_len = int(n * test_size / n_splits)
    purge_len = int(n * purge_pct / n_splits)
    
    folds = []
    for i in range(n_splits):
        test_start = n - (n_splits - i) * test_len
        test_end = n - (n_splits - i - 1) * test_len
        
        train_end = test_start - purge_len  # 清洗间隙
        
        if train_end > test_len * 2:  # 保证训练集至少有一定大小
            train_indices = list(range(0, train_end))
            test_indices = list(range(test_start, test_end))
            folds.append((train_indices, test_indices))
    
    return folds
```

## 数据泄露的典型陷阱

数据泄露（Data Leakage）是数据划分中最常见也最危险的问题——模型在训练时无意中"看到"了测试集或未来数据的信息。

### 陷阱一：在划分之前进行特征缩放

```python
# ❌ 错误做法：整个数据集标准化后再划分
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)  # 计算了所有数据的均值和方差！

# 此时划分，测试集的信息已通过均值和方差泄露到训练集中
X_train, X_test = X_scaled[:800], X_scaled[800:]

# ✅ 正确做法：先划分，再分别计算统计量
X_train, X_test = X[:800], X[800:]
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)  # 使用训练集的均值和方差
```

### 陷阱二：特征选择发生在划分之前

```python
# ❌ 错误做法：用所有数据选择特征
from sklearn.feature_selection import SelectKBest, f_classif

selector = SelectKBest(f_classif, k=10)
selector.fit(X, y)  # 用所有数据选择特征！
X_selected = selector.transform(X)

# ✅ 正确做法：特征选择只基于训练集
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
selector = SelectKBest(f_classif, k=10)
X_train_selected = selector.fit_transform(X_train, y_train)
X_test_selected = selector.transform(X_test)
```

### 陷阱三：数据增强后划分

在图像分类任务中，对图像进行旋转、裁剪等数据增强操作必须在划分之后进行。否则，同一张原始图像的多个增强副本可能同时出现在训练集和测试集中，造成信息泄露。

### 常见泄露类型汇总

| 泄露类型 | 原因 | 影响程度 | 检测方法 |
|---------|------|---------|---------|
| 时间泄露 | 未来数据进入训练集 | 极高 | 检查训练/测试的时间范围 |
| 组泄露 | 同一实体出现在多组 | 高 | GroupShuffleSplit 验证 |
| 预处理泄露 | fit_transform 在划分前 | 高 | 检查代码执行顺序 |
| 特征选择泄露 | 特征选择在划分前 | 中高 | 检查选择器调用顺序 |
| 重复样本泄露 | 数据集中存在重复 | 中 | 去重后重新评估 |

## 交叉验证

当数据量有限时，简单的单次划分可能无法提供可靠的评估。交叉验证通过多次划分来获得更稳定的性能估计。

### K 折交叉验证

将数据分成 K 份，轮流使用 K-1 份训练、1 份验证，重复 K 次：

```
Fold 1: [测试] [训练] [训练] [训练] [训练]
Fold 2: [训练] [测试] [训练] [训练] [训练]
Fold 3: [训练] [训练] [测试] [训练] [训练]
Fold 4: [训练] [训练] [训练] [测试] [训练]
Fold 5: [训练] [训练] [训练] [训练] [测试]
```

### K 值选择

| K 值 | 偏差 | 方差 | 计算成本 | 适用场景 |
|------|------|------|---------|---------|
| 2 折 | 高 | 低 | 低 | 数据量大时快速评估 |
| 5 折 | 中 | 中 | 中 | 常见默认选择 |
| 10 折 | 低 | 中 | 高 | 小数据集推荐 |
| 留一法（LOO） | 最低 | 最高 | 极高 | 极小数据集（<100 样本） |

**具体数值例子**：在 1,000 个样本上做 5 折交叉验证，每个折叠用 800 个样本训练、200 个样本验证。最终得到 5 个验证精度，假设为 [0.82, 0.79, 0.84, 0.80, 0.83]，则平均精度为 0.816，标准差为 0.019。

### 嵌套交叉验证（Nested CV）

当同时需要进行模型选择和性能评估时，使用嵌套交叉验证可以避免双重泄露：

```python
from sklearn.model_selection import cross_val_score, KFold
from sklearn.svm import SVC

# 外层循环：评估模型性能
outer_cv = KFold(n_splits=5, shuffle=True, random_state=42)
# 内层循环：选择超参数
inner_cv = KFold(n_splits=3, shuffle=True, random_state=42)

# 完整嵌套交叉验证
nested_scores = []
for outer_train_idx, outer_test_idx in outer_cv.split(X, y):
    X_outer_train, X_outer_test = X[outer_train_idx], X[outer_test_idx]
    y_outer_train, y_outer_test = y[outer_train_idx], y[outer_test_idx]
    
    best_score = 0
    best_C = None
    for C in [0.1, 1, 10, 100]:
        inner_scores = []
        for inner_train_idx, inner_val_idx in inner_cv.split(X_outer_train):
            X_inner_train, X_inner_val = X_outer_train[inner_train_idx], X_outer_train[inner_val_idx]
            y_inner_train, y_inner_val = y_outer_train[inner_train_idx], y_outer_train[inner_val_idx]
            
            model = SVC(C=C, kernel='rbf')
            model.fit(X_inner_train, y_inner_train)
            inner_scores.append(model.score(X_inner_val, y_inner_val))
        
        avg_score = np.mean(inner_scores)
        if avg_score > best_score:
            best_score = avg_score
            best_C = C
    
    # 用最佳超参数在外层测试集上评估
    final_model = SVC(C=best_C, kernel='rbf')
    final_model.fit(X_outer_train, y_outer_train)
    nested_scores.append(final_model.score(X_outer_test, y_outer_test))

print(f"嵌套CV评估的泛化精度: {np.mean(nested_scores):.3f} ± {np.std(nested_scores):.3f}")
```

## 实际操作流程总结

一个健壮的数据划分流程应遵循以下步骤：

1. **数据探索阶段**
   - 检查数据是否有时间戳
   - 检查是否有重复样本
   - 检查是否有组结构关系（患者ID、用户ID等）
   - 分析类别分布是否平衡

2. **划分决策**
   | 数据类型 | 推荐划分方法 |
   |---------|-------------|
   | 独立同分布、分类 | 分层划分 |
   | 独立同分布、回归 | 随机划分 |
   | 时间序列 | 时间序列划分 + Purged CV |
   | 有组结构 | 分组划分 + GroupKFold |
   | 小数据集 | K 折交叉验证 |
   | 需要同时选超参数+评估 | 嵌套交叉验证 |

3. **隔离测试集**
   - 测试集一旦划分完成，就"锁起来"
   - 只有在最终报告时才使用一次
   - 不在测试集上做任何决策

4. **验证集循环**
   - 在验证集上调整超参数
   - 记录每一次评估结果
   - 警惕验证集上的过拟合（反复调参导致验证集被"学到"）

## 常见误区与最佳实践

### 误区修正表

| 常见说法 | 正确理解 |
|---------|---------|
| "测试集精度就是部署后的精度" | 不对。测试集精度仅代表在特定数据分布上的评估，实际部署时数据分布可能变化（概念漂移） |
| "数据越多，验证集越不重要" | 不完全正确。大数据确实允许缩小验证集比例，但验证集的质量比数量更重要 |
| "交叉验证总是比单次划分好" | 交叉验证更稳定，但对时间序列数据不适用 |
| "划分后训练集和测试集特征分布应该一样" | 理想情况下是的，但现实数据中测试集可能有分布偏移，这正是评估泛化能力的关键 |

### 最佳实践清单

- [x] 划分前先洗牌（非时间序列数据）
- [x] 使用分层划分保持类别分布
- [x] 特征缩放和特征选择只在训练集上进行
- [x] 时间序列数据严格按照时间顺序划分
- [x] 测试集只用一次
- [x] 记录划分的随机种子以保证可复现
- [x] 使用嵌套交叉验证同时进行模型选择和评估
- [x] 金融数据使用 Purged Walk-Forward CV
- [x] 去重后再划分

## 参考资料

- *Advances in Financial Machine Learning*, Marcos López de Prado, 2018
- *The Elements of Statistical Learning*, Hastie, Tibshirani, Friedman, 2009
- scikit-learn 文档：[交叉验证](https://scikit-learn.org/stable/modules/cross_validation.html)
- 参见：[评估指标](/zh/ai/ml/evaluation-metrics)、[过拟合与泛化](/zh/ai/ml/overfitting-generalization)

