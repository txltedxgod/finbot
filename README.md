# finbot

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/finbot/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/finbot/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Personal Telegram finance tracker built with **python-telegram-bot**, **SQLite**, and live currency conversion via **Frankfurter** / **fawazahmed0** APIs.

## Highlights

- **Focused Python codebase** — structured around `.pytest_cache/ (CACHEDIR.TAG, README.md, v)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.pytest_cache/ (CACHEDIR.TAG, README.md, v)
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
DEPLOY.md
bot.py
database.py
finbot.service
i18n.py
premium_emoji.py
pyproject.toml
requirements.txt
tests/ (test_database.py)
```

## Quick start

```bash
pip install -r requirements.txt
python bot.py
```

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
