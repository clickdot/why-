# Trader 15 — PERPL Strategy Analysis

**Address:** `0x4ee70e3e567009cbfb695625bfaf6ce186407336`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 15: `0x4ee70e3e567009cbfb695625bfaf6ce186407336`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $13,772,367.02 |
| Realized PnL (Gross) | $-320.67 |
| Realized PnL (Net of Fees) | $-940.46 |
| Funding Net | $-0.060554 |
| Fees Paid | $619.79 |
| Total Trades | 158,597 |
| Buys | 81,832 (51.6%) |
| Sells | 76,765 (48.4%) |
| Makers | 71,751 (45.2%) |
| Takers | 86,846 (54.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 67,399 |
| Wins | 2,732 |
| Win Rate | 4.1% |
| Markets | BTC-AUSD, ETH-AUSD, SOL-AUSD |
| Avg Trade Size | 0.003068 |
| Avg Notional | $193.52 |
| Avg Win | $0.004549 |
| Avg Loss | $0.020320 |
| PnL per Trade | $-0.0059 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $9,676.23 | $-0.72 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [11, 12] |
| Peak Hour | 11:00 UTC |
| Avg Time Between Trades | 80 seconds |
| Trades per Active Hour | 79298.5 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $619.79 |
| Fee per Trade (full stats) | $0.0039 |
| Maker Win Rate (sample) | 16.7% |
| Taker Win Rate (sample) | 15.9% |
| Avg Maker PnL (sample) | $-0.0204 |
| Avg Taker PnL (sample) | $-0.0135 |
| Buy Win Rate (sample) | 38.1% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.0098 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 53 |
| Received | $0.067322 |
| Paid | $-0.127876 |
| Net | $-0.060554 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-25 | $2,501,011.28 | 25800 | 234 | $-23.32 | $112.55 |
| 2026-07-26 | $1,536,574.17 | 14955 | 191 | $-17.21 | $69.16 |
| 2026-07-27 | $940,719.26 | 10108 | 285 | $-31.54 | $42.33 |
| 2026-07-28 | $887,511.30 | 9653 | 336 | $-37.32 | $39.94 |
| 2026-07-30 | $100.75 | 1 | 1 | $1.05 | $0.00 |
| 2026-07-31 | $613,485.59 | 4200 | 151 | $-27.83 | $27.62 |
| 2026-08-01 | $255,445.41 | 1968 | 62 | $-5.19 | $11.49 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #15
# ============================================
# Address: 0x4ee70e3e567009cbfb695625bfaf6ce186407336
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
  # Maker ratio: 45.2% | Taker ratio: 54.8%
  side:
    buy_prob: 51.6%
    sell_prob: 48.4%
    preferred: BOTH
  size:
    avg_base_qty: 0.003068
    median_base_qty: 0.003170
    min_base_qty: 0.000020
    max_base_qty: 0.009520
    start_qty: 0.003170  # conservative starting size
    max_position: 0.028560  # 3x max observed
    avg_notional: $193.52
  price:
    avg_execution: 63067.38

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0045
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0203
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 3
  risk_reward: 0.22x
  est_max_drawdown: $0.0610

timing:
  active_window: 11:00 - 12:00 UTC
  peak_hour: 11:00 UTC
  trades_per_hour: 79298.5
  min_interval_sec: 40

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 4.1%
  avg_win: $0.0045
  avg_loss: $0.0203
  historical_realized_net: $-940.46
  historical_realized_gross: $-320.67
  total_fees_paid: $619.79

notes: |
  Trader #15 — Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
  Maker ratio: 45.2% (maker pays 0.9009 bps/side)
  Taker ratio: 54.8% (taker pays 6.9002 bps/side)
  Win rate: 4.1% (full stats) | Avg win $0.0045 | Avg loss $0.0203
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 11:00-12:00 UTC | Start qty: 0.003170 BTC
```
---
