# SMC Deep Session Strategy — TradingView Backtesting Guide

## Strategy Logic (All Rules Implemented)

| # | Rule | Code Implementation |
|---|------|---------------------|
| 1 | Session filter | `input.session()` — only trades fire inside chosen window |
| 2 | First 1-hour candle OHLC zone | Built bar-by-bar; resets every day |
| 3 | Liquidity sweep | Wick beyond 1H high/low, close back inside |
| 4 | Fair Value Gap (FVG) | 3-candle gap: `low > high[2]` / `high < low[2]` |
| 5 | Order Block (OB) | Last opposing candle before strong impulse |
| 6 | Price taps FVG zone | Range check: price must enter the FVG box |
| 7 | Strong rejection candle | Body ≥ 60% of candle range (configurable) |
| 8 | Market Structure Shift | BOS after sweep: close breaks recent swing |
| 9 | Premium / Discount zone | Buy below 1H mid, Sell above 1H mid |
| 10 | SL beyond sweep level | SL placed past the liquidity sweep + buffer |
| 11 | TP at R:R | Configurable ratio (default 2.0) |

---

## How to Add to TradingView

### Step 1 — Open TradingView
Go to [tradingview.com](https://tradingview.com) and open any chart.

Recommended pairs to test:
- `XAUUSD` (Gold) — very responsive to SMC
- `EURUSD` — clean session sweeps
- `BTCUSD` or `BTCUSDT` — crypto sessions

Recommended timeframe: **5m or 15m** (so the 1H range builds properly bar-by-bar).

---

### Step 2 — Open Pine Editor
At the bottom of the chart, click the **Pine Editor** tab.

---

### Step 3 — Paste the Script
1. Select all existing code in the editor (`Cmd+A` on Mac)
2. Delete it
3. Open `SMC_Session_Strategy.pine` from this folder
4. Copy the entire contents and paste into the editor

---

### Step 4 — Add to Chart
Click the **"Add to chart"** button (or `Cmd+Enter`).

The chart will now show:
- 🟠 Orange box = First 1-hour candle range
- 🟢 Teal boxes = Bullish FVGs
- 🔴 Red boxes = Bearish FVGs
- ✕ Cross marks = Liquidity sweeps
- ▲ Triangle = Bullish MSS confirmed
- ▼ Triangle = Bearish MSS confirmed
- `LONG` / `SHORT` labels = Entry signals

---

### Step 5 — Open Strategy Tester
Click the **"Strategy Tester"** tab at the bottom.

You will see:
- **Net Profit** — total P&L
- **Win Rate** — % of winning trades
- **Max Drawdown** — worst losing streak
- **Number of Trades** — how many setups fired
- **Equity Curve** — visual growth of account

---

### Step 6 — Configure Settings

Click the **Settings (gear icon)** on the script to adjust inputs:

#### Session Settings
| Input | Default | Change to |
|-------|---------|-----------|
| Session Time (UTC) | `0800-1200` | `1300-1700` for NY session |
| First Candle Length | `60` mins | Keep at 60 |

#### Strategy Filters (turn each ON/OFF)
| Filter | Default | What it does |
|--------|---------|--------------|
| Require Liquidity Sweep | ON | Only trade after 1H high/low is swept |
| Require MSS / BOS | ON | Confirm structure break after sweep |
| Require Discount/Premium | ON | Buy in discount, Sell in premium only |
| Require FVG at entry | ON | Price must be inside an FVG box |
| Strong Candle Body % | 60% | Rejection candle must have 60% body |

#### Risk Management
| Input | Default | Notes |
|-------|---------|-------|
| Risk : Reward | 2.0 | 1:2 — adjust to test 1.5, 2.5, 3.0 |
| SL Buffer % | 0.10% | Small buffer beyond the sweep level |

#### Backtest Date Range
| Input | Default | Change to test different periods |
|-------|---------|----------------------------------|
| Start Date | Feb 01 2026 | Set to e.g. Jan 01 2026 |
| End Date | Mar 15 2026 | Set to any end date |

---

## Backtest Last 1 Month — Quick Steps

1. In **Settings → Backtest Date Range**:
   - Start = `Feb 14 2026`
   - End = `Mar 14 2026`
2. Confirm chart is on **5m or 15m** timeframe
3. Open **Strategy Tester** and check results

---

## Common Issues & Fixes

| Problem | Fix |
|---------|-----|
| `'range' cannot be used as variable` | Already fixed — uses `candleRange` instead |
| Zero trades in backtest | Loosen filters one by one (start with MSS=OFF) |
| Too many trades | Tighten strong candle % to 0.70 or above |
| Signals only appear at session end | Switch to 5m/15m chart |
| Strategy not loading | Make sure chart TF matches session length — use 5m or 15m |

---

## Tuning Checklist

Run these experiments in order and note win rate each time:

- [ ] Start: All filters ON — note baseline win rate
- [ ] Turn OFF `Require MSS` — does win rate improve?
- [ ] Turn OFF `Require Discount/Premium` — does it improve?
- [ ] Try RR = 1.5 vs 2.0 vs 3.0
- [ ] Test London session vs NY session separately
- [ ] Test on XAUUSD vs EURUSD — compare results

---

## Entry Model Summary

```
London/NY session opens
        ↓
First 1H candle high/low marked  (liquidity pool)
        ↓
Price sweeps the high OR the low
        ↓
Displacement candle creates FVG
        ↓
Price retraces back into FVG zone
        ↓
Strong rejection candle forms (body ≥ 60%)
        ↓
MSS / BOS confirms direction
        ↓
ENTRY — SL beyond sweep — TP at 2R
```
