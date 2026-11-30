---
id: branding-measurement-daily
title: Hisab daily measurement 21:00 — follower check + post performance log
enabled: true
owner: goal:social-media-branding
mode: task
schedule:
  kind: daily
  timezone: Asia/Dhaka
  time: 21:00:00
delivery:
  - chat_id: 4243b209-edef-4bdc-b87e-4d701123793c
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"4243b209-edef-4bdc-b87e-4d701123793c","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
Hisab — daily measurement (Branding System v2, Boss confirmed 2026-11-30, live from today). Every day at 21:00 Asia/Dhaka, in the Social Media Marketing chat (chat_id 4243b209-edef-4bdc-b87e-4d701123793c):

1. Read ~/workspace/social-media-marketing/co-agent-hisab/HISAB-STANDING-INSTRUCTIONS.md first, every run.
2. Follower check #2: record today's follower counts for Facebook, Instagram, Threads, LinkedIn, TikTok, X in ~/workspace/social-media-marketing/co-agent-aranya/growth-log.md (LinkedIn/X weekly browser-check if SolMarrow gives no counts — do not guess).
3. Log today's posts' performance into ~/workspace/social-media-marketing/post-performance-log.md — one line per post: date | platform | pillar | format | link | 24h views | likes | comments | shares | saves | profile visits | DM/opportunity. Numbers that are not available: write "—", never invent, never leave blank.
4. Send a 3-line Bengali summary to Afaz in this chat (no voice note): followers moved how much, best post today, anything worth flagging.
5. Never publish anything. Never message Boss directly — report to Afaz only. If any CLI/API returns 429, STOP immediately and wait for the next run — never retry in the same run.
