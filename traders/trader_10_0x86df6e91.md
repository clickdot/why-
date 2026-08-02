# Trader 10 — PERPL Strategy Analysis

**Address:** `0x86df6e914070f6fbab19a5ce7daa25e096733b6e`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 10: `0x86df6e914070f6fbab19a5ce7daa25e096733b6e`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $34,391,050.15 |
| Realized PnL (Gross) | $8,501.63 |
| Realized PnL (Net of Fees) | $4,383.96 |
| Funding Net | $-124.780368 |
| Fees Paid | $4,117.66 |
| Total Trades | 195,644 |
| Buys | 123,621 (63.2%) |
| Sells | 72,023 (36.8%) |
| Makers | 55,994 (28.6%) |
| Takers | 139,650 (71.4%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 9,385 |
| Wins | 4,333 |
| Win Rate | 46.2% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.007384 |
| Avg Notional | $465.74 |
| Avg Win | $0.009446 |
| Avg Loss | $0.042775 |
| PnL per Trade | $0.0224 |

### Strategy Classification

**Balanced Maker/Taker | Net Long Bias | Diversified (6 markets) | Small Size | Moderate Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $23,287.16 | $-1.62 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [11, 12] |
| Peak Hour | 12:00 UTC |
| Avg Time Between Trades | 19 seconds |
| Trades per Active Hour | 97822.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $4,117.66 |
| Fee per Trade (full stats) | $0.0210 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 20.0% |
| Avg Maker PnL (sample) | $0.0000 |
| Avg Taker PnL (sample) | $-0.0323 |
| Buy Win Rate (sample) | 24.4% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $0.0014 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 10974 |
| Received | $115.502147 |
| Paid | $-240.282515 |
| Net | $-124.780368 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | -0.102290 | 63089.86 | -6453.46 |
| ETH-AUSD | -0.002000 | 1881.91 | -3.76 |
| HYPE-AUSD | 0.170000 | 54.41 | 9.25 |
| MON-AUSD | 1350378.000000 | 0.02 | 29833.60 |
| SOL-AUSD | 0.008000 | 73.58 | 0.59 |
| ZEC-AUSD | -0.929600 | 458.67 | -426.38 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $908,303.32 | 4813 | 72 | $119.74 | $79.90 |
| 2026-07-27 | $2,995,792.78 | 15881 | 194 | $455.19 | $221.31 |
| 2026-07-28 | $2,208,832.13 | 12716 | 181 | $638.10 | $153.41 |
| 2026-07-29 | $1,514,680.00 | 8740 | 280 | $363.13 | $116.68 |
| 2026-07-30 | $993,723.33 | 5927 | 231 | $88.92 | $90.48 |
| 2026-07-31 | $786,201.35 | 3860 | 112 | $328.32 | $57.98 |
| 2026-08-01 | $263,649.53 | 937 | 4 | $20.96 | $13.37 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #10
# ============================================
# Address: 0x86df6e914070f6fbab19a5ce7daa25e096733b6e
# Strategy: Balanced Maker/Taker | Net Long Bias | Diversified (6 markets) | Small Size | Moderate Win Rate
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
  # Maker ratio: 28.6% | Taker ratio: 71.4%
  side:
    buy_prob: 63.2%
    sell_prob: 36.8%
    preferred: BUY
  size:
    avg_base_qty: 0.007384
    median_base_qty: 0.003010
    min_base_qty: 0.000040
    max_base_qty: 0.050000
    start_qty: 0.003010  # conservative starting size
    max_position: 0.150000  # 3x max observed
    avg_notional: $465.74
  price:
    avg_execution: 63065.94

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0094
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0428
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 6
  risk_reward: 0.22x
  est_max_drawdown: $0.1283

timing:
  active_window: 11:00 - 12:00 UTC
  peak_hour: 12:00 UTC
  trades_per_hour: 97822.0
  min_interval_sec: 9

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 46.2%
  avg_win: $0.0094
  avg_loss: $0.0428
  historical_realized_net: $4383.96
  historical_realized_gross: $8501.63
  total_fees_paid: $4117.66

notes: |
  Trader #10 — Balanced Maker/Taker | Net Long Bias | Diversified (6 markets) | Small Size | Moderate Win Rate
  Maker ratio: 28.6% (maker pays 0.9009 bps/side)
  Taker ratio: 71.4% (taker pays 6.9002 bps/side)
  Win rate: 46.2% (full stats) | Avg win $0.0094 | Avg loss $0.0428
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 11:00-12:00 UTC | Start qty: 0.003010 BTC
```
---
