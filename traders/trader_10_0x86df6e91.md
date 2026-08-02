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

### Trading Strategy Prompts

**Trading Strategy Prompt — Balanced Maker/Taker**

This trader maintains a roughly balanced ratio of maker and taker orders. It provides
liquidity when the market is calm and takes liquidity when opportunities arise. The
strategy is conditionally directional — it has a bias but is not aggressively trending.

**Entry Triggers:**
- In calm markets (ATR(14) below its 50-period MA): acts as maker, posting limit orders
  on both sides, capturing the spread
- In trending markets (ATR(14) above its 50-period MA): switches to taker, entering
  in the direction of the trend
- Long bias: enters long when price is above the 50-period SMA on the 15m chart
- Short bias: enters short when price is below the 50-period SMA on the 15m chart
- Confirms entries with volume: only takes when 5m volume > 1.2× the 1-hour average

**Exit Triggers:**
- Takes profit at 0.5-1.0% gain from entry
- Stop loss at 0.8-1.2% from entry
- If the trend reverses (price crosses back across the 50-period SMA), exits immediately
- If maker orders sit unfilled for > 30 seconds, cancels and re-posts or switches to taker

**Behavioral Notes:**
- Maker ratio varies from 20-40% — more taker than maker, but not exclusively
- Diversified across 6 markets — spreads risk across BTC, ETH, HYPE, MON, SOL, ZEC
- Small size ($200-$500 avg notional) — high turnover
- Moderate win rates (45-57%) — the balanced approach catches more winners than losers
- Net PnL is negative for most balanced traders — taker fees on trend entries accumulate
- Trader 10 (Net Long Bias) has a directional lean that slightly improves its PnL

---
