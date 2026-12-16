# Finance Bot

[English](README.md) · [Українська](README.uk.md)

Telegram-бот для особистого обліку доходів і витрат на базі `python-telegram-bot` та SQLite. Підтримує додавання транзакцій, денні й місячні звіти, вбудований календар вибору дати та статистику за категоріями.

## Швидкий старт

```bash
git clone https://github.com/txltedxgod/finbot.git
cd finbot
pip install -r requirements.txt
cp .env.example .env
# вкажіть BOT_TOKEN у .env
python bot.py
```

## Тести

```bash
pytest
```

## Ліцензія

[MIT](LICENSE)
