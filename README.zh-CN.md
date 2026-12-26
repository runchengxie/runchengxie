# 你好，我是 Richard

[English](README.md) · [投资文章](https://runchengxie.github.io/zh/) · [更多项目](https://runchengxie.github.io/zh/projects/)

我研究中国股票，也开发量化研究和回测平台。做回测时，我经常要核对两个问题。选股那天，投资者能看到哪些信息？按回测用的价格下单，能成交多少股？

## 量化研究与回测平台

可以先跑一次[组合回测](https://github.com/runchengxie/quant-platform/blob/main/docs/getting-started/first-backtest.zh-CN.md)。示例用三天的模拟行情，每天给四只股票打分，等权持有排名前两只。不计交易成本时，累计收益率是 0%。把 `default_cost_bps` 从 `0.0` 改成 `10.0`，同一个组合的累计收益率就变成了约 −0.11%。

| 项目 | 用途 |
| --- | --- |
| [quant-platform](https://github.com/runchengxie/quant-platform) | 根据评分和组合约束确定目标持仓，分析风险，汇总回测结果。交易和账户核算由引擎处理。 |
| [quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine) | 根据行情和订单模拟成交，更新现金和持仓。可以用 Rust、命令行或 Python 单独运行。 |
| [quant-backtest-runtime](https://github.com/runchengxie/quant-backtest-runtime) | 批量回测时，用 Go 命令行提交或取消任务。工作进程执行任务，校验结果后保存。SQLite 记录任务状态。 |
| [quant-market-data-platform](https://github.com/runchengxie/quant-market-data-platform) | 整理和校验行情数据，按版本发布，供研究程序读取。目前主要覆盖中国内地市场。 |

如果只想看一笔订单怎么成交，可以试试[买入 5 股的例子](https://github.com/runchengxie/quant-backtest-engine/blob/main/README.zh-CN.md)。卖一价是 10 元，只有 2 股。剩下 3 股按 10.10 元成交，加上 0.05 元手续费，一共花了 50.35 元。

## 公开研究

### [市场研究](https://github.com/runchengxie/quant-market-research)

[低换手率股票后续收益更高吗？](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/factors/low-turnover.zh-CN.md) 2019 年 5 月至 2026 年 6 月，研究按月分组，共 86 次。在筛选后的样本里，低换手组月均收益比高换手组高 1.38 个百分点。扣除交易成本后还差多少，仍需验证。

### [市场报告](https://github.com/runchengxie/quant-intel-pages)

[打开报告网站](https://runchengxie.github.io/quant-intel-pages/?locale=zh-CN)，可以对照美股早报和亚洲晚报，也可以从周报里看市场风格的变化。每期报告都列出数据来源，注明哪些数据有缺失。

### [小微盘研究](https://github.com/runchengxie/a-study-in-small-caps)

[回看 2024 年的回撤](https://runchengxie.github.io/a-study-in-small-caps/investigations/2024-microcap-drawdown/?lang=zh-CN)。从图表里能看出 A 股微盘股跌了多少。要判断当时能卖出多少股，光看报价还不够。

### [公司公告研究](https://github.com/runchengxie/quant-alternative-data)

汇川技术在 2024 年年报里说，直线执行器还在开发。2025 年年报把它列为验证阶段。客户下单了吗？[对照两份年报的原文](https://github.com/runchengxie/quant-alternative-data/blob/main/docs/pilot.zh-CN.md)，看看公司确认了哪些进展，还有哪些问题没回答。

### [因子观测站](https://github.com/runchengxie/quant-factor-observatory)

[查因子目录](https://runchengxie.github.io/quant-factor-observatory/)，了解因子怎么算，哪些数据有缺失。Alpha 810 研究还给出了估计结果的不确定性，以及同时检验多个因子后的校正结果。
