# Market Watch

A personal investing dashboard — live market data, news, portfolio tracking, and educational content. **Not investment advice.**

Single-file static HTML, no build step, no API keys.

## Features

- **Dashboard** — Live watchlist of stocks, ETFs, and crypto with prices, % change, and sparklines. Auto-refreshes every 30s–15min. Plus 8 major benchmarks (S&P 500, Nasdaq, Dow, Russell 2000, VIX, Gold, Crude Oil, 10-Yr Treasury).
- **News** — Live RSS from CNBC (general), Google News (filtered to your watchlist), or CoinDesk (crypto).
- **Portfolio** — Add holdings (qty + cost basis), see live value, P/L, return %, and an allocation doughnut chart.
- **Learn** — 12 foundational investing concepts (diversification, compounding, dollar-cost averaging, etc.).
- **Tools** — Compound growth calculator, live FX rates, glossary.

State (watchlist + portfolio) persists in `localStorage` — no account, nothing sent anywhere except the public data APIs.

## Data sources

- **Stocks / ETFs / indices** — Yahoo Finance via a CORS proxy chain (corsproxy.io, codetabs, allorigins)
- **Crypto** — CoinGecko public API
- **News** — CNBC RSS, Google News RSS, CoinDesk RSS
- **FX rates** — open.er-api.com

All free, no API keys required.

## Run locally

It's a single HTML file. Either:

```sh
python3 -m http.server 3457
# then open http://localhost:3457/
```

Or just open `index.html` in your browser directly (some proxy fetches may work less reliably from `file://`).

## Deploy

Drop `index.html` on any static host: Vercel, Netlify, GitHub Pages, Cloudflare Pages — all free.

## Disclaimer

This dashboard shows market data, news, and educational content for informational purposes only. Nothing here is a recommendation to buy, sell, or hold any security. Prices may be delayed or inaccurate. Always do your own research and consider consulting a licensed financial advisor before making investment decisions.
