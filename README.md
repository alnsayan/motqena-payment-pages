# Motqena payment pages

Static landing pages for the Motqena app (plain HTML and CSS, no build step).
After a customer pays through MyFatoorah, the gateway redirects to one of these
URLs and the app catches it in a WebView. The pages are a neutral fallback only:
they never say the payment succeeded or failed. The app reads the real status
from the backend.

## URLs

- Success redirect: `<site>/payments/success/`
- Failed redirect: `<site>/payments/failed/`
- Root: `<site>/` (same neutral page)

Example: https://alnsayan.github.io/motqena-payment-pages/payments/success/

All asset paths are relative, so the site works under a project path on GitHub Pages.
`404.html` uses absolute paths under `/motqena-payment-pages/` so it works at any missing URL. When a custom domain is added, change them to `/assets/...`.

## Custom domain later

1. Add a file named `CNAME` at the site root containing only the domain, for example `pay.example.com`.
2. Point a DNS CNAME record for that host to `alnsayan.github.io`.
3. Enable the custom domain in the repository Pages settings.

`.nojekyll` is present so GitHub Pages serves files as they are.
