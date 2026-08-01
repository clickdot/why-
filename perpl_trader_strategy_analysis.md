# PERPL Top 20 Traders by Volume — Deep Technical Strategy Analysis

**Data Source:** hanabil.xyz Katana exchange API (`/api/mm/katana_trader_stats`, `/api/mm/katana_trader_history`)  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`  
**Round:** mc-cup (Monad Cards Invitational), Round 6 — Volume Leaderboard  

---

## Fee Model (CORRECTED)

| Role | Fee per Side | Fee (Open Only) |
|------|-------------|-------------------------------|
| **Maker** | **0.9009 bps (PAYS)** | **0.9009 bps** |
| **Taker** | **6.9002 bps (PAYS)** | **6.9002 bps** |

> **IMPORTANT:** Makers **PAY** 0.9 bps per side — they do NOT earn rebates. Both makers and takers pay fees. Fees are charged on entry (open) only, zero on exit (close). Market making is a **cost**, not a revenue source. A profitable maker strategy must capture enough spread to exceed the per-trade fee of 0.9009 bps.

**Fee Calculation:**
- Maker fee = `notional × 0.9009 / 10000`
- Taker fee = `notional × 6.9002 / 10000`
- Example: $10,000 notional as taker = `10000 × 0.000690` = **$6.9002** per trade

---

## Summary Table

| Rank | Address (trunc) | Volume | PnL Net | Trades | Win Rate | Makers/Takers | Markets | Strategy |
|------|----------------|--------|---------|--------|----------|---------------|---------|----------|
| 1 | 0xf51820eb | $68,118,481 | $-3,844.80 | 283,337 | 9.6% | 142,231/141,106 | BTC-AUSD, ETH-AUSD, SOL-AUSD | Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR |
| 2 | 0x884c2351 | $82,160,616 | $-24,751.59 | 547,031 | 5.1% | 243/546,788 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Aggressive Taker (momentum) | Directional Neutral | Diversified (6 markets) | Small Size | High Freq / Low WR |
| 3 | 0xa2625bec | $70,773,101 | $40,963.87 | 342,085 | 57.4% | 89,463/252,622 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate |
| 4 | 0x83e026fc | $53,909,683 | $-3,159.12 | 227,818 | 40.4% | 117,998/109,820 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate |
| 5 | 0xe87ab153 | $38,917,339 | $-26,570.58 | 123,793 | 23.7% | 93,596/30,197 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Market Maker (passive) | Directional Neutral | Diversified (6 markets) | Small Size | Low Win Rate |
| 6 | 0x6c626c0e | $31,794,096 | $-2,505.27 | 260,576 | 8.6% | 88,142/172,434 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | High Freq / Low WR |
| 7 | 0xedc1625e | $28,456,228 | $-1,922.15 | 330,822 | 4.6% | 145,642/185,180 | BTC-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD | Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR |
| 8 | 0x29f8c7d2 | $27,702,657 | $-2,152.07 | 249,186 | 4.8% | 102,440/146,746 | BTC-AUSD, MON-AUSD, SOL-AUSD | Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR |
| 9 | 0x9265e6e2 | $23,545,511 | $-1,998.04 | 161,391 | 9.2% | 62,327/99,064 | BTC-AUSD, SOL-AUSD, ZEC-AUSD | Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR |
| 10 | 0x86df6e91 | $34,391,050 | $4,383.96 | 195,644 | 46.2% | 55,994/139,650 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Balanced Maker/Taker | Net Long Bias | Diversified (6 markets) | Small Size | Moderate Win Rate |
| 11 | 0x15862204 | $203,655,745 | $21,070.73 | 907,645 | 57.9% | 382,822/524,823 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate |
| 12 | 0xa65db8bf | $16,717,134 | $-1,449.67 | 128,455 | 9.1% | 50,326/78,129 | BTC-AUSD, SOL-AUSD | Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR |
| 13 | 0xb1470d3f | $18,994,589 | $-242.33 | 130,953 | 45.4% | 26,692/104,261 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Balanced Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate |
| 14 | 0x32390f34 | $15,089,774 | $-1,203.30 | 128,296 | 9.4% | 52,540/75,756 | BTC-AUSD, MON-AUSD, SOL-AUSD | Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR |
| 15 | 0x4ee70e3e | $13,772,367 | $-940.46 | 158,597 | 4.1% | 71,751/86,846 | BTC-AUSD, ETH-AUSD, SOL-AUSD | Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR |
| 16 | 0x1a3f0d8a | $11,429,469 | $-1,015.05 | 89,823 | 9.0% | 36,093/53,730 | BTC-AUSD, SOL-AUSD | Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR |
| 17 | 0x577007f0 | $9,815,050 | $-1,138.05 | 96,067 | 3.6% | 43,856/52,211 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD | Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR |
| 18 | 0xc0734dfc | $9,319,259 | $8,363.52 | 70,769 | 9.3% | 47,783/22,986 | BTC-AUSD, SOL-AUSD | Market Maker (mild) | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR |
| 19 | 0xe183ef47 | $9,523,504 | $14,412.02 | 10,297 | 87.8% | 6,624/3,673 | BTC-AUSD, ETH-AUSD, HYPE-AUSD, SOL-AUSD | Market Maker (mild) | Directional Neutral | Moderate (4 markets) | Small Size | High Win Rate |
| 20 | 0x29122843 | $11,363,985 | $-792.47 | 97,563 | 8.7% | 39,029/58,534 | BTC-AUSD, MON-AUSD, SOL-AUSD | Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR |

---

## Trader 1: `0xf51820eb113e2500d7e71f515ca8e52ce684749c`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $68,118,480.89 |
| Realized PnL (Gross) | $-711.37 |
| Realized PnL (Net of Fees) | $-3,844.80 |
| Funding Net | $-0.193014 |
| Fees Paid | $3,133.43 |
| Total Trades | 283,337 |
| Buys | 141,145 (49.8%) |
| Sells | 142,192 (50.2%) |
| Makers | 142,231 (50.2%) |
| Takers | 141,106 (49.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 52,469 |
| Wins | 5,028 |
| Win Rate | 9.6% |
| Markets | BTC-AUSD, ETH-AUSD, SOL-AUSD |
| Avg Trade Size | 0.005668 |
| Avg Notional | $357.47 |
| Avg Win | $0.001057 |
| Avg Loss | $0.021330 |
| PnL per Trade | $-0.0136 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 20 | $7,149.32 | $-0.36 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 0 seconds |
| Trades per Active Hour | 283337.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $3,133.43 |
| Fee per Trade (full stats) | $0.0111 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 100.0% |
| Avg Maker PnL (sample) | $-0.0213 |
| Avg Taker PnL (sample) | $0.0011 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 23.1% |
| Net Per Trade (after fees, full stats) | $-0.0246 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 100 |
| Received | $0.469618 |
| Paid | $-0.662632 |
| Net | $-0.193014 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | 0.000520 | 63080.00 | 32.80 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $4,808,138.37 | 18758 | 144 | $-46.34 | $216.37 |
| 2026-07-27 | $9,467,621.86 | 38049 | 702 | $-76.76 | $426.14 |
| 2026-07-28 | $7,148,246.42 | 31111 | 583 | $-114.37 | $321.68 |
| 2026-07-29 | $11,165,344.19 | 46358 | 1014 | $-116.82 | $502.45 |
| 2026-07-30 | $7,299,118.91 | 33387 | 666 | $-48.73 | $328.47 |
| 2026-07-31 | $12,384,810.76 | 46936 | 1000 | $-84.71 | $557.33 |
| 2026-08-01 | $5,218,339.28 | 20211 | 169 | $-18.80 | $234.83 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #1
# ============================================
# Address: 0xf51820eb113e2500d7e71f515ca8e52ce684749c
# Strategy: Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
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
  # Maker ratio: 50.2% | Taker ratio: 49.8%
  side:
    buy_prob: 49.8%
    sell_prob: 50.2%
    preferred: BOTH
  size:
    avg_base_qty: 0.005668
    median_base_qty: 0.001700
    min_base_qty: 0.000010
    max_base_qty: 0.034730
    start_qty: 0.001700  # conservative starting size
    max_position: 0.104190  # 3x max observed
    avg_notional: $357.47
  price:
    avg_execution: 63067.44

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0011
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0213
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 3
  risk_reward: 0.05x
  est_max_drawdown: $0.0640

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 283337.0
  min_interval_sec: 1

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 9.6%
  avg_win: $0.0011
  avg_loss: $0.0213
  historical_realized_net: $-3844.80
  historical_realized_gross: $-711.37
  total_fees_paid: $3133.43

notes: |
  Trader #1 — Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
  Maker ratio: 50.2% (maker pays 0.9009 bps/side)
  Taker ratio: 49.8% (taker pays 6.9002 bps/side)
  Win rate: 9.6% (full stats) | Avg win $0.0011 | Avg loss $0.0213
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.001700 BTC
```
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
## Trader 11: `0x1586220499cb1211b03b81d1aec1fc307392375e`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $203,655,744.89 |
| Realized PnL (Gross) | $41,344.53 |
| Realized PnL (Net of Fees) | $21,070.73 |
| Funding Net | $543.705017 |
| Fees Paid | $20,273.80 |
| Total Trades | 907,645 |
| Buys | 442,415 (48.7%) |
| Sells | 465,230 (51.3%) |
| Makers | 382,822 (42.2%) |
| Takers | 524,823 (57.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 4,588 |
| Wins | 2,656 |
| Win Rate | 57.9% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.005992 |
| Avg Notional | $377.67 |
| Avg Win | $0.090106 |
| Avg Loss | $0.067946 |
| PnL per Trade | $0.0232 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 20 | $7,553.50 | $0.54 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [10, 13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 535 seconds |
| Trades per Active Hour | 226911.2 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $20,273.80 |
| Fee per Trade (full stats) | $0.0223 |
| Maker Win Rate (sample) | 60.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $0.0269 |
| Avg Taker PnL (sample) | $0.0000 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $0.0009 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 2100 |
| Received | $12.651865 |
| Paid | $-36.636031 |
| Net | $-23.984166 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | 0.310040 | 63032.73 | 19542.67 |
| ETH-AUSD | -0.103000 | 1906.48 | -196.37 |
| MON-AUSD | -1384449.000000 | 0.02 | -29999.75 |
| SOL-AUSD | 0.146000 | 73.40 | 10.72 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $725,319.07 | 3345 | 34 | $267.44 | $40.26 |
| 2026-07-27 | $2,497,427.01 | 11252 | 117 | $257.98 | $154.33 |
| 2026-07-28 | $1,998,750.93 | 10010 | 162 | $147.63 | $134.61 |
| 2026-07-29 | $1,431,917.94 | 7362 | 211 | $100.57 | $113.36 |
| 2026-07-30 | $739,511.36 | 3746 | 116 | $104.13 | $53.67 |
| 2026-07-31 | $376,068.31 | 1907 | 53 | $38.94 | $31.53 |
| 2026-08-01 | $289,852.83 | 1384 | 3 | $16.78 | $16.24 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #11
# ============================================
# Address: 0x1586220499cb1211b03b81d1aec1fc307392375e
# Strategy: Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate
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
  order_type: taker
  # Maker ratio: 42.2% | Taker ratio: 57.8%
  side:
    buy_prob: 48.7%
    sell_prob: 51.3%
    preferred: BOTH
  size:
    avg_base_qty: 0.005992
    median_base_qty: 0.001815
    min_base_qty: 0.000010
    max_base_qty: 0.050000
    start_qty: 0.001815  # conservative starting size
    max_position: 0.150000  # 3x max observed
    avg_notional: $377.67
  price:
    avg_execution: 63057.44

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0901
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0679
  time_based:
    max_hold_hours: 0.1
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 6
  risk_reward: 1.33x
  est_max_drawdown: $0.2038

timing:
  active_window: 10:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 226911.2
  min_interval_sec: 267

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 57.9%
  avg_win: $0.0901
  avg_loss: $0.0679
  historical_realized_net: $21070.73
  historical_realized_gross: $41344.53
  total_fees_paid: $20273.80

notes: |
  Trader #11 — Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate
  Maker ratio: 42.2% (maker pays 0.9009 bps/side)
  Taker ratio: 57.8% (taker pays 6.9002 bps/side)
  Win rate: 57.9% (full stats) | Avg win $0.0901 | Avg loss $0.0679
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 10:00-13:00 UTC | Start qty: 0.001815 BTC
```
---
## Trader 12: `0xa65db8bf70e92b5cbcb2b9315c9154da0e2c8ccc`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $16,717,134.03 |
| Realized PnL (Gross) | $-697.38 |
| Realized PnL (Net of Fees) | $-1,449.67 |
| Funding Net | $-0.020994 |
| Fees Paid | $752.30 |
| Total Trades | 128,455 |
| Buys | 62,719 (48.8%) |
| Sells | 65,736 (51.2%) |
| Makers | 50,326 (39.2%) |
| Takers | 78,129 (60.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 41,275 |
| Wins | 3,771 |
| Win Rate | 9.1% |
| Markets | BTC-AUSD, SOL-AUSD |
| Avg Trade Size | 0.001915 |
| Avg Notional | $120.78 |
| Avg Win | $0.000000 |
| Avg Loss | $0.006908 |
| PnL per Trade | $-0.0113 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $6,038.87 | $-0.28 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [12, 13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 65 seconds |
| Trades per Active Hour | 64227.5 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $752.30 |
| Fee per Trade (full stats) | $0.0059 |
| Maker Win Rate (sample) | 3.1% |
| Taker Win Rate (sample) | 5.6% |
| Avg Maker PnL (sample) | $-0.0052 |
| Avg Taker PnL (sample) | $-0.0064 |
| Buy Win Rate (sample) | 4.5% |
| Sell Win Rate (sample) | 3.6% |
| Net Per Trade (after fees, full stats) | $-0.0171 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 34 |
| Received | $0.075873 |
| Paid | $-0.096867 |
| Net | $-0.020994 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $453,097.09 | 2682 | 61 | $-7.13 | $20.39 |
| 2026-07-27 | $1,702,272.43 | 9146 | 269 | $-87.20 | $76.60 |
| 2026-07-28 | $2,122,512.68 | 12375 | 250 | $-94.08 | $95.52 |
| 2026-07-29 | $1,054,099.48 | 7895 | 294 | $-50.31 | $47.44 |
| 2026-07-30 | $467,290.45 | 3674 | 162 | $-22.93 | $21.03 |
| 2026-07-31 | $741,771.53 | 5232 | 241 | $-41.96 | $33.39 |
| 2026-08-01 | $195,008.55 | 1413 | 69 | $-4.24 | $8.76 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #12
# ============================================
# Address: 0xa65db8bf70e92b5cbcb2b9315c9154da0e2c8ccc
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
  # Maker ratio: 39.2% | Taker ratio: 60.8%
  side:
    buy_prob: 48.8%
    sell_prob: 51.2%
    preferred: BOTH
  size:
    avg_base_qty: 0.001915
    median_base_qty: 0.001585
    min_base_qty: 0.000020
    max_base_qty: 0.003960
    start_qty: 0.001585  # conservative starting size
    max_position: 0.011880  # 3x max observed
    avg_notional: $120.78
  price:
    avg_execution: 63075.31

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0069
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 2
  risk_reward: 0.00x
  est_max_drawdown: $0.0207

timing:
  active_window: 12:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 64227.5
  min_interval_sec: 33

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 9.1%
  avg_win: $0.0000
  avg_loss: $0.0069
  historical_realized_net: $-1449.67
  historical_realized_gross: $-697.38
  total_fees_paid: $752.30

notes: |
  Trader #12 — Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR
  Maker ratio: 39.2% (maker pays 0.9009 bps/side)
  Taker ratio: 60.8% (taker pays 6.9002 bps/side)
  Win rate: 9.1% (full stats) | Avg win $0.0000 | Avg loss $0.0069
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 12:00-13:00 UTC | Start qty: 0.001585 BTC
```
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
## Trader 14: `0x32390f34529412945e38e225b0ebaf52c3bb762d`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $15,089,774.08 |
| Realized PnL (Gross) | $-524.24 |
| Realized PnL (Net of Fees) | $-1,203.30 |
| Funding Net | $0.023436 |
| Fees Paid | $679.07 |
| Total Trades | 128,296 |
| Buys | 63,170 (49.2%) |
| Sells | 65,126 (50.8%) |
| Makers | 52,540 (41.0%) |
| Takers | 75,756 (59.0%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 48,095 |
| Wins | 4,543 |
| Win Rate | 9.4% |
| Markets | BTC-AUSD, MON-AUSD, SOL-AUSD |
| Avg Trade Size | 0.002376 |
| Avg Notional | $149.89 |
| Avg Win | $0.000000 |
| Avg Loss | $0.011388 |
| PnL per Trade | $-0.0094 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $7,494.50 | $-0.36 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [12, 13] |
| Peak Hour | 12:00 UTC |
| Avg Time Between Trades | 66 seconds |
| Trades per Active Hour | 64148.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $679.07 |
| Fee per Trade (full stats) | $0.0053 |
| Maker Win Rate (sample) | 13.2% |
| Taker Win Rate (sample) | 33.3% |
| Avg Maker PnL (sample) | $-0.0068 |
| Avg Taker PnL (sample) | $-0.0087 |
| Buy Win Rate (sample) | 15.4% |
| Sell Win Rate (sample) | 20.8% |
| Net Per Trade (after fees, full stats) | $-0.0147 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 37 |
| Received | $0.081329 |
| Paid | $-0.057893 |
| Net | $0.023436 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $644,329.04 | 4795 | 140 | $-9.46 | $29.00 |
| 2026-07-27 | $1,420,241.87 | 9769 | 362 | $-56.46 | $63.91 |
| 2026-07-28 | $1,344,662.46 | 9659 | 302 | $-51.80 | $60.52 |
| 2026-07-29 | $872,089.40 | 5874 | 229 | $-30.87 | $39.23 |
| 2026-07-30 | $487,541.56 | 3235 | 149 | $-23.86 | $21.94 |
| 2026-07-31 | $882,195.17 | 5621 | 270 | $-46.43 | $39.71 |
| 2026-08-01 | $220,453.19 | 1471 | 59 | $-5.15 | $9.91 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #14
# ============================================
# Address: 0x32390f34529412945e38e225b0ebaf52c3bb762d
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
  # Maker ratio: 41.0% | Taker ratio: 59.0%
  side:
    buy_prob: 49.2%
    sell_prob: 50.8%
    preferred: BOTH
  size:
    avg_base_qty: 0.002376
    median_base_qty: 0.001950
    min_base_qty: 0.000100
    max_base_qty: 0.004570
    start_qty: 0.001950  # conservative starting size
    max_position: 0.013710  # 3x max observed
    avg_notional: $149.89
  price:
    avg_execution: 63074.15

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0114
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 3
  risk_reward: 0.00x
  est_max_drawdown: $0.0342

timing:
  active_window: 12:00 - 13:00 UTC
  peak_hour: 12:00 UTC
  trades_per_hour: 64148.0
  min_interval_sec: 33

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 9.4%
  avg_win: $0.0000
  avg_loss: $0.0114
  historical_realized_net: $-1203.30
  historical_realized_gross: $-524.24
  total_fees_paid: $679.07

notes: |
  Trader #14 — Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
  Maker ratio: 41.0% (maker pays 0.9009 bps/side)
  Taker ratio: 59.0% (taker pays 6.9002 bps/side)
  Win rate: 9.4% (full stats) | Avg win $0.0000 | Avg loss $0.0114
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 12:00-13:00 UTC | Start qty: 0.001950 BTC
```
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
## Trader 17: `0x577007f03236737667e6f6ab7d68c8cd0f1cf781`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $9,815,050.41 |
| Realized PnL (Gross) | $-516.89 |
| Realized PnL (Net of Fees) | $-1,138.05 |
| Funding Net | $6.928219 |
| Fees Paid | $621.16 |
| Total Trades | 96,067 |
| Buys | 47,270 (49.2%) |
| Sells | 48,797 (50.8%) |
| Makers | 43,856 (45.7%) |
| Takers | 52,211 (54.3%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 40,202 |
| Wins | 1,430 |
| Win Rate | 3.6% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD |
| Avg Trade Size | 0.002243 |
| Avg Notional | $141.44 |
| Avg Win | $0.000100 |
| Avg Loss | $0.011247 |
| PnL per Trade | $-0.0118 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $7,072.22 | $-0.47 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 52 seconds |
| Trades per Active Hour | 96067.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $621.16 |
| Fee per Trade (full stats) | $0.0065 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 13.3% |
| Avg Maker PnL (sample) | $-0.0102 |
| Avg Taker PnL (sample) | $-0.0076 |
| Buy Win Rate (sample) | 8.3% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.0183 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 162 |
| Received | $7.674740 |
| Paid | $-0.746521 |
| Net | $6.928219 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $348,633.73 | 3288 | 48 | $-3.65 | $15.69 |
| 2026-07-27 | $790,747.68 | 7503 | 144 | $-20.99 | $35.59 |
| 2026-07-28 | $807,099.41 | 8084 | 114 | $-23.60 | $42.77 |
| 2026-07-29 | $783,409.01 | 7612 | 108 | $-54.28 | $34.81 |
| 2026-07-30 | $433,236.90 | 4150 | 46 | $-18.20 | $19.49 |
| 2026-07-31 | $535,989.11 | 4632 | 72 | $-28.91 | $24.16 |
| 2026-08-01 | $108,204.15 | 859 | 35 | $-3.07 | $4.88 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #17
# ============================================
# Address: 0x577007f03236737667e6f6ab7d68c8cd0f1cf781
# Strategy: Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR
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
  # Maker ratio: 45.7% | Taker ratio: 54.3%
  side:
    buy_prob: 49.2%
    sell_prob: 50.8%
    preferred: BOTH
  size:
    avg_base_qty: 0.002243
    median_base_qty: 0.002180
    min_base_qty: 0.000110
    max_base_qty: 0.010250
    start_qty: 0.002180  # conservative starting size
    max_position: 0.030750  # 3x max observed
    avg_notional: $141.44
  price:
    avg_execution: 63071.49

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0001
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
  max_concurrent: 5
  risk_reward: 0.01x
  est_max_drawdown: $0.0337

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 96067.0
  min_interval_sec: 26

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 3.6%
  avg_win: $0.0001
  avg_loss: $0.0112
  historical_realized_net: $-1138.05
  historical_realized_gross: $-516.89
  total_fees_paid: $621.16

notes: |
  Trader #17 — Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR
  Maker ratio: 45.7% (maker pays 0.9009 bps/side)
  Taker ratio: 54.3% (taker pays 6.9002 bps/side)
  Win rate: 3.6% (full stats) | Avg win $0.0001 | Avg loss $0.0112
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.002180 BTC
```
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
## Trader 2: `0x884c2351b8bf421c3d5e00b0483aeb77347218bf`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $82,160,615.96 |
| Realized PnL (Gross) | $3,591.26 |
| Realized PnL (Net of Fees) | $-24,751.59 |
| Funding Net | $0.393823 |
| Fees Paid | $28,342.85 |
| Total Trades | 547,031 |
| Buys | 269,798 (49.3%) |
| Sells | 277,233 (50.7%) |
| Makers | 243 (0.0%) |
| Takers | 546,788 (100.0%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 89,560 |
| Wins | 4,561 |
| Win Rate | 5.1% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.008367 |
| Avg Notional | $527.73 |
| Avg Win | $0.033192 |
| Avg Loss | $0.445608 |
| PnL per Trade | $-0.0452 |

### Strategy Classification

**Aggressive Taker (momentum) | Directional Neutral | Diversified (6 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 20 | $10,554.58 | $-3.17 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 5 seconds |
| Trades per Active Hour | 547031.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $28,342.85 |
| Fee per Trade (full stats) | $0.0518 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 100.0% |
| Avg Maker PnL (sample) | $-0.4456 |
| Avg Taker PnL (sample) | $0.0332 |
| Buy Win Rate (sample) | 100.0% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.0971 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 1395 |
| Received | $5.447700 |
| Paid | $-5.053877 |
| Net | $0.393823 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $3,839,445.97 | 14701 | 57 | $186.55 | $1322.29 |
| 2026-07-27 | $8,848,379.13 | 30351 | 86 | $282.48 | $3053.09 |
| 2026-07-28 | $8,928,421.94 | 32399 | 108 | $339.92 | $3079.89 |
| 2026-07-29 | $5,108,167.16 | 19256 | 115 | $149.15 | $1762.32 |
| 2026-07-30 | $1,192,446.96 | 5841 | 74 | $131.52 | $411.38 |
| 2026-07-31 | $3,724,739.02 | 12086 | 90 | $217.86 | $1285.04 |
| 2026-08-01 | $1,060,950.35 | 2971 | 0 | $46.08 | $366.03 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #2
# ============================================
# Address: 0x884c2351b8bf421c3d5e00b0483aeb77347218bf
# Strategy: Aggressive Taker (momentum) | Directional Neutral | Diversified (6 markets) | Small Size | High Freq / Low WR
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
  order_type: taker
  # Maker ratio: 0.0% | Taker ratio: 100.0%
  side:
    buy_prob: 49.3%
    sell_prob: 50.7%
    preferred: BOTH
  size:
    avg_base_qty: 0.008367
    median_base_qty: 0.006030
    min_base_qty: 0.000020
    max_base_qty: 0.042700
    start_qty: 0.006030  # conservative starting size
    max_position: 0.128100  # 3x max observed
    avg_notional: $527.73
  price:
    avg_execution: 63070.86

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0332
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.4456
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 6
  risk_reward: 0.07x
  est_max_drawdown: $1.3368

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 547031.0
  min_interval_sec: 2

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 5.1%
  avg_win: $0.0332
  avg_loss: $0.4456
  historical_realized_net: $-24751.59
  historical_realized_gross: $3591.26
  total_fees_paid: $28342.85

notes: |
  Trader #2 — Aggressive Taker (momentum) | Directional Neutral | Diversified (6 markets) | Small Size | High Freq / Low WR
  Maker ratio: 0.0% (maker pays 0.9009 bps/side)
  Taker ratio: 100.0% (taker pays 6.9002 bps/side)
  Win rate: 5.1% (full stats) | Avg win $0.0332 | Avg loss $0.4456
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.006030 BTC
```
---
## Trader 20: `0x29122843000d16428acfcf49c8de44dbd6134efb`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $11,363,984.74 |
| Realized PnL (Gross) | $-280.14 |
| Realized PnL (Net of Fees) | $-792.47 |
| Funding Net | $0.526532 |
| Fees Paid | $512.33 |
| Total Trades | 97,563 |
| Buys | 48,129 (49.3%) |
| Sells | 49,434 (50.7%) |
| Makers | 39,029 (40.0%) |
| Takers | 58,534 (60.0%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 34,404 |
| Wins | 2,991 |
| Win Rate | 8.7% |
| Markets | BTC-AUSD, MON-AUSD, SOL-AUSD |
| Avg Trade Size | 0.002904 |
| Avg Notional | $183.13 |
| Avg Win | $0.000000 |
| Avg Loss | $0.012319 |
| PnL per Trade | $-0.0081 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $9,156.67 | $-0.46 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 48 seconds |
| Trades per Active Hour | 97563.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $512.33 |
| Fee per Trade (full stats) | $0.0053 |
| Maker Win Rate (sample) | 7.1% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0089 |
| Avg Taker PnL (sample) | $-0.0103 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 13.0% |
| Net Per Trade (after fees, full stats) | $-0.0134 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 21 |
| Received | $0.559060 |
| Paid | $-0.032528 |
| Net | $0.526532 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $167,997.31 | 1376 | 25 | $-1.98 | $7.57 |
| 2026-07-27 | $194,663.56 | 1356 | 28 | $-6.06 | $8.75 |
| 2026-07-28 | $1,166,458.59 | 8479 | 220 | $-40.41 | $52.49 |
| 2026-07-29 | $1,057,903.10 | 7165 | 257 | $-43.61 | $47.61 |
| 2026-07-30 | $615,952.35 | 4239 | 182 | $-30.16 | $27.72 |
| 2026-07-31 | $726,544.91 | 4649 | 228 | $-35.54 | $32.71 |
| 2026-08-01 | $249,997.02 | 1523 | 53 | $-4.64 | $11.24 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #20
# ============================================
# Address: 0x29122843000d16428acfcf49c8de44dbd6134efb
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
  # Maker ratio: 40.0% | Taker ratio: 60.0%
  side:
    buy_prob: 49.3%
    sell_prob: 50.7%
    preferred: BOTH
  size:
    avg_base_qty: 0.002904
    median_base_qty: 0.001950
    min_base_qty: 0.000020
    max_base_qty: 0.006770
    start_qty: 0.001950  # conservative starting size
    max_position: 0.020310  # 3x max observed
    avg_notional: $183.13
  price:
    avg_execution: 63067.46

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0123
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 3
  risk_reward: 0.00x
  est_max_drawdown: $0.0370

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 97563.0
  min_interval_sec: 24

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 8.7%
  avg_win: $0.0000
  avg_loss: $0.0123
  historical_realized_net: $-792.47
  historical_realized_gross: $-280.14
  total_fees_paid: $512.33

notes: |
  Trader #20 — Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
  Maker ratio: 40.0% (maker pays 0.9009 bps/side)
  Taker ratio: 60.0% (taker pays 6.9002 bps/side)
  Win rate: 8.7% (full stats) | Avg win $0.0000 | Avg loss $0.0123
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.001950 BTC
```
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
## Trader 7: `0xedc1625e79873b2a11e2bc61b9994024a663de16`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $28,456,227.78 |
| Realized PnL (Gross) | $-641.26 |
| Realized PnL (Net of Fees) | $-1,922.15 |
| Funding Net | $0.027610 |
| Fees Paid | $1,280.88 |
| Total Trades | 330,822 |
| Buys | 168,284 (50.9%) |
| Sells | 162,538 (49.1%) |
| Makers | 145,642 (44.0%) |
| Takers | 185,180 (56.0%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 142,454 |
| Wins | 6,580 |
| Win Rate | 4.6% |
| Markets | BTC-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.003889 |
| Avg Notional | $245.29 |
| Avg Win | $0.000661 |
| Avg Loss | $0.020888 |
| PnL per Trade | $-0.0058 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $12,264.66 | $-0.60 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 8 seconds |
| Trades per Active Hour | 330822.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $1,280.88 |
| Fee per Trade (full stats) | $0.0039 |
| Maker Win Rate (sample) | 25.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0106 |
| Avg Taker PnL (sample) | $-0.0450 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 40.0% |
| Net Per Trade (after fees, full stats) | $-0.0097 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 88 |
| Received | $0.149809 |
| Paid | $-0.122199 |
| Net | $0.027610 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| HYPE-AUSD | 0.840000 | 59.09 | 49.63 |
| MON-AUSD | 2275.000000 | 0.02 | 49.98 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $1,959,673.42 | 12526 | 52 | $-15.13 | $88.19 |
| 2026-07-27 | $1,883,869.30 | 17637 | 295 | $-36.92 | $84.78 |
| 2026-07-28 | $1,741,753.49 | 16002 | 392 | $-51.21 | $78.38 |
| 2026-07-29 | $1,044,144.00 | 8077 | 171 | $-27.64 | $46.99 |
| 2026-07-30 | $925,561.43 | 12590 | 482 | $-27.79 | $41.65 |
| 2026-07-31 | $1,352,054.79 | 9990 | 330 | $-40.71 | $60.87 |
| 2026-08-01 | $1,752,556.92 | 8995 | 140 | $-24.85 | $78.84 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #7
# ============================================
# Address: 0xedc1625e79873b2a11e2bc61b9994024a663de16
# Strategy: Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR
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
  # Maker ratio: 44.0% | Taker ratio: 56.0%
  side:
    buy_prob: 50.9%
    sell_prob: 49.1%
    preferred: BOTH
  size:
    avg_base_qty: 0.003889
    median_base_qty: 0.001375
    min_base_qty: 0.000010
    max_base_qty: 0.015860
    start_qty: 0.001375  # conservative starting size
    max_position: 0.047580  # 3x max observed
    avg_notional: $245.29
  price:
    avg_execution: 63068.32

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0007
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0209
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 5
  risk_reward: 0.03x
  est_max_drawdown: $0.0627

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 330822.0
  min_interval_sec: 4

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 4.6%
  avg_win: $0.0007
  avg_loss: $0.0209
  historical_realized_net: $-1922.15
  historical_realized_gross: $-641.26
  total_fees_paid: $1280.88

notes: |
  Trader #7 — Hybrid Maker/Taker | Directional Neutral | Diversified (5 markets) | Small Size | High Freq / Low WR
  Maker ratio: 44.0% (maker pays 0.9009 bps/side)
  Taker ratio: 56.0% (taker pays 6.9002 bps/side)
  Win rate: 4.6% (full stats) | Avg win $0.0007 | Avg loss $0.0209
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.001375 BTC
```
---
## Trader 8: `0x29f8c7d2fdceb4e93ed3ca2fb27a16731e9b54b9`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $27,702,657.47 |
| Realized PnL (Gross) | $-884.89 |
| Realized PnL (Net of Fees) | $-2,152.07 |
| Funding Net | $-0.659817 |
| Fees Paid | $1,267.19 |
| Total Trades | 249,186 |
| Buys | 129,422 (51.9%) |
| Sells | 119,764 (48.1%) |
| Makers | 102,440 (41.1%) |
| Takers | 146,746 (58.9%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 85,672 |
| Wins | 4,076 |
| Win Rate | 4.8% |
| Markets | BTC-AUSD, MON-AUSD, SOL-AUSD |
| Avg Trade Size | 0.007282 |
| Avg Notional | $459.31 |
| Avg Win | $0.041835 |
| Avg Loss | $0.049257 |
| PnL per Trade | $-0.0086 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $22,965.53 | $-1.86 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [11, 12, 13] |
| Peak Hour | 11:00 UTC |
| Avg Time Between Trades | 148 seconds |
| Trades per Active Hour | 83062.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $1,267.19 |
| Fee per Trade (full stats) | $0.0051 |
| Maker Win Rate (sample) | 15.4% |
| Taker Win Rate (sample) | 4.2% |
| Avg Maker PnL (sample) | $-0.0250 |
| Avg Taker PnL (sample) | $-0.0504 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 31.2% |
| Net Per Trade (after fees, full stats) | $-0.0137 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 108 |
| Received | $0.334431 |
| Paid | $-0.994248 |
| Net | $-0.659817 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $1,067,871.71 | 6715 | 71 | $-16.94 | $48.06 |
| 2026-07-27 | $3,180,230.99 | 16081 | 245 | $-94.32 | $143.12 |
| 2026-07-28 | $1,991,809.79 | 10950 | 208 | $-114.36 | $91.25 |
| 2026-07-29 | $17,913.38 | 161 | 5 | $-0.69 | $0.81 |
| 2026-07-30 | $1,019,551.42 | 6167 | 137 | $-43.97 | $45.88 |
| 2026-07-31 | $1,201,982.87 | 6785 | 196 | $-48.33 | $54.11 |
| 2026-08-01 | $997,691.10 | 4017 | 73 | $-31.23 | $44.87 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #8
# ============================================
# Address: 0x29f8c7d2fdceb4e93ed3ca2fb27a16731e9b54b9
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
  # Maker ratio: 41.1% | Taker ratio: 58.9%
  side:
    buy_prob: 51.9%
    sell_prob: 48.1%
    preferred: BOTH
  size:
    avg_base_qty: 0.007282
    median_base_qty: 0.005150
    min_base_qty: 0.000010
    max_base_qty: 0.023790
    start_qty: 0.005150  # conservative starting size
    max_position: 0.071370  # 3x max observed
    avg_notional: $459.31
  price:
    avg_execution: 63068.91

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0418
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0493
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 3
  risk_reward: 0.85x
  est_max_drawdown: $0.1478

timing:
  active_window: 11:00 - 13:00 UTC
  peak_hour: 11:00 UTC
  trades_per_hour: 83062.0
  min_interval_sec: 74

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 4.8%
  avg_win: $0.0418
  avg_loss: $0.0493
  historical_realized_net: $-2152.07
  historical_realized_gross: $-884.89
  total_fees_paid: $1267.19

notes: |
  Trader #8 — Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
  Maker ratio: 41.1% (maker pays 0.9009 bps/side)
  Taker ratio: 58.9% (taker pays 6.9002 bps/side)
  Win rate: 4.8% (full stats) | Avg win $0.0418 | Avg loss $0.0493
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 11:00-13:00 UTC | Start qty: 0.005150 BTC
```
---
## Trader 9: `0x9265e6e275dfc5f602364799f1ca4adb46987b14`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $23,545,511.28 |
| Realized PnL (Gross) | $-938.28 |
| Realized PnL (Net of Fees) | $-1,998.04 |
| Funding Net | $-0.036063 |
| Fees Paid | $1,059.76 |
| Total Trades | 161,391 |
| Buys | 78,202 (48.5%) |
| Sells | 83,189 (51.5%) |
| Makers | 62,327 (38.6%) |
| Takers | 99,064 (61.4%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 44,270 |
| Wins | 4,067 |
| Win Rate | 9.2% |
| Markets | BTC-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.003298 |
| Avg Notional | $208.01 |
| Avg Win | $0.000000 |
| Avg Loss | $0.011623 |
| PnL per Trade | $-0.0124 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $10,400.37 | $-0.45 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 45 seconds |
| Trades per Active Hour | 161391.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $1,059.76 |
| Fee per Trade (full stats) | $0.0066 |
| Maker Win Rate (sample) | 8.8% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0094 |
| Avg Taker PnL (sample) | $-0.0084 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 13.0% |
| Net Per Trade (after fees, full stats) | $-0.0189 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 37 |
| Received | $0.090462 |
| Paid | $-0.126525 |
| Net | $-0.036063 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $1,133,089.84 | 6482 | 153 | $-17.76 | $50.99 |
| 2026-07-27 | $2,463,071.69 | 12867 | 325 | $-114.63 | $110.84 |
| 2026-07-28 | $777,066.14 | 4041 | 94 | $-38.36 | $34.97 |
| 2026-07-29 | $2,024,656.66 | 10566 | 297 | $-91.76 | $91.11 |
| 2026-07-30 | $1,233,228.40 | 6516 | 220 | $-62.51 | $55.50 |
| 2026-07-31 | $1,530,930.73 | 7391 | 243 | $-89.54 | $68.92 |
| 2026-08-01 | $390,032.48 | 1912 | 64 | $-9.49 | $17.53 |

### Bot-Configurable Strategy Parameters

```yaml
# ============================================
# BOT CONFIGURATION: Trader #9
# ============================================
# Address: 0x9265e6e275dfc5f602364799f1ca4adb46987b14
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
  # Maker ratio: 38.6% | Taker ratio: 61.4%
  side:
    buy_prob: 48.5%
    sell_prob: 51.5%
    preferred: BOTH
  size:
    avg_base_qty: 0.003298
    median_base_qty: 0.002075
    min_base_qty: 0.000020
    max_base_qty: 0.008320
    start_qty: 0.002075  # conservative starting size
    max_position: 0.024960  # 3x max observed
    avg_notional: $208.01
  price:
    avg_execution: 63069.83

exit:
  take_profit:
    enabled: true
    target_pct: 0.00%
    absolute: $0.0000
  stop_loss:
    enabled: true
    max_loss_pct: 0.00%
    max_loss_abs: $0.0116
  time_based:
    max_hold_hours: 0.0
    no_fill_timeout_min: 30

risk:
  max_position_pct: 5.0
  max_daily_loss_pct: 2.0
  max_concurrent: 3
  risk_reward: 0.00x
  est_max_drawdown: $0.0349

timing:
  active_window: 13:00 - 13:00 UTC
  peak_hour: 13:00 UTC
  trades_per_hour: 161391.0
  min_interval_sec: 23

fees:
  maker_fee_bps: 0.9009
  taker_fee_bps: 6.9002
  maker_fee_pct: 0.000090
  taker_fee_pct: 0.000690
  # Example: $10,000 notional as taker = $6.9002 per trade

performance:
  target_win_rate: 9.2%
  avg_win: $0.0000
  avg_loss: $0.0116
  historical_realized_net: $-1998.04
  historical_realized_gross: $-938.28
  total_fees_paid: $1059.76

notes: |
  Trader #9 — Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR
  Maker ratio: 38.6% (maker pays 0.9009 bps/side)
  Taker ratio: 61.4% (taker pays 6.9002 bps/side)
  Win rate: 9.2% (full stats) | Avg win $0.0000 | Avg loss $0.0116
  Fee (open only): 0.9009 bps (maker) or 6.9002 bps (taker)
  Bot must pay fees on entry (open) only, zero on exit (close)
  Active window: 13:00-13:00 UTC | Start qty: 0.002075 BTC
```
---
