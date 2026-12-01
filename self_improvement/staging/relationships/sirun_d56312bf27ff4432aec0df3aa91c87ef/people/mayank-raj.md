---
display_name: "Mayank Raj"
first_name: "Mayank"
last_name: "Raj"
summary: "Boss's trading mentor on YouTube — channel The Trade Room — whose scalping and risk-management videos Boss studies; the engine built from his strategy (ENGINE v1 FINAL) was QA-approved 2026-12-01."
---

# Mayank Raj

## Facts
- A trading creator on YouTube, not someone Boss has met or spoken to — there is no evidence of direct contact. Boss follows his videos and reels and studies them as his trading mentor.
- Channel: "The Trade Room" (@thetraderoomsss, channel ID UC9zh516XCUhN1EVIdblTXXQ), about 2.1–2.35 million subscribers, started 25 February 2023. Verified by Afaz on 2026-11-30.
- Content: scalping, risk management, candlestick psychology, Bank Nifty / Nifty options. Mayank himself says he sells no course or tips — everything is free.
- Boss follows Mayank's trading reels and videos (recorded 2026-11-29) and, on 2026-11-30 at 21:28, ordered a Mayank program: transcribe all his videos and lives, analyse them deeply, build an engine from his strategy, and make a Xerox-copy agent team like him — then, when Afaz says "done", 1 day of demo, then live.
- The program runs in `~/workspace/trading/mayank/` with three co-agents: Shakil, Zakaria and Rakib.
- Phase 0 was done on 2026-11-30 at about 21:42 (Afaz QA-passed): a catalogue of 143 videos, 2 full transcripts + 1 summary, STRATEGY.md, an ENGINE.md draft, and MAYANK-PLAN.md.
- Live analysis was done on 2026-11-30 at 22:30: 22 lives (22 transcripts, Hindi, about 325,000 words) + 13 educational videos = 35 transcripts, about 400,000 words; Shakil's v2 (487 lines) and Afaz's own report (`AFAZ-LIVE-REPORT-2026-11-30.md`, 8 claims checked by Afaz himself against the transcripts).
- Findings from the live analysis: risk-to-reward is a range, not 1:2 or 1:3 — minimum 1:2, target 1:3–1:4; the $5,000–$10,000 stop-loss is a dollar amount of risk, not a rule; all 22 lives checked out. The 90% accuracy claim was dropped — the journal says 57% (941 trades). "3 trades a day / end the day after 2 consecutive losses / 4% daily loss" appears in no transcript and was dropped (those were Afaz's own guardrails, wrongly written as Mayank's rules, and corrected in ENGINE.md). EMA is a holding filter, not an entry trigger.
- Engine rules: 15 rules locked, 4 pending testing.
- Honest caution: Mayank's content is mainly the Indian market (Bank Nifty / Nifty) — what transfers to Gold and Bitcoin and what needs adapting has to be verified separately. The same validation applies before any live trading: backtest, then paper trading, then demo.
- Standing rule for the program: free public videos only — not one taka behind paid courses, premium groups or tips.
- ENGINE v1 FINAL — DONE on 2026-12-01 at about 03:09 by Zakaria, Afaz QA-approved: 15 locked rules + 4 test-pending designs, 8 definitions finalised (Appendix A). Backtest preparation done the same day at about 13:28 (Gold 67,589 rows, BTC 105,012 rows, DXY 5,907 rows; 615-line code; smoke test passed; HistData timezone bug caught and fixed to UTC).
- Next steps: backtest (6–12 December 2026, Gold first then BTC) → paper trading (8–21 December) → when Afaz says "done", Boss opens a $1,000 demo account.

## History
- 2026-11-29: Boss was already following Mayank's trading reels and videos.
- 2026-11-30, 21:28: Boss ordered the Mayank program — transcribe, analyse, build the engine, make the Xerox-copy agent team.
- 2026-11-30, about 21:42: Phase 0 done (143-video catalogue, transcripts, strategy and engine draft, 3 agents recruited).
- 2026-11-30, 21:45: Boss expanded the program to the last 2 years of lives and archive videos — transcript → analysis → plan → report.
- 2026-11-30, 22:30: Live analysis done — 35 transcripts, about 400,000 words, with the corrections above.
- 2026-12-01, about 03:09: ENGINE v1 FINAL done by Zakaria and QA-approved by Afaz.
- 2026-12-01, about 13:28: Backtest preparation finished and QA-verified (data + 615-line code + smoke test).

## The relationship
- Boss calls Mayank his trading mentor and studies his videos to learn trading; Mayank is a creator Boss deliberately returns to, not a person Boss knows or has spoken with. The relationship runs one way — Boss watches and learns — and the program's job is to turn what Mayank teaches into a tested system of Boss's own, not to contact Mayank.

## In common
- Trading: scalping, risk management, candlestick psychology, reading the market live, handling losses.

## Open threads
- [x] ENGINE v1 FINAL by Zakaria — DONE 2026-12-01 at about 03:09, Afaz QA-approved.
- [x] Backtest preparation — DONE 2026-12-01 at about 13:28 (data + code + smoke test, QA-verified).
- [ ] Backtest 6–12 December 2026, then paper trading 8–21 December 2026; Boss opens a $1,000 demo only after Afaz says "done".
- [ ] Still to verify: the daily loss limit as a percentage, the definition of a liquidity sweep in numbers, and the $2M / 941 trades / 57% journal claim (not independently verified).

## Strengthening
