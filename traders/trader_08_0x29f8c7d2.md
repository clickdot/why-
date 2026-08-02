# Trader 8 — PERPL Strategy Analysis

**Address:** `0x29f8c7d2fdceb4e93ed3ca2fb27a16731e9b54b9`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 8: `0x29f8c7d2fdceb4e93ed3ca2fb27a16731e9b54b9`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $27,702,657.47 |
| Realized PnL (Gross) | $-884.89 |
| Realized PnL (Net of Fees) | $-2,152.07 |
| Funding Net | $-0.659817 |
| Fees Paid | $1,267.19 |
| Total Trades | 249,186 |
| Buys | 129,422 (51.9%) |
| Sells | 119,764 (48.1%) |
| Makers | 102,440 (41.1%) |
| Takers | 146,746 (58.9%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 85,672 |
| Wins | 4,076 |
| Win Rate | 4.8% |
| Markets | BTC-AUSD, MON-AUSD, SOL-AUSD |
| Avg Trade Size | 0.007282 |
| Avg Notional | $459.31 |
| Avg Win | $0.041835 |
| Avg Loss | $0.049257 |
| PnL per Trade | $-0.0086 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $22,965.53 | $-1.86 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [11, 12, 13] |
| Peak Hour | 11:00 UTC |
| Avg Time Between Trades | 148 seconds |
| Trades per Active Hour | 83062.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $1,267.19 |
| Fee per Trade (full stats) | $0.0051 |
| Maker Win Rate (sample) | 15.4% |
| Taker Win Rate (sample) | 4.2% |
| Avg Maker PnL (sample) | $-0.0250 |
| Avg Taker PnL (sample) | $-0.0504 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 31.2% |
| Net Per Trade (after fees, full stats) | $-0.0137 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 108 |
| Received | $0.334431 |
| Paid | $-0.994248 |
| Net | $-0.659817 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $1,067,871.71 | 6715 | 71 | $-16.94 | $48.06 |
| 2026-07-27 | $3,180,230.99 | 16081 | 245 | $-94.32 | $143.12 |
| 2026-07-28 | $1,991,809.79 | 10950 | 208 | $-114.36 | $91.25 |
| 2026-07-29 | $17,913.38 | 161 | 5 | $-0.69 | $0.81 |
| 2026-07-30 | $1,019,551.42 | 6167 | 137 | $-43.97 | $45.88 |
| 2026-07-31 | $1,201,982.87 | 6785 | 196 | $-48.33 | $54.11 |
| 2026-08-01 | $997,691.10 | 4017 | 73 | $-31.23 | $44.87 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #8
# ============================================
# Address: 0x29f8c7d2fdceb4e93ed3ca2fb27a16731e9b54b9
# Strategy: Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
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
  # Maker ratio: 41.1% | Taker ratio: 58.9%
  side:
    buy_prob: 51.9%
    sell_prob: 48.1%
    preferred: BOTH
  size:
    avg_base_qty: 0.007282
    median_base_qty: 0.005150
    min_base_qty: 0.000010
    max_base_qty: 0.023790
    start_qty: 0.005150  # conservative starting size
    max_position: 0.071370  # 3x max observed
    avg_notional: $459.31
  price:
    avg_execution: 63068.91

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0418
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0493
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 3
  risk_reward: 0.85x
  est_max_drawdown: $0.1478

timing:
  active_window: 11:00 - 13:00 UTC
  peak_hour: 11:00 UTC
  trades_per_hour: 83062.0
  min_interval_sec: 74

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 4.8%
  avg_win: $0.0418
  avg_loss: $0.0493
  historical_realized_net: $-2152.07
  historical_realized_gross: $-884.89
  total_fees_paid: $1267.19

notes: |
  Trader #8 — Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
  Maker ratio: 41.1% (maker pays 0.9009 bps/side)
  Taker ratio: 58.9% (taker pays 6.9002 bps/side)
  Win rate: 4.8% (full stats) | Avg win $0.0418 | Avg loss $0.0493
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 11:00-13:00 UTC | Start qty: 0.005150 BTC
```
---
