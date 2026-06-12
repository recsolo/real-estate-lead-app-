# Indy Home Compass

A buyer + seller lead generation system and digital real estate guide for the
Indianapolis market. Built from the Black Gold Digital build blueprint v1.0.

The entire app is **one file — `index.html`** — with no build step, no
framework, and no dependencies. Deploy it by uploading that single file to any
static host (Netlify Drop, Vercel, GitHub Pages).

## What's inside

- **Public site** — hero fork (I'm Selling / I'm Buying), 8-step Seller and
  Buyer roadmaps with the brass journey line, About/trust section, FAQ, and
  license-disclosure footer. Dark "Midnight Atlas" design system.
- **Home Value Check** — 5-step lead-magnet form; reports are prepared
  manually within 24 hours (no fake instant estimates).
- **Tools** — Net Proceeds Calculator, Affordability Calculator (amortization
  + binary search), and an 8-question Buyer Readiness Quiz with tiered next
  steps. Results render instantly; email capture is optional and comes after
  the value.
- **Ask the Guide** — floating AI chat. Uses the Claude API when a key is set
  in admin settings; otherwise a built-in rule-based guide with quick replies.
  Fair-housing-safe by design. Offers lead capture after the 3rd message.
- **Lead engine** — scored (hot/warm/cold), deduped by email/phone with merge,
  relayed to email via Formspree, with localStorage + in-memory fallback.
- **Admin dashboard** (`#admin`) — PIN-protected (SHA-256, 3-try lockout):
  Today view, pipeline board, lead detail with notes and tap-to-call/text,
  stats, settings, CSV export, JSON backup/restore, and a mandatory handoff
  checklist that protects the referral commission.

## First-run setup

1. Open the site, click the small **Admin** link in the footer, set your PIN.
2. In **Settings**, paste your **Formspree endpoint** (free at formspree.io)
   so every lead lands in your inbox instantly — leads otherwise live only in
   the browser where they were submitted.
3. Optionally add a **Claude API key** to switch chat to live AI mode, and the
   Carpenter agent's name/phone for handoffs.
4. Before launch: confirm the footer disclosure wording with the managing
   broker, and verify current IHCDA program details and mortgage rates.
