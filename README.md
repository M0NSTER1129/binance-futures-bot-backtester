# Binance Futures Bot & Event-Driven Backtester (Python) — v1.2

Production-ready Python framework for algorithmic trading and realistic multi-asset backtesting on **Binance Futures (USDT-M)**.

> **[Get full v1.2 ZIP archive on Boosty (~$35 / 2 990 ₽)](https://boosty.to/productioncryptol/posts/YOUR_BOOSTY_POST_LINK)**
> *(Instant file access after payment • International & Russian cards accepted)*

---

## What's New in v1.2

- **Sub-2s Vectorized Backtest Engine:** Batch signal precomputation (`precompute_signals()`) processes a full year of `15m` bars (`35,039` candles) in **< 2 seconds** with bit-exact parity (`0 ULP`) against the step-by-step online `evaluate()` engine.
- **Causal Higher-Timeframe Trend Filter (`4h EMA200`):** Built into the core engine and YAML configs using strictly closed higher-timeframe bars to filter counter-trend entries.
- **7-Asset Portfolio Validation (2 Years, Unoptimized):** Tested across `BTC`, `ETH`, `SOL`, `BNB`, `XRP`, `LINK`, and `AVAX` on two distinct market regimes (`2024–2025` OOS & `2025–2026` bear market) using unified baseline parameters without per-coin parameter tuning.
- **Expanded Test Suite (`66/66` Passing):** Full `pytest` coverage, strict static typing (`mypy --strict`), and `ruff` linting.

---

## Key Features

- **Strict Causality:** Orders execute strictly on the `t+1` bar open; higher-timeframe aggregations (`15m` + `1h` + `4h`) and funding rates use backward-only alignment to prevent look-ahead bias.
- **Real Historical Funding & Commissions:** Uses actual Binance 8-hour funding rates (`.parquet`) and taker fees applied directly to portfolio equity during clearing.
- **Stop-Order Slippage Stress Test:** Dedicated `stop_slippage_pct` penalty, volatility-based stop sizing, and 500-run Monte Carlo simulations.
- **Ready-to-Use Configs & Docker:** YAML strategy configs, `.env.example`, `docker-compose.yml`, and step-by-step setup documentation inside the archive.

---

## Portfolio Backtest Results (7 Pairs, $10,000 Pool, Real Binance USDT-M Data)

All pairs run identical baseline parameters (`15m` + `1h` MTF + `4h EMA200`, Long + Short) with real fees and historical funding included—no per-coin curve fitting.

### 1. Cross-Regime Summary (2024–2026)

| Period & Market Regime | Risk / Trade | Trades (L / S) | Win Rate | Profit Factor | Net PnL ($ / %) | Max Drawdown | Sharpe | Benchmark (Buy & Hold) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2025–2026** (Bear Market) | 0.50% | 320 (105 / 215) | 28.75% | 1.14 | **+$1,201.51 (+12.02%)** | 17.63% | +0.75 | Coins down `-32.6%` to `-57.5%` |
| **2024–2025** (Out-of-Sample) | 0.50% | 233 (95 / 138) | 30.90% | 1.20 | **+$1,605.43 (+16.05%)** | 8.32% | +1.16 | +22.97% *(Max DD 50.87%)* |
| **2024–2025** (Out-of-Sample, Optimal) | **0.25%** | **243 (98 / 145)** | **32.10%** | **1.27** | **+$1,284.56 (+12.85%)** | **4.44%** | **+1.53** | +22.97% *(Max DD 50.87%)* |

### 2. Per-Asset Breakdown — 2024–2025 Out-of-Sample (`0.25%` Risk / Trade)

| Pair / Portfolio | Trades (L / S) | Win Rate | PF | Net PnL ($ / %) | Max DD | Sharpe | Buy & Hold |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **BTCUSDT** | 29 (9 / 20) | 34.48% | 1.39 | +$192.40 (+1.92%) | 2.05% | +0.82 | +7.25% |
| **ETHUSDT** | 26 (15 / 11) | 26.92% | 0.98 | -$12.68 (-0.13%) | 1.88% | -0.04 | +0.87% |
| **SOLUSDT** | 44 (13 / 31) | 25.00% | 0.91 | -$53.70 (-0.54%) | 3.08% | -0.16 | -34.43% |
| **BNBUSDT** | 40 (21 / 19) | 37.50% | 1.63 | +$412.68 (+4.13%) | 2.19% | +1.49 | +46.49% |
| **XRPUSDT** | 32 (10 / 22) | 28.12% | 1.04 | +$25.98 (+0.26%) | 2.51% | +0.12 | +187.30% |
| **LINKUSDT** | 27 (10 / 17) | 44.44% | 2.17 | +$482.97 (+4.83%) | 1.26% | +1.76 | +5.27% |
| **AVAXUSDT** | 45 (20 / 25) | 31.11% | 1.23 | +$236.90 (+2.37%) | 3.83% | +0.85 | -51.94% |
| **PORTFOLIO ($10,000)** | **243 (98 / 145)** | **32.10%** | **1.27** | **+$1,284.56 (+12.85%)** | **4.44%** | **+1.53** | **+22.97%** *(EW B&H)* |

---

*Have a custom strategy (e.g., on TradingView) that you want ported onto this framework, tested with real funding, and Dockerized? Feel free to message me on Boosty.*

---

## Disclaimer

This software is provided for educational and quantitative research purposes only and does not constitute financial or investment advice. Past backtest performance does not guarantee future live trading results.
