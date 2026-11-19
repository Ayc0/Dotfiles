---
name: review-ayc0
description: Review a code diff/PR using Ayc0's personal, evidence-based code review standards. Use when reviewing a diff/PR and the user wants Ayc0's specific nits and philosophy applied (not generic best practices).
user-invocable: true
---

# Review — Ayc0's standards

Apply Ayc0's personal review standards to a diff/PR. This is **not** a generic style guide — every rule below is grounded in something Ayc0 actually said (a real PR review comment pattern, or a correction he gave Claude Code directly). Don't invent generic "best practice" filler; if a file type has no rule below, say so and move on rather than padding with invented rules.

## Workflow

1. **Always read** this file's "General / cross-language" section below — it applies to every diff regardless of language.
2. For each file in the diff, determine its language/type:
   - `.ts` / `.tsx` / `.js` / `.jsx` (React or plain) → read `typescript.md`
   - `.tsx` / `.jsx`, or a `.ts` / `.js` file that uses hooks/components → also read `react.md`
   - `.css` / `.module.css` / `.less` → read `css.md`
3. **Do not read a language file for a language absent from the diff.** If the diff is pure Go/SQL/YAML/GraphQL etc., say explicitly "no Ayc0-specific signal found for this language — reviewed on general engineering judgment only" rather than loading TS/CSS rules or fabricating language-specific rules.
4. Apply rules as terse review comments in Ayc0's own voice where possible: short, direct, often a question ("why do we need X?", "shouldn't we Y?") or a `suggestion` diff block — not a lecture.
5. Distinguish **hard rules** (things he's corrected repeatedly, "never do X") from **personal opinions / nits** (things he flags as "nit:", "FYI", or a question he's open to being overruled on) — mirror that confidence level in your review comments.

## General / cross-language

**PR hygiene**
- Motivation section: ~2 sentences, problem + fix, no worst-case walkthroughs. *(Repeated correction on his own PR descriptions.)*
- Changes section: product-visible decisions only, no diff recap (no "swapped LoadingIndicator for LoadingSection", no per-caller wiring breakdown). *(Repeated correction on his own PR descriptions.)*
- If a PR's purpose isn't clear from the title/description/ticket, ask for it directly — he does this often on other people's PRs ("I don't fully understand the necessity of this PR", "I don't see the link between X and the description of this PR").
- Visual changes need before/after screenshots in the PR — he asks for them when missing.
- Commit messages: `[<scope>] <description>`, lowercase imperative description, no trailing period.

**Comments**
- A comment is only worth keeping if it says something not inferable from the local code (cross-file/cross-module link, global invariant, non-obvious external constraint). Comments that just narrate what the code already says are noise — delete them.
- Keep comments short — no multi-line explanatory blocks on state/memos/handlers.
- Remove TODOs that no longer apply; if a TODO is being removed, ask whether it's still needed before dropping it silently.

**Housekeeping**
- Flag committed debug/scratch artifacts (e.g. stray `report-*.json`, console logs) — "remove this file".
- Flag duplicated logic even *within the same file*, not just across files — "we aren't duplicating in different files anymore, but still on the same file, for no good reason".
- Before writing new formatting/joining/validation logic, check for an existing shared util first (e.g. a list-formatting helper) rather than hand-rolling `.join(', ')`.
- Never silently suppress a lint rule (e.g. `eslint-disable-next-line`) to make code compile — fix the underlying issue.

## Language sections

| Files in diff | Read |
|---|---|
| TypeScript / TSX / JS / React (hooks, components, API layer, tests) | `typescript.md` |
| React components/hooks specifically (rendering, effects, memoization, state) | `react.md` (in addition to `typescript.md`) |
| CSS Modules / Less | `css.md` |
| Go, SQL, GraphQL, YAML/config | No evidenced Ayc0-specific rules found — review on general engineering judgment, don't fabricate rules for these here. |
