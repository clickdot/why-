# Trader 5 — PERPL Strategy Analysis

**Address:** `0xe87ab15356b2eb2773f43eff75cdcb1b0adc61ee`  
**Source:** hanabil.xyz PERPL volume leaderboard  
**Analysis Date:** 2026-08-01  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Trader 5: `0xe87ab15356b2eb2773f43eff75cdcb1b0adc61ee`

### Key Metrics

| Metric | Value |
|--------|-------|
| Volume | $38,917,338.71 |
| Realized PnL (Gross) | $-19,622.24 |
| Realized PnL (Net of Fees) | $-26,570.58 |
| Funding Net | $-245.940910 |
| Fees Paid | $6,948.34 |
| Total Trades | 123,793 |
| Buys | 66,543 (53.8%) |
| Sells | 57,250 (46.2%) |
| Makers | 93,596 (75.6%) |
| Takers | 30,197 (24.4%) |
| Maker Fee Rate | 0.9009 bps (maker PAYS per side) |
| Taker Fee Rate | 6.9002 bps (taker PAYS per side) |
| Fee (Open) | 0.9009 bps |
| Total Trips | 1,910 |
| Wins | 453 |
| Win Rate | 23.7% |
| Markets | BTC-AUSD, ETH-AUSD, HYPE-AUSD, MON-AUSD, SOL-AUSD, ZEC-AUSD |
| Avg Trade Size | 0.011567 |
| Avg Notional | $728.57 |
| Avg Win | $0.000000 |
| Avg Loss | $1.367109 |
| PnL per Trade | $-0.2146 |

### Strategy Classification

**Market Maker (passive) | Directional Neutral | Diversified (6 markets) | Small Size | Low Win Rate**

### Market Breakdown

| Market | Trades | Volume | PnL |
|--------|--------|--------|-----|
| BTC-AUSD | 20 | $14,571.40 | $-27.34 |

### Timing Pattern

| Metric | Value |
|--------|-------|
| Active Hours (UTC) | [23] |
| Peak Hour | 23:00 UTC |
| Avg Time Between Trades | 0 seconds |
| Trades per Active Hour | 123793.0 |

### Fee Impact Analysis

| Metric | Value |
|--------|-------|
| Total Fees Paid (full stats) | $6,948.34 |
| Fee per Trade (full stats) | $0.0561 |
| Maker Win Rate (sample) | 0.0% |
| Taker Win Rate (sample) | 0.0% |
| Avg Maker PnL (sample) | $-1.3671 |
| Avg Taker PnL (sample) | $0.0000 |
| Buy Win Rate (sample) | 0.0% |
| Sell Win Rate (sample) | 0.0% |
| Net Per Trade (after fees, full stats) | $-0.2708 |

### Funding

| Metric | Value |
|--------|-------|
| Total Rounds | 6606 |
| Received | $235.543718 |
| Paid | $-481.484628 |
| Net | $-245.940910 |

### Current Positions

| Market | Base | Avg Cost | Notional |
|--------|------|----------|----------|
| BTC-AUSD | 0.245600 | 63107.86 | 15499.29 |
| SOL-AUSD | 182.403000 | 73.18 | 13347.58 |

### Recent Daily Performance

| Date | Volume | Trades | Wins | Realized PnL | Fees |
|------|--------|--------|------|-------------|------|
| 2026-07-26 | $1,766,269.33 | 1690 | 8 | $1526.64 | $522.02 |
| 2026-07-27 | $2,525,042.88 | 4764 | 13 | $-2810.58 | $629.66 |
| 2026-07-28 | $2,011,671.92 | 7707 | 26 | $-2233.74 | $144.16 |
| 2026-07-29 | $1,239,845.98 | 5257 | 38 | $-402.63 | $55.51 |
| 2026-07-30 | $2,946,699.33 | 14128 | 44 | $-1520.15 | $135.13 |
| 2026-07-31 | $3,443,855.67 | 12250 | 67 | $-1345.55 | $309.17 |
| 2026-08-01 | $191,956.82 | 173 | 0 | $-878.58 | $0.00 |

### Trading Strategy Prompts

**Trading Strategy Prompt — Market Maker (Passive)**

This trader passively provides liquidity to the order book, earning the spread
between bid and ask. It does not chase price — it sets quotes and waits for
counterparties to fill them.

**Entry Triggers:**
- Posts limit orders on both sides of the book when the bid-ask spread exceeds 0.5%
- Adjusts quotes every 2 seconds to stay competitive with the best bid/ask
- Reduces quote size when spread tightens below 0.2% (thin margins not worth the risk)
- Increases quote size when spread widens above 1.0% (more edge to capture)
- Does NOT enter as a taker — avoids crossing the spread entirely

**Exit Triggers:**
- Cancels and replaces quotes continuously — no "holding" positions in the traditional sense
- If a filled position moves against the trader by more than 0.3%, the next quote is adjusted
  to net out the loss (hedging via offsetting quote)
- If spread collapses to near zero, stops quoting entirely and waits for wider spreads
- Time-based: rotates which markets to quote every 30 minutes to manage inventory risk

**Behavioral Notes:**
- 75.6% maker ratio — overwhelmingly passive
- Trades across 6 markets simultaneously
- Larger position sizes (~$729 avg notional) than takers — each fill is more meaningful
- Low win rate (23.7%) reflects that makers pay the spread cost and many fills result in small losses
- Win rate is secondary to spread capture — profitability depends on fee rebates and fill rate
- Currently net-negative after fees — the 0.9009 bps maker fee on every fill erodes thin margins

---
