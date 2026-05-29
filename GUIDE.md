# Building a NIFTY Market-Analysis Agent — A Practical Guide

> **Status:** Design document. No code yet. Read this end-to-end, push back on anything you disagree with, then we'll open a separate implementation plan.

> **Disclaimer:** Educational project. This is not financial advice. Nothing in this guide or the eventual code constitutes a recommendation to buy or sell any security. You are responsible for your own trades.

---

## 1. What this agent is (and isn't)

**It is** a small, honest pipeline that:

1. **Ingests** Indian equity market data (starting with the NIFTY 50 index).
2. **Computes** well-known technical indicators on that data.
3. **Emits signals** when rule-based conditions fire (e.g., a moving-average crossover).
4. **Notifies** you — first in a CLI, later in a dashboard or chat.

**It is not:**

- An *executor*. It will never place an order. Not in v1, not in v2. If you eventually want execution, that's a separate, much more dangerous project with its own risk-management layer.
- *Financial advice*. The signals are mechanical outputs of arithmetic rules. Whether to act on them is your call.
- A *black-box ML model*. You should be able to look at any signal and trace exactly why it fired. Even when we add Claude as a "commentator" later, the underlying signals stay deterministic and inspectable.
- A *high-frequency / intraday tick* engine. We start with daily (end-of-day) bars. Intraday is Phase 4.

Calling out the non-goals matters because "trading agent" projects routinely balloon into half-finished bots that drain bank accounts. We're going to stay boring on purpose.

---

## 2. NIFTY / NSE primer for builders

If you've only ever consumed Indian markets as a retail trader, here are the parts that matter when you're writing code against them:

**Indices you might care about:**
- **NIFTY 50** — top 50 large-caps on NSE, free-float market-cap weighted. The default starting point. Yahoo symbol: `^NSEI`.
- **NIFTY Bank** — 12 banking large-caps. High-volatility cousin. Yahoo symbol: `^NSEBANK`.
- **Sensex** — 30 BSE stocks. Different exchange, different methodology. Ignore for now.

**Trading session (IST, Asia/Kolkata):**
- **Pre-open:** 09:00 – 09:15 (order matching, no continuous trading)
- **Continuous:** 09:15 – 15:30
- **Closing session:** 15:40 – 16:00 (after-market)
- **Muhurat trading:** ~1-hour symbolic session on Diwali evening
- The market is **closed on weekends** and on **NSE-published holidays** (typically 15–20/year, dates vary)

**Settlement:** Equity is **T+1** as of 2023. Useful to know but doesn't affect signal generation — only matters if you ever simulate cash flow.

**Lot sizes / circuits:** Index futures and options have lot sizes (NIFTY lot is currently 75, but it changes — don't hardcode). Stocks have **circuit limits** (price bands) that halt trading; your data may show flat bars when this happens.

**Symbol conventions across data sources:**

| Source | NIFTY 50 index | Reliance stock |
|---|---|---|
| Yahoo Finance / `yfinance` | `^NSEI` | `RELIANCE.NS` |
| NSE official / `jugaad-data` | `NIFTY 50` | `RELIANCE` |
| Zerodha Kite | `NIFTY` | `RELIANCE` |
| `nsepython` | `NIFTY 50` | `RELIANCE` |

The `.NS` suffix on Yahoo is for NSE listings; `.BO` is for BSE.

---

## 3. Two agent paradigms

There are two genuinely different ways to build the "brain" of the agent. They're not mutually exclusive — the best version uses both — but you should understand the tradeoffs.

### 3a. Classical rule-based

The agent computes indicators (moving averages, RSI, MACD, Bollinger bands, ...) and fires signals when threshold conditions hit (e.g., "20-SMA crosses above 50-SMA → golden cross").

- **Pros:** Reproducible. Cheap (no API calls). Easy to backtest. Easy to debug — you can point at any signal and say "this is why."
- **Cons:** Brittle. Doesn't synthesize context (news, macro, sentiment). Tuning thresholds invites overfitting.

### 3b. LLM-powered (Claude as analyst)

The agent feeds Claude a structured market snapshot — recent OHLCV, indicator values, headline summaries — and asks for a narrative analysis with cited evidence.

- **Pros:** Synthesizes heterogeneous inputs (price + news + macro). Produces human-readable rationale. Catches patterns rule-based systems miss.
- **Cons:** Non-deterministic (even with `temperature=0`, you'll see drift). API costs. Slow (seconds per call). Harder to backtest. Susceptible to plausible-sounding nonsense if you don't constrain the prompt carefully.

### Recommendation

**Start classical. Add Claude as a commentator layer in Phase 3.**

The classical layer produces the *signals* (the boolean "yes/no" decisions). The Claude layer produces the *commentary* (a paragraph explaining "here's what's happening in the market today; here's how it relates to your signals; here's what to watch tomorrow"). The signals don't depend on Claude, so the agent stays useful even if you're offline or the API is down.

Use Anthropic prompt caching aggressively when you add Claude — cache the system prompt and the slowly-changing context (recent news summaries, market regime indicators), and only the daily snapshot is uncached. This typically cuts cost by 80–90% on a daily-run agent.

---

## 4. Data sources for the Indian market — honest comparison

This is where most beginners waste a weekend, so here's the no-bullshit comparison.

| Source | Cost | Live? | Reliability | When to use |
|---|---|---|---|---|
| **`yfinance`** (`^NSEI`, `.NS`) | Free | ~15-min delayed | Good for EOD, occasional gaps | **Start here.** All of Phase 1 + 2. |
| **`jugaad-data`** | Free | EOD bhavcopy from NSE | Very clean historical | Backtests where you need clean data |
| **`nsepython`** | Free | Live quotes, option chain | Scrape-based, breaks every few months | Live option-chain data when you need it; expect to fix it |
| **Upstox API** | Free with demat | Live ticks | Good | Free path to real-time |
| **Zerodha Kite Connect** | ~₹2000/month + demat | Live ticks, WebSocket | Production-grade | Phase 4 when you want true intraday |
| **Alpha Vantage / Polygon / others** | Mixed | Mixed | Poor coverage of Indian market | Skip |

**For this project's MVP, use `yfinance`.** It's pip-installable, no API key, works on day one, and is good enough for daily-bar analysis. Don't argue with this. Optimize later.

**Caveats with `yfinance`:**
- Adjusted vs unadjusted closes — be deliberate about which you use; for backtests use adjusted to handle splits/dividends cleanly.
- Occasional missing days, especially around holidays. Validate your time series for gaps.
- Volume data for indices is meaningless (NIFTY 50 itself has no volume); only stock-level volume is real.

---

## 5. Architecture & tech stack

For the MVP, the architecture is intentionally boring:

```
+---------------------+      +------------------+      +-------------------+
|  Data Fetcher       | ---> |  SQLite Store    | ---> |  Indicator Engine |
|  (yfinance)         |      |  (OHLCV, signals)|      |  (pandas-ta)      |
+---------------------+      +------------------+      +-------------------+
                                                                 |
                                                                 v
                              +------------------+      +-------------------+
                              |  Notifier        | <--- |  Signal Generator |
                              |  (CLI / rich)    |      |  (rule thresholds)|
                              +------------------+      +-------------------+
                                                                 ^
                                                                 |
                                                        +-------------------+
                                                        | Claude (Phase 3)  |
                                                        | anthropic SDK +   |
                                                        | prompt caching    |
                                                        +-------------------+
```

Each box is a Python module with one responsibility. The arrows are function calls or DB reads — there's no event bus, no async queue, no microservices. You can run the whole thing as `python -m agent.cli` from the terminal.

### Library picks

- **Data fetching:** `yfinance`. Mature, free, no key.
- **DataFrame ops:** `pandas` (table-stakes). Add `numpy` for any numeric work.
- **Technical indicators:** **`pandas-ta`**. Pure Python, easy install. Avoid `TA-Lib` — it has C dependencies that are painful to install on macOS and CI.
- **Storage:** `sqlite3` (stdlib) for MVP. Wrap with `sqlalchemy` if you grow. Migrate to DuckDB later if analytical queries get heavy.
- **CLI:** `typer` for command structure + `rich` for pretty tables. Optional but makes the agent feel like a real tool from day one.
- **Scheduling (Phase 2+):** `APScheduler` with `Asia/Kolkata` timezone. Or just a system cron job — don't over-engineer.
- **LLM (Phase 3+):** `anthropic` Python SDK. Use Sonnet 4.6 for cost/quality balance, or Opus 4.7 if you want the strongest reasoning. **Enable prompt caching** on the system prompt and on the slow-changing context block.
- **Backtesting (Phase 2):** `vectorbt` (vectorized, fast, free tier) or `backtrader` (object-oriented, easier to reason about).
- **Dashboard (Phase 2):** `streamlit`. Fastest way to put a chart on a page.
- **Alerts (Phase 4):** `python-telegram-bot` for Telegram, `smtplib` for email.

### Project layout (when we get to coding)

```
StockTradingAgent/
├── GUIDE.md                  <- this file
├── pyproject.toml
├── README.md
├── src/agent/
│   ├── __init__.py
│   ├── data.py               <- yfinance fetcher + SQLite persistence
│   ├── indicators.py         <- pandas-ta wrappers (SMA, RSI, ...)
│   ├── signals.py            <- rule engine (crossovers, thresholds)
│   ├── notify.py             <- rich CLI output
│   └── cli.py                <- typer entry point
└── tests/
    ├── test_indicators.py
    └── test_signals.py        <- fixtures with known crossovers
```

---

## 6. Recommended MVP (one focused day)

The smallest thing worth building:

1. **Fetch** NIFTY 50 daily OHLCV via `yfinance` (`^NSEI`, last 2 years).
2. **Persist** to a SQLite table `prices(symbol, date, open, high, low, close, volume)`.
3. **Compute** three indicators: 20-day SMA, 50-day SMA, RSI(14).
4. **Generate signals:**
   - `golden_cross` — 20-SMA crosses above 50-SMA (bullish)
   - `death_cross` — 20-SMA crosses below 50-SMA (bearish)
   - `rsi_overbought` — RSI > 70 (potential reversal down)
   - `rsi_oversold` — RSI < 30 (potential reversal up)
5. **Display** the last 30 days of signals as a `rich` table in the terminal, with a "not financial advice" banner.
6. **Verify** by eyeballing a couple of crossovers against the same chart on TradingView. If they line up, you're done with the MVP.

What's deliberately **not** in the MVP:
- ❌ No LLM
- ❌ No live data
- ❌ No backtesting framework
- ❌ No dashboard
- ❌ No alerts
- ❌ No constituents beyond the NIFTY 50 index itself
- ❌ No options / derivatives

A one-day MVP that you actually finish beats a six-month MVP that you don't.

---

## 7. Roadmap beyond MVP

### Phase 2 — Expand and backtest
- Add NIFTY 50 constituents (50 more symbols).
- Add MACD, Bollinger Bands, ADX.
- Plug into `vectorbt` for proper backtesting — compute Sharpe, max drawdown, hit rate.
- Streamlit dashboard with one page per symbol.
- Persist signal history so you can audit "what did the agent say on date X."

### Phase 3 — Add Claude as analyst
- Daily snapshot generator: produces a structured JSON of {prices, indicators, recent signals, top news headlines from Moneycontrol/ET RSS}.
- `anthropic` SDK call with prompt caching on system prompt + a "market regime" block updated weekly.
- Output: a daily paragraph of natural-language analysis appended to the CLI / dashboard.
- Constraint the model: require it to cite specific indicators by value; reject responses without cited evidence.

### Phase 4 — Live data and alerts
- Switch one of the data paths to Zerodha Kite Connect (intraday ticks, WebSocket).
- Telegram bot that pings you when a signal fires intraday.
- Option-chain analytics: put-call ratio (PCR), max pain, OI buildup.
- Paper-trading layer — simulate fills against live prices, track a hypothetical portfolio. **Stop here.** Don't add live execution without serious risk-management work that's out of scope for this guide.

---

## 8. Risks, caveats, learning resources

### Things beginners get wrong

- **Look-ahead bias.** Using indicator values at time `t` that were computed with data from `t+1`. Always `shift(1)` your indicators before joining to signals. This is the single most common backtest fraud — usually unintentional.
- **Survivorship bias.** Today's NIFTY 50 is not 2015's NIFTY 50. The index reconstitutes regularly. If you backtest "buy NIFTY 50 stocks" using today's list against 10 years of data, you're implicitly only buying the winners that survived.
- **Data quality.** `yfinance` will sometimes hand you a Friday close on what your code thinks is Saturday. Cross-check periodically against NSE bhavcopy.
- **Overfitting.** "I tuned the RSI threshold from 70 to 73 and Sharpe jumped from 0.8 to 1.5." → You overfit. Always reserve an out-of-sample period (e.g., last 6 months) that you never touch during tuning.
- **Holidays and timezone.** NSE holidays vary year to year. Always store and compute in `Asia/Kolkata`. UTC will silently corrupt your bar timestamps.
- **Rate limits and scrapers.** Anything based on scraping (nsepython) will break. Add retries with exponential backoff. Cache aggressively.
- **"It works on history."** Past performance is famously not predictive. Treat backtested edge as a hypothesis, not a conclusion.
- **Not financial advice.** Print a banner in every CLI output, dashboard, and Telegram message. Future you will thank present you.

### Learning resources

- **Zerodha Varsity** — `zerodha.com/varsity`. Free, Indian-context, excellent. Start with the Technical Analysis and Futures Trading modules.
- **Book — Ernie Chan, *Algorithmic Trading: Winning Strategies and Their Rationale*.** Honest about what works and what doesn't.
- **Book — Tomasini & Jaekle, *Trading Systems*.** On building and validating rule-based systems.
- **QuantInsti EPAT blog** — Indian-focused practitioners; not all posts are great, but the good ones are very good.
- **NSE official archives** — `nseindia.com` for the bhavcopy (daily OHLC files) and the holiday calendar.
- **Kite Connect docs** — `kite.trade` — even if you don't use it yet, the API design is educational.

---

## What happens after you read this

1. You read this end-to-end and tell me what to change or push back on.
2. We open a new plan for the **MVP implementation** — scaffolding `pyproject.toml`, the four modules under `src/agent/`, and a small test suite.
3. We build the MVP, eyeball-verify the signals against TradingView, and commit.
4. Then — and only then — we talk about Phase 2.

No live money. No Phase 3 until Phase 2 backtests look honest. No Phase 4 until Phase 3 commentary is actually useful and not just plausible-sounding.

Boring on purpose. That's the whole strategy.
