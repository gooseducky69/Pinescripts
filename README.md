# Pinescripts

TradingView Pine Script indicators and strategies.

## Key H/L Levels — `key-hl-levels.pine`

Plots the high and low of three periods (built for NQ / ES futures, works on any symbol):

| Level | Period (New York time) | Default colour |
|---|---|---|
| ONH / ONL | Overnight, 18:00 – 09:30 | Yellow / Blue |
| PDH / PDL | Previous day, 09:30 – 18:00 | Orange / Light blue |
| PWH / PWL | Previous week | Red / Green |

Highs use warm colours and lows use cool colours. Lines are solid and 2 px wide by default. You can change the colour, line type (solid, dashed or dotted) and width of each line in the settings. You can also change the session times, turn labels on or off, and turn each period on or off.

**To install:** in TradingView, open the Pine Editor, paste in the contents of `key-hl-levels.pine`, then click **Add to chart**. Use an intraday timeframe (1m–30m works best), because the session levels need intraday bars.

---

## Key H/L Level strategies for NQ and ES (`strategies/`)

> **Looking for more trades?** The [high-frequency combos](#high-frequency-combos-last-5-years-strategieshigh_frequency) trade 4-6 times a week on the last 5 years of data. They are further down.

Ten TradingView **strategies** built on the Key H/L Levels: overnight high/low (ONH/ONL), previous day high/low (PDH/PDL) and previous week high/low (PWH/PWL).
They were researched on 10 years of 5-minute NQ and ES futures data (April 2016 to April 2026).
Every one made money and has a profit factor of at least 1.5 after commission and slippage. Candidates that failed that bar, or failed the robustness checks below, were thrown away.

Each strategy has a **small results table** in the top-right corner of the chart, sized for a phone: W/L record, win %, max drawdown, trades per day (TPD), net points and net $. The full stats are in the tables below and in `results/`.
**Every working part is an input**: setup type, which levels, direction, entry window, flatten time, days of week, sweep depth, buffers, limit offset and expiry, stop type and size, target type and R, breakeven, trailing, max bars, trend / VWAP / confluence filters and the volatility filter.

### Comparison

![comparison](results/comparison.png)

| # | Strategy | Trades | Win % | PF | PF 2016-21 / 2022-26 | Net P&L | Avg trade | Max DD from peak | Max DD below $0 | Net / DD | Losing years | Tier |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NQ-1 | [NQ ONL Dip-Buy](strategies/NQ_01_ONL_DipBuy_Fade.pine) | 108 (11/yr) | 37% | **3.98** | 3.62 / 4.15 | $56,735 | $525 | -$2,900 | -$445 | 19.6 | 1/11 | A |
| NQ-2 | [NQ PDH Sweep & Reclaim Short](strategies/NQ_02_PDH_Sweep_Short.pine) | 71 (7/yr) | 51% | **3.12** | 2.27 / 3.47 | $29,385 | $414 | -$3,705 | -$985 | 7.9 | 3/11 | A |
| NQ-3 | [NQ Afternoon Breakdown Retest Short](strategies/NQ_03_PM_Breakdown_Retest_Short.pine) | 95 (10/yr) | 45% | **2.48** | 2.76 / 2.38 | $51,025 | $537 | -$4,050 | -$1,080 | 12.6 | 1/10 | A |
| NQ-4 | [NQ Afternoon PDH/PWH Breakout Long](strategies/NQ_04_PM_Breakout_Long.pine) | 86 (9/yr) | 57% | **3.38** | 2.32 / 4.08 | $45,770 | $532 | -$2,860 | -$715 | 16.0 | 3/11 | A |
| NQ-5 | [NQ London-Session PDH/PDL Breakout](strategies/NQ_05_London_PD_Breakout.pine) | 95 (10/yr) | 64% | **2.87** | 3.84 / 2.44 | $31,895 | $336 | -$4,135 | -$585 | 7.7 | 3/11 | A |
| NQ-6 | [NQ Late-Day Confluence Breakout](strategies/NQ_06_LateDay_Confluence_Breakout.pine) | 58 (6/yr) | 59% | **3.18** | 4.10 / 2.72 | $26,735 | $461 | -$2,975 | -$615 | 9.0 | 3/11 | B |
| ES-1 | [ES Overnight H/L Sweep & Reclaim](strategies/ES_01_ON_Sweep_Reclaim.pine) | 70 (8/yr) | 77% | **2.92** | 3.35 / 2.74 | $14,162 | $202 | -$2,218 | -$818 | 6.4 | 1/10 | A |
| ES-2 | [ES ONL Dip-Buy to ONH](strategies/ES_02_ONL_DipBuy_Fade.pine) | 60 (6/yr) | 42% | **2.15** | 2.03 / 2.23 | $24,600 | $410 | -$3,600 | -$925 | 6.8 | 3/11 | B |
| ES-3 | [ES ONL Breakdown Retest Short](strategies/ES_03_ONL_Breakdown_Retest_Short.pine) | 73 (8/yr) | 44% | **2.18** | 2.23 / 2.16 | $26,685 | $366 | -$6,872 | -$1,430 | 3.9 | 3/11 | B |
| ES-4 | [ES Afternoon ONH/ONL Breakout](strategies/ES_04_PM_ON_Breakout.pine) | 90 (10/yr) | 57% | **2.68** | 3.97 / 2.25 | $36,338 | $404 | -$5,410 | -$1,205 | 6.7 | 4/10 | B |

1 contract each, $5 round-turn commission, 1 tick slippage on market and stop orders, and limit orders only fill once price trades 1 tick through.
NQ is $20 a point, ES is $50 a point. Micro contracts (MNQ / MES) are 1/10 of these numbers.
**Max DD from peak** is the largest drop from an equity high. **Max DD below $0** is how far the account went under its starting balance (the worst point of the equity curve below zero).
**Tier A** held up best in the robustness checks. **Tier B** passes every rule but is less consistent from year to year, or more sensitive to its settings.

![equity curves](results/equity_curves.png)

**Net P&L by year ($, 1 contract):**

| | 2016 (May-Dec) | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 (Jan-Apr) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| NQ-1 | -220 | +485 | +5.9k | +2.0k | +2.8k | +4.3k | +11.9k | +4.7k | +8.0k | +12.8k | +4.1k |
| NQ-2 | -30 | +575 | -745 | -45 | +1.2k | +4.3k | +1.9k | +170 | +895 | +14.4k | +6.8k |
| NQ-3 |  | -785 | +5.8k | +25 | +6.6k | +4.5k | +15.6k | +2.8k | +3.4k | +11.3k | +1.8k |
| NQ-4 | -360 | -90 | +2.7k | -1.3k | +4.5k | +4.7k | +11.1k | +2.0k | +4.1k | +17.1k | +1.4k |
| NQ-5 | -260 | -145 | +3.0k | +1.4k | +5.2k | +5.6k | +10.3k | +445 | -2.9k | +2.7k | +6.4k |
| NQ-6 | +155 | -435 | +2.5k | +1.9k | +750 | +7.7k | +7.9k | +2.2k | +6.9k | -115 | -2.6k |
| ES-1 |  | +178 | +780 | +265 | +1.7k | +2.2k | +3.0k | -352 | +1.4k | +2.5k | +2.4k |
| ES-2 | +765 | -332 | +30 | -502 | +5.9k | +2.3k | +5.4k | +1.3k | -1.3k | +4.6k | +6.4k |
| ES-3 | -28 | -1.4k | +6.5k | +290 | +1.6k | +1.9k | +3.2k | -380 | +848 | +9.2k | +5.0k |
| ES-4 |  | -950 | +6.3k | +360 | +10.8k | -650 | +3.5k | -1.3k | -702 | +14.5k | +4.4k |

**All of them together** (1 contract on each, 2016-2026):

| Portfolio | Net P&L | Max DD from peak | Max DD below $0 |
|---|---|---|---|
| All NQ strategies | $241,545 | -$5,870 | -$1,850 |
| All ES strategies | $101,785 | -$11,010 | -$3,475 |
| Everything | $343,330 | -$8,068 | -$4,870 |

![combined](results/combined_equity.png)

### The strategies

**NQ-1 - NQ ONL Dip-Buy** (`strategies/NQ_01_ONL_DipBuy_Fade.pine`)  
Right after the open, if NQ is weak (below VWAP and below the 600-bar EMA) but still above the overnight low, a buy limit goes 0.5 ATR under ONL for 2 hours. Stop 3 ATR, target 1.25R, breakeven at +0.5R. The flush through ONL usually gets bought.

**NQ-2 - NQ PDH Sweep & Reclaim Short** (`strategies/NQ_02_PDH_Sweep_Short.pine`)  
Between 09:30 and 12:00, NQ runs at least 0.25 ATR above PDH, then closes back under it within 2 bars while still above VWAP. Short at the next open. Stop 0.25 ATR above the sweep high, target 1.5R.

**NQ-3 - NQ Afternoon Breakdown Retest Short** (`strategies/NQ_03_PM_Breakdown_Retest_Short.pine`)  
From 13:00 to 15:45, the first close more than 0.25 ATR under ONL or PDL in a downtrend puts a sell limit at the broken level (valid 2 hours). Stop 1.5 ATR, target 3R, flat at 15:55.

**NQ-4 - NQ Afternoon PDH/PWH Breakout Long** (`strategies/NQ_04_PM_Breakout_Long.pine`)  
From 13:00 to 15:45, the first close more than 0.25 ATR above a fresh PDH or PWH is bought at the next open. Stop 1.5 ATR under the level, target 2R.

**NQ-5 - NQ London-Session PDH/PDL Breakout** (`strategies/NQ_05_London_PD_Breakout.pine`)  
From 03:00 to 05:00 New York (London), the first close beyond PDH or PDL in the direction of the 600-bar EMA trend gets a market entry. Stop 2 ATR beyond the breakout bar, target 1.5R, out after 2 hours or by 09:25.

**NQ-6 - NQ Late-Day Confluence Breakout** (`strategies/NQ_06_LateDay_Confluence_Breakout.pine`)  
From 14:30 to 15:45, the first close more than 0.25 ATR through any key level that has a second key level within 1.5 ATR (a stacked zone) is traded as a breakout. Stop 2 ATR, target 1.5R.

**ES-1 - ES Overnight H/L Sweep & Reclaim** (`strategies/ES_01_ON_Sweep_Reclaim.pine`)  
From 09:30 to 12:00, ES runs at least 0.5 ATR past ONH or ONL and closes back inside within 3 bars. Fade it at the next open, only with the 600-bar EMA trend. Stop 0.25 ATR beyond the sweep, target 0.75R.

**ES-2 - ES ONL Dip-Buy to ONH** (`strategies/ES_02_ONL_DipBuy_Fade.pine`)  
The NQ-1 idea tuned for ES: after a weak open, a buy limit goes 0.5 ATR under ONL for 1 hour. Stop 3 ATR, target the overnight high.

**ES-3 - ES ONL Breakdown Retest Short** (`strategies/ES_03_ONL_Breakdown_Retest_Short.pine`)  
From 11:30 to 14:00, the first close more than 0.25 ATR under ONL in a downtrend puts a sell limit 0.25 ATR above ONL (valid 1 hour). Stop 2 ATR, target 2R.

**ES-4 - ES Afternoon ONH/ONL Breakout** (`strategies/ES_04_PM_ON_Breakout.pine`)  
From 13:00 to 14:00, the first close beyond ONH or ONL is traded in the breakout direction. Stop 2.5 ATR behind the level, target 2R.

**Best stop and target per market.** The same idea needed different settings on NQ and ES:

| Idea | NQ | ES |
|---|---|---|
| Dip-buy under ONL after a weak open | Stop 3 ATR, target 1.25R, breakeven at +0.5R | Stop 3 ATR, target = ONH, no breakeven |
| Sweep & reclaim | PDH only (short), sweep >= 0.25 ATR, stop 0.25 ATR past the sweep, 1.5R | ONH and ONL with the trend, sweep >= 0.5 ATR, stop 0.25 ATR past the sweep, **0.75R** |
| Afternoon breakdown retest (short) | ONL/PDL, 13:00-15:45, limit at the level, stop 1.5 ATR, 3R | ONL only, 11:30-14:00, limit 0.25 ATR above, stop 2 ATR, 2R |
| Afternoon breakout | Long only through PDH/PWH, stop 1.5 ATR, 2R | Both ways through ONH/ONL, 13:00-14:00, stop 2.5 ATR, 2R |

ATR is the 14-period ATR on the 5-minute chart. "Stop x ATR" is measured from the level or limit price unless the setup says otherwise.

### The key finding: trade the levels only when volatility is above normal

All the setups work much better when the market is moving more than usual. Each strategy has a **volatility regime filter**:

> ratio = (average 09:30-18:00 range of the last 14 days) / (100-day average of that number)

The filter only lets trades through when the ratio is at or above the setting (1.0 or 1.1).
Without it, most of these setups are roughly break-even.
With it, they trade 6-11 times a year each, so the equity curves move in steps (2018, 2020, 2022 and 2025 were big years) and sit flat during quiet stretches.
Set `Volatility regime: min ratio` to 0 to switch it off.
The ratio the backtest used is built from 5-minute bars and needs about 24 completed sessions before it switches on. When TradingView loads only a few weeks of 5-minute bars that never happens, so the default source is **Auto**: it uses the same ratio from daily candles (through `request.security`) until the intraday one is ready, then switches to the intraday one. With enough history, Auto gives exactly the backtest results. "Daily bars" and "Intraday day session" can also be picked on their own.

### How robust is it?

Settings were chosen on the full 10 years, so the 2016-21 / 2022-26 split in the table is **not** a true blind test. Two extra checks were run:

* **Blind pick:** for each strategy, the best settings were chosen using **2016-2021 only**. The column shows what those settings then did in **2022-2026**.
* **Parameter wobble:** every input was nudged up and down (stop +/-25%, R +/-25%, window +/-30 min, filters +/-0.1, and so on). The columns show the median and worst PF across those runs.

| # | Wobble: median PF | Wobble: worst PF | Blind pick: PF 2022-26 |
|---|---|---|---|
| NQ-1 | 3.31 | 2.37 | 3.16 |
| NQ-2 | 3.12 | 1.87 | 1.95 |
| NQ-3 | 2.31 | 1.39 | 1.74 |
| NQ-4 | 3.09 | 1.99 | 4.30 |
| NQ-5 | 2.55 | 1.89 | 1.58 |
| NQ-6 | 2.73 | 1.90 | 2.86 |
| ES-1 | 2.78 | 1.50 | 2.84 |
| ES-2 | 2.14 | 1.36 | 1.75 |
| ES-3 | 2.04 | 1.24 | 1.86 |
| ES-4 | 2.38 | 1.25 | 2.04 |

Ideas that were tested and **rejected**:
* Plain breakouts and plain fades with no filter (break-even or losing).
* Sweep followed by a market-structure shift (no edge).
* "Magnet" trades toward the nearest level (no edge).
* An NQ midday fade short (PF 2.2, but it fell apart when settings were nudged and failed the blind pick: PF 1.10).
* ES and NQ evening (18:00-21:00) sweep and fade setups (good full-period numbers, but the blind pick lost money: ES PF 0.45).

### Using them in TradingView

1. Open the Pine Editor, paste in a file from `strategies/`, and click **Add to chart**.
2. Use **NQ1! / ES1!** (or MNQ1! / MES1!) on the **5-minute** chart. The defaults are tuned for 5 minutes.
3. The levels and sessions use New York time no matter what timezone the chart shows.
4. Commission ($2.50 per side per contract), 1 tick slippage and limit-fill rules are already set in `strategy()`. Contracts per trade is in the Properties tab.
5. **History matters.** These strategies trade 6-11 times a year, and TradingView loads only a limited number of 5-minute bars on most plans. With a few months of bars the table may show only a handful of trades. To see the full history, use the Strategy Tester's Deep Backtesting (on plans that have it). The table always reports whatever history is loaded.
6. TradingView's continuous contract jumps at each roll unless back-adjustment is turned on, if your plan offers it. The backtest data was back-adjusted, so leave adjustment on when you compare.
7. The results table sits in the top-right corner in tiny text. **Max DD** is the largest drop from an equity high, on closed trades. **TPD** is trades per trading day, counted from the day of the first trade. **Net pts** adds up the points of every trade for 1 contract, from the fill prices, before commission. **Net $** includes commission. Position and text size are in the **Display** group.

**Settings groups in each strategy:**
1. **Setup**: setup type (Sweep & Reclaim / Breakout / Breakout + Retest / Fade), which levels (ON, PD, PW), direction, whether a level must be fresh, max trades per day.
2. **Sessions & time**: timezone, overnight and day session definitions (same as the indicator), entry window, flatten time, days of week, date range.
3. **Sweep & Reclaim**: min and max sweep depth (x ATR), bars allowed to reclaim, optional rejection-candle rule.
4. **Breakout / Retest / Fade**: close-through buffer, limit offset from the level, how long the limit order lives.
5. **Risk & exits**: stop type (beyond the sweep or bar extreme, ATR from entry, ATR from level), stop size, min and max stop in points, target type (R multiple, opposite level, or R capped at the opposite level), R, min R:R, breakeven trigger, ATR trail, max bars in trade.
6. **Filters**: trend EMA (with / against / off, and its length), RTH VWAP (with / against / off), confluence (another key level within x ATR), ATR length, volatility regime min and max, lengths and source.
7. **Display**: plot levels, results table, table position, text size.

You can switch any file to another setup or market. For example, open the ES file and change the levels or direction. The numbers in each file's header comment only apply to the defaults.

### Data and method

* **Data:** Databento 5-minute NQ and ES bars from `claude-trader` (`nq_databento_5min.csv`, `es_databento_5min.csv`), 2016-04-28 to 2026-04-28.
* **What was broken:** the files were built by merging every contract month and dropping duplicate timestamps. That keeps the contract whose name sorts first (H < M < U < Z), not the most-traded one.
  From about mid-September to the December roll, most bars come from the thin **March** contract, so you see near-zero volume and giant spikes at roll time.
  Stray deferred-contract bars at other times cause one-bar spikes, and real rolls show up as jumps at 09:30 on roll Fridays.
* **What was done:**
  * Each bar's volume was compared with the normal volume for that time of day. Deferred-contract bars sitting away from the front-month price were removed.
  * Roll jumps were back-adjusted.
  * Sessions still dominated by the wrong contract were **flagged and skipped**, about 24% of sessions (60-90% of September to November each year, very few otherwise). The strategies never trade a skipped session or use levels built from one.
  * Real spikes were checked and **kept**: March 2020, the 2022 CPI days, 2025-04-07 and others.
* **Engine:** a bar-by-bar replica of the Pine logic and TradingView's order filling.
  Signals act on the bar close and enter at the next open. Stops and targets inside a bar follow TradingView's open-high-low-close path, and limit orders need a 1-tick trade-through.
* **Caveat:** because September to November was mostly skipped, the backtest says little about autumn. To fill that gap, re-export from Databento using a continuous front-month symbol (for example `NQ.c.0` / `ES.c.0`), or use the fixed `load_databento.py` on the `claude-trader` branch of the same name, which keeps the highest-volume contract each day.
* **Research code** (cleaner, engine, grids, Pine generator) is on the `claude/hl-levels-trading-strategies-sf1t7x` branch of `claude-trader` under `research/hl_levels/`.
* Files here: `results/summary.csv` (all stats), `results/yearly_net.csv`, `results/trades/*.csv` (every backtest trade, to compare with TradingView's List of Trades) and `results/registry.json` (exact settings).

<!-- HF-SECTION-START -->

## High-frequency combos, last 5 years (`strategies/high_frequency/`)

The ten strategies above trade 6-11 times a year each. These two trade **4-6 times a week**.

**Short answer:** no single H/L level setup trades several times a week and keeps a profit factor of 1.5. So each of these strategies runs **11 setups inside one strategy**, one position at a time, with each setup switched on or off by the volatility regime. On the data they were built on (Dec 2021 to Apr 2026) both pass PF 1.5. On the 7 months they never saw (29 Apr to 2 Dec 2026) the PF fell to **1.34 (NQ)** and **1.20 (ES)**. Both still made money, but below the 1.5 target. NQ-HF is the stronger one. Treat both as candidates to paper-trade, not as proven.

| Strategy | Setups | Trades / week | PF, all 5 years | PF Dec 2021-Nov 2024 | PF Dec 2024-Apr 2026 | **PF May-Dec 2026 (unseen)** | Net P&L | Max DD from peak | Max DD below $0 | Win % | Avg trade | Max losses in a row |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NQ-HF | [NQ HF Combo](strategies/high_frequency/NQ_HF_11_Setup_Combo.pine) | 6.4 | **1.59** | 1.64 | 1.69 | **1.34** (195 trades, $43,140, 6.2/week) | $329,820 | -$15,620 | never | 38% | $234 | 13 |
| ES-HF | [ES HF Combo](strategies/high_frequency/ES_HF_11_Setup_Combo.pine) | 3.8 | **1.75** | 1.88 | 1.82 | **1.20** (85 trades, $4,912, 2.7/week) | $116,715 | -$8,088 | -$810 | 53% | $146 | 8 |

1 contract, same costs as above ($2.50 per side commission, 1 tick slippage, limit orders need a 1-tick trade-through). Trades per week counts weeks with data (see Data below).

![high-frequency equity curves](results/high_frequency/equity_curves.png)

**Net P&L by year ($, 1 contract):**

| | 2021 (Dec) | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---:|---:|---:|---:|---:|---:|
| NQ-HF | +19.2k | +89.0k | +22.2k | +24.8k | +86.9k | +87.7k |
| ES-HF | -260 | +30.2k | +14.4k | +13.5k | +40.0k | +18.8k |

### How often vs how good

![frequency vs profit factor](results/high_frequency/frequency_vs_pf.png)

About 266k setting combinations per market were tested on single setups (sweep, breakout, retest and fade at ON/PD/PW levels, in every session window, with and without the volatility filter). The table shows the best one at each trading frequency, picked by its weaker PF of the two selection periods, and what the 20 best at that frequency did on the unseen months (median):

| Trades / week | NQ best PF | NQ top 20: unseen PF | ES best PF | ES top 20: unseen PF |
|---|---|---|---|---|
| 0.5-1 | 3.07 | 1.52 | 1.92 | 0.89 |
| 1-1.5 | 2.34 | 1.26 | 1.56 | 1.17 |
| 1.5-2 | 1.84 | 0.73 | 1.47 | 0.76 |
| 2-3 | 1.37 | 0.97 | 1.27 | 0.69 |
| 3-4 | 1.24 | 0.95 | 1.15 | 1.23 |
| 4-5 | 1.21 | 0.93 | 1.14 | 1.24 |
| 5-6 | 1.14 | 1.01 | 1.07 | 1.14 |
| 6-8 | 1.12 | 1.05 | 1.06 | 1.20 |

Under 1.5 trades a week the best single setups reach PF 2-3 on NQ and 1.5-2 on ES. At 2-3 a week the best is 1.3-1.4, and at 4 or more a week it is 1.05-1.2, with unseen medians of 0.9-1.25. That is why the combos stack many setups that each trade 0.3-1.5 times a week.

### The setups

**Fade** = limit order at the level, against the move into it. **Break** = market order after a close through the level. **Retest** = after a break, limit order back at the broken level. **Sweep** = price runs past the level and closes back inside; trade the reversal. Times are New York. **vol** is the volatility ratio from above (14-day average day range / its 100-day average): some setups only trade when the market is busier than normal (vol >= 1), others only when it is quiet (vol <= 0.9). That two-way use of the filter is the main new idea here. On about 87% of days at least one setup is switched on. When the ratio sits between 0.9 and 1.0 (about 1 day in 7) none are.

**NQ-HF** (`strategies/high_frequency/NQ_HF_11_Setup_Combo.pine`)

| # | Setup | Trades | PF | Net | Unseen trades | Unseen net | Unseen PF |
|---|---|---|---|---|---|---|---|
| S1 | Fade ON/PD/PW 0930-1030, vol >= 1 | 334 | 1.62 | $80,410 | 54 | $2,740 | 1.07 |
| S2 | Break ON/PD/PW 1130-1400, vol >= 1 | 182 | 1.57 | $85,170 | 23 | $1,240 | 1.05 |
| S3 | Retest ON/PD/PW 1300-1545, vol <= 0.9 | 174 | 1.52 | $27,440 | 16 | $4,175 | 1.71 |
| S4 | Fade ON/PD/PW 0930-1200, vol <= 0.8 | 170 | 1.27 | $9,685 | 22 | -$1,570 | 0.83 |
| S5 | Fade long ON 0930-1030, vol <= 0.9 | 73 | 1.86 | $12,040 | 5 | $7,215 | no losses* |
| S6 | Fade ON/PD 0930-1200, vol >= 1.1 | 79 | 1.67 | $19,425 | 13 | $7,240 | 2.24 |
| S7 | Retest ON/PD/PW 1300-1545, vol >= 1 | 98 | 1.67 | $30,690 | 11 | $5,555 | 1.74 |
| S8 | Break short PD/PW 0200-0800, vol >= 1 | 91 | 1.77 | $29,545 | 14 | $8,475 | 1.87 |
| S9 | Sweep PD/PW 1800-2200, vol >= 1.2 | 73 | 1.35 | $10,350 | 13 | $1,945 | 1.20 |
| S10 | Sweep long ON/PD/PW 1300-1545, vol >= 1 | 66 | 1.59 | $13,900 | 10 | $2,470 | 1.32 |
| S11 | Break PD/PW 1800-2200, vol <= 0.8 | 67 | 1.96 | $11,165 | 14 | $3,655 | 2.53 |

**ES-HF** (`strategies/high_frequency/ES_HF_11_Setup_Combo.pine`)

| # | Setup | Trades | PF | Net | Unseen trades | Unseen net | Unseen PF |
|---|---|---|---|---|---|---|---|
| S1 | Fade PD 0930-1200, vol >= 1.2 | 86 | 2.02 | $16,282 | 9 | $2,718 | 2.67* |
| S2 | Sweep PD/PW 1800-2200, vol >= 1 | 110 | 1.47 | $9,762 | 10 | -$3,200 | 0.35 |
| S3 | Break PD 0000-0500, vol >= 1 | 103 | 1.69 | $10,522 | 8 | $848 | 1.48* |
| S4 | Retest ON/PD 1130-1400, vol <= 0.9 | 113 | 1.50 | $7,922 | 20 | -$1,512 | 0.69 |
| S5 | Fade short ON/PD/PW 1130-1400, vol >= 1.1 | 90 | 1.86 | $15,362 | 6 | $2,595 | 2.86* |
| S6 | Break long ON 0930-1200, vol <= 0.8 | 69 | 1.64 | $15,592 | 8 | -$1,765 | 0.68* |
| S7 | Retest short ON/PD 1300-1545, vol <= 0.9 | 74 | 1.28 | $3,605 | 15 | -$1,812 | 0.50 |
| S8 | Retest short ON 1130-1400, vol >= 1 | 46 | 1.73 | $8,832 | 2 | -$835 | 0.00* |
| S9 | Sweep long ON 0930-1030, vol >= 1.2 | 25 | 2.32 | $13,338 | 2 | $3,752 | no losses* |
| S10 | Fade PD 1300-1545, vol >= 1.2 | 44 | 2.06 | $6,868 | 1 | $870 | no losses* |
| S11 | Sweep short ON/PD 1300-1545, vol <= 0.8 | 42 | 2.80 | $8,628 | 4 | $3,255 | 8.36* |

\* fewer than 10 trades, too few to judge. Each setup's full settings (stop, target, buffers, filters) are in its settings group and in `results/high_frequency/registry.json`.

### Is the edge real? A walk-forward test of the method

To check the method itself, the same combo search was run again using **only Dec 2021-Nov 2024**, then the combos it picked were scored on the later data:

| Market | Target PF | Setups | Trades / week | PF 2022-24 (picked on) | PF Dec 2024-Apr 2026 | PF May-Dec 2026 |
|---|---|---|---|---|---|---|
| ES | 1.6 | 9 | 5.4 | 1.61 | 0.80 | 0.92 |
| ES | 1.8 | 8 | 4.9 | 1.80 | 0.94 | 0.86 |
| NQ | 1.6 | 9 | 6.7 | 1.60 | 0.88 | 1.13 |
| NQ | 1.8 | 12 | 7.4 | 1.86 | 0.95 | 1.16 |

Combos picked on one period alone fell from PF 1.6-1.9 to **0.80-0.95** on the next period and 0.86-1.16 on the one after. So most of the backtest PF of a combo found this way comes from picking the best of many tries, not from a lasting edge. The published combos came from the same search but had to pass on **two** periods instead of one: combo PF 1.6+ (NQ) / 1.8+ (ES) in both Dec 2021-Nov 2024 and Dec 2024-Apr 2026, every setup PF 1.4+ (NQ) / 1.5+ (ES) on its own in both, and PF 1.0+ in each year 2022-2025. Unlike the one-period picks, their unseen PF stayed above 1 (1.34 and 1.20). But 7 months is a short test. **Expect live results well below the backtest PF.** Paper-trade first, and judge them on 2-3 months of live trades, not on the backtest numbers.

### Sanity check of the forward test

One backtest trade was traced end to end to make sure the unseen-period test cannot see the future: NQ-HF setup S8 (Break short PD/PW 02:00-08:00), short at 02:45 on 2026-11-12 at 28,174.50, stopped at 04:25 for -$1,705.

* **Data cut before the signal bar** (02:35): no trade, no order. **Cut at the signal bar** (02:40): the order is working. PDL, PWL, ATR and the volatility ratio on the cut data equal the full-data values exactly, so nothing after the bar leaks in.
* **Cut at the entry and exit bars:** the same entry, stop and exit as the full run, and the trade is in the 11-setup combo too.
* **Independent replay:** a separate plain-Python bar-by-bar replay (its own level, ATR and volatility code) reproduced **all 91** S8 trades with identical times and prices.
* **Forward scoring:** a walk-forward combo scored on Dec 2024-Apr 2026 inside the full run and in a fresh run that starts in Nov 2024 gives the same 517 trades and the same PF (0.953).

The check script is `research/hl_levels/fwd_check.py` on the `claude-trader` branch.

### The first ten strategies on the new data

The ten strategies above were built on data up to April 2026, with most September-November sessions skipped. On the new data they were re-run with their settings unchanged. Sep-Nov 2025 is now included, and May-Dec 2026 is data none of them ever saw:

| # | Strategy | Trades (5 yrs) | PF (5 yrs) | PF Dec 2024-Apr 2026 | Sep-Nov 2025 net | Unseen trades | Unseen net | Unseen PF |
|---|---|---|---|---|---|---|---|---|
| NQ-1 | NQ ONL Dip-Buy | 72 | 2.50 | 3.40 (20) | -$5,145 (8) | 15 | -$1,860 | 0.84 |
| NQ-2 | NQ PDH Sweep | 38 | 2.69 | 8.20 (8) | $2,060 (1) | 7 | $1,320 | 1.31* |
| NQ-3 | NQ PM Retest | 54 | 2.32 | 2.18 (19) | $65 (5) | 7 | $1,200 | 1.17* |
| NQ-4 | NQ PM Breakout | 43 | 2.56 | 3.40 (14) | $0 (0) | 4 | -$5,430 | 0.19* |
| NQ-5 | NQ London Break | 59 | 2.04 | 2.05 (16) | $4,825 (4) | 8 | $1,410 | 1.29* |
| NQ-6 | NQ Confl Break | 29 | 2.41 | 1.21 (7) | -$1,490 (4) | 3 | -$3,580 | 0.19* |
| ES-1 | ES ON Sweep | 46 | 2.39 | 2.34 (20) | $1,382 (6) | 5 | $700 | 1.41* |
| ES-2 | ES ONL Dip-Buy | 43 | 1.72 | 2.87 (17) | $2,880 (9) | 6 | -$1,892 | 0.67* |
| ES-3 | ES ONL Retest | 50 | 1.90 | 3.57 (19) | $4,365 (7) | 4 | -$2,420 | 0.32* |
| ES-4 | ES PM Breakout | 65 | 1.42 | 2.07 (30) | -$7,432 (9) | 7 | -$1,898 | 0.66* |

On the unseen months 4 of 10 made money and together they lost **-$12,450** (1 contract each). With 3-15 trades each that is too few to judge one strategy, but it is a warning: these backtest PFs of 2-4 should not be expected live either.

### Using the combos in TradingView

1. Paste a file from `strategies/high_frequency/` into the Pine Editor and add it to a **5-minute NQ1! / ES1!** chart (MNQ1! / MES1! work too).
2. **Volatility warm-up:** every setup has a vol rule, and the intraday ratio the backtest used needs about 24 completed sessions of 5-minute history. With about 5,000 bars loaded (roughly 19 days of futures) it never switches on, and the strategy would show 0 trades. So the default **General > Regime: range source** is **Auto**: the ratio from daily candles until the intraday one is ready, then the intraday one. With 5 years of history Auto gives exactly the backtest results. Daily bars for the whole 5 years would give NQ-HF PF 1.54 (unseen 1.27) and ES-HF PF 1.58 (unseen 0.99).
3. With only a few weeks of 5-minute bars the table shows 20-40 trades, far too few to judge the strategy. Use Deep Backtesting (on plans that have it) to see all 5 years.
4. **Each setup has its own settings group** (S1 ... S11) with an "Enable this setup" tick box and every setting: setup type, levels, direction, window, flatten time, stop, target, breakeven, limit offset, filters and its vol range.
5. **General** holds the sessions, days of the week, date range, ATR / EMA / volatility lengths and "Max trades per day, all setups together".
6. One position at a time. Setups are checked in order every bar, so if two signal on the same bar the lower number wins. A setup cannot enter while another one has a position or a working limit order.
7. The results table is the same small one as in the other strategies (W/L, win %, max DD, TPD, net pts, net $), in the top-right corner. Per-setup results are in `results/high_frequency/*_setups.csv`, and in the Strategy Tester's List of Trades each entry is named after its setup (S1 ... S11).

### Data for the combos

* **Window:** the last 5 years, 2021-12-01 to 2026-12-02. Trades per week = trades / (sessions with data / 5), so the skipped autumn sessions of 2022-2024 do not count as weeks.
* **Dec 2021-Nov 2024:** the cleaned Databento data described above (most Sep-Nov sessions still skipped).
* **Dec 2024-Dec 2026:** [Massive](https://massive.com) (formerly Polygon) futures API, 5-minute bars for each contract. The front month is the contract with the most volume each day; rolls are back-adjusted. Every session is included, autumn too. The Massive plan only goes back 2 years, which is why it starts in Dec 2024. The two sources are joined with a price offset measured on overlapping bars.
* **Yahoo Finance** (NQ=F / ES=F) was checked as well. It only has the last 60 days of 5-minute data, so it was used only to cross-check Massive: on about 11,950 matching 5-minute bars (Oct-Dec 2026) the median close difference is 0, and the closes are within 1 tick on 82% of NQ bars and 98% of ES bars.
* **Periods:** Dec 2021-Nov 2024 and Dec 2024-Apr 2026 (to 28 Apr) were used to choose the setups. 29 Apr-2 Dec 2026 was held back as unseen: its numbers were printed during the search but never used to choose or filter.

**Files:** `results/high_frequency/summary.csv` (all stats), `yearly_net.csv`, `*_setups.csv` (per setup), `trades/*.csv` (every backtest trade, with its setup, to compare with TradingView's List of Trades), `registry.json` (exact settings), `frequency_vs_pf.csv`, `walkforward_combos.csv` and `recheck_original_10.csv`. The research code (Massive download, data splice, grids, combo search, Pine generator, sanity check) is in `research/hl_levels/` on the `claude-trader` branch.

<!-- HF-SECTION-END -->

Past results do not guarantee future results. These are research tools, not financial advice. Paper-trade them before using real money.
