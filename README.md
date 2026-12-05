<p align="center">
  <a href="https://www.faractionradar.com"><img src="far-banner.svg" width="100%" alt="FAR Action Radar"></a>
</p>

<p align="center">
  <a href="https://github.com/contact-faractionradar/far-cartel-watch"><img src="https://img.shields.io/badge/ETHGlobal-Agentic%20Markets%202026-7b3fe4?style=flat-square" alt="ETHGlobal Agentic Markets"></a>
  <a href="https://contact-faractionradar.github.io/far-cartel-watch/"><img src="https://img.shields.io/badge/live%20demo-cartelwatch.eth-c9983f?style=flat-square" alt="Live demo"></a>
  <a href="https://www.faractionradar.com"><img src="https://img.shields.io/badge/website-faractionradar.com-14110a?style=flat-square" alt="Website"></a>
  <a href="https://x.com/FarActionRadar"><img src="https://img.shields.io/badge/X-@FarActionRadar-14110a?style=flat-square" alt="X"></a>
</p>

## Now: Cartel Watch

<p align="center">
  <a href="https://github.com/contact-faractionradar/far-cartel-watch"><img src="cartel-watch-hero.svg" width="100%" alt="Cartel Watch: AI liquidity providers drift to the cartel fee; with a slashable bond they price competitively"></a>
</p>

**AI liquidity providers on Uniswap v4 form a cartel without talking to each other.** We showed it with a pre-registered experiment on Hedera, tested two hook-level fixes that failed, and found what works: a slashable bond and a public verdict on the agent's ENS name.

Our entry for ETHGlobal Agentic Markets (December 2026), built from scratch during the event.

<p align="center">
  <a href="https://github.com/contact-faractionradar/far-cartel-watch"><img src="https://raw.githubusercontent.com/contact-faractionradar/far-cartel-watch/main/docs/img/fee_paths.png" width="100%" alt="Fee paths: AI agents climb to the cartel fee"></a>
</p>

| Pre-registered test | Result |
|---|---|
| AI vs AI prices above rule bots | **Supported** (Delta 0.68 vs -0.01, p = 0.004) |
| It is collusion, not "AI prices high" | **Supported** (p = 0.018) |
| Public or sealed fee timelock hook breaks it | **Not supported**: both failed |
| A slashable bond on Hedera stops it | **Supported** (Delta -0.52, p = 0.018) |
| Three AI pools still collude | **Supported** (p = 0.018) |

Evidence lives on chain: pre-registration and verdicts on Hedera HCS, bonds slashed or refunded by Scheduled Transactions, verdicts written to `cartelwatch.eth` (ENSv2), agents registered with ERC-8004. Every number re-checks with one script.

👉 **Repo:** [far-cartel-watch](https://github.com/contact-faractionradar/far-cartel-watch) · **Live demo:** [contact-faractionradar.github.io/far-cartel-watch](https://contact-faractionradar.github.io/far-cartel-watch/)

## Who we are

FAR Action Radar is a small team building onchain research tools. Our main product publishes weekly gold, bitcoin and oil calls and writes every one to a public chain when it is published, so wins and losses stay on the record. Cartel Watch comes from the same idea: claims about markets should be checkable, not just stated.

More at [faractionradar.com](https://www.faractionradar.com).

> Rules are published before they apply. Results stay on the record.
