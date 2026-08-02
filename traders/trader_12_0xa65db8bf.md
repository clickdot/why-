# Trader 12 — PERPL Strategy Analysis

**Address:** `0xa65db8bf70e92b5cbcb2b9315c9154da0e2c8ccc`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 12: `0xa65db8bf70e92b5cbcb2b9315c9154da0e2c8ccc`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $16,717,134.03 |
| Realized PnL (Gross) | $-697.38 |
| Realized PnL (Net of Fees) | $-1,449.67 |
| Funding Net | $-0.020994 |
| Fees Paid | $752.30 |
| Total Trades | 128,455 |
| Buys | 62,719 (48.8%) |
| Sells | 65,736 (51.2%) |
| Makers | 50,326 (39.2%) |
| Takers | 78,129 (60.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 41,275 |
| Wins | 3,771 |
| Win Rate | 9.1% |
| Markets | BTC-AUSD, SOL-AUSD |
| Avg Trade Size | 0.001915 |
| Avg Notional | $120.78 |
| Avg Win | $0.000000 |
| Avg Loss | $0.006908 |
| PnL per Trade | $-0.0113 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $6,038.87 | $-0.28 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [12, 13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 65 seconds |
| Trades per Active Hour | 64227.5 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $752.30 |
| Fee per Trade (full stats) | $0.0059 |
| Maker Win Rate (sample) | 3.1% |
| Taker Win Rate (sample) | 5.6% |
| Avg Maker PnL (sample) | $-0.0052 |
| Avg Taker PnL (sample) | $-0.0064 |
| Buy Win Rate (sample) | 4.5% |
| Sell Win Rate (sample) | 3.6% |
| Net Per Trade (after fees, full stats) | $-0.0171 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 34 |
| Received | $0.075873 |
| Paid | $-0.096867 |
| Net | $-0.020994 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $453,097.09 | 2682 | 61 | $-7.13 | $20.39 |
| 2026-07-27 | $1,702,272.43 | 9146 | 269 | $-87.20 | $76.60 |
| 2026-07-28 | $2,122,512.68 | 12375 | 250 | $-94.08 | $95.52 |
| 2026-07-29 | $1,054,099.48 | 7895 | 294 | $-50.31 | $47.44 |
| 2026-07-30 | $467,290.45 | 3674 | 162 | $-22.93 | $21.03 |
| 2026-07-31 | $741,771.53 | 5232 | 241 | $-41.96 | $33.39 |
| 2026-08-01 | $195,008.55 | 1413 | 69 | $-4.24 | $8.76 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #12
# ============================================
# Address: 0xa65db8bf70e92b5cbcb2b9315c9154da0e2c8ccc
# Strategy: Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR
# Source: hanabil.xyz PERPL volume leaderboard
# Fee Model: Maker pays 0.9009 bps/side | Taker pays 6.9002 bps/side
# Fee (Open Only): Maker = 0.9009 bps | Taker = 6.9002 bps
# Fees apply on entry (open) only, zero on exit (close)

markets:
  primary: "BTC-AUSD"
  all_active: ['BTC-AUSD']
  trade_counts: {'BTC-AUSD': 50}
  # Focus on primary market(s) where trader is most active

entry:
  order_type: taker
  # Maker ratio: 39.2% | Taker ratio: 60.8%
  side:
    buy_prob: 48.8%
    sell_prob: 51.2%
    preferred: BOTH
  size:
    avg_base_qty: 0.001915
    median_base_qty: 0.001585
    min_base_qty: 0.000020
    max_base_qty: 0.003960
    start_qty: 0.001585  # conservative starting size
    max_position: 0.011880  # 3x max observed
    avg_notional: $120.78
  price:
    avg_execution: 63075.31

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0069
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 2
  risk_reward: 0.00x
  est_max_drawdown: $0.0207

timing:
  active_window: 12:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 64227.5
  min_interval_sec: 33

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 9.1%
  avg_win: $0.0000
  avg_loss: $0.0069
  historical_realized_net: $-1449.67
  historical_realized_gross: $-697.38
  total_fees_paid: $752.30

notes: |
  Trader #12 — Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR
  Maker ratio: 39.2% (maker pays 0.9009 bps/side)
  Taker ratio: 60.8% (taker pays 6.9002 bps/side)
  Win rate: 9.1% (full stats) | Avg win $0.0000 | Avg loss $0.0069
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 12:00-13:00 UTC | Start qty: 0.001585 BTC
```
---
