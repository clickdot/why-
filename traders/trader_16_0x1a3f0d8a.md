# Trader 16 — PERPL Strategy Analysis

**Address:** `0x1a3f0d8ae3fffdcd3a72d1fec651b98305ee11db`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 16: `0x1a3f0d8ae3fffdcd3a72d1fec651b98305ee11db`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $11,429,468.86 |
| Realized PnL (Gross) | $-500.71 |
| Realized PnL (Net of Fees) | $-1,015.05 |
| Funding Net | $0.025396 |
| Fees Paid | $514.34 |
| Total Trades | 89,823 |
| Buys | 44,060 (49.1%) |
| Sells | 45,763 (50.9%) |
| Makers | 36,093 (40.2%) |
| Takers | 53,730 (59.8%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 33,501 |
| Wins | 3,000 |
| Win Rate | 9.0% |
| Markets | BTC-AUSD, SOL-AUSD |
| Avg Trade Size | 0.002182 |
| Avg Notional | $137.61 |
| Avg Win | $0.000000 |
| Avg Loss | $0.009214 |
| PnL per Trade | $-0.0113 |

### Strategy Classification

**Hybrid Maker/Taker | Directional Neutral | Concentrated (2 markets) | Small Size | High Freq / Low WR**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 50 | $6,880.38 | $-0.31 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [12, 13] |
| Peak Hour | 13:00 UTC |
| Avg Time Between Trades | 83 seconds |
| Trades per Active Hour | 44911.5 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $514.34 |
| Fee per Trade (full stats) | $0.0057 |
| Maker Win Rate (sample) | 11.4% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-0.0060 |
| Avg Taker PnL (sample) | $-0.0084 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 20.8% |
| Net Per Trade (after fees, full stats) | $-0.0170 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 35 |
| Received | $0.085467 |
| Paid | $-0.060071 |
| Net | $0.025396 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $639,613.55 | 4582 | 143 | $-9.27 | $28.78 |
| 2026-07-27 | $1,373,462.15 | 9928 | 303 | $-56.18 | $61.81 |
| 2026-07-28 | $1,325,885.04 | 9884 | 295 | $-52.74 | $59.68 |
| 2026-07-29 | $1,282,248.22 | 8949 | 333 | $-61.80 | $57.69 |
| 2026-07-30 | $694,029.63 | 4969 | 197 | $-35.36 | $31.23 |
| 2026-07-31 | $823,311.97 | 5381 | 268 | $-46.11 | $37.05 |
| 2026-08-01 | $205,748.13 | 1435 | 59 | $-4.67 | $9.26 |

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
