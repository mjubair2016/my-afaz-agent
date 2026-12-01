---
display_name: "Ustad"
first_name: "Ustad"
summary: "Trading tutor (named 2026-11-29); teaches Boss story-style, one lesson a day at 09:00 — hourly techniques reached #16 on 2026-12-01."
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
- On 2026-12-01 the hourly techniques continued through the day — by the 17:15 sweep the count had reached #16 (Round Number, 16:16), and at 17:00 Dhaka he delivered an ATR / volatility-stop technique: measure the market's daily range first, then place the stop beyond one daily range (Bitcoin's 3-day average range about $2,291, Gold's about $93; a fixed $500 stop is far too tight for Bitcoin and far too wide for Gold). Afaz QA-passed it (numbers source-checked).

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
- 2026-11-30, 18:27: Boss ordered hourly learning for Ustad — he is not to sit idle any more; every hour he deep-researches forex (especially BTC and Gold) and makes one small technique for Boss, which Afaz verifies and sends to Boss's WhatsApp as a short summary that can be read at a glance, also saved as a file in `lessons/hourly/`. The first one ran at once, then hourly (cron `trading-ustad-hourly-learning`); the daily 09:00 lesson continues as before.
- 2026-11-30, about 18:29: The first hourly technique was delivered — round-number levels: Bitcoin was at $59,314.62, stuck just below $60,000, and Gold had touched $3,703.09 and fallen back to $3,658.73, near $3,700. The technique: round numbers draw orders, so price knocks against them repeatedly — do not trade on the first touch; wait for the daily close, and only a close above or below the round number counts as the level breaking. Its line to remember: a round number is a door, not a wall — knock first, then enter.
- 2026-12-01, hourly techniques through the morning (memory/2026-12-01.md#L962, #L1047, #L1291, #L1563, #L1871): #03 Oversold Does Not Mean Buy (RSI below 30 is not a buy signal — BTC $58,813.91, RSI 27.9–28.2, 19 days oversold yet a new intraday low $57,873; gold $3,626.93; file `2026-12-01-03-oversold-not-buy.md`); #04 multi-timeframe check (hourly bounce is not a trend change; daily chart shows the trend, which wins — BTC $59,124.53, gold $3,626.75; file `2026-12-01-04-multi-timeframe-check.md`); #05 no trade before big news (no new trade within 30 minutes before/after red-folder news; wait for the first 15-minute candle to close — file `2026-12-01-05-no-trade-before-big-news.md`); #06 position size — 1% risk per trade (size = risk ÷ stop distance; a stop defines the size — file `2026-12-01-06-position-size-1-percent-rule.md`); #07 don't trade the middle of the range — trade the edges or wait (Bitcoin range $57,873–$60,652.01, price $59,467.42 in the middle third, so no trade by this rule; file `2026-12-01-07-range-middle-no-trade.md`); #08 don't add to a losing trade (never average down — adding lowers the average slightly but nearly doubles the loss if price falls further; file `2026-12-01-08-dont-average-down.md`); #09 partial profit booking (book half at the first target, move the rest to breakeven — file `2026-12-01-09-partial-profit-booking.md`).
- 2026-12-01, 09:00 Dhaka briefing: Lesson 4 (candlestick) delivered — a candle is one period's open, close, high and low; green means buyers won that period, red means sellers won, but one candle does not predict the future; long wicks show failed attempts, a doji shows indecision (window message:assistant-msg-4c28ea68-23e2-4e02-b699-3d470abc14e4; memory/2026-12-01.md#L3003). Lesson 5 follows only after Boss confirms "বুঝেছি" following Lesson 4, with a Lesson 3 review available if he is stuck (memory/2026-12-01.md#L3003).
- 2026-12-01, afternoon–evening: the hourly techniques continued past the morning set — the count reached #16 (Round Number) by 16:16 Dhaka. At 17:00 Dhaka he delivered the ATR / volatility-stop technique (file `2026-12-01-17-atr-volatility-stop.md`, Afaz QA-passed): measure the market's daily range and place the stop beyond one daily range, then size the position so the stop is 1% of capital. On the day, Bitcoin had swung $3,627 (1.58× its 3-day average range of $2,291) from the $57,873 low to $61,342.33 by 17:13, while Gold was quiet ($3,654.79, range $71.27 against a $93.16 average). His line: your stop must be bigger than the market's daily breath — measure the range first, then place the stop; a stop inside the noise means a certain loss.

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
- [x] Lesson 4 (candlestick) — delivered 2026-12-01 at 09:00 in the morning briefing; Lesson 5 follows only after Boss confirms "বুঝেছি" following Lesson 4.
- [ ] Lesson 5 draft, Lesson 6 and Lesson 7 already written ahead (Lesson 7 ready by 2026-11-30 at 16:17).
- [ ] One lesson a day at 09:00, following the 14-lesson roadmap.
- [ ] Hourly learning from 2026-11-30 at 18:27: one small forex technique an hour (especially BTC and Gold), verified by Afaz and sent to Boss's WhatsApp as a short summary, also saved in `lessons/hourly/` — techniques #03–#09 delivered through 1 December morning, count at #16 by 16:16 on 2026-12-01, with the ATR/volatility-stop technique at 17:00.

## Strengthening

