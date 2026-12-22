# StockX: a trading assistant that tests its own ideas

> **Showcase only.** This repository shows the project with screenshots and a description. The source code is in a private repository and is **not** published here. See [Source code and usage](#source-code-and-usage).

StockX is a local web app I designed and built for learning to trade US shares with **paper money**. It shows tested setups with an entry, stop and size, live charts, what the market did after each headline, and planning tools. You make every decision.

Most trading ideas fail when they are tested properly, and StockX says so on screen. Each strategy page shows why an idea passed or did not.

![Today page with the market drawn as a 3D city](screenshots/01-today.jpg)

## Highlights

- **Market as a 3D city**: 97 large US stocks drawn as towers. Taller means a bigger move today, and clicking a tower opens the stock.
- **Live trading page**: streaming prices, candles with VWAP and EMA, key price levels, a draggable stop and target, and position sizing based on risk.
- **Honest strategy research**: rules picked on 2005 to 2015 and judged on 2016 to 2026, with costs. Results that did not pass are shown next to the ones that did.
- **Strategy lab**: build a strategy or your own indicator from a formula, then test it on past data.
- **Eight planning tools**: stock X-ray, target-or-stop odds, risk simulator, comparison, overlap, crash test, real costs, and a savings planner in rupees.
- **News with price reaction**: how far SPY moved in the 30 minutes after each headline.
- **Replay and journal**: trade a past day bar by bar, then review your habits.
- **AI desk**: optional market briefs, stock explanations and trade checks. It runs only when you press a button.

## Screenshots

### Trade: live chart, watchlist, safety checks and paper order ticket
![Trade](screenshots/02-trade.jpg)

### Scanner: 97 large US stocks by strength, volume, gaps, dips and highs
![Scanner](screenshots/03-scanner.jpg)

### Strategy lab: readable rules, tested on past data
![Strategy lab](screenshots/04-strategy-lab.jpg)

### Growth race: 23 ideas against SPY, and why none passed every mark
![Growth race](screenshots/05-growth-race.jpg)

### Risk simulator: 4,000 simulated accounts from one trading edge
![Risk simulator](screenshots/06-risk-simulator.jpg)

### Crash test: a mix of holdings replayed through past crashes
![Crash test](screenshots/07-crash-test.jpg)

### News: headlines with the price move that followed, and this week's events
![News](screenshots/08-news.jpg)

### Replay: a past day, one bar at a time
![Replay](screenshots/09-replay.jpg)

### AI desk: questions and ready-made tasks, with a clear note on what is sent
![AI desk](screenshots/10-ai-desk.jpg)

*The screenshots use a fresh demo account with $1,000 of paper money.*

## What the tests found

- One rule passed: buying sharp dips in funds above their 200-day average and holding for about three days. It was profitable from 2016 to 2026, but made less than simply holding SPY, with smaller falls. It is also sensitive to costs.
- 37 well-known portfolio strategies and 142 single-stock and same-day versions were also tested. None passed.
- None of 23 growth ideas passed every mark. Two came close and are being tracked live.

## Tech

| Area | What it uses |
|---|---|
| Backend | Python with NumPy, and no web framework |
| Storage | SQLite for price bars, JSON files for the journal and live records |
| Frontend | Plain JavaScript, HTML and CSS, with TradingView Lightweight Charts for the price charts |
| Data | Yahoo Finance, optional Alpaca paper account, Google News, Forex Factory events, Federal Reserve dates |
| AI | Optional: Gemini or Claude |
| Testing | 127 automated tests |

About 8,700 lines of Python: roughly 4,300 for the app, 3,000 for the research and 1,500 for the tests.

## Source code and usage

The source code is **private** and is not part of this repository.

© 2026 Aaryyan Bahl. All rights reserved. No license is granted to copy, modify, distribute or use this project, its screenshots or its design. See [LICENSE](LICENSE).

If you're a recruiter or hiring manager and want a walkthrough or a live demo, contact me on [LinkedIn](https://www.linkedin.com/in/aaryyan-bahl) or through my GitHub profile.

*StockX gives general information, not personal financial advice. Past results do not promise future ones. This is a personal project, not affiliated with or endorsed by the StockX marketplace, Yahoo, Alpaca, TradingView or any other company named here.*
