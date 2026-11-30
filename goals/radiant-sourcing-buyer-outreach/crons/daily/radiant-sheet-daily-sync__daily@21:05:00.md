---
id: radiant-sheet-daily-sync
title: Radiant buyer list — Google Sheet daily sync 21:05
enabled: true
owner: goal:radiant-sourcing-buyer-outreach
mode: task
schedule:
  kind: daily
  timezone: Asia/Dhaka
  time: 21:05:00
delivery:
  - chat_id: 825a2031-6cc8-4295-8d06-abfd78c1876a
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"825a2031-6cc8-4295-8d06-abfd78c1876a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
Daily safety-net sync of the Radiant buyer list to Google Sheets (Boss's rule, 2026-11-30: every daily CSV update must land in the Sheet too).

1. Run: `python3 ~/workspace/radiant-sourcing/sync_to_google_sheet.py`
2. Confirm its last line says `SYNC DONE` and the row count matches the current BUYER-LIST.csv row count (check with `wc -l ~/workspace/radiant-sourcing/buyer-list/BUYER-LIST.csv` minus 1 for the header).
3. On success: stay SILENT — do not message Boss. The per-run sync (Aslam, after every run) is the primary route; this cron is only the safety net.
4. On failure: post a short Bengali message in this Radiant chat saying the Sheet sync failed, with the error, and that the CSV/Notion are unaffected.

Sheet: "Radiant Sourcing — Buyer List (Master)" — https://docs.google.com/spreadsheets/d/17nVwWnhBJnC-K1D0H1t8vEHptFj6X9bjspUbQr2LX1U/edit
Script: ~/workspace/radiant-sourcing/sync_to_google_sheet.py (full rewrite from the CSV; the Sheet is a mirror — never edit it by hand).
