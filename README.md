# Motqena payment pages

Static landing pages for the Motqena app (plain HTML and CSS, no build step).
After a customer pays through MyFatoorah, the gateway redirects to one of these
URLs and the app catches it in a WebView. The app still reads the final status from the backend.

## URLs

- Success (CallBackUrl): `<site>/payments/success/` — says the payment succeeded
- Failed (ErrorUrl): `<site>/payments/failed/` — says the payment failed
- Pending: `<site>/payments/pending/` — "confirming your payment", for a status that is not final yet
- Root: `<site>/` — same as pending

Example: https://alnsayan.github.io/motqena-payment-pages/payments/success/

All asset paths are relative, so the site works under a project path on GitHub Pages.
`404.html` uses absolute paths under `/motqena-payment-pages/` so it works at any missing URL. When a custom domain is added, change them to `/assets/...`.

## Custom domain later

1. Add a file named `CNAME` at the site root containing only the domain, for example `pay.example.com`.
2. Point a DNS CNAME record for that host to `alnsayan.github.io`.
3. Enable the custom domain in the repository Pages settings.

`.nojekyll` is present so GitHub Pages serves files as they are.
