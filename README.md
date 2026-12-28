# DOE Nation

Static, read-only multi-chain receive page: https://mrbooyaka.github.io/receive/

- `index.html` — the page (HTML/CSS/JS, no build step, no external requests)
- `addresses.json` — the only file to edit when addresses change
- `qrcode.js` — vendored [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT, Kazuhiko Arase), renders QR codes locally in the browser

## Networks (10 pills)

Bitcoin (default), Cardano, Solana, Arbitrum, Base, Avalanche, BNB Chain, Zcash, XRPL, Stellar.
Arbitrum, Base, Avalanche C-Chain and BNB Chain share one dedicated EVM front-door address.

## Updating addresses

1. Edit `addresses.json` and replace each `address` with the dedicated public front-door receive address for that network.
2. Update the matching fallback config inside `index.html` (`<script id="fallback-config">`) so the page still works when opened directly as a file.
3. Commit to `main`. GitHub Pages redeploys automatically.

Public receive addresses only. Never commit private keys, seed phrases, or private wallet addresses.
