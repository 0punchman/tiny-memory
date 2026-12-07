# Templates

Read only when bootstrapping `tiny-memory` in a repository. Replace bracketed placeholders with repo-specific facts and remove unused sections.

## `AGENTS.md`

```markdown
# Project Instructions

[One-sentence description of what this repo builds.]

## Commands

- Install: `[command]`
- Test: `[command]`
- Lint / Typecheck: `[command]`

## Memory

Read before acting:
- `.agent/MEMORY.md` — current project facts, constraints, and doc pointers
- `.agent/ROLE.md` — role and delegation boundaries *(include line only if file exists)*

History lives in `.agent/journal/YYYY-MM.md` (append-only; search with `rg` on demand, skip at startup).
Proactively update `.agent/MEMORY.md` and `.agent/journal/YYYY-MM.md` whenever durable decisions, user corrections, verified gotchas, or milestones occur.

## Hard Rules

- [Concrete, verifiable rule a fresh agent would otherwise violate]

## Docs

- `[path/to/doc.md]` — [when to open it]
```

## `.agent/MEMORY.md`

```markdown
# Project Memory

Bounded living facts (<=120 lines / 3 KB). Update or delete stale entries in place.

## Decisions & Constraints

- [Decision or external constraint the code alone cannot explain]

## Rejected Approaches

- [Approach tried and rejected, with brief reason]

## Pointers

- `[path/to/canonical-doc.md]` — [what truth lives here]
```

## `.agent/ROLE.md` *(optional)*

```markdown
# Role

[One sentence defining this agent's role and scope.]

## Boundaries

- [What this agent owns directly]
- [What must be delegated and to whom]
```

## `.agent/journal/YYYY-MM.md`

```markdown
# Journal — YYYY-MM

Append-only. Record pivots, key decisions, user corrections, and milestones.

## YYYY-MM-DD HH:MM

- [High-signal event or decision]
```
