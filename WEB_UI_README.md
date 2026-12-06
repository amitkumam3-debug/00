# RX11 colorful web UI
Replaced `templates/index.html` and `templates/dashboard.html` with a responsive colorful dashboard.
It uses the existing AIOHTTP endpoints:
- GET /api/stats
- POST /api/create_team
- POST /api/logs/clear

Run the existing backend from the project root with its normal dependencies, then open http://127.0.0.1:20000/
