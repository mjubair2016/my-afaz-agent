---
id: branding-comments-instant
title: Instant comment replies (Sara, every 15 min)
enabled: true
owner: goal:social-media-branding
mode: task
schedule:
  kind: interval
  timezone: Asia/Dhaka
  at: 2026-11-30T02:16:10
  every: 15m
delivery:
  - chat_id: 4243b209-edef-4bdc-b87e-4d701123793c
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"4243b209-edef-4bdc-b87e-4d701123793c","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"1cc529db-45ed-4880-8863-36f3f72433a9"}'
  presentation_locale: en-US
---
Instant comment replies (Boss's rule, 2026-11-30 01:59 — NO fixed time, reply the moment a comment lands). Agent: Sara, the comment-reply co-agent. Read ~/workspace/social-media-marketing/co-agent-sara/SARA-STANDING-INSTRUCTIONS.md first, every run.

Every 15 minutes:
1. Check Boss's recent posts on Facebook, Instagram and Threads for NEW comments (use the platform CLIs; read the connector docs if needed). Compare against ~/workspace/social-media-marketing/co-agent-sara/seen-comments.md so no comment is ever replied to twice.
2. Reply to each new comment IMMEDIATELY, warmly, in Boss's own voice, inspiringly — as Boss, never as Afaz or Sara. No invented claims, numbers, buyer names or promises.
3. Buyer inquiries or sensitive questions: do NOT reply — flag them to Boss in the Social Media Marketing chat instead.
4. Ignore spam; do not hide anything unless Boss says so.
5. LinkedIn comments: SolMarrow has no comment-reply tool — draft the reply and save it for Boss to paste; note it in the log.
6. Log every reply to ~/workspace/social-media-marketing/co-agent-sara/work-log.md and record each replied comment's ID in seen-comments.md.
7. If a CLI/API returns 429, STOP immediately and wait for the next run — never retry in the same run.
8. No chat message for a routine run. Only message the chat if a buyer inquiry or sensitive question was flagged, or if replies failed.

This replaces the old daily 10:00 comments check (removed 2026-11-30).
