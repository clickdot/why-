# Trader 18 — PERPL Strategy Analysis

**Address:** `0xc0734dfc7f6f6cfdec1d51669e85832615e6769c`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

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
