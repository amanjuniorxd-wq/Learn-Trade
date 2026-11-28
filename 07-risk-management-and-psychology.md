# 07 · Risk Management & Trading Psychology

**Phase 4 · Weeks 19–21 (and for as long as you trade) · Goal:** learn the maths and the mindset that separate traders who survive from traders who blow up. **This is the most important module in the roadmap.**

> Amateurs think about how much they can make. Professionals think about how much they can lose.

---

## 1. The maths of losing
| Loss | Gain needed to get back to even |
|---|---|
| −10% | +11.1% |
| −20% | +25% |
| −30% | +42.9% |
| −50% | **+100%** |
| −75% | +300% |
| −90% | +900% |

Big losses are mathematically hard to recover from. **Your first job is to avoid large drawdowns.**

## 2. Position sizing: the core skill

### The 1% rule
Risk **no more than 1% (at most 2%) of your trading capital on any single trade**.
"Risk" here means *what you lose if your stop-loss is hit*, **not** the size of the position.

### Formula
```
Position size (shares) = (Capital × Risk %) ÷ (Entry price − Stop-loss price)
```

**Example:**
- Capital ₹2,00,000; risk 1% = ₹2,000
- Entry ₹500, stop-loss ₹480 → risk per share = ₹20
- Position size = 2,000 ÷ 20 = **100 shares** (₹50,000 position)
- If the stop is hit, you lose about ₹2,000 (plus costs). That's 1%. You live to trade again.

With a 1% risk per trade, even **10 losses in a row** only take you down about 10%.

### ATR-based stops
Set your stop at **1.5–2 × ATR** away from entry so normal day-to-day noise doesn't knock you out. Then size the position with the formula above.

## 3. Expectancy: does your system make money?
```
Expectancy per trade = (Win rate × Average win) − (Loss rate × Average loss)
```
**Example:** win rate 40%, average win ₹3,000, average loss ₹1,500
→ (0.4 × 3,000) − (0.6 × 1,500) = 1,200 − 900 = **+₹300 per trade**

- You **don't** need a high win rate. You need a positive expectancy *after costs*.
- **R-multiples:** express each result in units of initial risk (R). A trade that risked ₹2,000 and made ₹5,000 = +2.5R.
- **Risk-reward ratio:** aim for setups where the potential reward is at least 2× the risk. But a realistic win rate matters just as much.

| Win rate | Minimum reward:risk needed to break even (before costs) |
|---|---|
| 25% | 3 : 1 |
| 33% | 2 : 1 |
| 50% | 1 : 1 |
| 60% | 0.67 : 1 |

## 4. Portfolio-level risk rules (examples)
- [ ] Max risk per trade: **1%**
- [ ] Max total open risk across all trades: **5–6%**
- [ ] Max daily loss: **2–3%** → stop trading for the day
- [ ] Max monthly drawdown: **6–10%** → stop and review the system
- [ ] Don't stack several highly correlated positions (e.g. 4 bank stocks counts as 1 big bet)
- [ ] No averaging down on losing trades
- [ ] Respect gap risk: overnight and weekend positions can open far beyond your stop

## 5. Drawdowns and risk of ruin
- **Drawdown** = the fall from a peak in your account value. Every system has them; plan for them.
- **Risk of ruin** rises sharply as risk per trade rises. Risking 10% per trade can wipe out a positive-expectancy system through a normal losing streak.
- **Leverage magnifies everything**, including your mistakes.

## 6. Trading psychology

### Common cognitive biases
| Bias | How it hurts you |
|---|---|
| **Loss aversion** | Losses hurt about twice as much as equal gains feel good, so you hold losers and cut winners |
| **Disposition effect** | Selling winners too early, keeping losers too long |
| **Confirmation bias** | Only seeing information that supports your trade |
| **Overconfidence** | Over-trading and oversizing after a few wins |
| **Recency bias** | Assuming the last few days or trades predict the future |
| **Anchoring** | Fixating on your buy price or a past high |
| **Herding / FOMO** | Chasing moves because everyone else is |
| **Sunk-cost fallacy** | "I've lost so much, I can't sell now" |
| **Gambler's fallacy** | "After 5 losses, I'm due for a win" |

### Emotional traps
- **Revenge trading:** trying to win back a loss immediately, usually with a bigger size
- **Tilt:** trading emotionally after a bad loss or a big win
- **Boredom trading:** taking low-quality trades because nothing is happening

### Practices that help
1. **Write your plan before the market opens**; trade only the plan
2. **Use hard stop-loss orders**, not mental stops
3. **Size small enough** that a loss doesn't upset you emotionally
4. **Keep a journal** with your emotions recorded, not just the numbers
5. **Review weekly** (see [templates/trading-journal.md](templates/trading-journal.md))
6. **Take breaks** after hitting your daily loss limit or after a big win
7. **Think in probabilities:** any single trade is random; your edge shows up over 100+ trades
8. Look after the basics: sleep, exercise and a life outside the charts all affect decisions

## 7. The trading plan (write yours)
```
1. Why I trade & my goals (realistic!)
2. Capital allocated to trading (and why I can afford to lose it)
3. Markets & instruments I trade (and those I don't)
4. My setups (entry rules, with screenshots)
5. Exit rules: stop-loss, targets, trailing
6. Position sizing rules
7. Risk limits: per trade / day / week / month
8. Daily routine: pre-market, during market, post-market
9. Journal & review process
10. Conditions under which I STOP trading and re-evaluate
```

## 8. The honest truth about trading as a career
- Most people who try short-term trading do not make consistent profits, as SEBI's studies of F&O (see module 04) show.
- Treat the first **1–2 years as tuition**: small size, focused on process, not profits.
- **Long-term investing + a small, disciplined trading allocation** is the realistic path for most people.
- Courses, signals and "mentors" that promise fixed monthly returns are red flags.

---

## Read and watch
- 📘 *Trading in the Zone* by Mark Douglas (the classic on trading psychology)
- 📘 *The Disciplined Trader* by Mark Douglas
- 📘 *Thinking, Fast and Slow* by Daniel Kahneman (behavioural biases)
- 📘 *Fooled by Randomness* by Nassim Nicholas Taleb
- 📘 *The New Trading for a Living* by Dr. Alexander Elder (psychology + method + money management)
- 📘 *Trade Your Way to Financial Freedom* by Van K. Tharp (expectancy, position sizing)
- 📘 *Market Wizards* by Jack D. Schwager (interviews with top traders; notice how much they all stress risk control)
- 📘 *Reminiscences of a Stock Operator* by Edwin Lefèvre
- 🎓 Zerodha Varsity, Module 9: **Risk Management and Trading Psychology**, and Module 12: **Innerworth – Mind over Markets**

## Exercises
- [ ] Write your full trading plan using section 7
- [ ] Build a position-size calculator in a spreadsheet (inputs: capital, risk %, entry, stop)
- [ ] Simulate 100 trades with a 40% win rate and 2R wins using random numbers (spreadsheet `RAND()` or Python). Run it 10 times and note the worst losing streak and the max drawdown.
- [ ] Repeat the simulation risking 1%, 5% and 10% per trade. Compare final balances and drawdowns.
- [ ] List the 3 biases you think affect you most, and one rule to counter each

## Self-check
1. How much do you need to gain to recover from a 50% loss?
2. Calculate position size: capital ₹1,00,000, risk 1%, entry ₹250, stop ₹240.
3. Can a system with a 35% win rate be profitable? How?
4. What is revenge trading and how do you stop it?
5. Why should risk be decided before entering a trade?

⬅️ [06-gold-silver-commodities.md](06-gold-silver-commodities.md) · ➡️ [08-india-regulation-and-tax.md](08-india-regulation-and-tax.md)
