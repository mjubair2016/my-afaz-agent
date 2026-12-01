# Agentic OS — Plan v2 (Boss's request, 2026-11-29 12:43)

v1 is live (Space "Agentic OS", 6 views, 15-min snapshot refresh).
Boss's v2 asks:
1. **Work Timeline page** — one separate page: every task Boss gave, in order.
   Each entry: what the task was, which chat/project it came from, who was
   assigned, what was done, when it was received back (delivered), status.
2. **More informative + more simple** — advanced tracking, one-glance reading.
3. **3D avatars for every agent** — not flat pictures; 3D avatars everywhere,
   3D feel in projects too, visually stunning tracking.
4. **Font/text simplified** — cleaner, simpler typography.

## 1. Work Timeline (new page)
- **One entry per task**, newest first, with: time given (Asia/Dhaka), task
  (one line), source chat/project, assigned to (agent avatar + name), what was
  done (one line + file/link), received-back time, status (Done / Working /
  Waiting on Boss).
- **Filters:** by agent, by project, by status, by date. Search box.
- **Source of truth:** workspace files + cron run history + chat deliveries —
  only tasks with evidence (a file, a delivered message, a run) appear;
  nothing invented. "Received back" = the time the result actually reached
  Boss in chat.
- **Today's strip:** at the top, "Today so far" — tasks given today, done
  today, still working.

## 2. More informative, more simple (advanced tracking)
- **One-glance rules:** every card answers in 3 seconds — status colour,
  one number, one line. Details hide behind a tap.
- **Health signals:** per agent — last verified activity (time), streak
  (days active), today's output count, next scheduled run (countdown).
- **Project pulse:** per project — last work (time + what), next step, one
  progress bar, one "needs Boss" flag when a decision is waiting.
- **Smart grouping:** timeline + activity merge into one "What happened"
  stream; Overview keeps only the 5 most important things.
- **Simpler text:** short Bengali labels, big readable numbers, no jargon.
  Font: clean, rounded, highly legible (system-ui / Inter-style), larger
  sizes for numbers, muted grey for secondary text.

## 3. 3D avatars (every agent + Afaz)
- One 3D-style avatar per person: **Afaz** (CEO), **Aslam, Apu, Aranya,
  Munim, Ustad, Anwesha, Nipun, Branding** — distinct look per role
  (e.g. Munim with ledger/books, Ustad with teacher's calm, Anwesha with
  telescope/search, Nipun with camera/film, Aslam with map/leads).
- Used everywhere: agent cards, workspaces, timeline entries, org chart,
  activity feed — same avatar, same identity, everywhere.
- 3D feel across the system: layered cards, soft depth, gradient orbs,
  animated 3D-ish agent header on each workspace; project cards get a
  small 3D visual motif too.
- Avatars are generated once and stored in the Space; the 15-min refresh
  never regenerates them (only data refreshes).

## 4. Font / text simplification
- One font family across the whole system, clean + rounded.
- Headings short (2–4 words), body in simple Bengali, numbers big.
- Secondary info in smaller muted text; nothing in all-caps blocks.
- Bengali labels first, English terms only where Boss already uses them.

## 5. Build order (no asking between phases)
- **Phase 1 — Plan v2 (this file).**
- **Phase 2 — Space edit:** Work Timeline page + filters + 3D avatars +
  font simplification + health signals + project pulse.
- **Phase 3 — Verify:** check the timeline against real files (spot-check
  5 entries), check avatars render on desktop + mobile, re-audit.
- Maintenance stays the same: 15-min snapshot refresh, Afaz owns it for life.
