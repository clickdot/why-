# Trader 6 — PERPL Strategy Analysis

**Address:** `0x6c626c0ef6dc5e827edc9973284593b6ff154455`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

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
