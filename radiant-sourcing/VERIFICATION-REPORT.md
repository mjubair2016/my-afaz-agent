# Buyer Email Verification Report — uncle's list
Date: 2026-11-28 (Asia/Dhaka). Prepared for Afaz → Jubayer.
Source file (not modified): `~/workspace/user/files/Filtering_Data.xlsx` — 1 column "Email", header + 1,119 addresses.
Output file: `Verified-Buyer-Emails-2026-11-28.xlsx` (sheets: Summary, Sendable, Risky, Invalid).
No email was sent. No SMTP probe was made. No buyer was contacted.

## Results (exact counts)

| Category | Count |
|---|---|
| Total emails checked | 1,119 |
| **Sendable** (syntax OK + MX found, named mailbox) | **505** |
| **Risky** | **592** |
| **Invalid** | **22** |
| Duplicates removed (case-insensitive) | 0 |
| Bad-syntax addresses | 0 |
| Dead domains (NXDOMAIN) | 19 addresses / 17 domains |
| Domains with no MX and no A | 3 addresses / 3 domains |

Risky breakdown (592): role accounts with working MX 574; no MX but A record exists 14; MX inconclusive (DNS SERVFAIL) 4.
Invalid breakdown (22): domain does not exist 19; domain exists but no MX and no A 3.

## Method — read this, it matters
1. Syntax: strict regex + label checks. **0 failures** — the list was already clean on syntax.
2. Duplicates: case-insensitive match on the full address. **0 duplicates.**
3. MX lookup: first tried the VM's local DNS (`dig`). It was **unreliable**: it found MX for only 305 of 1,006 unique domains and returned synthetic A records (198.18.x.x) even for a nonexistent test domain. So every MX verdict was re-checked with **Google DNS over HTTPS (dns.google)**. Google DNS confirmed all 305 local MX hits and found MX for **664 more domains** the local resolver had missed. Final verdicts use Google DNS only.
4. Role accounts (`info@`, `sales@`, `admin@`, `zentrale@`, `buying@`, etc.): kept in Risky, **not discarded** — most are the company's published inbox and are usable. They are separated only because a shared inbox replies less often than a named person.
5. Disposable domains: 0 found in this list.
6. Free-mail providers (gmail/yahoo/hotmail/aol etc.) in Sendable: 20 — named mailboxes with MX, but personal addresses; confirm they belong to the buyer before sending.

## Top 10 domains (Sendable + Risky)
1. t-online.de — 20
2. bluewin.ch — 12
3. aol.com — 11
4. aon.at — 7
5. volny.cz — 5
6. skynet.be — 5
7. web.de — 4
8. otenet.gr — 4
9. rogers.com — 4
10. gmx.de — 4

Note: the top domains are mostly European ISP/free-mail providers — this is an old list, and many addresses are personal mailboxes. Expect lower reply rates than a fresh named-contact list; the 6 verified-public buying inboxes in BUYER-PIPELINE.md (KiK, Takko, Castro, Renuar, Pepco, Ernsting's family) are the better first batch.

## How to use the workbook
1. Mail the **Sendable** sheet first, in small batches (5–10/day) from Radiant's Outlook, with the company profile attached.
2. Then the **Risky — Role account** rows (they are real published inboxes, just shared).
3. The 14 "No MX (A only)" and 4 "MX not checked" rows: verify individually before any send.
4. **Never mail the Invalid sheet** (19 dead domains + 3 no-mail domains).
5. Columns in every sheet: Email, Domain, Status, Reason, Original row number (row in Filtering_Data.xlsx, header = row 1).

## Company profile — facts extracted (Radiant_Sourcing_Ltd_Profile.pdf, 13 pages)
Copied to `~/workspace/radiant-sourcing/Radiant_Sourcing_Ltd_Profile.pdf` (original untouched).
- Company: **Radiant Sourcing Ltd.** — tagline "Beyond Sourcing – Building Partnership". **Founded 2024** (profile: "Company Profile Since 2024", "Founded in 2024").
- Website: www.radiantsourcing.net — Email: info@radiantsourcing.net — Phones: +880 1970 796 449 / +880 1601 677 767.
- **No street address** appears anywhere in the profile.
- Products: woven, knit, sweater, lingerie — men, women, kids.
- Services (profile): competitive & spot price, design & development, sampling & manufacturing, QA & testing, compliances & certifications, global market sourcing, e-banking, swift commercial support.
- Manufacturing: production capacity **1,000,000 pcs/month**; certified factories **BSCI, SEDEX, WRAP, OEKO-TEX, ACCORD, ALLIANCE**; in-house QA & compliance team; advanced sample development center; flexible MOQ. Profile claims "100% on-time shipment record" (profile claim, not independently verified).
- Clients listed in the profile: **Forever 21, Crazy Line, Red Tape, Styleko, Lucci, GEMO**.
- Team (profile, "Meet the Team" page): Chairman Ibrahim Mia; CEO Md Mizanur Rahman; Executive Director Jahidul Hasan; Finance Director Md. Aslam Uddin Bhuiyan; Sales & Marketing Director Moustaq Ahamed; **Sourcing Director Jafrul Hasan Junait**; Director Mst. Rumana Binte Sayed.
- Profile metadata: created in Canva, author "Jafrul hasan Junait", Dec 2025.
- These facts have been inserted into OUTREACH-DRAFTS.md (sender details + attachment). Sender phone: both numbers are listed in the profile without naming whose is whose — Jubayer should confirm which number to use as his own.

## Still missing before sending
- Outlook connection (not yet connected) — sending is to be done from Radiant's own Outlook.
- Jubayer's confirmation of the drafts and of which phone number is his.
- Old buyer contacts (mailed before, no reply) — not in this file; when received, verify the same way and use follow-up drafts, not a fresh cold mail.
