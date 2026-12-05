# CashDash — Your money. Your moves.

Offline-first personal money tracker (PWA). English / বাংলা, 7 themes (warm **Sepia** default and warm **Night**, matching the logo), made for Bangladesh (৳, bKash, Nagad, Rocket, Upay) but works with any currency.
No server, no account, no tracking: everything stays on your phone.

## Features (all tested, see AUDIT.md)
- **Home** – total balance, income vs expense by period, savings rate, budget card, spending donut, recent transactions
- **Transactions** – income, expense, transfer (with fee), optional time, edit, duplicate, delete with undo, search, filters, sort; amount box accepts `120+35`, `3*4`, `100/4`
- **Ledger (দেনা-পাওনা)** – per person lent / borrowed / got back / paid back, partial payments, due dates, running balance, receivable / payable totals
- **Accounts** – cash, bank, bKash, Nagad, Rocket, Upay, card, savings, crypto, other; statement with running balance; fix balance; archive
- **Budget, goals, recurring, calendar, reports** (week / month / year / custom, comparison, account flow, balance history), custom categories
- **Data safety** – JSON backup and restore (restore keeps a safety copy first), CSV export and import (with column mapping), Cashew `.sql` import, PIN lock, hide-balance per screen, 3-step reset
- **Offline** – service worker (network first, saved copy when offline or slow)
- **Moving from MoneyFlow** – on first start, data from the old MoneyFlow app on the same address is **copied** (not moved) into CashDash. Old PIN is not carried over.

Money rules: transfers, loans and balance fixes are never income/expense; a transfer fee is an expense in "Fees & Charges"; balances are always recalculated from the records, never stored.

## Files
`index.html` · `style.css` (tokens + Mistpier clay layer) · `i18n.js` · `store.js` (data + money maths) · `ui.js` · `smart.js` · `import.js` · `cashew.js` · `forms.js` · `pages.js` · `app.js` · `sw.js` · `manifest.json` · icons · `tests/` · `AUDIT.md`

Scripts load in that order as plain global scripts (no build step). Storage key: `cashdash_v1` (one JSON object in localStorage).

## Run / publish
Serve the folder over HTTP (`python3 -m http.server`) or push it to a GitHub repository named **CashDash** and enable Pages (Settings → Pages → main / root). The URL will be `https://<user>.github.io/CashDash/`. Same GitHub user = same browser origin, so the migration from MoneyFlow works automatically.

## Tests
`node tests/phase1.js` (and phase0–phase7) run the money logic in Node. `node tests/phase*-browser.js` need a server on port 8765 and Playwright. `python3 tests/contrast.py` checks text contrast in all 7 themes.

## Not included
Cloud sync, bank connections, push notifications, APK build (Capacitor code and workflow exist but are not tested here). Music is off / not shipped.
