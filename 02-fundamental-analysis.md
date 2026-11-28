# 02 · Fundamental Analysis (FA)

**Phase 2 · Weeks 6–9 · Goal:** be able to read a company's annual report, understand its business and financial health, estimate what it's roughly worth, and spot red flags.

> FA answers **"What should I buy?"** Technical analysis (next module) helps answer **"When?"**

---

## 1. The FA mindset
- You're buying a **business**, not a ticker symbol.
- **Price** is what you pay; **value** is what you get. The aim is to buy good businesses at reasonable or cheap prices.
- **Margin of safety** (Benjamin Graham): buy well below your estimate of value, so that mistakes don't hurt much.

## 2. Qualitative analysis: understand the business first
Questions to answer before looking at any number:
1. **What does the company sell, to whom, and why do customers choose it?**
2. **Moat:** what protects it from competitors? (brand, network effects, switching costs, cost advantage, licences or patents)
3. **Industry:** growing or shrinking? Fragmented or concentrated? Regulated?
4. **Management:** track record, honesty, capital allocation, related-party transactions, **promoter holding and pledging**
5. **Risks:** debt, customer concentration, regulation, technology disruption, commodity prices

Sources: the **annual report** (read the MD&A, Management Discussion & Analysis), **earnings call transcripts**, **investor presentations**, exchange filings.

## 3. The three financial statements

### 3.1 Profit & Loss statement (income statement): "Did it make money?"
```
Revenue (sales)
− Cost of goods sold / operating expenses
= EBITDA  (earnings before interest, tax, depreciation, amortisation)
− Depreciation & amortisation
= EBIT (operating profit)
− Interest
= PBT (profit before tax)
− Tax
= PAT / Net profit
÷ Number of shares = EPS (earnings per share)
```

### 3.2 Balance sheet: "What does it own and owe?"
**Assets = Liabilities + Shareholders' equity**
- Assets: cash, receivables, inventory, plant and machinery, investments
- Liabilities: borrowings (debt), payables, other obligations
- Equity: the shareholders' money plus retained profits

### 3.3 Cash flow statement: "Where did the cash actually go?"
- **Cash from operations (CFO):** cash the core business generates
- **Cash from investing (CFI):** capex, acquisitions, investments
- **Cash from financing (CFF):** borrowing, repayments, dividends, share issues
- **Free cash flow (FCF) = CFO − Capex.** This is cash the owners could take out.

> 🚩 Red flag: profits keep rising but CFO stays weak or negative, year after year. Profit is an opinion; cash is a fact.

## 4. Key ratios

| Category | Ratio | Formula | What it tells you |
|---|---|---|---|
| Profitability | **Operating margin** | EBIT ÷ Revenue | Pricing power and efficiency |
| | **Net margin** | PAT ÷ Revenue | Final profitability |
| | **ROE** | PAT ÷ Shareholders' equity | Return on owners' money |
| | **ROCE** | EBIT ÷ (Equity + Debt) | Return on all capital employed |
| Leverage | **Debt-to-equity** | Total debt ÷ Equity | Financial risk |
| | **Interest coverage** | EBIT ÷ Interest | Can it comfortably pay its interest? |
| Liquidity | **Current ratio** | Current assets ÷ Current liabilities | Short-term solvency |
| Efficiency | **Asset turnover** | Revenue ÷ Total assets | How well it uses its assets |
| | **Receivable days** | Receivables ÷ Revenue × 365 | How fast customers pay |
| | **Inventory days** | Inventory ÷ COGS × 365 | How long stock sits on the shelf |
| Valuation | **P/E** | Price ÷ EPS | How much you pay per ₹1 of profit |
| | **P/B** | Price ÷ Book value per share | Useful for banks and asset-heavy firms |
| | **EV/EBITDA** | Enterprise value ÷ EBITDA | Valuation that accounts for debt |
| | **Dividend yield** | Dividend per share ÷ Price | Income return |
| | **PEG** | P/E ÷ EPS growth rate | P/E adjusted for growth |

**DuPont analysis:** `ROE = Net margin × Asset turnover × Equity multiplier`. It shows *why* ROE is high: real profitability, efficiency, or just leverage.

> ⚠️ Ratios mean little on their own. Compare them **over 5–10 years** and **against peers in the same industry**. A P/E of 60 might be normal for one sector and absurd for another.

## 5. Valuation: what's it worth?

### 5.1 Relative valuation
Compare multiples (P/E, EV/EBITDA, P/B) to peers and to the company's own history.

### 5.2 Intrinsic valuation: Discounted Cash Flow (DCF)
1. Forecast free cash flows for 5–10 years
2. Estimate a **terminal value** for the years after that
3. Discount everything back to today at the **cost of capital** (WACC)
4. Subtract net debt, then divide by the number of shares → value per share

`Value = Σ FCFₜ / (1 + r)ᵗ + Terminal value / (1 + r)ⁿ`

> A DCF is only as good as its assumptions. Small changes to the growth rate or discount rate swing the answer hugely, so always run **scenarios** (bear, base, bull). Aswath Damodaran's free classes are the gold standard here.

### 5.3 Special cases
- **Banks and NBFCs:** use P/B, ROA, NIM (net interest margin), GNPA/NNPA (bad loans), CASA ratio, capital adequacy
- **Cyclicals** (metals, autos): P/E is misleading at the peak and trough of the cycle. Use normalised earnings.
- **Loss-making growth companies:** focus on unit economics, cash runway and path to profit

## 6. Red flags checklist 🚩
- [ ] Rising **promoter pledging** of shares
- [ ] Frequent **auditor resignations** or qualified audit opinions
- [ ] Large **related-party transactions**
- [ ] Profits rising but **CFO weak**; receivables growing much faster than sales
- [ ] Constant equity dilution or a debt spiral
- [ ] Aggressive accounting changes, or many "exceptional items"
- [ ] Management hyping the stock price instead of the business
- [ ] Tiny, illiquid company suddenly in the news or pushed on Telegram/WhatsApp (possible pump-and-dump)

## 7. A simple FA workflow
1. Screen (e.g. on Screener.in: ROCE > 15%, debt/equity < 0.5, 5-year sales growth > 10%)
2. Read the last 2–3 annual reports and recent concall transcripts
3. Build a 10-year spreadsheet of revenue, profit, CFO, debt, ROCE
4. Write a **one-page investment thesis**: why it's good, what could go wrong, what it's worth
5. Decide a buy price, then track the thesis every quarter

---

## Read and watch
- 🎓 Zerodha Varsity, Module 3: **Fundamental Analysis**; later Module 15: **Sector Analysis** and Module 13: **Integrated Financial Modelling**
- 📘 *The Intelligent Investor* by Benjamin Graham (the edition with Jason Zweig's commentary)
- 📘 *One Up On Wall Street* by Peter Lynch
- 📘 *Financial Statements* by Thomas R. Ittelson (accounting made simple)
- 📘 *The Little Book of Valuation* by Aswath Damodaran
- 📘 *Coffee Can Investing* by Saurabh Mukherjea, Rakshit Ranjan & Pranab Uniyal (Indian context)
- 📘 *Financial Shenanigans* by Howard Schilit (spotting accounting tricks)
- 🎥 Aswath Damodaran's YouTube channel: valuation classes
- 📄 Berkshire Hathaway shareholder letters (free at berkshirehathaway.com/letters)

## Exercises
- [ ] Pick one company you use daily. Write half a page on its business model and moat.
- [ ] Download its last annual report. Find revenue, PAT, CFO, total debt and equity for 5 years.
- [ ] Calculate ROE, ROCE, D/E, operating margin and P/E. Compare with 2 peers.
- [ ] Build a simple 3-scenario DCF in a spreadsheet
- [ ] Write a one-page investment thesis (practice only, no money involved)

## Self-check
1. Why is cash flow from operations harder to manipulate than net profit?
2. What does high ROE with very high debt suggest?
3. Why is P/E a poor tool for valuing a steel company at the top of its cycle?
4. What is a moat? Give three examples of Indian companies with strong moats and explain why.
5. What's the margin of safety and why does it matter?

⬅️ [01-stock-market-basics.md](01-stock-market-basics.md) · ➡️ [03-technical-analysis.md](03-technical-analysis.md)
