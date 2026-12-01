---
display_name: "Radiant Sourcing team"
summary: "The user's Radiant Sourcing work circle; Afaz sends outreach, co-agent Aslam collects buyer data — master list 3,249 rows after Run 64 on 2026-12-01, Dec 31 batch 32/100."
---

# Radiant Sourcing team

## Purpose
- Radiant Sourcing is Jubayer's foreign buying office, where he is sourcing director. The team exists to find buyers and win orders: Radiant has a good office setup, a merchandising team and good factories, and the bottleneck is buyers — only 1 buyer currently, Crazy Line of Israel, ordering ladies pants.
- The circle carries the daily outreach operation: 100 mails a day from 2026-11-29, spaced through the day and completed by 21:00, with a daily 21:00 meeting in the Radiant chat.
- Jubayer put Radiant in this team's hands on 2026-11-28 so it runs on autopilot and he can focus on other work.

## Members
- [Aslam](../people/aslam.md): co-agent, collects and prepares buyer data and builds the daily batches. (Not the human Aslam Uddin Bhuiyan.)
- [Aslam Uddin Bhuiyan](../people/aslam-uddin-bhuiyan.md): Jubayer's partner at Radiant Sourcing; VAT consultant, formerly at Scope Group, and Jubayer's former job-career assistant with sourcing experience.
- Jubayer (the user): sourcing director of Radiant Sourcing.
- Afaz, the assistant: Jubayer appointed him Radiant's sourcing manager; he sends the outreach mails from Aslam's data and watches the inbox for replies and bounces. (Not the human friend Afaz of the same name.)
- Radiant's merchandising team: named in the evidence only as a merchandising team, with no individual names given.

## Dynamics
- Roles are fixed by Jubayer: Aslam collects buyer data, Afaz sends the mails from that data.
- Radiant talk happens only in the Radiant chat, never in the main chat; a separate chat and folder exist for Radiant for that reason.
- Jubayer meets the team every day at 21:00 Asia/Dhaka in the Radiant chat for Aslam's daily report and discussion of that day's sourcing and sending.
- Work in the Radiant buyer sourcing folder in Notion is never held waiting for Jubayer's approval: Aslam keeps entering work there continuously, even if approval cannot be given in time.
- All buyer mails are tracked in one master list, `~/workspace/radiant-sourcing/buyer-list/BUYER-LIST.csv` (one row per email, with Status), which Aslam's new leads are appended to and Afaz updates as mails are sent, bounce, or get replies; the Notion "Radiant Buyer List" database mirrors it. The list stood at 2,679 rows after Aslam's run 40 on 2026-11-30, with zero duplicates; by run 59 on 2026-12-01 at about 12:50 it stood at 3,184 rows, 0 duplicates. Run 63 finished 2026-12-01 at about 16:34–16:35 (15 new leads, 3,247 buyers, 0 duplicates). Run 64 (spawned at the 17:15 watchdog check, finished about 17:26) added 2 verified leads from 125 candidates — CSV 3,249 rows, 0 duplicates, Notion and Google Sheet in sync. The 31 December batch stands at 32/100; the candidate pool is thinning (about 2% yield in Run 64, niches mostly form-only or already in the CSV).
- Google Sheet mirror, standing rule set by Boss on 2026-11-30 at 17:51: all buyer data lives in Google Sheets too — "Radiant Sourcing — Buyer List (Master)" — so Boss can check it himself in his own time, and every day's updates land in the Sheet together with the CSV. Aslam runs the sync (`sync_to_google_sheet.py`) after EVERY run, and a daily 21:05 cron is the safety net, silent on success. The Sheet is a mirror — never edited by hand; edits are overwritten on the next sync. One extra empty sheet with the same title was created by mistake during setup; it holds no data and Boss may delete it from Drive.
- Afaz owns follow-up on Aslam: Jubayer said firmly on 2026-11-29 that Afaz must watch that the co-agents keep working 24 hours a day and never stop, and that Jubayer will not chase them himself. An hourly watchdog was set up on 2026-11-29 to check whether Aslam is working and restart him immediately when idle, after Aslam sat idle from the end of his third run at 04:09 until Jubayer asked about him.
- Since 2026-11-29, Afaz also cross-checks all 7 co-agents every hour (every 2 hours from 2026-11-29, changed to hourly by Boss on 2026-11-30 at 15:44), verifying from real file activity whether each is working or idle and restarting any who is idle; Aslam's short 2–3-word Radiant update goes in the Radiant chat each time, and a summary goes in the main chat.
- Skill-up rule set by Boss on 2026-11-29: when Aslam cannot collect new leads (for example when the web-search quota is exhausted), he must not sit idle — Afaz keeps him busy learning and getting skilled up on how to source buyer data better, hunt, scrape and analyse buyer data and collect leads. The playbook is `~/workspace/radiant-sourcing/ASLAM-SKILL-UP.md`, and the ranked rerun queue is `~/workspace/radiant-sourcing/RERUN-QUEUE-2026-11-29.md` (251 entries in 11 ranked batches, Japan department stores first).
- On 2026-11-29 Boss asked Afaz to explain the Radiant team — which agents are recruited, their schedules, work and planning — and Afaz laid it out: the team is Afaz and Aslam; Afaz sends the mails (100 a day, spaced, done by 21:00), Aslam hunts buyers, and with the quota dead he was skilling up until it returns.
- 30 November send decision: 30 November had 140 mails to send (40 held from the 29 November batch + 100 new) against the 100-a-day rule. Afaz recommended 100 today and the rest shifted; Boss decided at 22:23 ("কাল ১০০টাই পাঠাও"): 1 December sends 100 (held 40 + Nov-30 first 60), NOT 140; the Dec-1 batch slips to 2 December.
- First real reply — Red Tape: their customer care replied to the outreach, giving the buying inbox marketing@redtapeindia.com for supplier and vendor inquiries; Afaz sent Draft 1 with the company profile there on 2026-11-30 at about 01:35. The buying team's reply is still awaited; Afaz informs Boss immediately when it comes.
- Notion cleanup on 2026-11-30: a Spooks test page had been left beside the real page; Boss confirmed it should be deleted at 17:51, and Afaz deleted it and verified the December 25 count is now 62 in Notion, matching the CSV. A possible duplicate Notion Carinthia test page from Run 64 was left in place — deletion needs Boss's confirmation.
- Buyer list growth, condensed: 344 rows after run 3 (2026-11-29), 480 after run 4, 549 after run 5, 609 after run 6, 709 after run 7 (all seven days of batches 29 Nov–5 Dec ready), 1,109–1,110 after run 11, 1,239 after run 12, 1,422 after run 13 (largest single run, 183 leads), 1,514 after the run-14 consolidation, 1,610 after run 15, 1,673 after run 16 (quota dead; Sendable sheet exhausted for batch purposes), 1,716 by the evening of 29 Nov with the 15 December batch complete 100/100. Runs 28–38 brought the list to 2,609 rows; the 19–23 December batches finished 100/100 each; run 39 (30 Nov) brought 2,639 rows and finished the 24 December batch; run 40 brought 2,679 rows with the 25 December batch at 62/100.
- The 29 November batch came back 60 attempted, 50 delivered, 9 bounced, with 40 held for re-verification — the Section B Sendable-sheet addresses bounce far more than verified-public inboxes, so favour verified-public and re-verify Section B rows before sending.
- 2026-12-01: the 1 December send of 100 mails started at about 09:00 and finished at about 11:15 — 100/100 sent, 0 failed; 7 bounced (Avalon, Belvest, Maerithuesli, anderesag@bluewin, b.kromer@, Craghoppers, Canada Goose), 93 delivered; no human reply yet (auto-acks only — Decathlon/Bogner/Westside tickets, Giant Tiger helpdesk "currently unavailable"). Runs 54+55 added 27 leads (CSV 3,080, Dec 29 batch 63/100). Run 56 timed out; Afaz spawned run 57, but two Aslam runs ran at once and both stopped — no data lost, list still 3,080 rows. Run 58 finished about 11:49 — 95 new verified leads (all Tier B, app-listing source); CSV 3,175 rows, 0 dupes; Dec 29 batch COMPLETE 100/100; Dec 30 batch 58/100. Run 59 finished about 12:50 — 9 new verified leads; CSV 3,184 rows, 0 dupes; Dec 30 batch 67/100. Run 60 started about 13:15 to top up the remaining 33. Run 60 verified 10 buyers but did not add them to the list (no data lost — all 10 are in the files); Run 61 started about 14:17 to add those 10 and complete the 30 December batch at 100/100. Run 63 finished about 16:34–16:35 — 15 new leads, 3,247 buyers, 0 duplicates. Run 64 finished about 17:26 — 2 verified leads (Carinthia, Austria; Gamehide, USA) from 125 candidates; CSV 3,249 rows, 0 duplicates; Notion and Google Sheet in sync; Dec 31 batch 32/100, 68 more needed (Run 65 continues). Flags: Maaji's FAQ-page address surfaced but was not added (needs verification first); Patrizia Pepe held, Dion Lee administration flag carried forward. No mail sent in Run 64.

## Themes
- Buyer outreach at volume: 100 mails a day, verified Sendable addresses only, spaced out, with bounce checks after the first 20 and a pause if Hostinger blocks or the bounce rate jumps.
- The single current buyer, Crazy Line (Israel): 2 styles shipped 2026-11-27, 1 style pending shipment 2026-11-29, new development ongoing.
- Replies and bounces arrive in the Hostinger inbox (jubair@radiantsourcing.net), not Outlook; Afaz informs Jubayer immediately on any reply or bounce, not just at the 21:00 report.
- Excluded buyers: Galeria Karstadt Kaufhof and Belk were both dropped permanently by Jubayer on 2026-11-29 and must not be mailed — Galeria was on hold for insolvency, Belk lists Bangladesh as a restricted production country.
- Standing holds and flags: Patrizia Pepe stays held (judicial administration still in force); Cue Clothing Co. was cleared (sold to a consortium, rescued from receivership) and is in the 2026-12-02 batch, but re-verify before mailing; verify trading status before mailing Forever 21, Orchestra, Saks Fifth Avenue, Neiman Marcus and Fila; one address (felicityro@aol.com) is a personal free-mail address — confirm before sending; never mail a same-company second inbox when a primary inbox is already listed (the 2026-12-13 batch was re-fixed to exactly 100 on this rule, 5 second inboxes dropped to Held and 5 replacements added).
- Adastria's and Ron Herman Japan's addresses came from weak app-listing sources — verify before mailing; run 17 found Adastria's parent is now AndST HD and neither site publishes an email (Ron Herman's site has form/phone/chat only), so both stay unconfirmed. The 66 Section B addresses in the 2026-12-13 batch are mostly named-person / ISP mail — verify before mailing. About 260 candidates remain unchecked after the web-search quota died in run 15 — re-run one sequential batch at a time after the quota resets.

## Open threads
- [ ] 100 outreach mails a day from 2026-11-29, completed by 21:00 each day.
- [x] Decision pending with Boss (2026-11-30): 140 mails for 30 November (40 held + 100 new) vs the 100-a-day rule — DECIDED by Boss at 22:23 ("কাল ১০০টাই পাঠাও"): 1 December sent 100 (held 40 + Nov-30 first 60), NOT 140; the Dec-1 batch slips to 2 December.
- [x] 1 December send — DONE at about 11:15: 100/100 sent, 0 failed, 7 bounced, 93 delivered, no human reply yet.
- [ ] Daily 21:00 meeting and Aslam's report in the Radiant chat, next run 2026-12-01 at 21:00.
- [ ] Ernsting's family mail bounced on 2026-11-28 ("Recipient address rejected: Access denied"); find an alternative sourcing contact before resending to them.
- [ ] Galeria Karstadt Kaufhof and Belk are dropped permanently — do not send to either.
- [ ] Patrizia Pepe stays held (judicial administration still in force) — do not send yet; re-check before including it in a batch.
- [ ] Batches for 2026-11-30 through 2026-12-14 all ready, exactly 100 each. Aslam to keep researching 24 hours a day.
- [x] 2026-12-15 batch — complete at 100 of 100 as of 2026-11-29 at 23:15; the buyer list stood at 1,716 rows.
- [x] 2026-12-16 through 2026-12-24 batches — complete at 100 of 100 each as of 2026-11-30 (24 December finished by run 39); the 2026-12-25 batch is 62/100, with run 41 topping up the remaining 38.
- [x] 2026-12-29 batch — COMPLETE 100/100 after run 58 on 2026-12-01 at about 11:49.
- [ ] 2026-12-30 batch — 67/100 as of run 59 on 2026-12-01 at about 12:50; Run 60 verified 10 more (in files, not yet in list); Run 61 started about 14:17 to add those 10 and complete the batch at 100/100.
- [ ] 2026-12-31 batch — 32/100 as of Run 64 on 2026-12-01 at about 17:26; 68 more needed, Run 65 continues; the candidate pool is thinning (about 2% yield in Run 64).
- [ ] Red Tape — first real reply: buying inbox marketing@redtapeindia.com given, profile sent 2026-11-30 at about 01:35; buying team's reply still awaited.
- [x] Spooks test page in Notion — deleted 2026-11-30 on Boss's confirmation; December 25 count verified 62, matching the CSV.
- [ ] Google Sheet mirror — Aslam syncs after every run; daily 21:05 cron as safety net; never edit the Sheet by hand; the extra empty sheet with the same title (no data) may be deleted by Boss from Drive.
- [ ] Rerun queue of 251 entries in 11 ranked batches (Japan department stores first) — work through it one sequential batch at a time after the quota resets.
- [ ] Adastria's address came from a weak app-listing source — verify before mailing (2026-12-13 batch). Run 17 (2026-11-29, 19:15) found the parent is now AndST HD and no email is published on its site, so the address stays unconfirmed.
- [ ] The 66 Section B addresses in the 2026-12-13 batch are mostly named-person / ISP mail — verify before mailing.
- [ ] Ron Herman Japan's address came from a weak app-listing source — verify before mailing. Run 17 (2026-11-29, 19:15) checked its own site: form/phone/chat only, no published email, so the app-listing address stays unconfirmed.
- [ ] About 260 candidates remain unchecked after the web-search quota was exhausted in run 15 — re-run after the quota resets, one sequential batch at a time.
- [ ] Marcs and Ted Baker are in the 2026-12-03 batch — verify them again before mailing.
- [ ] Forever 21, Orchestra, Saks Fifth Avenue, Neiman Marcus and Fila — verify trading status before mailing.
- [ ] One address in the new leads (felicityro@aol.com) is a personal free-mail address — confirm before sending.
- [ ] Cue Clothing Co. — re-verify trading status before mailing.
- [ ] Stan Ray, Julio and Boot Barn — verify before mailing; company-published Gmail inboxes — confirm before sending.
- [ ] Maaji's FAQ-page address surfaced in Run 64 but was not added — verify before adding; a possible duplicate Notion Carinthia test page was left in place, deletion needs Boss's confirmation.

