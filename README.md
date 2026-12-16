# FinBot

[English](README.md) · [Українська](README.uk.md)

Personal Telegram finance tracker built with **python-telegram-bot**, **SQLite**, and live currency conversion via **Frankfurter** / **fawazahmed0** APIs.

---

## Features

- Income and expense tracking with custom and predefined categories.
- Multi-currency support (`USD`, `EUR`, `CZK`, `UAH`, `RUB`, etc.) with automatic exchange rate conversion.
- Monthly summaries, category breakdowns, and inline interactive menus.
- Interface localization (`en`, `uk`, `ru`) stored per user in SQLite.

## Quick Start

```bash
pip install -r requirements.txt
cp .env.example .env
# Set BOT_TOKEN in .env
python bot.py
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
