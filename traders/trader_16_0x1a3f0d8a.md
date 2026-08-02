# Trader 16 — PERPL Strategy Analysis

**Address:** `0x1a3f0d8ae3fffdcd3a72d1fec651b98305ee11db`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 16: `0x1a3f0d8ae3fffdcd3a72d1fec651b98305ee11db`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $11,429,468.86 |
| Realized PnL (Gross) | $-500.71 |
| Realized PnL (Net of Fees) | $-1,015.05 |
| Funding Net | $0.025396 |
| Fees Paid | $514.34 |
| Total Trades | 89,823 |
| Buys | 44,060 (49.1%) |
| Sells | 45,763 (50.9%) |
| Makers | 36,093 (40.2%) |
| Takers | 53,730 (59.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 33,501 |
| Wins | 3,000 |
| Win Rate | 9.0% |
| Markets | BTC-AUSD, SOL-AUSD |
| Avg Trade Size | 0.002182 |
| Avg Notional | $137.61 |
| Avg Win | $0.000000 |
| Avg Loss | $0.009214 |
| PnL per Trade | $-0.0113 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $6,880.38 | $-0.31 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [12, 13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 83 seconds |
| Trades per Active Hour | 44911.5 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $514.34 |
| Fee per Trade (full stats) | $0.0057 |
| Maker Win Rate (sample) | 11.4% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0060 |
| Avg Taker PnL (sample) | $-0.0084 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 20.8% |
| Net Per Trade (after fees, full stats) | $-0.0170 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 35 |
| Received | $0.085467 |
| Paid | $-0.060071 |
| Net | $0.025396 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $639,613.55 | 4582 | 143 | $-9.27 | $28.78 |
| 2026-07-27 | $1,373,462.15 | 9928 | 303 | $-56.18 | $61.81 |
| 2026-07-28 | $1,325,885.04 | 9884 | 295 | $-52.74 | $59.68 |
| 2026-07-29 | $1,282,248.22 | 8949 | 333 | $-61.80 | $57.69 |
| 2026-07-30 | $694,029.63 | 4969 | 197 | $-35.36 | $31.23 |
| 2026-07-31 | $823,311.97 | 5381 | 268 | $-46.11 | $37.05 |
| 2026-08-01 | $205,748.13 | 1435 | 59 | $-4.67 | $9.26 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #16
# ============================================
# Address: 0x1a3f0d8ae3fffdcd3a72d1fec651b98305ee11db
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
  # Maker ratio: 40.2% | Taker ratio: 59.8%
  side:
    buy_prob: 49.1%
    sell_prob: 50.9%
    preferred: BOTH
  size:
    avg_base_qty: 0.002182
    median_base_qty: 0.001950
    min_base_qty: 0.000100
    max_base_qty: 0.004440
    start_qty: 0.001950  # conservative starting size
    max_position: 0.013320  # 3x max observed
    avg_notional: $137.61
  price:
    avg_execution: 63070.17

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0092
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 2
  risk_reward: 0.00x
  est_max_drawdown: $0.0276

timing:
  active_window: 12:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 44911.5
  min_interval_sec: 42

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 9.0%
  avg_win: $0.0000
  avg_loss: $0.0092
  historical_realized_net: $-1015.05
  historical_realized_gross: $-500.71
  total_fees_paid: $514.34

notes: |
  Trader #16 — Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR
  Maker ratio: 40.2% (maker pays 0.9009 bps/side)
  Taker ratio: 59.8% (taker pays 6.9002 bps/side)
  Win rate: 9.0% (full stats) | Avg win $0.0000 | Avg loss $0.0092
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 12:00-13:00 UTC | Start qty: 0.001950 BTC
```
---
