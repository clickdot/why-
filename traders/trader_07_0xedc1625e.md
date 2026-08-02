# Trader 7 — PERPL Strategy Analysis

**Address:** `0xedc1625e79873b2a11e2bc61b9994024a663de16`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 7: `0xedc1625e79873b2a11e2bc61b9994024a663de16`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $28,456,227.78 |
| Realized PnL (Gross) | $-641.26 |
| Realized PnL (Net of Fees) | $-1,922.15 |
| Funding Net | $0.027610 |
| Fees Paid | $1,280.88 |
| Total Trades | 330,822 |
| Buys | 168,284 (50.9%) |
| Sells | 162,538 (49.1%) |
| Makers | 145,642 (44.0%) |
| Takers | 185,180 (56.0%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 142,454 |
| Wins | 6,580 |
| Win Rate | 4.6% |
| Markets | BTC-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.003889 |
| Avg Notional | $245.29 |
| Avg Win | $0.000661 |
| Avg Loss | $0.020888 |
| PnL per Trade | $-0.0058 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $12,264.66 | $-0.60 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 8 seconds |
| Trades per Active Hour | 330822.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $1,280.88 |
| Fee per Trade (full stats) | $0.0039 |
| Maker Win Rate (sample) | 25.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0106 |
| Avg Taker PnL (sample) | $-0.0450 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 40.0% |
| Net Per Trade (after fees, full stats) | $-0.0097 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 88 |
| Received | $0.149809 |
| Paid | $-0.122199 |
| Net | $0.027610 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| HYPE-AUSD | 0.840000 | 59.09 | 49.63 |
| MON-AUSD | 2275.000000 | 0.02 | 49.98 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $1,959,673.42 | 12526 | 52 | $-15.13 | $88.19 |
| 2026-07-27 | $1,883,869.30 | 17637 | 295 | $-36.92 | $84.78 |
| 2026-07-28 | $1,741,753.49 | 16002 | 392 | $-51.21 | $78.38 |
| 2026-07-29 | $1,044,144.00 | 8077 | 171 | $-27.64 | $46.99 |
| 2026-07-30 | $925,561.43 | 12590 | 482 | $-27.79 | $41.65 |
| 2026-07-31 | $1,352,054.79 | 9990 | 330 | $-40.71 | $60.87 |
| 2026-08-01 | $1,752,556.92 | 8995 | 140 | $-24.85 | $78.84 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #7
# ============================================
# Address: 0xedc1625e79873b2a11e2bc61b9994024a663de16
# Strategy: Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR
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
  # Maker ratio: 44.0% | Taker ratio: 56.0%
  side:
    buy_prob: 50.9%
    sell_prob: 49.1%
    preferred: BOTH
  size:
    avg_base_qty: 0.003889
    median_base_qty: 0.001375
    min_base_qty: 0.000010
    max_base_qty: 0.015860
    start_qty: 0.001375  # conservative starting size
    max_position: 0.047580  # 3x max observed
    avg_notional: $245.29
  price:
    avg_execution: 63068.32

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0007
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0209
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 5
  risk_reward: 0.03x
  est_max_drawdown: $0.0627

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 330822.0
  min_interval_sec: 4

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 4.6%
  avg_win: $0.0007
  avg_loss: $0.0209
  historical_realized_net: $-1922.15
  historical_realized_gross: $-641.26
  total_fees_paid: $1280.88

notes: |
  Trader #7 — Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR
  Maker ratio: 44.0% (maker pays 0.9009 bps/side)
  Taker ratio: 56.0% (taker pays 6.9002 bps/side)
  Win rate: 4.6% (full stats) | Avg win $0.0007 | Avg loss $0.0209
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.001375 BTC
```
---
