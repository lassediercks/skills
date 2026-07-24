---
name: tasks
description: Create, update, and close durable work items that live as MDX files under `tasks/`. Use when the user says "add a task", "start on <task>", "mark <task> in-progress", "close <task>", "ship <task>", "flip <task> to done", "tick off the DoD", or when the user's request describes multi-session work that should outlive the current chat — code review findings, product decisions, follow-ups you noticed while working on something else. Do NOT use for the current turn's mental to-do list; that's the in-memory `TaskCreate` tool, not a file on disk. Once invoked in a session, this skill establishes a standing behaviour: any list of remaining follow-ups you surface (yours or the user's) must pause with "work these now, queue as tasks, or drop?" — see § Standing behaviour.
---

## What this skill is

The `tasks/` folder is our durable, shareable, git-tracked list of work items — one MDX file per task, frontmatter for status, prose for the spec, checkboxes for the Definition of Done. Anyone reading the repo (a teammate, a future you, a fresh agent) can `ls tasks/next/` and know what's queued without needing chat history or a Jira account.

This skill handles the file lifecycle: creating a task, marking it in-progress when work starts, ticking DoD boxes as things land, and moving the file to `done/` when the work ships. **It writes files and stages/commits them — it does not think for you about *what* the task should contain.**

## What this skill is NOT

- **Not** the in-memory `TaskCreate` / `TaskUpdate` tool. That tool is for the current turn's mental scratchpad — steps you're about to do in the next few tool calls, that disappear when the session ends. This skill is for work that must survive the session: multi-day features, unresolved bugs, agreed-on follow-ups.
- **Not** a general project-planning framework. If the user needs a roadmap discussion, help them think first, *then* write the tasks that fall out of it.

Rule of thumb: **if the item wouldn't matter in a week, use `TaskCreate`. If a teammate would need to see it, use this skill.**

---

## Folder layout

```
tasks/
├── task_template.mdx    ← copy this when creating a new task
├── next/                ← queued work; filename = kebab-case slug of the title
│   └── plan-mode-banner.mdx
└── done/                ← shipped work; git mv from next/ on completion
    └── forge-agnostic-tools.mdx
```

No sub-buckets, no priority folders, no owner tags. If a task is being worked on right now, its `status:` frontmatter says `in-progress` but the file stays in `next/` until it ships. `done/` is the one-way exit.

---

## File format

Follow `tasks/task_template.mdx` verbatim. Frontmatter has three required fields:

```yaml
---
type: bug | improvement | refactor | maintenance
title: max 50-character headline (title case, no trailing period)
status: todo | in-progress | done
---
```

Then, in this order:

1. **`## Description`** — 1-3 short paragraphs. What the problem is, what "done" looks like at the user's altitude. Not implementation notes.
2. **`## Refs`** — bullet list of files (with a short "— why") that a reader needs to open, plus links to related tasks (`tasks/done/x.mdx` or `tasks/next/y.mdx`). Skip when the task is truly orthogonal to existing code.
3. **`## Definition of Done`** — checkbox list. Each box is a concrete, testable outcome. Not steps; outcomes. `[ ]` starts unchecked; flip to `[x]` as items land.
4. **`## User Story`** — optional, but write one when the task is user-facing (features, UX polish, most `improvement`s). Third-person: *"As a **<role>**, I want **<goal>**, so that **<benefit>**."* Skip for pure refactors and maintenance.

An optional `# tl;dr` blockquote may appear *between* the frontmatter and `## Description` when the task is subtle and the description needs a hook. Use sparingly — see `tasks/done/harden-mdx-stripper.mdx` for the pattern. Most tasks don't need one.

---

## Workflow

### Creating a new task

1. Slugify the title → filename. Kebab-case, no dates, no numbers, no author. `plan-mode-banner.mdx`, not `2026-07-plan-mode-banner-lm.mdx`.
2. Copy `tasks/task_template.mdx` to `tasks/next/<slug>.mdx`.
3. Fill in frontmatter (`type`, `title`, `status: todo`).
4. Write Description, Refs, DoD, User Story per § File format.
5. Stage + commit: `docs(tasks): queue <slug>` (one task per commit; batch only when they're truly a set, e.g. "queue plan/build follow-ups" for related items landing together).

Ask the user before creating if either is true:
- The intent is genuinely opaque and you'd be guessing at the DoD.
- There's already a similar task in `next/` or `done/` — surface the collision, don't silently create a duplicate.

Otherwise, draft from context and show the user the file before committing. One approval, then ship.

### Starting work on a task

1. Flip frontmatter `status: todo` → `status: in-progress`.
2. Stage + commit: `docs(tasks): start <slug>` — or bundle with the first real code commit as a mixed change; both patterns are OK. Prefer bundling when the first code commit is small.
3. Proceed with the work. Tick DoD boxes as concrete items land — same commit as the code they represent is ideal, but a trailing `docs(tasks): tick DoD boxes on <slug>` at the end of a session is acceptable.

### Closing a task

When every DoD box would be `[x]` and the code is in main / the current branch:

1. Tick any remaining boxes so all `[ ]` become `[x]`.
2. Flip frontmatter `status: in-progress` → `status: done`.
3. `git mv tasks/next/<slug>.mdx tasks/done/<slug>.mdx` — the mv **must** be a single commit's rename so git tracks the history.
4. If the task supersedes an older one, add a `Refs:` line to the older one pointing forward (see how `github-toolchain.mdx` links to `forge-agnostic-tools.mdx`).
5. Stage + commit: `docs(tasks): flip <slug> to done + tick DoD boxes` (matches existing history; imperative, ≤72 chars).

---

## Interaction precedence

Action-oriented, like `save-state`:

- Draft from context. Read the diff, `git log`, the referenced files. Don't ask the user to write the DoD for you — infer it from the description and refs.
- **One pause, one plan.** Before writing the file (or before the close-out commit), show the user what you're about to write / rename / commit. On `y` / `go` / silence, execute.
- Ask "what's the intent?" only when the diff / prompt is genuinely opaque and a wrong task file would send a teammate the wrong direction.
- **Never delete a task file** on your own. Superseded tasks get closed with a Refs pointer to the replacement, not deleted.

---

## Standing behaviour after invocation

**Once this skill is invoked in a session, keep it live for the rest of the conversation.** The mechanics above are one-off actions the user asks for by name (`add a task`, `close X`). The standing rule below fires automatically, without a fresh `/tasks` invocation.

**The trigger:** any time a list of *remaining* work surfaces — yours or the user's, in prose or bullets, called "follow-ups", "TODOs", "next steps", "things I noticed", "not done in this session", "left over", "would still be worth doing", or shaped like that — **you must not just move on**. Pause and offer three paths:

> Want any of these worked on now, queued as tasks, or dropped? You can split them (e.g. "work #1, queue #2 and #3, drop the rest").

Only skip the pause when the list is *demonstrably not follow-up work* — e.g. a list of files you just read, a list of commits, a list of test results. When in doubt, ask.

**What counts as "the list":**

- Bulleted or numbered items you wrote at the end of a task, review, audit, or fix.
- A summary paragraph naming multiple deferred items ("I skipped X and Y, and Z might warrant a look later").
- Findings from a code-review / security-review / verify pass where any finding is non-blocking.
- Items the user pastes in from another tool (Jira, a doc, notes) — same treatment; ask before assuming.

**What does NOT count:**

- The steps you're about to take *right now* in the next few tool calls. Those go to `TaskCreate`, not here.
- A single-item "one more thing" aside. Just do it or drop it inline.

**How to act on the answer:**

- **Work now (all or some):** proceed with the items as normal work; no task files. Use `TaskCreate` if you need mental tracking during the run.
- **Queue (all or some):** for each item, draft the task file per § Creating a new task. If there are 2+, present the batch as one numbered plan first, get one approval, then write them all — do not ask per-item.
- **Drop (all or some):** move on. Don't offer them again this session unless the user re-raises.
- **Split:** apply the three rules above to the respective subsets.

**Never let a follow-up list leave the pane without one of those four dispositions.** Silent lists are how work gets forgotten — that's the exact failure mode `tasks/` exists to prevent.

---

## Definition-of-Done heuristics

Good boxes are outcomes a reviewer could tick without reading your diff:

- ✅ `Banner renders when _currentMode !== 'auto'`
- ✅ `Docs section renamed "Git forge integration"`
- ✅ `Per-forge auth header builder covers github, gitlab, gitea, forgejo, bitbucket`

Bad boxes are steps or vague adjectives:

- ❌ `Refactor the auth code` (step, not outcome)
- ❌ `Improve error messages` (unmeasurable)
- ❌ `Add tests` (add tests for *what* passing *what*?)

If you can't imagine ticking the box without ambiguity, rewrite it.

---

## Refs section — what to link

- **Every file the DoD touches**, with a short "— why". `chat.go — mode resolution` beats a bare path.
- **Related tasks**, always by path (`tasks/done/x.mdx`), never by title. The path resolves to a file a fresh reader can `Read`; a title requires them to `grep`.
- **External URLs** only for specs or issue trackers the reader must consult. Don't link to Stack Overflow.
- **Do not** link to symptom-only artefacts (screenshots, console dumps) that would rot. Describe the symptom in the Description prose instead.

---

## Filename & title conventions

- Filename: kebab-case slug of the title, ≤4 words when possible. `plan-mode-banner`, not `add-a-visible-plan-and-build-mode-banner`.
- Title: max 50 chars, title case, no trailing period, no "Add" / "Fix" prefix unless it aids scanning. `Visible Plan/Build banner in the chat stream`, not `Add banner`.
- If a title needs to change after the file exists, `git mv` the file to match the new slug in the same commit. Don't let the filename drift from the title.

---

## Commit patterns (from repo history — keep the tone)

```
docs(tasks): queue plan/build follow-ups (banner, defaults, handoff, bash classifier)
docs(tasks): flip forge-agnostic-tools status to done + tick DoD boxes
```

Rules:

- Scope is always `tasks`.
- Type is `docs` (release-please treats task-file edits as documentation, not features).
- Imperative, ≤72 chars.
- Never bundle task-file edits with unrelated code. A code commit that also ticks a DoD box for the change it delivers is fine — that's not "unrelated", it's the code the box describes.

---

## Out of scope

- Never `git push` — the file lives in the repo; sync is the user's call.
- Never edit `tasks/task_template.mdx` unless the user explicitly asks. It's the shared source of truth for the format.
- Never invent status values outside `todo | in-progress | done`. Don't add `blocked` / `deferred` / `wontfix` — express those in prose (e.g. move to `done/` with a Refs note explaining, or leave in `next/` with a `## Blocked on` section — but ask the user before extending the shape).
- Never rename `next/` or `done/`.

---

## Summary

1. If the item is durable and shareable, write a file — otherwise use `TaskCreate`.
2. Copy `task_template.mdx`, name the file after a slug of the title, drop it in `next/`.
3. Definition of Done = testable outcomes, not steps.
4. Refs = files with reasons + linked related tasks by path.
5. Flip status inline as work progresses; tick DoD boxes in the commit that lands each item.
6. On close: tick every box, flip to `done`, `git mv` to `done/`, one commit, imperative header with `docs(tasks):` scope.
7. Every follow-up list you surface after invocation gets the "work now / queue / drop / split" pause. No exceptions until the session ends.
