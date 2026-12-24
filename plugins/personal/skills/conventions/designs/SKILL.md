---
name: designs
description: Use when choosing a change's design level, or writing or reviewing its requirements or design, in the user's own projects.
---

# Designs in your own projects

Owns what changes about requirements and design in your own projects: floors, length, what of a full design the owner accepts and where pages live. It tightens `design:levels`, `design:requirements`, `design:approach` and `design:write`, limits design review rounds and a full design's acceptance, and relaxes them for a story or task, as `design:levels` names them, and a small feature, which get no design unless the owner asks for one; [personal:approval](../approval/SKILL.md) owns which documents wait for acceptance.

- Fit a brief on one screen, its main diagram left out of the count as `design:approach` says. At a full level, fit the requirements on one page and keep the design as short as its checklist allows.
- The owner accepts a full design's high-level design, as `design:approach` defines it, kept to one screen counted the same way. The detail is yours, checked by the independent review. A detail edit under a decision the owner made needs no new yes. A new decision of a kind `design:approach` puts in the high-level design goes there, and waits for their yes before the code that follows it.
- Give at least a full level to a store schema that running installations depend on, and to a new feature or larger, or a bug or fix, that changes who or what may approve, merge or use credentials, such as merge authority, the review gate or credentials (which CI jobs a change runs, or a setting the owner opts into for their own client, such as its permission mode, is not one of these). Rewriting a development baseline, as `personal:migrations` allows, needs no full level. A story, a task or a small feature that changes none of these gets no design unless the owner asks for one, and needs no question about it. A feature is small when one pull request delivers it, `git revert` undoes it without losing or changing data others share, and the owner stated the approach or the existing code makes it plain, however many files it touches.
- Review a design in at most two rounds, as `personal:delivery` says. A design's delivery orders the work inside one pull request unless the owner asks for a split.
- Keep requirements and designs in the repository's `designs/` folder.

```text
None: a setting in config.toml; a second terminal adapter beside the first.
Brief: a facts table, the main diagram, five requirement bullets, the approach in 15 lines, tests.
```

## Check

Check that a brief, and a full design's high-level design, each fit on one screen without the main diagram, full requirements fit on one page, no code followed a new decision in a high-level design before the owner's yes, a live store schema, and a new feature or larger, or a bug or fix, that changes who or what may approve, merge or use credentials, is at least full, no other story, task or small feature got a design, or a question about one, the owner did not ask for, the pages live in `designs/`, a design was reviewed in at most two rounds, and its delivery orders work inside one pull request unless the owner asked for a split.
