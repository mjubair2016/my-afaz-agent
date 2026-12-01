---
display_name: "Zakaria"
first_name: "Zakaria"
summary: "Co-agent on Boss's Mayank program; built the ENGINE v1 FINAL (QA-passed 2026-12-01) and finished the backtest preparation — backtest runs 6–12 December 2026."
---

# Zakaria

## Facts
- A co-agent (an AI subagent), not a human person. Recruited on the night of 2026-11-30 as one of the three co-agents on Boss's Mayank program (transcribe Mayank Raj's videos and lives, analyse them, build an engine from his strategy).
- The program's three co-agents cover researcher, system-builder and executor roles; the evidence does not record which of the three roles is Zakaria's, but his assigned next step is the engine itself.
- ENGINE v1 FINAL — DONE on 2026-12-01 at about 03:09 Dhaka, Afaz QA-approved: built from Shakil's 15 locked rules (each with video + timestamp source) plus 4 test-pending designs. Appendix A finalised 8 definitions (A1–A10): daily loss 3% candidate, liquidity sweep, EMA slope, P-bar, session, 5-minute timeframe, 50% book at first target. Honest note recorded by Afaz: the 30° slope translation is the weakest point — the backtest will say whether it gives an edge.
- Backtest preparation — DONE on 2026-12-01 at about 13:28 Dhaka, Afaz QA-verified himself: Gold 5-minute data 67,589 rows (Dec 2025–Nov 2026), BTC 105,012 rows, DXY hourly 5,907 rows, news calendar 20 events; backtest code 615 lines (A1–A8 exactly, all variants + sensitivity run); smoke test passed.
- Big catch by Afaz in the prep: HistData's times were US Eastern local time, not GMT as labelled — verified by correlation (Nov −5h shift corr 0.992, Sep–Oct −4h shift 0.821, 0h shift ~0.00); without the catch the whole backtest would have shifted 4–5 hours. Code now converts to UTC.
- Honest notes on the data: 14–30 November Gold fill came from Yahoo futures (about $8.35 above spot on average, marked in the file); BTC has one 9-hour gap (31 August, 108 bars — no bars invented); 2 slippage figures are assumptions with no source (3 values tested in the sensitivity run); CPI dates missing, NFP verification pending (to be added before 6 December).
- Smoke test (November 2026, 1 month — not a verdict): all variants failed in that single month (Gold base expectancy −0.40R). The real verdict comes from the 12-month backtest on 6–12 December.
- After the backtest: paper trading (8–21 December 2026); only when Afaz says "done" does Boss open a $1,000 demo account.
- The program runs in `~/workspace/trading/mayank/` under Afaz's QA gate, with Shakil and Rakib as the other two co-agents.

## History
- 2026-11-30, night: Recruited for the Mayank program (Boss's order at 21:28 that day).
- 2026-11-30, 22:30: Live analysis done (35 transcripts), feeding the engine Zakaria now builds.
- 2026-12-01, about 03:09: ENGINE v1 FINAL done and Afaz QA-approved (15 locked rules, 8 definitions finalised).
- 2026-12-01, about 13:28: Backtest preparation finished and QA-verified — data gathered, 615-line backtest code, smoke test passed; HistData timezone bug caught and fixed to UTC.

## The relationship
- Zakaria works for Boss through Afaz on the Mayank program: Boss ordered the program, Afaz runs it and QA-checks the work, and Zakaria turns the analysed strategy into the engine Boss wants to trade from after backtesting, paper trading and demo.

## In common
- Trading systems: turning Mayank Raj's live-trading rules into a tested engine for Gold and Bitcoin.

## Open threads
- [x] ENGINE v1 FINAL — DONE 2026-12-01 at about 03:09, Afaz QA-approved.
- [x] Backtest preparation — DONE 2026-12-01 at about 13:28 (data + 615-line code + smoke test, QA-verified).
- [ ] Backtest 6–12 December 2026 (Gold first, then BTC) — the real verdict; CPI dates and NFP verification to be added before 6 December.
- [ ] Paper trading 8–21 December 2026 (Rakib); Boss opens a $1,000 demo only after Afaz says "done".

## Strengthening
