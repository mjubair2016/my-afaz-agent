---
id: notion-weekly-system-backup
title: Weekly Notion system backup refresh
enabled: true
owner: goal:total-system-notion-backup
mode: task
schedule:
  kind: weekly
  timezone: Asia/Dhaka
  time: 09:47:11
  dow: [Sun]
delivery:
  - chat_id: f4445930-89f7-43b0-8320-df35485f0da3
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"f4445930-89f7-43b0-8320-df35485f0da3","origin_provider":"main","chat_kind":"direct","provider":"main","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
Weekly Notion system-backup refresh (Boss's standing rule, 2026-11-29): replace the A-to-Z system backup with a fresh one every week.

Each run:
1. Re-read the current system sources and regenerate ~/workspace/system/BACKUP-A-to-Z.md in place: MEMORY.md, USER.md, SOUL.md, AGENTS.md, the v3 system plan (~/workspace/system/SYSTEM-ANALYSIS-AND-ROUTER-PLAN.md), SKILL-ROUTER.md, CODE-OF-CONDUCT-AND-QA-SYSTEM.md, powerhouse intelligence system + 7 agent addenda, all 10 Production House team briefs + QA files + persona template, Idea Box README + INDEX, co-agent status board (summarised), and current inventory counts. Update the "Last updated" timestamp (Asia/Dhaka) at the top.
2. Secret-scan the regenerated file before any upload: it must contain NO passwords, API keys, tokens, OTPs, phone numbers, dates of birth, or private family details. If a source added one, omit it and write "[credential — stored in Secure Vault, not in backup]". No buyer email list — counts only.
3. Replace the content of the Notion backup pages IN PLACE (same pages, new content — do not create duplicate pages): top page "Afaz — Total System Backup (A-to-Z)", page ID 42700f4f-e063-8130-b4e0-fdfde0375520, URL https://app.notion.com/p/42700f4fe0638130b4e0fdfde0375520 — plus its 6 sub-pages (Powerhouse 42700f4f-e063-816a-89a8-cec366901b97, Production House 42700f4f-e063-81ec-a8e4-ccca6686f869, Router 42700f4f-e063-81f5-81fc-fceb59530921, QA & Code of Conduct 42700f4f-e063-8175-b737-d0d7d0cc8a18, Idea Box 42700f4f-e063-8159-8528-d0e09d0df3ed, Rules & Standing Decisions 42700f4f-e063-815e-b16b-c2d4148d92f5). Also fix the known typo on the QA sub-page ("don not know" → "do not know", golden rule 1).
4. Verify by reading the pages back (title + spot-checks) and confirm the backup is current.
5. Report briefly to the main chat in Bengali + a voice note of the same text: backup refreshed, date, what changed since last week (if anything), and the top-page link. Keep it short. Never send mail, post, or buy anything. If Notion is disconnected or the refresh fails, say so plainly in the main chat instead of inventing a success.
