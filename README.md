# Warren

A layered algorithmic trading system for Indian equities (NSE/BSE) on Angel One SmartAPI, built data-first: clean market data and hard risk limits before any strategy goes live.

## Why the layers

Most retail trading bots fail on plumbing, not ideas: bad candles, expired sessions, orders that break exchange rules, and no way to stop a losing day. Warren separates each concern so it can be tested and trusted on its own.

```mermaid
flowchart LR
    W[config/watchlist.yaml] --> D[data/<br/>daily candles to Parquet<br/>DuckDB queries, EOD validation]
    D --> S[Strategy<br/>planned]
    S --> R[risk/<br/>kill switch, daily loss cap]
    R --> E[execution/<br/>Angel One auth, instruments<br/>LIMIT orders only]
    E --> DB[(supabase/<br/>orders, positions, P&L,<br/>audit log)]
```

## What is built

| Area | Status |
| --- | --- |
| `execution/angel_auth.py` | SmartAPI login with TOTP and session reuse |
| `execution/instruments.py` | Downloads and indexes the Angel One instrument master |
| `data/pipeline.py` | Daily candles for the watchlist, stored as Parquet, incremental and de-duplicated, with rate-limit retries |
| `data/query.py` | DuckDB over the Parquet store |
| `data/validate_eod.py` | Cross-checks stored closes against the exchange bhavcopy |
| `risk/kill_switch.py` | Layered breakers (per trade, daily loss, drawdown, health) with human-only reset |
| `supabase/migrations` | Order intents, orders, positions, daily P&L, kill-switch state, audit log |
| `vps/` | Deploy script and cron for a Mumbai VPS (daily login, instrument refresh) |
| `tests/` | Login smoke test and candle timestamp tests |

**Planned:** research notebooks, backtesting, the strategy runner, order placement and alerting.

## Rules the system is designed around

- Orders only from a registered static IP; login and data work from anywhere.
- LIMIT orders only for algorithmic flow; no market or IOC orders.
- Stay under 10 orders per second.
- Sessions expire daily, so login runs every weekday morning before the market opens.

## Tech stack

Python · Angel One SmartAPI · pandas, PyArrow, DuckDB · yfinance, jugaad-data · Supabase (Postgres) · cron on a VPS

## Quick start

```bash
pip install -r requirements.txt
cp .env.example .env              # broker credentials stay local, never committed
python tests/smoke_login.py       # verifies authentication
python execution/instruments.py   # downloads the instrument master
python data/pipeline.py           # fetches daily candles for the watchlist
```

Required variables are listed by name in `.env.example`; `MODE` defaults to `paper`.
