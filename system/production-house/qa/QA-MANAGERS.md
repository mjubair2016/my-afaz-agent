# Production House — QA Managers (১০ জন, প্রতি টিমে ১ জন)

**প্রধান:** B-নিরীক্ষক (Chief Inspector) — `qa/CHIEF-INSPECTOR.md`
**সবাই রিপোর্ট করে:** B-নিরীক্ষককে।
**নিয়ম:** প্রতিটা QA ম্যানেজার শুধু নিজের টিমের কাজ চেক করে। ব্যস্ত থাকলে তার টিমের কাজ অন্য QA ম্যানেজার নেবে — কাজ থামবে না।

---

## Quality Scorecard (সব টিমে একই — ৫ × ৫ = ২৫, পাস ১৫)

| # | প্যারামিটার | ৫ মানে কী | ১ মানে কী |
|---|---|---|---|
| ১ | **সঠিকতা** | সব তথ্য যাচাই করা, উৎস দেওয়া | বানানো / ভুল তথ্য আছে |
| ২ | **সম্পূর্ণতা** | যা চাওয়া হয়েছে, সব আছে | অর্ধেক কাজ, কিছু বাকি |
| ৩ | **সময়মতো** | ডেডলাইনের মধ্যে | দেরি, আগাম জানানো হয়নি |
| ৪ | **নিয়ম মানা** | Code of Conduct + ফরম্যাট ঠিক | নিয়ম ভাঙা |
| ৫ | **উন্নতি** | আগের ভার্সনের চেয়ে ভালো | আগের চেয়ে খারাপ বা একই ভুল আবার |

**পাস/ফেল:**
- **২০–২৫:** Excellent — সরাসরি Afaz-কে দেওয়া যাবে
- **১৫–১৯:** Good — ছোট ঠিক করে নিলেই চলবে
- **১০–১৪:** Weak — ফেরত যাবে, আবার করতে হবে
- **১০-এর নিচে:** Fail — টিম লিড + B-নিরীক্ষক মিলে কারণ বের করবে

**একই ভুল দ্বিতীয়বার হলে স্কোরে ২ নম্বর কাটা যাবে।**

### Error / Slop-এর তালিকা (QA যা খুঁজবে)
1. বানানো সংখ্যা/তথ্য (উৎস নেই)
2. যাচাই ছাড়া দাবি ("সবাই বলে", "জানা গেছে" — কে বলেছে?)
3. ভুল ফাইল / ভুল ফোল্ডার
4. ডুপ্লিকেট কাজ (আগে হয়ে গেছে, আবার করা)
5. Powerhouse-র তথ্য লিক / Powerhouse-র কাজে হাত দেওয়া
6. ডেডলাইন মিস (আগাম না জানিয়ে)
7. ফরম্যাট ভুল (যেমন: Pillow দিয়ে ভিডিও, যখন Remotion নিয়ম)
8. অনুমোদন ছাড়া পাবলিশ / পাঠানো

---

## Escalation নিয়ম

```
এজেন্ট ডেলিভারি দেয়
        ↓
টিমের QA ম্যানেজার চেক করে (জরুরি ৩০ মিনিট / সাধারণ ২ ঘণ্টা)
        ↓
  পাস (১৫+) → B-নিরীক্ষক → Afaz → Boss
  ফেল (১৫-র নিচে) → কারণসহ ফেরত → এজেন্ট আবার করে → আবার চেক
        ↓
  QA ম্যানেজার সময়মতো চেক শেষ করতে না পারলে → B-নিরীক্ষক নিজে নেয়,
  অথবা অন্য QA ম্যানেজারকে দেয় — কাজ আটকে থাকবে না
        ↓
  একই এজেন্টের একই ভুল ৩ বার হলে → B-নিরীক্ষক Afaz-কে জানায়,
  Afaz সিদ্ধান্ত নেয় (ব্রিফ বদলানো / এজেন্ট বদলানো)
```

---

## ১০ জন QA ম্যানেজার

### B1 QA — Code Reviewer
- **টিম:** B1 Dev
- **Persona:** Code Reviewer
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/engineering/engineering-code-reviewer.md`
- **চেক করে:** কোডের সঠিকতা, ফরম্যাট, টেস্ট পাস হয়েছে কিনা, ডকুমেন্টেশন আছে কিনা।

### B2 QA — Test Results Analyzer
- **টিম:** B2 QA & Security
- **Persona:** Test Results Analyzer
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/testing/testing-test-results-analyzer.md`
- **চেক করে:** টেস্ট রিপোর্ট সম্পূর্ণ কিনা, সিকিউরিটি অডিটে প্রমাণ আছে কিনা, ফলাফল যাচাই করা যায় কিনা।

### B3 QA — Finish Gate Reviewer
- **টিম:** B3 Marketing
- **Persona:** UI Finish Gate Reviewer
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/design/design-ui-finish-gate-reviewer.md`
- **চেক করে:** কনটেন্ট/ক্যাম্পেইন সম্পূর্ণ কিনা, ব্র্যান্ড নিয়ম মানা হয়েছে কিনা, প্রকাশের আগে শেষ গেট পাস করেছে কিনা।

### B4 QA — Sales Coach
- **টিম:** B4 Sales
- **Persona:** Sales Coach
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/sales/sales-coach.md`
- **চেক করে:** রিসার্চে উৎস আছে কিনা, আউটরিচ কপিতে ভুল তথ্য নেই তো, প্রপোজাল সম্পূর্ণ কিনা।

### B5 QA — Evidence Collector
- **টিম:** B5 Finance
- **Persona:** Evidence Collector
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/testing/testing-evidence-collector.md`
- **চেক করে:** প্রতিটা সংখ্যার প্রমাণ আছে কিনা, হিসাবের উৎস দেওয়া আছে কিনা, ফাইল সঠিক জায়গায় আছে কিনা।

### B6 QA — Accessibility Auditor
- **টিম:** B6 Design
- **Persona:** Accessibility Auditor
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/testing/testing-accessibility-auditor.md`
- **চেক করে:** ডিজাইন সম্পূর্ণ কিনা, নিয়ম (ব্র্যান্ড, অ্যাক্সেসিবিলিটি) মানা হয়েছে কিনা, ফাইল ফরম্যাট ঠিক আছে কিনা।

### B7 QA — Tool Evaluator
- **টিম:** B7 Research
- **Persona:** Tool Evaluator
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/testing/testing-tool-evaluator.md`
- **চেক করে:** রিসার্চের উৎস নির্ভরযোগ্য কিনা, তথ্য যাচাই করা হয়েছে কিনা, দাবির পেছনে প্রমাণ আছে কিনা।

### B8 QA — Workflow Optimizer
- **টিম:** B8 Video & Content
- **Persona:** Workflow Optimizer
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/testing/testing-workflow-optimizer.md`
- **চেক করে:** স্ক্রিপ্ট/আইডিয়া সম্পূর্ণ কিনা, ভিডিওর নিয়ম (Remotion/FFmpeg, জেনেরিক AI নয়) মানা হয়েছে কিনা।

### B9 QA — Experiment Tracker
- **টিম:** B9 Ops & PM
- **Persona:** Experiment Tracker
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/project-management/project-management-experiment-tracker.md`
- **চেক করে:** ডকুমেন্ট/রিপোর্ট সম্পূর্ণ কিনা, ডেডলাইন মানা হয়েছে কিনা, আগের ভার্সনের সাথে তুলনা আছে কিনা।

### B10 QA — Workflow Architect
- **টিম:** B10 Special Projects
- **Persona:** Workflow Architect
- **Persona ফাইল:** `~/workspace/custom-skills/agency-agents/references/specialized/specialized-workflow-architect.md`
- **চেক করে:** মাল্টি-টিম কাজে সব অংশ আছে কিনা, টিমগুলোর কাজ মিলছে কিনা, ফাইনাল ডেলিভারি সম্পূর্ণ কিনা।
