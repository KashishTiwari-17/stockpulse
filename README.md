# ⚡ StockPulse — Real-Time Stock Trading Dashboard

A full-stack paper trading simulator with live WebSocket price streaming, candlestick charting, and built-in **overtrading protection**.

![StockPulse dashboard](docs/screenshot.png)

**Stack:** FastAPI · React 18 · Vite · WebSocket · yfinance · Finnhub · Canvas2D · aiosqlite

> Educational paper-trading simulator using virtual money. Not financial advice.

---

## Table of Contents

- [Features](#features)
- [The Overtrading Problem I Solved](#the-overtrading-problem-i-solved)
- [Architecture](#architecture)
- [Design Decisions](#design-decisions)
- [Quick Start](#quick-start)
- [API Reference](#api-reference)
- [WebSocket Protocol](#websocket-protocol)
- [Connection Status Badge](#connection-status-badge)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [Limitations & Future Work](#limitations--future-work)
- [License](#license)

---

## Features

- **Live candlestick chart:** real OHLC data, updated every 5 seconds over WebSocket, with 1m / 5m / 15m / 1h timeframes
- **Watchlist and ticker search:** switch between tickers (AAPL, TSLA, NVDA, MSFT, GOOG) with live prices
- **Paper trading:** virtual $10,000 balance, BUY/SELL at the live market price, open-position P&L
- **Order controls:** volume, lot size, and risk % inputs with a live estimate of order value, risk amount, and quantity
- **Performance panel:** today's P&L, win rate, closed trades, total P&L, and open positions
- **Overtrading protection:** Beginner mode enforces daily limits, cooldowns, and loss halts
- **Analytics overlay:** SMA-20, SMA-50, and RSI-14 computed server-side
- **Drawing tools:** trend lines, rectangles, and horizontal price levels on an overlay canvas
- **Price alerts:** set above/below thresholds, triggered via WebSocket push
- **Works 24/7:** yfinance fallback serves the last close price when markets are closed
- **Resilient connection:** auto-reconnect with exponential backoff and a live status badge

---

## The Overtrading Problem I Solved

Overtrading is one of the most common mistakes new traders make: entering too many trades out of boredom, revenge, or FOMO, and compounding losses instead of cutting them. StockPulse has a **Beginner mode** that enforces three hard guardrails:

### 1. Daily Trade Limit (max 3 per day)
With only 3 trades a day, every entry needs conviction. It pushes you to wait for high-confidence setups instead of trading noise.

### 2. Cooldown Timer (5 minutes between trades)
After closing a position, trading is locked for 5 minutes. This targets revenge trading, the impulse to re-enter immediately after a loss to "win it back".

### 3. Consecutive Loss Halt (2 losses → halted for the day)
Two losses in a row is a signal to stop. The system halts all trading until the next day, so a bad session doesn't turn into a catastrophic one.

All three rules reset at midnight. **Pro mode** removes the limits for experienced users. The sidebar shows live progress toward each limit (for example `Trades today 0 / 3`, `Consec. losses 0 / 2`).

| Rule | Beginner | Pro |
|---|---|---|
| Trades per day | 3 | Unlimited |
| Cooldown between trades | 5 minutes | None |
| Consecutive loss halt | 2 losses | None |
| Warning threshold | 2nd trade | 10th trade |

---

## Architecture

```
Browser (React + Vite)
    ↕ WebSocket /ws/{ticker}     ← live candle ticks every 5s
    ↕ REST      /api/v1/...      ← history, analytics, alerts

FastAPI (uvicorn)
    WS Manager   → pub-sub rooms, CandleAggregator, history seed
    REST Routes  → stock, history, analytics, portfolio, alerts
    Services     → stock.py (Finnhub + yfinance), analytics.py, alerts.py
    DB           → aiosqlite (alerts table)

External APIs
    Finnhub       → live quotes (free, 60 req/min)
    yfinance      → OHLC history + after-hours fallback (free, no key)
    Alpha Vantage → snapshots (free, 25 req/day)
```

---

## Design Decisions

- **Pub-sub rooms per ticker:** each ticker has its own subscriber room, so clients watching the same symbol are served from a shared stream.
- **CandleAggregator:** buckets live ticks into 1-minute OHLC bars before broadcasting them to the room.
- **Multi-tier history seeding:** tries `5d/5m`, then `1mo/30m`, then `3mo/1d`, so the chart still loads when a range comes back empty.
- **After-hours fallback:** when markets are closed, yfinance serves the last close so the dashboard always shows a price.
- **Why yfinance for history?** Finnhub's historical candle endpoint requires a paid plan. yfinance is a free, unofficial Yahoo Finance wrapper that needs no API key. Finnhub is used only for the live quote stream, where lower latency matters during market hours.
- **Server-side analytics:** SMA-20, SMA-50, and RSI-14 are computed on the backend so the client stays light.
- **Client reconnect:** exponential backoff with a visible connection badge.

---

## Quick Start

**Prerequisites:** Python 3.10+, Node 18+, and a free [Finnhub API key](https://finnhub.io).

### Backend

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env        # then add your FINNHUB_API_KEY
uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev                 # → http://localhost:5173
```

Vite proxies `/api` and `/ws` to `localhost:8000` automatically.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/stock/{ticker}` | Live price snapshot |
| GET | `/api/v1/stock/{ticker}/history?period=5d&interval=5m` | OHLC candles |
| GET | `/api/v1/stock/{ticker}/analytics` | SMA-20, SMA-50, RSI-14 |
| GET | `/api/v1/portfolio?tickers=AAPL,TSLA` | Batch prices |
| POST | `/api/v1/alerts` | Create a price alert |
| WS | `/ws/{ticker}` | Live candle stream |

---

## WebSocket Protocol

```json
{ "type": "history", "data": { "candles": [ ... ] } }
{ "type": "candle",  "data": { "ts": "...", "open": 0, "high": 0, "low": 0, "close": 0, "change": 0, "change_pct": 0 } }
{ "type": "alert",   "data": { "message": "AAPL crossed $200" } }
```

- `history` is sent once on connect to seed the chart.
- `candle` is pushed on every tick.
- `alert` is pushed when a price threshold is crossed.

---

## Connection Status Badge

| State | Colour | Meaning |
|---|---|---|
| `connecting` | 🟡 Amber | Handshake in progress |
| `connected` | 🔵 Blue | Socket open, awaiting first tick |
| `live` | 🟢 Green | Price ticks actively arriving |
| `disconnected` | 🔴 Red | Reconnecting with exponential backoff |

---

## Environment Variables

Copy `backend/.env.example` to `backend/.env`. **Never commit `.env`.**

```bash
FINNHUB_API_KEY=your_key
ALPHA_VANTAGE_API_KEY=your_key   # optional, yfinance is the fallback
```

---

## Project Structure

```
stockpulse/
├── backend/
│   ├── main.py              # FastAPI app entry point
│   ├── requirements.txt
│   ├── .env.example
│   └── ...                  # routes, services, websocket manager
├── frontend/
│   ├── src/                 # React components, chart, hooks
│   └── vite.config.js       # dev proxy for /api and /ws
├── docs/
│   └── screenshot.png
└── README.md
```

---

## Limitations & Future Work

- **Scale:** SQLite and a single-process WebSocket manager are fine for a demo. Scaling out would need Postgres and a shared pub-sub layer such as Redis.
- **Rate limits:** Finnhub's free tier allows 60 requests/minute, which caps how many tickers can be polled live at once.
- **Data source:** yfinance is unofficial and can be rate-limited or change without notice.
- **Simulation only:** orders fill instantly at the live price, with no slippage, fees, or order book.
- **Ideas:** user accounts, limit/stop orders, backtesting, and a deployed live demo.

---

## License

MIT
