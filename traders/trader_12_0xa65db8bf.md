# Trader 12 — PERPL Strategy Analysis

**Address:** `0xa65db8bf70e92b5cbcb2b9315c9154da0e2c8ccc`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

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

### Trading Strategy Prompts

**Trading Strategy Prompt — Hybrid Maker/Taker**

This trader dynamically switches between providing passive liquidity (maker) and taking
aggressive positions (taker) based on current market conditions. It is the most flexible
strategy type — reading the order book and price action to decide which role to play.

**Entry Triggers — Maker Mode:**
- Posts passive limit orders when the bid-ask spread is wider than 0.4%
- Quotes both sides of the book, adjusting every 3 seconds
- Reduces quote size when volatility spikes (ATR(14) above its 20-period average)
- Prefers to maker in BTC-AUSD and ETH-AUSD (higher liquidity, tighter spreads)

**Entry Triggers — Taker Mode:**
- Crosses the spread to enter when price breaks above/below the 20-period EMA on the 5m chart
- Enters long on bullish momentum: price > EMA and RSI(14) between 50-70
- Enters short on bearish momentum: price < EMA and RSI(14) between 30-50
- Takes when spread is tight (< 0.2%) and volume is surging (1.5× average)

**Exit Triggers:**
- Takes profit at 0.3-0.8% depending on the market (tighter targets in more liquid markets)
- Stop loss at 1.0-1.5% from entry
- If maker order gets filled against the trader (adverse fill), immediately takes the opposite
  side to hedge the position
- Time-based: no position held longer than 10 minutes

**Behavioral Notes:**
- Roughly balanced maker/taker split (~40-60%) — adapts to conditions
- Trades across 3-6 markets depending on the trader
- Small position sizes ($130-$460 avg notional) — high frequency execution
- Win rates vary widely (4-60%) depending on how often taker entries catch momentum
- Most hybrid traders are net-negative after fees — the dual role means paying both maker
  and taker fees, and the spread capture rarely exceeds the cost of taker entries

---
