# Trader 19 — PERPL Strategy Analysis

**Address:** `0xe183ef47829ae1eb7234e478e418cd9fa0a511dd`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 19: `0xe183ef47829ae1eb7234e478e418cd9fa0a511dd`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $9,523,504.24 |
| Realized PnL (Gross) | $16,304.97 |
| Realized PnL (Net of Fees) | $14,412.02 |
| Funding Net | $-252.102692 |
| Fees Paid | $1,892.94 |
| Total Trades | 10,297 |
| Buys | 5,755 (55.9%) |
| Sells | 4,542 (44.1%) |
| Makers | 6,624 (64.3%) |
| Takers | 3,673 (35.7%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 49 |
| Wins | 43 |
| Win Rate | 87.8% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, SOL-AUSD |
| Avg Trade Size | 11.441760 |
| Avg Notional | $1,983.89 |
| Avg Win | $5.805000 |
| Avg Loss | $0.863247 |
| PnL per Trade | $1.3996 |

### Strategy Classification

**Market Maker (mild) | Directional Neutral | Moderate (4 markets) | Small Size | High Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| ETH-AUSD | 36 | $59,689.65 | $-27.81 |
| SOL-AUSD | 14 | $39,505.05 | $-2.02 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13, 14, 15, 16, 17] |
| Peak Hour | 17:00 UTC |
| Avg Time Between Trades | 246 seconds |
| Trades per Active Hour | 2059.4 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $1,892.94 |
| Fee per Trade (full stats) | $0.1838 |
| Maker Win Rate (sample) | 9.1% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $0.4365 |
| Avg Taker PnL (sample) | $-1.4082 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 100.0% |
| Net Per Trade (after fees, full stats) | $1.2158 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 2602 |
| Received | $96.388668 |
| Paid | $-348.491360 |
| Net | $-252.102692 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | 9.059950 | 64169.41 | 581371.65 |
| ETH-AUSD | 79.152000 | 1869.90 | 148006.33 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-25 | $74,118.99 | 124 | 1 | $127.49 | $16.40 |
| 2026-07-26 | $693,067.94 | 836 | 7 | $1093.65 | $192.37 |
| 2026-07-27 | $251,496.20 | 349 | 1 | $5.56 | $23.00 |
| 2026-07-28 | $1,706,165.20 | 1666 | 6 | $3872.95 | $309.41 |
| 2026-07-29 | $2,660,817.85 | 2254 | 6 | $3202.18 | $540.08 |
| 2026-07-30 | $1,989,787.90 | 1971 | 4 | $5358.30 | $340.75 |
| 2026-07-31 | $916,181.24 | 806 | 2 | $333.17 | $374.95 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #19
# ============================================
# Address: 0xe183ef47829ae1eb7234e478e418cd9fa0a511dd
# Strategy: Market Maker (mild) | Directional Neutral | Moderate (4 markets) | Small Size | High Win Rate
# Source: hanabil.xyz PERPL volume leaderboard
# Fee Model: Maker pays 0.9009 bps/side | Taker pays 6.9002 bps/side
# Fee (Open Only): Maker = 0.9009 bps | Taker = 6.9002 bps
# Fees apply on entry (open) only, zero on exit (close)

markets:
  primary: "ETH-AUSD"
  all_active: ['ETH-AUSD', 'SOL-AUSD']
  trade_counts: {'ETH-AUSD': 36, 'SOL-AUSD': 14}
  # Focus on primary market(s) where trader is most active

entry:
  order_type: maker
  # Maker ratio: 64.3% | Taker ratio: 35.7%
  side:
    buy_prob: 55.9%
    sell_prob: 44.1%
    preferred: BUY
  size:
    avg_base_qty: 11.441760
    median_base_qty: 0.397000
    min_base_qty: 0.001000
    max_base_qty: 228.198000
    start_qty: 0.397000  # conservative starting size
    max_position: 684.594000  # 3x max observed
    avg_notional: $1983.89
  price:
    avg_execution: 1360.65

exit:
  take_profit:
    enabled: true
    target_pct: 0.43%
    absolute: $5.8050
  stop_loss:
    enabled: true
    max_loss_pct: 0.06%
    max_loss_abs: $0.8632
  time_based:
    max_hold_hours: 0.1
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 4
  risk_reward: 6.72x
  est_max_drawdown: $2.5897

timing:
  active_window: 13:00 - 17:00 UTC
  peak_hour: 17:00 UTC
  trades_per_hour: 2059.4
  min_interval_sec: 123

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 87.8%
  avg_win: $5.8050
  avg_loss: $0.8632
  historical_realized_net: $14412.02
  historical_realized_gross: $16304.97
  total_fees_paid: $1892.94

notes: |
  Trader #19 — Market Maker (mild) | Directional Neutral | Moderate (4 markets) | Small Size | High Win Rate
  Maker ratio: 64.3% (maker pays 0.9009 bps/side)
  Taker ratio: 35.7% (taker pays 6.9002 bps/side)
  Win rate: 87.8% (full stats) | Avg win $5.8050 | Avg loss $0.8632
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-17:00 UTC | Start qty: 0.397000 ETH
```
---
