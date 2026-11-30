---
id: branding-aranya-daily-follows
title: Aranya daily Instagram follows (5/day)
enabled: true
owner: goal:social-media-branding
mode: task
schedule:
  kind: daily
  timezone: Asia/Dhaka
  time: 11:29:24
delivery:
  - chat_id: 4243b209-edef-4bdc-b87e-4d701123793c
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"4243b209-edef-4bdc-b87e-4d701123793c","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"1cc529db-45ed-4880-8863-36f3f72433a9"}'
  presentation_locale: en-US
---
Aranya daily Instagram follows — Boss's standing approval (2026-11-29): once Boss approves a follow list, follow EVERYONE on it; do NOT ask Boss again for each person. Boss taps "Always allow" on approval cards so they stop appearing.

1. Read ~/workspace/social-media-marketing/co-agent-aranya/target-people.md. Take up to 5 people with status PENDING — first the 6 left over from 2026-11-29 (@apparels_sourcing_bangladesh, @estilosourcingbangladesh, @sourcingbangladesh, @jobintex_sourcing_bangladesh_, @brandsclbd, @garmenttechbd), then new names Aranya's hourly research added.
2. Follow them ONE AT A TIME: /opt/hatch/bin/instagram-cli follow-user --account-id 17841451620884743 --user-id <id> --following true. Pause a few seconds between follows.
3. HARD LIMIT: Instagram allows 5 follows/day (verified 2026-11-29). If any call returns 429 "Daily Limit Reached", STOP immediately — do NOT retry, do NOT try other accounts, do NOT schedule a retry. Leave the rest for tomorrow.
4. After each successful follow, update target-people.md (mark FOLLOWED with today's date).
5. Report to Boss in this chat in Bengali + voice note: who was followed today, how many remain pending, and if the daily limit was hit, say the rest roll to tomorrow.
