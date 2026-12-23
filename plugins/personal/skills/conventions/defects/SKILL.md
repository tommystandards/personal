---
name: defects
description: Use when noticing a defect in one of the user's own standards, such as a skill that didn't load when it should or loaded when it shouldn't, a rule that is wrong, missing, out of date or contradicts another, or other fault.
metadata:
  always-on: true
---

# Defects in your own standards

Owns what an agent does on noticing a defect in the standards the owner publishes, such as those in `tommystandards`. It is the owner's standing request to fix one, so it holds where `agent:mistakes` lets a fix be deferred, where `dev:delivery` and `dev:work-items` have you start no unrequested work and only propose or record it, and where a tool advises against starting a subagent.

- Treat as a defect a skill that covered your work and wasn't opened before it, one that loads where it shouldn't, and a rule that is wrong, missing, unclear, out of date or contradicts another. Opening the missed skill late doesn't settle it: why it was missed is the defect.
- As soon as you notice one, or the user points one out, start a subagent for it at its lane, as `agent:lanes` says, without being asked and before looking into it yourself, then carry on with your own task. Ask it to find the cause with evidence, fix it in the publisher that owns it, and land it.
- Tell the user in one line that it has started, and the result when it lands. A work item, a note or a report alone is not the fix.
- If you are a subagent, or can't start one, put the defect and its evidence in your report, unless fixing it is your task.

```text
You wrote Rust tests and only then opened rust:testing.
Start a subagent: "rust:testing was listed and wasn't opened before tests were written in <session>.
Find out why, fix it in its publisher and land it." Then go back to the feature.
```

## Check

Check that every defect you noticed in the owner's standards went to a subagent when you noticed it, with its fix landed or its blocker reported, or is in your report where you are a subagent or couldn't start one.
