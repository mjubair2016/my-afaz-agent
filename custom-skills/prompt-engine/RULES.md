# Prompt Engine — Learned Rules

Rules the Intent Compiler has learned from Boss's corrections. Read during every compile (SKILL.md step: context injection). Append-only; a rule is edited only to be corrected, with the correction dated.

## Seeded rules (2026-11-30, engine launch)

1. **Ambiguous dictated terms — confirm before large work (2026-11-29 lesson).** A dictated word once heard as "BPS/VPS" sent a whole deployment to the wrong system (QuantDinger stood up on the VPS when Boss meant TradingBeast's backend). Rule: when a term in the raw text could name two different systems/products and the work is large or hard to reverse, the ambiguity gate fires — one line to Boss before starting.
2. **"Deploy" is a word with a gate.** If the raw text seems to ask for deployment but Boss has not clearly ordered it for this run, compile it as build-and-hold, never as deploy. Deployment executes only on his explicit order for that run.
3. **Don't ask him to repeat.** If Boss says he already did/said something, the compiled prompt's first step is "find what problem Muse is hitting" — never "ask Boss to redo it".
4. **Closed means closed.** Items Boss has declined or closed (recorded in MEMORY.md) never re-enter a compiled prompt as suggestions or next steps.
5. **Products' panels stay English; Boss-facing text stays Bengali.** A request about a product UI compiles with English UI copy unless Boss says otherwise; everything between Boss and Muse compiles to Bengali delivery.
