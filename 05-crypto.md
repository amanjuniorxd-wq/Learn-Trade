# 05 · Crypto: Blockchain, Bitcoin, Ethereum & Crypto Markets

**Phase 3 · Weeks 16–18 · Goal:** understand how blockchains and cryptocurrencies actually work (the technology, not just the price), how crypto markets differ from stock markets, the major risks and scams, and how crypto is treated in India.

> Crypto is **extremely volatile**, mostly **speculative**, and has **no cash flows** to value it with (unlike stocks). Price drops of 70–80% have happened repeatedly in past cycles. Learn it, but size any exposure as money you could lose entirely.

---

## 1. The problem Bitcoin solved
How do strangers on the internet agree on **who owns what** without a bank in the middle?
Bitcoin (2008 whitepaper by the pseudonymous **Satoshi Nakamoto**; network launched in **January 2009**) combined:
- **Digital signatures** (public/private key cryptography) to prove ownership
- **A shared ledger** (the blockchain) that everyone can verify
- **Proof of Work** to make rewriting history very expensive
- **Economic incentives** (block rewards and fees) to keep miners honest

📄 Read the [Bitcoin whitepaper](https://bitcoin.org/bitcoin.pdf) (9 pages).
🎥 Watch 3Blue1Brown, *But how does bitcoin actually work?* (link in [youtube-and-courses.md](youtube-and-courses.md)).

## 2. Blockchain fundamentals
| Concept | Meaning |
|---|---|
| **Hash function** | A one-way fingerprint of data (Bitcoin uses SHA-256) |
| **Block** | A batch of transactions + the previous block's hash, which links them into a chain |
| **Node** | A computer that stores and verifies the blockchain |
| **Consensus** | How nodes agree on the valid chain |
| **Proof of Work (PoW)** | Miners spend computing power to propose blocks (Bitcoin) |
| **Proof of Stake (PoS)** | Validators lock up coins as collateral to propose blocks (Ethereum since "The Merge" in Sept 2022) |
| **Public key / address** | Like an account number you can share |
| **Private key / seed phrase** | Like the master password. **Whoever has it controls the funds.** |

## 3. Bitcoin specifics
- **Fixed maximum supply: 21 million BTC**
- **Halving:** the block reward halves every 210,000 blocks (about every 4 years). The most recent was in **April 2024**.
- Supporters call it "digital gold" (scarce, censorship-resistant). Critics point to volatility, energy use, and the fact that it produces no income.

## 4. Ethereum and smart contracts
- **Ethereum** is a programmable blockchain: **smart contracts** are code that runs on-chain.
- It enables tokens (ERC-20), NFTs (ERC-721), DeFi, DAOs, and much more.
- **Gas fees** pay for computation. **Layer 2s** (rollups) bundle transactions to cut costs.

## 5. The crypto landscape
| Category | Examples | Notes |
|---|---|---|
| Store of value | Bitcoin | Largest by market cap |
| Smart-contract platforms | Ethereum, Solana, others | Compete on speed, cost, decentralisation |
| **Stablecoins** | USDT, USDC | Pegged to the US dollar. Only as safe as the reserves behind them (the algorithmic TerraUSD collapsed in May 2022) |
| DeFi | Decentralised exchanges, lending protocols | Smart-contract risk, hacks |
| Meme coins | Countless | Pure speculation. Most go to zero |
| CBDC | India's **e₹ (digital rupee)** from the RBI | A central-bank currency, *not* a cryptocurrency |

## 6. How crypto markets work
- They trade **24/7/365**, across many exchanges worldwide.
- **Centralised exchanges (CEX):** the company holds your coins ("not your keys, not your coins").
- **Decentralised exchanges (DEX):** you trade from your own wallet via smart contracts.
- **Wallets:** *hot* (connected to the internet: apps, browser extensions) vs *cold/hardware* (offline, safer for larger amounts).
- **Market drivers:** global liquidity and interest rates, ETF flows (the US approved spot Bitcoin ETFs in January 2024), regulation, the halving cycle, leverage and liquidations, sentiment.
- **On-chain data:** exchange inflows/outflows, active addresses, holder behaviour (tools like Glassnode, blockchain explorers).
- **Crypto derivatives:** perpetual futures with very high leverage are common on offshore exchanges. **Liquidations wipe out leveraged traders constantly.**

## 7. Valuation: the hard part
There are no earnings or cash flows, so people use proxies: network adoption, transaction volume, developer activity, tokenomics (supply schedule, unlocks, insider allocation), stock-to-flow (controversial). **Be very sceptical of any "price target".**

## 8. Risks and famous failures 🚩
| Event | Lesson |
|---|---|
| **Mt. Gox** (2014) | Exchange collapse; customer coins lost |
| **Terra/LUNA** (May 2022) | Algorithmic stablecoin death spiral; tens of billions of dollars wiped out |
| **FTX** (Nov 2022) | Exchange fraud; customer funds misused |
| **WazirX hack** (July 2024) | A major Indian exchange lost a large share of user funds in a hack |

**Common scams:** fake exchanges and apps, "guaranteed return" schemes, pump-and-dump Telegram groups, rug pulls, phishing for seed phrases, fake celebrity giveaways, romance or "pig-butchering" investment scams.

> 🔐 **Never share your seed phrase. No real support agent will ever ask for it.**

## 9. Crypto in India (as of Nov 2026)
- **Legal status:** buying, selling and holding crypto isn't banned, but crypto is **not legal tender**, and there is **no comprehensive crypto law** yet. RBI has repeatedly expressed concerns.
- **AML oversight:** crypto platforms ("VDA service providers") have been under the **Prevention of Money Laundering Act (PMLA)** since March 2023 and must **register with FIU-IND**. FIU-IND has acted against unregistered offshore exchanges. **Check that a platform is FIU-registered before using it.**
- **Tax** (unchanged in Budget 2026; carried into the new Income-tax Act 2025, effective 1 April 2026):
  - **Flat 30% tax** (plus cess and any surcharge) on gains from transferring "Virtual Digital Assets", whatever your income slab or holding period
  - **No deductions** except cost of acquisition
  - **Losses can't be set off** against other income or carried forward
  - **1% TDS** on transfers above annual thresholds (₹50,000, or ₹10,000 in specified cases)
  - **Gifts of crypto** can be taxable for the receiver
  - Report in **Schedule VDA** of your ITR
- 👉 Because of 30% tax + 1% TDS + no loss set-off, **frequent crypto trading in India is structurally expensive**.

## 10. A sensible approach to learning crypto
1. Learn the tech first: whitepaper, 3Blue1Brown, *Mastering Bitcoin*
2. If you buy at all, use **small amounts** on an **FIU-registered** exchange
3. Practise wallet security with a tiny amount: send to your own wallet, back up the seed phrase **offline**
4. Avoid leverage, meme coins and anything promising returns
5. Keep records of every transaction for tax

---

## Read and watch
- 📄 [Bitcoin whitepaper](https://bitcoin.org/bitcoin.pdf) by Satoshi Nakamoto
- 📘 *Mastering Bitcoin* by Andreas M. Antonopoulos (& David A. Harding, 3rd ed.), technical
- 📘 *The Internet of Money* by Andreas M. Antonopoulos (beginner-friendly talks)
- 📘 *Digital Gold* by Nathaniel Popper (history of Bitcoin)
- 📘 *The Bitcoin Standard* by Saifedean Ammous (strongly pro-Bitcoin; read critically)
- 📘 *Number Go Up* by Zeke Faux (a critical look at the crypto boom)
- 📘 *Going Infinite* by Michael Lewis (FTX)
- 🌐 [ethereum.org/learn](https://ethereum.org/en/learn/)
- 🎥 3Blue1Brown; Andreas Antonopoulos; Whiteboard Crypto; Simply Explained (see [youtube-and-courses.md](youtube-and-courses.md))

## Exercises
- [ ] Read the Bitcoin whitepaper. Summarise each section in 2 lines.
- [ ] Use a block explorer to look at a real Bitcoin block: find its hash, previous hash and transaction count
- [ ] Explain the difference between PoW and PoS to a friend
- [ ] Calculate the tax on a ₹1,00,000 crypto gain in India (30% + 4% cess). Then note why a ₹50,000 loss on another coin doesn't reduce it.
- [ ] List 5 red flags of a crypto scam

## Self-check
1. Why is a private key more important than a password?
2. What happens at a Bitcoin halving?
3. How is a stablecoin supposed to hold its peg, and how can it fail?
4. Why can't crypto losses offset gains in India?
5. Why does FIU-IND registration matter when choosing an exchange?

⬅️ [04-derivatives-futures-options.md](04-derivatives-futures-options.md) · ➡️ [06-gold-silver-commodities.md](06-gold-silver-commodities.md)
