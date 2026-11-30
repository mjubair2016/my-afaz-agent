---
id: branding-weekly-scorecard
title: Hisab weekly scorecard — Sundays 21:00
enabled: true
owner: goal:social-media-branding
mode: task
schedule:
  kind: weekly
  timezone: Asia/Dhaka
  time: 21:00:00
  dow: [Sun]
delivery:
  - chat_id: 4243b209-edef-4bdc-b87e-4d701123793c
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"4243b209-edef-4bdc-b87e-4d701123793c","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
Hisab — weekly scorecard (Branding System v2, Boss confirmed 2026-11-30, live from today). Every Sunday at 21:00 Asia/Dhaka, in the Social Media Marketing chat (chat_id 4243b209-edef-4bdc-b87e-4d701123793c):

1. Read ~/workspace/social-media-marketing/co-agent-hisab/HISAB-STANDING-INSTRUCTIONS.md and ~/workspace/social-media-marketing/content-calendar/weekly-scorecard-template.md first.
2. Build the Sunday scorecard from ~/workspace/social-media-marketing/post-performance-log.md + ~/workspace/social-media-marketing/co-agent-aranya/growth-log.md: per-platform follower + weekly delta (real numbers only), best 3 posts (by saves+shares) + worst 2, Relevant Comment Ratio (target-audience comments / total comments), "পোস্ট দেখে এলাম" DM log, and double-down/kill recommendations per the v2 rules.
3. Save the scorecard to ~/workspace/social-media-marketing/content-calendar/ and hand it to Afaz for review — it goes into Boss's nightly report.
4. Never invent numbers — "—" where unavailable. Never publish anything. Never message Boss directly. If any CLI/API returns 429, STOP immediately and wait for the next run.
