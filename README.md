# Ledger — Mac + iPhone

## Mac (M3 / Apple Silicon)
Install Node.js LTS, open Terminal in this folder, run `npm install`, then `npm run build:mac`. The DMG will be in `dist/`. This build is unsigned; for personal use use Finder > right-click > Open if macOS blocks it. Public distribution requires Apple Developer signing/notarization.

## iPhone
Host the `app` folder on an HTTPS static host. Open its URL in Safari on iPhone, Share > Add to Home Screen. The PWA caches its shell for offline use after first load.

## Data
Data remains in local storage on each installation. Mac and iPhone do not sync automatically. Use Export backup / Import backup to transfer data. Back up before replacing your existing Ledger.

## Changes
Long and short holdings; direction-aware P&L; signed short exposure in net portfolio value; allocation labels; dynamic income/expense categories; all-spending and category budgets with progress and over-budget status; stronger savings-goal validation. Existing holdings without a side default to Long.

## Not included
No signed Mac app, App Store binary, broker integration, live market prices, or automatic cross-device sync.
