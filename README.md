# Apex Bank — Demo Banking Website

A modern, responsive frontend prototype of a digital banking website + dashboard.

## Features

- Beautiful marketing landing page
- Login modal (demo credentials pre-filled)
- Full dashboard with:
  - Account balances (Checking, Savings, Credit)
  - Quick actions (Transfer, Pay bill, Deposit, Cards)
  - Recent transactions list
  - Spending breakdown
  - Interactive transfer form with live update + toast notification
- Fully responsive (mobile-friendly)
- Built with plain HTML + Tailwind CSS (CDN) + vanilla JavaScript

## How to run

### Option 1 — Open directly
Just open `index.html` in any modern browser.

### Option 2 — Local server (recommended)
```bash
cd bank-website
npx serve .
# or
python3 -m http.server 3000
```
Then visit http://localhost:3000 (or the port shown).

## Demo login
- Email: `demo@apexbank.com`
- Password: `demo1234` (any password works for the demo)

## Notes
- This is a **frontend-only educational prototype**.
- No real backend, no real money movement, no authentication server.
- Not affiliated with any real bank.
- Suitable for learning, portfolio demos, or as a starting point for a real product (you would still need proper backend, compliance, licenses, etc.).

## Next steps you can take
1. Add more pages (Statements, Cards management, Profile/Settings)
2. Connect a real backend (Node/FastAPI + PostgreSQL)
3. Add proper authentication (Auth0, Firebase, or custom JWT + MFA)
4. Convert to React/Next.js or Flutter for production
5. Add charts (Chart.js / Recharts)
