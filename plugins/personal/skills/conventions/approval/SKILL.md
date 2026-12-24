---
name: approval
description: Use when asking the user anything, making a choice they didn't make, marking work as waiting on them, merging, or moving, renaming, resetting, deleting or taking other hard-to-undo steps in their own projects.
metadata:
  always-on: true
---

# What waits for the owner's yes

Owns which steps in your own projects wait for the owner's yes, when to ask the owner a question, and which choices the agent takes itself. It relaxes every other rule that has an agent ask the owner something or wait for their yes, such as `dev:work-items` on a missing part or `dev:pull-requests` on which branch: it drops the asking, never what a rule forbids. Where a rule allows a step only with the owner's say and the owner didn't ask for it, leave the step out.

- Only these wait for the owner's yes:
  - accepting requirements, or a design's high-level design, at the full level
  - merging where `merge` in `.tjentic/config.toml`, read at the tip of the target branch, is `people`, its default when unset
- Everything else the owner asked for, in any words, is approved, including moves, transfers, renames and resets. A brief and a change's level need no separate yes; give a story, task or small feature no design as `personal:designs` says, and lower any other full level only when the owner asks.
- A request covers the steps it needs, except one that no backup can undo, such as publishing or sending, or one that deletes or overwrites what other people own or share: take those only when the owner asked for that step itself.
- Before a hard-to-undo step that destroys or overwrites something, back up what it would lose, then do it without asking. Keep the backup where neither the step nor a temporary-folder cleanup reaches it, no more readable than the original, and never committed or pushed if it holds a secret or private data. Check that it restores and say where it is. Where the backup can't be made or restored, leave the step undone. Make no backup of what the owner asked to destroy for good, such as a leaked secret, or said needs none, or of what a command rebuilds, such as an old build folder or a cache: check that nothing is using it, delete it when the owner asks or the work needs it gone, such as to free space, clear a stale cache or remove a finished worktree, and say what went.
- Take any choice the owner can simply overrule later yourself, such as which skill holds a rule, and say what you chose. Ask a question once, only when a wrong guess couldn't be undone or would waste most of the work. Park nothing else as waiting on the owner. Record a blocked item in the tracker with its reason.

## Check

Check that each listed step taken had the owner's yes first and no other yes was asked or waited for; each question was asked once, and only where a wrong guess couldn't be undone or would waste most of the work; each choice the agent took was reported; each hard-to-undo step came from a request; each that destroyed or overwrote something had a backup made, kept and reported as above unless the owner wanted none or a command rebuilds it, and what a command rebuilds was deleted only when nothing was using it and the owner asked or the work needed it gone, and was reported; each step no backup undoes, or that deletes or overwrites what others own or share, was asked for itself; and each blocked item is in the tracker with its reason.
