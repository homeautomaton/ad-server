# Monetization feeds

Static JSON feeds served by GitHub Pages, one per app, named by Android package ID.

- Edit a file in `feeds/`, push to `main`, and the workflow deploys it.
- Feed URL: `https://<user>.github.io/<repo>/feeds/<package>.json`
- `show_when`: `any`, `not_paid`, `any_paid`, or `min_total_usd:N`.
- Message text is a Mustache template. Variables: `paid` (boolean), `total` (formatted amount).
