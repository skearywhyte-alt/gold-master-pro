GOLD MASTER PRO — Safety update v2

Changes:
- Requests BiQuote with allowStale=false; quotes older than five minutes are rejected.
- Hides price fields when no fresh open-market quote is available.
- Suspends signals unless both the quote and latest completed H4 candle pass freshness checks.
- Adds a manual Refresh button.
- Evaluates breakout direction using the latest completed H4 candle only, with sweep/rejection logic taking priority.
- Keeps the local trade journal, risk calculator and checklist.

Update your live GitHub Pages site:
1. Open the gold-master-pro repository.
2. Replace index.html with this ZIP's index.html.
3. Replace sw.js with this ZIP's sw.js.
4. Replace manifest.json with this ZIP's manifest.json (same app name/identity).
5. Commit the changes to the main branch.
6. Wait for GitHub Pages to redeploy. Close and reopen the Home Screen app. If it shows the old version, open the site in Safari and reload, then relaunch the app.

Important:
- BiQuote is an independent indicative feed, not Exness pricing.
- The app hides prices and disables signals when it cannot verify fresh market data. Closed markets or provider outages will show unavailable data.
- Freshness checks are safety guards, not guarantees of accuracy. Verify prices and candles against your broker before trading.
- Lot-size estimate assumes 100 troy ounces per 1.00 lot and a USD account; verify your broker contract specifications.
- The app does not place orders.
