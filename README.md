# Uptime monitor

Checks a list of URLs every 5 minutes from GitHub Actions and sends a Telegram message when one stops answering and when everything is back.

Secrets: `TG_TOKEN`, `TG_CHAT_IDS` (space-separated), `MONITOR_URLS` (space-separated).
