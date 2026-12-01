# Mafars website — build notes (Phase 1)

**Built:** 2026-12-01 · **Status:** built locally, NOT deployed (parent deploys + verifies) · **Builder:** subagent, from `~/workspace/mafar/WEBSITE-LINKEDIN-PLAN.md` §3/§7 + Appendix খ, `branding/BRAND-DRAFT.md`, `profiles/upwork-agency-profile.md`, `profile-optimization/PROFILE-OPTIMIZATION-PLAN.md` §5.1 (Fiverr About A), `portfolio/README.md` + the 6 portfolio PDFs. Structure modelled on `~/workspace/property-preservation/website/` (structure, nav, section order, styles.css/main.js patterns only — no PreserveDesk content copied).

## File list (~/workspace/mafar/website/)

| File | Notes |
|---|---|
| `index.html` | Hero (plan §3.3 copy verbatim), trust bar, problem, 5-service summary, 3 sample case studies, dark 4-step timeline, pricing summary, 6 why-us cards, 7-question FAQ, CTA band. FAQPage + ItemList JSON-LD. |
| `services.html` | All 5 services, each: problem → what we do → what you get → what we don't do → price (§7.1 ranges) + sample PDF link. ItemList JSON-LD. |
| `process.html` | 4 steps in detail + what-you-send / what-you-get-back table + the 4 fit-call questions. |
| `pricing.html` | 3 plans (Free pilot $0 / Project from $500 / Monthly retainer from $800/mo) + §7.1 detail table + payment terms + "what we never promise". Links `pricing.md`. |
| `why-us.html` | 6 cards + "What we will never do" list (incl. no fake reviews, no black-hat SEO, no off-platform poaching of Fiverr/Upwork buyers). |
| `about.html` | Boss bio adapted from the approved Fiverr About A / Upwork draft (Jahidul Hasan Jubair, founder of Mafars). Logo mark as the visual — NO photo (see below). 5 agents listed by role number only (Agent 1–5), no names — the agent briefs give roles, not personal names. |
| `pilot.html` | §6 rules (max 2–4, at most 2 at once, 1 week, 1 revision, feedback call) + per-service free-scope table + who qualifies / who doesn't + apply via LinkedIn DM. |
| `contact.html` | NO form (see below). Fit-call section + 3 contact cards: LinkedIn company page, Fiverr profile (mdjubair604), Facebook page. |
| `404.html` | Simple 404 with home/pricing links. |
| `sitemap.xml`, `robots.txt`, `llms.txt`, `pricing.md` | 8 pages in sitemap; llms.txt + pricing.md machine-readable. |
| `styles.css` | PreserveDesk CSS recoloured to brand: navy `#1E2A78`, teal `#0E7C86`, amber `#F2A93B`, light grey `#F2F4F7`, ink `#2B2F36`; fonts Poppins SemiBold (headings) + Inter (body) via Google Fonts. Same responsive breakpoints + reveal motion. |
| `main.js` | Mobile nav toggle + reveal-on-scroll only. No contact-form code (no form on this site). |
| `images/mafars-icon-only.png` / `.webp` | Logo mark, copied from `branding/` (also used as favicon + apple-touch-icon). |
| `images/mafars-logo-dark.webp` | Dark-background logo, copied from `branding/` (referenced in Organization JSON-LD). |
| `images/og-image.png` | 1200×630, built with PIL from the logo mark + brand colours + text only. NO AI-generated people imagery, no stock photo. |
| `samples/p1–p6-*.pdf` | All 6 portfolio PDFs copied verbatim from `profile-optimization/portfolio-pdfs/` so sample links resolve. |

## Sample case studies (3, on index.html; services page links all 5 relevant PDFs)

Built ONLY from the 6 real portfolio projects; each card is labelled **"SAMPLE — DEMO BUILD, NOT A REAL CLIENT ORDER"** and the section states all names/products/figures are fictional:

1. **Sweet Crumb Bakery — Prompt Library** (P1): baseline (no time to write; generic AI sounded robotic) → 10 tested prompts → output: 10-prompt reusable library.
2. **Lather & Leaf — Keyword Research Pack** (P3): baseline (competing on generic terms it could never win) → 25 keywords with intent, mapped to pages → output: 25-keyword table. No ranking promise stated.
3. **Thread & Hue — Monthly Sales Report** (P6): baseline (30 orders in a raw spreadsheet, no summary) → cleaned + calculated by category/channel → output: one-page summary, $1,692 / 30 orders / AOV $56.40 — figures explicitly labelled as from the sample data file, not a real business.

No invented revenue, clients, or results anywhere on the site. No testimonials, client logos, "100+ clients", "10+ years", "No. 1", ranking/sales/revenue guarantees, or money-back guarantees. The words "guarantee"/"testimonial"/"money-back" appear ONLY in negations ("No ranking guarantee…", "There are no client testimonials on this page…", "we may ask for an honest testimonial — asking only, never pressing").

## Assumptions made during the build

1. **Base URL `https://mafars.vercel.app`** used for canonical + OG + JSON-LD + sitemap (plan §3.6 step 5 proposes project name `mafars` → `mafars.vercel.app` as temporary). Must be changed everywhere if the real domain differs.
2. **Fiverr starter packages $10–$20** mentioned on the pricing page as the marketplace reference (from the profile-optimization plan §0: Gig 1 $15/$35/$75, Gig 2 $15/$40/$80, Gig 3 $10/$25/$55, Gig 4 $20/$40/$75 — Basic $10–$20).
3. **"Based in Dhaka, working US/UK hours"** in footer/About — from plan §3.2 (About: "Dhaka + US/UK সময়").
4. **Hero has no photo** — plan §3.4 forbids AI-generated hero images and stock-photo teams, so the hero is a plain navy gradient (hero-plain style from the model) with no image.
5. **Payment route wording:** "The exact payment route is agreed with you in writing, in the quote" — the plan (§7.2) lists Payoneer/bank/Stripe as a Boss decision, so no specific route is named on the site.
6. **"Within one working day"** reply promise on pilot/contact pages — the plan says inbox replies within 24 hours for Fiverr and LinkedIn replies "within 24 hours" (§4.6 engagement); applied the same standard to LinkedIn DM replies. Boss can change it.
7. **FAQ Q7 "How do we pay?"** answered with the plan's payment terms (50% upfront / monthly in advance) without naming a payment route (see #5).

## Placeholders / things needing Boss's decision (plan §10)

| # | Item | Status on site | Needs from Boss |
|---|---|---|---|
| 1 | **Domain** | Temporary `mafars.vercel.app` used everywhere (canonical/OG/sitemap/JSON-LD). | `mafars.com` / `mafars.agency` / other — then update all URLs + redeploy. |
| 2 | **Business email** | No email address anywhere on the site. Contact page says so plainly. | `hello@mafars.com` (needs domain) or a Gmail to display. |
| 3 | **Booking / Calendly** | No Calendly link, no form. Fit calls arranged via LinkedIn DM "for now". | Calendly link (whose calendar?) or a contact form + email. |
| 4 | **About-page photo** | NO photo — logo mark used as the visual. No stock photo of a person used. | Boss's photo + final bio approval (plan §3.3: About copy needs Boss approval). |
| 5 | **Pricing approval** | §7 prices shown as proposed in the plan ("from $500" / "from $800/mo" + §7.1 ranges). | Boss to confirm the §7 ranges before the site goes live to customers. |
| 6 | **LinkedIn profile** | Site links only to the company page. No personal-profile claims. | Headline/About/Featured drafts (plan §4.3) — separate work, not this build. |
| 7 | **Payment route** | Not named on the site (see assumption #5). | Payoneer / bank / Stripe — needed before the first quote. |
| 8 | **Google Search Console + Analytics** | Not added (plan §3.6 step 6 — needs Boss's Google account). | Approval + account access, Phase 2. |
| 9 | **"3 years providing ai consulting and seo"** | NOT used anywhere. The live Fiverr profile carries this experience headline, but its basis was not in my sources, so it was left out rather than repeated. | Boss to confirm if/when this claim should appear on the site. |

## Verification performed (local, 2026-12-01)

- **Internal links:** all `href`/`src` on all 9 pages resolve to files present in the site (script-checked, 0 broken). External links are the 3 social URLs only.
- **Title/meta/OG:** every page has a unique title (23–55 chars, all ≤60), meta description (62–149 chars, all ≤160), OG title/description/image + Twitter card + canonical. Index title: "Mafars — SEO, content & AI workflows for Shopify brands" (55).
- **JSON-LD:** Organization on all 9 pages; FAQPage (7 Q&As) on index; ItemList (5 services) on index + services. Sitemap URLs all exist.
- **PreserveDesk leakage:** `grep -ri preservedesk` → zero matches. No PreserveDesk names, prices ($5.50/$325/$525/$959), services, or email anywhere.
- **OG image:** 1200×630 confirmed; visually checked — navy/teal/amber, logo mark, "MAFARS", tagline, no people.
- **Banned-claim scan:** no "100+ clients" / "10+ years" / "No. 1" / invented clients or revenue; guarantee/testimonial/money-back hits are negations only (listed above).
- **Not verified (needs parent/deploy step):** live rendering in a browser, mobile viewport check, load time, Vercel deploy, Search Console/Analytics. No money spent, no external assets bought, nobody contacted, nothing posted.
