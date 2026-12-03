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
