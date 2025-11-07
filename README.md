# Telegram Bot — Web Service (Webhook) — Root Image

Minimal bot with `/start` → sends promo.jpg + caption + one inline button.

## Deploy on Render
1. Push to GitHub.
2. Render → New → Web Service → repo.
3. Build: `pip install -r requirements.txt`
   Start: `python main.py`
4. Env vars:
   - BOT_TOKEN = your BotFather token
   - (Optional) WEBHOOK_URL = your service URL; if omitted, app uses RENDER_EXTERNAL_URL automatically
   - Optional overrides: CAPTION, BUTTON_TEXT, BUTTON_URL, PHOTO_PATH
5. Deploy and test `/start`.

Security: never commit real tokens; revoke leaked tokens in @BotFather.
