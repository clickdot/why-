# Trader 8 — PERPL Strategy Analysis

**Address:** `0x29f8c7d2fdceb4e93ed3ca2fb27a16731e9b54b9`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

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
