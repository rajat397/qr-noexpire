# Go-to-market — No-Expire QR

Product (built): static QR generator + expiry checker, 100% in-browser
(vendored qrcode-generator + jsQR, MIT), no signup/upload/tracking.
Wedge, measured: "qr code generator free no expiration" is the #3 US/GB
autocomplete completion; 15 of 22 dynamic-code generators switch codes off
after trials (QRCalendar study, Oct 2026); printed-code victims are loud
(Trustpilot 1.3★/9,367 reviews for the category leader).

## Acquisition plan (in order)
1. **Search-intent pages (the iLovePDF engine).** One landing page per intent:
   "qr code generator no expiration", "free qr code generator no sign up",
   per use-case (restaurant menu, Wi-Fi, business card, wedding, real
   estate, event, Instagram link), per language after English proves out.
   Each page embeds the tool inline (prefilled), carries the static-vs-dynamic
   explainer with the study numbers, and check-dated claims. This is slow
   (domain authority ramp) but compounding — 66.85% of iLovePDF's traffic is
   organic search.
2. **The checker as viral diagnostic.** "Will your QR code expire?" — drop any
   QR image, get a verdict in-browser. Every check by a business owner with
   printed codes ends at the generator CTA. Shareable, screenshot-able,
   seasonal spikes (weddings, holidays, menu reprints).
3. **Moment-of-pain communities (help first, link second).** Threads where
   codes died: Trustpilot review pages (where platform rules allow helpful
   replies), r/smallbusiness / r/restaurateur / r/weddingplanning /
   r/qrcodes expired-menu threads, Quora "best free QR generator no
   expiration" questions. Answer the exact problem; tool link only where
   it solves it. Respect each community's self-promo rules.
4. **Launch surfaces.** Show HN (privacy/local-first angle demos well);
   Product Hunt (one concentrated day — prepare assets: airplane-mode scan
   demo GIF); AlternativeTo entries vs QR Code Generator / QR.io
   ("alternative: never expires"); Indie Hackers build-in-public thread.
5. **Offline partnerships.** Print shops, wedding stationers, realtors,
   cafés: sample cards whose QR code points to *this tool* — the product
   demonstrating itself on the card it printed.
6. **Retention loop (bookmarkability).** Instant first code (<60s), recent-
   codes history on-device, print-quality PNG/SVG. No accounts = no email
   funnel; return visits come from bookmarks and direct type-ins (26.84%
   direct is iLovePDF's mature-state mix — expect search-first, direct later).

## Metrics (privacy-consistent)
Server access-log aggregates only: codes generated/day, downloads/day,
checker runs/day, return-visit ratio estimate. No per-user tracking,
no fingerprinting — the privacy promise is the marketing claim; keep it true.

## Risks / honest constraints
- SEO authority starts at zero: expect months, not days, for head terms.
  Long-tails ("no expiration", per-use-case, per-language) are the entry.
- Incumbents Canva/Me-QR keep dynamic codes working free — counter-position
  is architectural (static cannot be switched off by anyone, including us),
  provable by the checker + airplane-mode demo.
- Checker verdicts are heuristic (known shortener domains); label uncertainty
  for unknown domains instead of overclaiming.
- Community outreach must obey platform/subreddit rules; no engagement
  automation, ever (Tier-0 policy).
