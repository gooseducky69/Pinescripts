# Pinescripts

TradingView Pine Script indicators.

## Key H/L Levels — `key-hl-levels.pine`

Plots the high and low of three periods (built for NQ / ES futures, works on any symbol):

| Level | Period (New York time) | Default colour |
|---|---|---|
| ONH / ONL | Overnight, 18:00 – 09:30 | Yellow / Blue |
| PDH / PDL | Previous day, 09:30 – 18:00 | Orange / Light blue |
| PWH / PWL | Previous week | Red / Green |

Highs use warm colours and lows use cool colours. Lines are solid and 2 px wide by default. You can change the colour, line type (solid, dashed or dotted) and width of each line in the settings. You can also change the session times, turn labels on or off, and turn each period on or off.

**To install:** in TradingView, open the Pine Editor, paste in the contents of `key-hl-levels.pine`, then click **Add to chart**. Use an intraday timeframe (1m–30m works best), because the session levels need intraday bars.

## FVG + QQE + VWAP — `fvg-qqe-vwap-indicator.pine` and `fvg-qqe-vwap-strategy.pine`

Built for MNQ / NQ. Put the chart on **5m**. The gap and the QQE are read from **15m**.

**Rules (both files use the same rules):**

1. **15m fair value gap.** A bull gap is when the 3rd candle's low is above the 1st candle's high. A bear gap is when the 3rd candle's high is below the 1st candle's low. The gap counts only once the 3rd 15m candle has closed. With the **Early gap** setting on, the gap counts as soon as the gapping (2nd) candle closes beyond the 1st candle: for a bull gap, it must close above the 1st candle's high, and the gap runs from that high up to the 2nd candle's close. Bear gaps are the mirror image.
2. **Trigger.** After the gap, the first 5m pullback candle is the entry, filled at its close. For a bull gap that is the first red candle (long). For a bear gap it is the first green candle (short).
3. **Confluence**, checked when the trigger candle closes (default: all 3):
   - **QQE (15m, RSI 5, SF 25, source close):** the RSI MA must be on the trade's side of the trailing line.
   - **ETH VWAP** (resets 18:00 New York): price must be above VWAP for a long, or below it for a short.
4. **Stop** at the gap edge (the bottom of a bull gap, the top of a bear gap) or at VWAP, whichever is closer to entry. **Target** is 1R.

Everything above can be changed in the settings. That includes 2-of-3 confluence, when QQE is checked, whether only the first pullback candle counts, setup expiry, stop choice and buffer, R multiple, min/max risk, max trades per day, and optional entry time windows and a flatten time. Time windows and the flatten time are off by default, so the scripts trade around the clock until you set them.

**Indicator** (`fvg-qqe-vwap-indicator.pine`): the gaps, VWAP, entries and stop/target lines go on the price chart. The QQE gets its own pane: the white line is the RSI MA and the orange line is the trailing line, both shifted so 0 = RSI 50. The fill and columns show the distance between the two lines. They are bright when the distance is growing, faded when the lines are closing in, and yellow when a cross is near. The table in the pane tracks a paper-trade record (W-L, win %, points, $, profit factor, drawdown, today), plus the live position, setup, QQE and VWAP status. Alerts are included.

**Strategy** (`fvg-qqe-vwap-strategy.pine`): the same rules as real strategy orders, so the Strategy Tester shows the full report. It has the same table on the price chart. Contracts, commission ($0.62 per side by default) and slippage (1 tick) are in Settings → Properties.

Neither file repaints: the 15m values come from the last closed 15m bar, and every decision is made on a closed bar.
