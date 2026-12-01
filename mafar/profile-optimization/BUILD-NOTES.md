# Mafars profile-optimization — build notes (2026-12-01)

Built after Boss's approval (2026-12-01 10:00) of PROFILE-OPTIMIZATION-PLAN.md.
No live Fiverr edits, no contact, no publishing — files only, ready for upload
from desktop when Boss gives the go-ahead for each step (A1–A4 in the plan).

## 1) Portfolio PDFs — `portfolio-pdfs/` (6 files)
Each PDF: project name, the §5.3 draft description verbatim, FICTIONAL/SAMPLE
banner on page 1, service/industry/duration/indicative price/date, and a
"What's inside this sample" summary drawn from the source sample file.

| File | Project | Pages |
|---|---|---|
| p1-sweet-crumb-bakery-prompt-library.pdf | Sweet Crumb Bakery – Prompt Library ★ PINNED | 2 |
| p2-bright-smile-dental-ai-workflow-plan.pdf | Bright Smile Dental – AI Workflow Plan | 1 |
| p3-lather-and-leaf-keyword-research-pack.pdf | Lather & Leaf – Keyword Research Pack | 2 |
| p4-glow-botanica-product-descriptions.pdf | Glow Botanica – Product Descriptions | 1 |
| p5-supplier-contact-list-data-cleanup.pdf | Supplier Contact List – Data Cleanup | 1 |
| p6-thread-and-hue-monthly-sales-report.pdf | Thread & Hue – Monthly Sales Report ★ PINNED | 2 |

Char-count verification (script-checked, extracted verbatim from the plan):
P1 name 35 / desc 642 · P2 name 38 / desc 602 · P3 name 37 / desc 569 ·
P4 name 36 / desc 545 · P5 name 36 / desc 562 · P6 name 35 / desc 655.
All names within 15–50, all descriptions within 120–1,400. PDF text extraction
re-confirmed each name + full description present verbatim.

## 2) Gallery images — `gallery/` (8 files, PNG 1280×769, 43–50 KB each)
Brand colours only: navy #1E2A78, teal #0E7C86, amber #F2A93B.
Measured text area 11.6–14.4% of the image (under the 20% guideline).

| File | Content |
|---|---|
| gig-01-what-you-get.png | 30 / 60 / 60 min · 5 / 15 / 30 prompts · $15 / $35 / $75 · 2 / 3 / 5 days |
| gig-01-sample-proof.png | P1 — 10 tested prompts |
| gig-02-what-you-get.png | 10 / 25 / 50 keywords · $15 / $40 / $80 · 2 / 4 / 6 days |
| gig-02-sample-proof.png | P3 — 25 keywords mapped |
| gig-03-what-you-get.png | 500 / 1,000 / 1,000 words · 1 / 1 / 2 articles · $10 / $25 / $55 · 2 / 3 / 5 days |
| gig-03-sample-proof.png | P4 — 5 descriptions · 60–80 words |
| gig-04-what-you-get.png | 100 / 300 / 600 rows · revisions 1 / 2 / 2 · $20 / $40 / $75 · 2 / 3 / 5 days |
| gig-04-sample-proof.png | P5 — 20 clean rows · 0 empty cells |

Layout bug found + fixed in QA: the big numbers overlapped their unit labels
on the first "What you get" render (PIL anchor); re-rendered and visually
re-checked (gig-01 and gig-04 confirmed clean).

## 3) Gig compilation PDFs — `compilations/` (4 files)
Full sample text per live gig (cover page + fictional banner + rendered sample).

| File | Contents | Pages |
|---|---|---|
| gig-01-ai-consulting-samples.pdf | P1 prompt library + P2 workflow plan | 11 |
| gig-02-seo-samples.pdf | P3 keyword research pack | 4 |
| gig-03-writing-samples.pdf | P4 product descriptions | 3 |
| gig-04-data-entry-samples.pdf | P5 cleaned contact list (+ CSV note) | 4 |

Note: P6 (Thread & Hue sales report) has no compilation PDF — it belongs to
Gig 5 (Data Analysis), which is held until Level 1. Its portfolio PDF (above)
is ready for the profile; a gig-05 compilation can be built at Gig 5 launch.
The P5 compilation references the CSV file but does not embed it; the CSV
(`portfolio/04-data-entry-va/01-cleaned-contact-list.csv`) can be attached
separately at upload time if wanted.

## Tooling
Build script: /tmp/build_mafar.py (+ /tmp/mafar_data.py). Python venv with
reportlab 5.1.2 + pillow 13.0.0 at `profile-optimization/.venv/` (reusable for
rebuilds; re-run `python /tmp/build_mafar.py`).
