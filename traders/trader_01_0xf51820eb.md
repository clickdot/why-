# Trader 1 — PERPL Strategy Analysis

**Address:** `0xf51820eb113e2500d7e71f515ca8e52ce684749c`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 1: `0xf51820eb113e2500d7e71f515ca8e52ce684749c`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $68,118,480.89 |
| Realized PnL (Gross) | $-711.37 |
| Realized PnL (Net of Fees) | $-3,844.80 |
| Funding Net | $-0.193014 |
| Fees Paid | $3,133.43 |
| Total Trades | 283,337 |
| Buys | 141,145 (49.8%) |
| Sells | 142,192 (50.2%) |
| Makers | 142,231 (50.2%) |
| Takers | 141,106 (49.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 52,469 |
| Wins | 5,028 |
| Win Rate | 9.6% |
| Markets | BTC-AUSD, ETH-AUSD, SOL-AUSD |
| Avg Trade Size | 0.005668 |
| Avg Notional | $357.47 |
| Avg Win | $0.001057 |
| Avg Loss | $0.021330 |
| PnL per Trade | $-0.0136 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 20 | $7,149.32 | $-0.36 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 0 seconds |
| Trades per Active Hour | 283337.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $3,133.43 |
| Fee per Trade (full stats) | $0.0111 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 100.0% |
| Avg Maker PnL (sample) | $-0.0213 |
| Avg Taker PnL (sample) | $0.0011 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 23.1% |
| Net Per Trade (after fees, full stats) | $-0.0246 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 100 |
| Received | $0.469618 |
| Paid | $-0.662632 |
| Net | $-0.193014 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | 0.000520 | 63080.00 | 32.80 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $4,808,138.37 | 18758 | 144 | $-46.34 | $216.37 |
| 2026-07-27 | $9,467,621.86 | 38049 | 702 | $-76.76 | $426.14 |
| 2026-07-28 | $7,148,246.42 | 31111 | 583 | $-114.37 | $321.68 |
| 2026-07-29 | $11,165,344.19 | 46358 | 1014 | $-116.82 | $502.45 |
| 2026-07-30 | $7,299,118.91 | 33387 | 666 | $-48.73 | $328.47 |
| 2026-07-31 | $12,384,810.76 | 46936 | 1000 | $-84.71 | $557.33 |
| 2026-08-01 | $5,218,339.28 | 20211 | 169 | $-18.80 | $234.83 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #1
# ============================================
# Address: 0xf51820eb113e2500d7e71f515ca8e52ce684749c
# Strategy: Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
# Source: hanabil.xyz PERPL volume leaderboard
# Fee Model: Maker pays 0.9009 bps/side | Taker pays 6.9002 bps/side
# Fee (Open Only): Maker = 0.9009 bps | Taker = 6.9002 bps
# Fees apply on entry (open) only, zero on exit (close)

markets:
  primary: "BTC-AUSD"
  all_active: ['BTC-AUSD']
  trade_counts: {'BTC-AUSD': 20}
  # Focus on primary market(s) where trader is most active

entry:
  order_type: maker
  # Maker ratio: 50.2% | Taker ratio: 49.8%
  side:
    buy_prob: 49.8%
    sell_prob: 50.2%
    preferred: BOTH
  size:
    avg_base_qty: 0.005668
    median_base_qty: 0.001700
    min_base_qty: 0.000010
    max_base_qty: 0.034730
    start_qty: 0.001700  # conservative starting size
    max_position: 0.104190  # 3x max observed
    avg_notional: $357.47
  price:
    avg_execution: 63067.44

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0011
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0213
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 3
  risk_reward: 0.05x
  est_max_drawdown: $0.0640

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 283337.0
  min_interval_sec: 1

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 9.6%
  avg_win: $0.0011
  avg_loss: $0.0213
  historical_realized_net: $-3844.80
  historical_realized_gross: $-711.37
  total_fees_paid: $3133.43

notes: |
  Trader #1 — Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
  Maker ratio: 50.2% (maker pays 0.9009 bps/side)
  Taker ratio: 49.8% (taker pays 6.9002 bps/side)
  Win rate: 9.6% (full stats) | Avg win $0.0011 | Avg loss $0.0213
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.001700 BTC
```
---
