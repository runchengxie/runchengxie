# Hi, I'm Richard

[简体中文](README.zh-CN.md) · [Website](https://runchengxie.github.io/en/)

I build tools for market data, quantitative research, backtesting and market reporting. I also write about investment cases and the evidence behind investment decisions.

## Explore the research

- [A Study in Small Caps](https://github.com/runchengxie/a-study-in-small-caps): ongoing investigations into small stocks across markets, with interactive charts, literature cross-checks, samples and limitations. [Read the studies](https://runchengxie.github.io/a-study-in-small-caps/).
- [Quant Market Research](https://github.com/runchengxie/quant-market-research): public methods and reviewed results on indices, ETFs, liquidity, trading capacity, cash flow and style factors. Earlier microcap studies remain dated sources; ongoing small-cap investigations live in A Study in Small Caps. [Browse the research](https://runchengxie.github.io/quant-market-research/).
- [Quant Factor Observatory](https://github.com/runchengxie/quant-factor-observatory): factor definitions, data quality, study progress and reviewed summary results. Check each study's sample and evidence status. [Browse the catalog](https://runchengxie.github.io/quant-factor-observatory/).
- [Quant Intel Pages](https://github.com/runchengxie/quant-intel-pages): the public website for market reports generated and validated by [quant-intel-platform](https://github.com/runchengxie/quant-intel-platform). [Read the reports](https://runchengxie.github.io/quant-intel-pages/).

## Tools behind the research

These projects exchange versioned data and results through explicit interfaces.

| Project | Current responsibility |
| --- | --- |
| [quant-market-data-platform](https://github.com/runchengxie/quant-market-data-platform) | Collect, standardize, check and publish market-data assets, primarily for mainland China. |
| [quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine) | Reusable execution and accounting libraries, with Rust, CLI and Python entry points. Supported inputs and execution rules depend on the entry point. |
| [quant-platform](https://github.com/runchengxie/quant-platform) | Research workflows, portfolio construction, risk analysis and result contracts, using Engine's execution and accounting interfaces. |
| [quant-backtest-runtime](https://github.com/runchengxie/quant-backtest-runtime) | Durable backtest jobs, worker processes, cancellation and checked result publication. |
| [quant-task-orchestrator](https://github.com/runchengxie/quant-task-orchestrator) | Coordinate dependencies, approvals and evidence across owner systems through CLI, terminal and local API views. Runtime owns execution; Research owns admission and promotion. |
| [quant-deep-learning](https://github.com/runchengxie/quant-deep-learning) | Deep-learning research on order-book, minute and L2 event-stream data for next-day A-share prediction. FI-2010 reproduction is a separate track. |
| [money-trees](https://github.com/runchengxie/money-trees) | Classic-alpha computation, validation, genetic-algorithm mining and research evidence for Alpha101, Alpha191, Alpha158 and Alpha360. |
| [quant-trading-workbench](https://github.com/runchengxie/quant-trading-workbench) | Market observation, intraday research and paper-portfolio experiments, with a web dashboard for inspecting snapshots and evidence. |

## Selected experiments

- [a-share-zoo-garden](https://github.com/runchengxie/a-share-zoo-garden) builds separate animal and plant portfolios from historical A-share company names. It publishes constituents, methods and comparisons with a CSI 300 ETF. Historical results replay rules compiled later. [Open the website](https://a-share-zoo-garden.pages.dev/).
- [ai-stock-picker](https://github.com/runchengxie/ai-stock-picker) uses a language model to rank an existing A-share or US stock shortlist, validates the selection and retains inputs and model-call evidence. It does not generate the candidate pool or place orders.

## Boundaries and working approach

Private strategy implementations, features, models and full experiment records live in `quant-research`. Production configuration is kept separately. Raw market data, credentials and full run outputs stay outside source repositories. Public sites publish reviewed results with their sample and interpretation limits.

[research-workspace](https://github.com/runchengxie/research-workspace), `alpha-research`, `portfolio-backtester`, `strategy-pipeline` and `quant-execution-engine` are archived historical repositories. Current work uses the independent projects above.

I care about research that can be rerun, conclusions tied to evidence, versioned interfaces and clear ownership of data, research, execution and operations.

I mainly use Python and TypeScript, with Rust for backtesting and order-book processing, Go for operational tools, and shell scripts for deployment.

[Investment writing and project links](https://runchengxie.github.io/en/)
