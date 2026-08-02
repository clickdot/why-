# Trader 4 — PERPL Strategy Analysis

**Address:** `0x83e026fcca5042899ec5b70eb0d8de9083609219`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 4: `0x83e026fcca5042899ec5b70eb0d8de9083609219`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $53,909,683.02 |
| Realized PnL (Gross) | $4,101.82 |
| Realized PnL (Net of Fees) | $-3,159.12 |
| Funding Net | $0.047830 |
| Fees Paid | $7,260.93 |
| Total Trades | 227,818 |
| Buys | 116,436 (51.1%) |
| Sells | 111,382 (48.9%) |
| Makers | 117,998 (51.8%) |
| Takers | 109,820 (48.2%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 17,014 |
| Wins | 6,881 |
| Win Rate | 40.4% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.000000 |
| Avg Notional | $0.00 |
| Avg Win | $0.000000 |
| Avg Loss | $0.000000 |
| PnL per Trade | $-0.0139 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|


### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [] |
| Peak Hour | 0:00 UTC |
| Avg Time Between Trades | 0 seconds |
| Trades per Active Hour | 9492.4 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $7,260.93 |
| Fee per Trade (full stats) | $0.0319 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $0.0000 |
| Avg Taker PnL (sample) | $0.0000 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.0457 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 0 |
| Received | $0.000000 |
| Paid | $0.000000 |
| Net | $0.000000 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #4
# ============================================
# Address: 0x83e026fcca5042899ec5b70eb0d8de9083609219
# Strategy: Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate
# Source: hanabil.xyz PERPL volume leaderboard
# Fee Model: Maker pays 0.9009 bps/side | Taker pays 6.9002 bps/side
# Fee (Open Only): Maker = 0.9009 bps | Taker = 6.9002 bps
# Fees apply on entry (open) only, zero on exit (close)

markets:
  primary: "BTC-AUSD"
  all_active: []
  trade_counts: {}
  # Focus on primary market(s) where trader is most active

entry:
  order_type: maker
  # Maker ratio: 51.8% | Taker ratio: 48.2%
  side:
    buy_prob: 51.1%
    sell_prob: 48.9%
    preferred: BOTH
  size:
    avg_base_qty: 0.000000
    median_base_qty: 0.000000
    min_base_qty: 0.000000
    max_base_qty: 0.000000
    start_qty: 0.000000  # conservative starting size
    max_position: 0.000000  # 3x max observed
    avg_notional: $0.00
  price:
    avg_execution: 0.00

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.4591
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0286
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 6
  risk_reward: 16.05x
  est_max_drawdown: $0.0858

timing:
  active_window: 0:00 - 23:00 UTC
  peak_hour: 0:00 UTC
  trades_per_hour: 9492.4
  min_interval_sec: 1

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 40.4%
  avg_win: $0.4591
  avg_loss: $0.0286
  historical_realized_net: $-3159.12
  historical_realized_gross: $4101.82
  total_fees_paid: $7260.93

notes: |
  Trader #4 — Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate
  Maker ratio: 51.8% (maker pays 0.9009 bps/side)
  Taker ratio: 48.2% (taker pays 6.9002 bps/side)
  Win rate: 40.4% (full stats) | Avg win $0.4591 | Avg loss $0.0286
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 0:00-23:00 UTC | Start qty: 0.000000 BTC
```
---
