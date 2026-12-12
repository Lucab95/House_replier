# House Replier

**An AI agent that hunts rental listings in the Netherlands and replies to landlords before anyone else does.**

In the Dutch rental market, good apartments get dozens of replies within minutes. I built this to win that race, and it got me my apartment in Rotterdam.

## How it works

```
Pararius search pages ──► scraper (requests + BeautifulSoup, JSON-LD parsing)
                              │
                              ▼
                       SQLite: is this listing new?
                              │ yes
              ┌───────────────┼────────────────┐
              ▼               ▼                ▼
      Telegram alert    LLM screening     Selenium auto-reply
      (instant push)    (fits my rules?)  (fills the agent's contact form)
```

1. **Scrape.** It polls a set of Pararius search URLs every ~25 seconds and parses listings from the page's structured data (JSON-LD).
2. **Deduplicate.** It stores every listing in SQLite, so only genuinely new ones trigger anything.
3. **Notify.** It pushes new listings to Telegram with price, area and link.
4. **Screen with an LLM.** It sends the listing description and price to a model (OpenAI-compatible API, configurable via `MODEL`). The model returns a JSON verdict: `{"decision": true/false, "reason": "..."}`. It filters out student-only and short-term (< 12 months) rentals.
5. **Reply automatically.** If the listing passes, Selenium attaches to a logged-in Chrome session over remote debugging and sends a message to the agent.

## Tech

`Python` · `BeautifulSoup` · `Selenium` · `SQLite` · `Telegram Bot API` · `OpenAI-compatible LLM API` · `folium` (polygon search areas)

## Run it

```bash
git clone https://github.com/Lucab95/House_replier.git
cd House_replier
pip install requests beautifulsoup4 python-dotenv selenium openai folium
```

Create a `.env` file:

```env
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
OPENAI_API_KEY=...        # any OpenAI-compatible endpoint
MODEL=x-ai/grok-4-fast:free
```

Then:

```bash
python pararius.py
```

Configuration flags in `pararius.py`:

| Flag | What it does |
|---|---|
| `PARARIUS_URL` | Search URLs to watch (city, price range, rooms) |
| `SEND_TELEGRAM` | Push new listings to Telegram |
| `AI_EVALUATE` | Screen listings with the LLM before replying |
| `COMMIT_DB` | Persist listings to `listings.db` |

Auto-replying needs Google Chrome plus ChromeDriver on your `PATH`, and an account that is already logged in.

## Project layout

```
pararius.py          main loop: scrape → dedupe → notify → reply
utils/GPT.py         LLM screening (JSON verdict)
utils/selenium_utils.py  Chrome remote-debugging + contact form automation
telegram-bot/        Telegram notifier
app_logger/          logging (writes to logs/)
tests/               notebooks and experiments
```

> Use responsibly: respect the site's terms of service and keep polling intervals reasonable.
