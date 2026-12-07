---
name: tiny-memory
description: Portable, git-tracked project memory in plain Markdown for switching across coding agents (Cursor, Claude Code, Codex). Use when initializing repo memory, recording durable decisions or corrections, logging milestones, or pruning stale memory.
---

Tool-agnostic project memory committed to Git so any coding agent resumes with the same context, independent of chat history.

## Layout

```text
repo-root/
├── AGENTS.md                 # Auto-loaded entry (<=100 lines): commands, hard rules, pointers
├── CLAUDE.md -> AGENTS.md    # Symlink for Claude Code compatibility
└── .agent/
    ├── MEMORY.md             # Bounded long-term facts (<=120 lines / 3 KB), read on startup
    ├── ROLE.md               # Optional (<=50 lines): multi-agent role & delegation boundaries
    └── journal/
        └── YYYY-MM.md        # Append-only milestones & pivots; search on demand, skip at startup
```

## Bootstrap a repo

When initializing memory in a repository, read [`TEMPLATES.md`](TEMPLATES.md) first, then:

1. **Ensure Git is initialized (default)**: Check `git rev-parse --is-inside-work-tree`. If the directory is not yet a Git repository, run `git init` by default (unless the user explicitly opts out). If existing files are present, make a baseline initial commit first so memory additions stay cleanly separated in history.
2. Inspect the repo (`README`, manifests, existing `AGENTS.md`/`CLAUDE.md`, `docs/`) to gather only verifiable commands and boundaries.
3. Create or merge root `AGENTS.md` with a pointer to `.agent/MEMORY.md` (and `.agent/ROLE.md` when multi-agent coordination applies), plus a reminder to proactively update memory when durable facts or milestones arise. Preserve existing user rules.
4. If `CLAUDE.md` is absent, symlink `CLAUDE.md -> AGENTS.md`. If a real `CLAUDE.md` already exists, merge unique rules into `AGENTS.md` and replace with the symlink only after confirming with the user.
5. Create `.agent/MEMORY.md` seeded exclusively with durable, non-obvious facts observed in the repo or stated by the user.
6. Create `.agent/ROLE.md` only when the repo uses multi-agent delegation or strict role boundaries.
7. Create `.agent/journal/YYYY-MM.md` for the current month with a single initialization entry.
8. Commit the memory files to Git (or inform the user clearly if uncommitted changes exist that shouldn't be swept in).

Done when: the repo is Git-initialized, `AGENTS.md` is <=100 lines, `.agent/MEMORY.md` is <=120 lines, `CLAUDE.md` resolves to `AGENTS.md`, and every path pointer exists on disk.

## Record a memory

**Write proactively**: Do not wait for the user to say "remember this." Whenever a session produces durable knowledge, update `.agent/MEMORY.md` and/or `.agent/journal/YYYY-MM.md` as part of wrapping up the work. High-signal triggers include:

- User corrections, preferences, or newly stated hard constraints
- Architectural/product decisions, trade-offs, and rejected approaches
- Verified external/CLI/environment gotchas that caused real failures or surprises
- Completed milestones (migrations, end-to-end verifications, major refactors)

Before writing, pass every candidate through three gates:

1. **Repo-first**: If the code, manifest, docs, or `git log` already answers it in under a minute, store a one-line path pointer or skip it.
2. **Durable**: Store the *why* behind decisions, rejected approaches, user corrections, and external constraints. Route in-flight task state to issues or a temporary handoff, and milestones to `.agent/journal/YYYY-MM.md`.
3. **Preventive**: Keep an entry in `.agent/MEMORY.md` only if removing it would cause a fresh agent to make a specific mistake.

Route each accepted item to one home:
- **Standing rule or command** -> `AGENTS.md`
- **Durable project fact, constraint, or doc pointer** -> `.agent/MEMORY.md`
- **Role / delegation boundary** -> `.agent/ROLE.md`
- **Dated pivot, decision rationale, or milestone** -> append to `.agent/journal/YYYY-MM.md`

## Prune on every write

Every edit to `AGENTS.md` or `.agent/MEMORY.md` is a maintenance pass:

- Verify any referenced file, command, or symbol against the current repo. When memory and code disagree, trust the code and update memory immediately.
- Update or merge overlapping entries in place instead of appending dated duplicates into `MEMORY.md`.
- Enforce the hard budget (`AGENTS.md` <=100 lines; `.agent/MEMORY.md` <=120 lines / 3 KB). Move detail into `docs/` and leave a one-line pointer whenever a file nears its cap.
- Leave `.agent/journal/` unread at session start; query it with `rg` only when investigating past decisions.
