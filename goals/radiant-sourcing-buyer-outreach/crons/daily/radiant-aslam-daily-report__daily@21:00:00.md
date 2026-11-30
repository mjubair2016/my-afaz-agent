---
id: radiant-aslam-daily-report
title: Radiant Aslam daily report 21:00
enabled: true
owner: goal:radiant-sourcing-buyer-outreach
mode: task
schedule:
  kind: daily
  timezone: Asia/Dhaka
  time: 21:00:00
delivery:
  - chat_id: 825a2031-6cc8-4295-8d06-abfd78c1876a
metadata:
  tags: [cron:exact-time]
  originating_chat_context_json: '{"chat_id":"825a2031-6cc8-4295-8d06-abfd78c1876a","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
Daily Radiant Sourcing report for Jubayer, in the Radiant Sourcing chat, in Bengali plus a voice note of the same writing (use /opt/hatch/bin/tts speak --language bn, save under ~/workspace/your_files/ with a new unique name each day).

At 21:00 Asia/Dhaka, prepare a short report of what Aslam, the Radiant Sourcing co-agent, and the Radiant sourcing work did today:
1. Read ~/workspace/radiant-sourcing/MAIL-LOG-2026-11-28.md and any newer MAIL-LOG files, BUYER-PIPELINE.md, NEXT-BATCH-100.md, ~/workspace/radiant-sourcing/buyer-list/BUYER-LIST.csv, and check the Hostinger Mail mailbox with python3 ~/workspace/custom-connectors/custom.hostinger-mail/bin/mail_client.py list-messages --mailbox ACf9efc1c9712fb00ed45df60677ce --folder INBOX --per-page 10 (and INBOX.Sent) for replies, bounces or new mail since the last report. Do not send any new outreach mail in this report run.
2. Maintain ~/workspace/radiant-sourcing/buyer-list/BUYER-LIST.csv as the single master list of every address mailed or queued: append any new buyer lead Aslam found today and any mail sent today (one row per email, no duplicates), and update Status to Sent / Bounced / Replied when the mailbox check shows it. Append-only — never delete rows.
3. Report, in Bengali, short: mails sent today (how many, to whom), who replied and who did not, new buyer leads Aslam found today (count, names), what data was collected, and tomorrow's plan (100 mails/day target, next batch). If nothing new happened, say so plainly — do not invent sends, replies or leads.
4. Keep the report short, proof-first: counts, names, file names. Deliver it in this Radiant Sourcing chat only.

If the mailbox check fails, report that failure plainly instead of inventing a result.
