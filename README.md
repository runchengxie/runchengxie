# Hi, I'm Richard

[简体中文](README.zh-CN.md) · [Investment writing](https://runchengxie.github.io/en/) · [More projects](https://runchengxie.github.io/en/projects/)

I study Chinese equities and build a platform for quantitative research and backtesting. Two questions guide my backtests. What information was available when I picked the stocks? How many shares could I have traded at the price in the simulation?

## Quantitative research and backtesting

Start with a [portfolio backtest](https://github.com/runchengxie/quant-platform/blob/main/docs/getting-started/first-backtest.md). The example ranks four stocks each day over three days of synthetic data and gives the top two equal weights. With zero costs, the total return is 0%. Change `default_cost_bps` from `0.0` to `10.0` and the same portfolio returns about −0.11%.

| Project | What it does |
| --- | --- |
| [quant-platform](https://github.com/runchengxie/quant-platform) | Turns scores and portfolio constraints into target holdings, analyzes risk and summarizes backtests. It uses the engine for trade simulation and accounting. |
| [quant-backtest-engine](https://github.com/runchengxie/quant-backtest-engine) | Simulates fills from market data and orders, then updates cash and positions. Run it independently from Rust, the CLI or Python. |
| [quant-backtest-runtime](https://github.com/runchengxie/quant-backtest-runtime) | Submit or cancel queued backtests through the Go CLI. Workers run jobs and check results before saving them. SQLite tracks job state. |
| [quant-market-data-platform](https://github.com/runchengxie/quant-market-data-platform) | Prepares and checks market data, then publishes versioned datasets for research. Coverage focuses on mainland China. |

To follow a single order, try the [five-share example](https://github.com/runchengxie/quant-backtest-engine#run-an-event-level-example). Only two shares are available at the best ask of CNY 10. The next three cost CNY 10.10 each. With a CNY 0.05 fee, the account pays CNY 50.35.

## Research you can explore

### [Quant Market Research](https://github.com/runchengxie/quant-market-research)

[Do low-turnover stocks earn higher returns?](https://github.com/runchengxie/quant-market-research/blob/main/docs/research/factors/low-turnover.md) Across 86 monthly selections from May 2019 to June 2026, the low-turnover group beat the high-turnover group by 1.38 percentage points per month on average. The study uses a filtered sample and leaves trading costs open.

### [Quant Market Intel Pages](https://github.com/runchengxie/quant-intel-pages)

[Read the market reports](https://runchengxie.github.io/quant-intel-pages/en/). Compare the U.S. morning report with the Asia evening review or follow shifts in market style in the weekly report. Each edition links to sources and notes gaps in the data.

### [A Study in Small Caps](https://github.com/runchengxie/a-study-in-small-caps)

[Explore the 2024 drawdown](https://runchengxie.github.io/a-study-in-small-caps/investigations/2024-microcap-drawdown/). The charts show how far A-share microcaps fell. A quoted price alone tells us little about how many shares an investor could sell.

### [Company disclosures](https://github.com/runchengxie/quant-alternative-data)

Inovance described a linear actuator as under development in its FY2024 annual report and under validation in its FY2025 report. Did a customer place an order? [Compare the annual reports](https://github.com/runchengxie/quant-alternative-data/blob/main/docs/pilot.md) to see what the company confirmed and what remains open.

### [Quant Factor Observatory](https://github.com/runchengxie/quant-factor-observatory)

[Browse the catalog](https://runchengxie.github.io/quant-factor-observatory/) to check how a factor is defined and which observations are missing. The Alpha 810 studies include estimates of uncertainty and adjustments for testing many factors at once.
