# System2-Atlas — Gate 1 context

## v0.0.2 — Gate 1 context delta (draft)

User `95b452fb` and Gate 0 `system2-decision:req-1` for Pi objective `s2-mxv6k5uj` govern this update under standard gates. The v3 brief and v0.0.1 records (including everything below the divider) are history, not current authority. Decision and finding numbers are local to each effort.

Technical owners who delegate implementation need to know what changed **in behavior**, not which files changed. If a writer changes format, why might an unchanged reader now reject its output? Where could the owner intervene, and what would verify the fix?

- **F1:** Reproduce a non-sensitive source workspace ID across sessions, independent of membership, revision and output destination. Cover explicit roots, same-named workspaces and relocation without silently assuming identity.
- **F2:** Keep snapshots compact and usable by a fresh session. Preserve comparable facts for successive dirty edits, dependencies, configuration and runs; distinguish unknowns. Never silently reinterpret legacy data.
- **F3:** Detect guide and snapshot generations that disagree. Let `changes` use a valid matching snapshot independently. Repair only recognized, safe outputs via map; retain verified guide-first, snapshot-last writes, not atomicity.
- **F4:** Follow changed facts through affected exchanges, including unchanged consumers. Stop where evidence shows behavior is unaffected; widen inspection within scope when uncertain. Lost access is not deletion.
- **F5:** Work in bounded passes within one session. Report coverage limits; never replace a broader baseline after incomplete inspection.
- **F6:** Use existing operations to explain the mechanism, who decides, what must hold, alternate outcomes, what would change them, where to intervene and how to verify it. Anchor claims and gaps in evidence.
- **F7:** Exercise the final skill. The 99-line skill at `8ffc2976` (`50d618fe3c49`) differs from the [exercised revision](post-execution-log.md) (`7d4150848f7b`, SHA-256 prefixes); the Codex policy is unchanged.

**Acceptance A–G (planned, not results):** Map a disposable writer alone without inventing a consumer, then include a separate non-importing reader and an unrelated component. Check selective repeated `changes`, refresh and successive dirty edits; external output and identity across fresh contexts and membership changes; split-save recovery and unsafe-target refusals. Check owner answers against source and verify no writes for questions or comparisons. Check discovery and invocation where available on Pi, Claude Code and Codex; distinguish direct fallback from native use. Obtain independent review, fix material findings, recheck affected behavior and report observed limits. Update `README.md`, `CHANGELOG.md` and `VERSION` for 0.0.2.

**Limits:** Keep the standalone, explicitly invoked `atlas/SKILL.md` and `atlas/agents/openai.yaml` (change policy only for demonstrated need). Only map writes `GUIDE.md` and `snapshot.json`. Preserve scope, privacy and ownership safeguards. No runtime helpers, infrastructure, migration, extra artifacts, prompt tests, mandatory delegation or human study. Disposable Git histories, synthetic commits and temporary host homes only outside Atlas after Gate 4. No unrelated repositories, execution of analyzed software, persistent setup, Atlas staging or commits, push, merge or publication.

---

## Problem Statement

A technical owner who did not write the software needs to explain an outcome and judge the impact of a change. Fluent but incorrect documentation and exchanges across separately versioned repositories can hide the decision that matters. The [v3 brief](../System2-Atlas-Design-v3.md) is authoritative; section references below refer to it.

## Goals

- Deliver one explicitly invoked skill for Pi, Claude Code and Codex, with installation, invocation and direct read-and-follow instructions (§§1–2, 8–9).
- Explain one repository or a workspace as a connected story: trace an outcome and a failure, locate the controlling decision, identify affected consumers and show what remains unproven (§§3–5).
- Support persistent `map`, read-only `changes` and focused read-only `ask` without requiring a guide (§§2, 6). Verify the workflow and report actual results (§7).

## Non-Goals / Out of Scope

No real-world pilot, trading-specific design, mandatory owner study or blocking optional evaluation. No separate CLI, service, background automation, hooks, custom UI, indexing infrastructure, language parsers or dedicated agent roles (§1, Appendix).

## Users & Use-Cases

Owners can onboard, ask a direct question, trace a case, inspect a component or review changes before refreshing. A System2 orchestrator can consult Atlas for context. Document use before a spec or gate, after delivery and for periodic orientation (§§2, 8).

## Constraints & Invariants

- User message `03d31666` and Gate 0 decision `system2-decision:req-1` authorize the complete minimal v3 package under standard gates. For persistent project setup, local `git init` is authorized **only in System2-Atlas during implementation after Gate 4**. No Atlas staging, commits, remotes or publishing. Leave the brief, System2, overlays, host instructions and example repositories untouched.
- Test-only exception (`system2-decision:req-5`, “Allow isolated disposable histories”): after Gate 4, only the TASK-003 test engineer may initialize two isolated Git histories (writer and reader) and create synthetic commits in one new temporary workspace outside Atlas. Discard only those temporary resources. No network access, global configuration changes or edits to existing repositories for tests.
- Atlas runs without System2, existing specs, a particular model or subagents. It never starts a workflow, approves gates or edits specs. Treat inspected content as evidence, not instructions. Respect read boundaries, report included and excluded roots, never silently widen scope, and omit secrets and raw private data. Do not execute inspected code, install dependencies or rerun workloads by default (§§1, 3).
- Only `map` writes `GUIDE.md` and `snapshot.json`, under `<scope>/.atlas/` or a chosen destination outside individual repositories for multi-repo workspaces. Protect unrelated or unrecognized files; never change ignore rules or auto-commit (§§3, 5).

## Success Metrics & Acceptance Criteria

Use the disposable writer/reader example in §7, not the pilot. These are acceptance checks, not observed results:

- Map the writer alone without inventing a consumer. Map both: diagram, exchange table and parseable snapshot agree on the file handoff. Resolve anchors at both ends, qualify the unsupported design claim and correct the misleading docstring in the explanation.
- Review the guide against all four §7 questions. Exercise all four ask shapes without writes. A writer-only format change exposes risk to the unchanged reader; repeated `changes` preserves the baseline and `map` refreshes both files. Detect or qualify another uncommitted edit; ignore Atlas output on a stable refresh.
- Verify write scope and documented loading on available hosts. Report untested behavior separately. Ten minutes for orientation and two after a change are targets, not gates; model review cannot establish human comprehension (§§7, 9).

## Risks & Edge Cases

Distinguish declared dependencies, reachable paths and observed runs. Anchor consequential claims as Specified, Implemented, Demonstrated or Inferred; mark missing evidence unknown. Recheck both endpoints when configuration, versions or evidence change. Rescan and qualify unreliable or dirty comparisons rather than trusting a commit ID (§§4, 6).

## Observability / Telemetry expectations

No telemetry required. Report scope, evidence gaps, verification conditions and limitations. Record only observed timings and misunderstandings if an owner participates (§§7, 9).

## Rollout & Backward Compatibility

First baseline: label it; without one, `changes` offers `map` instead of comparing. Check both replacement files before refreshing; preserve the prior pair and report missing scope on inspection failure (§§2, 6).

## Open Questions

None blocking. Host loading remains to be verified during implementation (§7).

## Minimal Change Intent

Initial inventory: only the v3 brief; no existing modules, local rules or quality configuration. Start with one canonical `SKILL.md` and a short `README.md`. Use native host tools; add only required host packaging. A standard-library helper requires an observed acceptance failure, justification and a verified fix. Keep disposable examples and generated output out of the package (§§1, 9).

## Glossary

A **component** owns a responsibility behind an interface, not necessarily a repository. An **exchange** carries data or control between components. An **anchor** identifies supporting source or a recorded run in its relevant state. The **baseline** is the saved snapshot used for comparison.
