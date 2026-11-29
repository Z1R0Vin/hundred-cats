# Сто котов

Два скрипта загружают по 100 изображений из [The Cat API](https://thecatapi.com/). Синхронный вариант использует Requests, асинхронный — asyncio, aiohttp и aiofiles. Оба записывают файлы в `cats/` и выводят время работы.

## Запуск

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python download_cats.py
# Или асинхронная версия:
python async_download_cats.py
```

Нужно подключение к интернету. Повторяющиеся URL могут дать меньше 100 разных файлов.
