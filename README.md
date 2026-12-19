# System2-Atlas

Atlas traces an outcome across repositories, shows where the code makes a decision and identifies who depends on it. It distinguishes reachable code from observed behavior. Your agent’s tools suffice; no System2 installation, helper or separate CLI is needed.

## Install and ask a first question

Copy the entire [atlas/](atlas/) folder **into** the parent directory below. Create the parent if needed. **Pi and Codex share one copy.** If `atlas` already exists there, stop and inspect it; don’t overwrite it or create `atlas/atlas/`.

Check for `atlas/SKILL.md` and `atlas/agents/openai.yaml` under the parent. Start a new session in your project and try a prompt in **chat**, not a shell.

| Host | Installation parent | Read-only example |
| --- | --- | --- |
| Pi | `~/.agents/skills/` | `/skill:atlas ask "Who decides whether a result is accepted?"` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `/atlas trace "What happens if a result is rejected?"` |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `$atlas onboard` |

To require an explicit request, Pi and Claude Code use `disable-model-invocation: true` in the shared skill. Codex allows implicit selection by default, so its [policy](atlas/agents/openai.yaml) sets `allow_implicit_invocation: false`.

**Without installation or native discovery**, substitute the absolute path to a trusted checkout in this prompt:

```text
Read and follow /path/to/System2-Atlas/atlas/SKILL.md for this request: atlas onboard the current project.
```

## Save a guide and review changes

Use ordinary language after your host’s invocation. Atlas defaults to the current directory.

- **Read-only:** `ask`, `trace`, `package reader` and `onboard` use current source without needing a guide. `changes` compares against the saved snapshot without advancing it. If none exists, it offers `map` instead.
- **Writes:** `map`, `refresh` and the bare invocation all save `GUIDE.md` and `snapshot.json`. The first map establishes a baseline. Later maps explain what changed and update both files.

The default is `<scope>/.atlas/`, normally untracked in a single repository. Atlas doesn’t edit ignore rules or commit files. For multiple repositories, output must sit **outside every member repository**. To keep notes elsewhere, name the same scope and destination each time. For example, in Pi:

```text
/skill:atlas map ../workspace into ../notes
/skill:atlas changes ../workspace using the snapshot in ../notes
/skill:atlas refresh ../workspace into ../notes
```

Use one writer per destination. If Atlas can’t verify existing files, choose a fresh directory. Saves aren’t atomic: check both files after an interruption. The [skill](atlas/SKILL.md) guides the agent; the host enforces permissions.

## Alongside System2 (optional)

- Before a spec or gate, `ask "Where would I change fees?"` to ground the discussion in source.
- After a delivery merges, use `changes` to review the impact, then `map` to advance the baseline.
- Periodically or before a major decision, use `onboard` and request a few questions to check your understanding.

Atlas adds no hooks, starts no workflows, approves no gates and edits no specs.

## What was verified

Two independent passes exercised the fallback on disposable two-repository fixtures without running their code. The guide left the consumer unknown until both repositories were in scope, then traced the file handoff and rejection despite a misleading docstring and flagged an unproven retry claim. Links resolved and snapshots parsed.

Only maps wrote files. All four question styles and repeated comparisons were read-only. Changing the writer’s format exposed a mismatch with the unchanged reader. Refresh updated both files; an uncommitted edit triggered a rescan. Unrecognized destinations were refused without overwriting existing files, and a missing repository during refresh preserved the prior baseline.

Offline discovery in isolated homes found Atlas in Pi 1.10.0 (command listed, excluded from the model prompt), Claude Code 2.1.348 (user skills, not bare mode) and Codex CLI 0.177.4 (enabled; omitting `atlas/agents/openai.yaml` exposed Atlas in the implicit skill catalog). These checks did **not** establish live native invocation or consistent implicit-selection behavior. Interrupted saves and human comprehension were not tested.

Note: all checks above ran against the initial revision of [atlas/SKILL.md](atlas/SKILL.md). A subsequent editorial revision tightened snapshot size, clean-diff reinspection, guide repetition and publication wording and has not yet been re-exercised.
