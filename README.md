# No-Expire QR

Static QR code generator + expiry checker. 100% in-browser: no signup,
no upload, no tracking — and your codes **can never expire**, because the
data is encoded directly in the pattern (no server redirect involved).

## Run it

Static site, no build step:

```sh
python3 -m http.server 8931 --directory .   # then open http://localhost:8931/
```

Or just open `index.html` from disk. Vendored libraries: `vendor/qrcode-generator.js` (Kazuhiko Arase, MIT — header in file), `vendor/jsQR.js` (Apache-2.0 per npm metadata; see LICENSES.md).

## Deploy

Any static host (Cloudflare Pages, Netlify, GitHub Pages). No env vars,
no backend, no analytics by design.

## Why static?

Most “free” QR generators silently produce *dynamic* codes: the pattern
holds a short link on their domain, and when the trial ends they switch
your printed codes off (15 of 22 dynamic-code makers studied in Oct 2026
do this). A static code holds your actual link/text/Wi-Fi credentials in
the pattern itself — scan it in airplane mode and it still works.

Roadmap: Blood-language QR encoder (WASM/Blood artifact) replacing the
vendored JS generator; see `GO-TO-MARKET.md` for the launch plan.
