# Render deployment

1. Upload this folder/repository to GitHub.
2. Create a Render **Web Service**.
3. Build command: `pip install -r requirements.txt`
4. Start command: `python main.py --autoload`
5. Add environment variables:
   - `ZX24_HEX_KEY` = your private key
   - `ADMIN_PASSWORD` = your dashboard password
6. Put your valid `accounts.json` or `teams/*.json` in the project if you want existing bots to autoload.

The app uses Render's `PORT` automatically; do not hard-code the Render port.
The generated nickname prefix is `EVO_`.
Render has no interactive terminal, so the old launch wizard is skipped automatically.
