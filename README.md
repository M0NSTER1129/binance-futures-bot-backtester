# Binance Futures Bot & Event-Driven Backtester (Python) — v1.1

Production-ready Python framework for algorithmic trading and realistic backtesting on **Binance Futures (USDT-M)**.

**[Get full v1.1 ZIP archive on Boosty (2 990 ₽ — launch price)](https://boosty.to/productioncrypto1/posts/d59bc229-a3b9-4ec7-8b5c-c71aff381048)**
> *(Instant file access after payment • Russian & international cards accepted)*

---

## Key Features (v1.1)

* **Event-Driven Architecture:** Clean Python trading engine and backtester designed to prevent look-ahead bias and ensure deterministic reproducibility by seed.
* **Real Historical Funding Rates:** Uses actual Binance 8-hour funding rates (`.parquet`) applied directly to portfolio equity during clearing.
* **Stop-Order Slippage Stress Test:** Dedicated `stop_slippage_pct` penalty to test strategy survival under realistic market impulse slippage.
* **Advanced Reporting:** Separate Long / Short breakdown and Buy & Hold benchmark curve on `equity_curve.png`.
* **Automated Testing:** Full `pytest` suite (**18/18 tests passing**).
* **Ready-to-Use Configs & Docker:** YAML configs for `BTCUSDT 15m` and `ETHUSDT 15m`, `.env.example`, `docker-compose.yml`, and step-by-step `README.md`.

## Backtest Results (v1.1 — Real Binance USDT-M Data, 15m, Real Funding, 1% Risk/Trade)

| Pair | Return | Buy & Hold | Max Drawdown | Key Metrics |
| :--- | :--- | :--- | :--- | :--- |
| **BTCUSDT (15m)** | **+4.65%** | +134.82% | **4.20%** | 83 trades \| WR 43.37% \| PF **1.30** \| +0.089R |
| **ETHUSDT (15m)** | **+8.95%** | +12.23% | **7.06%** | Calmar **1.27** |

### Equity & Drawdown Curves
![Equity Curve](equity_curve.png)
![Drawdown Curve](drawdown_curve.png)

*Need a custom strategy (e.g., from TradingView) ported to Python, stress-tested with real funding/slippage, and packaged in Docker? Reach out via Boosty DMs.*

---

## Описание на русском

Готовый исходный код торгового бота и event-driven бэктестера для **Binance Futures (USDT-M)** на Python — релиз **v1.1**.

**Что внутри ZIP-архива (неэксклюзивная лицензия):**
* Полный исходный код торгового движка и событийного бэктестера на Python (защита от look-ahead bias, воспроизводимость по seed)
* Реальный исторический 8-часовой фандинг Binance (`.parquet`) с учётом клиринга прямо в балансе портфеля
* Стресс-тест проскальзывания стоп-ордеров (`stop_slippage_pct`)
* Расширенная аналитика: отдельная статистика по Long / Short и сравнение с кривой Buy & Hold на графике `equity_curve.png`
* Автотесты `pytest` (18/18 passed)
* Готовые YAML-конфиги (`BTCUSDT 15m`, `ETHUSDT 15m`), шаблон `.env.example`, `docker-compose.yml` и подробная инструкция по запуску `README.md`

**[Получить полный ZIP-архив v1.1 на Boosty (2 990 ₽)](https://boosty.to/productioncrypto1/posts/d59bc229-a3b9-4ec7-8b5c-c71aff381048)** — доступ к скачиванию открывается сразу после оплаты.

*Если у вас есть своя торговая стратегия (например, из TradingView) и нужно перенести её на этот каркас, проверить с реальным фандингом и завернуть в Docker — пишите в личные сообщения на Boosty.*
