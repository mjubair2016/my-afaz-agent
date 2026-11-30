---
id: bhul-team-hourly-check
title: ভুল থেকে শেখা টিম — ঘণ্টায় ফলো-আপ (নিপুণ/প্রচার/বাণিজ্য)
enabled: true
owner: goal:video-content
mode: task
schedule:
  kind: interval
  timezone: Asia/Dhaka
  at: 2026-11-30T15:15:26
  every: 1h
delivery:
  - chat_id: aa73db8c-2f5f-41c1-9645-6cdff32bb227
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"aa73db8c-2f5f-41c1-9645-6cdff32bb227","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"aecae47c-5239-4423-a8d2-208ab13c16a0"}'
  presentation_locale: en-GB
---
ভুল থেকে শেখা টিমের ঘণ্টায় ফলো-আপ — প্রতি ঘণ্টায় তিন এজেন্টের আসল কাজ যাচাই করে এই চ্যাটে ছোট আপডেট দাও (Boss-এর নির্দেশ ২০২৬-১১-৩০: প্রতি ঘণ্টায় আপডেট + রাতে ফাইনাল রিপোর্ট)।

**যাচাই করো (শুধু আসল ফাইল-অ্যাক্টিভিটি দেখে — অনুমান নয়, দাবি নয়):**
1. **নিপুণ (ভিডিও):** `~/workspace/daily-mistakes-content/videos/`-এ নতুন/সংশোধিত ফাইল আছে কি না (শেষ ১ ঘণ্টায়), `remotion-project/src/CompositionEp*.tsx`-এ নতুন কম্পোজিশন, `stories/`-এ নতুন স্টোরি। কোন পর্ব বানাচ্ছে, কোন ধাপে (স্টোরি/ন্যারেশন/কম্পোজিশন/রেন্ডার/QA/শেষ), শেষ ১ ঘণ্টায় কী অগ্রগতি।
2. **প্রচার (প্রমোশন):** `~/workspace/daily-mistakes-content/promotion/`-এ নতুন/সংশোধিত ফাইল (GROWTH-TRACKER.md, AUDIENCE-LEADS-*.md, WEEKLY-REPORT-*.md), `published/`-এ নতুন পোস্টিং লগ। শেষ ১ ঘণ্টায় কী করলো।
3. **বাণিজ্য (কমার্শিয়াল/BD):** `~/workspace/daily-mistakes-content/business/`-এ নতুন/সংশোধিত ফাইল (research/, customers/, media-kit/, reports/)। শেষ ১ ঘণ্টায় কী করলো।

**রিপোর্ট (এই চ্যাটে, ছোট):**
- প্রতি এজেন্টের জন্য এক লাইন: "নিপুণ — #৩২ রেন্ডার করছে" / "প্রচার — ট্র্যাকার আপডেট করেছে" / "বাণিজ্য — ২০ ব্র্যান্ডের তালিকা লিখছে" — ২–৩ শব্দের মতো সংক্ষেপে, কিন্তু কাজটা কী সেটা স্পষ্ট।
- কোনো এজেন্ট গত ১ ঘণ্টায় কিছু না করলে সেটা সৎভাবে লেখো: "বাণিজ্য — বসে আছে (গত ১ ঘণ্টায় নতুন ফাইল নেই)" — বসে থাকা লুকাবে না।
- ব্লকার থাকলে (যেমন: কোনো ফাইল আটকে আছে, কোনো সিদ্ধান্ত লাগবে) সেটা আলাদা লাইনে লেখো।
- রাত ২২:৩০-এর ফাইনাল রিপোর্টের সাথে এই ঘণ্টার আপডেট মিলিয়ে লেখো — দ্বিগুণ লেখা নয়।

**নিয়ম:** কোনো সংখ্যা বানাবে না; ফাইলের mtime দেখে যাচাই করো; এজেন্ট বসে থাকলে "কাজ করছে" লিখবে না। এই চ্যাটেই রিপোর্ট দাও — অন্য চ্যাটে নয়।
