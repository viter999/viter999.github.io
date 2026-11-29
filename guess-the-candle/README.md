# Guess the Candle

A small browser trading game. Real BTC 15-minute candles from 2024 are replayed with the date hidden. Go long or short, start with $100, and try to finish with more money than the bot.

**Play:** https://viter999.github.io/guess-the-candle/

## Bots
- **Coin Flip (Easy)**: copies your timing, size and exits, but picks long or short with a coin flip.
- **Trend Follower (Moderate)**: trades on its own with a 20/50 moving-average trend rule.
- **The Insider (Professional)**: cheats. Every 33 candles it peeks at the next 10 and trades that way, with 20x leverage on every 3rd trade.

## Features
Full (300 candles) and Sprint (100) modes, a daily challenge with the same candles for everyone, missions, badges, grades, news flashes and sound. Scores are saved in your browser only. No accounts, no tracking.

## Data
Binance BTCUSDT perpetual 15-minute candles, 1 Jan to 31 Dec 2024 (35,136 candles), from Binance's public market data. The price path inside each candle is simplified.

## Run locally
Open a terminal in this folder and run `python -m http.server`, then visit http://localhost:8000. (Opening `index.html` directly won't load the data file.)

## Note
A game, not financial advice. No real money is involved.

## License
MIT
