# 你好，我是 Richard

[English](README.md) · [个人网站](https://runchengxie.github.io/zh/)

我开发市场数据、量化研究、回测和市场报告工具，也写投资案例，记录投资判断背后的证据与思考。

## 阅读研究

- [小微盘研究](https://github.com/runchengxie/a-study-in-small-caps)：持续调查不同市场的小股票，提供互动图表、文献对照，并说明样本范围和局限。[阅读研究](https://runchengxie.github.io/a-study-in-small-caps/)。
- [市场研究](https://github.com/runchengxie/quant-market-research)：公开指数、ETF、流动性、交易容量、现金流和风格因子的研究方法与审核结果。早期微盘股研究保留为带日期的历史来源，持续开展的小微盘调查位于小微盘研究项目。[浏览研究](https://runchengxie.github.io/quant-market-research/)。
- [因子观测站](https://github.com/runchengxie/quant-factor-observatory)：展示因子定义、数据质量、研究进展和审核后的汇总结果。样本范围与证据状态见各项研究。[浏览目录](https://runchengxie.github.io/quant-factor-observatory/)。
- [市场日报](https://github.com/runchengxie/quant-intel-pages)：展示由 [quant-intel-platform](https://github.com/runchengxie/quant-intel-platform) 生成和校验的公开市场报告。[阅读报告](https://runchengxie.github.io/quant-intel-pages/)。

## 研究背后的工具

这些项目通过明确的接口交换带版本的数据和结果。

| 项目 | 当前职责 |
| --- | --- |
| [quant-market-data-platform](https://github.com/runchengxie/quant-market-data-platform) | 采集、标准化、检查并发布市场数据资产，目前主要关注中国内地市场。 |
| [quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine) | 可复用的执行与账户核算库，提供 Rust、CLI 和 Python 入口。各入口支持的输入与执行规则分别说明。 |
| [quant-platform](https://github.com/runchengxie/quant-platform) | 研究流程、组合构建、风险分析和结果契约，通过 Engine 的接口使用执行与核算能力。 |
| [quant-backtest-runtime](https://github.com/runchengxie/quant-backtest-runtime) | 持久化回测任务、worker 进程、取消任务和经过校验的结果发布。 |
| [quant-task-orchestrator](https://github.com/runchengxie/quant-task-orchestrator) | 通过 CLI、终端和本地 API 视图协调各负责系统之间的依赖、审批与证据。Runtime 负责执行，Research 负责研究准入和晋升。 |
| [quant-deep-learning](https://github.com/runchengxie/quant-deep-learning) | 研究订单簿、分钟及 L2 事件流数据上的深度学习模型，关注 A 股次日预测。FI-2010 复现单独记录。 |
| [money-trees](https://github.com/runchengxie/money-trees) | 围绕 Alpha101、Alpha191、Alpha158 和 Alpha360，提供经典因子计算、校验、遗传算法挖掘与研究证据。 |
| [quant-trading-workbench](https://github.com/runchengxie/quant-trading-workbench) | 市场观察、日内研究和模拟组合实验，通过网页看板查看快照与证据。 |

## 部分实验

- [a-share-zoo-garden](https://github.com/runchengxie/a-share-zoo-garden) 根据 A 股公司历史名称，分别构建动物园和植物园组合，公开成分、方法及与沪深 300 ETF 的比较。历史结果重放的是后来编写的规则。[访问网站](https://a-share-zoo-garden.pages.dev/)。
- [ai-stock-picker](https://github.com/runchengxie/ai-stock-picker) 用语言模型对已有的 A 股或美股候选名单排序，校验选择结果，保留输入与模型调用证据。它不生成候选池，也不下单。

## 项目边界与工作方式

私有策略实现、特征、模型和完整实验记录保留在 `quant-research` 中，生产配置单独管理。原始市场数据、凭证和完整运行输出存放在源码仓库之外。公开网站发布审核后的结果，并说明样本范围与解读局限。

[research-workspace](https://github.com/runchengxie/research-workspace)、`alpha-research`、`portfolio-backtester`、`strategy-pipeline` 和 `quant-execution-engine` 已归档，作为历史记录保留。当前工作使用上面列出的独立项目。

我重视可以重新运行的研究、有证据支撑的结论、带版本的接口，以及数据、研究、执行和运维各自明确的职责。

我主要使用 Python 和 TypeScript，也用 Rust 处理回测与订单簿，用 Go 编写运维工具，用 Shell 脚本完成部署。

[投资文章与项目入口](https://runchengxie.github.io/zh/)
