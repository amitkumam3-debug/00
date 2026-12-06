# GitHub-ready structure

- `main.py` starts the bot and the AIOHTTP web server together.
- `index.html` is served at `/` and `/index`.
- `dashboard.html` is served at `/dashboard`.
- No `templates/` folder is required.
- `requirements.txt` contains Python dependencies.
- Runtime JSON files and secrets are excluded from Git commits.

## Before running
Set `ZX24_HEX_KEY` in the environment. Do not put the real key into GitHub.

## Local run
```bash
pip install -r requirements.txt
python main.py
```
Then open `http://127.0.0.1:20000/`.
