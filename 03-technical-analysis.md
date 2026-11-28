# 03 · Technical Analysis (TA)

**Phase 2 · Weeks 10–13 · Goal:** read price charts, identify trends and key levels, use a handful of indicators properly, and turn observations into **testable trading rules**.

> TA studies **price and volume** to judge the odds of where price goes next. It is a tool for **probability and risk management, not prediction**. No pattern works every time.

---

## 1. Core assumptions of TA
1. Price reflects what is known (and feared, and hoped)
2. Prices tend to move in **trends**
3. Crowd behaviour (fear and greed) **repeats**, so patterns recur

Academic evidence on TA is mixed. Some effects (like momentum) are well documented; many chart patterns don't hold up in rigorous testing. Treat every idea as a **hypothesis to backtest**, not a truth.

## 2. Chart types and timeframes
- **Line chart:** closing prices only, good for the big picture
- **Bar chart (OHLC):** open, high, low, close
- **Candlestick chart:** the same data, easier to read visually ← the standard
- **Heikin-Ashi, Renko:** smoothed or filtered views (advanced)

**Timeframes:** monthly, weekly, daily (investors and swing traders); hourly, 15-min, 5-min (intraday).
👉 **Multi-timeframe rule:** decide the trend on a higher timeframe and time your entries on a lower one.

## 3. Candlesticks
```
   |      ← upper wick (high)
  ┌─┐
  │ │     ← body (open → close). Green/hollow = close > open; red/filled = close < open
  └─┘
   |      ← lower wick (low)
```
Learn these first:
| Pattern | Typical meaning (context matters!) |
|---|---|
| **Doji** | Indecision |
| **Hammer / hanging man** | Possible reversal after a fall / rise |
| **Shooting star / inverted hammer** | Possible reversal after a rise / fall |
| **Bullish / bearish engulfing** | Strong shift in control |
| **Morning star / evening star** | Three-candle reversal |
| **Marubozu** | Strong one-sided candle with no wicks |

> A single candle means little on its own. It matters **at a key level, in a trend, with volume**.

## 4. Trend, support and resistance (the most important part)
- **Uptrend:** higher highs and higher lows. **Downtrend:** lower highs and lower lows. **Range:** sideways.
- **Support:** a price zone where buying has stepped in before. **Resistance:** where selling has.
- **Role reversal:** broken resistance often becomes support, and vice versa.
- **Trendlines and channels:** connect swing lows (uptrend) or swing highs (downtrend).
- Think in **zones**, not exact prices.

## 5. Chart patterns
| Type | Patterns |
|---|---|
| **Reversal** | Head & shoulders (and inverse), double top / double bottom, rounding bottom |
| **Continuation** | Flags, pennants, triangles (ascending, descending, symmetrical), rectangles, cup & handle |

Measure every pattern's **target and failure point** before you enter. A failed pattern is information too.

## 6. Volume
- Volume confirms a move: breakouts on **high volume** are more trustworthy.
- Rising price on falling volume suggests weakening conviction.
- Tools: plain volume bars, **OBV** (On-Balance Volume), **VWAP** (used heavily intraday), volume profile.
- In Indian markets, check **delivery %** too: the share of traded volume actually taken into demat accounts.

## 7. Indicators: learn a few, deeply
| Indicator | Type | Common use | Classic settings |
|---|---|---|---|
| **Moving averages (SMA/EMA)** | Trend | Trend direction, dynamic support, crossovers | 20, 50, 200 |
| **RSI** | Momentum oscillator | Overbought/oversold, divergence | 14 periods; 70/30 |
| **MACD** | Trend + momentum | Crossovers, histogram, divergence | 12, 26, 9 |
| **Bollinger Bands** | Volatility | Squeezes, mean reversion | 20, 2 std dev |
| **ATR** | Volatility | **Stop-loss distance and position sizing** | 14 |
| **Supertrend** | Trend | Trailing stops (popular in India) | 10, 3 |
| **Stochastic** | Momentum | Overbought/oversold in ranges | 14, 3, 3 |

> ⚠️ **Indicator overload is the beginner's trap.** Indicators are derived from price, so they lag. Pick **one trend tool + one momentum tool + ATR for risk**. Learn them well.

## 8. Other concepts worth knowing
- **Fibonacci retracements** (38.2%, 50%, 61.8%) for pullback zones
- **Pivot points** for intraday levels
- **Dow Theory:** the original trend framework
- **Relative strength:** comparing a stock's performance to the Nifty (different from RSI)
- **Market breadth:** advance/decline ratio, % of stocks above their 200-DMA
- **Gaps:** common, breakaway, runaway, exhaustion
- Elliott Wave and Gann are popular but highly subjective. Treat them with scepticism.

## 9. From chart reading to a trading system
A **trading system** is a written set of rules that removes guesswork:

```
1. Market / universe : e.g. Nifty 200 stocks
2. Timeframe         : e.g. daily chart, swing trades of 3–15 days
3. Setup             : e.g. price above 200-EMA, pulls back to 20-EMA, RSI > 40
4. Entry trigger     : e.g. bullish candle closes above previous day's high
5. Stop-loss         : e.g. below swing low or 1.5 × ATR
6. Position size     : risk 1% of capital per trade (see module 07)
7. Exit / target     : e.g. 2R target, or trail with 20-EMA
8. Filters           : e.g. no trades before results; skip if India VIX very high
```

Then **backtest** it (on historical data), **paper trade** it, and only then trade it with small real money.

## 10. Common TA mistakes
- Seeing patterns that aren't there (confirmation bias)
- Changing the rules mid-trade
- Ignoring the higher-timeframe trend
- Trading every signal instead of only the A+ setups
- Treating backtest results that are too good to be true as real (overfitting)

---

## Read and watch
- 🎓 Zerodha Varsity, Module 2: **Technical Analysis**, then Module 10: **Trading Systems**
- 📘 *Technical Analysis of the Financial Markets* by John J. Murphy (the reference textbook)
- 📘 *Japanese Candlestick Charting Techniques* by Steve Nison
- 📘 *How to Make Money in Stocks* by William J. O'Neil (CAN SLIM)
- 📘 *Trade Like a Stock Market Wizard* by Mark Minervini
- 📘 *Encyclopedia of Chart Patterns* by Thomas Bulkowski (statistics on how patterns actually perform)
- 🎥 Rayner Teo (price action), plus Indian TA channels listed in [youtube-and-courses.md](youtube-and-courses.md)

## Exercises
- [ ] Open a TradingView account. Mark support/resistance zones on the Nifty daily chart for the last year.
- [ ] Find 10 examples each of hammers and engulfing patterns. Record what happened over the next 5 candles.
- [ ] Add a 50 and 200 EMA. Note every crossover in the last 10 years and its outcome.
- [ ] Write a complete trading system using the template in section 9
- [ ] Manually backtest it on 50 historical setups and record them in a spreadsheet: win rate, average win, average loss

## Self-check
1. What defines an uptrend?
2. Why is a breakout on high volume more reliable?
3. What does RSI divergence mean?
4. How can ATR help you place a stop-loss?
5. Why is overfitting a danger in backtesting?

⬅️ [02-fundamental-analysis.md](02-fundamental-analysis.md) · ➡️ [04-derivatives-futures-options.md](04-derivatives-futures-options.md)
