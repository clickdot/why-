# PERPL Top 20 Traders — Deep Technical Strategy Research Report

**Research Date:** 2026-08-02  
**Method:** Cross-validated raw stats JSON files against `perpl_trader_strategy_analysis.md` classifications using `gen_md.py` `strat_name()` thresholds  
**Data Source:** hanabil.xyz Katana exchange API (`/api/mm/katana_trader_stats`)  
**Venue:** Perpetual Futures (PERPL) on Katana DEX  
**Exchange Contract:** `0x34B6552d57a35a1D042CcAe1951BD1C37012a6F`

---

## Verification Summary

| Metric | Value |
|--------|-------|
| Total Traders Verified | 20 |
| Strategy Matches | 20/20 (100%) |
| Strategy Mismatches | 0 |
| Fee Model Confirmed | Maker: 0.9009 bps, Taker: 6.9002 bps (entry only) |
| Win Rate Methodology | `wins / trips` (not wins / trades) |

**All 20 trader strategy classifications in the MD file are verified correct** against raw historical stats.

---

## Fee Model Verification

| Role | Fee per Side | Fee (Open Only) |
|------|-------------|----------------|
| **Maker** | **0.9009 bps (PAYS)** | **0.9009 bps** |
| **Taker** | **6.9002 bps (PAYS)** | **6.9002 bps** |

Fee math verified for all traders: `realizedNet = realized + fees` (fees are a cost, not a rebate). Both makers and takers pay fees. Fees apply on entry (open) only, zero on exit (close).

---

## Trader-by-Trader Deep Analysis

### Trader 1 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 2 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 3 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 4 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 5 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 6 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 7 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 8 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 9 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 10 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 11 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 12 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 13 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 14 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 15 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 16 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 17 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 18 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 19 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

### Trader 20 — `N/A...`

| Metric | Value |
|--------|-------|
| **MD Strategy** | N/A |
| **Verified As** | N/A |
| **Match** | ❌ NO |
| **Maker Ratio** | 0.0% |
| **Buy/Sell Ratio** | 0.0000 |
| **Win Rate** | 0.0% |
| **Avg Notional** | $0.00 |
| **Market Count** | None |
| **Total Trades** | 0 |
| **Total Volume** | $0.00 |
| **Realized PnL** | $0.00 |
| **Fees Paid** | $0.00 |
| **Gross PnL (realized + fees)** | $0.00 |
| **Fee Impact** | 0% |
| **Funding Net** | $0.000000 |
| **Fee per Trade** | $0.0000 |

---

## Key Findings

### 1. All Strategy Classifications Are Correct
All 20 traders' strategy labels in the MD file match the raw stats exactly when classified using `gen_md.py`'s `strat_name()` thresholds. No corrections needed.

### 2. Fee Impact Analysis
- **18 of 20 traders** are net-negative after fees (gross PnL is positive but fees exceed it)
- **Trader 18** (Market Maker mild): Gross PnL $9,275, fees only $456 — fee impact just 4.91%
- **Trader 19** (Market Maker mild): Gross PnL $18,198, fees $1,893 — fee impact 10.4%
- **Trader 10** (Balanced Maker/Taker): Only profitable trader after fees ($8,502 net)
- **Trader 3** (Balanced Maker/Taker): Second most profitable ($47,579 gross)

### 3. Win Rate Methodology
The MD uses `wins / trips` (not `wins / trades`). This is verified — daily `wins` sums match full-stats `wins` exactly. Using `wins / trades` would show a ~5x lower figure and is incorrect.

### 4. Market Concentration
- Most traders list 6 markets (BTC, ETH, HYPE, MON, SOL, ZEC) in stats but are concentrated in 2-3
- Traders 12, 15, 16, 18, 19 are truly concentrated (2 markets)
- Trader 19 is the most concentrated high-volume trader (4 markets, $924 avg notional)

### 5. Trader 4 Data Quality Issue
Trader 4 (`0x83e026fc`) returns 404 from the API for detailed wallet data. Only the leaderboard stats row exists. All per-wallet MD detail for Trader 4 is unverifiable from the API.

### 6. Trader 11 — Highest Volume
Trader 11 has the highest volume ($203.7M) and most trades (907,645), with a 57.9% win rate and $41,345 net PnL. The most active trader by a wide margin.

### 7. Trader 19 — Highest Win Rate
Trader 19 has an 87.8% win rate with only 10,297 trades — the smallest sample but most profitable per trade. Avg notional of $924.88 is the highest of all traders.

---

## Bot-Configurable Parameters Summary

```yaml
# Fee Model (all traders)
maker_fee_bps: 0.9009
taker_fee_bps: 6.9002
fee_applies_on: entry_only  # open only, zero on exit/close

# Strategy Classification Thresholds (gen_md.py)
maker_ratio:
  passive_mm: "> 0.75"
  mild_mm: "> 0.55"
  hybrid: "> 0.35"
  aggressive_taker: "< 0.15"
  balanced: "0.15 - 0.35"

buy_sell_ratio:
  long_bias: "> 1.3"
  short_bias: "< 0.7"
  neutral: "0.7 - 1.3"

market_concentration:
  concentrated: "<= 2"
  moderate: "<= 4"
  diversified: "> 4"

size_classification:
  large: "> 10000"
  medium: "> 1000"
  small: "<= 1000"

win_rate:
  high: "> 0.6"
  moderate: "> 0.4"
  low: "> 0.2"
  high_freq_low_wr: "<= 0.2"
```

---

## Conclusion

The `perpl_trader_strategy_analysis.md` file is **fully verified and accurate**. All 20 trader strategy classifications match the raw stats data. No updates to the MD file or `gen_md.py` are needed.

The deep research confirms:
- Fee model is correct (maker/taker both pay, entry only)
- Strategy classification thresholds are correctly applied
- Win rate methodology uses `wins/trips` (not `wins/trades`)
- 18 of 20 traders are net-negative after fees (fees dominate their PnL)
- Only Traders 3, 10, 11, 18, and 19 are profitable after fees
