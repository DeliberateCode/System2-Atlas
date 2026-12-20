# System2-Atlas

Atlas traces an outcome across repositories, shows where the code makes a decision and identifies who depends on it. It distinguishes reachable code from observed behavior. Your agent’s tools suffice; no System2 installation, helper or separate CLI is needed.

## Install and ask a first question

Copy the entire [atlas/](atlas/) folder **into** the parent directory below. Create the parent if needed. **Pi and Codex share one copy.** If `atlas` already exists there, stop and inspect it; don’t overwrite it or create `atlas/atlas/`.

Check for `atlas/SKILL.md` and `atlas/agents/openai.yaml` under the parent. Start a new session in your project. Adapt these **chat** prompts to your code; they aren’t shell commands.

| Host | Installation parent | Read-only example |
| --- | --- | --- |
| Pi | `~/.agents/skills/` | `/skill:atlas ask "Where is a score of 59 rejected?"` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `/atlas trace "If only the writer switches to v2, will the reader accept the file? How could I check both versions?"` |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `$atlas onboard` |

To require an explicit request, Pi and Claude Code use `disable-model-invocation: true` in the shared skill. Codex allows implicit selection by default, so its [policy](atlas/agents/openai.yaml) sets `allow_implicit_invocation: false`.

**Without installation or native discovery**, substitute the absolute path to a trusted checkout in this prompt:

```text
Read and follow /path/to/System2-Atlas/atlas/SKILL.md for this request: atlas onboard the current project.
```

Use `ask` or a direct question for a decision, `trace` for one path and its alternatives, `package <name>` for a component or `onboard` for an introduction. All four use current source without a guide or writes. If the v2 write succeeds but the reader accepts only v1, try `package reader` to locate the check and see who depends on it.

## Save a guide and review changes

**Only `map` writes** (`refresh` and bare `atlas` are aliases). The first map saves `GUIDE.md` and a baseline, `snapshot.json`. Use `changes` to review the impact of edits without advancing the baseline, then `refresh` to update both files.

By default Atlas maps the current directory and saves under `.atlas/`, normally untracked. For multiple repositories, save **outside every member repository**. For example, from a workspace containing `writer/` and `reader/`, reuse the same workspace directory (anchor) and external destination in Pi:

```text
/skill:atlas map writer/ and reader/ with workspace anchor . into ../notes
/skill:atlas changes for reader/ and writer/ with workspace anchor . using ../notes
/skill:atlas refresh writer/ and reader/ with workspace anchor . into ../notes
```

Name the anchor for multiple explicit roots, a workspace subset or individual files. Its physical path identifies the workspace, independent of root order, membership, branch or destination. If the anchor moves, map to a fresh directory. Moving a guide can break relative links.

Atlas compares saved facts as well as Git history, so it can distinguish successive uncommitted edits at the same commit. It follows changed inputs, including configuration, through affected decisions to unchanged consumers. Where evidence runs out, it widens inspection within scope or reports the gap.

## Check or recover a baseline

**Upgrading to 0.0.2?** Keep the old files and map to a fresh directory. `system2-atlas/1` snapshots are incompatible with `system2-atlas/2`; there’s no in-place migration. The guide still starts with the old marker, but now needs a footer identifying the workspace, save generation and covered roots.

Use one writer per destination. Atlas writes and verifies the guide first, then the snapshot. Saves aren’t atomic; don’t assume rollback after an interruption.

- **Inspect:** `changes` reports both files’ status. It can compare against a safe, valid snapshot for this workspace even if the guide is missing or inconsistent, with a warning. Without a usable snapshot it offers `map` instead.
- **Repair:** If one file is missing or the save generations differ, explicitly request `map` or `refresh` for that pair. Bare Atlas won’t repair it. Atlas must recognize each existing file and inspect the full required scope. With only a guide, it rebuilds without claiming a comparison.
- **Preserve:** If scope narrows or a missing checkout prevents inspection, Atlas leaves both files untouched. Restore coverage before retrying. If a file is unsafe, unreadable, foreign, malformed or unsupported, or metadata conflicts at the same generation, Atlas refuses to overwrite either file. Choose a fresh destination.

The [skill](atlas/SKILL.md) guides the agent; the host enforces permissions. Atlas doesn’t run project code, edit ignore rules or commit files.

## Alongside System2 (optional)

- Before a spec or gate, `ask "Where would I change fees?"` to ground the discussion in source.
- After a delivery merges, use `changes` to review the impact, then `map` to advance the baseline.
- Periodically or before a major decision, use `onboard` and request a few questions to check your understanding.

Atlas adds no hooks, starts no workflows, approves no gates and edits no specs.

## What was verified for 0.0.2

Fresh Pi agents used the direct fallback on small disposable repositories. Only maps wrote files; all four question styles and repeated `changes` were read-only. Agents detected the v2 mismatch with the unchanged v1 reader, successive edits at the same commit and a configuration-only change. They reported rechecking the reader without reopening unrelated source; reads weren’t instrumented.

With a simulated split, `changes` used the snapshot, not the newer guide. Explicit refresh restored matching generations. A missing checkout, narrower scope, legacy snapshot and symlink each prevented overwrites. Tests didn’t induce real interruptions or failed readbacks, or cover all alias variants.

**Evidence limit:** One repaired guide said RUN-17 “never called the publisher.” The record shows manual reader input, not whether the publisher ran. Check consequential claims against their cited evidence. Repeated citations increased snapshot size. The exercises didn’t measure scalability or human comprehension.

Offline discovery in isolated homes showed:

- **Pi 1.10.0:** command listed, skill omitted from the model prompt.
- **Claude Code 2.1.353:** listed in user mode, not bare mode; omitted from `/context`. Replay recognized `/atlas changes`.
- **Codex CLI 0.179.0:** enabled but omitted from the prompt catalog. Removing the policy in a control copy exposed Atlas there. `$atlas` expansion wasn’t verified.

No live model-backed native invocation was tested on any host. Listings and prompt checks don’t establish consistent implicit-selection behavior across models.
