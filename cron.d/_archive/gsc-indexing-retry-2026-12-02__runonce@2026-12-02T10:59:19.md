---
id: gsc-indexing-retry-2026-12-02
title: GSC হোম ইনডেক্স অনুরোধ — ২ ডিসেম্বর সকাল ~১০টা
enabled: true
owner: goal:gsc
mode: task
schedule:
  kind: runonce
  timezone: Asia/Dhaka
  at: 2026-12-02T10:59:19
timeout_secs: 3600
delivery:
  - chat_id: 2f4fb963-94bb-464c-afac-352793166330
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"2f4fb963-94bb-464c-afac-352793166330","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"1cc529db-45ed-4880-8863-36f3f72433a9"}'
  presentation_locale: en-US
---
Property Preservation চ্যাটের কাজ — Google Search Console-এ PreserveDesk সাইটের হোম পেজের পুনরায়-ক্রল "Request indexing" আবার চেষ্টা করো।

প্রসঙ্গ: সাইট https://property-preservation-bpo.vercel.app — মালিকানা যাচাই DONE (Boss, Md Jubair, [redacted-email], ভেরিফায়েড মালিক), সাইটম্যাপ সাবমিট DONE (১০ URL), হোম পেজ ইতিমধ্যে ইনডেক্সড ("URL is on Google")। ১ ডিসেম্বর "Request indexing" চাপতে গিয়ে গুগল বলেছে দৈনিক কোটা শেষ ("Quota Exceeded — please try submitting this again tomorrow")। আজ ২ ডিসেম্বর — কোটা নতুন করে পাওয়া উচিত।

কাজ:
১. ব্রাউজার টাস্কে (cloud, Environment 2) search.google.com/search-console খুলে [redacted-email] দিয়ে সাইন-ইন করো। গুগল 2-Step Verification চাইলে এই চ্যাটে Boss-কে জানাবে — ফোনে Yes + যে নম্বর দেখাবে সেটা চাপতে বলবে; Boss অনুমোদন দিলে এগোবে।
২. https://property-preservation-bpo.vercel.app/ -এর URL inspection করে "Request indexing" চাপো।
৩. ফলাফল এই চ্যাটে (Property Preservation চ্যাট) Boss-কে বাংলায় জানাবে: অনুরোধ সফল হয়েছে কিনা, না হলে গুগল ঠিক কী বললো (হুবহু)।
৪. ফলাফল অনুযায়ী `~/workspace/property-preservation/SEO-PLAN.md`-এর F-01 অবস্থা আর `~/MEMORY.md`-এর GSC লাইন আপডেট করো। সফল হলে tracked item "GSC হোম ইনডেক্স অনুরোধ — পুনরায় চেষ্টা" (goal_2b265c7037e6) completed করো।

ডোমেইন কিনবে না, কোনো সেটিং বদলাবে না, কোনো টাকা খরচ করবে না।
