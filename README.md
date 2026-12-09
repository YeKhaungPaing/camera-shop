# Fieldstop Camera Co. — used camera store

A storefront for an independent used-camera shop in the US: graded listings with spec sheets, cart and US checkout, a trade-in quote flow with photo uploads, and an admin dashboard for orders, tracking numbers, trade-in offers and inventory.

> Demo project with sample data. Data is saved in the visitor's browser (localStorage), and no payments are taken.

## Features

- Catalogue with category chips, brand / condition filters and sorting
- Product drawer with spec sheet, condition notes and what's included
- Cart with US shipping options (free over $99) and address form
- Trade-in form with photo uploads and a quote status page
- Order status lookup with tracking numbers
- Admin: orders and tracking, trade-in offers, inline price and stock editing
- Optional real-time alerts to Telegram for new orders and requests
- Mobile-first, light and dark mode, no build step

## Run locally

Requires Node.js 18 or newer.

```bash
npm start
# open http://localhost:3000
```

There are no dependencies to install.

## Deploy to Railway

1. Push this folder to a new GitHub repository.
2. On railway.com, click **New Project → Deploy from GitHub repo** and choose the repo.
3. Railway detects Node and runs `npm start`. It sets `PORT` for you.
4. Open **Settings → Networking → Generate Domain** for a public URL, or add your own domain there.

Render, Fly.io and other Node hosts work the same way: build command none, start command `npm start`.

## Telegram alerts (optional)

1. On Telegram, message **@BotFather**, send `/newbot` and copy the token.
2. Send any message to your new bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` and copy `chat.id`.
3. In Railway, add the variables `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (see `.env.example`).

New orders and requests are then sent to that chat. Without these variables the site still works and simply skips the alert.

## Project structure

```
server.js        Zero-dependency Node server: static files + /api/notify (Telegram)
public/index.html  The whole storefront and admin (HTML, CSS, JS)
.env.example     Environment variables
```

## Taking it to production

- Move orders, stock and requests from localStorage to a database (e.g. Supabase or Railway Postgres).
- Put the admin page behind a login.
- Add a payment provider for checkout.
