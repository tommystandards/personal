---
name: designs
description: Use when choosing a change's design level, or writing or reviewing its requirements or design, in the user's own projects.
---

# Designs in your own projects

Owns what changes about requirements and design in your own projects: floors, length, what of a full design the owner accepts and where pages live. It tightens `design:levels`, `design:requirements`, `design:approach` and `design:write`, limits design review rounds and a full design's acceptance, and relaxes them for a story or task, as `design:levels` names them, which gets no design unless the owner asks for one; [personal:approval](../approval/SKILL.md) owns which documents wait for acceptance.

- Fit a brief on one screen. At a full level, fit the requirements on one page and keep the design as short as its checklist allows.
- The owner accepts a full design's high-level design, as `design:approach` defines it, kept to one screen. The detail is yours, checked by the independent review. A detail edit under a decision the owner made needs no new yes. A new decision of a kind `design:approach` puts in the high-level design goes there, and waits for their yes before the code that follows it.
- Give at least a full level to a store schema that running installations depend on, and to a new feature or larger, or a bug or fix, that changes who or what may approve, merge or use credentials, such as merge authority, the review gate or credentials (which CI jobs a change runs is not one of these). Rewriting a development baseline, as `personal:migrations` allows, needs no full level. A story or task that changes none of these gets no design unless the owner asks for one.
- Review a design in at most two rounds, as `personal:delivery` says. A design's delivery orders the work inside one pull request unless the owner asks for a split.
- Keep requirements and designs in the repository's `designs/` folder.

```text
Brief: a facts table, five requirement bullets, the approach in 15 lines, tests.
```

## Check

Check that a brief fits on one screen, full requirements fit on one page, a full design's high-level design fits on one screen and no code followed a new decision in it before the owner's yes, a live store schema, and a new feature or larger, or a bug or fix, that changes who or what may approve, merge or use credentials, is at least full, no other story or task got a design the owner did not ask for, the pages live in `designs/`, a design was reviewed in at most two rounds, and its delivery orders work inside one pull request unless the owner asked for a split.
