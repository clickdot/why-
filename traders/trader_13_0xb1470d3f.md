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
