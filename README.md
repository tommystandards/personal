# Personal standards

The `personal` plugin holds seven conventions, each written in full in its own skill:

- `personal:approval`: only a short list of steps waits for your yes, and the agent asks a question only when a wrong guess would be costly; it is marked always-on. [Skill](plugins/personal/skills/conventions/approval/SKILL.md)
- `personal:replacements`: replace an interface everywhere it is used in the same change, and remove the old one. [Skill](plugins/personal/skills/conventions/replacements/SKILL.md)
- `personal:delivery`: one pull request by one agent from the default branch, what your own projects skip and what they keep. [Skill](plugins/personal/skills/conventions/delivery/SKILL.md)
- `personal:migrations`: keep records in use through added migrations, and rewrite a baseline only where there are none. [Skill](plugins/personal/skills/conventions/migrations/SKILL.md)
- `personal:implementation`: keep implementation proportionate, and build a replacement as if the old code doesn't exist. [Skill](plugins/personal/skills/conventions/implementation/SKILL.md)
- `personal:designs`: short requirements and designs, and the floors in your own projects. [Skill](plugins/personal/skills/conventions/designs/SKILL.md)
- `personal:defects`: an agent that notices a defect in these standards has a subagent fix it at once; it is marked always-on. [Skill](plugins/personal/skills/conventions/defects/SKILL.md)

Quizzes and debriefs belong to the [learning plugin](https://github.com/tommystandards/learning).

## Learn how agents work

The `agents` learning subject is written for one learner, the owner of these projects, and teaches how models and harnesses such as Claude Code and Codex behave. Its [concept map](standards/guide/concepts.toml) and [teaching guide](standards/guide/teaching.md) are read by the learning plugin; start it with `learning start agents tommystandards/personal`.

## Layout

This repository follows the [plugin-template](https://github.com/tommystandards/plugin-template) layout. The plugin lives at `plugins/personal/`, and each convention is `skills/conventions/<name>/SKILL.md` inside it. Both `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` list `./skills/conventions/`. The plugin has no hooks. `standards/guide/` holds the `agents` learning subject and is not part of the plugin. Claude Code and Codex list each skill by its description, and TJentic puts the conventions in front of the model. `metadata.always-on` marks a skill whose text every agent should get. TJentic reads the mark once [tjentic#504](https://github.com/tjentic/tjentic/pull/504) ships; until then Claude's subagents don't get it, and without TJentic a skill loads only when its description matches. Every other skill says under `metadata` which work needs it, and proves it with a step that loads it and one that doesn't, as [TJentic's skill format](https://github.com/tjentic/tjentic/blob/main/docs/skill-format/README.md) explains. TJentic gives an agent the skill's text at its first such step.

## Enable the plugin for a project

Add the tommystandards marketplace and install the plugin in the host you use, then start a fresh session.

**Claude Code.** Local scope enables the plugin in that project for your account.

```sh
claude plugin marketplace add tommystandards/marketplace
claude plugin install personal@tommystandards --scope local
```

**Codex.** Install the package with `codex plugin add personal@tommystandards`. That command enables the plugin at user scope. For project-only use, set its entry in your user `~/.codex/config.toml` to the following value.

```toml
[plugins."personal@tommystandards"]
enabled = false
```

Enable it in the trusted project's `.codex/config.toml`.

```toml
[plugins."personal@tommystandards"]
enabled = true
```

Use one delivery method per project to avoid duplicating the rules. Issue tracking and bot access are independent choices.

## Merging

`.tjentic/config.toml` sets `merge = "agents"`, so agents merge this repository's pull requests once the required checks pass. Until TJentic reads that file, [AGENTS.md](AGENTS.md) carries a temporary copy of the rule.
