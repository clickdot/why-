# Trader 6 — PERPL Strategy Analysis

**Address:** `0x6c626c0ef6dc5e827edc9973284593b6ff154455`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 6: `0x6c626c0ef6dc5e827edc9973284593b6ff154455`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $31,794,095.70 |
| Realized PnL (Gross) | $-1,074.41 |
| Realized PnL (Net of Fees) | $-2,505.27 |
| Funding Net | $-0.018052 |
| Fees Paid | $1,430.86 |
| Total Trades | 260,576 |
| Buys | 128,712 (49.4%) |
| Sells | 131,864 (50.6%) |
| Makers | 88,142 (33.8%) |
| Takers | 172,434 (66.2%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 66,605 |
| Wins | 5,726 |
| Win Rate | 8.6% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.002836 |
| Avg Notional | $178.89 |
| Avg Win | $0.000265 |
| Avg Loss | $0.010142 |
| PnL per Trade | $-0.0096 |

### Strategy Classification

**Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $8,944.41 | $-0.37 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 0 seconds |
| Trades per Active Hour | 260576.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $1,430.86 |
| Fee per Trade (full stats) | $0.0055 |
| Maker Win Rate (sample) | 11.6% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0061 |
| Avg Taker PnL (sample) | $-0.0158 |
| Buy Win Rate (sample) | 26.3% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.0151 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 47 |
| Received | $0.056543 |
| Paid | $-0.074595 |
| Net | $-0.018052 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-18 | $70,649.98 | 1043 | 50 | $-1.75 | $3.18 |
| 2026-07-27 | $104,481.80 | 1276 | 104 | $-6.57 | $4.70 |
| 2026-07-28 | $255,012.40 | 2842 | 347 | $-12.68 | $11.48 |
| 2026-07-29 | $2,272,311.37 | 19158 | 579 | $-133.82 | $102.26 |
| 2026-07-30 | $9,592,288.69 | 74183 | 562 | $-305.98 | $431.66 |
| 2026-07-31 | $13,605,410.43 | 93229 | 665 | $-509.63 | $612.30 |
| 2026-08-01 | $2,989,543.58 | 20117 | 88 | $-30.41 | $134.50 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #6
# ============================================
# Address: 0x6c626c0ef6dc5e827edc9973284593b6ff154455
# Strategy: Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | High Freq / Low WR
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
  # Maker ratio: 33.8% | Taker ratio: 66.2%
  side:
    buy_prob: 49.4%
    sell_prob: 50.6%
    preferred: BOTH
  size:
    avg_base_qty: 0.002836
    median_base_qty: 0.001950
    min_base_qty: 0.000020
    max_base_qty: 0.011190
    start_qty: 0.001950  # conservative starting size
    max_position: 0.033570  # 3x max observed
    avg_notional: $178.89
  price:
    avg_execution: 63068.75

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0003
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0101
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 6
  risk_reward: 0.03x
  est_max_drawdown: $0.0304

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 260576.0
  min_interval_sec: 1

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 8.6%
  avg_win: $0.0003
  avg_loss: $0.0101
  historical_realized_net: $-2505.27
  historical_realized_gross: $-1074.41
  total_fees_paid: $1430.86

notes: |
  Trader #6 — Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | High Freq / Low WR
  Maker ratio: 33.8% (maker pays 0.9009 bps/side)
  Taker ratio: 66.2% (taker pays 6.9002 bps/side)
  Win rate: 8.6% (full stats) | Avg win $0.0003 | Avg loss $0.0101
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.001950 BTC
```
---
