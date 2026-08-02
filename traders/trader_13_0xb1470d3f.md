# Trader 13 — PERPL Strategy Analysis

**Address:** `0xb1470d3f98f4c628efea33843f0710f664693802`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 13: `0xb1470d3f98f4c628efea33843f0710f664693802`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $18,994,589.46 |
| Realized PnL (Gross) | $3,375.39 |
| Realized PnL (Net of Fees) | $-242.33 |
| Funding Net | $1.752466 |
| Fees Paid | $3,617.72 |
| Total Trades | 130,953 |
| Buys | 67,048 (51.2%) |
| Sells | 63,905 (48.8%) |
| Makers | 26,692 (20.4%) |
| Takers | 104,261 (79.6%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 11,061 |
| Wins | 5,021 |
| Win Rate | 45.4% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 740.025183 |
| Avg Notional | $299.48 |
| Avg Win | $0.020809 |
| Avg Loss | $0.107792 |
| PnL per Trade | $-0.0019 |

### Strategy Classification

**Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 31 | $9,022.31 | $-0.53 |
| MON-AUSD | 10 | $769.66 | $-0.10 |
| ZEC-AUSD | 9 | $5,182.03 | $-3.60 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [12, 13] |
| Peak Hour | 12:00 UTC |
| Avg Time Between Trades | 106 seconds |
| Trades per Active Hour | 65476.5 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $3,617.72 |
| Fee per Trade (full stats) | $0.0276 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 22.0% |
| Avg Maker PnL (sample) | $-0.4159 |
| Avg Taker PnL (sample) | $-0.0119 |
| Buy Win Rate (sample) | 37.5% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.0295 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 4492 |
| Received | $14.230197 |
| Paid | $-12.477731 |
| Net | $1.752466 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | -0.034990 | 63081.80 | -2207.23 |
| ETH-AUSD | 0.006000 | 1904.70 | 11.43 |
| MON-AUSD | -2482.000000 | 0.02 | -51.55 |
| SOL-AUSD | -0.003000 | 72.87 | -0.22 |
| ZEC-AUSD | -10.397500 | 464.26 | -4827.16 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $715,042.06 | 3935 | 191 | $105.76 | $36.17 |
| 2026-07-27 | $1,761,135.31 | 9671 | 348 | $202.56 | $96.30 |
| 2026-07-28 | $2,167,342.25 | 10908 | 327 | $336.65 | $140.12 |
| 2026-07-29 | $2,023,675.51 | 8486 | 261 | $261.31 | $120.69 |
| 2026-07-30 | $1,392,081.85 | 6834 | 267 | $235.23 | $162.21 |
| 2026-07-31 | $1,586,554.26 | 5569 | 184 | $354.08 | $151.37 |
| 2026-08-01 | $395,487.14 | 1637 | 43 | $97.48 | $38.00 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #13
# ============================================
# Address: 0xb1470d3f98f4c628efea33843f0710f664693802
# Strategy: Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate
# Source: hanabil.xyz PERPL volume leaderboard
# Fee Model: Maker pays 0.9009 bps/side | Taker pays 6.9002 bps/side
# Fee (Open Only): Maker = 0.9009 bps | Taker = 6.9002 bps
# Fees apply on entry (open) only, zero on exit (close)

markets:
  primary: "BTC-AUSD"
  all_active: ['BTC-AUSD', 'MON-AUSD', 'ZEC-AUSD']
  trade_counts: {'BTC-AUSD': 31, 'MON-AUSD': 10, 'ZEC-AUSD': 9}
  # Focus on primary market(s) where trader is most active

entry:
  order_type: taker
  # Maker ratio: 20.4% | Taker ratio: 79.6%
  side:
    buy_prob: 51.2%
    sell_prob: 48.8%
    preferred: BOTH
  size:
    avg_base_qty: 740.025183
    median_base_qty: 0.006500
    min_base_qty: 0.000030
    max_base_qty: 16948.000000
    start_qty: 0.006500  # conservative starting size
    max_position: 50844.000000  # 3x max observed
    avg_notional: $299.48
  price:
    avg_execution: 39194.19

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0208
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.1078
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 6
  risk_reward: 0.19x
  est_max_drawdown: $0.3234

timing:
  active_window: 12:00 - 13:00 UTC
  peak_hour: 12:00 UTC
  trades_per_hour: 65476.5
  min_interval_sec: 53

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 45.4%
  avg_win: $0.0208
  avg_loss: $0.1078
  historical_realized_net: $-242.33
  historical_realized_gross: $3375.39
  total_fees_paid: $3617.72

notes: |
  Trader #13 — Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate
  Maker ratio: 20.4% (maker pays 0.9009 bps/side)
  Taker ratio: 79.6% (taker pays 6.9002 bps/side)
  Win rate: 45.4% (full stats) | Avg win $0.0208 | Avg loss $0.1078
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 12:00-13:00 UTC | Start qty: 0.006500 BTC
```
---
