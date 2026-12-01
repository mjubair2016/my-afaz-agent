# Agentic OS — Planning (Boss's request, 2026-11-29 12:30)

Reference image: AI Agent Dashboard UI Inspiration (purple/violet premium SaaS,
dark navy sidebar, white cards, real-time activity, agent performance charts).
Boss's words: one place to look up EVERYTHING — every agent, every project,
every update — refreshed every 10–20 minutes, desktop web + mobile app interface,
motion graphics + 3D, professional, simple, minimalistic, stunning. Maintained for
life, in a Space, via snapshots. Later decisions later; for now it lives in the Space.

## 1. What it covers (A to Z)
- **Afaz** (CEO / Head of Development / Boss's Xerox copy) + **all co-agents**:
  Aslam (Radiant buyer hunting), Apu (ICP research), Aranya (social growth),
  Munim (trading agent), Ustad (trading tutor), Anwesha (trading research),
  Nipun (video editor), Branding (social media marketing).
- **All projects/chats:** Radiant Sourcing, ICP, Social Media Marketing/Branding,
  ভুল থেকে শেখা (video content), Trading (Gold + Bitcoin), Solixoo, Agentic OS,
  Second Brain, Rosui Ghor, Idea Box.
- **Per agent:** what it is doing NOW, what it did last, next scheduled work,
  progress %, last verified activity time, files it produced.
- **Per project:** last work done, current status, next step, progress, key numbers
  (e.g. Radiant buyer list rows, ICP proposals, videos published).
- **Team structure:** Afaz as the company — org-chart view of who reports to whom,
  which agent serves which project, how the company is regulated/maintained.

## 2. Pages (each planned so Boss understands at one glance)
1. **Overview (dashboard):** active agents (status dot + tasks + success rate),
   workflow overview (progress bars), task queue (priority), agent performance
   chart (this week), system status (uptime), realtime activity feed.
2. **Agents:** card per agent — role, project, status (Online/Busy/Idle),
   current task, last activity, today's output count, success rate.
3. **Agent Workspace (one per agent):** that agent's own page — its standing
   instructions, today's tasks, files it produced (with links), its schedule,
   its recent activity, its next step.
4. **Projects:** card per project — status, last work done (with time), next step,
   key numbers, link to its folder/chat.
5. **Activity:** live feed — every verified action, newest first, with time
   and which agent/project.
6. **Insights:** this week's numbers — tasks completed, success rate, response
   time, most active agent, top workflow, tips.
7. **Team (org chart):** Boss at top → Afaz → co-agents grouped by project.
   Visual company structure + how it is regulated (rules: no cross-chat,
   approvals, safety rules).

## 3. Data — only real, verified facts
- Sources: ~/workspace/co-agent-status/index.html (existing board),
  ~/workspace/trading/ (research, lessons, agent-training),
  ~/workspace/radiant-sourcing/ (BUYER-LIST.csv, batches),
  ~/workspace/icp/ (proposals), ~/workspace/social-media-marketing/ (drafts),
  ~/workspace/daily-mistakes-content/ (videos), ~/workspace/idea-box/ (ideas),
  cron run history (last verified activity per agent).
- Rule: a status is shown only if a file or a cron run proves it; otherwise
  "no verified activity" — never invented numbers.

## 4. Refresh — every 15 minutes
- Snapshot cron (every 15 min): rebuilds a single snapshot JSON
  (~/workspace/agentic-os/snapshot.json) from the real files + cron statuses.
- The Space reads the snapshot and re-renders. No manual update needed.
- If a snapshot fails, the Space keeps the last good one and shows its time.

## 5. Design (from the reference image)
- Palette: violet/indigo gradient background, dark navy sidebar (#0F1B33-ish),
  white cards, soft shadows, purple accent (#6C5CE7 / #7C5CFF), green "online"
  dots, amber "busy", grey "idle".
- Typography: clean sans, big numbers, one-glance hierarchy.
- Motion: smooth card transitions, animated progress bars, live pulse dots,
  subtle 3D depth (layered cards, soft gradients) — premium, not noisy.
- Responsive: desktop = sidebar + grid dashboard; mobile = bottom-nav app
  interface, cards stacked, same data.
- Language: Bengali labels + English terms where Boss uses them (agent names,
  project names stay as he knows them).

## 6. Build phases (no asking between phases)
- **Phase 1 — Plan (this file) + Space v1:** Overview + Agents + Projects,
  real data from today's files, 15-min snapshot cron, desktop + mobile.
- **Phase 2 — Per-agent workspaces + Activity feed + Insights.**
- **Phase 3 — Team org-chart + lifetime maintenance routine** (daily
  23:30 board refresh stays; snapshot cron keeps it live all day).
- Maintenance: Afaz owns it for life — snapshot cron + daily verification
  that the numbers match the real files.

## 7. What is NOT in v1
- No trading, no posting, no messaging from the dashboard — it is a
  look-up / monitoring system only. Actions stay in each project's chat.
- No invented success rates — where a real number does not exist yet,
  the card says so plainly.
