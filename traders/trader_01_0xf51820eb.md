# Trader 1 — PERPL Strategy Analysis

**Address:** `0xf51820eb113e2500d7e71f515ca8e52ce684749c`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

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
