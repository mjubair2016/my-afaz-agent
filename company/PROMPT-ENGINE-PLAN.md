# PROMPT ENGINE — Plan (Boss's request, 2026-11-30 ~16:38 +06)

## 1. ধারণা (Concept)

Boss-এর raw text (বাংলা/English মিশ্রণ, dictation, অগোছালো চিন্তা) আর Muse-এর execution-এর মাঝখানে একটা **internal engine** বসবে। Engine-এর কাজ: raw text-কে Muse-এর জন্য **best possible prompt**-এ রূপান্তর করা — তারপর Muse এমনভাবে execute করবে, যেন Boss নিজেই সেই polished prompt-টা দিয়েছিলেন।

**উদ্দেশ্য (Boss-এর নিজের ভাষ্যে, 2026-11-30 ~16:42 +06):** Boss-এর text-এ অনেক কিছু নাও থাকতে পারে, অগোছালো থাকতে পারে — সেটাই স্বাভাবিক। Muse-এর বোঝার নিজস্ব একটা ধরন আছে; prompting-টা হতে হবে **সেই format-এ যেভাবে Muse সবচেয়ে ভালো বোঝে** — যাতে understanding-টা best হয়, অথচ অর্থ থাকে হুবহু Boss-এর।

**Scope — GLOBAL (Boss-এর নির্দেশ, 2026-11-30 ~16:42 +06):** engine চলবে **সব চ্যাটে** — main chat, এখনকার সব side chat, আর ভবিষ্যতে তৈরি হওয়া প্রতিটা নতুন চ্যাটে। বাস্তবায়ন: নির্দেশটা shared standing files-এর (AGENTS.md) একদম উপরে বসানো — যেখান থেকে "Boss" বলে ডাকার নিয়মের মতোই সব চ্যাট এটা পায়। Phase 1-এর main-chat-only সীমা এই নির্দেশে উঠে গেল।

নাম (প্রস্তাবিত): **Intent Compiler** — কারণ এটা ঠিক compiler-এর মতো কাজ করে: মানুষের ভাষা → machine-optimal নির্দেশনা।

## 2. Pipeline — ৬ ধাপ

| ধাপ | নাম | কী হয় |
|---|---|---|
| 1 | **Capture** | Boss-এর raw text যেভাবে এলো, সেভাবেই নেওয়া হয় — কোনো edit না। |
| 2 | **Parse** | Intent বের করা হয়: আসল outcome কী, কোন product/chat-এর কাজ, deliverable কী, deadline/constraint আছে কিনা, কোন অংশটা ambiguous। Dictation-এর ভুল শব্দ (যেমন "BPS" → VPS বিভ্রান্তি) এই ধাপে ধরা পড়ে। |
| 3 | **Context Injection** | Standing context যোগ হয়: MEMORY.md, standing rules (Boss address, no cross-chat, deploy-gate), সংশ্লিষ্ট goal/charter, আগের সিদ্ধান্ত। Raw text-এ যা বলা হয়নি কিন্তু Boss আগেই ঠিক করে রেখেছেন — সেগুলো prompt-এ ঢোকে। |
| 4 | **Compile** | Structured internal prompt তৈরি: **Goal / Context / Acceptance criteria / Constraints / Deliverable format / Verification steps** (EVALUATION.md-র ৫ layer অনুযায়ী)। এটাই সেই prompt যেটা দিয়ে কাজ execute হয় — subagent brief-ও এখান থেকেই জন্ম নেয়। **Format v2 (Boss অনুমোদিত, 2026-11-30 ~16:51 +06):** CEO-র self-research-এর পর আরও ৪টা slot যোগ হয়েছে — **Reference/উদাহরণ** (concrete নমুনা), **Output skeleton** (deliverable-এর ভেতরের কাঠামো), **Priority** (শর্তের টানাপোড়েনের স্পষ্ট নিষ্পত্তি), **Certain vs Assumed** (নিশ্চিত বনাম অনুমান আলাদা চিহ্নিত)। |
| 5 | **Ambiguity Gate** | Ambiguity যদি কাজের ফল বদলে দেয় (QuantDinger lesson) → execution-এর আগে **এক লাইনে** Boss-কে জিজ্ঞেস। ছোট/পরিষ্কার কাজে কোনো প্রশ্ন না — সরাসরি execute। |
| 6 | **Execute + Show** | Muse compiled prompt অনুযায়ী কাজ করে। বড় কাজে শুরুতেই **এক-দুই লাইনে** জানায়: "আমি এভাবে বুঝলাম: …" — Boss চাইলে সেখানেই ঠিক করে দিতে পারেন। |

## 3. Fidelity Rules (ইঞ্জিনের আইন)

1. **Engine অর্থ বদলাতে পারে না** — শুধু structure, স্পষ্টতা আর context যোগ করতে পারে। Boss যা বলেননি, তা prompt-এ ঢুকবে না।
2. **Owner input কখনো invent না** — credential, price, signature, business decision অনুপস্থিত থাকলে সেটা prompt-এ "MISSING: owner input" হিসেবে চিহ্নিত হয়, বানানো হয় না।
3. **Standing rules অটুট** — compiled prompt কখনো standing rule (deploy-gate, no cross-chat, Tier-3 gate) ভাঙতে পারে না; conflict হলে rule জেতে, engine না।
4. **Compiled prompt সবসময় দেখানো যায়** — Boss "তুমি কী বুঝলে?" বললেই পুরো compiled prompt হাজির। লুকানো কিছু নেই।

## 4. Learning Loop

- Boss যখন interpretation ঠিক করে দেন → correction-টা engine-এর rule-এ যোগ হয় (যেমন আজকের "BPS/VPS" lesson চিরতরে শেখা)।
- প্রতিটা বড় কাজের compiled prompt log থাকে (`prompt-engine/log/`) — কোন raw text থেকে কী prompt হলো, Boss চাইলে audit করতে পারেন।
- ভুল interpretation-এর pattern জমলে engine নিজের template আপডেট করে (CEO review-এর মাধ্যমে)।

## 5. Template Library (কাজের ধরন অনুযায়ী)

প্রতিটা কাজের ধরনের নিজস্ব compile template থাকবে:
- **Build** (code/product) → charter + acceptance criteria + verify steps
- **Video** → toolchain binding + reference check (video team-এর system-এর মতো)
- **Research** → প্রশ্ন + গভীরতা + source মান
- **Trading** → desk rules + risk gate (কোনো rule change engine করতে পারে না — Tier-3)
- **Writing/Doc** → audience + ভাষা + format
- **Ops/Deploy** → guardrails + pre-flight checklist

## 6. Rollout

- **Phase 1 (তাৎক্ষণিক):** protocol + custom skill `prompt-engine` — main chat-এ চালু। প্রতিটা বড় নির্দেশ compile হয়ে execute হয়; ছোট কাজে silent।
- **Phase 2:** template library + correction log + শেখা rules-এর file (`prompt-engine/RULES.md`)।
- **Phase 3:** সব subagent brief এই engine দিয়ে যায় (ORCHESTRATION Stage-4 brief-এর সঙ্গে merge) — অর্থাৎ Boss-এর এক লাইন থেকে পুরো team পর্যন্ত একই compiled prompt প্রবাহিত হয়। অন্য chat-এ সম্প্রসারণ শুধু Boss-এর আলাদা নির্দেশে (no cross-chat rule অটুট)।

## 7. Boss-এর সিদ্ধান্ত (২টা)

1. **Compiled prompt কখন দেখাবো?** — (ক) প্রতিটা বড় কাজের শুরুতে ১–২ লাইনের সারাংশ [সুপারিশ], (খ) শুধু Boss চাইলে, (গ) প্রতিবার পুরোটা।
2. **Ambiguity gate-এর কড়াকড়ি?** — (ক) ফল বদলানোর মতো ambiguity হলেই এক লাইনে জিজ্ঞেস [সুপারিশ], (খ) কখনো জিজ্ঞেস না — best guess-এ execute, (গ) সব বড় কাজেই আগে confirm।

## 8. এই plan-টাই প্রথম উদাহরণ

Boss-এর আজকের raw message → compiled prompt:

> "Design a plan for an internal Prompt Engine: a layer that takes the Owner's raw, unstructured text (often dictated Bengali), compiles it into the best possible structured prompt (goal, context from memory + standing rules, acceptance criteria, constraints, verification), passes it through an ambiguity gate, and then executes exactly as if the Owner had given that prompt. Include: pipeline, fidelity rules (never invent owner inputs, never override standing rules), a learning loop from Owner corrections, per-task-type templates, a phased rollout, and the Owner decisions needed. Deliverable: the plan itself, in Bengali, saved as a file."

সেই compiled prompt-এর ফলই এই document।
