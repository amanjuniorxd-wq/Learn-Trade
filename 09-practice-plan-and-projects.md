# 09 · Practice Plan, 24-Week Schedule & Projects

**Runs alongside every phase · Goal:** turn reading into skill through a week-by-week schedule, paper trading, hands-on projects and clear milestones before any real money is involved.

---

## 1. The 24-week schedule (about 1–2 hours a day)

| Week | Topic | Read / study | Do |
|---|---|---|---|
| 1 | Money basics, budgeting | Module 00 · *Psychology of Money* (start) | Budget + emergency-fund plan |
| 2 | Inflation, rates, economy | Module 00 · Dalio video | Summarise the latest RBI policy |
| 3 | How the market works | Module 01 · Varsity M1 | Explore NSE website and an option chain (just look) |
| 4 | Orders, indices, costs | Module 01 | Open a TradingView account; **start the paper-trading journal** |
| 5 | Mutual funds, ETFs, SIPs | Module 01 · *Little Book of Common Sense Investing* | Compare 3 index funds |
| 6 | Financial statements | Module 02 · Varsity M3 | Read 1 annual report |
| 7 | Ratios | Module 02 | 10-year ratio spreadsheet for 1 company + 2 peers |
| 8 | Valuation | Module 02 · Damodaran | Build a 3-scenario DCF |
| 9 | Business quality, red flags | Module 02 · *One Up On Wall Street* | Write a 1-page investment thesis |
| 10 | Charts, candlesticks | Module 03 · Varsity M2 | Mark S/R on 10 charts |
| 11 | Trends, patterns, volume | Module 03 | Collect 20 pattern examples with outcomes |
| 12 | Indicators | Module 03 | Test EMA crossover + RSI on Nifty history |
| 13 | Building a system | Module 03 · Varsity M10 | Write system v1; manual backtest of 50 trades |
| 14 | Gold & silver | Module 06 · Varsity M8 | Gold price formula exercise; compare gold ETFs |
| 15 | Commodities & MCX | Module 06 | Study 2 MCX contract specs |
| 16 | Blockchain & Bitcoin | Module 05 · whitepaper · 3Blue1Brown | Explore a block explorer |
| 17 | Ethereum, DeFi, wallets | Module 05 · ethereum.org | Draw a diagram of how a DEX swap works |
| 18 | Crypto risk, scams, tax | Module 05 | Crypto tax calculation exercise |
| 19 | Risk maths, position sizing | Module 07 · Varsity M9 | Position-size calculator + Monte Carlo simulation |
| 20 | Psychology | Module 07 · *Trading in the Zone* | Write your full trading plan |
| 21 | Futures | Module 04 · Varsity M4 | MTM and leverage calculations |
| 22 | Options & Greeks | Module 04 · Varsity M5–M6 | Payoff diagrams; track theta for one week |
| 23 | Regulation & tax | Module 08 · Varsity M7 | Tax P&L exercise; verify one adviser on SEBI |
| 24 | Review & capstone | All | Capstone project + paper-trading performance review |

## 2. Paper trading rules (start in Week 4)
- Use **TradingView's paper trading** or a spreadsheet. Treat it as real money.
- Use a **realistic virtual capital** (the amount you'd actually trade later, not ₹1 crore).
- **Include costs** (brokerage, STT, slippage) in every trade.
- Follow your written system, and log **every** trade in the journal ([templates/trading-journal.md](templates/trading-journal.md)).
- Minimum: **3 months and 50+ trades** before considering real money.

> Paper trading can't simulate fear and greed. That's why your first real-money phase must use **tiny** size.

## 3. Milestones: the "real money" gate ✅
Only consider trading real money (small size) when **all** of these are true:
- [ ] Emergency fund done; no high-interest debt
- [ ] Long-term investing (e.g. index-fund SIP) already running
- [ ] Modules 00–03 and 07 completed
- [ ] Written trading plan with risk rules
- [ ] 50+ paper trades journaled, following your rules at least 90% of the time
- [ ] Positive expectancy **after costs** in the paper results
- [ ] You can explain *why* your system should have an edge
- [ ] The trading capital is money you can afford to lose entirely

**Stage 1 real money:** at most 25% of your intended size for the first 3 months. Increase only if your results stay consistent with your paper results.
**F&O / crypto leverage:** only after 6+ months of consistent results, and preferably never naked option selling.

## 4. Hands-on projects
These build understanding, and they make a strong GitHub portfolio.

### Spreadsheet projects (no coding)
1. **Compounding & SIP calculator:** compare returns, inflation-adjusted values and step-up SIPs
2. **Company analysis model:** 10-year financials → ratios → DCF with bear/base/bull cases
3. **Position-size & risk calculator:** capital, risk %, entry, stop → quantity, R-multiple targets
4. **Trading journal dashboard:** win rate, expectancy, max drawdown, equity curve, performance by setup
5. **Asset-allocation backtest:** e.g. 70% Nifty / 20% bonds / 10% gold, rebalanced yearly vs never

### Python projects (if you code)
6. **Download & chart data:** daily prices for Nifty, gold and Bitcoin (e.g. with `yfinance`, an unofficial Yahoo Finance library, or from exchange CSV downloads) → plot with `matplotlib`
7. **Indicator library:** write your own SMA, EMA, RSI, MACD, ATR functions with `pandas`, and check them against TradingView values
8. **Backtester:** test a moving-average crossover with costs, position sizing and stop-losses. Report CAGR, max drawdown, Sharpe ratio, win rate. (Then try the `backtesting.py` or `vectorbt` libraries.)
9. **Monte Carlo risk simulator:** simulate 1,000 equity curves from your system's win rate and R-multiples
10. **Correlation explorer:** rolling correlation of Nifty vs gold vs Bitcoin vs USD/INR
11. **Option payoff & Black-Scholes calculator:** inputs → premium, Greeks, payoff chart
12. **Stock screener:** filter companies by ROCE, debt and growth from a CSV export

> ⚠️ Backtesting traps: **look-ahead bias** (using data you wouldn't have had at the time), **survivorship bias** (testing only on stocks that still exist), **overfitting**, and **ignoring costs and slippage**.

### Capstone (Week 24)
Write a **"My Market Playbook"** document (a new MD file in this repo) containing:
- Your long-term investing plan (asset allocation with reasons)
- Your trading system with backtest + paper-trading results
- Your risk rules
- What you learned about yourself from the journal
- What you will and won't do next

## 5. Daily & weekly routine (while practising)
**Daily (30–60 min)**
- Pre-market: check global cues, news, your watchlist; write your plan
- During market: execute only planned trades (paper)
- Post-market: journal entries, screenshots

**Weekly (60 min, weekend)**
- Weekly review (template in the journal file)
- Study 1 chapter or module
- Update the progress tracker

## 6. Keep learning after week 24
- Re-read *The Intelligent Investor* and *Trading in the Zone* once a year
- Follow SEBI circulars and Budget changes
- Optional: NISM certifications ([08-india-regulation-and-tax.md](08-india-regulation-and-tax.md))
- Deeper topics: market microstructure, quantitative trading, portfolio theory (CAPM, Sharpe, factor investing), behavioural finance, macro and global markets

⬅️ [08-india-regulation-and-tax.md](08-india-regulation-and-tax.md) · 🏠 [README.md](README.md)
