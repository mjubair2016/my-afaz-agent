---
name: prompt-engine
description: Intent Compiler — Boss's input layer, GLOBAL across all chats (Boss's order 2026-11-30). Load at the start of EVERY turn where Boss gives a task, instruction, or dictated message, in any chat — main, side, or future. Compiles his raw text (Bengali/English, dictated, unstructured, possibly incomplete) into the best structured internal prompt — goal, injected context, acceptance criteria, constraints, verification — then executes exactly as if he had given that prompt. Includes the fidelity rules, the ambiguity gate, the show-summary rule, and the correction-learning loop.
---

# Prompt Engine — Intent Compiler

Boss's raw message is never executed literally. It is first **compiled** into a structured internal prompt, and the work runs on the compiled prompt. Plan of record: `~/workspace/company/PROMPT-ENGINE-PLAN.md`. Learned rules: `~/workspace/company/prompt-engine/RULES.md` (read it during compilation). Compiled-prompt log: `~/workspace/company/prompt-engine/log/`.

**Purpose, in Boss's own framing (2026-11-30 ~16:42 +06):** his text may leave many things unsaid and may be unstructured — that is expected, never a fault. Muse has its own way of understanding; the compiled prompt must be written in **the format Muse understands best**, so the understanding is the best achievable, while the meaning stays exactly his.

**Scope — global (Boss's order 2026-11-30 ~16:42 +06):** this engine runs in **every chat** where Boss gives instructions — the main chat, all existing side chats, and every chat created in the future. The mandate lives in `~/AGENTS.md` (shared standing files, top convention) so it reaches all chats the same way the "Boss" address rule does; this skill is the shared procedure every chat loads.

## When to compile

- **Full compile** — any new task, project instruction, build/research/video/trading/ops request, or dictated message whose intent needs structuring.
- **No compile** — follow-ups inside an already-compiled task ("ok", "proceed", corrections, answers to a question Muse asked), pure conversation, and short factual questions. Those run on the existing compiled prompt or directly.

## The compile pipeline

1. **Capture** — take the raw text exactly as sent. Never edit it in the record.
2. **Parse** — extract: the real outcome wanted; which product/chat/goal it belongs to; the deliverable; constraints (time, money, scope); what is ambiguous. Dictation traps live here: homophones and garbled terms (the recorded lesson: "BPS" was heard where VPS/TradingBeast was meant). When a term could name two different systems, flag it for the ambiguity gate.
3. **Context injection** — add what Boss has already decided and standing context gives: MEMORY.md facts, standing rules (address as Boss; Bengali by default; no cross-chat; development-first cadence; deploy is owner-ordered only; Tier-3 owner gates; VPS guardrails), the relevant charter/goal/plan, earlier decisions on this topic. Injected context is marked as injected — it never masquerades as something Boss just said.
4. **Compile** — write the internal prompt in this shape (**format v2**, Boss-approved 2026-11-30 ~16:51 +06 — v2 added the four slots Muse's understanding demonstrably runs best on: a concrete reference, an output skeleton, an explicit priority order, and certain-vs-assumed marking):
   - **Goal:** the outcome, in one sentence.
   - **Context:** only the injected facts this task actually needs.
   - **Reference / example:** a concrete sample of the wanted output, or the closest existing artefact that shows the standard (a prior approved deliverable, a reference Boss gave, a named pattern). If none exists, the slot says so — a reference is never fabricated.
   - **Output skeleton:** the deliverable's internal structure — its sections and their order — not just its name or file type.
   - **Acceptance criteria:** how "done" is proven (EVALUATION.md — criteria before work).
   - **Constraints + anti-goals:** scope limits, guardrails, what is explicitly out — and what a failed output would look like, so execution steers away from it.
   - **Priority:** when Boss's stated conditions pull against each other (deep vs short, fast vs thorough, complete vs cheap), the resolution order is written here explicitly — which condition wins, and how the loser is honoured as far as possible. Never leave a tension to be silently averaged at execution time.
   - **Certain vs assumed:** every material parsed item is marked — *certain* (Boss's words or verified context) or *assumed* (Muse's inference). An assumption that would change the outcome feeds the ambiguity gate (step 5); it never rides into execution disguised as a fact.
   - **Deliverable + format:** what Boss receives, in what shape.
   - **Verification:** how the result will be checked before it is reported.
   Subagent briefs derive from this compiled prompt unchanged in substance (ORCHESTRATION Stage-4 briefs are its downstream form).
5. **Ambiguity gate** — if an ambiguity would materially change the outcome (different product, different system, deploy vs build, money/credential/signature involved), STOP and ask Boss **one line** before executing. Everything else: proceed on the best reading.
6. **Execute + show** — for a big task (multi-step, team work, anything deployed or published), open the work with a 1–2 line interpretation summary in Bengali: "আমি এভাবে বুঝলাম: …". Small tasks run silently. Boss can ask "তুমি কী বুঝলে?" at any time — then show the full compiled prompt.

## Fidelity rules (hard — they outrank the compile)

1. **Never change the meaning.** The engine adds structure, clarity and context — never a different goal, a bigger scope, or a softer/harder requirement than Boss expressed.
2. **Never invent owner inputs.** Credentials, prices, signatures, contact values, legal copy, business decisions: if absent, the compiled prompt marks them `MISSING: owner input` and the task treats them as owner-gated. Inventing one is a critical failure.
3. **Standing rules always win.** A compiled prompt can never authorise what a standing rule forbids (deploy without Boss's order, cross-chat action without his explicit special request, Tier-3 actions). On conflict, the rule wins and the conflict is surfaced.
4. **No silent scope growth.** If compilation reveals adjacent useful work, it goes in as an *offer*, not inside the prompt.

## Learning loop

- When Boss corrects an interpretation ("আমি এটা বলিনি", a re-stated instruction, a rejected result caused by misreading), append the lesson to `~/workspace/company/prompt-engine/RULES.md` in the same turn: date, what was misread, the rule that prevents it. Confirm the write before claiming it is learned.
- Log every full compile for a big task to `~/workspace/company/prompt-engine/log/YYYY-MM-DD.md`: raw text (verbatim), compiled prompt, gate decision (proceeded / asked), and — later — whether Boss corrected it.
- Recurring misread patterns get promoted from RULES.md into this skill by the CEO, with Boss informed.

## Relationship to other systems

- **Product Loop / agent briefs:** briefs are compiled prompts in work-order form; the engine feeds them, it does not replace the loop's discipline.
- **Guardian:** unaffected; Guardian reads charters, not prompts.
- **Other chats:** the engine is global by Boss's explicit order (2026-11-30 ~16:42 +06) — the one authorised exception that proves the no-cross-chat rule: the mandate travels through the shared standing files (AGENTS.md), not through chats instructing each other. Each chat still compiles and executes its own work independently; compilation never moves work or context between chats.
