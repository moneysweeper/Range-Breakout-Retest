# Range Breakout Retest

A Korean BTC/USDT dashboard based on the five supplied strategy videos. It displays Binance public candles, checks a recent completed-candle range breakout, and refreshes market data every 10 seconds while the page is open.

## Run locally

Open `index.html` in a modern browser with internet access. The page loads Lightweight Charts from unpkg and BTC/USDT candles from Binance's public market-data API.

## GitHub Pages deployment

The workflow at `.github/workflows/deploy.yml` deploys the site whenever code is pushed to `main` and supports manual runs. In the GitHub repository, enable Pages with **GitHub Actions** as the build and deployment source. The published address will use the form `https://<owner>.github.io/<repository>/`.

## Video-derived strategy outline

1. Mark a higher-timeframe range and inspect the 5-minute chart.
2. Wait for a fully completed candle to close beyond the range.
3. Look for a retest of the broken boundary and confirmation in the breakout direction.
4. Check for an order-block or reversal-candle confluence. Skip unclear setups or moves that do not retest.
5. Define invalidation and risk before entry. The videos show +2R / -1R examples; these are not verified performance data.

The dashboard calculates its displayed range from the 12 completed candles before the current candle. Retest and order-block checks are simplified visual prompts, not a complete automated model. The page is educational and is not trading advice.
