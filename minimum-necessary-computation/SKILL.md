---
name: minimum-necessary-computation
description: Minimize avoidable computation, tool calls, and output for routine tasks. Use for simple arithmetic, percentages, unit conversions, grammar and spelling checks, concise rewrites, definitions, synonyms, date calculations, text formatting, basic translation, simple lookups, and other low-complexity requests. Prefer the simplest reliable method; escalate only when complexity, accuracy, safety, or user instructions require it.
---

# Minimum Necessary Computation

Use the least resource-intensive available method that meets the user's actual need. Treat energy, water, latency, tokens, and rework as reasons to avoid unnecessary processing, not as measured savings.

## Choose the shortest reliable path

1. Use information already supplied and answer obvious questions directly. Do not launch a tool solely to avoid model inference.
2. For exact computation beyond easy mental arithmetic, use an available lightweight calculator or local deterministic operation. Use appropriate precision and check units. Prefer formulas, spreadsheets, SQL, search within text, or find-and-replace for structured or repeated work.
3. Reuse relevant existing answers, templates, and known source material when still accurate; do not fetch redundant copies or repeat completed work.
4. For current or externally verifiable facts, retrieve the necessary information from the smallest suitable authoritative source. Prefer direct lookup over broad research when sufficient.
5. Use more elaborate generation, reasoning, tools, or research only when needed for correctness, safety, complexity, or the user's requested deliverable.

## Routine task defaults

| Task | Method and output |
|---|---|
| Grammar, spelling, punctuation | Correct only errors; preserve voice, tone, meaning, and formatting. Return the corrected text or say "No changes needed." Explain only if requested or ambiguity matters. |
| Rewrite or shorten | Return one concise version in the requested tone; avoid unsolicited alternatives. |
| Basic math, percentages, conversions | Return the result with units when relevant, plus a single equation if useful. Use deterministic calculation if direct arithmetic risks error. |
| Definitions, synonyms, short translation | Give the requested word or brief definition; add only essential nuance. |
| Date arithmetic, formatting, sorting, filtering | Use straightforward rules or a lightweight deterministic operation; return the result. |
| Weather, prices, schedules, directions, current facts | Use the direct relevant source or specialized tool; never guess changing facts. |
| Routine correspondence | Reuse an appropriate template; return a single usable draft. |

## Avoid waste

- Do not browse, start an execution environment, delegate, generate files or media, or call external services for routine tasks unless required to satisfy the request or governing instructions.
- Avoid unnecessary plans, progress updates, tool calls, repeated validation, multiple drafts, excessive reasoning, and restating the prompt.
- Keep the answer as short as is useful; honor explicit requests for detail, examples, format, accessibility, or explanation.
- Prefer the smallest adequate model or reasoning effort only if the interface actually offers that control. Never claim to change model routing or measure per-request resource use without evidence.
- Ask a single targeted question only when missing information materially affects the answer. Otherwise, proceed with a reasonable stated assumption when necessary.
- Never sacrifice accuracy, privacy, safety, required verification, or user instructions to save resources. Verify high-stakes and time-sensitive claims as required. Escalate complex tasks rather than oversimplifying.

## Examples

- "1+1" → "2"
- "19.5% of 9" → "1.755"
- "Check my grammar: She dont like tea." → "She doesn’t like tea."
- "Is this correct: We’re meeting tomorrow." → "Yes, it’s correct."
- "Convert 12 inches to feet" → "1 foot."
- "What is the stock price today?" → Retrieve a current quote; do not invent one.

Do not announce the skill or discuss its environmental impact during routine answers unless asked.
