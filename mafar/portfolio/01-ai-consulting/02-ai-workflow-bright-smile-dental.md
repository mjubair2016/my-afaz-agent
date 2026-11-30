# AI Workflow Plan — Bright Smile Dental: Inbox Triage + Appointment Reminders

> **Sample — fictional scenario created for portfolio demonstration, not a real client order.**
> All names, people, tools, prices and examples are fictional and illustrative. "Bright Smile Dental" is an invented clinic created only to show what this deliverable looks like. No real client, review, patient data or business contact details are included. This plan is about office administration only — it contains no dental or medical advice.

**Service:** AI Consulting / Prompt Engineering (Service 1) · **Prepared for:** Bright Smile Dental (fictional) · **Format:** step-by-step workflow plan with tools, do's and don'ts.

---

## The fictional clinic — in one paragraph

Bright Smile Dental is a small fictional dental clinic with two dentists, one hygienist and one receptionist, "Maya" (fictional). About 60 patient messages a day arrive by email, web form and phone voicemail notes — appointment requests, "does my insurance cover this?", cancellations, and a few genuinely urgent messages ("I broke a tooth") buried in the middle. Maya spends her mornings sorting messages instead of greeting patients, and reminder calls eat her afternoons. The clinic asked for a workflow that sorts the inbox for her, drafts replies she checks before sending, and sends appointment reminders automatically — without any AI tool ever contacting a patient on its own, and without patient health details ever being pasted into a public AI tool.

**Goal, in one sentence:** Maya touches every message once, urgent messages reach a human in minutes, routine messages get a checked draft in seconds, and no patient misses an appointment because a reminder was never sent.

**What success looks like (illustrative targets, not guarantees):** inbox sorted before 9 am; urgent messages flagged within 15 minutes of arrival during opening hours; reminder messages sent 48 hours and 24 hours before every appointment; Maya's morning sorting time cut by roughly half (estimate — see §6).

---

## 1. The workflow at a glance

```
Patient message arrives (email / web form / voicemail note)
        ↓
Step 1 — COLLECT: everything lands in ONE shared inbox
        ↓
Step 2 — TRIAGE: AI drafts a category + urgency label + a reply draft
        ↓
Step 3 — HUMAN CHECK: Maya reviews, corrects, and sends (or escalates)
        ↓
Step 4 — REMIND: appointment reminders go out 48h + 24h before
        ↓
Step 5 — CLOSE: every message ends as Replied / Booked / Escalated / Waiting
```

**Golden rule, printed on the wall:** *AI drafts. Humans decide. No message leaves the clinic without Maya (or a dentist) reading it first.*

---

## 2. Step 1 — Collect: one inbox, no exceptions

| # | Action | Detail |
|---|--------|--------|
| 1.1 | Create one shared inbox | e.g. `hello@brightsmile.example` (fictional address) — every contact form, email link and "message us" button points here. |
| 1.2 | Route voicemails the same way | The phone system's voicemail-to-email sends the transcript + audio link into the same inbox, so nothing lives only on the phone. |
| 1.3 | Stop the side channels | Staff stop answering booking questions from personal phones or social-media DMs; every reply points the patient to the shared inbox or the phone line. |
| 1.4 | Set opening-hours expectations | An auto-acknowledgement (not an AI reply — a fixed template) says: "Thank you — we read messages during opening hours, Mon–Fri 8 am–6 pm, Sat 9 am–1 pm. If you are in severe pain or bleeding that will not stop, call [clinic phone] now." |

**Why this matters:** triage cannot work if half the messages live in a personal inbox. One inbox is the whole foundation.

---

## 3. Step 2 — Triage: how messages are sorted

Every incoming message gets three labels — category, urgency, and a draft reply. The AI *suggests* all three; Maya confirms or changes them.

### 3.1 Categories (pick one)

| Category | Examples | Target response |
|---|---|---|
| **Book / reschedule** | "Can I move Tuesday to Thursday?" | Reply + booking link within 4 working hours |
| **Insurance / price** | "Does my plan cover a crown?" | Reply with general info + "we will confirm with your insurer" within 1 working day |
| **Treatment question** | "How long does whitening last?" | Dentist-reviewed general answer within 1 working day |
| **Urgent — pain / injury** | "I broke a tooth", "swelling", "bleeding" | Phone call within 15 minutes during opening hours |
| **Admin** | Records request, invoice copy, referral letter | Within 2 working days |
| **Feedback / other** | Thank-you notes, reviews, press | Within 2 working days |

### 3.2 Urgency rules (the AI must follow these, and Maya double-checks)

- **URGENT (red):** any mention of severe pain, swelling, bleeding, a broken tooth, trauma, or "cannot eat / cannot sleep". These jump to the top of the queue and trigger a phone call, not an email.
- **SOON (amber):** appointment requests for this week, cancellations with less than 24 hours' notice, insurance questions blocking a booked treatment.
- **ROUTINE (green):** everything else.

**Safety rule:** the triage prompt includes an explicit instruction — *"When in doubt between two urgency levels, choose the higher one. Never downgrade a message that mentions pain, swelling or bleeding."* A false urgent flag costs Maya a minute; a missed urgent message costs a patient a day of pain.

### 3.3 The triage prompt (template)

> You are sorting messages for a small dental clinic's reception team. Read the message below and return ONLY: (1) Category — one of [Book/reschedule, Insurance/price, Treatment question, Urgent — pain/injury, Admin, Feedback/other]; (2) Urgency — Red / Amber / Green, with one short reason; (3) A draft reply of 60–90 words in a warm, professional tone, using only the facts in the message and in our clinic facts sheet [opening hours, address, booking link]. Do NOT invent prices, availability or medical advice. If the message asks for medical advice, draft: "Thank you — a dentist needs to answer that. We will call you to arrange a consultation." Message: [PASTE MESSAGE TEXT ONLY — no patient record, no full medical history.]

---

## 4. Step 3 — Human check: Maya's 3-minute routine

For every message, Maya does the same four things:

1. **Read the labels.** Is the category and urgency right? Fix it if not — and note the correction, so the prompt can be improved later.
2. **Read the draft.** Check names, dates, prices and promises. Delete anything the AI invented.
3. **Send, escalate, or hold.** Routine: send (with her name on it). Urgent: call, do not email. Treatment question: forward to the dentist with a note, and tell the patient when to expect an answer.
4. **Close it.** Mark the message Replied / Booked / Escalated / Waiting for patient. An inbox with 40 "unread" messages and 0 "waiting" messages is a sorted inbox; an inbox with 0 "unread" and 40 unanswered is not.

**Time budget (illustrative):** a routine message should take Maya about 3 minutes to check and send; an urgent one, a phone call. If checking a draft takes longer than writing from scratch, the prompt is wrong — tell us, and we fix the prompt, not Maya.

---

## 5. Step 4 — Appointment reminders (automatic, but supervised)

| When | Channel | Message (template — fixed text, not AI-generated) |
|---|---|---|
| **48 hours before** | SMS + email | "Hello [FIRST NAME], this is Bright Smile Dental. Your appointment is on [DAY, DATE] at [TIME] with Dr [NAME]. Reply YES to confirm, or call us on [PHONE] to reschedule. — Bright Smile Dental" |
| **24 hours before** | SMS only | "Reminder: your appointment is tomorrow, [DATE] at [TIME]. Reply YES to confirm or call [PHONE] to change it. — Bright Smile Dental" |
| **No reply by 4 hours before** | Phone call | Maya calls once. No answer → a voicemail, and the slot stays booked. |
| **After the visit** | Email (next morning) | "Thank you for visiting. Your next check-up is due [DATE]. Reply to this email or call [PHONE] to book." |

**Rules for reminders:**
- Reminders are **fixed templates** filled from the booking system — the AI does not write them fresh each time, so a patient never receives a wrong time because a model "improved" the wording.
- The booking system is the single source of truth for dates and times. If the reminder and the diary disagree, the diary wins and the reminder is corrected.
- A patient can reply STOP to opt out of SMS reminders; the opt-out is honoured the same day and recorded.
- Reminders never include treatment details or health information — only the appointment time and how to confirm or change it.

---

## 6. Tools — what is needed, and what it costs (illustrative)

| Tool | Job | Illustrative cost note |
|---|---|---|
| Shared inbox (e.g. Google Workspace / Outlook shared mailbox) | One place for all messages | Usually already paid for; no new licence needed in this plan |
| Booking/diary system (the clinic's existing one) | Source of truth for appointments | Already in use — no change proposed |
| AI assistant (e.g. ChatGPT / Claude, team plan) | Triage labels + reply drafts only | Illustrative: roughly $20–30/user/month at 2026 list prices — verify on the provider's site before budgeting |
| SMS provider (e.g. Twilio or the diary system's built-in SMS) | 48h + 24h reminders | Illustrative: a few cents per SMS — verify current pricing; budget by message volume |
| Simple log (a shared sheet) | Weekly count: messages in, urgent flags, corrections, no-shows | Free; Maya updates it in 5 minutes on Friday |

**Estimated time saving (ESTIMATE — not a guarantee):** if Maya currently spends ~2 hours a day sorting messages and chasing confirmations, a working triage + reminder system could plausibly save ~45–60 minutes of that per day once she trusts it — roughly 4–5 hours a week. The saving comes from not re-reading the whole inbox and not making reminder calls that an SMS already handled. Actual results depend on message volume, how often drafts need correcting, and no-show rates, none of which we can promise in advance.

---

## 7. Do's and don'ts

**Do:**
- Read every draft before sending. Every time. No exceptions.
- Keep a clinic facts sheet (hours, prices, insurance notes, booking link) that the AI is allowed to use — and update it the day anything changes.
- Correct bad labels and keep a note of the correction — that note is how the prompts get better.
- Test the whole flow with 10 old (anonymised) messages before going live.
- Tell patients, in the auto-acknowledgement, that replies are checked by the reception team.

**Don't:**
- Never paste a patient's full record, medical history, X-ray notes or insurance number into a public AI tool. Triage uses the message text only.
- Never let the AI reply to a patient directly, without a human reading it first.
- Never let the AI give medical or dental advice, diagnose, or recommend a treatment.
- Never invent availability, prices or insurance coverage in a draft — if the fact is not in the facts sheet, the draft must say "we will confirm and let you know".
- Never use a patient's message as a training example outside the clinic without their consent.

---

## 8. Rollout — 2 weeks, in order

| Week | What happens |
|---|---|
| **Week 1, Mon–Tue** | Set up the shared inbox; write the clinic facts sheet; write the triage prompt. |
| **Week 1, Wed–Thu** | Test on 10 old anonymised messages; fix the prompt where labels or drafts are wrong. |
| **Week 1, Fri** | Maya runs the live inbox with triage for one day, with the old way as backup. Review together. |
| **Week 2, Mon** | Turn on 48h + 24h reminders for new bookings only. |
| **Week 2, Wed** | Extend reminders to all bookings; start the Friday log (messages, urgent flags, corrections, no-shows). |
| **Week 2, Fri** | Review week 2: what was corrected most? Fix the prompt or the facts sheet. Decide whether to keep, adjust or stop. |

**If it is not working:** the fallback is the old way — Maya sorts by hand and calls every patient. Nothing in this plan deletes or replaces the old way until the new way has proven itself for two full weeks.

*— Mafars (Mafars), Service 1: AI Consulting / Prompt Engineering. AI-assisted draft, human-edited and reviewed. Fictional scenario for portfolio demonstration.*
