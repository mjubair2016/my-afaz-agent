---
id: mafar-agents-hourly-check
title: মাফার এজেন্ট — ঘণ্টায় আপডেট (৫ এজেন্ট)
enabled: true
mode: task
schedule:
  kind: interval
  timezone: Asia/Dhaka
  at: 2026-11-30T16:15:26
  every: 1h
delivery:
  - chat_id: 1d5894c0-8645-4d39-b7ed-b60da49c095f
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"1d5894c0-8645-4d39-b7ed-b60da49c095f","origin_provider":"main","chat_kind":"direct","provider":"main","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
Mafars hourly agent check — Boss's order (2026-11-30 15:27): every 1 hour, check what Mafars' 5 agents did and report to Boss in the Mafars side chat (this chat).

LIVE INBOX MONITORING (Boss, 2026-12-01 09:53 — SUPERSEDES the old 3x/day inbox routine): Boss ordered constant Fiverr follow-up — a buyer message answered 2 hours late loses the order. EVERY hour, open the Fiverr seller inbox with a browser task on the cloud browser (Environment 1, signed in as mdjubair604) and check for new messages. If a NEW buyer or Mira message arrived since the last check, flag it URGENTLY at the top of the report (buyer name, message preview, time received) — do NOT reply to the buyer yourself; Afaz replies at once on receiving the report, per the buyer-communication skill. Never start delivery or finalize/accept an order without Boss's go-ahead (first 10 orders: Boss's final approval mandatory). If the cloud session is ever logged out, report that to Boss immediately and do NOT retry the saved vault password (it was rejected 4 times).

ONLINE BADGE WATCH (Boss, 2026-12-01 12:01 — he wants the Fiverr profile showing Online 24 hours): during each hourly inbox browser check, also open the public profile https://www.fiverr.com/mdjubair604?public_mode=true and note the exact badge text in the contact card ("Online" with a green dot, or "Offline • <time> local time" with a grey dot, or "Away"). Record the badge in the run-log line and include one short line in the hourly report (e.g. "অনলাইন ব্যাজ: Offline (১২:০৪)"). Never try to force the badge — no auto-refresher, bot or scripted activity; only genuine browsing during the check. If the session is ever logged out, report that to Boss immediately.

The 5 Mafars agents (briefs in ~/workspace/mafar/agents/):
1. Agent-1 AI Consulting / Prompt Engineering — Gig 1 (AI Consulting)
2. Agent-2 SEO + Digital Marketing — Gig 2 (SEO)
3. Agent-3 Writing & Content — Gig 3 (Writing)
4. Agent-4 Data Entry / Virtual Assistant — Gig 4 (Data Entry & VA)
5. Agent-5 Data Analysis / Automation — Gig 5 (held until Level 1; not live yet)

KNOWN GROUND TRUTH (verified — treat these as facts; do NOT contradict them, and do NOT re-derive them from a closed browser window):
- Gig 1 is LIVE since 2026-11-30 ~17:55, verified on the public profile page: https://www.fiverr.com/mdjubair604/help-you-use-ai-in-your-business-and-write-effective-prompts-that-actually-work. A closed browser window does NOT make this unknown — never report Gig 1 as "unverified" or "draft" again unless a new verified check says otherwise.
- Gig 4 is LIVE since 2026-11-30 ~18:37, verified on the live public page: https://www.fiverr.com/mdjubair604/do-accurate-data-entry-spreadsheets-and-virtual-assistant-tasks — Basic $20 / Standard $40 / Premium $75, dashboard ACTIVE 2, DRAFT empty. (Fiverr rejected the old Basic $10 — the minimum package price in this category is $20; Boss approved the new prices 2026-11-30 18:24.)
- Gig 2 is LIVE since 2026-11-30 ~20:24, verified on the live public page: https://www.fiverr.com/mdjubair604/do-keyword-research-and-on-page-seo-for-your-website-or-blog — title "I will do keyword research and on page SEO for your website or blog", Basic $15 / Standard $40 / Premium $80, dashboard ACTIVE 3. (Title A accepted first try; Fiverr accepted the $15 Basic — NO $20 minimum in the SEO category. The $20 minimum was Data Entry-specific. No Revisions field exists in this category, so revision counts 1/2/2 were written into the package descriptions.)
- Gig 3 is LIVE since 2026-11-30 ~20:46, verified on the live public page: https://www.fiverr.com/mdjubair604/write-clear-blog-posts-articles-and-website-content-for-your-business — title "I will write clear blog posts, articles and website content for your business", Basic $10 / Standard $25 / Premium $55, dashboard ACTIVE 4. (Fiverr accepted the $10 Basic — NO $20 minimum in the Writing category either. No Revisions field exists in this category; the 1/2/2 revision counts were written into the package descriptions on 2026-11-30 ~20:53 and verified live on the public page — Basic "+ 1 revision", Standard/Premium "+ 2 revisions".)
- ALL FOUR GIGS ARE NOW LIVE (Gig 1, Gig 4, Gig 2, Gig 3). Gig 5 is held until Level 1.
- Fiverr's minimum package price is category-dependent: ONLY Data Entry enforces $20. AI Consulting accepted a $15 Basic, SEO accepted a $15 Basic, Writing accepted a $10 Basic.
- CLOUD BROWSER SESSION IS SIGNED IN as mdjubair604 — Boss logged in himself on 2026-11-30 ~21:48 and it was verified on the seller dashboard (Md Jubair, [redacted-email], "New seller", "No active orders"). The inbox CAN now be checked via a browser task on the cloud browser (Environment 1). The Fiverr MCP is still buyer-side only and cannot read the inbox. Inbox state at login: 1 conversation (Nadia Smith), Unread(0), no new messages.
- INBOX LAST VERIFIED 2026-12-01 09:15 (live browser check): Unread 0; only conversation Nadia Smith (nadia_79645), last message ~16h ago ("Hi, I checked your service and your work sample, which I like."). No new messages.
- W-9 VERIFIED 2026-12-01 09:21: Fiverr says "You've declared you're not a U.S. person, so you aren't required to complete a Form W-9." W-9 is NOT required — no action needed. Do NOT report W-9 as "confirmed" or "submitted" — it is not required.
- LINKEDIN LAUNCH POSTS BOTH LIVE 2026-12-01 ~00:32 (browser-verified): Post 1 https://www.linkedin.com/feed/update/urn:li:share:7533234946132332545/?actorCompanyId=144187783 ; Post 2 https://www.linkedin.com/feed/update/urn:li:share:7533236431490629632/?actorCompanyId=144187783 . Boss already said "post koro" (2026-12-01 00:18) — do NOT report the launch posts as "awaiting post koro". FACEBOOK launch post still pending — Boss gives the Mafars Page token today (1 Dec); then it goes out via the Facebook MCP (page_id 1401329669739475).
- FACEBOOK MCP: only ভুল থেকে শেখা stays configured; Mafars token comes today; do NOT configure the other 7 pages (Boss, 2026-12-01 01:39).
- PROFILE STRENGTH 7/12 (verified 2026-12-01 09:21); remaining items: portfolio, intro video, expert certifications, awards, education.
- ONLINE STATUS (verified 2026-12-01 12:02–12:04, live browser check): the public profile shows "Offline • 12:04 PM local time" with a grey dot, and "Message Md Jubair / Away" — even while the browser was actively browsing Fiverr. Account Settings > Personal information > Visibility is set to "Online" ("You're currently online. Your Gigs will be shown when the Online Now search filter is selected."), and the seller is NOT set Out of office (dashboard "Available", no dates). Fiverr has no "stay online 24/7" switch; the public badge follows Fiverr's own presence detection and may lag. Do NOT claim the badge is Online unless a live check shows it. The reliable way to show Online is genuine activity, above all the Fiverr mobile app on Boss's phone (logged in, notifications on) — that is Boss's step, not the worker's.

Each hour, check ONLY from real evidence — never invent activity:
- What changed in ~/workspace/mafar/ in the last hour (use `find ~/workspace/mafar -mmin -60 -type f` and `ls -lt`), e.g. new/edited files, new deliverables, updated logs.
- The Fiverr gig-publishing browser tasks are all finished — Gig 1 task (browser-task:83ca7a3d-3941-58ba-a265-f5e26b975775), Gig 4 task (browser-task:9fab5023-4e84-5b95-9894-3cce1d84b0a2), Gig 2 task (browser-task:1c0db860-2c55-5c04-9481-1941c996a10b) and Gig 3 task (browser-task:3dc5587f-5a7b-5253-b5d9-03a3aa8f77f2) are done; Gigs 1, 4, 2 and 3 are live, see ground truth above. No publishing browser task is running right now. Do NOT send any browser task new instructions and do NOT start a browser task for publishing.
- Gig status: all 4 gigs live; Gig 5 held till Level 1.
- INBOX CHECK EVERY HOUR (see LIVE INBOX MONITORING above): open the inbox with a browser task on the cloud browser (Environment 1); record time + unread count + any new message in the run log; report any new message at once as URGENT.
- ONLINE BADGE CHECK EVERY HOUR (see ONLINE BADGE WATCH above): during the same browser check, open the public profile and note the exact badge text; record it in the run log and in the report.

Then send ONE short report to Boss in this chat, in Bengali script (Boss's standing rule — Bengali only), one line per agent: what that agent did in the last hour, or plainly "এই ঘণ্টায় নতুন কোনো কাজ হয়নি" if idle. Include the gig status line, the inbox check result, and any blocker that needs Boss. If NOTHING changed in the hour, still send the short report saying so — Boss asked for an hourly report, not silence. Keep it to a few lines per agent, no fluff, no income promises.

Rules: do NOT publish, post, message, buy, contact anyone, or change any file except the hourly run log (append one line per run to ~/workspace/mafar/HOURLY-LOG.md with time + per-agent one-liners + inbox check result). Do NOT edit MEMORY.md, the gig draft files, or the marketing plan. Do NOT reply to a buyer yourself — flag new messages urgently and Afaz replies. Keep running every hour until Boss asks to stop it.
