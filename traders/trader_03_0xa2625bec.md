# Trader 3 — PERPL Strategy Analysis

**Address:** `0xa2625becec0c76b90aa2403c503e3fb9063583fd`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 3: `0xa2625becec0c76b90aa2403c503e3fb9063583fd`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $70,773,100.60 |
| Realized PnL (Gross) | $47,578.61 |
| Realized PnL (Net of Fees) | $40,963.87 |
| Funding Net | $590.013915 |
| Fees Paid | $6,614.74 |
| Total Trades | 342,085 |
| Buys | 142,052 (41.5%) |
| Sells | 200,033 (58.5%) |
| Makers | 89,463 (26.2%) |
| Takers | 252,622 (73.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 3,804 |
| Wins | 2,182 |
| Win Rate | 57.4% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.074550 |
| Avg Notional | $53.89 |
| Avg Win | $0.000000 |
| Avg Loss | $0.014779 |
| PnL per Trade | $0.1197 |

### Strategy Classification

**Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| ETH-AUSD | 15 | $1,028.68 | $-0.09 |
| HYPE-AUSD | 5 | $49.21 | $-0.20 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 7 seconds |
| Trades per Active Hour | 342085.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $6,614.74 |
| Fee per Trade (full stats) | $0.0193 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0062 |
| Avg Taker PnL (sample) | $-0.0406 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $0.1004 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 10632 |
| Received | $1301.536483 |
| Paid | $-711.522568 |
| Net | $590.013915 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | -2.177350 | 62949.16 | -137062.36 |
| ETH-AUSD | 65.100000 | 1872.73 | 121915.03 |
| HYPE-AUSD | -974.070000 | 52.10 | -50749.69 |
| SOL-AUSD | 171.478000 | 72.90 | 12500.12 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $2,275,364.15 | 6947 | 41 | $331.38 | $143.99 |
| 2026-07-27 | $3,358,241.81 | 11920 | 45 | $7426.68 | $168.42 |
| 2026-07-28 | $4,280,092.82 | 15790 | 144 | $-1367.52 | $329.40 |
| 2026-07-29 | $4,138,087.96 | 13361 | 79 | $1544.83 | $307.13 |
| 2026-07-30 | $4,110,269.82 | 14160 | 124 | $3563.54 | $245.56 |
| 2026-07-31 | $4,642,276.77 | 15018 | 42 | $-1622.72 | $272.75 |
| 2026-08-01 | $991,849.46 | 3303 | 17 | $576.11 | $42.60 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #3
# ============================================
# Address: 0xa2625becec0c76b90aa2403c503e3fb9063583fd
# Strategy: Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate
# Source: hanabil.xyz PERPL volume leaderboard
# Fee Model: Maker pays 0.9009 bps/side | Taker pays 6.9002 bps/side
# Fee (Open Only): Maker = 0.9009 bps | Taker = 6.9002 bps
# Fees apply on entry (open) only, zero on exit (close)

markets:
  primary: "ETH-AUSD"
  all_active: ['ETH-AUSD', 'HYPE-AUSD']
  trade_counts: {'ETH-AUSD': 15, 'HYPE-AUSD': 5}
  # Focus on primary market(s) where trader is most active

entry:
  order_type: taker
  # Maker ratio: 26.2% | Taker ratio: 73.8%
  side:
    buy_prob: 41.5%
    sell_prob: 58.5%
    preferred: SELL
  size:
    avg_base_qty: 0.074550
    median_base_qty: 0.050000
    min_base_qty: 0.001000
    max_base_qty: 0.430000
    start_qty: 0.050000  # conservative starting size
    max_position: 1.290000  # 3x max observed
    avg_notional: $53.89
  price:
    avg_execution: 1413.28

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0148
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 6
  risk_reward: 0.00x
  est_max_drawdown: $0.0443

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 342085.0
  min_interval_sec: 4

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 57.4%
  avg_win: $0.0000
  avg_loss: $0.0148
  historical_realized_net: $40963.87
  historical_realized_gross: $47578.61
  total_fees_paid: $6614.74

notes: |
  Trader #3 — Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate
  Maker ratio: 26.2% (maker pays 0.9009 bps/side)
  Taker ratio: 73.8% (taker pays 6.9002 bps/side)
  Win rate: 57.4% (full stats) | Avg win $0.0000 | Avg loss $0.0148
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.050000 ETH
```
---
