# Aslam — Skill-Up Playbook (Radiant Sourcing)

Living playbook. Created 2026-11-29 (Asia/Dhaka) in SKILL-UP mode on Boss's
instruction (2026-11-29 18:26): when new leads cannot be collected (web-search
quota exhausted), do NOT sit idle and do NOT keep retrying dead searches —
learn, document, and come back sharper. When the quota resets, go straight
back to research mode. Skill-up work never adds unverified leads to
BUYER-LIST.csv and never sends mail.

Current state (2026-11-29 ~19:20, run 17): BUYER-LIST.csv 1,673 rows, 0 duplicates (audited run 17). Dec 15 batch
is PARTIAL — 58/100, all Section B. The uncle's Sendable sheet is EXHAUSTED
for batch purposes (every usable row through Orig. 1120 is in the CSV; only
24 free-mail rows and 21 same-company second inboxes remain, both deliberately
excluded). From 2026-12-16 onward, batches depend entirely on new
verified-public research. Top up the Dec 15 batch to 100 with new leads after
the quota resets. The ranked rerun queue is
`~/workspace/radiant-sourcing/RERUN-QUEUE-2026-11-29.md`. Run 17 re-checks
(quota still dead): Ron Herman Japan's own site is form/phone/chat only — no
published email, so customerservice@ronherman.jp stays app-listing-only,
verify before mailing; Adastria's site confirms the parent is now AndST HD
and publishes no email, dot-st.tw@adastria.co.jp unconfirmed; German
mail-order /impressum/ fetches via Scrapling mostly 404/empty (JS-rendered)
— use browser.open or the live browser for those, do not count them as
not-found.

## 1. What failed in past runs — and why

Counted from the 325 not-found entries in run14/run15 JSONs
(`run14-*-notfound.json`, `run15-*-notfound.json`):

| Failure | Count | What it means |
|---|---|---|
| No published generic email | 141 | The company publishes no general inbox anywhere public. Form-only, phone-only, or nothing. The most common dead end. |
| Quota-blocked (search died) | 121 | `browser.search` hit "daily quota for this search reached". These are NOT not-found — they were never checked. Re-run them. |
| Already in CSV / skipped | 30 | Company or group already covered (group inbox, or a brand of a group already listed). Check the CSV by company AND by email before spending a search. |
| Out-of-scope category | 11 | Footwear-only, jewellery-only, etc. Permanent exclusion — never add. |
| Defunct / bankrupt / closing | 5 | Dissolved, in administration, liquidated. Record in the pipeline, do not add. |
| Third-party-only evidence | 3 | The address exists only on a directory, coupon site or review site — not on the company's own page. Treat as a pointer, never as the source. |
| Form-only site | 2 | Official contact page is a blank form. Try the imprint / privacy page / company report next (see §4). |
| Email masked in page/search | 1 | Page shows `[email protected]` — the domain is usually real, the local part is hidden. Needs a live-browser or PDF re-check. |

Run-level failures (not per-company):

- **Parallel batches trigger the quota (runs 14, 15, 16).** Five parallel
  research batches burn the daily search quota in minutes. Run 15 checked
  only 12 of ~272 candidates; run 16 died on its first search. Fix: ONE
  sequential batch at a time, ~25 companies per run, 1 search per company
  first (see §6).
- **Run 14 consolidation gap.** Batches A/C/D/E finished research but the
  leads sat in `run14-*-leads.json` files and never reached BUYER-LIST.csv
  (CSV stayed at 1,422). A coordinator finished but its result was never
  collected. Fix: append to CSV + Notion in the SAME run that finds the
  lead. Never leave leads only in a JSON file. If a run ends, the next run
  must first check for unconsolidated `run*-leads.json` files.
- **Parallel-run CSV race (run 14 consolidation, 2026-11-29 16:21–16:33).**
  Two agents wrote BUYER-LIST.csv at the same time; one write clobbered the
  other. It was caught and re-verified (1,514 rows, zero duplicates), but the
  rule is: ONE writer at a time. After every write, re-verify row count +
  uniqueness before doing anything else.
- **Batch B cancellation (run 14).** The Australia/NZ/South Africa batch was
  cancelled mid-run and left NO leads file. Fix: when a batch is cancelled,
  record the cancellation and the company list in BUYER-PIPELINE.md so the
  next run resumes it instead of losing it.
- **Same-company second inbox (Dec 13 batch fix-up).** Five Section B rows
  were second inboxes (customer service / mail-order) of companies that
  already had a primary inbox in an earlier batch. They were dropped and
  replaced. Standing drop rule: never mail a same-company second inbox when
  the company already has a primary inbox listed — flag and hold instead.

## 2. Sourcing routes when search is dead

Search quota is a daily budget, not a wall. When it dies, switch routes —
do not retry the same dead searches.

1. **Direct site navigation (no search quota used).** Go straight to the
   company's own site. The domain is found from the brand name + country
   (visit it, read it — never invent an email from a domain pattern).
   Read, in order: contact page → imprint / legal notice → privacy policy →
   terms & conditions → company report / sustainability page. The inbox is
   usually on one of those four pages.
2. **Scrapling (static fetch).** Venv:
   `~/workspace/tools/scrapling-venv/bin/python`, `Fetcher.get(url)`.
   Verified 2026-11-29: `https://uspoloassn.in/pages/uspa-privacy-policy`
   returned 200; `https://styleunion.in/pages/terms-condition` returned
   403 (bot protection). Use it first — it is fast and costs no search
   quota. If it returns 403/429, wait, change user-agent, or fall back to
   Obscura. If it returns 200 with an empty body, the page is
   JavaScript-rendered — use Obscura (the US Polo page returned 200 with
   empty text via Scrapling for exactly this reason).
3. **Obscura (headless browser).** Binary:
   `~/workspace/tools/obscura-bin/obscura`, version 0.2.7.
   On this VM, fetches need `OBSCURA_ALLOW_PRIVATE_NETWORK=1` (or
   `--allow-private-network`), otherwise the SSRF guard blocks the egress
   proxy. Commands: `obscura fetch --dump text <url>`,
   `obscura fetch --dump links <url>`, `obscura scrape <url>`.
   Use it when Scrapling is blocked (403) or the page is JS-rendered.
   Status 2026-11-29: last good verification was 2026-11-28 (example.com).
   A live re-verification in this session did NOT complete — the fetch of
   the US Polo privacy page hit the 30-second navigation deadline and the
   approval for the action timed out. Do NOT retry it without approval;
   report the blocker instead.
4. **Company registries (confirm the legal entity + official domain).**
   Germany: Handelsregister / Unternehmensregister. UK: Companies House.
   Japan: National Tax Agency corporate-number site. India: MCA (Ministry
   of Corporate Affairs). Brazil: Receita Federal (CNPJ lookup). Use these
   to confirm a company is real and trading, and to find its official
   domain. Never take a named person's private email from a filing.
5. **Trade directories — pointers only, never sources.** Kompass,
   Europages, Alibaba supplier pages, BGMEA member lists, Textile Exchange
   and Fairtrade member lists. A directory entry tells you the company
   exists and gives you its official domain; the email still has to be
   found on the company's own page or in its own published report.
6. **Import/export data (priority signal, not an email source).**
   Shipment records (Panjiva / ImportYeti style) show which factories ship
   to which brands — that confirms a real Bangladesh sourcing relationship
   and tells you which candidates deserve the first searches. It never
   supplies an email address.
7. **Annual reports, CSR and supplier lists.** Big retailers often publish
   supplier lists and contact inboxes in their sustainability reports or
   annual reports (PDF). A press-release PDF sometimes carries a press
   inbox — that is Tier B at best, never Tier S.

## 3. Scraping patterns — contact / imprint / privacy pages

URL patterns by market (visit the page, read the published inbox):

- Germany (.de): `/impressum`, `/kontakt`, `/datenschutz`,
  `/unternehmen/kontakt`. The Impressum is legally required and often
  carries a general inbox.
- France (.fr): `/mentions-legales`, `/contact`, `/nous-contacter`,
  `/politique-de-confidentialite`.
- Italy (.it): `/contatti`, `/privacy-policy`, `/note-legali`.
- Spain (.es): `/contacto`, `/aviso-legal`, `/politica-de-privacidad`.
- UK / US (.co.uk, .com): `/contact-us`, `/contact`, `/privacy-policy`,
  `/terms-and-conditions`, `/help`.
- Japan (.jp / .co.jp): `/contact`, `/privacy`, `/company`,
  `/inquiry`. Department stores often publish a corporate contact form
  only — check the CSR / sustainability page and the annual report PDF.
- India (.in): `/pages/contact-us`, `/pages/terms-condition`,
  `/pages/privacy-policy` (Shopify stores), `/contact-us`.
- Brazil (.com.br): `/contato`, `/fale-conosco`, `/politica-de-privacidade`.

How to extract:

- Search the fetched text for `@` with a regex like
  `[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}`. Keep the exact page
  URL as the source for every address.
- Privacy-policy PDFs often carry the inbox in plain text — fetch the PDF
  and read it; never guess the address from the domain.
- Masked email (`[email protected]`, `info [at] example.com`, or an
  image of the address): the domain is usually real. Find the unmasked
  version via the live browser (Obscura) or the PDF version of the same
  policy. If it cannot be unmasked, record the company as "masked —
  needs live-browser re-check" in the notfound file and move on.
- 403 / bot wall: stop, wait, change user-agent, try Obscura once. If it
  still blocks, record "bot-blocked" and move on — do not hammer the site.
- 429: stop for the day on that host.
- Empty body on a 200: the page is JS-rendered. Use Obscura.
- A contact FORM with no email is a dead end for that page — try the
  imprint and the privacy policy before giving up. If all three are
  form-only, record "form-only" and move on.

## 4. Buyer-data analysis and tiering

Tiers (unchanged):

- **Tier S** — true sourcing / vendor / new-supplier inbox, published by
  the company itself (e.g. `supplier.bangladesh@…`, `newsupplierenquiries@…`,
  `Sourcing@…`). Highest value.
- **Tier A** — published general / supplier-team / customer-care inbox on
  the company's own page or in its own report. Good.
- **Tier B** — IR / privacy / press inbox, or any address whose only source
  is weak (app listing, Trustpilot reply, coupon site, third-party
  directory). Always flag "verify before mailing" in the CSV Note and in
  the batch file. Never present a Tier B address as a sourcing inbox.

Scoring a candidate (before spending searches on it):

1. Size — national chain / department store / multi-brand group first.
2. Bangladesh relevance — does it sell woven / knit / sweater in volume?
   (Department stores and mid-market chains: yes. Luxury single-brand
   houses and designer labels: low volume, last.)
3. Apparel share — apparel-led first; footwear-led, jewellery-led or
   home-led: skip or flag.
4. Inbox likelihood — German Impressum, French mentions légales, Indian
   Shopify terms pages and US privacy-policy PDFs are the most reliable
   places an inbox appears. Japanese department stores and Korean
   conglomerates are the hardest (form-only is common).

Dedupe rules (check before adding anything):

- Check the CSV by email (case-insensitive) AND by company name.
- Group brands share one inbox: BESTSELLER brands (Vila, Object, Pieces,
  Name It, Fransa, Ichi, B.Young, Junarose) → `contact@bestseller.com`;
  Varner group (Cubus, Dressmann, Carlings) → `contact@varner.com`;
  Vedant Fashions (Manyavar, Mohey) → `care@vedantfashions.com`;
  OPUS (Someday) → `hello@simplicity.ag`. Do not add a brand twice.
- Same-company second inbox → drop rule (§1). A customer-service or
  mail-order inbox of a company that already has a primary inbox listed
  is held, not mailed.
- One row per email, never delete rows. Status "Planned YYYY-MM-DD" for
  new leads; "Held — do not send" for held; "Excluded — do not send" for
  permanent exclusions (LPP, Gerry Weber, Galeria Karstadt Kaufhof, Belk,
  Myntra, Crazy Line, Invalid sheet).

## 5. Quota pacing — how to make the search budget last

- **One sequential batch at a time, ~25 companies per run.** Never 5
  parallel batches — that is what killed the quota in runs 14, 15 and 16.
- **One search per company first** (`site:<domain> contact email` or
  `<company> contact email imprint`). A second search only if the first
  returns nothing usable.
- **Never re-run a search the same day after a quota error.** A quota
  error means the day's budget is gone. Switch to direct-site navigation
  (no search quota) or to skill-up mode.
- **Check the CSV and the notfound files before searching a company.**
  30 of the 325 run14/15 notfound entries were companies already in the
  CSV — searches wasted on names that were already covered.
- **Keep a per-day search budget in the run report**: companies checked,
  searches used, quota errors seen. If the quota dies mid-run, stop the
  run, record the unchecked names in BUYER-PIPELINE.md, and do not start
  another batch the same day.
- **When the quota resets, run the ranked queue in order**
  (`RERUN-QUEUE-2026-11-29.md`), one batch at a time, and top up the
  Dec 15 batch to 100 first — it is short 42.

## 6. Tool status (verified 2026-11-29)

| Tool | Status 2026-11-29 |
|---|---|
| Scrapling 0.5.1 (venv `~/workspace/tools/scrapling-venv/bin/python`) | WORKS. `Fetcher.get` returned 200 on `uspoloassn.in/pages/uspa-privacy-policy` and 403 on `styleunion.in/pages/terms-condition` (bot protection). Empty body on a 200 means a JS-rendered page — use Obscura. |
| Obscura 0.2.7 (`~/workspace/tools/obscura-bin/obscura`) | Binary present. Needs `OBSCURA_ALLOW_PRIVATE_NETWORK=1` on this VM. Last good verification 2026-11-28 (example.com). Live re-verification in this session did NOT complete: fetch of the US Polo privacy page exceeded the 30 s navigation deadline and the approval for the action timed out. Do NOT retry without approval — report the blocker. |
| browser.search | Quota exhausted 2026-11-29 ("daily quota for this search reached"). Do not retry today. |
| Notion SQL allowance | Exhausts; resets within ~60 min. When it is gone, verify Notion by individual page fetches, not by count query. |

## 8. Direct-site mode — proven quota-free route (run 18, 2026-11-29 20:17)

When the search quota is dead, direct-site fetching still works and finds
real leads: **run 18 found 10 verified-public leads from 50 companies
checked with ZERO searches** (Scrapling + curl on the companies' own sites).
- **What to fetch per company:** homepage + Impressum (`/impressum`,
  `/impressum.html`) for German sites; `/mentions-legales` for French;
  `/pages/terms-and-conditions` + `/pages/privacy-policy` for Shopify-style
  Indian sites. Extract `mailto:` + plain-text emails with a regex, then
  filter junk (placeholders like `name@domain.de`, `@business.com`,
  image filenames like `1@2x.jpg`).
- **Verify the site is really the company** before accepting an email:
  require the fetched page text to contain the company name (guard against
  wrong-domain hits when the domain was recalled, not sourced).
- **Prefer single-attempt curl for bulk checks** (`curl -L --max-time 12`,
  one User-Agent) — Scrapling retries are slow (up to ~75 s per failed
  fetch, 3 attempts each) and a long Scrapling run can stall on a
  confirmation gate. Use Scrapling only for pages curl cannot load.
- **JS-rendered / bot-blocked pages** (403, empty body, "verified_site:
  false") are NOT not-found — record them as unchecked and re-try after
  the quota resets or with Obscura.
- **German mail-order Impressum hit rate is high:** Heine, Klingel, Bader,
  Engelhorn, Lodenfrey all publish a general service inbox. French
  mentions légales are thinner (Courrèges was the only hit in Batch 5).
- Scripts kept for reuse: `fetch_batch6.py` (Scrapling), `fetch_batch5.py`
  and `fetch_batch3.py` (curl + site-verification guard). Raw results:
  `run18-batch6-direct.jsonl`, `run18-batch5-direct.jsonl`,
  `run18-batch3-direct.jsonl`.

## 7. What "good" looks like after skill-up

- A run checks 25 companies with ~25–30 searches, finds 3–8 new verified
  leads, and appends them to the CSV + Notion in the same run.
- No lead lives only in a JSON file. No two agents write the CSV at once.
- Every batch file is exactly 100, every address in it is in the CSV with
  the matching Planned date, and every weak source is flagged
  "verify before mailing" in the batch file and the CSV Note.
- The Dec 15 batch is topped up to 100 and Dec 16+ batches are built from
  new verified research only — the Sendable sheet is finished.
