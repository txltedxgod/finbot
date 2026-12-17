# finbot

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/finbot/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/finbot/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Персональний Telegram-бот для обліку фінансів на **python-telegram-bot**, **SQLite** та курсах валют через API **Frankfurter** / **fawazahmed0**.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.pytest_cache/ (CACHEDIR.TAG, README.md, v)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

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

## Швидкий старт

```bash
pip install -r requirements.txt
python bot.py
```

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
