# Bybit Hack Visualization — $1.5B Lazarus Group (DPRK)

Interactive D3.js visualization of the February 2025 Bybit hack — the largest crypto theft in history.

**[→ Live visualization](https://gonzih.github.io/solana-hack-viz)**

## What it shows

- **Sankey flow diagram** — how $1.5B moved from victim to attacker wallets to laundering infrastructure
- **Asset breakdown** — ETH, stETH, cmETH, mETH with proportional bars
- **Timeline** — sequence from dry runs (Feb 19) through drain (Feb 21) to ongoing laundering
- **Technique breakdown** — Safe{Wallet} UI compromise, blind signing, THORChain/eXch laundering

## Key Facts

| Field | Value |
|---|---|
| Date | February 21, 2025 |
| Amount | ~$1.43–1.5B |
| Attribution | Lazarus Group (DPRK / TraderTraitor) |
| Attack vector | Safe{Wallet} multisig frontend spoofing |
| ETH stolen | 401,346 ETH |
| Attacker wallet | `0x47666Fab8bd0Ac7003bce3f5C3585383F09486E2` |
| Victim wallet | `0x1Db92e2EeBC8E0c075a02BeA49a2935BcD2dFCF4` |
| Primary drain tx | `0xb61413c495fdad6114a7aa863a00b2e3c28945979a10885b12b30316ea9f072c` |

## Sources

- [Rekt News — Bybit Rekt](https://rekt.news/bybit-rekt/)
- [ZachXBT on-chain analysis](https://t.me/investigations/211)
- [Elliptic — Lazarus Group attribution report](https://www.elliptic.co/blog/lazarus-group-bybit-hack)
- [Metasleuth — attacker wallet trace](https://metasleuth.io/result/eth/0x47666Fab8bd0Ac7003bce3f5C3585383F09486E2)
- [Arkham Intel — Lazarus entity](https://intel.arkm.com/explorer/entity/7fb57cc1-fd8e-449f-bd4b-025a5a461e53)

## Tech

Pure D3.js v7 + d3-sankey. No build step. Single `index.html` file with all JS/CSS inline.
Structured data in `data/hack-data.json`.
