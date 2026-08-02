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

### Trading Strategy Prompts

**Trading Strategy Prompt — Market Maker (Mild)**

This trader primarily provides passive liquidity but occasionally takes when the spread
is unfavorable or when a quick fill is needed. It is a hybrid of passive making and
opportunistic taking.

**Entry Triggers:**
- Primary mode: posts passive limit orders when spread > 0.3%
- Switches to taker mode when spread < 0.1% and a fill is needed quickly
- Enters long when price dips below the VWAP (volume-weighted average price) of the last hour
- Enters short when price rises above the VWAP of the last hour
- Scales into positions gradually — starts with 50% of target size, adds more on favorable moves

**Exit Triggers:**
- Takes profit at 0.5% gain from entry (tight targets for small-size scalping)
- Stop loss at 0.3% from entry
- If inventory builds up (net long or short > 2× avg position), reduces by taking opposite side
- Rotates between BTC-AUSD and SOL-AUSD — concentrated in 2 markets

**Behavioral Notes:**
- 67.5% maker ratio — mostly passive but willing to take when needed
- Concentrated in 2 markets (BTC-AUSD, SOL-AUSD) — focused, not diversified
- High frequency — many small trades, low avg notional ($175)
- High win rate (9.3%) is misleading — most trades are tiny spread captures
- Net PnL slightly positive ($8,363) — one of the few profitable strategies in the group
- The mild maker approach works here because concentrated markets have wider spreads to capture

---
