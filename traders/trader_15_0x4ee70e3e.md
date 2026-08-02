# Trader 15 — PERPL Strategy Analysis

**Address:** `0x4ee70e3e567009cbfb695625bfaf6ce186407336`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 15: `0x4ee70e3e567009cbfb695625bfaf6ce186407336`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $13,772,367.02 |
| Realized PnL (Gross) | $-320.67 |
| Realized PnL (Net of Fees) | $-940.46 |
| Funding Net | $-0.060554 |
| Fees Paid | $619.79 |
| Total Trades | 158,597 |
| Buys | 81,832 (51.6%) |
| Sells | 76,765 (48.4%) |
| Makers | 71,751 (45.2%) |
| Takers | 86,846 (54.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 67,399 |
| Wins | 2,732 |
| Win Rate | 4.1% |
| Markets | BTC-AUSD, ETH-AUSD, SOL-AUSD |
| Avg Trade Size | 0.003068 |
| Avg Notional | $193.52 |
| Avg Win | $0.004549 |
| Avg Loss | $0.020320 |
| PnL per Trade | $-0.0059 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Moderate (3 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $9,676.23 | $-0.72 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [11, 12] |
| Peak Hour | 11:00 UTC |
| Avg Time Between Trades | 80 seconds |
| Trades per Active Hour | 79298.5 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $619.79 |
| Fee per Trade (full stats) | $0.0039 |
| Maker Win Rate (sample) | 16.7% |
| Taker Win Rate (sample) | 15.9% |
| Avg Maker PnL (sample) | $-0.0204 |
| Avg Taker PnL (sample) | $-0.0135 |
| Buy Win Rate (sample) | 38.1% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.0098 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 53 |
| Received | $0.067322 |
| Paid | $-0.127876 |
| Net | $-0.060554 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-25 | $2,501,011.28 | 25800 | 234 | $-23.32 | $112.55 |
| 2026-07-26 | $1,536,574.17 | 14955 | 191 | $-17.21 | $69.16 |
| 2026-07-27 | $940,719.26 | 10108 | 285 | $-31.54 | $42.33 |
| 2026-07-28 | $887,511.30 | 9653 | 336 | $-37.32 | $39.94 |
| 2026-07-30 | $100.75 | 1 | 1 | $1.05 | $0.00 |
| 2026-07-31 | $613,485.59 | 4200 | 151 | $-27.83 | $27.62 |
| 2026-08-01 | $255,445.41 | 1968 | 62 | $-5.19 | $11.49 |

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
