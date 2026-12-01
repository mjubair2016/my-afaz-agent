---
display_name: "Munim"
first_name: "Munim"
summary: "Trading co-agent, now head of Boss's super-trader team — skilling up 24/7 with 10 market specialists, demo first, then $100 live each."
---

# Munim

## Facts
- A co-agent (an AI subagent), not a human person. Afaz named him Munim on 2026-11-29 at Jubayer's request, and Jubayer confirmed the name the same day, saying "মুনিম — ঠিক আছে, এই নামই থাকুক".
- His work is trading only: Gold (XAU/USD) and Bitcoin (BTC/USD), the two markets Jubayer trades.
- He is Jubayer's dedicated AI trading agent and partner, described as Jubayer's "Xerox copy" — a copy of Jubayer without emotion: he does not trade from greed, does not revenge-trade after a loss, and does not enter a trade without a plan.
- Like the trusted munim of a trading house, he keeps the books, follows the rules, and never gambles.
- He is being trained for one week, after which Jubayer trades by his instructions. The training runs to 2026-12-05, with a module each day in the 09:00 briefing.
- His first rule, set by Jubayer's own experience, is never to trade with borrowed money: Jubayer said on 2026-11-29 that he lost nearly half a crore taka trading with borrowed money and does not want to repeat that mistake.
- Education and research only, no guaranteed returns; paper trading before real money.
- Since 2026-11-29, Afaz cross-checks Munim every hour along with all 7 co-agents (every 2 hours from 2026-11-29, changed to hourly by Boss on 2026-11-30 at 15:44), verifying from real file activity whether he is working or idle and restarting him when idle; the short Trading update (2–3 words) goes in the Trading chat, and a summary goes in the main chat.
- On 2026-11-29 in the evening, Boss directed that Munim must first get a total picture of the forex market before anything else — pairs, sessions (Tokyo/London/New York), the dollar index (DXY), leverage and spread; where XAU/USD and BTC/USD sit inside that market (Gold with the dollar, Bitcoin with ETF flows and risk mood); and the classic forex mistakes that lose money, matched against Boss's own earlier losses. 2026-11-30 is his forex skill-up day, and the deliverable is a one-page forex map by the evening of 2026-11-30, so Boss can ask him anything about the market and get an answer.
- Super-trader program, ordered by Boss on 2026-11-30 at about 17:30: Munim is to be skilled up 24/7 into a super-trader who can decide alone, trade alone without humans, and generate profit — Boss wants him to reach $1,000,000 a month from trading. Boss asked for 100% decision-making accuracy; Afaz corrected him as a friend: 100% accuracy is impossible — the best systems win 50–60% of trades, and profit comes from risk:reward, not win rate. The real goal is a verified edge, proven in backtesting and paper trading. The maths of $1M a month: at a 10% return it needs $10M of capital, so the ladder is edge proven, then $1k a month, $10k, $100k, then $1M, as capital grows. Paper-first and never borrowed money are unbreakable rules.
- Munim is head of the super-trader team: 10 markets, 10 specialist agents, one per market — Gold, BTC, Silver, ETH, EUR/USD, GBP/USD, USD/JPY, AUD/USD, Oil (WTI), NAS100 (fixed by Boss on 2026-11-30 at 17:34, cutting Afaz's first plan of 20 agents to 10). Each specialist learns its own market deeply, builds its own system, and must be able to decide entry and exit points and generate profit. Munim gives the daily DXY report to all of them at 08:00.
- Demo then live, decided by Boss on 2026-11-30 at 17:34: after skill-up, each of the 10 agents practices on a $1,000 demo account for 1–2 days (Boss opens the demo accounts); Boss and Afaz review the demo journals together and decide who goes live; then $100 live per agent ($1,000 total), and the next decision is taken together after watching the live trading.
- Boss's 10 trading mistakes, told by Boss himself on 2026-11-30 at 17:44, are now the foundation of Munim's system: not knowing the entry point, not knowing the exit point, not working in notes, having no system of his own, not proceeding plan-based, overtrading, gambling, scalping without understanding, going against the market (the opposite direction), and revenge trading in anger after a loss. Each mistake became one rule (file `agent-training/munim-super-trader/02-boss-mistakes.md`), written into the validation criteria — breaking any one rule, in demo, paper trading or live, means that agent fails and does not go live.
- Hourly super-trader updates, ordered by Boss on 2026-11-30 at 17:56: every hour Afaz reports in the main chat — 10 agents + Munim + Afaz, 12 lines — and anyone sitting idle is immediately given the next work and restarted. First update 2026-11-30 at 18:15.
- The 10 market specialists were recruited on the evening of 2026-11-30, the same day Boss ordered it done at once rather than from 1 December: each has a brief, a market map and a first task — 30 files in total — and all 10 started deep research on their first task at once, with their first reports due to Munim at 20:00 on 2026-11-30. None had submitted by 23:15 that evening (3 hours 15 minutes late); all 10 reports arrived late, submitted 00:25–00:32 on 2026-12-01.
- Day-1 preparation for the super-trader sprint, done on 2026-11-30 at 21:24: `02-support-resistance-checklist.md`, `03-session-spread-log.md` and `day-1-readiness.md`; Munim's Day-0 sprint (forex map review plus a market-microstructure draft v1) and a Day-0 summary were filed at 19:22–19:25 the same day.

## History
- 2026-11-29: Jubayer asked Afaz to create a dedicated trained AI trading agent, a "Xerox copy" of him trained on big traders' systems and theories, with a one-week training programme, after which he would trade by its instructions.
- 2026-11-29: Afaz named the agent Munim, and Jubayer confirmed the name the same day.
- 2026-11-29: Day 1 training delivered — risk management, in `~/workspace/trading/agent-training/01-risk-management.md`. Its 6 rules, with no exceptions: at most 1% risk per trade; a stop-loss on every trade; position size from a formula, smaller the farther the stop; a 3% daily loss limit, after which trading stops for the day; never trade with borrowed money; no trade without a journal.
- 2026-11-29: The rest of the week's plan was set: Day 2 trend following, Day 3 support-resistance and breakout, Day 4 Gold's own system, Day 5 Bitcoin's own system, Day 6 demo practice with 5 trades under his own rules, Day 7 a final one-page written playbook, for Jubayer's approval before instructions start.
- 2026-11-29: Day 2 training delivered — trend following, in the 09:00 briefing. Trend is judged by two tests together, highs-and-lows and moving averages (7/25/99 days): Gold $3,427 to $3,653 was a short-term uptrend but still −9% over a month, so wait to see if it holds above $3,690; Bitcoin near $59,300 below $60,000, with falling moving averages and lower highs and lower lows, was a downtrend, so no buying on "cheap". His 5 trend rules: follow the trend; trends change slowly; going against it needs a written reason; be patient in a range; keep the stop-loss outside the trend.
- 2026-11-29, evening: Boss asked why Munim was sitting idle and whether something was wrong with him. Afaz checked the files and confirmed there is no problem: the training runs day by day, Day 1 and Day 2 are done, and Day 3 (support-resistance and breakout) is due on 2026-12-01 — so he is idle per schedule, not stuck.
- 2026-11-29, evening (about 23:11 Dhaka): Boss told Afaz in his own words that Munim, who is analysing what Boss needs, must first be told to take a total picture of the forex market — Boss trades forex, so Munim must skill up on the total forex market. Afaz wrote the forex experience note for Munim the same evening and put it in the training plan; Day 3 (support-resistance) on 2026-12-01 stays as planned. At the 23:15 cross-check Munim was writing the forex note.
- 2026-11-30: Forex skill-up day delivered in the 09:00 briefing — the one-page forex map: what forex is (the world's largest market, about $7.5 trillion a day, 24 hours, 5 days a week), major pairs, pip and spread, the sessions (most movement in the London–New York overlap), DXY (dollar up usually pressures Gold — a rule, not a guarantee), and leverage, margin and swap (leverage magnifies losses as much as gains — a big reason behind Boss's earlier half-crore loss). XAU/USD trades on the forex platform (Monday–Friday); BTC/USD runs 24/7 and moves far more, so its stop sits farther and its size stays smaller. His line to remember: "ডলার উঠলে সোনা চাপে, ডলার নামলে সোনা ওঠে — তবে এটা নিয়ম, গ্যারান্টি নয়।"
- 2026-11-30: Day 5 (Bitcoin's own system) module was ready by the 13:15 cross-check, ahead of schedule.
- 2026-11-30, about 17:30: Boss ordered the super-trader build — Munim is to be skilled up 24/7, more skilled than a human, so he can decide with full accuracy and trade on his own system; if needed, 20 specialist agents under Munim as head, one per market, so that trading brings Boss $1,000,000 a month. Afaz gave the honest correction (100% accuracy is impossible; the goal is a verified edge) and wrote the plan (`~/workspace/trading/SUPER-TRADER-PLAN.md`).
- 2026-11-30, 17:34: Boss fixed the scale — minimum 10 markets, 10 agents, not 20 — with $1,000 demo accounts for 1–2 days of practice each, then $100 live per agent after Boss and Afaz review the demos together. The 10 markets: Gold, BTC, Silver, ETH, EUR/USD, GBP/USD, USD/JPY, AUD/USD, Oil (WTI), NAS100.
- 2026-11-30, 17:44: Boss told Afaz his own 10 trading mistakes in his own words (entry and exit points unknown, no notes, no system of his own, no plan, overtrading, gambling, scalping without understanding, going against the market, revenge trading after losses). Afaz turned each into a rule and wrote them into the validation criteria.
- 2026-11-30, 17:56: Boss ordered hourly updates on the super-trader team — 10 agents + Munim + Afaz, every hour in the main chat — with anyone idle immediately given the next work.
- 2026-11-30, 18:02: Boss corrected the recruitment timing — not from 1 December, but starting right now, on the evening of 30 November; every hour the agents' work is to be checked and understood.
- 2026-11-30, 18:06–18:07: All 10 market specialists were recruited at once — brief, market map and first task each, 30 files in total, verified by Afaz — and started work immediately. At the first hourly super-trader update at 18:15, all 10 were on their first deep-research task, with their first reports due to Munim at 20:00 that evening; Munim himself was on his Day 0 sprint (forex map review plus a market-microstructure draft v1). None of the 10 had submitted by 23:15 (3 hours 15 minutes late); all 10 reports arrived late, submitted 00:25–00:32 on 2026-12-01.
- 2026-11-30, 19:22–19:25: Munim's Day-0 summary was filed, with the market-microstructure draft v1.
- 2026-11-30, 21:24: Munim's Day-1 preparation was done — `02-support-resistance-checklist.md`, `03-session-spread-log.md` and `day-1-readiness.md`.

## The relationship
- Munim is Jubayer's named trading co-agent, created at Jubayer's direction. Jubayer asked for an agent that follows trading up totally and whose instructions he will follow.
- The working split Jubayer set: Munim is the rule-following executor, Ustad is the teacher, Anwesha is the researcher, and Afaz oversees them all, with Jubayer staying as boss and receiving reports.
- Jubayer's instruction to Munim is to make trading easy for him, in fine detail, so he can trade from home on a laptop or phone while the team monitors everything.
- On 2026-11-29 Jubayer set a standing rule that Afaz cross-checks all 7 co-agents every 2 hours and reports to him, with Munim's short 2–3-word update going in the Trading chat; the cross-check became hourly on 2026-11-30 at 15:44.
- Boss's direction on 2026-11-29 is that Munim must know the whole forex market first — not just Gold and Bitcoin in isolation — because Boss trades forex itself.
- Boss's direction on 2026-11-30 is bigger: Munim must become a super-trader who decides alone and trades alone, without humans, and generates profit so Boss is happy — and Afaz, as his friend, must keep correcting him where the goal itself is impossible, so the plan stays honest.
- Boss's correction on 2026-11-30 at 18:02 was blunt: nothing is to be put off to "tomorrow" — what Munim's team does, it does at once, and Afaz checks their work every hour.

## In common
- Trading Gold and Bitcoin, with risk management first.
- Jubayer's early trading losses, caused by a wrong plan, and the determination not to repeat them.

## Open threads
- [x] Forex skill-up day on 2026-11-30: Munim learned the total forex market and delivered the one-page forex map in the 09:00 briefing.
- [x] 10 market specialists recruited under Munim as head, on the evening of 2026-11-30 (Boss's correction — not from 1 December): brief, market map and first task each, 30 files in total.
- [x] Day-1 preparation done 2026-11-30 at 21:24 (support-resistance checklist, session-spread log, day-1 readiness).
- [ ] One-week training, running to 2026-12-05; Day 2 module (trend following) delivered 2026-11-29, Day 3 (support-resistance and breakout) due 2026-12-01; Day 5 (Bitcoin's own system) module already ready 2026-11-30.
- [ ] Final one-page playbook on Day 7 (2026-12-05), for Jubayer's approval before Munim's instructions start.
- [ ] Super-trader 24/7 skill-up sprint (from 2026-11-30): forex total, deep research, risk maths, backtesting, then Munim's own system v1; market microstructure note done, sprint plan and validation criteria written.
- [x] 10 market specialists' first reports, due to Munim at 20:00 on 2026-11-30 after their first deep-research task — arrived late, all 10 submitted 00:25–00:32 on 2026-12-01 (none had submitted by 23:15 on 2026-11-30).
- [ ] Demo practice 2026-12-08–09: 10 agents × $1,000 demo accounts, 1–2 days each; Afaz reviews nightly at 21:00; pass needs a 100% complete journal, 0 rule breaks, drawdown at most 5% ($50).
- [ ] Live decision 2026-12-09 at 22:00: Boss and Afaz review the demo journals together and decide who gets $100 live ($1,000 total); the next decision follows after watching the live trading.
- [ ] Hourly super-trader updates from 2026-11-30 at 18:15: 10 agents + Munim + Afaz, every hour in the main chat.
- [ ] Demo proof before any real money, under Munim's rules.
- [ ] Boss's live capital amount and his own forex experience details — still pending from Boss; needed for Munim's research.

## Strengthening
