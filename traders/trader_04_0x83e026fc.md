# Trader 4 — PERPL Strategy Analysis

**Address:** `0x83e026fcca5042899ec5b70eb0d8de9083609219`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 4: `0x83e026fcca5042899ec5b70eb0d8de9083609219`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $53,909,683.02 |
| Realized PnL (Gross) | $4,101.82 |
| Realized PnL (Net of Fees) | $-3,159.12 |
| Funding Net | $0.047830 |
| Fees Paid | $7,260.93 |
| Total Trades | 227,818 |
| Buys | 116,436 (51.1%) |
| Sells | 111,382 (48.9%) |
| Makers | 117,998 (51.8%) |
| Takers | 109,820 (48.2%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 17,014 |
| Wins | 6,881 |
| Win Rate | 40.4% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.000000 |
| Avg Notional | $0.00 |
| Avg Win | $0.000000 |
| Avg Loss | $0.000000 |
| PnL per Trade | $-0.0139 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Diversified (6 markets) | Small Size | Moderate Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|


### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [] |
| Peak Hour | 0:00 UTC |
| Avg Time Between Trades | 0 seconds |
| Trades per Active Hour | 9492.4 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $7,260.93 |
| Fee per Trade (full stats) | $0.0319 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $0.0000 |
| Avg Taker PnL (sample) | $0.0000 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.0457 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 0 |
| Received | $0.000000 |
| Paid | $0.000000 |
| Net | $0.000000 |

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
