---
id: co-agent-status-daily-2330
title: Co-agent status board refresh 23:30
enabled: true
owner: goal:co-agent-status-board
mode: task
schedule:
  kind: daily
  timezone: Asia/Dhaka
  time: 23:30:00
delivery:
  - chat_id: f4445930-89f7-43b0-8320-df35485f0da3
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"f4445930-89f7-43b0-8320-df35485f0da3","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
Daily co-agent status board refresh (Boss's rule, 2026-11-29). Every day at 23:30 Asia/Dhaka:

1. Check the latest real activity of the three co-agents by reading file timestamps and counts (never invent numbers):
   - Aslam / Radiant: ~/workspace/radiant-sourcing/ (BUYER-PIPELINE.md, NEXT-BATCH files, buyer-list/BUYER-LIST.csv, MAIL-LOG-*.md) — how many leads added, how many mails sent/bounced/replied.
   - Apu / ICP: ~/workspace/icp/ and ~/workspace/icp/proposals/ — how many new proposals, latest research file.
   - Branding: ~/workspace/social-media-marketing/ (BRANDING-PLAN.md, content-calendar/, drafts/) — how many drafts prepared, for which date.
2. Update ~/workspace/co-agent-status/index.html in place: refresh the "সর্বশেষ আপডেট" line to today 23:30, and update each card's bullet points with the verified latest activity. Keep the layout and Bengali language. Do not add private data (no buyer emails, no personal details).
3. Send Boss a SHORT Bengali summary in the main chat with a voice note: one line per co-agent (what it did today, next report time). Greet him as "Hello Boss". Do not repeat the full board in chat — the board file is the detail.
4. If any co-agent produced nothing new that day, say so plainly instead of inventing progress.
