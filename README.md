# CashNova — fresh Telegram Mini App

Fresh implementation. No previous Mini App or webhook source files were copied.

## Structure
- `index.html`, `style.css`, `app.js`: Telegram Mini App UI
- `admin.html`, `admin.js`: Telegram-authenticated admin dashboard
- `api/webhook.js`: Telegram bot webhook
- `api/app.js`: authenticated app and admin API
- `api/db.js`: PostgreSQL connection and Telegram initData validation
- `schema.sql`: database schema

## Required Vercel environment variables
- `BOT_TOKEN`: token from the new BotFather bot (keep private)
- `WEBHOOK_SECRET`: random secret used when registering the webhook
- `DATABASE_URL`: pooled Neon connection string for the new CashNova project
- `ADMIN_TELEGRAM_ID`: administrator Telegram numeric ID
- `BOT_USERNAME`: new bot username without @
- `MINI_APP_URL`: deployed HTTPS URL of this project

Never commit secrets or put BOT_TOKEN / DATABASE_URL in browser JavaScript.

## Important
The first version includes the account shell, balance, ad listing, wallet withdrawal request, task review and admin-only self-credit. Ad earning/task creation and payment settlement must be connected to verified providers before real funds are enabled. Do not treat client-side actions as proof of ad completion.
