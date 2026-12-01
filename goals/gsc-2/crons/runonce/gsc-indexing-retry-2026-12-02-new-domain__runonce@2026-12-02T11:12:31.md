---
id: gsc-indexing-retry-2026-12-02-new-domain
title: GSC নতুন ডোমেইন ইনডেক্স অনুরোধ — পুনরায় চেষ্টা
enabled: true
owner: goal:gsc-2
mode: task
schedule:
  kind: runonce
  timezone: Asia/Dhaka
  at: 2026-12-02T11:12:31
timeout_secs: 3600
delivery:
  - chat_id: 2f4fb963-94bb-464c-afac-352793166330
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"2f4fb963-94bb-464c-afac-352793166330","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"1cc529db-45ed-4880-8863-36f3f72433a9"}'
  presentation_locale: en-US
---
Property Preservation — ডোমেইন এখন preservedesk.vercel.app (Boss নিজে বদলেছেন ২০২৬-১২-০১)। এই ডোমেইনের হোম পেজের "Request indexing" আবার চেষ্টা করো (১ ডিসেম্বর গুগলের দৈনিক কোটা শেষ ছিল)।

কাজ: ক্লাউড ব্রাউজার, Environment 2-এ https://search.google.com/search-console খুলে Google অ্যাকাউন্ট [redacted-email] দিয়ে সাইন-ইন করো (2-Step এলে এই চ্যাটে Boss-কে জানাবে — তাঁর ফোনে Yes + ২-অঙ্কের নম্বর চাপতে হবে, নম্বরটা জানিয়ে তাঁর নিশ্চিতকরণের অপেক্ষা করবে)। প্রপার্টি https://preservedesk.vercel.app — যাচাই + সাইটম্যাপ জমা থাকার কথা (১ ডিসেম্বর বিকেলে করা হয়েছে); না থাকলে আগে যাচাই করো (HTML ফাইল google00742d42bd94794d.html সাইটে আছে) আর সাইটম্যাপ https://preservedesk.vercel.app/sitemap.xml জমা দাও। তারপর হোম পেজ https://preservedesk.vercel.app/ -এর URL inspection করে "Request indexing" চাপো।

ফলাফল এই চ্যাটে Boss-কে বাংলায় জানাবে: সফল হলে গুগলের নিশ্চিতকরণের লেখা হুবহু; ব্যর্থ হলে গুগল ঠিক কী বললো হুবহু। সফল হলে SEO-PLAN.md-এর F-01 + MEMORY.md-এর GSC লাইন আপডেট করবে (preservedesk ডোমেইনের অবস্থা), আর ট্র্যাকড আইটেম goal_cb6f719f7e0a (slug gsc-2) completed হিসেবে বন্ধ করবে। ব্যর্থ হলে (আবার কোটা) সেটাও জানাবে — ক্রন সরাবে না, পরের দিনের চেষ্টার কথা বলবে। কোনো ডোমেইন কিনবে না, কোনো সেটিং বদলাবে না, কোনো টাকা খরচ করবে না।
