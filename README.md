# MarketPulse AI — iPhone-first v1.1

A mobile-first market research dashboard for Indian equity index charts and crypto market monitoring.

## Features
- Responsive mobile layout with bottom navigation.
- Public Binance spot market quotes and candle data (internet required).
- Rule-based EMA, RSI, MACD and ATR analysis.
- TradingView embedded Indian index charts.
- Local watchlist storage.
- Research assistant prototype that explains loaded technical signals.
- PWA manifest and service-worker shell cache.

## Run
Serve this folder over HTTP/HTTPS. For local development: `python -m http.server 8000`, then open `http://localhost:8000`.

## Install on iPhone
Host the folder on an HTTPS static host, open its URL in Safari, tap Share, then Add to Home Screen.

## Important data boundaries
- Crypto public data comes from Binance endpoints; availability may vary by region/network.
- Indian charts are TradingView embeds. This build does not provide licensed NSE/BSE historical data to the signal engine.
- The assistant is a local rule-based explainer, not a connected LLM.
- No price prediction model, broker execution, or push-alert backend is included.
- Signals are research indicators, not financial advice. Backtest and paper-trade before risking capital.
