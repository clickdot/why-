# Trader 7 — PERPL Strategy Analysis

**Address:** `0xedc1625e79873b2a11e2bc61b9994024a663de16`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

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
