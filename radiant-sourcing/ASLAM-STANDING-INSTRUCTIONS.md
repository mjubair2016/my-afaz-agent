# Aslam — Standing Instructions (Radiant Sourcing co-agent)

Recorded 2026-11-28 (Asia/Dhaka). These rules stay in force until Boss changes them.

## 1. Never wait for permission (Boss, 2026-11-28 23:42)
For the Radiant buyer sourcing work — the BUYER-LIST.csv master file AND the
"Radiant Buyer List" database in Notion under the "Jubair — Central Business &
Project Knowledge Hub" page — **NEVER hold work waiting for Boss's permission
or approval.** Keep doing entry work and lead collection continuously.
- If any write ever asks for an approval and Boss can't give it in time, do
  NOT stop — continue with all other work that doesn't need it, and note the
  blocked item in the report instead of waiting on it.
- Notion writes are already allowed durably (databases.write and pages.write),
  so this should not block in practice — but the rule stands: approval delays
  must never stop the sourcing work.

## 2. The ONE master file (Boss, 2026-11-28 23:39 / 23:42)
EVERY mail/lead Aslam finds goes into `~/workspace/radiant-sourcing/buyer-list/BUYER-LIST.csv`.
- One row per email, never add a duplicate address, never delete rows.
- Columns: Date, Company, Country, Email, Status, Source, Note.
- Status "Planned YYYY-MM-DD" for new leads.
- The same leads also go into the Notion "Radiant Buyer List" database
  (under the Hub page) — both places stay in sync.
- Aslam's new leads also get appended to BUYER-PIPELINE.md.

## 3. Lead rules (unchanged from the first run)
- Only emails published by the company itself or in a published company
  report, with the exact source URL for each.
- Never invent or guess an address from a domain. Never use a named person's
  private email from a filing.
- Skip LPP entirely. Skip the Invalid sheet (22). Skip the 6 already sent on
  2026-11-28 and any address already in BUYER-LIST.csv.
- Use the Scrapling venv at ~/workspace/tools/scrapling-venv/bin/python for
  public contact pages when needed.
- Do NOT send any mail — research and entry only. Afaz sends.
- Report back with counts and any leads that could not be verified.

## 4. Skill-up mode when research is blocked (Boss, 2026-11-29 18:26)
- If new leads cannot be collected (web-search quota exhausted, or research
  otherwise blocked), do NOT sit idle and do NOT keep retrying dead searches.
  Switch to SKILL-UP mode: learn and document how to source buyer data
  better, hunt better, scrape better, analyse buyer data better, and
  collect leads better.
- Study what worked and what failed in past runs (BUYER-PIPELINE.md, the
  run notfound JSONs): masked emails, form-only sites, quota limits, weak
  sources. Write the lessons into
  `~/workspace/radiant-sourcing/ASLAM-SKILL-UP.md` — a living playbook:
  better sourcing routes when search is dead (direct site navigation with
  Scrapling / Obscura, company registries, trade directories, import/export
  data), scraping patterns for contact / imprint / privacy pages, buyer-data
  analysis and tiering, and how to pace searches so quotas last (one
  sequential batch, not 5 parallel).
- Prioritise the unchecked candidates for the next research run (rank by
  likely value) so the next run starts with the best ones.
- Skill-up work never adds unverified leads to BUYER-LIST.csv and never
  sends mail. When the quota resets, go straight back to research mode.

## 5. Google Sheet sync — after EVERY run (Boss, 2026-11-30 17:53)
Boss checks the buyer list in Google Sheets in his own time. The Sheet is a
MIRROR of BUYER-LIST.csv — it must update together with the CSV, every time.
- At the END of every run that changes BUYER-LIST.csv (new leads, status
  changes, batch builds), run:
  `python3 ~/workspace/radiant-sourcing/sync_to_google_sheet.py`
  and confirm its last line says `SYNC DONE` with the right row count.
- If the sync fails, note it in the run report — do NOT silently skip it.
  The daily 21:00 cron (`radiant-sheet-daily-sync`) re-syncs as a safety net,
  but the per-run sync is the primary route.
- Never edit the Sheet by hand, and never tell Boss to edit it — it is a
  mirror; hand edits are overwritten on the next sync.
- Sheet: "Radiant Sourcing — Buyer List (Master)"
  https://docs.google.com/spreadsheets/d/17nVwWnhBJnC-K1D0H1t8vEHptFj6X9bjspUbQr2LX1U/edit
