# Hi, I'm Richard

[简体中文](README.zh-CN.md) · [Website](https://runchengxie.github.io/en/)

I build tools for market data, quantitative research, backtesting and market reporting. I also write about investment cases and the evidence behind investment decisions.

## Explore the research

- [A Study in Small Caps](https://github.com/runchengxie/a-study-in-small-caps) investigates small stocks across markets, using interactive charts and literature cross-checks. Each study states its sample and limitations. [Read the studies](https://runchengxie.github.io/a-study-in-small-caps/).
- [Quant Market Research](https://github.com/runchengxie/quant-market-research) publishes methods and reviewed results on indices, ETFs, liquidity, trading capacity, cash flow and style factors. Earlier microcap studies remain available with their original dates. Ongoing small-cap investigations live in A Study in Small Caps. [Browse the research](https://runchengxie.github.io/quant-market-research/).
- [Quant Factor Observatory](https://github.com/runchengxie/quant-factor-observatory) presents factor definitions, data quality, study progress and reviewed summary results. Check each study's sample and evidence status. [Browse the catalog](https://runchengxie.github.io/quant-factor-observatory/).
- [Quant Intel Pages](https://github.com/runchengxie/quant-intel-pages) publishes market reports generated and validated by [quant-intel-platform](https://github.com/runchengxie/quant-intel-platform). [Read the reports](https://runchengxie.github.io/quant-intel-pages/).

## Tools behind the research

These projects share data and results through documented interfaces that track format versions.

| Project | What it does |
| --- | --- |
| [quant-market-data-platform](https://github.com/runchengxie/quant-market-data-platform) | Collect, standardize, check and publish market-data assets, primarily for mainland China. |
| [quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine) | Reusable execution and accounting libraries, with Rust, CLI and Python entry points. Supported inputs and execution rules depend on the entry point. |
| [quant-platform](https://github.com/runchengxie/quant-platform) | Run research workflows, construct portfolios and analyze risk. It defines result formats and uses Engine to simulate trades and account for positions. |
| [quant-backtest-runtime](https://github.com/runchengxie/quant-backtest-runtime) | Queue backtests, save job state and run workers. Jobs can be cancelled, and results are checked before they are saved. |
| [quant-task-orchestrator](https://github.com/runchengxie/quant-task-orchestrator) | Track task dependencies, approvals and evidence across independent projects, with CLI, terminal and local API views. Runtime runs backtests. Research decides which studies proceed and whether their results justify advancing a strategy. |
| [quant-deep-learning](https://github.com/runchengxie/quant-deep-learning) | Deep-learning research on order-book, minute and L2 event-stream data for next-day A-share prediction. FI-2010 reproduction is a separate track. |
| [money-trees](https://github.com/runchengxie/money-trees) | Compute and validate Alpha101, Alpha191, Alpha158 and Alpha360 factors, and search for new factors with genetic algorithms. It retains the evidence from those studies. |
| [quant-trading-workbench](https://github.com/runchengxie/quant-trading-workbench) | Market observation, intraday research and paper-portfolio experiments, with a web dashboard for inspecting snapshots and evidence. |

## Selected experiments

- [a-share-zoo-garden](https://github.com/runchengxie/a-share-zoo-garden) builds separate animal and plant portfolios from historical A-share company names. It publishes constituents, methods and comparisons with a CSI 300 ETF. Historical results replay rules compiled later. [Open the website](https://a-share-zoo-garden.pages.dev/).
- [ai-stock-picker](https://github.com/runchengxie/ai-stock-picker) uses a language model to rank an existing A-share or US stock shortlist, validates the selection and retains inputs and model-call evidence. It does not generate the candidate pool or place orders.

## Boundaries and working approach

Private strategy implementations, features, models and full experiment records live in `quant-research`. Production configuration is kept separately. Raw market data, credentials and full run outputs stay outside source repositories. Public sites publish reviewed results with their sample and interpretation limits.

[research-workspace](https://github.com/runchengxie/research-workspace), `alpha-research`, `portfolio-backtester`, `strategy-pipeline` and `quant-execution-engine` are archived historical repositories. Current work uses the independent projects above.

I want readers to be able to rerun a study and check the evidence behind its conclusions. Project documentation records supported interfaces and the work each project handles.

I mainly use Python and TypeScript, with Rust for backtesting and order-book processing, Go for operational tools, and shell scripts for deployment.

[Investment writing and project links](https://runchengxie.github.io/en/)
