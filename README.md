# PRR Stock Scanner

A single-file day/swing-trade stock scanner that runs entirely in your browser. It blends a
**quantitative screen** (relative volume, RSI-14, SMA-50/200 trend alignment, Bollinger %B,
5-day momentum, ATR) with **qualitative catalysts** (news keywords, SEC Form-4 open-market
insider buying, analyst grades, upcoming earnings) into a 0-100 composite score, then buckets
candidates into **Day-Trade**, **Swing-Trade**, and **Reversal-Watch** lists.

**Live app:** enable GitHub Pages on this repo (Settings → Pages → Deploy from branch → `main` / root),
then open `https://<your-username>.github.io/PRR-Stock-Scanner/`

## Setup

1. Get a free API key from [Financial Modeling Prep](https://financialmodelingprep.com) (Dashboard → API Keys).
2. Open the app, expand **Scan settings**, paste the key, click **Save**. The key is stored only in
   your browser's `localStorage` — it never leaves your machine except in requests to FMP.
3. Click **Run Scan**.

Free-tier FMP keys cover quotes, history, and news; some endpoints (movers, screener,
price targets) may require a paid plan — the scanner degrades gracefully and skips what it can't fetch.

## What the score means

| Component | Points | Signal |
|---|---|---|
| Relative volume (RVOL vs 20-day avg) | 25 | Institutional interest / liquidity |
| Trend alignment (price vs SMA50 vs SMA200) | 25 | Trend structure |
| RSI(14) positioning | 20 | Momentum zone |
| Bollinger %B | 15 | Statistical stretch |
| 5-day momentum | 15 | Directional drive |

Top-ranked tickers get a catalyst deep-check (news 40, insider buys 35, analyst grade 15,
earnings proximity 10). Composite = 60% quant + 40% catalyst. Every score comes with a
plain-English "Why this score" breakdown, plus estimated price ranges (±1 ATR daily,
±ATR·√5 weekly, Bollinger band, and analyst 12-month target range).

## Files

- `index.html` — standalone app (deploy this; bring your own FMP key)
- `cowork-artifact/stock_scanner.html` — variant for Anthropic Cowork (uses the FMP MCP connector instead of an API key)

## Disclaimer

**Not financial advice.** This tool mechanically surfaces candidates from public market data.
It knows nothing about your finances and is frequently wrong, as is all technical analysis.
Data may be delayed. Verify everything in your broker before risking money.
