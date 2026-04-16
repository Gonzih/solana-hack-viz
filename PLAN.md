# PLAN: Bybit $1.5B Lazarus Group Hack — D3 Visualization

## Task Restatement
Build a single self-contained `index.html` with D3.js Sankey flow diagram, timeline, and technique cards visualizing the Feb 21 2025 Bybit hack. Also create `data/hack-data.json` and a GitHub Pages deploy workflow.

## Research Summary (confirmed facts)
- **Attacker wallet**: `0x47666Fab8bd0Ac7003bce3f5C3585383F09486E2`
- **Victim cold wallet**: `0x1Db92e2EeBC8E0c075a02BeA49a2935BcD2dFCF4`
- **Primary drain tx**: `0xb61413c495fdad6114a7aa863a00b2e3c28945979a10885b12b30316ea9f072c`
- **Amounts**: 401,346 ETH ($1.11B) + 90,375 stETH ($250.8M) + 15,000 cmETH ($44M) + 8,000 mETH ($23.5M) ≈ $1.43B
- **Laundering**: eXch (mixer), Chainflip → Bitcoin, Thorchain liquidity; funds split across 40+ wallets
- **Attack**: Safe{Wallet} UI masking — signers blind-signed malicious contract upgrade with hidden sweepERC20()
- **Timeline**: Feb 19 dry runs → Feb 21 drain → Feb 22 laundering begins → Lazarus confirmed ~4h post-hack

## Approach Chosen
Single `index.html` with all JS/CSS inline. D3 v7 + d3-sankey loaded from CDN.

## Files to Touch
- `PLAN.md` (this file)
- `TODO.md`
- `index.html` — main visualization
- `data/hack-data.json` — raw structured data
- `.github/workflows/pages.yml` — GitHub Pages deploy
- `README.md` — update with live link

## Risks
- d3-sankey CDN availability — use unpkg fallback
- Sankey node ordering — must be left-to-right manually
