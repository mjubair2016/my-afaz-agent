# Aslam — Skill-Up Playbook (Radiant Sourcing)

Living playbook. Created 2026-11-29 (Asia/Dhaka) in SKILL-UP mode on Boss's
instruction (2026-11-29 18:26): when new leads cannot be collected (web-search
quota exhausted), do NOT sit idle and do NOT keep retrying dead searches —
learn, document, and come back sharper. When the quota resets, go straight
back to research mode. Skill-up work never adds unverified leads to
BUYER-LIST.csv and never sends mail.

Current state (2026-12-01 ~07:00 UTC, run 59): BUYER-LIST.csv 3,184 rows, 0 duplicates (audited run 59). Dec 29 batch COMPLETE 100/100; Dec 30 batch PARTIAL — 67/100, 33 more needed. Apple route EXHAUSTED (885/885); Play exhausted; Wikipedia exhausted; ImportInfo pages 4–6 done (pages 7+ remain, thin). Live-browser retry queue: Haute Hijab, Veiled Collection, Sansha, Lulus, Wear Moi, Bloch (+ Modanisa/PacSun form-only checks). The Sendable sheet is long exhausted; batches depend entirely on new verified-public research. **Wikipedia-list route EXHAUSTED (run 55):** the 16 country clothing-brand / regional supermarket / US retailer list pages do NOT exist as titled (opensearch confirms) — only hypermarkets + convenience stores parse, and both are fully harvested. **Google Play app-listing route WORKS (run 55, new):** 165 run53/54 not-found candidates → 43 raw leads → 14 kept (all Tier B) after manual scope review; curl Play search + app pages, 6 workers, ~4 min. Guards that matter: app page must name the company, email domain must match the company stem (vendor inboxes like mobilecheckoutsupport.com rejected); manual review caught 29 drops (named-person, developer/IT, helpdesk, security@, app-team inboxes, wrong-company matches from garbage harvest country fields). **ImportInfo route THIN (run 55):** browsable directory works via curl but 401-rate-limits after ~50 rapid requests (sleep 2s + retry); 900 rows → 11 kept → 2 verified domains (run-18 precedent) → 1 lead. ImportYeti is Cloudflare-blocked for curl (403). **Next routes:** Apple App Store listings (same pattern as Play, iOS), Play re-check of the run47 deep-probe not-found pool, trade-directory names (Kompass/Europages) → domain fetch. The ranked rerun queue is
`~/workspace/radiant-sourcing/RERUN-QUEUE-2026-11-29.md` (refreshed run 50 — see its "Run 50 refresh" section). **Re-check queue CLOSED in run 52** (Woodworm, Tact Squad, Palomino, EzyMart, Hogl all verified + added; Indufesa stays out of scope — Honduran hardware, never add). 1 lead still needs a live-browser re-check: none — the queue is empty; next route is fresh discovery (import-data names, app-listing checks).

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

## 9. VM egress outage — what still works when curl/Scrapling die (runs 49–50, 2026-12-01)

- **Symptom:** `curl https://example.com` → rc=000, `CONNECT tunnel failed, response 403`; google.com also rc=000. Outage began ~00:40 UTC, still dead at 01:20 UTC. All curl/Scrapling fetches fail on TRANSPORT, not content — a verify failure in this state proves nothing about the lead. Never count transport-failed leads as not-found; never hammer dead fetches.
- **What still works:** `browser.search` (separate service — snippets usable as fallback evidence per the Lanidor precedent: a snippet from the company's OWN domain counts; a snippet from a third-party site does not). Notion MCP (`/opt/hatch/bin/notion-cli`, mcp.notion.com) — page creates, fetches and schema ALTERs all worked during the outage. Google Sheets sync (`sync_to_google_sheet.py`) also worked. `browser.open` was DENIED for the scheduled run ("network access denied") — do not repeat a denied browser.open; report it and use search snippets instead. **Run 51 addendum:** browser.open was denied AGAIN for the next scheduled run with the same message — the denial is per-run, not per-site; one attempt per run is enough, never re-try it in the same run. **Search-operator lesson (run 51):** `site:<domain> contact email` searches returned ZERO results for all 5 small-site leads — the `site:` operator yields nothing in this search backend for such sites. Prefer the quoted-email search (`"info@example.com"`) — run 50's quoted searches were the better test. A zero-result `site:` search proves nothing about the lead. **Run 52 addendum (2026-12-01 ~02:19 UTC): EGRESS RECOVERED** — curl example.com + google.com rc=200 after ~1h40m outage (~00:40 → ~02:19 UTC). Direct-site fetching works again immediately; no waiting period needed. browser.open attempted once (woodworm.tv/pages/contact-us) → 404, page does not exist — NOT retried (one attempt per run). **All 5 re-check-queue leads rescued on the companies' own pages via curl** (Woodworm homepage, Tact Squad /contact, Palomino homepage, EzyMart homepage, Hogl /impressum) and re-verified 5/5 — the re-check queue is now CLOSED except Indufesa (out of scope, never add). **Fetcher improvement:** run52-fetch.py now also checks legal pages (/impressum, /impressum.html, /kontakt, /mentions-legales, /contact.html, /imprint) — Hogl was found on /impressum, which the old page list never fetched. **Consolidate note bug (run 52):** the raw-collection step overwrites each lead's `note` with `""`, so a note added to a fetch-leads JSON is silently wiped — if a caution note matters (e.g. Woodworm trading status), fix it by hand in runN-verified.json + runN-confirmed.json + the CSV row BEFORE the Notion run.
- **Search-snippet rescue rules (run 50, all 7 re-checks):** accept ONLY a snippet from the company's own domain showing the literal email (Lowa: lowa.com accessibility declaration, crawled 1 day ago — RESCUED). Reject: no literal email anywhere (Woodworm, Tact Squad, Palomino, EzyMart); a trade-association directory listing (Hogl: WKO membership directory PDF — pointer, not own-page); a wrong-scope company even if the email were real (Indufesa: Honduran hardware/Do-it-Center, not apparel). Registry checks that WORKED via search snippets and are worth using as corroboration (never as the email source): UK Companies House (Woodworm Ltd dissolved 22 Oct 2013; Palomino entities mostly dissolved), Australian ABN Lookup (EzyMart Australia Pty Ltd active).
- **Wikipedia harvest (run 49, works when fetch works):** Wikipedia API lists ("List of convenience stores" 293 bullets, "List of hypermarkets" 475 bullets) are a rich long-tail source; parser must handle "===" country sub-sections (109 country values fixed in run 49). Yield is low (~2%) but it is one of the last untapped bulk routes.
- **App-listing checks (run 49 precedent):** a brand's official Google Play listing / own IG replies can corroborate an email when the site itself is unreachable (Brascol, BoohooMAN) — Tier B at best, flag "verify before mailing".
- **Import data (untried at run 50, next route):** Panjiva/ImportYeti-style shipment records name the brands importing from Bangladesh — use them to BUILD the candidate list (company names), never as the email source; the email still has to come from the company's own page. Volza/Panjiva snippets also surfaced in run-50 searches, so the data is reachable via search when egress is dead.
- **Notion schema ALTER — safe procedure (run 50, verified):** fetch the data source first, save the full Status option list (42 options, all to_do; Bounced gray, rest default; em-dash names "Excluded — do not send" / "Held — do not send"); build `ALTER COLUMN "Status" SET STATUS ('a', 'b', ...)` with the bare-name form (run-30 precedent) listing EVERY option plus the new one; pass it as real UTF-8 via Python subprocess (never through `unicode_escape` — run 40's mojibake came from exactly that); re-fetch and byte-verify all options + em-dashes afterwards. `notion-update-data-source` takes `data_source_id` + `statements` (`sql`/`properties` are silently ignored).
- **Copy-run checklist (run 50 fix):** when copying run N scripts to run N+1, the append + notion note templates contain the literal text "(run N batch …)" — `sed 's/run49/run50/g'` does NOT catch it (it says "run 49", not "run49"). Check and fix by hand before appending; the run-50 copy was caught by the pre-run check. **Run 51 addendum:** the same copy missed it AGAIN (sed left "(run 50 batch …)" in run51-append.py + run51-notion.py — caught by the pre-run grep). Also check the consolidate DP-only branch: it still planned Dec 28 → Dec 29 in run 51's copy — re-plan it to the current top-up dates every run. After copying, always run `grep -n "run 50\|run50" run51-*.py` (expect zero hits) and `python3 -m py_compile run51-*.py` before doing anything else.

## 10. What "good" looks like after skill-up

- A run checks 25 companies with ~25–30 searches, finds 3–8 new verified
  leads, and appends them to the CSV + Notion in the same run.
- No lead lives only in a JSON file. No two agents write the CSV at once.
- Every batch file is exactly 100, every address in it is in the CSV with
  the matching Planned date, and every weak source is flagged
  "verify before mailing" in the batch file and the CSV Note.
- The Dec 15 batch is topped up to 100 and Dec 16+ batches are built from
  new verified research only — the Sendable sheet is finished.

## 11. Scrapling rescue pass — too slow sequential (run 65, 2026-12-01)

- A sequential Scrapling pass over contact/FAQ/customer-service pages (19 pages × up to 40s each per candidate) stalls: 11 minutes on ONE candidate (Made With Love) with no result. It did rescue 1 lead (Grace Loves Lace press@ from /pages/contact) before being killed.
- Do NOT run Scrapling rescues sequentially over many pages. If a rescue pass is needed again: cap it at 3–4 pages per candidate (contact, FAQ, help), run candidates in parallel (ThreadPoolExecutor, as the main fetcher does), and set a hard per-candidate time budget. Or leave JS-gated not-founds for the live-browser retry queue (Veiled Collection, Sansha, Lulus, Bloch, Maaji FAQ).
- Fetcher page list now includes FAQ/help/about pages (run 65) — that alone found Fleur du Mal fleur@ (FAQs) and Wolf & Rita customercare@ (FAQ) via plain curl. Always extend the curl page list before reaching for Scrapling.
- Consolidate rules added run 65: company-token + generic-suffix inboxes (bailey-service@) and brand-voice generic inboxes (love@) are brand inboxes, not named persons — keep them.
- Notion script bug (runs 64–65): the --test lead is created AGAIN in the full run, leaving a duplicate page. Fix: exclude the test lead from the full run. Until fixed, check with notion-search after each run and trash any duplicate (recoverable via restore).
