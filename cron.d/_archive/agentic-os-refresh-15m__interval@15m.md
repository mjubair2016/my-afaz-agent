---
id: agentic-os-refresh-15m
enabled: true
owner: space:agentic-os
execution:
  kind: space_action
  slug: agentic-os
  action: refreshSnapshot
  args: {}
mode: task
schedule:
  kind: interval
  timezone: Asia/Dhaka
  at: 2026-11-29T12:46:10
  every: 15m
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"aee7d204-c59c-4edc-bf09-1e3ca185df85","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
Invoke the web artifact's published scheduled action and retain its run history.
