# GOLD MASTER PRO — iPhone web app

## What's included
- XAUUSD indicative quote from BiQuote (no API key)
- H4 candles and the 00:00–04:00 Ghana-time opening range
- Opening-range breakout and H4 sweep/rejection watch
- 1% risk calculator (estimated lot size)
- Device-local trade journal, win rate, P&L and JSON export
- PWA manifest, icons and service worker for Add to Home Screen

## Important
This is a trading dashboard, not a broker terminal. It does not place trades.
BiQuote quotes are independent/indicative and will not necessarily match Exness.
The risk calculator assumes 100 troy ounces per 1.00 XAUUSD lot and USD account currency; verify your broker's contract specification before relying on the lot estimate.
The app needs internet for live quotes and H4 candles. Journal entries are stored in the browser on this device; export them regularly as a backup.
The signal logic is a mechanical interpretation of the described rules and should be checked against chart candles before any trade. It is not financial advice.

## Publish free so it works without ChatGPT
The files must be hosted on an HTTPS website before iPhone installation. One free route:
1. On a computer or phone browser, create a GitHub account (if needed) and a new public repository named `gold-master-pro`.
2. Extract this ZIP. Upload `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, and `icon-512.png` to the repository root.
3. In the repository, open Settings → Pages. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site. Open the published HTTPS address in Safari on your iPhone.
5. Tap Share → Add to Home Screen → Add. Launch GOLD MASTER PRO from the new Home Screen icon.

The exact GitHub menu labels may change. Hosting providers' free tiers and availability can also change.

## Files
- `index.html` — app interface and logic
- `manifest.json` — install metadata
- `sw.js` — basic offline caching of the app shell
- `icon-192.png`, `icon-512.png` — app icons
