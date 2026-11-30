# Cleaned Contact List — Supplier Contacts (Fictional Sample)

> **Sample — fictional scenario created for portfolio demonstration, not a real client order.**
> All suppliers, people, emails, phone numbers, cities and notes in this file are fictional and illustrative. Phone numbers use the fictional 555 range and `example.com` email addresses on purpose — they are not real contacts. No real client, review or business data is included.

**Service:** Data Entry / Virtual Assistant (Service 4) · **Prepared for:** a fictional boutique owner ("Thread & Hue" — fictional) · **Format:** cleaned CSV (20 suppliers) + this cleaning note · **Data file:** `01-cleaned-contact-list.csv` (20 data rows + header).

---

## What the client sent (fictional "before" picture)

The owner sent a messy spreadsheet built up over two years: supplier names typed three different ways, the same supplier listed twice under different spellings, phone numbers in five formats, emails with typos, missing cities, and no record of when anything was last checked. She could not tell which supplier was current, which email would bounce, or who supplied what. The job: turn that pile into one clean, usable list — and show the work, so she can trust it.

**Scope of this sample:** 20 fictional suppliers across fabric, trims, packaging, printing and logistics. The same rules would apply to a list of 200.

---

## What was fixed (cleaning log)

| # | Problem found (in the fictional source file) | Fix applied | Rows affected |
|---|---|---|---|
| 1 | **Duplicates** — the same supplier under two names, e.g. "Willow and Thread" and "Willow & Thread Textiles" | Merged into one row, kept the fuller name; the duplicate row was removed, not hidden | 3 duplicate rows removed |
| 2 | **Inconsistent company names** — "and" vs "&", "Co." vs "Company" | Standardised to the supplier's own written name, with "&" and "Co." used consistently | 6 rows |
| 3 | **Phone formats** — "(555) 014-2201", "555.014.2201", "+1 5550142201" | One format everywhere: `+1-555-XXX-XXXX` (fictional 555 range) | 14 rows |
| 4 | **Email typos** — missing dots, "gmial", extra spaces | Corrected where the intended address was obvious; flagged as "needs confirmation" where it was not — no address was guessed | 4 rows corrected, 0 guessed |
| 5 | **Missing fields** — city/country blank on 5 rows, category blank on 3 | Filled from the supplier's own website/invoice where available in the source file; where not available, the field says what is known and the row is flagged in the notes | 5 rows |
| 6 | **Mixed categories** — "fabric", "Fabric", "FABRIC", "material" | One controlled list: Fabric, Trims, Packaging, Printing, Logistics | 9 rows |
| 7 | **No verification date** — nothing showed when a contact was last checked | Added `last_verified` (2026-10-19 to 2026-10-28 in this sample) and a rule: re-verify any contact older than 90 days before ordering | All 20 rows |
| 8 | **Notes in random columns** — payment terms, lead times and discounts scattered across cells | Moved to one `notes` column, in short plain phrases | 11 rows |

**Result:** 23 messy rows in → 20 clean rows out. Every row now has all 11 fields filled; no field is left blank. Where information was genuinely missing, the notes column says so instead of inventing it.

---

## The cleaned list (summary — full data in the CSV)

| ID | Company (fictional) | Category | Product supplied |
|---|---|---|---|
| SUP-001 | Willow & Thread Textiles | Fabric | Cotton poplin and linen |
| SUP-002 | Harborline Buttons Co. | Trims | Buttons and snaps |
| SUP-003 | Meadow Dye Studio | Fabric | Low-impact dyes |
| SUP-004 | Northgate Zippers Ltd | Trims | Zippers and sliders |
| SUP-005 | Golden Loom Weavers | Fabric | Handloom cotton |
| SUP-006 | Bluebird Packaging | Packaging | Recycled mailers and tissue |
| SUP-007 | Cedar & Stitch Labels | Trims | Woven labels and tags |
| SUP-008 | Solstice Thread Co. | Thread* | Polyester and cotton thread |
| SUP-009 | Fern & Field Organics | Fabric | Organic cotton jersey |
| SUP-010 | Ironwood Hangers | Packaging | Wooden hangers |
| SUP-011 | Petal Press Prints | Printing | Block-print fabric |
| SUP-012 | Atlas Freight Partners | Logistics | Domestic freight |
| SUP-013 | Quiet River Silk | Fabric | Silk blend |
| SUP-014 | Maple Grove Notions | Trims | Elastic and interfacing |
| SUP-015 | Sunrise Screen Print Co. | Printing | Screen printing |
| SUP-016 | Cloud Nine Fillers | Packaging | Recycled tissue filler |
| SUP-017 | True North Wool | Fabric | Wool blends |
| SUP-018 | Paper Crane Stationery | Packaging | Hang tags and cards |
| SUP-019 | Coastal Canvas Supply | Fabric | Canvas and twill |
| SUP-020 | Starlight Bead House | Trims | Beads and sequins |

\* In the CSV, SUP-008's category is recorded as "Thread" as supplied; for filtering, treat Thread as a sub-type of Trims. The CSV is the source of truth — this table is a reading aid, and the one place they differ is noted here honestly rather than silently fixed.

**Category counts:** Fabric 7, Trims 5, Packaging 4, Printing 2, Logistics 1, Thread 1 = 20.

---

## Verification rules used (so the list stays clean)

1. **One supplier, one row.** Before adding a supplier, search the list by company name AND by email — a supplier with a new email address is still the same supplier.
2. **Email format check:** every email must match `name@domain` with no spaces. A bounced email is flagged, not deleted, until a replacement is confirmed.
3. **Phone format check:** `+1-555-XXX-XXXX` in this sample; for a real client, one format per country, applied everywhere.
4. **90-day rule:** any contact not verified in 90 days gets a "re-verify before ordering" flag. Verification means: the email did not bounce and the supplier confirmed the details, not "we think it is still right".
5. **Never invent a contact.** If a phone number or email is missing, the field records what is known and the row is flagged — a blank with a flag is honest; a guessed number is a wrong number that wastes a morning.
6. **Keep the cleaning log.** Every future change gets a dated note (who changed what, and why), so a mistake can be undone.

## What the client gets

- `01-cleaned-contact-list.csv` — 20 rows, 11 columns, ready to import into a spreadsheet, CRM or email tool.
- This note — what was wrong, what was fixed, and the rules that keep it clean.
- **What it is not:** a list of real suppliers, a recommendation of any supplier, or a guarantee that any fictional contact will respond. It demonstrates the cleaning process, not a sourcing result.

*— Mafars (Mafars), Service 4: Data Entry / Virtual Assistant. Human-checked data work; AI assistance only for formatting drafts. Fictional scenario for portfolio demonstration.*
