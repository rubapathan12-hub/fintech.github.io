# ₹ UPI Smart Merchant

**Impact of UPI Digital Payments on Small Businesses**: an interactive React prototype for shopkeepers and a college FinTech demo.

> ⚠️ **Simulation only.** No real banking, no real money, no paid APIs, no backend. All transactions are mock data and are labelled `SIMULATED`. The QR code is a decorative pattern, not a scannable payment.

## Features
| Module | What works |
|---|---|
| Dashboard | Today's sales, total revenue, UPI share, success rate, 7-day chart, recent payments |
| UPI Pay | Enter amount → generate demo QR → simulate success or failure → saved to history; record cash sales |
| History | Search, filter by mode/status, sort, "show more" |
| Analytics | 7/14/30-day Cash vs UPI chart, payment-mix donut, weekly growth, UPI adoption trend |
| Safety | Suspicious-payment alerts (mark verified), UPI link/QR checker, fake-screenshot quiz, safety rules |
| Finance | Add/delete expenses, estimated profit, monthly report, CSV export |
| Learn | UPI lessons and a literacy quiz |

Data persists in **localStorage** (keys `usm_txns_v1`, `usm_exp_v1`). Use **Reset demo** in the header to restore the sample data.

## Run locally
Requires Node.js 18+.
```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # production build in /dist
npm run preview
```

## Deploy to GitHub Pages
1. Create an empty GitHub repository and push this project:
   ```bash
   git init && git add . && git commit -m "UPI Smart Merchant"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. Deploy (builds, then publishes `dist` to the `gh-pages` branch):
   ```bash
   npm run deploy
   ```
3. On GitHub open **Settings → Pages**, choose **Deploy from a branch → `gh-pages` / root**, and save.
4. Your site goes live at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

`vite.config.js` uses `base: './'`, so no repo-name configuration is needed.

## Structure
```
src/
  App.jsx            navigation + localStorage state
  data.js            seed data and helpers
  styles.css         navy / teal / orange theme, mobile-first
  components/        Dashboard, Pay, History, Analytics, Fraud, Finance, Learn, ui (shared)
```

## Demo script
Dashboard → UPI Pay (try a success and a failure) → History (search it) → Analytics (switch ranges) → Safety (paste the scam sample) → Finance (add an expense, download CSV) → Learn (take the quiz).
