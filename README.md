# PaperDesk

Practice crypto trading with $10,000 of pretend money and live Binance market data. For education only, not financial advice.

## Features
- Sign up and log in with email and password
- Live prices for 7 assets and a 60-minute chart
- Practice buy and sell, holdings, profit/loss, last 20 trades to

## Tech
HTML, CSS, JavaScript, Binance public market data, Supabase Auth (optional).

## Run
Open `index.html` in a modern browser with internet access.

## Accounts
Without setup the site runs in demo mode: accounts stay in that browser only.
For accounts on any device, create a Supabase project and set `SUPABASE_URL` and `SUPABASE_KEY` (publishable/anon key only) in `index.html`. Add your site address as the Site URL in Supabase Auth settings.

## Publish with GitHub Pages
Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Limits
Balances are stored where a user can edit them, so do not use this for competitions or real money. No fees or slippage are simulated.
