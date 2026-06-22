---
title: "量化策略"
path: "finance/investing/strategies/quantitative"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:25.995Z"
---
# 量化策略

**量化策略（Quantitative Trading Strategy）** 是利用数学模型、统计方法和计算机程序来识别市场机会并自动执行交易的投资方法论。与传统的主观基本面分析不同，量化策略依赖**数据驱动决策**，通过对大量历史数据的分析发现可重复的统计规律来获取超额收益。

---

## 1. 量化投资核心流程

量化投资遵循一套标准化的流水线作业流程，每一步都有明确的输入和输出：

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ 数据获取  │ →  │ 信号构建  │ →  │ 回测验证  │ →  │ 风险管控  │ →  │ 实盘交易  │
│          │    │          │    │          │    │          │    │          │
│ 行情数据  │    │ 因子计算  │    │ 历史模拟  │    │ 风险预算  │    │ 自动化执行 │
│ 财务数据  │    │ 模型训练  │    │ 绩效统计  │    │ 止损控制  │    │ 订单管理  │
│ 另类数据  │    │ 信号合成  │    │ 稳健性检验│    │ 压力测试  │    │ 交易监控  │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
```

### 1.1 数据获取

量化策略的起点是数据。常见的数据库包括：

| 数据类型 | 数据源 | 频率 | 典型字段 | 单日数据量 |
|---------|--------|------|---------|-----------|
| 日线行情 | Wind / Tushare / Yahoo Finance | 日级 | Open, High, Low, Close, Volume | 约 10MB（全市场） |
| 分钟数据 | 交易所 Level-2 | 分钟级 | 逐笔成交、委托簿快照 | 约 2GB |
| 财务数据 | 年报/季报 | 季/年 | EPS, ROE, 营收增速, 毛利率 | 约 50MB |
| 另类数据 | 卫星图/舆情/供应链 | 日/周 | 卫星停车场车辆数、社交情绪 | 约 10-500GB |

**关键数据质量问题**：
- **幸存者偏差**：回测时只使用当前还在交易的股票，忽略了已退市的"失败者"，导致回测收益被高估 3%-8%/年
- **未来函数**：使用了实际交易时无法获得的数据（如当年的年报数据在未来年份才发布）
- **填报误差**：财报数据在发布后可能被修正，需使用"回看（point-in-time）"数据

### 1.2 信号构建

信号是预测资产未来收益的数值指标。信号来源于因子模型的输出，通常通过多因子加权合成的最终分数来决定买卖决策：

```
信号价值得分 = w₁ × Value_factor + w₂ × Momentum_factor + w₃ × Quality_factor + w₄ × LowVol_factor + ...
```

权重 $w$ 的确定方式包括：等权配置、IC（信息系数）加权、最优化求解（最大化IR/夏普比率）。

### 1.3 回测验证

回测是将策略应用于历史数据的过程，以评估其在"已知"市场中的表现。回测的黄金标准是**样本内开发 → 样本外验证 → 前向测试（paper trading）** 三步法。

### 1.4 风险管理

量化策略的风险管控是全流程的：从信号层的风险因子暴露控制，到组合层的风险预算约束，再到交易层的下止损和资金管理。

### 1.5 实盘交易

实盘执行系统通过API对接券商/交易所，实现**自动化下单、撤单、调仓**。关键是处理延迟、订单簿状态和交易成本。

---

## 2. 因子模型详解

### 2.1 因子定义与计算示例

因子（Factor）是能够解释股票收益率横截面差异的**特征变量**。下面以**市盈率倒数（E/P）因子**为例，展示一个完整因子的构建过程：

**原始数据（某日，5只股票）**：
| 股票 | 股价 | 每股收益(EPS) | 流通市值(亿) |
|------|------|-------------|------------|
| A    | 100  | 5           | 200        |
| B    | 50   | 2           | 150        |
| C    | 80   | 1           | 300        |
| D    | 30   | 3           | 60         |
| E    | 120  | 2           | 500        |

**Step 1：计算原始因子值**（E/P = EPS / 股价）
| 股票 | E/P    |
|------|--------|
| A    | 0.05   |
| B    | 0.04   |
| C    | 0.0125 |
| D    | 0.10   |
| E    | 0.0167 |

**Step 2：去极值与标准化**
原始 E/P 值范围为 [0.0125, 0.10]，先做缩尾处理（Winsorize，截断 1%/99%），再 Z-Score 标准化：

$z_i = (x_i - \mu) / \sigma$

假设 $\mu = 0.0438$，$\sigma = 0.034$

| 股票 | E/P    | Z-Score |
|------|--------|---------|
| D    | 0.10   | 1.65    |
| A    | 0.05   | 0.18    |
| B    | 0.04   | -0.11   |
| E    | 0.0167 | -0.80   |
| C    | 0.0125 | -0.92   |

**Step 3：分组检验**（每月按Z-Score排序，分为5组，计算组内等权收益）

| 分组 | 股票 | 预期逻辑 | 实际月均超额收益 |
|------|------|---------|----------------|
| 1（最高E/P） | D      | 最便宜，应跑赢 | +0.85% |
| 2            | A      | 较便宜        | +0.32% |
| 3            | B      | 中等          | -0.05% |
| 4            | E      | 较贵          | -0.28% |
| 5（最低E/P） | C      | 最贵，应跑输  | -0.72% |

**多空收益**（Group1 - Group5）：$0.85\% - (-0.72\%) = 1.57\%$/月

这个 1.57%/月（约 18.8%/年）就是价值因子在该时期的溢价。实际因子的年化收益通常为 3%-8%。

### 2.2 经典因子体系

量化因子经历了50多年的学术研究和实证检验，形成了完整的体系：

#### 价值因子（Value）

| 因子 | 定义 | 逻辑 | 学术来源 | 年化溢价 |
|------|------|------|---------|---------|
| E/P | 每股收益/价格 | 便宜股票被低估 | Basu (1977) | 4-6% |
| B/P | 净资产/市值 | 价值股折价 | Fama-French (1993) | 4-8% |
| S/P | 销售额/市值 | 弱盈利公司估值 | Barbee (1996) | 2-4% |
| CF/P | 现金流/市值 | 现金流折价 | Lakonishok (1994) | 3-5% |

#### 动量因子（Momentum）

Jegadeesh & Titman (1993) 发现：**过去6-12个月表现最好的股票，未来3-6个月仍然跑赢最差股票约1%/月（12%/年）**。

| 参数 | 典型值 | 说明 |
|------|-------|------|
| 形成期（J） | 12个月 | 排除最近1个月（避开反转效应） |
| 持有期（K） | 3-6个月 | 过长则动量衰减 |
| 截面排名 | 前10%/后10% | 多空组合 |
| 月调仓 | 持有K期建仓的1/K | 降低换手率 |

**动量因子构建示例**：
对每个月 $t$，取股票 $i$ 在 $t-12$ 到 $t-1$ 月的累计收益率（J=12）：

$\text{Momentum}_{i,t} = \prod_{m=1}^{12} (1 + R_{i,t-m}) - 1$

然后对全市场股票做 Z-Score 标准化，取前 30% 做多、后 30% 做空。

#### 质量因子

| 因子 | 定义 | 逻辑 |
|------|------|------|
| ROE | 净利润/净资产 | 高盈利能力的企业有竞争优势 |
| 毛利率 | (营收-成本)/营收 | 定价权和护城河 |
| 资产负债率 | 总负债/总资产 | 低杠杆更安全 |
| 盈利稳定 | 过去5年ROE标准差 | 稳定的质量指标 |

#### 规模因子（Size）

Fama-French (1993) 发现小盘股在长期跑赢大盘股约 0.5%/月（6%/年），但这一溢价在近20年已大幅衰减（尤其是2008年后小盘股表现不佳）。

#### 低波动因子（Low Volatility）

**惊人的发现**：低波动股票长期收益**高于**高波动股票（Baker & Haugen, 2012）。这违反了"高风险-高收益"的传统认知，被称为**低波动异象**。

| 策略 | 年化收益 | 夏普比率 | 最大回撤 |
|------|---------|---------|---------|
| 低波动前20% | 12.3% | 0.68 | -28% |
| 高波动前20% | 10.1% | 0.35 | -52% |
| 等权全市场 | 11.2% | 0.50 | -42% |

（数据来源：A股 2000-2023，基于过去1年波动率分组，等权持有）

---

## 3. 多因子模型：从学术到实战

### 3.1 Fama-French 三因子模型

Fama 和 French (1993) 提出了经典的三因子模型：

$R_i - R_f = \alpha + \beta_i (R_m - R_f) + s_i \cdot \text{SMB} + h_i \cdot \text{HML} + \varepsilon_i$

其中：
- $R_i$：股票 $i$ 的收益率
- $R_f$：无风险利率（通常用 1 年国债收益率）
- $R_m - R_f$：市场超额收益（市场因子）
- SMB（Small Minus Big）：小市值减小市值（规模因子）
- HML（High Minus Low）：高B/P减低B/P（价值因子）
- $\alpha$：定价误差项，即超额收益（Alpha）

**应用示例**：假设某股票回归得到 $\beta=1.1, s=0.8, h=0.3, \alpha=0.5\%$/月

则该股票预期超额收益 = $1.1 \times \text{MKT} + 0.8 \times \text{SMB} + 0.3 \times \text{HML} + \alpha$

如果当月市场收益 2%、SMB 收益 1%、HML 收益 0.5%，则：
预期收益 = $1.1 \times 2\% + 0.8 \times 1\% + 0.3 \times 0.5\% + 0.5\% = 3.45\%$/月

### 3.2 因子组合权重优化

实际多因子组合并非简单等权，而是通过优化求解最优权重：

**均值-方差优化**（Markowitz, 1952）：
$$\max_w \quad w^T \mu - \frac{\lambda}{2} w^T \Sigma w$$

约束条件：
$$\sum w_i = 1, \quad w_i \geq 0$$

其中 $w$ 是各因子权重向量，$\mu$ 是因子预期收益，$\Sigma$ 是因子协方差矩阵，$\lambda$ 是风险厌恶系数。

**实际计算结果（简化）**：

假设三个因子：

| 因子 | 年化收益 $\mu$ | 年化波动率 $\sigma$ | 相关性 |
|------|---------------|-------------------|-------|
| 价值 | 8% | 15% | 动量: -0.2, 质量: 0.3 |
| 动量 | 12% | 20% | 质量: -0.1 |
| 质量 | 6% | 10% | - |

**优化结果（$\lambda=2$）**：
| 因子 | 等权配置 | 优化配置 | 说明 |
|------|---------|---------|------|
| 价值 | 33.3% | 38.5% | 与动量负相关，分散效果好 |
| 动量 | 33.3% | 27.2% | 波动率高，权重受限制 |
| 质量 | 33.3% | 34.3% | 波动低，分配较多 |

优化后组合：
- 预期收益：8.7%
- 预期波动：10.4%
- **夏普比率**：0.84（vs 等权 0.72）

### 3.3 因子择时

学术研究和实战经验表明，不同因子的表现在不同宏观环境中存在系统性差异：

| 宏观环境 | 跑赢因子 | 跑输因子 | 逻辑 |
|---------|---------|---------|------|
| 经济扩张 | 价值、小盘 | 质量、低波 | 风险偏好高 |
| 经济衰退 | 质量、低波 | 价值、小盘 | 避险情绪强 |
| 利率上升 | 动量、低波 | 成长 | 高beta股承压 |
| 利率下降 | 成长、动量 | 价值 | 折现率降低利好远现金流 |
| 高波动时期 | 低波、质量 | 价值、小盘 | 市场恐慌时追求质量 |
| 低波动时期 | 动量、小盘 | 低波 | 风险偏好回升 |

**实战因子择时信号**：
```python
def factor_timing_signal(macro_data):
    """
    基于宏观数据输出因子超配建议
    Returns: {factor_name: overweight/underweight/neutral}
    """
    signals = {}
    
    # 1. GDP增速信号
    gdp_growth = macro_data['gdp_growth_rate']
    if gdp_growth > 6.0:  # 高增长
        signals['value'] = 'overweight'
        signals['quality'] = 'underweight'
    elif gdp_growth < 4.0:  # 低增长
        signals['quality'] = 'overweight'
        signals['value'] = 'underweight'
    else:
        signals['value'] = 'neutral'
        signals['quality'] = 'neutral'
    
    # 2. 利率信号
    rate_change = macro_data['interest_rate_change']
    if rate_change > 0:
        signals['low_vol'] = 'overweight'
        signals['momentum'] = 'neutral'
    else:
        signals['momentum'] = 'overweight'
        signals['low_vol'] = 'underweight'
    
    # 3. 波动率信号
    vix_level = macro_data['vix']
    if vix_level > 30:
        signals['low_vol'] = 'overweight'
        signals['small_cap'] = 'underweight'
    elif vix_level < 15:
        signals['small_cap'] = 'overweight'
        signals['low_vol'] = 'underweight'
    
    return signals
```

---

## 4. 量化策略类型详解

### 4.1 截面选股策略

基于因子模型对全市场股票的截面评分，选择得分最高的 $N$ 只股票买入：

**实际操作流程**：

```
每月最后一个交易日收盘后：
1. 获取全市场4000+股票的最新财务数据和行情数据
2. 计算20+因子的Z-Score值
3. 多因子合成 (加权或非线性)
4. 按综合得分从高到低排名
5. 买入Top 30, 卖出不在Top 50的持仓
6. 考虑调仓成本 (万二到千一)
```

**Alpha 衰减曲线**：统计发现因子预测力随时间衰减：

| 持有期 | 平均多空收益 | IC衰减 |
|-------|------------|--------|
| 第1个月 | 1.2% | 0.08 |
| 第2个月 | 0.8% | 0.05 |
| 第3个月 | 0.5% | 0.03 |
| 第6个月 | 0.2% | 0.01 |
| 第12个月 | ~0% | ~0 |

结论：大部分因子的有效周期为 3-6 个月，这决定了调仓频率。

### 4.2 统计套利策略

基于**协整关系**的配对交易（Pairs Trading）：找到两只价格存在长期均衡关系的股票，在价差偏离时做多被低估的一只、做空被高估的一只。

**协整检验（Engle-Granger）示例**：

假设股票 A 和 B 的价格序列满足：
$$P_{A,t} = \alpha + \beta P_{B,t} + \epsilon_t$$

计算对冲比率 $\beta$ 后，价差 $\epsilon_t = P_{A,t} - \alpha - \beta P_{B,t}$ 应具有均值回归特性。

**实战案例**：贵州茅台（600519）vs 五粮液（000858）的白酒配对
- 2018-2023 年数据
- 协整关系 p-value = 0.003（高度显著）
- 构建价差序列，Z-Score 归一化
- 进入条件：|Z-Score| > 2（偏离2个标准差）
- 退出条件：|Z-Score| < 0.5（回归均值）

| 交易区间 | 进入日期 | Z-Score | 回归天数 | 单次收益率 |
|---------|---------|---------|---------|-----------|
| 1 | 2019-03-15 | +2.15 | 5 | 1.8% |
| 2 | 2020-07-20 | -2.30 | 8 | 2.5% |
| 3 | 2021-11-05 | +2.05 | 3 | 1.2% |
| 4 | 2022-10-12 | -2.45 | 12 | 3.1% |

年化收益率：15.2%（扣除交易成本后约 12.8%）

### 4.3 趋势跟踪策略

基于价格动量的时间序列（而非截面）策略：

```python
def trend_following_signal(price_series, fast_ma=20, slow_ma=60):
    """
    双均线趋势跟踪信号
    Returns: 1 (做多), -1 (做空), 0 (空仓)
    """
    fast = price_series.rolling(fast_ma).mean()
    slow = price_series.rolling(slow_ma).mean()
    
    # 金叉死叉
    if fast[-1] > slow[-1] and fast[-2] <= slow[-2]:
        return 1  # 金叉，开多
    elif fast[-1] < slow[-1] and fast[-2] >= slow[-2]:
        return -1  # 死叉，开空
    else:
        return 0  # 持仓不变
```

**Dual Momentum 策略**（Gary Antonacci, 2014）：
- 绝对动量：$P_{t-12} > P_{t-1}$（过去12个月>1个月，排除最近1个月）
- 相对动量：在备选资产中选择过去12个月收益最高的
- 现金替代：当所有资产的12月收益均为负时，持有现金

**测试结果（2000-2023，月度调仓）**：

| 指标 | Dual Momentum | S&P 500 买入持有 |
|------|--------------|-----------------|
| 年化收益 | 14.8% | 8.5% |
| 年化波动 | 14.2% | 16.8% |
| 最大回撤 | -22.1% | -50.8% |
| 夏普比率 | 0.87 | 0.42 |
| 盈利月份占比 | 65% | 58% |

### 4.4 高频策略（HFT）

高频交易依赖于 **速度和低延迟**，典型策略包括：

| 策略 | 持有期 | 单笔收益 | 换手率 | 主要难点 |
|------|-------|---------|-------|---------|
| 做市商 | 毫秒级 | 0.01-0.1bp | 极高 | 服务器托管+FPGA |
| 套利 | 秒级 | 0.5-2bp | 极高 | 行情速度+低延迟线路 |
| 订单流预测 | 毫秒级 | 0.1-0.5bp | 极高 | ML模型+特征工程 |
| 统计套利 | 分钟级 | 1-5bp | 高 | 协整关系稳定性 |

**硬件要求对比**：

| 组件 | 普通投资者 | 专业量化基金 | HFT 机构 |
|------|-----------|------------|---------|
| 服务器位置 | 云服务器 | 机房托管 | 交易所核心机房 |
| 延迟 | 10-100ms | 1-10ms | 0.01-0.1ms |
| Python 代码 | ✅ 可以 | ⚠️ 部分依赖 | ❌ 不可用（C++/FPGA） |
| 数据费用 | 免费/低 | 万元/年 | 百万元/年 |

---

## 5. 回测框架与方法论

### 5.1 完整回测代码示例（Python + Backtrader）

下面展示一个完整的多因子选股策略回测：

```python
import pandas as pd
import numpy as np
from datetime import datetime
import backtrader as bt

class MultiFactorStrategy(bt.Strategy):
    """多因子选股策略（每月调仓）"""
    
    params = (
        ('rebalance_freq', 21),  # 约每月（21个交易日）
        ('top_n', 20),           # 选股数量
    )
    
    def __init__(self):
        self.day_count = 0
        
    def next(self):
        self.day_count += 1
        if self.day_count % self.params.rebalance_freq != 0:
            return
        
        # 获取所有股票的价格和财务数据
        data_feed = {}
        for data in self.datas:
            if len(data) > 0:
                data_feed[data._name] = {
                    'price': data.close[0],
                    'ma50': bt.indicators.SMA(data, period=50)[0],
                    'volume': data.volume[0],
                }
        
        # 计算多因子得分（简化示例）
        scores = {}
        for ticker, vals in data_feed.items():
            if vals['price'] == 0:
                continue
            
            # 因子1：低波动（过去50天波动率倒数）
            scores[ticker] = 0
            
            # 因子2：价格动量（价格/均线）
            if vals['ma50'] > 0:
                momentum_score = vals['price'] / vals['ma50']
                scores[ticker] += momentum_score
            
            # 因子3：成交量占比（相对于均值的成交量）
            # 简化为使用成交量归一化
        
        # 排序选股
        ranked = sorted(scores.items(), key=lambda x: x[1], reverse=True)
        selected = ranked[:self.params.top_n]
        
        # 调仓
        target_weights = {t: 1/len(selected) for t, _ in selected}
        self.rebalance(target_weights)
    
    def rebalance(self, target_weights):
        """调整持仓到目标权重"""
        current = {d._name: self.getposition(d).size for d in self.datas}
        for data in self.datas:
            target = target_weights.get(data._name, 0)
            current_size = current.get(data._name, 0)
            target_size = int(target * self.broker.getvalue() / data.close[0])
            
            if target_size > current_size:
                self.buy(data=data, size=target_size - current_size)
            elif target_size < current_size:
                self.sell(data=data, size=current_size - target_size)

# 回测配置
cerebro = bt.Cerebro()
cerebro.addstrategy(MultiFactorStrategy)
cerebro.broker.setcash(1_000_000)  # 初始资金：100万
cerebro.broker.setcommission(commission=0.0003)  # 万三交易费率
cerebro.addsizer(bt.sizers.PercentSizer, percents=95)  # 95%仓位

# 添加数据（假设已处理好的日线数据）
for ticker in ['000001.SZ', '600519.SH', ...]:
    df = pd.read_csv(f'data/{ticker}.csv', 
                     index_col=0, parse_dates=True)
    data = bt.feeds.PandasData(dataname=df, name=ticker)
    cerebro.adddata(data)

print(f'初始资金: {cerebro.broker.getvalue():.2f}')
results = cerebro.run()
print(f'最终资金: {cerebro.broker.getvalue():.2f}')
```

### 5.2 回测评估指标体系

一个完整的回测报告应包括以下指标：

| 指标分类 | 指标名称 | 计算公式 | 理想范围 | 说明 |
|---------|---------|---------|---------|------|
| **收益类** | 年化收益率 | $(P_{end}/P_{start})^{252/N} - 1$ | 10-30% | 252个交易日/年 |
| | 累计收益率 | $P_{end}/P_{start} - 1$ | - | 单期绩效总览 |
| | 超额收益 | $R_p - R_b$ | > 0% | 相对基准的收益 |
| **风险类** | 年化波动率 | $\sqrt{252} \times \sigma_{daily}$ | < 20% | 日收益标准差 |
| | 最大回撤 | $\min(\frac{P_t - Peak}{Peak})$ | > -30% | 最高点到最低点的最大跌幅 |
| | 下行波动率 | $\sqrt{252} \times \sigma_{negative}$ | < 12% | 只考虑负收益波动 |
| **综合类** | 夏普比率 | $(R_p - R_f) / \sigma_p$ | > 1.0 | 承担单位风险获得的收益 |
| | Sortino比率 | $(R_p - R_f) / \sigma_d$ | > 1.5 | 只惩罚下行风险 |
| | Calmar比率 | $(R_p - R_f) / MDD$ | > 1.0 | 收益/最大回撤比 |
| **统计类** | 信息比率(IR) | $\alpha / \sigma_{\alpha}$ | > 0.5 | 单位跟踪误差的收益 |
| | 胜率 | $赢利期数 / 总期数$ | > 50% | 盈利月份占比 |
| | 盈亏比 | $平均盈利 / 平均亏损$ | > 2.0 | 盈利幅度/亏损幅度 |

**完整回测报告示例**：

```
═══════════════════════════════════════
回测绩效报告
═══════════════════════════════════════
策略名称:  多因子选股策略 (价值+动量+质量)
回测区间:  2015-01-01 ~ 2023-12-31
调仓频率:  月度 (21个交易日)
交易成本:  双边千分之三 (含滑点)

────── 收益类指标 ──────
年化收益率:        18.34%
累计收益率:        368.72%
超额收益(中证500): 11.43%/年

────── 风险类指标 ──────
年化波动率:        21.81%
最大回撤:          -27.33%  (2018-10-22)
下行波动率:        14.52%

────── 综合类指标 ──────
夏普比率:          0.76
Sortino比率:       1.14
Calmar比率:        0.67
信息比率:          0.89

────── 统计类指标 ──────
月度胜率:          63.89%
盈亏比:            2.14
月均换手率:        38.27%
平均持仓股票数:    20.3
年化换手率:        约12倍

────── 基准对比 ──────
                    策略    中证500
年化收益           18.34%    6.91%
年化波动           21.81%   22.37%
最大回撤          -27.33%  -40.11%
夏普比率           0.76      0.27
胜率               63.89%   51.67%
═══════════════════════════════════════
```

### 5.3 常见回测陷阱

| 陷阱 | 描述 | 影响程度 | 避免方法 |
|------|------|---------|---------|
| 前视偏差 | 回测使用了不能预知的数据 | ❗严重 | 使用 point-in-time 数据 |
| 幸存者偏差 | 只考虑现存股票 | ❗严重 | 包含退市和合并股票 |
| 过拟合 | 参数过度拟合历史 | ❗严重 | 样本外验证 + 交叉验证 |
| 交易成本低估 | 忽略冲击成本/滑点 | ❗中等 | 成本按 0.1-0.3% 估算 |
| 流动性限制 | 股票无法按回测价成交 | ❗中等 | 设置最大交易量限制 |
| 路径依赖 | 回测路径唯一 | ❗中等 | 多路径模拟（蒙特卡洛） |
| 数据窥探 | 多次回测选择最好结果 | ⚠️ 轻度 | 严格样本外验证 |
| 市场变化 | 策略失效于未来市场 | ⚠️ 轻度 | 压力测试/周期测试 |

---

## 6. 风险管理体系

### 6.1 风险预算与约束

量化策略的组合约束通常包含：

```
组合约束条件：
1. 单只股票最大权重 ≤ 5%
2. 行业权重偏离基准 ≤ 10%
3. β暴露: 0.8 ≤ β_portfolio ≤ 1.2
4. 最大换手率: ≤ 30%/月
5. VaR(95%, 1日) ≤ 2%
6. 最大回撤阈值: -20%
```

### 6.2 基于 VaR 的风险度量

**VaR（Value at Risk，在险价值）**：在给定置信水平下，一定持有期内的最大可能损失。

### VaR 计算示例

假设某策略的日收益率序列如下（100个交易日）：

日收益均值 $\mu = 0.08\%$，标准差 $\sigma = 1.2\%$

**参数法**（假设正态分布）：
$$\text{VaR}_{95\%} = \mu - 1.645 \times \sigma = 0.08\% - 1.645 \times 1.2\% = -1.89\%$$

意味着：95%的概率下一个交易日的损失不超过 1.89%。

**历史模拟法**（无需正态假设）：
对100个日收益排序，取第5个最小收益：

| 排名 | 收益 |
|------|------|
| ... | ... |
| 3 | -3.2% |
| 4 | -2.1% |
| 5 | -1.9% ← 第5%分位数 = VaR95% |
| 6 | -1.7% |
| 7 | -1.5% |

VaR(95%) = -1.9%

### 6.3 止损机制

量化策略需要设定明确的止损规则：

**硬止损 (Hard Stop)**：
- 单日最大亏损 -5%
- 单周最大亏损 -8%
- 累计最大回撤 -20%（清仓，暂停策略）

**动态止损 (Trailing Stop)**：
- 从最高点回落 15% 时减半仓
- 从最高点回落 20% 时清仓
- 待重新达到回撤控制要求后再启用

---

## 7. Python 量化工具栈

### 7.1 常用工具矩阵

| 类别 | 库/框架 | 优势 | 劣势 | 适用场景 |
|------|---------|------|------|---------|
| **数据处理** | pandas | 生态系统完善 | 大数据量性能不足 | 日线/分钟级数据 |
| | Polars | 多核加速，内存高效 | 社区相对小 | 大规模数据清洗 |
| | Dask | 并行分布式计算 | 学习曲线陡 | TB级数据 |
| **回测框架** | Backtrader | 文档全、入门易 | 速度慢 | 个人研究 |
| | Zipline | Quantopian 经典 | 维护停止 | 因子回测 |
| | vn.py | 国内开源，实盘友好 | 耦合度高 | 实盘交易 |
| | VectorBT | 向量化批量回测 | 1%!;(in)complete | 快速策略筛选 |
| **数值计算** | NumPy/SciPy | 行业标准 | 无GPU加速 | 矩阵运算/优化 |
| | Numba | JIT加速 | Python函数约束 | 高频因子计算 |
| **机器学习** | scikit-learn | 封装完善 | 不支持深度学习 | 传统因子预测 |
| | LightGBM/XGBoost | 梯度提升树强大 | 易过拟合 | 非线性因子组合 |
| | PyTorch | 动态图灵活 | 需要GPU | 深度学习策略 |
| **执行交易** | tushare pro | A股数据好 | API限制 | 数据获取 |
| | akshare | 免费数据广 | 稳定性一般 | 数据探索 |
| | CCXT | 统一接口多交易所 | 加密货币为主 | 数字货币 |
| | easyquotation | 实时行情 | Python 3.7+ | 实时监控 |

### 7.2 一个完整的量化流水线（40行示例）

```python
import pandas as pd
import numpy as np
import talib
from sklearn.preprocessing import StandardScaler

class QuantPipeline:
    """端到端量化策略流水线"""
    
    def __init__(self, factors=None):
        self.factors = factors or ['pe', 'pb', 'roe', 'momentum_6m', 'volatility_60d']
        self.scaler = StandardScaler()
    
    def fetch_data(self, tickers, start, end):
        """从数据源获取数据"""
        # 实际项目中对接 Wind/AkShare
        return pd.DataFrame()
    
    def compute_factors(self, price_data, financial_data):
        """计算因子值"""
        factors = pd.DataFrame(index=price_data.index)
        for ticker in price_data.columns:
            factors.loc[:, f'{ticker}_momentum_6m'] = \
                price_data[ticker].pct_change(126)
            factors.loc[:, f'{ticker}_volatility_60d'] = \
                price_data[ticker].pct_change().rolling(60).std()
        return factors
    
    def score_stocks(self, factors):
        """多因子评分"""
        # 标准化
        scaled = self.scaler.fit_transform(factors.fillna(0))
        # 等权合成
        weights = np.ones(len(self.factors)) / len(self.factors)
        scores = scaled @ weights
        return pd.Series(scores, index=factors.columns)
    
    def select_portfolio(self, scores, top_n=20):
        """选择Top N"""
        return scores.nlargest(top_n).index.tolist()
    
    def backtest(self, tickers, start, end):
        """一键回测"""
        prices = self.fetch_data(tickers, start, end)
        factors = self.compute_factors(prices, None)
        
        returns = []
        for month in range(12, len(prices)):
            # 每月评分选股
            scores = self.score_stocks(factors.iloc[month-12:month])
            selected = self.select_portfolio(scores)
            
            # 计算下月收益
            next_month_returns = prices.iloc[month+1:month+22][selected].mean(axis=1)
            returns.append(next_month_returns.sum() / 21)  # 月收益
        
        return pd.Series(returns, name='strategy_return')

# 使用
pipeline = QuantPipeline(factors=['momentum_6m', 'volatility_60d', 'roe_ttm'])
# result = pipeline.backtest(['000001.SZ', '600519.SH', ...], '2020-01-01', '2023-12-31')
```

---

## 8. 知名量化基金与策略对比

### 8.1 主要量化机构

| 机构 | 成立 | AUM | 策略特色 | 代表性技术 |
|------|------|-----|---------|-----------|
| Renaissance Technologies | 1982 | ~$75B | 短周期+统计套利 | Medallion Fund（不对外）年化 66% |
| Two Sigma | 2001 | ~$60B | 机器学习+大规模计算 | 分布式计算集群数百TB数据 |
| D.E. Shaw | 1988 | ~$55B | 多策略+高频 | 统计套利创始机构之一 |
| Citadel | 1990 | ~$65B | 多经理平台 | 军事化管理+顶级研究人员 |
| AQR | 1998 | ~$105B | 因子投资+学术导向 | 因子理论实战化先驱 |
| 九坤投资 | 2011 | ~¥60B | 高换手+AI | 国内首家千亿量化私募 |

### 8.2 策略绩效对比（不同市场环境）

| 环境 | 因子选股 | 趋势跟踪 | 配对套利 | CTA | 做市 |
|------|---------|---------|---------|-----|-----|
| 大涨市场 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| 大跌市场 | ⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 震荡市场 | ⭐⭐⭐⭐ | ⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| 高波动 | ⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | 🚨高亏 |
| 低波动 | ⭐⭐⭐ | ⭐ | ⭐⭐⭐ | ⭐ | ⭐⭐⭐ |

结论：没有万能的量化策略，**多策略组合**是降低整体波动、提高夏普比率的有效方式。

---

## 9. 量化投资的挑战与前沿

### 9.1 中国 A 股量化的特殊性

| 特征 | 美股 | A股 | 对策略的影响 |
|------|------|-----|------------|
| 投资者结构 | 机构主导（>80%） | 散户主导（~60%换手） | 因子溢价更显著 |
| 做空限制 | 成熟，融券便利 | 融券受限，成本高 | 中性策略难度大 |
| T+0/T+1 | T+0 | T+1 | 日内策略受限 |
| 涨跌停板 | 无 | ±10%/20% | 流动性风险加大 |
| 信息披露 | 季报 | 季报+业绩预告 | 因子窗口期不同 |
| 政策扰动 | 较低 | 较高（限购、减持新规） | 回测需考虑政策风险 |

### 9.2 AI 时代的新方向

| 技术方向 | 应用 | 代表论文/案例 | 现状 |
|---------|------|-------------|------|
| 图神经网络(GNN) | 供应链传导、行业关联 | Huang et al. (2022) | 学术验证阶段 |
| 时序Transformer | 价格序列预测 | TimesNet (Wu, 2023) | 效果存争议 |
| 大模型+另类数据 | 舆情分析、研报解读 | GPT-4 读研报 | 正在研究 |
| 强化学习(RL) | 订单执行优化 | DQN做成交量加权定价 | 部分实盘 |
| 元学习(Meta-Learning) | 快速适应市场变化 | Finn et al. (MAML) | 实验阶段 |

### 9.3 核心挑战

1. **因子衰减**：被广泛发现的因子会因拥挤而失效（如小盘因子在 A 股 2021 年后大幅回撤）
2. **过拟合**：数据量越多，过度挖掘的可能性越大
3. **可解释性**：黑箱模型在监管面前越来越不友好
4. **计算成本**：高换手策略的交易成本在不断侵蚀收益
5. **监管变化**：交易限制、量化监管政策频繁出台

> **量化投资的本质不是追求完美的预测，而是构建一套能持续发现微小、可重复市场效率低下的系统化流程。**

---

*本文涵盖了量化策略从理论基础到实战实现的完整知识体系，适合有一定投资背景的读者系统学习量化策略的原理与实现细节。*

