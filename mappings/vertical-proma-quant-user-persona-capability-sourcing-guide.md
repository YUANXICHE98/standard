# Vertical PROMA Quant User Persona And Capability Sourcing Guide

## Goal

这份文档回答 4 个落地问题：

1. 这个量化平台到底给谁用
2. 这些用户会问什么，不会问什么
3. 因子库 / 模型库 / 策略库 / 训练入口该放什么
4. 哪些东西可以接进平台，哪些东西只能作为参考，不能直接当“已接通能力”

这份文档不是科研综述，而是平台装配指南。

重点不是“有什么模型很酷”，而是：

- 用户能不能真的拿它来算
- 放进平台后是不是讲得清楚
- 出结果时能不能说清来源
- 失败时会不会老老实实报错

## Reference Baseline

凡提到 `PROMA` 或 `Vertical PROMA`，默认参考：

- Upstream PROMA: `https://github.com/ErlichLiu/Proma`
- Local Vertical docs: `/Users/cheyuanxi/Desktop/vertical-proma-docs-2026-04-07`

这份文档同时参考了当前公开生态中的一些常见开源项目，用来判断“哪些更适合放到平台库里”：

- Qlib: `https://github.com/microsoft/qlib`
- vectorbt: `https://github.com/polakowo/vectorbt`
- FinRL: `https://github.com/AI4Finance-Foundation/FinRL`
- Backtrader: `https://github.com/mementum/backtrader`
- PyPortfolioOpt: `https://github.com/PyPortfolio/PyPortfolioOpt`
- Freqtrade: `https://github.com/freqtrade/freqtrade`
- TA-Lib Python: `https://github.com/TA-Lib/ta-lib-python`
- CCXT: `https://github.com/ccxt/ccxt`
- QuantStats: `https://github.com/ranaroussi/quantstats`
- Alphalens: `https://github.com/quantopian/alphalens`
- mlfinlab: `https://github.com/hudson-and-thames/mlfinlab`
- Darts: `https://github.com/unit8co/darts`
- GluonTS: `https://github.com/awslabs/gluonts`
- PatchTST: `https://github.com/yuqinie98/PatchTST`
- TimesFM: `https://github.com/google-research/timesfm`
- Nixtla / TimeGPT stack: `https://github.com/Nixtla/nixtla`
- FinGPT: `https://github.com/AI4Finance-Foundation/FinGPT`
- FinRobot: `https://github.com/AI4Finance-Foundation/FinRobot`
- QuantConnect Lean: `https://github.com/QuantConnect/Lean`

## First Rule: Test By Persona, Not By Engineer Mood

后续测试不要先想“我会不会点这个按钮”。

先想：

- 谁在用
- 他想赚什么信息差
- 他会怎么开口
- 他能接受什么失败
- 他最不能接受什么假结果

推荐默认使用下面 5 类用户画像。

## Persona 1: Fast Decision Trader

这类人不是来做论文，也不是来做模型展板。

他要的是：

- 现在能不能看
- 哪几个位置重要
- 为什么重要
- 如果跌破 / 突破，下一步怎么看

他常见问题：

- “XRP 如果跌破 1.3，下一个支撑区间在哪？”
- “BTC 现在这个位置是追涨还是等回踩？”
- “ETH 和 SOL 这两天谁更值得盯？”

他最需要：

- 实时 / 近实时行情
- 技术因子
- 简单清楚的信号解释
- 明确失败，而不是假答案

## Persona 2: Strategy Builder

这类人不是只想听判断，他要把判断变成可复用规则。

他常见问题：

- “把这个信号做成策略看看”
- “这个策略过去 180 天收益、回撤、胜率怎样”
- “如果信号成立，能不能放进策略库继续跟踪”

他最需要：

- 因子与策略引用稳定
- 回测输入输出清楚
- 交易记录、收益曲线、风险指标可复核
- 策略结果和策略定义能关联

## Persona 3: Research Analyst

这类人不是只看一个点位，而是要比较一组标的、一组因子、一组解释。

他常见问题：

- “比较 BTC、ETH、XRP 当前状态，谁更值得继续研究”
- “这组因子里哪些对短线更有用”
- “这个结论的依据来自哪些数据和哪些因子”

他最需要：

- 多标的筛选
- 因子排序
- 因子有效性评估
- 可追溯的结果来源

## Persona 4: Portfolio / Allocation User

这类人关心的不是单个点位，而是组合怎么配、风险怎么压。

他常见问题：

- “这几个标的怎么配比较稳”
- “回撤怎么控”
- “组合里谁在拉高波动”

他最需要：

- 组合优化
- 风险预算
- 相关性与协方差分析
- 再平衡规则

## Persona 5: AI-Assisted Financial Operator

这类人会用自然语言交代复杂任务，但他不是来聊天的。

他会说：

- “先分析，再回测，再决定要不要入库”
- “结合行情、新闻、因子一起看”
- “如果数据不够就报错，不要帮我补”

他最需要：

- 多阶段编排
- 工具与模型串联
- 过程可见
- 失败点可见

## What Should Go Into Factor Library

因子库不要做成“所有数学指标大全”。

应该做成“用户会真实拿来判断或筛选的因子集合”。

建议至少分 5 层：

### 1. Basic Technical Factors

适合放：

- MA / EMA
- MACD
- RSI
- Bollinger Bands
- ATR
- OBV
- VWAP

适合来源：

- TA-Lib
- 自研轻量实现

为什么该放：

- 用户问得最多
- 最容易和图形、位置、策略解释对上
- 能直接支撑快决策与基础策略

### 2. Cross-Sectional Factors

适合放：

- momentum
- reversal
- volatility
- liquidity
- value
- quality
- size

适合来源：

- Qlib
- 自研 ranking factor pipeline
- Alphalens 风格评估

为什么该放：

- 这是“多标的比较”“市场筛选”的核心
- 能直接支撑“谁更值得继续研究”

### 3. Risk / Structure Factors

适合放：

- rolling volatility
- downside deviation
- max drawdown proxy
- correlation to benchmark
- beta
- regime / trend state

适合来源：

- QuantStats
- mlfinlab
- 自研风险模块

为什么该放：

- 不然平台只会给方向，不会给风险

### 4. Microstructure / Trading Factors

适合放：

- spread
- imbalance
- volume burst
- funding / basis
- order-book skew

前提：

- 只有在真实数据接通时才放进可执行层
- 否则只能标成 `planned` 或 `partial`

### 5. Alternative Data Factors

适合放：

- news sentiment
- event count
- topic heat
- filing /公告事件标签

适合来源：

- FinGPT
- 自接新闻 / 文本源
- Tavily 检索后二次结构化

注意：

- 这类因子默认不能单独装成“结论”
- 必须标清文本来源与时间

## What Should Go Into Model Library

模型库不是“论文陈列柜”。

应按用途拆：

### A. Tabular / Ranking Models

优先级最高，最实用。

适合放：

- LightGBM
- XGBoost
- CatBoost
- Qlib 内置常见表格模型工作流

适合用途：

- 多标的排序
- 因子组合打分
- next-period ranking

理由：

- 工程成本低
- 可解释性比纯深度模型强
- 适合先把平台做成能用，而不是做成论文橱窗

### B. Time-Series Forecast Models

适合放：

- Darts
- GluonTS
- PatchTST
- TimesFM
- Nixtla / TimeGPT stack

适合用途：

- 区间预测
- 波动率预测
- 多步时间序列预测

注意：

- 这些模型适合放进“可选分析引擎”
- 不应默认作为所有用户问题的主回答器

### C. Financial LLM / Text Models

适合放：

- FinGPT
- FinRobot

适合用途：

- 新闻摘要
- 财报 / 公告 / 事件解释
- 文本辅助信号

注意：

- 这些模型更适合作为“解释层”和“文本特征层”
- 不适合作为真假执行的唯一依据

### D. RL / Agent Models

适合放：

- FinRL

适合用途：

- 仓位控制实验
- allocation / timing 联合决策研究

注意：

- 更适合研究模式
- 不应默认上升为主工作台第一入口

## What Should Go Into Strategy Library

策略库应按“用户会不会真的调它”来放，不按“名字听起来高级”来放。

建议分 4 类。

### 1. Baseline Strategies

必须有：

- moving average crossover
- MACD trend following
- RSI mean reversion
- breakout / channel breakout

意义：

- 用来验证平台基本闭环
- 用来给用户建立共同语义

### 2. Screen And Rank Strategies

适合放：

- top-k factor ranking
- momentum ranking
- quality + momentum 组合筛选
- volatility filter

意义：

- 直接服务“比较一组标的”

### 3. Portfolio Strategies

适合放：

- equal weight
- risk parity
- min volatility
- Black-Litterman
- HRP

适合来源：

- PyPortfolioOpt

### 4. Execution / Risk Overlay Strategies

适合放：

- stop loss
- take profit
- trailing stop
- max position cap
- volatility targeting

意义：

- 没这层，平台只有“想法”没有“落地规则”

## What To Use For Live / Broker / Exchange Connection

这里不要自己重复造一层世界。

优先整合：

- CCXT: 交易所行情与下单接入口
- Freqtrade: crypto 侧执行与策略样板
- Lean: 更完整的 research -> backtest -> deploy 框架参考
- Backtrader / RQAlpha: 偏经典回测框架

但要记住：

- 这些不是“模型库”
- 这些是运行层或执行层

## What To Train

“训练点啥”不要一上来就说训练大模型。

建议优先从下面几类训练目标开始：

### 1. Ranking Labels

训练：

- 下一个周期谁更强
- top-k 排名
- 因子组合打分

适合：

- 表格模型
- Qlib 风格研究流

### 2. Return / Direction Labels

训练：

- 未来 1/5/20 period return
- up/down class
- breakout probability

适合：

- 轻量监督模型
- 时间序列模型

### 3. Risk Labels

训练：

- volatility regime
- drawdown warning
- downside probability

意义：

- 这比单纯预测价格更适合平台落地

### 4. Text / Event Labels

训练：

- news sentiment
- event polarity
- macro / sector topic impact

适合：

- FinGPT
- 文本 embedding + ranking

### 5. Allocation / Action Labels

训练：

- hold / reduce / add
- allocation weights
- rebalance suggestion

适合：

- FinRL
- 组合优化模块

## Recommended Initial Stack

如果目标是“先把平台做成真的能用”，推荐第一阶段只放：

### Factor Library

- TA-Lib 风格基础技术因子
- 3 到 5 个 cross-sectional factors
- 2 到 3 个风险因子

### Model Library

- 1 个 ranking baseline
- 1 个 forecasting baseline
- 1 个文本辅助模型

白话版：

- 一个会排标的
- 一个会看时序
- 一个会读新闻

### Strategy Library

- 3 个 baseline 策略
- 2 个筛选策略
- 2 个风控 overlay

### Data / Runtime

- 1 个行情入口
- 1 个新闻 / 检索入口
- 1 个回测入口
- 1 个 artifact 落盘入口

## What Should Not Be Put In At The Beginning

一开始不要塞：

- 一堆论文模型
- 一堆名字很大但跑不通的 RL agent
- 一堆没有真实数据源的另类因子
- 一堆不能解释来源的“AI 综合评分”

这些最容易把平台做成：

- 看起来很满
- 实际上不可信
- 用户越用越不知道结果怎么来的

## User Persona -> Library Mapping

| Persona | 最该优先开放 | 暂时不要先放太重 |
| --- | --- | --- |
| Fast Decision Trader | 技术因子、支撑阻力、基础策略、风险提示 | 复杂 RL、花哨长预测 |
| Strategy Builder | baseline 策略、回测、交易记录、策略入库 | 纯聊天解释器 |
| Research Analyst | 多标的筛选、因子排序、factor evaluation | 只给单标的结论的页面 |
| Portfolio User | 组合优化、风险分解、再平衡 | 只会看 MACD 的单资产页 |
| AI-Assisted Operator | 多阶段编排、日志、artifact、审批/失败反馈 | 静态 dashboard、假完成提示 |

## Platform Taste

你说得对，这个平台不是“科研平台”。

它更像：

- 带计算能力的研究工作台
- 带真实执行链的策略工作台
- 带来源约束的金融分析工作台

所以平台里的库不该按“研究领域”去堆。

而该按：

- 用户真实任务
- 可执行链闭环
- 来源可解释
- 失败可暴露

去放。

## Short Recommendation

如果现在就要落地，最稳的组合不是“最先进”，而是：

- `Qlib / LightGBM` 一类做排序和因子研究
- `TA-Lib` 一类做基础技术因子
- `vectorbt / Backtrader / Lean` 一类做回测与策略闭环
- `PyPortfolioOpt` 一类做组合层
- `CCXT` 一类做交易所接入
- `FinGPT / FinRobot` 一类做文本辅助
- `Darts / GluonTS / TimesFM / PatchTST` 作为预测模型候选层

白话版：

- 先把“能筛、能算、能回测、能解释、能落盘”做扎实
- 再去加更花的模型

否则很容易变成：

- 看起来有模型库
- 实际上全是摆设
