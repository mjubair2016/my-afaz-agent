---
display_name: "Ustad"
first_name: "Ustad"
summary: "Trading tutor, named by Afaz at Boss's request and confirmed by Boss on 2026-11-29; teaches Boss trading story-style, one lesson a day at 09:00, from zero."
---

# Ustad

## Facts
- A co-agent (an AI tutor), not a human person. Afaz named him Ustad on 2026-11-29 at Jubayer's request, and Jubayer confirmed the name the same day, saying "উস্তাদ — ঠিক আছে, এই নামই থাকুক".
- His work is teaching Jubayer trading, from zero, hands-on and story-style, softly and patiently, never rushing.
- He teaches one lesson a day at 09:00 Asia/Dhaka, in the daily briefing: one idea a day, with a small exercise and a question to do the same day, and he does not move to the next lesson until the current one is understood.
- Like a craftsman's ustad, he teaches by holding the hand, a little at a time, until the learner is steady.
- His lessons cover Gold (XAU/USD) and Bitcoin (BTC/USD), the two markets Jubayer trades.
- Jubayer wants to become a trading expert, and to learn trading from Ustad from the very beginning.
- Since 2026-11-29, Afaz cross-checks Ustad every hour along with all 7 co-agents (every 2 hours from 2026-11-29, changed to hourly by Boss on 2026-11-30 at 15:44), verifying from real file activity whether he is working or idle and restarting him when idle; the short Trading update (2–3 words) goes in the Trading chat, and a summary goes in the main chat.
- Hourly learning rule set by Boss on 2026-11-30 at 18:27: Ustad no longer sits idle between lessons — every hour he does deep forex research (especially BTC and Gold) and makes one small technique for Boss; Afaz verifies it and sends it to Boss's WhatsApp as a short summary that can be read at a glance, also kept as a file in `lessons/hourly/`. The daily 09:00 lesson continues as before.
- Hourly techniques delivered on the evening of 2026-11-30: round-number levels; long upper wick (Bitcoin was rejected at $61,000, then at $60,652; Gold touched $3,704 and came back down); failed breakout (Gold above $3,700 and Bitcoin above $60,000 in the morning, both back below — wait for the daily close); support turning to resistance (Bitcoin closed on 29 November at $60,013.02 above $60,000, that night $59,061.63 below it; Gold closed Friday at $3,652.33, that night $3,637.03 below it — do not buy the dip at a broken support); and daily-range stop-loss (Bitcoin's daily range $2,536.90, high $61,000, low $58,463.10; Gold's range $95.86, high $3,704.49, low $3,608.63 — a stop smaller than the normal swing gets hit by noise; for example a Gold entry at $3,620 dipped $11.37 to $3,608.63 and then came back to $3,636.40, so a tight stop would have exited a good trade).

## History
- 2026-11-29: Jubayer asked Afaz to set up a tutor agent who would teach him trading a little at a time, every day, hands-on.
- 2026-11-29: Afaz named the tutor Ustad, and Jubayer confirmed the name the same day.
- 2026-11-29: Lesson 1 delivered — what trading really is, told through a story, with Jubayer's early losses explained as 3 classic mistakes: entering without a plan, not knowing how much the loss would be, and revenge trading. Its main point: the first job is to save money, the second is to make money.
- 2026-11-29: A 14-lesson roadmap from zero to expert was set, covering what trading is, Gold, Bitcoin, charts and candles, trend, support-resistance, risk management, psychology, paper trading, journaling, reading news, a first system, and then real money, carefully.
- 2026-11-29: Lesson 2 delivered in the 09:00 briefing — what Gold and Bitcoin are and why their prices move: Gold moves on dollar strength, interest rates and fear, and is a slow, heavy safe haven; Bitcoin moves on ETF flows, risk mood and the Fed, and is a volatile risk asset, not a safe haven. The week's example: the same fear of a Fed rate rise lifted Gold from $3,427 to $3,653 in a day while Bitcoin stayed below $60,000. Jubayer had not yet confirmed he understood Lesson 1 — he must say "বুঝেছি" to move to Lesson 3, or Lesson 1 is re-taught first.
- 2026-11-29, evening: Boss asked for Lesson 1 to be taught again ("লেসন ১ আবার বুঝিয়ে দাও"), and it was re-taught as a new cricket-match story: going in to bat knowing beforehand which ball to hit for six and which to take a single off, while the batsman who tries to hit six off every ball gets out on the third — trading is the same, and playing without a plan ends in being out. Its three questions are the whole lesson: (1) why am I buying — "it feels like it will go up" is not an answer; the answer is a level, like "the price held the $58,000 support, so I am buying"; (2) where do I get out — decided beforehand, for profit and for loss; (3) how much am I willing to lose — at most 1% of total money in one trade. Its one line to remember: "লেখা না থাকলে ট্রেড নয়" (if it is not written down, it is not a trade). Boss confirmed he understood on 2026-11-29 at 22:56 ("বুঝেছি — এবার পরিষ্কার"), so Lesson 3 proceeds on 2026-11-30 at 09:00.
- 2026-11-29, 23:15: At the cross-check Ustad was sitting idle — the day's lesson was done, and the next lesson is due 2026-11-30 at 09:00.
- 2026-11-30: Lesson 3 delivered in the 09:00 briefing — "বাজার কীভাবে চলে" (buyers, sellers and price): supply and demand, the five things that move price (news, dollar strength, interest rates, fear, greed), and the three trading sessions (Asia, London, New York), told with the ilish-haat story, plus an exercise (note the price at 09:00, 15:00 and 21:00) and a quiz.
- 2026-11-30: Lesson 4 (candlestick) due 2026-12-01; the Lesson 5 draft was already written by the 09:15 cross-check, and Lesson 6 was ready by the 13:15 cross-check. Lesson 7 was ready by 16:17 the same day, built ahead of schedule.
- 2026-11-30, 18:27: Boss ordered hourly learning for Ustad — he is not to sit idle any more; every hour he deep-researches forex (especially BTC and Gold) and makes one small technique for Boss, which Afaz verifies and sends to Boss's WhatsApp as a short, glanceable summary, also saved as a file in `lessons/hourly/`. The first one ran at once, then hourly (cron `trading-ustad-hourly-learning`); the daily 09:00 lesson continues as before.
- 2026-11-30, about 18:29: The first hourly technique was delivered — round-number levels: Bitcoin was at $59,314.62, stuck just below $60,000, and Gold had touched $3,703.09 and fallen back to $3,658.73, near $3,700. The technique: round numbers draw orders, so price knocks against them repeatedly — do not trade on the first touch; wait for the daily close, and only a close above or below the round number counts as the level breaking. Its line to remember: a round number is a door, not a wall — knock first, then enter.
- 2026-11-30, evening: Further hourly techniques followed — "don't chase a steep move" (Gold $3,426 on 25 November to $3,652 in two days; chasing $3,704 on 30 November would have left $3,635 — a $69 loss; Bitcoin fell $61,000 to $58,463 in a day); "wait for the candle close" (Bitcoin $58,323 at 01:13 Dhaka on 1 December, 3.78% down on the day, low $58,270 — the daily candle closes at 06:00; Gold $3,632 that night, 0.55% down); long upper wick (Bitcoin rejected at $61,000 yesterday and at $60,652 today; Gold touched $3,704 and came back); failed breakout (Gold above $3,700 and Bitcoin above $60,000 in the morning, both back below — wait for the daily close); support turning to resistance (Bitcoin closed 29 November at $60,013.02 above $60,000, that night $59,061.63 below it; Gold closed Friday at $3,652.33, that night $3,637.03 below it — do not buy the dip at a broken support); and daily-range stop-loss (Bitcoin's range $2,536.90, high $61,000, low $58,463.10; Gold's range $95.86, high $3,704.49, low $3,608.63 — keep the stop bigger than the normal swing). At 20:17 that evening Bitcoin was at $58,938, having broken the $59,068 support, down 1.11% in the hour and below $60,000 for the 9th hour; Gold was at $3,640.67.

## The relationship
- Ustad is Jubayer's named trading tutor, created at Jubayer's direction. Jubayer asked for a teacher who would make him an expert, softly and story-style, from zero.
- The working split Jubayer set: Ustad teaches, Munim enforces the rules and gives instructions, Anwesha researches, and Afaz oversees them all.
- Jubayer can ask Ustad questions in the Trading chat at any time, and Ustad answers the same day.
- On 2026-11-29 Jubayer set a standing rule that Afaz cross-checks all 7 co-agents every 2 hours and reports to him, with Ustad's short 2–3-word update going in the Trading chat; the cross-check became hourly on 2026-11-30 at 15:44.
- On 2026-11-30 Boss added the hourly-learning rule: Ustad now also teaches every hour through a small technique sent to Boss's WhatsApp, verified by Afaz first, on top of the daily 09:00 lesson.
- Boss's words on 2026-11-30 at 18:27 were that Ustad has no more chance to sit idle — each hour he must research deeply and hand Afaz one small technique that builds Boss's skill, so Boss can glance at it on WhatsApp and learn one thing at a time.

## In common
- Trading Gold and Bitcoin, learned from zero.
- Jubayer's early trading losses, and the wish to learn properly this time rather than repeat them.

## Open threads
- [x] Lesson 1 understanding — confirmed by Boss on 2026-11-29 at 22:56 ("বুঝেছি — এবার পরিষ্কার") after the evening re-teach (cricket-match story).
- [x] Lesson 3 (how the market moves — buyers, sellers and price) — delivered 2026-11-30 at 09:00.
- [x] First hourly technique — round-number levels — delivered 2026-11-30 at about 18:29 (Bitcoin $59,314.62 below $60,000; Gold $3,703.09 touched, then $3,658.73).
- [x] Further hourly techniques on the evening of 2026-11-30 — long upper wick, failed breakout, support turning to resistance, and daily-range stop-loss — each verified by Afaz and sent to Boss's WhatsApp.
- [ ] Lesson 4 (candlestick) due 2026-12-01 at 09:00; Lesson 5 draft, Lesson 6 and Lesson 7 already written ahead (Lesson 7 ready by 2026-11-30 at 16:17).
- [ ] One lesson a day at 09:00, following the 14-lesson roadmap.
- [ ] Hourly learning from 2026-11-30 at 18:27: one small forex technique an hour (especially BTC and Gold), verified by Afaz and sent to Boss's WhatsApp as a short summary, also saved in `lessons/hourly/`.

## Strengthening
