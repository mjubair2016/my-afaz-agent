# SEO-PLAN — PreserveDesk সাইটের পূর্ণ SEO অডিট ও ফিক্স পরিকল্পনা

**অডিটের তারিখ:** ১ ডিসেম্বর ২০২৬
**সাইট:** https://preservedesk.vercel.app (Vercel, ফ্রি সাবডোমেইন — Boss নিজে বদলেছেন 2026-12-01)
**ফাইল:** `~/workspace/property-preservation/website/` — ৮ পাতা + styles.css + main.js + sitemap.xml + robots.txt
**পদ্ধতি:** `seo-audit` ও `ai-seo` স্কিল পুরো পড়ে অডিট করা হয়েছে। সব পাতার সোর্স (ডিস্ক), লাইভ curl যাচাই, JSON-LD পার্স করে যাচাই করা হয়েছে।
**ধরন:** এই ফাইলটি শুধু পরিকল্পনা — কোনো ফাইল এডিট করা হয়নি, ডেপ্লয় করা হয়নি।

> **সৎ কথা আগে:** র‍্যাংকিংয়ের কোনো গ্যারান্টি দেওয়া যায় না। সাইটটি ~১ দিনের পুরনো, ফ্রি `vercel.app` সাবডোমেইনে, শূন্য ব্যাকলিংক, এখনো Google Search Console-এ সাবমিট করা হয়নি। বাস্তবসম্মত ক্রম: প্রথমে ইনডেক্স হওয়া → তারপর ব্র্যান্ড/লং-টেইল কোয়েরিতে আসা → প্রতিযোগিতামূলক হেড-টার্মে (যেমন "property preservation BPO") উঠতে মাস লাগবে + বাইরের লিংক/কনটেন্ট লাগবে।

---

## ১. সারসংক্ষেপ — সাইটের বর্তমান অবস্থা

**ভালো দিক (ইতিমধ্যে ঠিক আছে):**
- ৮ পাতাতেই ইউনিক title (৫৪–৬৩ অক্ষর) ও ইউনিক meta description (১৩৫–১৬২ অক্ষর), সব পাতায় self-referencing canonical, viewport, `lang="en"`।
- প্রতি পাতায় ঠিক ১টি করে H1; H2/H3 গঠন যৌক্তিক, লেভেল স্কিপ নেই।
- OG + Twitter কার্ড ৮ পাতাতেই আছে; favicon.svg লিংক করা আছে।
- JSON-LD বৈধ (পার্স করে যাচাই করা): index-এ Organization + FAQPage (৩টি Q&A), pricing-এ FAQPage (৪টি Q&A) — দুটোই দৃশ্যমান FAQ টেক্সটের সাথে হুবহু মিলে যায়।
- সব ছবিতে (১৯টি `<img>` ইনস্ট্যান্স) বর্ণনামূলক alt text আছে; below-fold ছবিতে `loading="lazy"`, সব ছবিতে width/height আছে (CLS ভালো); হিরো ছবিতে `fetchpriority="high"`।
- robots.txt: সব allow + sitemap উল্লেখ আছে; কোনো AI-ক্রলার ব্লক নেই (AI-SEO-র জন্য ভালো)।
- sitemap.xml-এ ৮টি URL, সব canonical URL-এর সাথে মিলে যায়।
- কোনো orphan পাতা নেই — নেভিগেশন + ফুটার থেকে প্রতিটা পাতা সব পাতায় লিংক করা; skip-link `#main`-এর টার্গেট আছে; ভাঙা ইন্টারনাল লিংক পাওয়া যায়নি।
- HTTPS + HTTP→HTTPS রিডাইরেক্ট ঠিক আছে; লাইভে ৮ পাতা + sitemap + robots + ছবি + favicon সব HTTP 200।

**সবচেয়ে বড় ৫টা ঘাটতি:**
1. **Google-এ সাবমিটই করা হয়নি** — Search Console/Bing-এ সাইট সাবমিট করা হয়নি; `site:` সার্চে কোনো ফলাফল পাওয়া যায়নি (এখনো ইনডেক্স হয়নি বলে ধারণা, তবে GSC ছাড়া নিশ্চিত নয়)।
2. **H1-এ কোনো কীওয়ার্ড নেই** — ৮টি H1-এর একটাতেও "property preservation" ফ্রেজটি নেই (শুধু about-এ "preservation vendors" আছে)। H1 গুলো বেনিফিট-কেন্দ্রিক, সার্চ-ইনটেন্ট-কেন্দ্রিক নয়।
3. **বডি কপিতে টার্গেট ফ্রেজ নেই** — হোমপেজের দৃশ্যমান কপিতে "property preservation BPO" ০ বার, "outsourcing" ০ বার; কোনো কীওয়ার্ড-ম্যাপ ডকুমেন্টও নেই।
4. **স্কিমা অসম্পূর্ণ** — Organization-এ logo/sameAs/contactPoint নেই; services-এ Service স্কিমা নেই; pricing-এ Product/Offer স্কিমা নেই; process-এর ৪ ধাপে HowTo স্কিমা নেই; ৬ পাতায় কোনো JSON-LD-ই নেই।
5. **AI-SEO ফাইলগুলো নেই** — llms.txt, pricing.md, llms-full.txt কিছুই নেই; sitemap-এ `<lastmod>` নেই; ছবি ভারী (হোমপেজে ~১.২৮ MB ছবি, ১৯২০px JPG, কোনো srcset নেই)।

---

## ২. পাতা-ভিত্তিক অডিট টেবিল

| পাতা | Title (অক্ষর) | Description (অক্ষর) | H1 | JSON-LD | OG/Twitter | মন্তব্য |
|---|---|---|---|---|---|---|
| index.html | ৫৪ ✓ | ১৬০ ✓ | ১টি ✓, কীওয়ার্ড নেই | Organization + FAQPage (৩ Q&A) ✓ | ✓, কিন্তু og:image সবার মতো একই | হিরো ছাড়া বাকি ৪ ছবি lazy ✓ |
| services.html | ৫৯ ✓ | ১৬২ (১৬০-এর বেশি) | ১টি ✓, কীওয়ার্ড নেই | কিছু নেই | ✓, og:image একই | ৬টি সার্ভিস; Service স্কিমা নেই |
| process.html | ৬৩ (৬০-এর বেশি) | ১৫৫ ✓ | ১টি ✓, কীওয়ার্ড নেই | কিছু নেই | ✓, og:image একই | ৪ ধাপ; HowTo স্কিমা নেই; `<ol>` নেই |
| pricing.html | ৫৮ ✓ | ১৪৯ ✓ | ১টি ✓, কীওয়ার্ড নেই | FAQPage (৪ Q&A) ✓ | ✓, og:image একই | Product/Offer স্কিমা নেই |
| why-us.html | ৫৭ ✓ | ১৪৮ ✓ | ১টি ✓, কীওয়ার্ড নেই | কিছু নেই | ✓, og:image একই | — |
| about.html | ৫৬ ✓ | ১৫৫ ✓ | ১টি ✓ ("preservation vendors" আছে) | কিছু নেই | ✓, og:image একই | — |
| trial.html | ৬১ (৬০-এর বেশি) | ১৪৮ ✓ | ১টি ✓, কীওয়ার্ড নেই | কিছু নেই | ✓, og:image একই | — |
| contact.html | ৫৮ ✓ | ১৩৫ ✓ | ১টি ✓, কীওয়ার্ড নেই | কিছু নেই | ✓, og:image একই | mailto ঠিকানা placeholder (দেখুন F-12) |

**সব পাতায় একই ঘাটতি:** `og:site_name`, `og:locale`, `og:image:width/height`, `twitter:image` নেই; og:image সব পাতায় একই `hero-house.jpg`; কোনো পাতায় "last updated" তারিখ নেই।

---

## ৩. টেকনিক্যাল অডিট

| বিষয় | অবস্থা |
|---|---|
| robots.txt | ✓ Allow: / + sitemap উল্লেখ; AI-বট (OAI-SearchBot, PerplexityBot, Claude-SearchBot, GPTBot, Google-Extended) ব্লক করা হয়নি — ইচ্ছাকৃতভাবে এমনই রাখতে হবে |
| sitemap.xml | ৮ URL ✓, কিন্তু `<lastmod>` নেই কোনোটাতেই; `<changefreq>` নেই (ঐচ্ছিক) |
| Indexability | কোনো noindex নেই ✓; canonical সব self-referencing ✓; `site:` সার্চে ফলাফল নেই — **ইনডেক্সেশন যাচাই হয়নি** (GSC লাগবে) |
| HTTPS | ✓ HTTP→HTTPS রিডাইরেক্ট কাজ করে |
| মোবাইল | viewport আছে ✓; হ্যামবার্গার মেনু কোডে আছে ✓ — **লাইভ ফোন রেন্ডার যাচাই হয়নি** (আগে থেকেই ব্লকড আইটেম) |
| ছবি/পারফরম্যান্স | হোমপেজে ছবি ~১.২৮ MB; night-desk.jpg ৪১৫ KB (১৯২০px), renovation-room.jpg ৪৫০ KB (১৯২০px), winter-house.jpg ৪৯১ KB (১৮৮০px) — ডিসপ্লে ~৬০০px অথচ ফাইল ১৯২০px; কোনো srcset নেই; WebP মাত্র ৩/১০ ছবিতে; CSS ১৮.৮ KB, JS ৩.৫ KB (ছোট ✓) |
| TTFB (curl, এই VM থেকে) | ০.৪৮–০.৮০ সেকেন্ড (৩ স্যাম্পল) — একক মাপ, চূড়ান্ত নয়; **Core Web Vitals / Lighthouse যাচাই হয়নি** (এই সাবএজেন্টের ব্রাউজার নেই) |
| ভাঙা লিংক | ইন্টারনাল ভাঙা লিংক পাওয়া যায়নি; আউটবাউন্ড `<a>` লিংক শূন্য (শুধু canonical/og:url-এ নিজের ডোমেইন) |
| 404 | Vercel ডিফল্ট ৪০৪ দেয় (HTTP 404 ✓); কাস্টম `404.html` নেই |
| hreflang | প্রযোজ্য নয় (এক ভাষা, ইংরেজি) |
| Favicon | favicon.svg আছে + লিংক করা ✓ |

## ৪. AI-SEO অডিট

| বিষয় | অবস্থা |
|---|---|
| llms.txt | ❌ নেই |
| pricing.md (মেশিন-পাঠযোগ্য প্রাইসিং) | ❌ নেই |
| llms-full.txt / /okf/ বান্ডল | ❌ নেই (পরীক্ষামূলক; Google-এর মতে AI Overviews-এর জন্য প্রয়োজন নেই) |
| সংজ্ঞা ব্লক | হোমপেজের প্রথম প্যারাগ্রাফে "আমরা কী করি" পরিষ্কার, কিন্তু "What is property preservation BPO?" ধরনের ৪০–৬০ শব্দের স্বয়ংসম্পূর্ণ সংজ্ঞা ব্লক নেই |
| FAQ/extractability | index + pricing-এ দৃশ্যমান FAQ + মিলে যাওয়া FAQPage স্কিমা ✓; বাকি ৬ পাতায় কোনো FAQ ব্লক নেই |
| পরিসংখ্যান/সূত্রসহ দাবি | সাইটে কোনো পরিসংখ্যান/সূত্রের লিংক নেই (ইচ্ছাকৃত মিনিমাল কপি; AI-উদ্ধৃতির জন্য দুর্বল) |
| তাজাতা (freshness) | কোনো "Last updated" তারিখ, author, datePublished/dateModified নেই |
| AI-বট অ্যাক্সেস | robots.txt সব allow ✓; কোনো AI-ক্রলার ব্লক নেই ✓ |
| তৃতীয় পক্ষের উপস্থিতি | শূন্য — Wikipedia/Reddit/রিভিউ সাইট/LinkedIn-এ PreserveDesk-এর কোনো উপস্থিতি নেই (নতুন ব্র্যান্ড; সময় লাগবে) |

---

## ৫. ফিক্স তালিকা — অগ্রাধিকারসহ (মোট ২২টি: P0 ৫টি, P1 ১০টি, P2 ৭টি)

### P0 — না করলে র‍্যাংকিং শুরুই হবে না

**F-01 — Google Search Console + Bing Webmaster Tools-এ সাবমিট ও ইনডেক্স অনুরোধ**
- কী: GSC-তে সাইট যোগ করে sitemap সাবমিট করা; Bing Webmaster Tools-এও একই; ৮টি URL-এর ইনডেক্স অনুরোধ করা।
- ফাইল বদল: কোনোটি নয় — **Boss-এর Google অ্যাকাউন্ট লাগবে (owner-only কাজ)**।
- কেন P0: সাবমিট না করলে Google সাইটটি খুঁজে পেতে সপ্তাহ/মাস নিতে পারে।
- **অবস্থা 2026-12-01 17:34 (আংশিক DONE — preservedesk ডোমেইন):** ডোমেইন **preservedesk.vercel.app** (Boss নিজে বদলেছেন; আগের দুই ডোমেইনের GSC কাজ আর প্রযোজ্য নয়)। মালিকানা যাচাই **DONE (auto-verified, HTML ফাইল পদ্ধতি — যাচাই ফাইল `google00742d42bd94794d.html` সাইটে আছে, সরাবে না)**; সাইটম্যাপ সাবমিট **DONE — "Success", ১০টি URL পাওয়া গেছে, Last read Dec 1, 2026**; হোম পেজ এখনো **ইনডেক্সড নয়** ("URL is not on Google" — নতুন প্রপার্টি, স্বাভাবিক); হোমের "Request indexing" **আজ হয়নি — গুগলের দৈনিক কোটা শেষ** ("Quota Exceeded", দুবার চেষ্টা) — **২০২৬-১২-০২ ~১১:১২-এ আবার চেষ্টা হবে (ক্রন বসানো আছে, preservedesk নামে ঠিক করা)**; সাইটম্যাপ জমা থাকায় গুগল এমনিতেও হোম খুঁজে পেতে পারে। Bing সাবমিশন এখনো বাকি।

**F-02 — H1-এ প্রাইমারি কীওয়ার্ড আনা (বেনিফিট লাইন রেখে)**
- কী: প্রতিটা পাতার H1-এর শুরুতে টার্গেট ফ্রেজ বসানো, বেনিফিট-লাইনটি সাবহেড/`<em>` হিসেবে রাখা। যেমন হোম: H1 → "Property preservation back-office, done overnight" (বর্তমান "Your back-office, done overnight" + "Photos are the product. We make them pay" সাবহেডে নামানো)।
- ফাইল: `index.html`, `services.html`, `process.html`, `pricing.html`, `why-us.html`, `about.html` (trial/contact-এ H1-এ কীওয়ার্ড জোর করে বসানোর দরকার নেই)।
- সতর্কতা: H1 বদলালে দৃশ্যমান হেডলাইন বদলাবে — Boss-কে কপি দেখিয়ে নেওয়া ভালো (Unslop-এর মতো হালকা পলিশ নয়, কপির বদল)।

**F-03 — বডি কপিতে টার্গেট ফ্রেজ + কীওয়ার্ড ম্যাপ**
- কী: হোমপেজের প্রথম ১০০ শব্দে "property preservation BPO" ও "property preservation outsourcing" ফ্রেজ দুটি স্বাভাবিকভাবে আনা; services/about পাতাতেও একই ফ্রেজ; প্রতি পাতার টার্গেট কীওয়ার্ড এক লাইনে লিখে একটি ছোট কীওয়ার্ড-ম্যাপ ফাইল রাখা (যেমন `SEO-KEYWORDS.md`) যাতে দুই পাতা একই কীওয়ার্ডে না লড়ে (cannibalization এড়াতে)।
- ফাইল: `index.html`, `services.html`, `about.html` + নতুন `SEO-KEYWORDS.md` (অভ্যন্তরীণ, সাইটে প্রকাশ নয়)।

**F-04 — Organization স্কিমা সম্পূর্ণ করা + WebSite স্কিমা যোগ**
- কী: index-এর Organization-এ `logo`, `sameAs` (LinkedIn পেজ হলে), `contactPoint` যোগ করা; একই পাতায় `WebSite` স্কিমা যোগ করা।
- ফাইল: `index.html` (JSON-LD ব্লক)।
- নির্ভরতা: `logo` ফিল্ডের জন্য লোগো ফাইল লাগবে — **লোগো তৈরি আলাদা কাজ হিসেবে চলছে; লোগো না হওয়া পর্যন্ত এই ফিক্সের logo অংশ ব্লকড** (sameAs/contactPoint অংশ আগেই করা যায়)।

**F-05 — Service ও Product/Offer স্কিমা**
- কী: `services.html`-এ ৬টি সার্ভিসের জন্য `Service`/`ItemList` JSON-LD; `pricing.html`-এ `Product` + `Offer` (price 5.50, priceCurrency USD, retainer $325/$525/$959) JSON-LD।
- ফাইল: `services.html`, `pricing.html`।
- যাচাই: Rich Results Test দিয়ে যাচাই করতে হবে (এই অডিটে শুধু সোর্স পার্স করা হয়েছে)।

### P1 — বড় প্রভাব, কম খরচ

**F-06 — `/llms.txt` তৈরি করা** (নতুন ফাইল, সাইট রুটে)
- বিষয়বস্তু: PreserveDesk কী করে, কার জন্য, মূল সার্ভিস, প্রাইসিং সারাংশ, প্রধান ৮ পাতার লিংক। (ai-seo স্কিলের নির্দেশনা অনুযায়ী।)

**F-07 — `/pricing.md` তৈরি করা** (নতুন ফাইল, সাইট রুটে)
- বিষয়বস্তু: Free trial $0, Per order $5.50 (+$1/additional bid), Retainer $325/$525/$959 — মেশিন-পাঠযোগ্য মার্কডাউন; pricing পাতা থেকে লিংক করা।

**F-08 — sitemap-এ `<lastmod>` যোগ করা**
- কী: ৮টি URL-এ `<lastmod>2026-12-01</lastmod>` (ফাইল বদলের তারিখ অনুযায়ী আপডেট করার নিয়মসহ)।
- ফাইল: `sitemap.xml`।

**F-09 — OG/Twitter সম্পূর্ণ করা + প্রতি পাতায় আলাদা OG ছবি**
- কী: ৮ পাতায় `og:site_name` (PreserveDesk), `og:locale` (en_US), `og:image:width` (1200) + `og:image:height` (627), `twitter:image` যোগ করা; services/process/pricing/about-এ নিজের ছবি OG image হিসেবে দেওয়া (যেমন services → office-team.jpg, process → night-desk.jpg, pricing → lawn-mowing.webp, about → office-team.jpg নয় — আলাদা ছবি বেছে নেওয়া)।
- ফাইল: ৮টি HTML।

**F-10 — ছবি অপটিমাইজ করা**
- কী: night-desk.jpg, renovation-room.jpg, winter-house.jpg — ১২০০px-এ রিসাইজ + WebP-তে রূপান্তর (JPEG ফলব্যাকসহ বা সরাসরি WebP); হিরো + বড় ছবিতে `srcset`/`sizes` যোগ করা। লক্ষ্য: হোমপেজের ছবির মোট ওজন ~১.২৮ MB → ৬০০ KB-এর নিচে।
- ফাইল: `images/` + `index.html`, `services.html`, `process.html` (img ট্যাগ)।
- সতর্কতা: ছবির বিষয়বস্তু বদলাবে না — শুধু সাইজ/ফরম্যাট।

**F-11 — Title/description দৈর্ঘ্য ঠিক করা**
- কী: process.html title ৬৩ → ৬০ অক্ষরের নিচে ("How it works — PreserveDesk | Property Preservation BPO" ছোট করা); trial.html title ৬১ → ৬০-এর নিচে; services.html description ১৬২ → ১৬০-এর নিচে।
- ফাইল: `process.html`, `trial.html`, `services.html`।

**F-12 — আসল কন্টাক্ট ইমেইল (আপাতত ব্লকড)**
- কী: `hello@preservedesk.com` এখন placeholder — ডোমেইন কেনা হয়নি, তাই মেইলবক্সটি বাস্তবে নেই; কন্টাক্ট ফর্মের mailto কোথাও যায় না। E-E-A-T/বিশ্বাসযোগ্যতার ঘাটতি।
- ফাইল: `contact.html`, `trial.html`, `index.html` (Organization স্কিমার `email`)।
- অবস্থা: **Boss-এর ৩০ নভেম্বরের সিদ্ধান্ত অনুযায়ী ডোমেইন কেনা স্থগিত — SEO-র জন্য আলাদা করে ডোমেইন কিনতে হবে না; ডোমেইন/ইমেইল সেটআপ হলে এই ফিক্সটি তখন করা হবে।**

**F-13 — "Last updated" তারিখ + স্কিমায় dateModified**
- কী: প্রতি পাতার ফুটারে "Last updated: 1 December 2026" (বা পাতার শেষ বদলের তারিখ) দেখানো; Organization/FAQPage স্কিমায় `dateModified` যোগ করা।
- ফাইল: ৮টি HTML (ফুটার) + `index.html`, `pricing.html` (JSON-LD)।

**F-14 — process.html-এ HowTo স্কিমা**
- কী: ৪ ধাপের জন্য `HowTo` JSON-LD (ধাপগুলো এখন `<div>`-এ; স্কিমায় ধাপের নাম/টেক্সট লিখলেই চলবে, মার্কআপ বদলের দরকার নেই)।
- ফাইল: `process.html`।

**F-15 — BreadcrumbList স্কিমা (৭টি সাব-পাতায়)**
- কী: Home → বর্তমান পাতা — `BreadcrumbList` JSON-LD।
- ফাইল: `services.html`, `process.html`, `pricing.html`, `why-us.html`, `about.html`, `trial.html`, `contact.html`।

### P2 — পরে / ঐচ্ছিক

**F-16 — কাস্টম `404.html`** (নতুন ফাইল): Vercel-এর ডিফল্ট ৪০৪-এর বদলে ব্র্যান্ডেড ৪০৪ পাতা, হোমে ফেরার লিংকসহ।

**F-17 — কনটেন্ট সম্প্রসারণ (ঐচ্ছিক — Boss-এর অনুমোদন লাগবে)**
- কী: ১টি সংজ্ঞা/গাইড পাতা (যেমন "What is property preservation BPO?" — ৪০–৬০ শব্দের সংজ্ঞা ব্লক + FAQ) এবং services/why-us পাতায় দৃশ্যমান FAQ ব্লক + FAQPage স্কিমা। নতুন কনটেন্ট বানানোর আগে অনুমোদন লাগবে — বর্তমান পরিকল্পনায় ব্লগ/গাইড নেই।

**F-18 — ১–২টি আউটবাউন্ড অথরিটি লিংক**
- কী: why-us/pricing পাতায় HUD allowables প্রসঙ্গে hud.gov-এর অফিসিয়াল পাতায় লিংক (শুধু যাচাই করা অফিসিয়াল উৎস; অন্য কোনো সাইটে লিংক নয়)।
- ফাইল: `why-us.html` (ঐচ্ছিক)।

**F-19 — হিরো ছবি preload**
- কী: index-এ `<link rel="preload" as="image" href="images/hero-house.jpg" fetchpriority="high">`। (হিরোতে fetchpriority আগেই আছে; এটা সামান্য অতিরিক্ত।)
- ফাইল: `index.html`।

**F-20 — llms-full.txt ও /okf/ বান্ডল (পরীক্ষামূলক — আপাতত নয়)**
- Google-এর মতে AI Overviews-এর জন্য প্রয়োজন নেই; ChatGPT/Claude-এর জন্য llms.txt-ই যথেষ্ট। পরে বিবেচনা করা যাবে।

**F-21 — Brave submit-url + Bing ইনডেক্স নিশ্চিতকরণ**
- কী: F-01-এর পর Brave-এ URL সাবমিট করা (search.brave.com/submit-url) — Claude-এর সার্চ Brave-ভিত্তিক।

**F-22 — মাসিক AI-ভিজিবিলিটি মনিটরিং (প্রক্রিয়া, ফাইল নয়)**
- কী: প্রতি মাসে ১০–২০টি মূল কোয়েরি ChatGPT/Perplexity/Google-এ চালিয়ে সাইটেশন রেট নোট করা; GSC-র Generative AI performance রিপোর্ট দেখা। কোনো টুল কেনার দরকার নেই।

---

## ৬. যাচাই হয়নি (এই অডিটে নিশ্চিত করা যায়নি)

- **আসল Google ইনডেক্সেশন** — `site:` সার্চে ফলাফল পাওয়া যায়নি, কিন্তু সেটি চূড়ান্ত প্রমাণ নয়; GSC কভারেজ রিপোর্ট ছাড়া নিশ্চিত হওয়া যাবে না।
- **Core Web Vitals / Lighthouse স্কোর** — এই সাবএজেন্টের ব্রাউজার নেই; PageSpeed Insights দিয়ে মাপতে হবে।
- **লাইভ মোবাইল রেন্ডার** — আগের থেকেই ব্লকড (ব্রাউজার উইন্ডো ছোট করা যায়নি); viewport ও হ্যামবার্গার কোডে যাচাই করা হয়েছে মাত্র।
- **কীওয়ার্ড প্রতিযোগিতা / সার্চ ভলিউম** — Ahrefs/Semrush অ্যাক্সেস নেই; "property preservation BPO" ফ্রেজের চাহিদা ও প্রতিদ্বন্দ্বী মাপা হয়নি।
- **ব্যাকলিংক প্রোফাইল** — নতুন সাইট; ব্যাকলিংক থাকার কথা নয়, যাচাই করা হয়নি।
- **Rich Results Test যাচাই** — JSON-LD সোর্স পার্স করে বৈধ পাওয়া গেছে; Google-এর টেস্ট টুলে চালানো হয়নি।

---

## ৭. সতর্কতা — যা করবেন না

- র‍্যাংকিংয়ের গ্যারান্টি দেওয়া যাবে না — কাউকে (ক্লায়েন্ট/পার্টনার) "এত দিনে এত নম্বরে আসবে" বলা যাবে না।
- AI-এর জন্য আলাদা কনটেন্ট বানানো যাবে না (Google-এর scaled content abuse নীতি); একই কনটেন্ট মানুষ ও AI — দুজনের জন্য।
- কীওয়ার্ড ঠাসা যাবে না — AI-ভিজিবিলিটি গবেষণায় keyword stuffing −৮% ক্ষতি করে।
- ভুয়া সাইটেশন/অ্যাওয়ার্ড/রিভিউ বানানো যাবে না; `hello@preservedesk.com` বাস্তব না হওয়া পর্যন্ত কোথাও "আমাদের ইমেইল" হিসেবে প্রচার করা যাবে না।
- ফ্রি `vercel.app` সাবডোমেইনেই র‍্যাংক করা সম্ভব, তবে ভবিষ্যতে কাস্টম ডোমেইন (preservedesk.com — Boss-এর সিদ্ধান্তে স্থগিত) ব্র্যান্ড ও E-E-A-T-এর জন্য শক্তিশালী হবে; ডোমেইন কেনার সিদ্ধান্ত SEO-র কারণে একা নেওয়া যাবে না।

---

## ৮. বাস্তবায়নের প্রস্তাবিত ক্রম

1. **এখনই (কোড ছাড়া):** F-01 — GSC/Bing সাবমিট (Boss-এর অ্যাকাউন্ট লাগবে)।
2. **প্রথম ব্যাচ (১ দিন):** F-02, F-03, F-05, F-08, F-11, F-13, F-14, F-15 — সব কপি/স্কিমা/সাইটম্যাপ কাজ; ডেপ্লয় + লাইভ যাচাই।
3. **দ্বিতীয় ব্যাচ:** F-06, F-07 (নতুন ফাইল), F-09 (OG ছবি), F-10 (ছবি অপটিমাইজ) — ডেপ্লয় + লাইভ যাচাই।
4. **ব্লকড/অপেক্ষায়:** F-04-এর logo অংশ (লোগো তৈরি হলে), F-12 (ডোমেইন/ইমেইল সেটআপ হলে)।
5. **ঐচ্ছিক:** F-16, F-17, F-18, F-19, F-20, F-21, F-22 — Boss-এর অনুমোদন অনুযায়ী।

**উৎস ফাইল:** অডিটের সব তথ্য `~/workspace/property-preservation/website/`-এর সোর্স ও লাইভ সাইট থেকে নেওয়া; কোনো সংখ্যা বানানো হয়নি।
