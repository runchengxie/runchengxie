# 你好，我是 Richard

[English](README.md) · [投资文章](https://runchengxie.github.io/zh/) · [更多项目](https://runchengxie.github.io/zh/projects/)

我研究中国股票，也开发量化研究和回测平台。做回测时，我经常要核对两个问题。选股那天，投资者能看到哪些信息？按回测用的价格下单，能成交多少股？

## 量化研究与回测平台

| 项目 | 用途 |
| --- | --- |
| [quant-platform](https://github.com/runchengxie/quant-platform) | 根据评分和组合约束确定目标持仓，分析风险，汇总回测结果。交易和账户核算由引擎处理。 |
| [quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine) | 根据行情和订单模拟成交，更新现金和持仓。可以用 Rust、命令行或 Python 单独运行。 |
| [quant-backtest-runtime](https://github.com/runchengxie/quant-backtest-runtime) | 批量回测时，用 Go 命令行提交或取消任务。工作进程执行任务，校验结果后保存。SQLite 记录任务状态。 |
| [quant-market-data-platform](https://github.com/runchengxie/quant-market-data-platform) | 整理和校验行情数据，按版本发布，供研究程序读取。目前主要覆盖中国内地市场。 |

### A 股历史数据案例

[资金规模扩大后，微盘组合还能买到多少？](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/experiments/execution-cost-expansion-20261012.zh-CN.md#现有策略的成本与资金敏感性) 在 2025 年一季度的 56 个交易日里，模拟器限制每只股票的交易金额，最多占该股当天成交额的 5%。在不计成本的情景下，初始资金从 1,000 万元增至 10 亿元，累计买入成交金额占买入委托金额的比例从 95.3% 降至 68.6%。

[十档卖盘够买 100 万元吗？](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/experiments/execution-cost-expansion-20261012.zh-CN.md) 在 10 个交易日抽取的 306,483 个有效双边盘口快照中，卖方前十档挂单量能覆盖 10 万元买单的占 99.68%，能覆盖 100 万元买单的占 62.12%。这些比例只描述当时的挂单量。[逐笔委托和成交记录核查](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/experiments/execution-cost-expansion-20261012.zh-CN.md#订单流能支持什么)发现部分记录缺失或时间倒序，尚无法可靠还原完整订单簿。

## 公开研究

### [市场研究](https://github.com/runchengxie/quant-market-research)

我研究指数复制、ETF 跟踪表现、市场流动性和股票因子。每项研究都说明样本怎么选、结果怎么算，以及哪些问题还没有答案。

研究案例 · [低换手率股票后续收益更高吗？](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/factors/low-turnover.zh-CN.md) 2019 年 5 月至 2026 年 6 月，共有 86 次月度选股。在筛选后的 A 股样本中，低换手组的月均收益率比高换手组高 1.38 个百分点。扣除交易成本后还差多少，仍需验证。

### [市场报告](https://github.com/runchengxie/quant-intel-pages)

[报告存档](https://runchengxie.github.io/quant-intel-pages/?locale=zh-CN)收录美股早报、亚洲晚报和市场风格周报。每期都标明数据日期、来源和缺失项。目前暂停更新。

### [小微盘研究](https://github.com/runchengxie/a-study-in-small-caps)

我比较不同市场的小盘股收益和回撤，也研究市场下跌时，投资者能按什么价格卖出多少股票。

研究案例 · [2024 年 A 股微盘股回撤](https://runchengxie.github.io/a-study-in-small-caps/investigations/2024-microcap-drawdown/?lang=zh-CN)的图表记录了价格跌幅。要判断持仓能否按图上的价格卖出，还要看[卖出时的流动性和换手率](https://runchengxie.com/a-study-in-small-caps/investigations/exit-liquidity-and-turnover/?lang=zh-CN)。

### [公司披露研究](https://github.com/runchengxie/quant-alternative-data)

我对照历年公告，追踪产品进展，也用财务报表研究研发投入、库存变化和后续经营表现的关系。

研究案例 · [库存增加后，收入和毛利率怎样了？](https://github.com/runchengxie/quant-alternative-data/blob/main/docs/inventory.zh-CN.md) 在日本和香港上市的五家制造企业中，库存金额和周转天数有 15 次同时上升。次年收入增长的有 11 次，其中 8 次毛利率也没有下降。

[汇川技术的两份年报](https://github.com/runchengxie/quant-alternative-data/blob/main/docs/pilot.zh-CN.md)还展示了如何核对产品进展。2024 年年报称直线执行器还在开发，2025 年年报称已进入验证阶段，两份年报都没有确认客户下单。

### [因子观测站](https://github.com/runchengxie/quant-factor-observatory)

[因子目录](https://runchengxie.github.io/quant-factor-observatory/)列出 A 股因子的计算方法和数据覆盖情况。以 Alpha 810 为例，可以对比多重检验校正前后的统计结果，判断同时测试大量因子会怎样影响结论。
