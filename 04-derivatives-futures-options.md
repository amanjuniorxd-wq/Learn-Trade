# 04 · Derivatives: Futures & Options (F&O)

**Phase 4 · Weeks 19–22 · Prerequisite: finish [07-risk-management-and-psychology.md](07-risk-management-and-psychology.md) first.**
**Goal:** understand exactly how futures and options work, how they're priced, what the Greeks mean, which strategies exist, and *why most retail traders lose money in them*.

---

## 🚨 Read this before anything else
SEBI has studied retail F&O outcomes several times:
- **FY22–FY24:** about **93%** of individual F&O traders lost money, with combined losses above **₹1.8 lakh crore** over the three years.
- **FY25:** about **91%** of individual traders in equity derivatives made net losses, totalling roughly **₹1.06 lakh crore**.
- **FY26:** active individual traders fell by about 20% (from about 98 lakh to about 79 lakh), yet they still lost about **₹91,685 crore**, and the **average loss per trader rose** to about ₹1.17 lakh.
- SEBI's analysis also found that traders who traded *mostly* derivatives (little cash-market activity) were the most likely to lose.

Learn derivatives because they **move the whole market** and because hedging is a real skill. But know that, for most people, **trading options for income is a losing game**, especially once costs and taxes are counted.

---

## 1. What is a derivative?
A contract whose value **derives** from an underlying asset: an index (Nifty, Sensex), a stock, a commodity (gold, crude), or a currency.

Uses:
- **Hedging:** reducing risk (e.g. buying puts to protect a portfolio)
- **Speculation:** leveraged bets on direction or volatility
- **Arbitrage:** locking in price differences

## 2. Futures
- An agreement to buy or sell the underlying **at a fixed price on a future date**.
- Traded in **lots**. After SEBI's November 2024 changes, index derivative contracts must be worth **at least ₹15 lakh** when introduced (lot sizes are reviewed to stay roughly in the ₹15–20 lakh range).
- You post only a **margin** (a fraction of the contract value), which means **leverage**.
- **Mark-to-market (MTM):** profits and losses are settled **daily**. If losses eat your margin, you must add money or your position gets cut.
- **Fair price ≈ Spot × (1 + r × t)** (cost of carry). Futures usually trade at a **premium** to spot; a **discount** is called backwardation.
- In India, **index derivatives are cash-settled**, while **stock derivatives are physically settled** at expiry (you may have to actually deliver or take delivery of the shares).

**Leverage example (illustrative):**
Contract value ₹15,00,000, margin about ₹1,80,000 (around 12%). A 3% fall in the index = ₹45,000 loss, which is **25% of your margin**, gone in one move.

## 3. Options
An **option** gives the **buyer** a *right, but not an obligation*. The **seller (writer)** takes on the *obligation*.

| | Call option (CE) | Put option (PE) |
|---|---|---|
| Buyer's right | To **buy** at the strike price | To **sell** at the strike price |
| Buyer profits if | Price rises above strike + premium | Price falls below strike − premium |
| Buyer's max loss | Premium paid | Premium paid |
| Seller's max profit | Premium received | Premium received |
| Seller's max loss | **Unlimited** (in theory) | Large (strike − premium) |

### Key terms
- **Strike price**, **premium**, **expiry**, **lot size**
- **ITM / ATM / OTM:** in / at / out of the money
- **Premium = intrinsic value + time value**
- **Open interest (OI):** the number of open contracts. Changes in OI together with price tell you about positioning.
- **PCR (put-call ratio):** a sentiment gauge

### Payoff intuition (call buyer, strike 100, premium 5)
```
Price at expiry:   90    95   100   105   110   115
Payoff:            -5    -5    -5     0    +5   +10
```
Break-even = strike + premium = 105.

## 4. Option pricing and the Greeks
Prices come from models like **Black-Scholes**. Inputs: spot, strike, time to expiry, interest rate, and **implied volatility (IV)**.

| Greek | Measures | Practical meaning |
|---|---|---|
| **Delta (Δ)** | Price change per ₹1 move in the underlying | Also a rough probability of expiring ITM |
| **Gamma (Γ)** | How fast delta changes | Explodes near expiry for ATM options, which is why expiry days are wild |
| **Theta (Θ)** | Time decay per day | Hurts buyers, helps sellers. Speeds up near expiry |
| **Vega (ν)** | Sensitivity to IV | Buying before events and selling after can lose money even if you guessed direction right (**IV crush**) |
| **Rho (ρ)** | Sensitivity to interest rates | Minor for short-dated options |

**Implied vs historical volatility:** IV is the market's *forecast* of volatility; HV is what actually happened. Options are "expensive" when IV is high relative to its own history (look at IV rank or IV percentile).

## 5. Strategies (learn the payoff diagrams)
| View | Strategy | Risk profile |
|---|---|---|
| Bullish | Long call; **bull call spread**; bull put spread | Defined risk (spreads) |
| Bearish | Long put; **bear put spread**; bear call spread | Defined risk (spreads) |
| Neutral / range | **Iron condor**, short strangle, short straddle, butterfly | Short strangle and straddle = **undefined risk** |
| Big move expected | Long straddle / long strangle | Defined risk, needs a big move |
| Hedging | **Protective put**, **covered call**, collar | Reduces portfolio risk |

> Prefer **defined-risk** structures while learning. Naked option selling can make small, steady profits for months, then lose all of it (and more) in a single gap day.

## 6. Why retail traders lose in F&O
1. **Leverage** turns small mistakes into large losses
2. **Theta decay:** most OTM options expire worthless, so buying cheap lottery tickets is a slow bleed
3. **Costs:** brokerage, STT, exchange charges, GST, stamp duty, slippage. Budget 2026 **raised STT** on futures (0.02% → 0.05%) and on options premium (0.10% → 0.15%) from 1 April 2026.
4. **Competition:** you're trading against institutions and algorithmic/HFT firms with better data, speed and risk systems
5. **Expiry-day gambling** and over-trading
6. **No edge, no system, no journal**

## 7. SEBI's F&O framework (key points)
From SEBI's measures phased in from **November 2024**:
- **One weekly expiry per exchange**, on one benchmark index only (NSE: Nifty 50; BSE: Sensex). Other indices have monthly expiries.
- **Higher minimum contract size:** ₹15 lakh at introduction
- **Option premium collected upfront** from buyers
- **No calendar-spread margin benefit on expiry day**
- **Intraday monitoring of position limits**
- **Extra margin on short options on expiry day**

SEBI has continued tightening since (e.g. in 2025, on expiry-day scheduling and risk monitoring). **Always check the latest NSE/BSE circulars**, since expiry days and lot sizes do change.

## 8. Tax on F&O (India)
- F&O profits and losses are treated as **non-speculative business income**, taxed at your slab rate. You file ITR-3.
- Losses can be set off against other non-salary income and carried forward (subject to rules). A **tax audit** may apply depending on turnover and profit. Consult a CA.
- (Equity *intraday* trading is treated as *speculative* business income, a separate category.)

## 9. Certification (optional, but excellent structured learning)
- **NISM Series VIII – Equity Derivatives Certification** (from the National Institute of Securities Markets, set up by SEBI)

---

## Read and watch
- 🎓 Zerodha Varsity, Module 4: **Futures Trading**; Module 5: **Options Theory for Professional Trading**; Module 6: **Option Strategies**
- 📘 *Options, Futures, and Other Derivatives* by John C. Hull (the standard textbook, advanced)
- 📘 *Option Volatility and Pricing* by Sheldon Natenberg (advanced)
- 📘 *Options as a Strategic Investment* by Lawrence G. McMillan (strategy encyclopedia)
- 📄 SEBI's F&O profitability studies (search "SEBI study profitability individual traders equity derivatives" on sebi.gov.in)

## Exercises
- [ ] Draw the payoff diagram (by hand or in a spreadsheet) for: long call, long put, bull call spread, iron condor
- [ ] Open an option chain on NSE. Note IV, OI and premium for ATM, 2 strikes ITM and 2 strikes OTM.
- [ ] Track an ATM weekly option's premium every day until expiry while the index stays flat. Observe theta.
- [ ] Use an online Black-Scholes calculator: change only IV and watch the premium move (vega)
- [ ] Read SEBI's latest F&O profitability study summary. Write down 5 lessons.
- [ ] **Paper trade** defined-risk spreads only, for at least 2 months

## Self-check
1. Why does an option buyer lose money if the price doesn't move?
2. What is IV crush and when does it happen?
3. Why is short-strangle risk "undefined"?
4. How does MTM work for futures?
5. Why did SEBI increase contract sizes?

⬅️ [03-technical-analysis.md](03-technical-analysis.md) · ➡️ [05-crypto.md](05-crypto.md)
