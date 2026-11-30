# Automation Blueprint — Order → Spreadsheet → Notification

> **Sample — fictional scenario created for portfolio demonstration, not a real client order.**
> All business names, tools, examples and figures are fictional and illustrative, created only to show what this deliverable looks like. No real client, review, order data, API key, password or business contact details are included. Never put real API keys or passwords in a workflow document.

**Service:** Data Analysis / Automation (Service 5) · **Prepared for:** a fictional small online shop (illustrated with the fictional boutique "Thread & Hue") · **Format:** step-by-step Zapier/Make-style workflow blueprint + test checklist.

---

## The problem (fictional scenario)

The shop owner sells through her website, Instagram Shop and a marketplace. Every evening she copies each day's orders by hand into a spreadsheet — order number, customer name, product, amount — then messages her packing helper with the next day's list. Copying takes 20–30 minutes a night, and about once a week a row is copied wrong: a wrong size, a wrong address, or an order missed entirely. She asked for a workflow that does the copying for her, tells her helper automatically, and never touches money or customer payments.

**Goal, in one sentence:** when a new order arrives, a row appears in the spreadsheet within a minute, the packing helper is notified, and the owner can see at a glance that it worked — without anyone copying anything by hand.

**What this workflow does NOT do:** it does not take payments, change prices, refund orders, contact customers, or update stock. Those stay human jobs. This is a copying-and-notifying workflow only, which is exactly why it is safe to automate.

---

## The workflow at a glance

```
New order placed (website / marketplace)
        ↓
Step 1 — TRIGGER: the shop platform sends the order
        ↓
Step 2 — FILTER: is this a real, paid order? (skip test orders and cancellations)
        ↓
Step 3 — LOOK UP: does this order ID already exist in the sheet? (skip if yes)
        ↓
Step 4 — ADD ROW: one row per order in the Orders spreadsheet
        ↓
Step 5 — NOTIFY: message the packing helper with the day's list (batched, once a day)
        ↓
Step 6 — LOG: the workflow records what it did, so failures are visible
```

**Tools (illustrative — use whichever the shop already pays for):** Zapier or Make as the workflow tool; the shop platform's own order feed (e.g. Shopify, WooCommerce, or the marketplace's order export) as the trigger; Google Sheets as the spreadsheet; Slack, WhatsApp or email as the notification channel. No new tool is required if the shop already uses these.

---

## Step-by-step setup

### Step 1 — Trigger: a new order

- **Trigger:** "New order" in the shop platform (or "New paid order", if the platform offers it).
- **What the trigger sends:** order ID, order date/time, customer name, product name(s), quantity, total amount, delivery address, and order status.
- **Set up:** connect the shop platform to Zapier/Make using the platform's official integration. The owner logs in herself and grants access — the workflow builder never asks for her password, and the password is never written in this document.
- **If the platform has no direct integration:** use its "new order email" as the trigger instead (the workflow reads the order email), or a scheduled export. This is slower (up to 15 minutes) but works.

### Step 2 — Filter: only real, paid orders

- **Rule:** continue ONLY if order status = "Paid" AND total amount > 0 AND the order is not marked "Test".
- **Why:** test orders, cancelled orders and $0 orders must never reach the packing list. A filter that lets a test order through is worse than no filter — the helper packs a box for nobody.
- **Edge case:** "Cash on delivery" orders. If the shop takes COD, add a second path: COD orders go through with status "COD — payment on delivery", clearly labelled, so the helper never confuses them with paid orders.

### Step 3 — Look up: stop duplicates

- **Action:** search the Orders spreadsheet for the order ID.
- **Rule:** if the order ID already exists, STOP — do nothing, and write "duplicate skipped" in the log. If it does not exist, continue.
- **Why:** shop platforms sometimes send the same order twice (a retry after a hiccup). Without this step, the helper packs the same order twice. This one step prevents the most expensive mistake in the whole workflow.

### Step 4 — Add a row to the spreadsheet

- **Spreadsheet:** one Google Sheet, "Orders", with exactly these columns (in this order):

| Column | Example (fictional) | Notes |
|---|---|---|
| order_id | TH-1001 | The platform's order ID — the unique key |
| order_date | 2026-10-03 | Date only, `YYYY-MM-DD` |
| customer_name | (customer's name) | Never share this sheet outside the shop |
| product | Embroidered Kurta | One row per order; multiple items go in `items` |
| items | Embroidered Kurta × 1 | Full item list if more than one product |
| quantity | 1 | Total units in the order |
| total_usd | 64.00 | As charged, in the shop's currency |
| channel | Website | Website / Instagram Shop / Marketplace |
| status | Paid | Paid / COD / Cancelled |
| added_by | automation | "automation" or a person's name — so errors can be traced |

- **Rule:** the workflow writes the row; no human edits the sheet's structure (adding or renaming a column breaks the workflow). Humans may add a "notes" column at the far right — the workflow ignores columns it does not write to.

### Step 5 — Notify the packing helper (batched, once a day)

- **When:** once a day, at a fixed time the owner chooses (e.g. 6 pm), the workflow sends ONE message listing all of today's new orders — not one message per order.
- **Why batched:** ten orders = ten interruptions if notified one by one; one message at 6 pm = one list the helper can work from. The owner chose batching deliberately.
- **Message (template):**
  > "Today's orders — [DATE]: [N] new orders. [Order ID] — [Product] × [Qty] — [Customer first name]. Full details in the Orders sheet: [SHEET LINK]."
- **Channel:** whichever the helper actually reads — Slack, WhatsApp or email. The fanciest channel is not the best one; the one the helper checks is.

### Step 6 — Log: make failures visible

- **Log sheet:** a second tab, "Automation Log", with one row per run: timestamp, order ID, result (row added / duplicate skipped / failed), and the error message if it failed.
- **Rule:** the owner checks the log every morning for 30 seconds. A workflow that fails silently is worse than no workflow — an order that never reached the sheet is an order that never gets packed.
- **Alert:** if a run fails, the workflow sends the owner one email immediately: "Order [ID] could not be added to the sheet — [error]. Please add it by hand and check the connection."

---

## Test checklist (run before going live)

Run every test with real (fictional-sample) orders first — never test on live customer orders.

| # | Test | Expected result | Pass? |
|---|---|---|---|
| 1 | Place 1 test order (paid) | 1 row appears in the sheet within 5 minutes, all fields correct | ☐ |
| 2 | Place the same test order twice (simulate a platform retry) | Only 1 row in the sheet; log says "duplicate skipped" | ☐ |
| 3 | Place a test order, then cancel it | No row added (filter stops it), or the row is marked Cancelled — whichever rule the owner chose | ☐ |
| 4 | Place a $0 / free-sample order | No row added | ☐ |
| 5 | Place 3 test orders in one day | The 6 pm message lists exactly 3 orders, with the right products and quantities | ☐ |
| 6 | Disconnect the sheet (rename it briefly), place a test order | Owner receives the failure email within 5 minutes; the order is not lost — it is in the log | ☐ |
| 7 | Check the sheet after 3 days of tests | Every test order is present exactly once; no column was renamed or moved | ☐ |
| 8 | Helper reads the 6 pm message and packs from it | Helper confirms the list matched the sheet, with no missing or extra orders | ☐ |

**Go-live rule:** all 8 tests must pass, three times each with real test orders, before the workflow touches a live order. If a test fails twice, stop and fix the step — do not go live and "see how it goes". The fallback is always the old way: copy orders by hand for a day while the workflow is fixed.

---

## Running it — weekly routine (5 minutes)

| When | Who | What |
|---|---|---|
| Every morning | Owner | Glance at the Automation Log: any failures? If yes, add the order by hand and check the connection. |
| Every evening | (automatic) | 6 pm batched message goes to the helper. No human action needed. |
| Every Friday | Owner | Count rows added this week vs orders in the shop platform. They must match. If they do not, the missing order IDs are in the log. |
| Monthly | Owner | Check the workflow tool's usage (tasks/Zaps used) against the plan limit, so it never stops mid-month for an unpaid limit. |

## Estimated saving (ESTIMATE — not a guarantee)

Copying orders by hand takes the fictional owner roughly 20–30 minutes a night, or about 2.5–3.5 hours a week. If the workflow runs correctly, that copying time falls to the 5-minute daily log check — an estimated saving of roughly 2–3 hours a week. The saving is only real if the tests pass and the log is actually checked; a workflow nobody monitors saves nothing and hides mistakes instead.

## Safety notes (read before building)

- **No credentials in this document or in the workflow's notes.** API keys and passwords live in the workflow tool's own secure connection screen, entered by the owner. If a key ever appears in a sheet or a message, revoke it and make a new one.
- **Customer data stays in the shop's own systems.** The spreadsheet is shared only with the owner and the packing helper. It is never shared with a link that "anyone can view".
- **The workflow never contacts customers.** It writes to a sheet and messages the helper. Customer emails, refunds and delivery messages stay human.
- **Keep the manual way as a backup.** The owner should still know how to add a row by hand — the day the workflow breaks will be a busy day.

*— Mafars (Mafars), Service 5: Data Analysis / Automation. AI-assisted draft, human-edited and reviewed. Fictional scenario for portfolio demonstration.*
