# Trader 18 — PERPL Strategy Analysis

**Address:** `0xc0734dfc7f6f6cfdec1d51669e85832615e6769c`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 18: `0xc0734dfc7f6f6cfdec1d51669e85832615e6769c`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $9,319,258.55 |
| Realized PnL (Gross) | $8,819.37 |
| Realized PnL (Net of Fees) | $8,363.52 |
| Funding Net | $400.081984 |
| Fees Paid | $455.85 |
| Total Trades | 70,769 |
| Buys | 34,747 (49.1%) |
| Sells | 36,022 (50.9%) |
| Makers | 47,783 (67.5%) |
| Takers | 22,986 (32.5%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 14,337 |
| Wins | 1,328 |
| Win Rate | 9.3% |
| Markets | BTC-AUSD, SOL-AUSD |
| Avg Trade Size | 0.002782 |
| Avg Notional | $175.46 |
| Avg Win | $0.000000 |
| Avg Loss | $0.011175 |
| PnL per Trade | $0.1182 |

### Strategy Classification

**Market Maker (mild) | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $8,772.82 | $-0.42 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 2 seconds |
| Trades per Active Hour | 70769.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $455.85 |
| Fee per Trade (full stats) | $0.0064 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0085 |
| Avg Taker PnL (sample) | $0.0000 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $0.1117 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 221 |
| Received | $401.093368 |
| Paid | $-1.011384 |
| Net | $400.081984 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-17 | $24,555.60 | 52 | 1 | $884.03 | $0.00 |
| 2026-07-22 | $211,352.97 | 97 | 1 | $0.00 | $36.97 |
| 2026-07-28 | $944,287.32 | 9199 | 105 | $8421.72 | $33.39 |
| 2026-07-29 | $1,264,981.30 | 15062 | 222 | $-115.74 | $56.91 |
| 2026-07-30 | $1,450,169.67 | 11771 | 237 | $-85.97 | $65.26 |
| 2026-07-31 | $3,811,780.13 | 22076 | 610 | $-149.40 | $171.55 |
| 2026-08-01 | $1,341,575.86 | 7632 | 124 | $-20.42 | $60.35 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #18
# ============================================
# Address: 0xc0734dfc7f6f6cfdec1d51669e85832615e6769c
# Strategy: Market Maker (mild) | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR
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
  order_type: maker
  # Maker ratio: 67.5% | Taker ratio: 32.5%
  side:
    buy_prob: 49.1%
    sell_prob: 50.9%
    preferred: BOTH
  size:
    avg_base_qty: 0.002782
    median_base_qty: 0.002385
    min_base_qty: 0.000040
    max_base_qty: 0.007670
    start_qty: 0.002385  # conservative starting size
    max_position: 0.023010  # 3x max observed
    avg_notional: $175.46
  price:
    avg_execution: 63059.45

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0112
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 2
  risk_reward: 0.00x
  est_max_drawdown: $0.0335

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 70769.0
  min_interval_sec: 1

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 9.3%
  avg_win: $0.0000
  avg_loss: $0.0112
  historical_realized_net: $8363.52
  historical_realized_gross: $8819.37
  total_fees_paid: $455.85

notes: |
  Trader #18 — Market Maker (mild) | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR
  Maker ratio: 67.5% (maker pays 0.9009 bps/side)
  Taker ratio: 32.5% (taker pays 6.9002 bps/side)
  Win rate: 9.3% (full stats) | Avg win $0.0000 | Avg loss $0.0112
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.002385 BTC
```
---
