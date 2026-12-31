# Telegram Reminder Bot

Telegram reminder bot (one-time / daily / weekly / monthly). Hosted on **Render** (free), database on **Neon** (free Postgres).

## Features
- Calendar picker or natural-language time input ("tomorrow 9am", "in 2 hours"), IST
- `/new` `/list` `/delete` `/cancel` `/help` `/debug`
- Repeating reminders auto-reschedule; scheduler checks every 30s

## Environment variables (Render → Environment)

| Variable | Value |
|---|---|
| `TOKEN` | BotFather token |
| `WEBHOOK_URL` | `https://<service>.onrender.com` (no trailing slash, no `/webhook`) |
| `DATABASE_URL` | Neon connection string (use the **pooled** one, `-pooler` host) |

## Deploy
1. **Neon**: create project → Connect → tick *Connection pooling* → copy URI.
2. **Render**: New → Web Service → connect this repo (reads `render.yaml`) → set the 3 env vars → deploy.
3. The `reminders` table is created automatically on first start.
4. **Keep-alive**: add a cron-job.org GET job to `https://<service>.onrender.com/` every 5 min (prevents Render free-tier sleep).

## Local run
```bash
pip install -r requirements.txt
export TOKEN=... DATABASE_URL=... WEBHOOK_URL=https://<ngrok-url>
uvicorn main:app --port 8000
```

## Architecture
```
Telegram → webhook → FastAPI /webhook → python-telegram-bot handlers → Neon Postgres
APScheduler (30s) → get_due_reminders() → bot.send_message()
```
