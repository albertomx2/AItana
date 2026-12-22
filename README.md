# AItana

> A conversational Telegram assistant with short-term memory and expense logging.

A Python bot powered by Together AI, with chat-specific conversation history and basic CSV expense tracking.

## Features

- `/start`, `/help`: usage guidance.
- `/stats`, `/clear`: inspect or clear conversation memory.
- `/debug on`, `/debug off`: show or hide provider reasoning blocks.
- Regex-based expense recognition and a per-name CSV file.
- Other messages are sent to the configured model.

**This is not a fully local AI system.** Telegram and Together AI are external services. Expense recognition is not a universal financial parser, and names in messages do not establish identity.

## Getting started

Requires Python 3.10+, a Telegram bot token and a Together AI API key.

```bash
git clone https://github.com/albertomx2/AItana.git
cd AItana
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install -e .
cp .env.example .env
```

On Windows use `.venv\Scripts\Activate.ps1`. Configure the environment:

| Variable | Purpose |
| --- | --- |
| AITANA_TOKEN | Telegram token from BotFather |
| TOGETHER_API_KEY | Private provider API key |
| MODEL_NAME | Available model identifier |
| MAX_HISTORY | Conversation pairs retained; default 6 |
| MAX_TOKENS_OUT | Output limit; default 600 |

```bash
python -m aitana
```

The bot uses polling; no public port or webhook is required. Open the bot chat and try `/help`. Stop with Ctrl+C.

The default model identifier is historical; confirm current availability and pricing. Free access is not guaranteed. Some LLM client settings are read at import time: if `MODEL_NAME` is not applied from the file, export it before launching and restart.

## Persistence and privacy

Expenses are written to `data/gastos_<nombre>.csv` with date, amount, place and original message. See `src/aitana/memory.py` for SQLite memory. Keep private backups and never commit CSV files, chat history, memory or `.env`.

The reviewed startup code has no authorized-user allowlist. Add access control, limits and a retention policy before real use. Do not submit confidential documents to the provider.

## Development

```bash
python -m pip install -r dev-requirements.txt
python -m pytest
python -m ruff check src tests
python -m mypy src/aitana
```

`src/aitana/handlers` handles commands; `llm_client.py` calls Together AI; `utils/expenses.py` parses expenses. The documentation review does not validate live connections.

MIT license; see [LICENSE](LICENSE). Remaining work includes authorization, improved extraction, integration tests and reproducible deployment.
