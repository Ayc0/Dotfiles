---
name: pr-ayc0-fe
description: Create or update PR titles and descriptions following Ayc0's personal frontend PR style. Use when the user asks to create a PR, write a PR description, update a PR description, or mentions PR title/description work.
user-invocable: true
---

# PR Description — Ayc0's frontend style

Create or update pull request titles and descriptions matching Ayc0's hand-written style — distinct from AI-generated PRs.

## Usage

```
/pr-ayc0-fe                       — create title + description for current branch
/pr-ayc0-fe update                — re-analyze full diff and rewrite for current branch's PR
/pr-ayc0-fe update <PR number>    — update a specific PR
```

> **"Update" = re-analyze the entire PR diff from base to HEAD.** Rewrite from scratch based on the full branch state, not just the latest commits.

**Global CLI rule**: every `gh pr` command MUST include `--repo <org>/<repo>`. No exceptions.

## Step 1 — Detect existing PR

`gh pr view --repo` requires an explicit PR argument, so look the branch up with `gh pr list --head`:

```bash
BRANCH=$(git branch --show-current)
PR_JSON=$(gh pr list --repo <org>/<repo> --head "$BRANCH" --state open \
  --json number,title,body,state,isDraft,baseRefName,headRefName --jq '.[0] // empty') \
  || { echo "gh error" >&2; exit 1; }
[ -n "$PR_JSON" ] && PR_EXISTS=true || PR_EXISTS=false
```

## Step 2 — Resolve the base branch

- `PR_EXISTS=true`: `BASE=$(echo "$PR_JSON" | jq -r '.baseRefName')`
- Specific PR number: `BASE=$(gh pr view --repo <org>/<repo> <number> --json baseRefName --jq '.baseRefName')`
- New PR: never hardcode `main`/`master` — detect the default:
  ```bash
  BASE=$(git symbolic-ref refs/remotes/origin/HEAD --short 2>/dev/null | sed -e 's@^origin/@@')
  ```
  If that fails, or stacked branches are suspected (current branch should target another feature branch), ask the user.

Never leave `<base-branch>` as a literal placeholder — stop and ask if unresolved.

## Step 3 — Creating a new PR

1. **Branch prefix**: if the repo has a naming convention, rename with `git branch -m <prefix>/<rest>` (warn first if already pushed).
2. **Push if needed**: check `git rev-parse --abbrev-ref --symbolic-full-name @{u}`; push with `-u origin <branch>` if no upstream.
3. **Always `--draft`.**
4. Generate title + body (see below) and run directly — see "Approval workflow":

```bash
gh pr create --repo <org>/<repo> --base "$BASE" --draft \
  --title "<title>" \
  --body "$(cat <<'EOF'
<body>
EOF
)"
```

## Step 4 — Updating an existing PR

**Never change draft state** — no `gh pr ready` unless asked.

**Lock media first**: before rewriting, extract verbatim from the existing description — markdown/HTML images, `<video>` blocks, Loom/`.mp4`/`.gif`/`.webm` links, GitHub user-attachment URLs, Figma links, any hand-added external link. Note each one's section, and re-inject after rewriting in the same spot. Never drop, reformat, or resize.

**Diff to analyze** (full diff, not just new commits — update title too if scope shifted):

```bash
git diff "$BASE"...HEAD                     # current branch
PR_HEAD=$(gh pr view --repo <org>/<repo> <number> --json headRefName --jq '.headRefName')
git diff "$BASE"..."$PR_HEAD"               # specific PR
```

**Apply**:

```bash
gh pr edit --repo <org>/<repo> [<number>] \
  --title "<title>" \
  --body "$(cat <<'EOF'
<body>
EOF
)"
```

## Approval workflow

**Don't ask before running `gh pr create`/`gh pr edit`** — generate and run directly.

**Only stop to ask** when genuinely blocked:
- Ticket link / motivation missing and not inferable from branch or commits.
- Diff spans unrelated scopes, no coherent title possible.
- Required media (Before/After, preview URL) needed and not derivable.
- Base branch ambiguous (suspected stacking, no PR, no clear convention).

If you ask, wait for the answer, then proceed without further confirmation. Afterward, show the final title + description and PR URL.

## Title

```
[<scope>] <description>
[<scope>][<sub-scope>] <description>
```

**Scope** names a thing in the codebase, in that thing's natural casing — don't reach for predefined categories:
- Component → PascalCase: `[Popover]`
- Function → camelCase: `[useDebounce]`
- Module/folder/package → kebab-case: `[design-system]`
- Plain concept/domain → lowercase: `[auth]`
- File → its actual name: `[CLAUDE.md]`

Sub-scopes follow the same rule; combine freely: `[<module>][<Component>]`.

**Description**:
- Lowercase imperative start: add, remove, fix, update, move, split, create, use, drop, make, show, migrate, extract...
- No trailing period.
- Terse for small fixes (`fix TS`), descriptive for features/refactors (`scaffold V2 overview with TOC and 4 sections`).
- Code identifiers as-is, backticks fine: ``add `shouldFollowContent` prop``.
- Abbreviations OK: TS, FF, UI, API, FE, TOC, AI, VRT.
- `&` to combine related changes: `fix TS & export variables to utils & types`.
- No emojis, no ticket ID in title (put it in Motivation instead).

## Description

### Template

```markdown
## Motivation

<Ticket link first, if any>
<Optional: design link / screenshot / context paragraph>
<1-3 sentences on the why. Longer narrative OK for big work.>

## Changes

- <bullet, backtick all code identifiers>
- <bullet>
  - <nested detail if needed>

## QA Instructions

<Optional FF gating note: "Behind FF `flag-name`. Toggle with <how>.">
<Preview env URL, if the repo has one>

| Before               | After                |
| -------------------- | -------------------- |
| `<screenshot/video>` | `<screenshot/video>` |

## Blast Radius

<Short paragraph or bullets. Mention FF gate.>
```

### Motivation

- Ticket link on its own line first, if any. A design screenshot/link or chat/PR reference can follow — pointers, no prose around them.
- Default to ~2 short sentences: state the problem and the fix like telling a teammate at the watercooler — *"X was confusing because Y, so I made it Z."* That's the whole section for most PRs.
- No worst-case walkthroughs, no editorializing — screenshots + Changes bullets cover it.
- Incomplete trailing sentences are fine when clear. Terseness > polish.
- For substantial architectural work, a personal narrative voice is OK ("Everything started with this comment: <link>...") — only when there's a real backstory and the PR is big enough to warrant it.
- Tiny PRs: one sentence is enough, e.g. `Share the same logic of cleaning the text between emails & page display`.

### Changes

- Terse, product-focused: each bullet is a product/user-visible decision or non-obvious architectural choice, not diff trivia. **2-4 top-level bullets** is the sweet spot.
- Drop: diff-visible mechanics (loading/error/empty states, component swaps, no-behavior-change refactors), per-caller wiring breakdowns (`PanelA passes X, PanelB renames Y...`), edge-case behavior rules (test concern, not reviewer concern), and a list of every file touched.
- Bulleted, nesting allowed (2-3 levels). Backtick all code identifiers (components, hooks, FF names, paths, types, URL params).
- First-person casual is natural ("I'm fetching", "I switched from X to Y") — don't fabricate it.
- Bold key flow/section names when introducing multiple flows (`**<flow name>** flow:`). Use `→`, `:`, `(aka …)` for transformations/aliases.
- Cross-reference PRs (`#NNNNNN` or full URL) and colleagues (`@handle`).
- Casual asides fit the voice when there's a real one to share ("Some weird decisions were made I know but, hear me out:").

### QA Instructions

- Almost always a `Before | After` table with screenshots/videos; multi-row for multiple cases (optional 3rd column for a URL link).
- Use `### <case name>` subsections when there are multiple distinct cases.
- Include the preview env URL when applicable — compute it (e.g. `git rev-parse --abbrev-ref HEAD`) rather than leaving a placeholder.
- Mention the FF flag and how to toggle it when gated.
- Pure refactor, no visual change: `Only logs` / `No visual change, behavior is unchanged.` is enough.
- Preserve user-pasted screenshots/videos verbatim when updating (see media lock in Step 4).

### Blast Radius

- Keep it short: 1 word (a domain) to a short bullet list.
- Always mention the FF gate if there is one: "Gated by the `<flag-name>` FF — no impact outside opted-in orgs."
- Lib/shared changes: call out affected consumers ("All popovers. But this is a new prop to enable so should be fine").
- Prod-impact: be explicit, e.g. "**PROD** for <area>".

### Voice

Personal, casual, direct. First-person OK. Don't sound AI-generated — no "This PR introduces…", no "The changes are isolated to…", no machine-generated metadata comments, no "PR by <tool> — View session in <service>" footer.

## Anti-patterns

Cut these on sight (from a first draft or when writing fresh):

- Worst-case scenario walkthroughs or editorializing in Motivation.
- Motivation restating what Changes already says, or vice versa.
- Listing every file changed, or explaining the diff line-by-line.
- Per-caller wiring breakdowns in Changes (diff is the source of truth for wiring).
- Edge-case behavior rules in Changes (tests own those).
- Diff-visible refactor notes (prop renamed, helper inlined, moved-back-to-internal-call) — reading the diff is faster than reading prose about it.
- Generic AI-flavored summaries.
- Dropping the ticket link when one exists, or the ticket ID in the title.
- Omitting Before/After when there's a visible UI change.

**Rule of thumb**: if a draft is more than ~3× the length needed to describe the PR to a teammate verbally, cut using the list above. Keep: ticket/TODO/cross-PR pointers, 1-2 plain-language sentences on problem+fix, 2-4 bullets on the product-visible shape of the change.
