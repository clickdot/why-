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
