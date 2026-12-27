---
title: "Coinbase Confirms Christmas Day Deposit Bug Behind Roughly $86 Million Corporate Loss"
author: "techob"
createdAt: "2026-12-27T07:48:36.100Z"
---

On Christmas morning, attackers exploited a deposit-processing bug at Coinbase to withdraw corporate funds before the exchange detected and patched the flaw. Coinbase confirmed the incident later on December 25, stating that no customer funds were affected and that attackers did not gain access to internal systems or accounts.

In public posts on X, Coinbase Chief Security Officer Jeff Lunglhofer described the stolen amount as "a small amount of our corporate cash" and said the company is working to recover the funds and pursue those responsible. Coinbase has not publicly confirmed the exact dollar figure or released technical details of the vulnerability.

Independent onchain trackers, however, place the withdrawals between $80 million and $86 million. An analysis by The Block across Ethereum, Base, Arbitrum, and Optimism confirmed 43 wallets withdrawing roughly $81.4 million in USDC and $5 million worth of Coinbase's wrapped bitcoin token, cbBTC. BleepingComputer cited Lookonchain reporting that 40 potentially linked wallets withdrew more than 80 million USDC and 115.5 cbBTC (worth about $5.76 million at the time). Most of those proceeds were quickly swapped via CoW Protocol into 41,791 ETH and 18.68 million DAI, and according to The Block, the swapped assets had not moved as of December 26.

Researchers also flagged signs of possible advance preparation, though Coinbase has not confirmed the link. Pseudonymous investigator r00k identified two wallets later used in the theft that withdrew roughly $150,000 on December 20 and $400,000 on December 23, following an automated pattern of repeatedly pulling 99% of newly credited balances. Separately, Delta Team found that 32 of 35 traced wallets had received small Coinbase withdrawals stretching back to August 13.

### Why It Matters

Even without a traditional system intrusion or compromised credentials, a business-logic flaw in deposit crediting can move tens of millions of dollars within hours. The contrast between Coinbase's description and its recent earnings illustrates the scale of the hit: the estimated $86 million loss represents roughly 1% of the $8.6 billion in cash and cash equivalents Coinbase held as of September 30, 2026, according to its quarterly filing cited by BleepingComputer, yet it exceeds the company's $61.7 million operating income for the third quarter, per The Block. (Coinbase reported $719 million in net income that quarter, driven by a $715 million gain on crypto investments, and a $34.9 million net loss across the first nine months of 2026.)

The laundering path also highlights the limits of onchain recovery. Moving out of USDC into native ETH and DAI makes issuer-level freezes much harder once swaps settle. Darcy Niu, a vice president at security firm Salus, said the firm coordinated with Bybit to freeze about 604,095 USDC sent to Bybit deposit addresses linked to the attacker, though Bybit had not publicly confirmed the freeze as of December 26.

The incident caps a severe year for crypto platform security. It arrived two months after hackers stole roughly $6.3 billion from Binance, pushing 2026 thefts from crypto exchanges and services to nearly $9 billion—more than triple 2025's total, according to Chainalysis data cited by The Block. It also followed Coinbase's disclosure earlier in the week of a separate data breach at identity verification vendor AU10TIX.

### Who It Affects

Coinbase says customers' balances and operations remain unaffected, though shareholders face potential balance-sheet impact—while U.S. stock markets were closed for Christmas, Hyperliquid's perpetual contract tracking Coinbase stock fell roughly 5% after confirmation of the exploit, compared with a 2% dip in bitcoin. More broadly, the incident serves as a warning for crypto exchanges, custodians, and fintech platforms that credit balances from external deposits and permit rapid cross-chain withdrawals.

### What to Watch Next

- **Disclosure and post-mortem:** Whether Coinbase confirms the exact loss figure, clarifies if the earlier August and December withdrawals exploited the same bug, and shares technical details of the patch.
- **Asset recovery and enforcement:** Whether Bybit confirms the reported USDC freeze and whether any further funds are intercepted or tied to law enforcement action.
- **Market reaction:** How Coinbase shares (COIN) react when U.S. equity markets reopen after the holiday weekend.

### Sources

- [The Block](https://www.theblock.co/news/business/2026-12-26-coinbase-loses-86-million-more-than-last-quarters-operating-income-to-christmas-day-hack-onchain-data-457852)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals/)
- [RedEye Security](https://threat-intelligence.redeyesecurity.com/blog/coinbase-christmas-day-deposit-bug-exploit-2026)
