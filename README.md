# Hi, I'm Richard

[简体中文](README.zh-CN.md) · [Investment writing](https://runchengxie.github.io/en/) · [More projects](https://runchengxie.github.io/en/projects/)

I study Chinese equities and build a platform for quantitative research and backtesting. Two questions guide my backtests. What information was available when I picked the stocks? How many shares could I have traded at the price in the simulation?

## Quantitative research and backtesting

| Project | What it does |
| --- | --- |
| [quant-platform](https://github.com/runchengxie/quant-platform) | Turns scores and portfolio constraints into target holdings, analyzes risk and summarizes backtests. It uses the engine for trade simulation and accounting. |
| [quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine) | Simulates fills from market data and orders, then updates cash and positions. Run it independently from Rust, the CLI or Python. |
| [quant-backtest-runtime](https://github.com/runchengxie/quant-backtest-runtime) | Submit or cancel queued backtests through the Go CLI. Workers run jobs and check results before saving them. SQLite tracks job state. |
| [quant-market-data-platform](https://github.com/runchengxie/quant-market-data-platform) | Prepares and checks market data, then publishes versioned datasets for research. Coverage focuses on mainland China. |

### Two studies using historical A-share data

[How much of a microcap portfolio could the simulator buy at different fund sizes?](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/experiments/execution-cost-expansion-20261012.md#existing-strategy-comparison) Over 56 trading days in early 2025, the simulator capped trading in each stock at 5% of its daily traded value. Before costs, the share of total buy order value filled fell from 95.3% at CNY 10 million in starting capital to 68.6% at CNY 1 billion.

[Could the top ten ask levels cover a CNY 1 million buy order?](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/experiments/execution-cost-expansion-20261012.md) Across 306,483 valid two-sided order book snapshots from ten selected trading days, displayed shares covered a CNY 100,000 order in 99.68% of snapshots and a CNY 1 million order in 62.12%. Displayed size alone cannot establish a fill. An [audit of order and trade events](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/experiments/execution-cost-expansion-20261012.md#order-flow-fitness) found missing orders and out-of-sequence timestamps that prevent reliable full-book replay.

## Research you can explore

### [Quant Market Research](https://github.com/runchengxie/quant-market-research)

I study index replication, ETF tracking, market liquidity and equity factors. The studies document sample selection, calculations and limitations.

Case study · [Do low-turnover stocks earn higher returns?](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/factors/low-turnover.md) Across 86 monthly selections from May 2019 to June 2026, the low-turnover group outperformed the high-turnover group by 1.38 percentage points per month on average in a filtered A-share sample. The gap after trading costs remains an open question.

### [Quant Market Intel Pages](https://github.com/runchengxie/quant-intel-pages)

[The archive](https://runchengxie.github.io/quant-intel-pages/en/) covers U.S. mornings, Asian market closes and weekly shifts in market style. Each report lists observation dates, sources and gaps in the data. Updates are paused.

### [A Study in Small Caps](https://github.com/runchengxie/a-study-in-small-caps)

I compare small-cap returns and drawdowns across markets and study how much investors could sell during a decline and at what price.

Case study · [The 2024 A-share microcap drawdown](https://runchengxie.github.io/a-study-in-small-caps/investigations/2024-microcap-drawdown/) shows how far prices fell. The companion [study of exit liquidity and turnover](https://runchengxie.com/a-study-in-small-caps/investigations/exit-liquidity-and-turnover/) examines what could have limited sales at those prices.

### [Company disclosures](https://github.com/runchengxie/quant-alternative-data)

I track product milestones across filings and use financial statements to study how R&D spending and inventory changes relate to later business performance.

Case study · [What happened after manufacturers built up inventory?](https://github.com/runchengxie/quant-alternative-data/blob/main/docs/inventory.md) Across five manufacturers listed in Japan and Hong Kong, inventory value and inventory days rose together 15 times. Sales grew the following year in 11 cases. In eight of those, gross margin also held steady or improved.

[Two Inovance annual reports](https://github.com/runchengxie/quant-alternative-data/blob/main/docs/pilot.md) illustrate how I check a product milestone. Inovance reported development in FY2024 and validation in FY2025. Neither report confirmed a customer order.

### [Quant Factor Observatory](https://github.com/runchengxie/quant-factor-observatory)

[The catalog](https://runchengxie.github.io/quant-factor-observatory/) documents A-share factor definitions and data coverage. In Alpha 810, compare results before and after adjusting for multiple tests to see how testing many factors affects the conclusions.
