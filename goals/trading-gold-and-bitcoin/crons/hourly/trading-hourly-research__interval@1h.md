---
id: trading-hourly-research
title: Trading hourly research — Gold + Bitcoin
enabled: true
owner: goal:trading-gold-and-bitcoin
mode: task
schedule:
  kind: interval
  timezone: Asia/Dhaka
  at: 2026-11-29T04:15:26
  every: 1h
delivery:
  - chat_id: aee7d204-c59c-4edc-bf09-1e3ca185df85
metadata:
  tags: [cron:automatic-interval-anchor, cron:timing-anytime]
  originating_chat_context_json: '{"chat_id":"f4445930-89f7-43b0-8320-df35485f0da3","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"1cc529db-45ed-4880-8863-36f3f72433a9"}'
  presentation_locale: en-US
---
Hourly Gold + Bitcoin research (Boss's rule, 2026-11-29). Every hour, in the Trading chat's work:

1. Read ~/workspace/trading/TRADING-COAGENT.md and the latest research log ~/workspace/trading/research/YYYY-MM-DD.md.
2. Research Gold (XAU/USD) and Bitcoin (BTC/USD): current price, move since last check, what moved it, any breaking news or upcoming events. Use live sources; every number needs a source and a time (Asia/Dhaka). Never invent a price.
3. Append the check to ~/workspace/trading/research/YYYY-MM-DD.md with time + source.
4. Report in the Trading chat (chat_id aee7d204-c59c-4edc-bf09-1e3ca185df85) ONLY when something notable happened — a big move, big news, or a key level broken. Routine hours are log-only: send no message. When reporting, write in Bengali with a voice note, keep it short: what moved, why, what to watch. Never give a trade call as certain, never promise profit, never suggest trading with borrowed money.
