# 📈 Markets & Trading Learning Roadmap (India-first)

A self-study roadmap for learning how **the share market, derivatives (F&O), crypto, gold & silver, and trading in general** work. It goes from "what is a share?" to "can I build, test and judge a trading system?"

It's written for a learner in India, so it uses Indian examples (NSE/BSE, MCX, SEBI, Indian tax rules), and the concepts carry over to any market.

> ⚠️ **Read this first.** This is education, **not financial advice**. Trading is risky. SEBI's own studies found that about **9 in 10 individual F&O traders lose money** (see [08-india-regulation-and-tax.md](08-india-regulation-and-tax.md)). The goal here is to *understand* markets well enough to make your own informed decisions, and to keep you away from the common traps.

_Facts last checked: 28 November 2026. Tax and regulatory rules change every Budget and with each SEBI circular, so re-check before you act on them._

---

## 🗺️ How the roadmap is organised

| # | File | What you learn | Time (approx.) |
|---|------|----------------|----------------|
| 00 | [00-money-and-economy-basics.md](00-money-and-economy-basics.md) | Money, inflation, interest, compounding, how the economy and the RBI work | 2 weeks |
| 01 | [01-stock-market-basics.md](01-stock-market-basics.md) | What shares are, exchanges, demat, orders, indices, IPOs, mutual funds and ETFs | 3 weeks |
| 02 | [02-fundamental-analysis.md](02-fundamental-analysis.md) | Reading financial statements, ratios, valuation, picking businesses | 4 weeks |
| 03 | [03-technical-analysis.md](03-technical-analysis.md) | Charts, candlesticks, trends, support/resistance, indicators, volume | 4 weeks |
| 04 | [04-derivatives-futures-options.md](04-derivatives-futures-options.md) | Futures, options, Greeks, strategies, and why most retail traders lose here | 4 weeks |
| 05 | [05-crypto.md](05-crypto.md) | Blockchain, Bitcoin, Ethereum, wallets, exchanges, DeFi, scams, Indian tax | 3 weeks |
| 06 | [06-gold-silver-commodities.md](06-gold-silver-commodities.md) | What moves gold and silver, ETFs, MCX futures, other commodities | 2 weeks |
| 07 | [07-risk-management-and-psychology.md](07-risk-management-and-psychology.md) | Position sizing, stop-losses, expectancy, journaling, trading psychology | 3 weeks (and forever) |
| 08 | [08-india-regulation-and-tax.md](08-india-regulation-and-tax.md) | SEBI, the F&O rules, how each asset is taxed, scams and finfluencers | 1 week |
| 09 | [09-practice-plan-and-projects.md](09-practice-plan-and-projects.md) | Paper trading, hands-on projects, a 24-week schedule, milestones | runs alongside |
| 📚 | [books.md](books.md) | A curated reading list sorted by level and topic | — |
| 🎥 | [youtube-and-courses.md](youtube-and-courses.md) | YouTube channels, specific videos and free university courses | — |
| 📖 | [glossary.md](glossary.md) | A–Z of market terms | — |
| 📝 | [templates/trading-journal.md](templates/trading-journal.md) | Trading journal and weekly review templates | — |
| ✅ | [progress-tracker.md](progress-tracker.md) | A checklist to tick off as you go | — |

**Total: about 24 weeks (6 months) at 1–2 hours a day.** Go slower if you need to. Understanding beats speed.

---

## 🧭 Learning path at a glance

```
Phase 1: FOUNDATIONS (Weeks 1–5)
  00 Money & Economy  ──►  01 Stock Market Basics
                                 │
Phase 2: ANALYSIS (Weeks 6–13)   ▼
  02 Fundamental Analysis  ◄──►  03 Technical Analysis
                                 │
Phase 3: OTHER ASSET CLASSES (Weeks 14–18)
  06 Gold & Silver  ──►  05 Crypto
                                 │
Phase 4: ADVANCED & RISK (Weeks 19–24)
  07 Risk & Psychology  ──►  04 Derivatives (F&O)  ──►  08 Regulation & Tax
                                 │
  09 Practice Plan runs alongside ALL phases (paper trading from Week 4)
```

**Why derivatives come late:** F&O is where leverage lives, and leverage magnifies mistakes. Learn risk management (07) *before* derivatives (04). Files are numbered by topic, not by the order you study them, so follow the phase order above.

---

## 🧰 Core free resources (bookmark these)

| Resource | What it's for |
|---|---|
| [Zerodha Varsity](https://zerodha.com/varsity/) | The best free, structured Indian market course: markets, FA, TA, F&O, commodities, personal finance |
| [SEBI Investor Website](https://investor.sebi.gov.in/) | The regulator's own investor education |
| [NSE India](https://www.nseindia.com/) / [BSE India](https://www.bseindia.com/) | Official exchange data, circulars, corporate announcements |
| [MCX India](https://www.mcxindia.com/) | Commodity exchange: gold, silver, crude contract specs |
| [Screener.in](https://www.screener.in/) | Free fundamentals and screens for Indian companies |
| [TradingView](https://www.tradingview.com/) | Charts and paper trading |
| [World Gold Council](https://www.gold.org/) | Gold research and data |
| [Bitcoin whitepaper](https://bitcoin.org/bitcoin.pdf) | The original 9-page paper by Satoshi Nakamoto |
| [ethereum.org learn](https://ethereum.org/en/learn/) | Official Ethereum explainers |
| [Aswath Damodaran's site](https://pages.stern.nyu.edu/~adamodar/) | Free valuation classes, data and spreadsheets from an NYU professor |

---

## ✅ The 10 rules this roadmap is built on

1. **Learn before you earn.** No real-money trading until you finish Phase 2 and have 3 months of paper trading.
2. **Invest first, trade second.** Long-term investing (index funds, good businesses) is the base; trading is a skill you add on top.
3. **Risk is the first thing you decide, not the last.** Never risk more than 1–2% of your trading capital on one trade.
4. **Leverage is a loaded gun.** Avoid F&O and crypto leverage until you understand exactly how you can lose.
5. **Only trade money you can afford to lose.** Build an emergency fund first.
6. **Keep a journal.** If you don't record it, you can't improve it.
7. **Distrust anyone selling certainty.** "Guaranteed returns", Telegram tip groups and "copy my trades" are red flags.
8. **Check SEBI registration** before following anyone's advice: look up their Investment Adviser (RIA) or Research Analyst (RA) number in the "Recognised Intermediaries" list on [sebi.gov.in](https://www.sebi.gov.in/).
9. **Costs and taxes are real.** Brokerage, STT, GST, stamp duty and slippage add up fast for active traders.
10. **Survive first.** In markets, staying in the game matters more than any single win.

---

## 📂 Repo structure

```
markets-roadmap/
├── README.md
├── 00-money-and-economy-basics.md
├── 01-stock-market-basics.md
├── 02-fundamental-analysis.md
├── 03-technical-analysis.md
├── 04-derivatives-futures-options.md
├── 05-crypto.md
├── 06-gold-silver-commodities.md
├── 07-risk-management-and-psychology.md
├── 08-india-regulation-and-tax.md
├── 09-practice-plan-and-projects.md
├── books.md
├── youtube-and-courses.md
├── glossary.md
├── progress-tracker.md
└── templates/
    └── trading-journal.md
```

---

*Disclaimer: Nothing here is a recommendation to buy or sell any security, cryptocurrency or commodity. The author is not a SEBI-registered investment adviser or research analyst. Do your own research and consult a registered professional for personal advice.*
