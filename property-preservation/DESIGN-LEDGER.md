# Design Ledger — PreserveDesk website (polish pass, 2026-11-30)

Reference lock + decision record for the 8-page static site. Read this before
changing any page. Brand: **PreserveDesk is now the OFFICIAL firm name**
(Boss decided 2026-11-30 21:54). Email `hello@preservedesk.com` stays a
placeholder (domain not bought — do not buy it). Prices are fixed:
$5.50/order, +$1/additional bid, retainers $325/$525/$959, 1 free trial.
No invented clients, testimonials, or numbers. No spending, no new accounts.

## Reference lock (refero-design)

- **Primary direction:** the site's own built direction — refined, editorial,
  trustworthy. Warm ivory canvas `#f7f6f1`, dark green `#0b3d2e` surfaces,
  gold `#c9a227` reserved for CTA + accents, Georgia serif display headings,
  clean sans body, photo-led sections with honest "Illustrative photo"
  captions, plain-spoken vendor-language copy.
- **Preserve:** ivory canvas; serif display type; gold CTA-only; green
  header/dark sections; photo roles (hero = property, service = the work,
  night-desk = the overnight shift); one CTA per section; 3-layer QC as the
  visual spine (why-us).
- **Borrowed (ui-ux-pro-max):** "Trust & Authority + Conversion" pattern —
  Hero > Proof (trust bar) > Problem > Solution > Process > Pricing > Why >
  FAQ > CTA. No testimonials exist (inventing them is banned), so proof is
  the trust bar + transparent pricing + the free trial + the never-list.
- **Borrowed (frontend-design-direction):** evidence contract — every section
  earns its place; no decorative blobs, no purple gradients, no generic hero.
- **Reject:** navy/blue palette from the auto-generated MASTER.md (brand
  override — see below); emoji icons; GSAP scroll choreography (CSS
  transitions suffice); testimonial carousels; framework churn (plain CSS).

## Brand override (ui-ux-pro-max #1)

`design-system/preservedesk/MASTER.md` was auto-generated with a navy/blue
palette (`#0F172A` / `#0369A1`) and EB Garamond + Lato. **Rejected:**
the PreserveDesk brand (dark green + gold, Georgia + system sans) was
already decided and is live. The MASTER.md spacing scale, shadow scale,
component specs and pre-delivery checklist are adopted; its palette and
fonts are not. Tokens in `website/styles.css` `:root` are authoritative.

## Site architecture audit (#6)

- Flat L1 hierarchy, 8 pages: `index.html`, `services.html`,
  `process.html`, `pricing.html`, `why-us.html`, `about.html`,
  `trial.html`, `contact.html`. Every page ≤ 1 click from Home; every page
  links to trial + contact. No orphans.
- **Nav trimmed 9 → 6 + CTA** (was Home/Services/How it works/Pricing/
  Why us/About/Free trial/Contact + CTA). Skill rule is 4–7 items max;
  "Free trial" duplicated the CTA button and "About" is a standard footer
  item. Footer keeps all 8 pages.
- No breadcrumbs (flat hierarchy; `.active` nav state shows location).
- Internal-link rule: every page's final band is a trial/contact CTA.
- URLs stay `.html` filenames (static Vercel hosting, no rewrites).

## Design-system audit (#4) — 10 dimensions, before → after

| # | Dimension | Score | Finding → fix |
|---|-----------|-------|---------------|
| 1 | Colour consistency | 7 → 9 | Raw hex outside `:root` (`#1c2b24`, `#8a6d0f`, `#b3261e`, `#1c5c46`, `#2a6b52`, `#e8dcc0`, `#cfc9b8`, `#dfe9e2`, `#d8e6dc`, `#bcd0c4`, `#c4d6cb`, `#cfe0d5`, `#9db8ab`, `#b9cec2`, `#7ea08f`) → tokenised as `--btn-ink`, `--gold-dark`, `--danger`, `--pine-line`, `--pine-line2`, `--tint-line`, `--input-border`, `--nav-text`, `--hero-text`, `--hero-note`, `--dark-sub`, `--dark-card-text`, `--foot-text`, `--foot-link`, `--foot-fine`. |
| 2 | Typography hierarchy | 8 → 9 | H1 clamp 34–52, H2 28–38, H3 21 — kept. Added `text-wrap: balance` on h1/h2/h3 + `text-wrap: pretty` on `.sub`/`.lead`/captions (make-interfaces-feel-better). |
| 3 | Spacing rhythm | 8 | Section 76px/56px mobile, card 26px — consistent; left as-is (no refactor value). |
| 4 | Component consistency | 8 → 9 | `.card img` (170px) vs `.split-media img` (320px) vs `.figure-band img` (340px) — kept as intentional roles; documented here. |
| 5 | Responsive | 8 | Breakpoints 960px + 760px; mobile nav toggle works. Added `scroll-margin-top` for anchored targets. |
| 6 | Dark mode | n/a | No dark mode by design (light ivory site, dark green sections). |
| 7 | Animation | 4 → 8 | No transitions at all → Corporate motion (motion-design): 150–250ms, `cubic-bezier(0.2,0,0,1)`, hover lifts on cards/buttons, IO reveal on `.reveal` (opacity + 12px translate, 350ms, staggered ≤200ms). GSAP skipped — CSS pays. `prefers-reduced-motion` already honoured; reveal disabled under it. |
| 8 | Accessibility | 6 → 9 | **Gold `#c9a227` on cream = 2.24:1 FAIL** (`.eyebrow` on light bg) → `--gold-dark #7a5f0a` (5.59:1 on cream, 6.05:1 on white, 5.05:1 on gold-soft). Tick `#8a6d0f` on gold-soft 4.10:1 → `--gold-dark` too. All other pairs ≥ 4.5:1 (verified by computation, see QA notes). Contact form had no validation (novalidate + blank mailto) → JS validation + inline error + `aria-live` region + focus to first invalid field. All images have alt text (verified). Skip link, `:focus-visible`, native `<button>`/`<details>` already present. |
| 9 | Information density | 8 | Kept — sections advance one argument each (copywriting). |
| 10 | Polish | 6 → 9 | Added: favicon.svg + OG/Twitter meta + canonicals + JSON-LD (Organization, FAQPage) + `robots.txt` + `sitemap.xml`; `loading="lazy"` + `width`/`height` on below-fold images (CLS); `fetchpriority="high"` on hero; hand-built SVG wordmark + 6 outlined service icons (design #25); hover/active/focus states on all interactive elements. |

## Slop check (#4 Mode 3 + stop-slop #22)

- No gradients-as-decoration (only the green hero shade over a real photo,
  which is a legibility device, not decoration), no purple/blue, no glass
  cards, no rounded-everything, no scroll choreography, no emoji.
- Copy de-slopped: em dashes removed from headlines/subheads and most body
  copy (113 instances → 0 in page copy; mailto subjects untouched);
  "The trial is not a demo and not a sample" → direct statement;
  "Nothing complicated, nothing hidden" → cut (next sentence already says
  it); "We are not a general IT shop…" → "Nothing else." Kept deliberately:
  the "What we will never do" / "What you don't need" lists — specific,
  falsifiable brand promises, not AI filler.

## Voice profile (#11 brand-voice, from WHY-CHOOSE-US.md + site copy)

- Plain, direct, vendor-language. Short sentences. Specifics over
  adjectives. Numbers only when verified ($5.50, 72 hours, 30–60 days).
- Signature lines (locked): "Photos are the product — no proof, no pay."
  "Your crew does the field work. The paperwork decides whether it gets
  paid." "Send at close of business. Wake up to a finished package."
- Never: hype adjectives, "seamless/robust/unlock/streamline", fake
  curiosity hooks, "excited to share", LinkedIn cadence, em dashes in
  headlines, contrast reveals ("it's not X, it's Y").

## CRO notes (#7)

- One primary CTA per section; hero has primary (trial) + secondary
  (pricing) — hierarchy kept. Pricing badge "Most vendors start here"
  answers "which plan?". Objections handled on-page: pricing FAQ
  (registration fee / additional bid / volume changes / our-mistake
  rework), trial page ("what you don't need"), about "never" list.
- Form friction: 6 fields, 4 required, easy first (name/company), phone
  optional, sensitive nothing. Mailto-based (no backend by design);
  success note explains the email app opens. No sticky mobile CTA —
  header CTA is one tap away in the menu; a floating bar would fight the
  trust tone.

## Motion (#8, Corporate archetype)

- Signature easing `cubic-bezier(0.2,0,0,1)`; durations: hover 150ms,
  card lift 200ms, reveal 350ms, stagger 40ms (total ≤200ms).
- Entrance = opacity + 12px rise (never more than 1/3 screen); no
  opacity-only state changes on buttons (colour + shadow move too).
- GSAP (#9) skipped with reason: CSS transitions + one IntersectionObserver
  cover every motion need on this static site; a CDN dependency does not
  pay. charlie-motion-effects (#31) used as timing inspiration only
  (image reveal, tabs→panels n/a).

## Logo system (2026-12-01)

- Canonical assets in `website/images/logo/`: `logo.svg` (dark-bg lockup —
  mark + "Preserve" white / "Desk" gold2), `logo-light.svg` (light-bg lockup —
  "Preserve" green / "Desk" gold-dark), `logo-mark.svg` (mark only),
  `favicon.svg` (mark), `apple-touch-icon.png` (180×180), `og-image.png`
  (1200×630, dark-green, tagline "Photos are the product. We make them pay."
  — verbatim site copy).
- The mark is the pre-existing gold-tile + green-check (same geometry as the
  old favicon/header mark, by design — continuity, not a new identity).
- Placed: header + footer on all 8 pages use `logo-mark.svg` as an `<img>`
  (wordmark stays real HTML text); favicon + apple-touch-icon links on all
  pages; OG/Twitter image → `og-image.png` (+ width/height/alt); JSON-LD
  `logo` on index. Old root `website/favicon.svg` removed.
- Deploy verified live (2026-12-01): `dpl_9xvZiRtzH6aXnMcGmNKhGSWUwymM`
  READY; all 8 pages + 6 logo assets HTTP 200.
- Render note: OG/lockup PNGs were rendered with Liberation Serif (no Georgia
  on this VM); real browsers render Georgia per the font stack.

## QA status (Stage 5)

- Contrast recomputed after fixes (all text pairs ≥ 4.5:1).
- Static checks: internal links resolve, images exist, tag balance clean,
  JS syntax OK, JSON-LD valid JSON.
- Rendered screenshots (390px + 1440px) + browser-qa: **not run in this
  environment** — no browser automation available (no Chromium/Playwright;
  a `npx playwright install chromium` was attempted and was still
  downloading with zero output after ~6.5 min, then terminated). Afaz runs
  the live visual QA. Static checks all passed (see below).
- Unslop: **not installed yet** (Anaconda install still running at polish
  time). The Unslop pass runs separately when it lands.
- **Deploy verified live (2026-11-30 ~22:15):** `deploy-site.py` → READY
  (dpl_6LYsKwcs8PawXo5dkAktcxmty749). All 14 URLs return HTTP 200:
  `/`, services, process, pricing, why-us, about, trial, contact,
  robots.txt, sitemap.xml (8 `<loc>`), favicon.svg, styles.css, main.js,
  images/hero-house.jpg. Live base: https://preservedesk.vercel.app
