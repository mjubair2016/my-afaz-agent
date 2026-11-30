# ট্রান্সক্রিপ্ট — অবস্থা ও পদ্ধতি

**আপডেট:** ৩০ নভেম্বর ২০২৬

## যা আছে (ডিস্কে)

| ফাইল | ভিডিও | শব্দ | অবস্থা |
|---|---|---|---|
| `EP2-master-risk-management.md` | EP-2 Master Risk Management (VmOVGTeIrdI) | ~৩,৯৩৭ | ✅ পূর্ণ ট্রান্সক্রিপ্ট |
| `why-you-keep-losing-money.md` | Why You Keep Losing Money (UuIC8EiVfWI) | ~৪,৬২৪ | ✅ পূর্ণ ট্রান্সক্রিপ্ট |
| `scalping-9-15-ema-strategy-SUMMARY.md` | 9 and 15 EMA Strategy (RMwUsnJB40c) | সারাংশ | ✅ বিস্তারিত সারাংশ (পূর্ণ ট্রান্সক্রিপ্ট বাকি) |
| `live-crypto-gold-2026-11-03.md` | Live Crypto & Gold 3 Nov 2026 (qh6iEy8G3MU) | ~১,৪৬১ (৫৫৬ লাইন) | ⚠️ আরবি অটো-ক্যাপশন ট্র্যাক — হিন্দি অরিজিনাল নয়; বাক্য-স্তরের উদ্ধৃতি দেওয়া যাবে না |

**মোট:** ২টি পূর্ণ ট্রান্সক্রিপ্ট (~৮,৫৬১ শব্দ) + ১টি বিস্তারিত সারাংশ + ১টি লাইভ ট্রান্সক্রিপ্ট (আরবি ট্র্যাক)।

## কীভাবে আনা হয়েছে

- **সোর্স:** transcript-yt.com — YouTube অটো-জেনারেটেড ক্যাপশন থেকে নেওয়া টেক্সট (হিন্দি/হিংলিশ)।
- **পদ্ধতি:** `curl` দিয়ে transcript-yt.com/watch?v=VIDEO_ID পাতা এনে HTML থেকে টেক্সট বের করা।
- **সীমা:** ওই সাইটে শুধু আগে থেকে ক্যাশে থাকা ভিডিওগুলোর ট্রান্সক্রিপ্ট সার্ভার-রেন্ডার হয়। বেশিরভাগ ভিডিওতে সাধারণ পাতা ফেরত আসে (ট্রান্সক্রিপ্ট নেই)। ৩০ নভে ২০২৬-এ ২০টি লাইভের ক্যাশে চেক করা হয়েছে — শুধু **৩ নভে ২০২৬-এর লাইভটাই ক্যাশে ছিল** (আরবি ট্র্যাক রেন্ডার হয়; হিন্দি ট্র্যাক সার্ভার-সাইডে বদলানো যায় না — `lang`/`track` প্যারামিটার চেষ্টা করা হয়েছে, কাজ হয়নি)।
- **যা চেষ্টা করে ব্যর্থ হয়েছে (আর চেষ্টা করবে না):** YouTube-এ সরাসরি yt-dlp / youtube-transcript-api / timedtext API — এই VM-এর IP-তে YouTube বট-চেক দেয় ("Sign in to confirm you're not a bot")। youtubetotranscript.com — Cloudflare ৪০৩। Invidious/Piped মিরর — বন্ধ বা খালি (inv.nadeko.net, inv.tux.pizza, iv.datura.network — ৩০ নভে পরীক্ষা)। transcript-yt.com-এর API (`/api/v1/transcript`, `api.transcript-yt.com`) — ৪০৪/অপ্রাপ্য।

## শাকিলের জন্য — বাকি ট্রান্সক্রিপ্ট আনার পদ্ধতি (প্রথম কাজ)

**সবচেয়ে নির্ভরযোগ্য উপায় — ব্রাউজার দিয়ে (Afaz-এর কাছে চাইবে):**
1. YouTube-এ ভিডিও খুলে Description-এর নিচে "Show transcript" → পুরো ট্রান্সক্রিপ্ট কপি করে এই ফোল্ডারে `<slug>.md` হিসেবে রাখবে।
2. অথবা transcript-yt.com-এ ভিডিওর লিংক বসিয়ে "Get transcript" → টেক্সট ডাউনলোড।
3. প্রতিটা ফাইলের শুরুতে একই হেডার রাখবে: শিরোনাম, ভিডিও ID, URL, সোর্স, সংগ্রহের তারিখ, ভাষা, শব্দ সংখ্যা।

**কিউ (অগ্রাধিকার ক্রমে)** — দেখো `../MAYANK-CHANNEL-CATALOG.md`-এর শেষ অংশ:
1. TU88i946Bgw — EP-1 How To Start Trading
2. iCbM5VL5zMg — EP-3 Candlestick Psychology
3. CeHFDebhZwA — Master Scalping Big Move
4. Vw1zn3GkCxs — Accept your Loss
5. aXxxaJlTO1A — Recover Big Loss
6. zpFH6GhsBR8 — Risk:Reward
7. XurmC12Wp08 — Master Scalping EP-2
8. DsZ0mYyQXec — Small Stop loss
9. C-DuAT2WvuQ — Trade on Phone
10. RMwUsnJB40c — 9/15 EMA (পূর্ণ ট্রান্সক্রিপ্ট — সারাংশ আছে)
11. f36ki-zqJak — Option Greeks
12. zZFFtX0AhnE — Live Crypto & Gold 25 Nov 2026
13. CNI2j6nIG4k — Live Crypto & Gold 24 Nov 2026

## লাইভের কিউ — বাকি ২০টি (ব্রাউজার দিয়ে, নতুন থেকে পুরনো)

বিস্তারিত: `../MAYANK-LIVE-PLAN.md` (ধাপ L1) ও `../MAYANK-LIVE-CATALOG.md`। **২৫ + ২৪ নভের লাইভ চলমান ব্রাউজার টাস্কে আছে — আবার চাইবে না।**

1. egPhH9jaylo — 10 Nov 2026 | 2. drS8GY1Bnsg — 6 Nov 2026 | 3. uGowTGk-0ro — 5 Nov 2026
4. **qh6iEy8G3MU — 3 Nov 2026 (হিন্দি — আরবি ট্র্যাক আছে, হিন্দি দিয়ে মেলাতে হবে)**
5. JSetkeDxS1g — 2 Nov 2026 | 6. 8MHoWYIX1f4 — 30 Oct 2026 | 7. lljuElLY0FU — 29 Oct 2026
8. 5OZvGm5j4qU — 27 Oct 2026 | 9. 6FsqMIBY6V4 — 26 Oct 2026 | 10. RhoAvjhWa9A — 22 Oct 2026
11. byPdIG6fjy0 — 21 Oct 2026 | 12. FOmPI8AcReM — 20 Oct 2026 | 13. XrGsQxthK3k — 19 Oct 2026
14. rOAeBCXc1PA — 14 Sep 2026 | 15. Jta4qVH7Vfs — 10 Sep 2026 | 16. nLn3_C361j8 — 8 Sep 2026
17. MyPiQGYR4t8 — 18 Jun 2026 | 18. Pq3bUnMR5jI — 2 Jan 2026
19. zkLEJopG0WQ — 17 Dec 2025 | 20. 8ofoNNQ5Ur0 — 18 Nov 2025

ফাইলের নাম: `live-crypto-gold-YYYY-MM-DD.md`। হিন্দি ট্র্যাক বেছে নেবে — আরবি/অন্য ভাষার ট্র্যাক নয়।

## নিয়ম

- **শুধু পাবলিক ফ্রি ভিডিওর ট্রান্সক্রিপ্ট।** কোনো পেইড কনটেন্ট নয়, কোনো পেমেন্ট নয়।
- ট্রান্সক্রিপ্ট অটো-ক্যাপশনের — কিছু শব্দ ভুল থাকতে পারে। স্ট্র্যাটেজি লেখার সময় একটা দাবি কমপক্ষে ২ জায়গা থেকে মেলাবে (ট্রান্সক্রিপ্ট + সারাংশ/আরেক ভিডিও)।
- ট্রান্সক্রিপ্টের বাইরে কিছু বানিয়ে লিখবে না — যা নেই, তা "যাচাই বাকি" লিখবে।
