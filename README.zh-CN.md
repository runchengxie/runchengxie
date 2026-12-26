# 你好，我是 Richard

[English](README.md) · [投资文章](https://runchengxie.github.io/zh/)

我研究中国股票，也开发回测工具。我经常要核对两个问题。做决定那天，投资者能看到哪些信息？按回测用的价格下单，能成交多少股？

## 公开研究

### [小微盘研究](https://github.com/runchengxie/a-study-in-small-caps)

[回看 2024 年的回撤](https://runchengxie.github.io/a-study-in-small-caps/investigations/2024-microcap-drawdown/)。从图表里能看出 A 股微盘股跌了多少。要判断当时能卖出多少股，光看报价还不够。

### [公司公告研究](https://github.com/runchengxie/quant-alternative-data)

汇川技术在 2024 年年报里说，直线执行器还在开发。2025 年年报把它列为验证阶段。客户下单了吗？[对照两份年报的原文](https://github.com/runchengxie/quant-alternative-data/blob/main/docs/pilot.zh-CN.md)，看看公司确认了哪些进展，还有哪些问题没回答。

### [因子观测站](https://github.com/runchengxie/quant-factor-observatory)

[查因子目录](https://runchengxie.github.io/quant-factor-observatory/)，了解因子怎么算，哪些数据有缺失。Alpha 810 研究还给出了估计结果的不确定性，以及同时检验多个因子后的校正结果。

## 动手跑一次回测

[Quant Backtest Engine](https://github.com/runchengxie/quant-backtest-engine) 模拟订单成交，逐笔更新现金和持仓。[试着买 5 股](https://github.com/runchengxie/quant-backtest-engine/blob/main/README.zh-CN.md)，卖一价上只有 2 股。用仓库自带的订单簿跑一次，就能算出剩下 3 股按卖二价成交后，连手续费一共花了多少钱。
