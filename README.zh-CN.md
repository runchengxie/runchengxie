# 你好，我是 Richard

[English](README.md) · [个人网站](https://runchengxie.github.io/zh/)

我开发市场数据、量化研究、回测和市场报告工具，也写投资案例，说明投资判断的依据。

## 阅读研究

- [小微盘研究](https://github.com/runchengxie/a-study-in-small-caps) 研究不同市场的小微盘股票，用互动图表展示结果，与相关文献对照，并说明样本范围和局限。[阅读研究](https://runchengxie.github.io/a-study-in-small-caps/)。
- [市场研究](https://github.com/runchengxie/quant-market-research) 公开指数、ETF、流动性、交易容量、现金流和风格因子的研究方法与审核后的结果。早期微盘股研究保留为注明原始日期的历史资料，后续的小微盘研究在小微盘研究项目中更新。[浏览研究](https://runchengxie.github.io/quant-market-research/)。
- [因子观测站](https://github.com/runchengxie/quant-factor-observatory) 展示因子定义、数据质量、研究进展和审核后的汇总结果。样本范围与证据状态见各项研究。[浏览目录](https://runchengxie.github.io/quant-factor-observatory/)。
- [市场日报](https://github.com/runchengxie/quant-intel-pages) 展示由 [quant-intel-platform](https://github.com/runchengxie/quant-intel-platform) 生成和校验的公开市场报告。[阅读报告](https://runchengxie.github.io/quant-intel-pages/)。

## 研究背后的工具

这些项目通过文档约定的接口交换数据和结果，并记录格式版本。

| 项目 | 用途 |
| --- | --- |
| [quant-market-data-platform](https://github.com/runchengxie/quant-market-data-platform) | 采集市场数据，统一格式，检查质量后发布，目前主要覆盖中国内地市场。 |
| [quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine) | 模拟交易并核算账户，提供可复用的 Rust 库、命令行工具和 Python 入口。各入口支持的输入和执行规则见项目说明。 |
| [quant-platform](https://github.com/runchengxie/quant-platform) | 运行研究流程，构建投资组合并分析风险。它约定结果格式，调用 Engine 模拟交易和核算持仓。 |
| [quant-backtest-runtime](https://github.com/runchengxie/quant-backtest-runtime) | 管理回测队列并保存任务状态，由工作进程执行回测。任务可以取消，结果经校验后保存。 |
| [quant-task-orchestrator](https://github.com/runchengxie/quant-task-orchestrator) | 跟踪独立项目之间的任务依赖、审批和证据，提供命令行、终端界面和本地 API。Runtime 运行回测，Research 决定哪些研究可以开展，以及结果是否足以让策略进入下一阶段。 |
| [quant-deep-learning](https://github.com/runchengxie/quant-deep-learning) | 用订单簿、分钟行情和 L2 事件流数据研究深度学习模型，关注 A 股次日预测。FI-2010 复现单独记录。 |
| [money-trees](https://github.com/runchengxie/money-trees) | 计算并校验 Alpha101、Alpha191、Alpha158 和 Alpha360 因子，用遗传算法寻找新因子，保留研究证据。 |
| [quant-trading-workbench](https://github.com/runchengxie/quant-trading-workbench) | 观察市场，开展日内研究和模拟组合实验，通过网页看板查看行情快照与研究证据。 |

## 部分实验

- [a-share-zoo-garden](https://github.com/runchengxie/a-share-zoo-garden) 根据 A 股公司历史名称，分别构建动物园和植物园组合，公开成分、方法及与沪深 300 ETF 的比较。历史回测使用后来编写的规则。[访问网站](https://a-share-zoo-garden.pages.dev/)。
- [ai-stock-picker](https://github.com/runchengxie/ai-stock-picker) 用语言模型对已有的 A 股或美股候选名单排序，校验选择结果，保留输入与模型调用证据。它不生成候选池，也不下单。

## 项目边界与工作方式

私有策略实现、特征、模型和完整实验记录保留在 `quant-research` 中，生产配置单独管理。原始市场数据、凭证和完整运行输出存放在源码仓库之外。公开网站发布审核后的结果，并说明样本范围与解读局限。

[research-workspace](https://github.com/runchengxie/research-workspace)、`alpha-research`、`portfolio-backtester`、`strategy-pipeline` 和 `quant-execution-engine` 已归档，作为历史记录保留。当前工作使用上面列出的独立项目。

我希望读者能按记录重跑研究，核对结论的依据。项目说明写清支持的接口和各自负责的工作。

我主要使用 Python 和 TypeScript，也用 Rust 处理回测与订单簿，用 Go 编写运维工具，用 Shell 脚本完成部署。

[投资文章与项目入口](https://runchengxie.github.io/zh/)
