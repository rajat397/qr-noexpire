# Launch kit — No-Expire QR (first-10-users actions)

Status: tool built + tested locally. Two user one-clicks unlock everything:
(1) deploy (Cloudflare Pages free static upload of this repo, or flip this
repo public + GitHub Pages), (2) flip repo visibility so links resolve.

## 1. Awesome-list PR (prepared, ready to open)
Fork branch `add-noexpire-qr` on `rajat397/awesome-qr-code` (commit d92c616)
adds a Generators subsection entry. Open it once this repo is public/live:

```sh
gh pr create --repo make-github-pseudonymous-again/awesome-qr-code \
  --head rajat397:add-noexpire-qr --title "Add No-Expire QR" \
  --body "Hi — maker here (disclosing). No-Expire QR is a browser-local static QR generator + expiry checker: no signup, no upload, codes that can never expire. Static-only, MIT/Apache-2.0 vendored libs. Happy to adjust placement/wording to fit guidelines."
```

## 2. Show HN draft (post after deploy)
Title: `Show HN: No-Expire QR – static QR codes that can never expire`
Body (short):
> I kept seeing printed QR codes die when free trials ended (15 of 22 dynamic-code generators monitored switch codes off — QRCalendar, Oct 2026), so I built the opposite: a generator where your link is encoded directly in the pattern. No server in the middle means nobody can switch it off, and it works scanned in airplane mode. Includes a checker: drop any QR image in your browser and see whether yours is static or a rented redirect. 100% client-side, no accounts, no uploads. Feedback welcome — especially print/scanner edge cases from small businesses.

## 3. Product Hunt (one-day spike, after HN learns)
Tagline: `QR codes that can never expire. No signup. Nothing uploaded.`
Assets: hero screenshot (repo `/tmp/qr-shot.png` equivalent — regenerate after
deploy), 60s demo GIF script: type link → QR appears → download PNG → scan in
airplane mode → works; then checker on a dynamic code → warning.

## 4. Community help-first (no automation, follow each community's rules)
- Threads where printed codes died (r/smallbusiness, r/restaurateur,
  r/weddingplanning, Trustpilot victim reviews where replies are allowed):
  answer the exact problem; link only where it solves it.
- Quora "best free QR generator no expiration": answer with the static/dynamic
  distinction + tool.
- Reply bank ready: `~/x-growth/data/drafts/noexpire-qr-2026-12-31-reply-bank.md`.

## 5. X account (user-created, agent-operated after login)
Dedicated browser profile prepared at `~/.local/share/tier0-browser-profile`.
User steps: create brand account in that profile
(`google-chrome --user-data-dir=$HOME/.local/share/tier0-browser-profile https://x.com`),
then agent drives read-first ladder (safe-access.md): scout → approve per item
→ post. Launch draft ready: `~/x-growth/data/drafts/noexpire-qr-2026-12-31-launch-draft-1.md`
(fact-checked: Xerox Dec 2026 incident + QRCalendar study).

## 6. First-10-users sequence (concrete)
Day 0: deploy + flip public. Day 1: awesome-list PR + Show HN. Day 2–3:
Quora/Reddit help answers (5 threads). Week 1: Product Hunt + checker shares.
Measure: static-host page loads (privacy-consistent; generation counts are
client-side and intentionally unmeasured).
