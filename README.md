# Monetization feeds

Static JSON feeds served by GitHub Pages, one per app. Each file is named by its feed key: the app's project folder name, which is `FEED_KEY` in that app's `AppAdBanner.kt` (for example `feeds/dhcpdb.json`). Links inside feeds use the Android package ID.

- Edit a file in `feeds/`, push to `main`, and the workflow deploys it.
- Feed URL: `https://<user>.github.io/<repo>/feeds/<feed-key>.json`
- `show_when`: `any`, `not_paid`, `any_paid`, or `min_total_usd:N`.
- Message text is a Mustache template. Variables: `paid` (boolean), `total` (formatted amount). Exception: the PhoneMOTA bar does not render Mustache, so `feeds/phonemota.json` uses plain text.
