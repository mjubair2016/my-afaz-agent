# Hourly Lesson — ATR / Volatility Stop (let the market's daily range set your stop)
**Date:** Tuesday, 1 December 2026, 17:15 (Asia/Dhaka)
**Technique:** ATR — the average daily range tells you how far price normally travels in a day, so your stop-loss sits outside the market's normal noise instead of inside it
**Teacher:** Ustad | **Checked by:** Afaz (QA)

## Today's market — what the research found

**Bitcoin (BTC/USD):**
- $61,342.33 at 11:13:25 UTC = 17:13:25 Dhaka (Finnhub, Binance BTC/USDT). Snapshot: open $59,735.32, high $61,500, low $57,873, previous close $59,735.31, reported change +$1,607.02 (+2.6902%).
- Bitcoin fell to $57,873 this morning, then recovered all the way to $61,342.33 — a climb of $3,469.33 (+5.99%) from the low. It now sits $1,342.33 above the round $60,000 level and $157.67 below today's high of $61,500.
- Today's range so far: $57,873–$61,500, a span of $3,627. Blockdeck's feed agrees on the shape of the day (range $57,848–$61,274, 5.92%) and reports 24-hour volume of $36.00B.
- Daily candles (Finnhub): 30 Nov open $60,013.02 / high $60,652.01 / low $57,873 / close $59,612.76; 29 Nov open $59,373.34 / high $61,000 / low $58,237 / close $60,013.02; 28 Nov open $59,923.10 / high $60,266.01 / low $58,934.56 / close $59,373.34.
- Daily ranges: today $3,627; 30 Nov $2,779.01; 29 Nov $2,763; 28 Nov $1,331.45. Average of the last three days: $2,291.15. Today has already moved 1.58× that average — a bigger-than-usual volatility day.
- Context: 1-month return −21.78%, year to date −31.69%, 1 year −29.67%, market cap $1.20T (Finnhub). November was Bitcoin's worst month since June 2022, down 23.12% (CoinOTag, 1 Dec).

**Gold (XAU/USD):**
- $3,654.79 per troy ounce at 6:05 AM ET = 17:05 Dhaka (GoldPrice.com), +0.04% from the last LBMA PM fix; bid $3,642.26, ask $3,664.26. ShowGoldPrice has it at $3,647.70 today, −$4.63 (−0.13%) against a previous close of $3,652.33, with a day range of $3,587.44–$3,658.71.
- Daily candles (Finnhub): 30 Nov open $3,656.44 / high $3,704.49 / low $3,608.63 / close $3,626.75; 27 Nov open $3,566.205 / high $3,685.39 / low $3,557.685 / close $3,652.325; 26 Nov open $3,583.505 / high $3,607.245 / low $3,551.34 / close $3,566.30.
- Daily ranges: 30 Nov $95.86; 27 Nov $127.71; 26 Nov $55.91. Average of the last three days: $93.16. Today's range so far is $71.27 — about 0.77× the average, a quieter-than-usual day for gold.
- Gold is $45.21 below the round $3,700 level. On 30 Nov it reached $3,704.49 — just $4.49 above $3,700 — then closed at $3,626.75. Levels for today (Pro100Money, 1 Dec): resistance $3,685 (zone $3,685–$3,742), pivot $3,647, support $3,551 (zone $3,551–$3,589).
- Context: November was gold's third straight monthly decline, down 6.4% (Reuters, via The Hindu BusinessLine); 1-month return −6.13%, year to date −15.84% (Finnhub).

**Ahead today:** US ISM Manufacturing PMI and JOLTS job openings, both at 15:00 GMT = 21:00 Dhaka. **Friday 4 Dec:** Non-Farm Payrolls.

## The technique: ATR — measure the market's breathing before you place your stop

1. Every market has its own daily heartbeat — how far it normally travels in a day. Bitcoin's recent 3-day average range is about $2,291; gold's is about $93. A stop-loss smaller than that normal daily wiggle gets hit by noise, not by being wrong about direction.
2. ATR (Average True Range) is simply the average of the daily ranges (high minus low) over roughly 14 days. The classroom version is even simpler: average the last 3–5 days' ranges, as done above. It answers one question — how far does this market usually move in a day?
3. The rule: keep your stop at least about one daily range away from your entry on a swing trade (a sensible fraction of it for an intraday trade), then size the position so that stop equals 1% of your capital (the 1% rule from the 06:00 lesson). The range sets the distance; the 1% rule sets the size.
4. Never use the same fixed-dollar stop for Bitcoin and gold. A $500 stop on Bitcoin is less than a quarter of its average daily range — noise. A $500 stop on gold is more than five average days of movement — far too wide. The stop must fit the market, not the trader's habit.
5. ATR changes, so the stop must change with it. After a volatile day like today's Bitcoin ($3,627 range, 1.58× average), stops need more room; after quiet days like today's gold ($71.27, 0.77× average), they can sit closer. A stop fixed once and never reviewed is a stop that stops working.

## Real example from today's market

Bitcoin today, as a worked example (an illustration, not a real trade):

Bitcoin dropped to $57,873 this morning and then recovered to $61,342.33 — a $3,469.33 round trip inside one day. A trader who bought near $59,000 with a $500 stop would have been stopped out during the morning dip, even though the day ended $2,342 above their entry. The stop was not wrong about direction — it was smaller than the market's breathing. The recent 3-day average range was $2,291, so a stop of roughly that size would have survived the dip; a $500 stop never had a chance.

Gold shows the other side: its range today is only $71.27 so far, below its $93.16 recent average. A trader who used a Bitcoin-sized stop on gold would be risking far more than the market's normal movement requires — the same fixed number means something completely different in each market. Measure first, then place the stop.

## One line to remember

**Your stop must be bigger than the market's daily breathing — measure the range first, then place the stop; a stop inside the noise is a guaranteed loss.**

## Afaz QA check (before sending)

- Technique correctness: ATR (average of daily ranges, normally 14 periods) as the basis for stop distance is a standard technical-analysis method — stops are placed outside normal volatility, position size is then set so the stop equals the risk budget, and the stop must be re-measured as volatility changes. The lesson states all five points, uses the simple high-minus-low range as a classroom proxy for true range (true range also accounts for overnight gaps — noted here, not hidden), and links the 1% sizing rule from the 06:00 lesson rather than repeating it. Correct.
- Numbers verified against sources: BTC $61,342.33 at 11:13:25 UTC = 17:13:25 Dhaka, open $59,735.32, high $61,500, low $57,873, previous close $59,735.31, change +$1,607.02 (+2.6902%) (Finnhub snippet, Binance BTC/USDT); 30 Nov O $60,013.02 / H $60,652.01 / L $57,873 / C $59,612.76, 29 Nov O $59,373.34 / H $61,000 / L $58,237 / C $60,013.02, 28 Nov O $59,923.10 / H $60,266.01 / L $58,934.56 / C $59,373.34 (Finnhub daily table, this run); Blockdeck $61,262, range $57,848–$61,274, 5.92%, 24h volume $36.00B; 1-month −21.78%, YTD −31.69%, 1 year −29.67%, market cap $1.20T (Finnhub); November −23.12%, worst month since June 2022 (CoinOTag, 1 Dec). Gold $3,654.79 at 6:05 AM ET = 17:05 Dhaka, +0.04% vs LBMA PM fix, bid $3,642.26, ask $3,664.26 (GoldPrice.com); ShowGoldPrice $3,647.70, −$4.63 (−0.13%), prev close $3,652.33, day high $3,658.71, day low $3,587.44; Finnhub gold daily table 30 Nov O $3,656.44 / H $3,704.49 / L $3,608.63 / C $3,626.75, 27 Nov O $3,566.205 / H $3,685.39 / L $3,557.685 / C $3,652.325, 26 Nov O $3,583.505 / H $3,607.245 / L $3,551.34 / C $3,566.30; 1-month −6.13%, YTD −15.84% (Finnhub); Pro100Money levels resistance $3,685 ($3,685–$3,742), pivot $3,647, support $3,551 ($3,551–$3,589), 1 Dec; November −6.4%, third straight monthly decline (Reuters via The Hindu BusinessLine). Maths: BTC today 61,500 − 57,873 = 3,627; 30 Nov 60,652.01 − 57,873 = 2,779.01; 29 Nov 61,000 − 58,237 = 2,763; 28 Nov 60,266.01 − 58,934.56 = 1,331.45; (2,779.01 + 2,763 + 1,331.45) / 3 = 6,873.46 / 3 = 2,291.15; 3,627 / 2,291.15 = 1.583 ≈ 1.58×; 61,342.33 − 57,873 = 3,469.33; 3,469.33 / 57,873 = 5.995% ≈ +5.99%; 61,342.33 − 60,000 = 1,342.33; 61,500 − 61,342.33 = 157.67; 1,607.02 / 59,735.31 = 2.6902%; Blockdeck 61,274 − 57,848 = 3,426; 3,426 / 57,848 = 5.922% ≈ 5.92%. Gold: 30 Nov 3,704.49 − 3,608.63 = 95.86; 27 Nov 3,685.39 − 3,557.685 = 127.705 ≈ 127.71; 26 Nov 3,607.245 − 3,551.34 = 55.905 ≈ 55.91; (95.86 + 127.705 + 55.905) / 3 = 279.47 / 3 = 93.16; today 3,658.71 − 3,587.44 = 71.27; 71.27 / 93.16 = 0.765 ≈ 0.77×; 3,700 − 3,654.79 = 45.21; 3,704.49 − 3,700 = 4.49; 3,654.79 − 3,652.33 = 2.46 (+0.067%). Time conversions: 11:13:25 UTC = 17:13:25 Dhaka; 6:05 AM ET = 17:05 Dhaka; 15:00 GMT = 21:00 Dhaka. All match their sources. Notes: gold feeds differ slightly by crawl time (thegoldprice.net showed $3,681.97 at one crawl) — the lesson uses the timestamped GoldPrice.com print as primary and the internally consistent ShowGoldPrice day range; Finnhub's BTC high ($61,500) and Blockdeck's ($61,274) differ slightly by feed, Finnhub used as primary. The saved Finnhub JSON's structured-entity candles were NOT used: they carry November 2025 timestamps and prices (~$93k BTC, ~$4.1k gold) that contradict the live excerpt tables, so they are a stale series. The worked examples are labelled illustrations, not real trades.
- Against Boss's 10 mistakes (02-boss-mistakes.md): no conflict. The lesson directly supports Rule 2 (know your exit — the stop is set by measured volatility, not guessed), Rule 1 (know your entry — entry and stop are planned together), Rule 4 (build a system — ATR-based stops are a written, repeatable rule), Rule 7 (no gambling — a random fixed stop is a guess, a measured stop is a system), and Rule 6 (no overtrading — a stop inside the noise manufactures losing trades and re-entries). It contains no trade call, no profit promise, and nothing about borrowed money.
- Status: QA-passed, safe to send.
