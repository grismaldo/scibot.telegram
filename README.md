<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Grismaldo Bope. Portoviejo, Ecuador." src="assets/banner-light.svg" width="100%">
</picture>

# scibot.telegram

Bot de Telegram que manda una pregunta a sci-bot.ru y devuelve la respuesta en PDF.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
</p>


## Qué es

Un bot personal. Recibe texto, entra a sci-bot.ru con la cuenta del entorno, espera la respuesta por WebSocket y adjunta `respuesta.pdf`.

## Funciones

- `/start` da la bienvenida.
- Cualquier otro texto dispara la consulta y el PDF.
- `run_hidden.vbs` lo lanza en Windows sin ventana de consola.

## Stack

Python. `requirements.txt`: python-telegram-bot, websockets, requests, python-dotenv, fpdf2 y httpx. El PDF usa Arial de Windows (`C:\Windows\Fonts`).

## En local

```bash
python -m venv .venv
pip install -r requirements.txt
cp .env.example .env
python telegram_bot.py
```

El ejemplo de entorno pide el token del bot, la cuenta de sci-bot.ru y el usuario de Telegram permitido. No hace falta poner esos valores en el README.

## Estructura

`telegram_bot.py` (polling y envío), `scibot_client.py` (login y chat) y `pdf_export.py`.

## Autor

Grismaldo Bope. La g del banner es su signo.

[grismaldo.com](https://www.grismaldo.com)
