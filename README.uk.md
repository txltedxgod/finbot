# FinBot

[English](README.md) · [Українська](README.uk.md)

Персональний Telegram-бот для обліку фінансів на **python-telegram-bot**, **SQLite** та курсах валют через API **Frankfurter** / **fawazahmed0**.

---

## Можливості

- Облік доходів і витрат із системними та власними категоріями.
- Мультивалютність (`USD`, `EUR`, `CZK`, `UAH`, `RUB` тощо) з автоматичною конвертацією за поточним курсом.
- Місячні підсумки, статистика за категоріями та інтерактивні inline-меню.
- Локалізація інтерфейсу (`en`, `uk`, `ru`) зі збереженням налаштувань користувача в SQLite.

## Швидкий старт

```bash
pip install -r requirements.txt
cp .env.example .env
# Вкажіть BOT_TOKEN у .env
python bot.py
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
