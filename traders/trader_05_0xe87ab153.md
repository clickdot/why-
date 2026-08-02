# Trader 5 — PERPL Strategy Analysis

**Address:** `0xe87ab15356b2eb2773f43eff75cdcb1b0adc61ee`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 5: `0xe87ab15356b2eb2773f43eff75cdcb1b0adc61ee`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $38,917,338.71 |
| Realized PnL (Gross) | $-19,622.24 |
| Realized PnL (Net of Fees) | $-26,570.58 |
| Funding Net | $-245.940910 |
| Fees Paid | $6,948.34 |
| Total Trades | 123,793 |
| Buys | 66,543 (53.8%) |
| Sells | 57,250 (46.2%) |
| Makers | 93,596 (75.6%) |
| Takers | 30,197 (24.4%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 1,910 |
| Wins | 453 |
| Win Rate | 23.7% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.011567 |
| Avg Notional | $728.57 |
| Avg Win | $0.000000 |
| Avg Loss | $1.367109 |
| PnL per Trade | $-0.2146 |

### Strategy Classification

**Market Maker (passive) | Directional Neutral | Diversified (6 markets) | Small Size | Low Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 20 | $14,571.40 | $-27.34 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [23] |
| Peak Hour | 23:00 UTC |
| Avg Time Between Trades | 0 seconds |
| Trades per Active Hour | 123793.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $6,948.34 |
| Fee per Trade (full stats) | $0.0561 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-1.3671 |
| Avg Taker PnL (sample) | $0.0000 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.2708 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 6606 |
| Received | $235.543718 |
| Paid | $-481.484628 |
| Net | $-245.940910 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | 0.245600 | 63107.86 | 15499.29 |
| SOL-AUSD | 182.403000 | 73.18 | 13347.58 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $1,766,269.33 | 1690 | 8 | $1526.64 | $522.02 |
| 2026-07-27 | $2,525,042.88 | 4764 | 13 | $-2810.58 | $629.66 |
| 2026-07-28 | $2,011,671.92 | 7707 | 26 | $-2233.74 | $144.16 |
| 2026-07-29 | $1,239,845.98 | 5257 | 38 | $-402.63 | $55.51 |
| 2026-07-30 | $2,946,699.33 | 14128 | 44 | $-1520.15 | $135.13 |
| 2026-07-31 | $3,443,855.67 | 12250 | 67 | $-1345.55 | $309.17 |
| 2026-08-01 | $191,956.82 | 173 | 0 | $-878.58 | $0.00 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #5
# ============================================
# Address: 0xe87ab15356b2eb2773f43eff75cdcb1b0adc61ee
# Strategy: Market Maker (passive) | Directional Neutral | Diversified (6 markets) | Small Size | Low Win Rate
# Source: hanabil.xyz PERPL volume leaderboard
# Fee Model: Maker pays 0.9009 bps/side | Taker pays 6.9002 bps/side
# Fee (Open Only): Maker = 0.9009 bps | Taker = 6.9002 bps
# Fees apply on entry (open) only, zero on exit (close)

markets:
  primary: "BTC-AUSD"
  all_active: ['BTC-AUSD']
  trade_counts: {'BTC-AUSD': 20}
  # Focus on primary market(s) where trader is most active

entry:
  order_type: maker
  # Maker ratio: 75.6% | Taker ratio: 24.4%
  side:
    buy_prob: 53.8%
    sell_prob: 46.2%
    preferred: BUY
  size:
    avg_base_qty: 0.011567
    median_base_qty: 0.007500
    min_base_qty: 0.000570
    max_base_qty: 0.047630
    start_qty: 0.007500  # conservative starting size
    max_position: 0.142890  # 3x max observed
    avg_notional: $728.57
  price:
    avg_execution: 62989.85

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $1.3671
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 6
  risk_reward: 0.00x
  est_max_drawdown: $4.1013

timing:
  active_window: 23:00 - 23:00 UTC
  peak_hour: 23:00 UTC
  trades_per_hour: 123793.0
  min_interval_sec: 1

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 23.7%
  avg_win: $0.0000
  avg_loss: $1.3671
  historical_realized_net: $-26570.58
  historical_realized_gross: $-19622.24
  total_fees_paid: $6948.34

notes: |
  Trader #5 — Market Maker (passive) | Directional Neutral | Diversified (6 markets) | Small Size | Low Win Rate
  Maker ratio: 75.6% (maker pays 0.9009 bps/side)
  Taker ratio: 24.4% (taker pays 6.9002 bps/side)
  Win rate: 23.7% (full stats) | Avg win $0.0000 | Avg loss $1.3671
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 23:00-23:00 UTC | Start qty: 0.007500 BTC
```
---
