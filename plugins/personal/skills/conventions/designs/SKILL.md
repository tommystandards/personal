---
name: designs
description: Use when choosing a change's design level, or writing or reviewing its requirements or design, in the user's own projects.
metadata:
  covers-files: ["designs/**/*.md"]
  loads-on: {write: designs/export.md}
  not-on: {write: docs/export/README.md}
---

# Designs in your own projects

Owns what changes about requirements and design in your own projects: floors, length, what of a full design the owner accepts and where pages live. It tightens `design:levels`, `design:requirements`, `design:approach` and `design:write`, limits design review rounds and a full design's acceptance, and relaxes them for small work, as `design:levels` sizes it, which gets no design unless the owner asks for one; [personal:approval](../approval/SKILL.md) owns which documents wait for acceptance.

- Fit a brief on one screen, not counting its main diagram and code blocks. At a full level, fit the requirements on one page, counted the same way, and keep the design's words as few as its checklist allows. Never cut the main diagram or key code to save space, in a brief or a full design.
- The owner accepts a full design's high-level design, as `design:approach` defines it, kept to one screen counted the same way. The detail is yours, checked by the independent review. A detail edit under a decision the owner made needs no new yes. A new decision of a kind `design:approach` puts in the high-level design goes there, and waits for their yes before the code that follows it.
- Give at least a full level to a store schema that running installations depend on, and to a change to who or what may approve, merge or use credentials, such as merge authority, the review gate or credentials (which CI jobs a change runs, or a setting the owner opts into for their own client, such as its permission mode, is not one of these). Rewriting a development baseline, as `personal:migrations` allows, needs no full level.
- Give any other small work no design unless the owner asks for one, and ask no question about it, unless it builds a behaviour that loses or changes data others share in a way `git revert` can't undo. Size alone never takes large work above a brief.
- Stop a design's review at the round limit `personal:delivery` gives. A design's delivery orders the work inside one pull request unless the owner asks for a split.
- Keep requirements and designs in the repository's `designs/` folder.

```text
None: a setting in config.toml; a second terminal adapter beside the first.
Brief: a facts table, the main diagram, five requirement bullets, the key code, 15 lines of bullets on the approach, tests.
```

## Check

Check that a brief, and a full design's high-level design, each fit on one screen, and full requirements on one page, none counting the main diagram and code blocks, no main diagram or key code was cut for length, no code followed a new decision in that high-level design before the owner's yes, a live store schema, and a change to who or what may approve, merge or use credentials, is at least full, no other small work got a design, or a question about one, the owner did not ask for, except one building a behaviour that loses or changes shared data for good, no work got a full level for its size alone, the pages live in `designs/`, a design's review stopped at that round limit, and its delivery orders work inside one pull request unless the owner asked for a split.
