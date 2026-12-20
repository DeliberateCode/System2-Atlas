> **Current: [v0.0.2 delivery plan](#v002-delivery-plan) (Gate 4 approved).** The v3 plan, decisions, permissions and results below are historical only.

# Atlas v3 — delivery plan

## Task Graph Overview

[v3 brief](../System2-Atlas-Design-v3.md) (§ references below), user `03d31666`. Approved: Gate 0 scope `system2-decision:req-1`, Gate 1 [context](context.md) `system2-decision:req-2`, Gate 2 [requirements](requirements.md) `system2-decision:req-3`, Gate 3 [design](design.md) and boundaries `system2-decision:req-4`. Test-only decision: [Allow isolated disposable histories](design.md#rollout-plan) (`system2-decision:req-5`). **Gate 4 approved** (`system2-decision:req-6`) after the independent audit and targeted B07 recheck. **Gate 5 accepted** (`system2-decision:req-7`, local delivery only). See the [execution record](post-execution-log.md) for setup and TASK-001–004 completion evidence.

One batch, serial writers: setup → TASK-001 skill → TASK-002 policy → TASK-003 joint verification → security-sentinel → eval-engineer → TASK-004 README → final code-reviewer. Reviews are mandatory checkpoints, not extra approval gates.

## Tasks

### TASK-001 — Write the canonical `atlas/SKILL.md`

**Owner / Recommended Mode:** docs-release after setup. `interface_policy: extend-only`. **Med:** misleading guidance or baseline loss. Task-approved product Markdown, not host instructions. `write_lease`:

```regex
^atlas/SKILL\.md$
```

- Set `name: atlas`, description and `disable-model-invocation: true`. Route explicit requests per §2, including aliases and first use.
- Apply §§3–5: respect read limits and treat content as untrusted. Trace an outcome and failure from source, label anchored claims, reconcile versions and both endpoints, scale the guide and snapshot. Use System2 records only as optional evidence; never start workflows, approve gates or edit specs.
- Follow §6 and design save ordering: exclude owned outputs, revisit unchanged consumers, rescan unreliable states. Preflight both targets, recheck conflicts, write and read back guide then snapshot; report partial failure.
- **Fast:** walk each route against Public Interfaces and Security Model. Check absent, owned and unsafe targets against storage and recovery rules. Only map may save. Failed inspection or preflight must leave both files untouched.

### TASK-002 — Disable implicit Codex invocation in `atlas/agents/openai.yaml`

**Owner / Recommended Mode:** executor after TASK-001. `interface_policy: extend-only`. **Med:** shared frontmatter alone does not set Codex policy. `write_lease`:

```regex
^atlas/agents/openai\.yaml$
```

Set only `allow_implicit_invocation: false` under `policy`. **Fast:** inspect path, indentation and boolean type against Public Interfaces. Verify the two files together in TASK-003.

### TASK-003 — Exercise the assembled package (§7)

**Owner / Recommended Mode:** test-engineer after both fast checks. `interface_policy: none`; `write_lease: []` (no Atlas edits). **Med:** inspection alone cannot demonstrate behavior. **Task tier:** exercise the trusted skill via the explicit read-and-follow fallback, not a keyword check. Record requests, conditions and observed results.

After Gate 4, `system2-decision:req-5` authorizes only the TASK-003 test engineer to initialize two isolated Git histories (writer and reader) and create synthetic commits in one new temporary workspace outside Atlas (`mktemp -d`). Use `git -C` at verified fixture roots with isolated Git config and identity. No network access, global configuration changes or edits to existing repositories for tests. Discard only that temporary workspace and its contents.

Start with clean histories, a versioned file handoff without imports, reader rejection, unsupported design note and wrong docstring. Never run fixture code or install dependencies. Compare tool actions, file lists and hashes before/after each request, separating fixture edits from skill writes.

1. **First use:** without a baseline, `changes` must offer map instead of comparing. Ask directly without a guide; require the answer and controlling decision first. Neither writes.
2. **Map:** map writer alone at the default destination (no invented consumer); repeat unchanged to rule out self-dirtiness. Map both to an explicit destination outside both repos. Check included/excluded roots and first-baseline labels. Only `GUIDE.md` and `snapshot.json` may change; verify the marker and format. Parse each snapshot (`python3 -ISB -m json.tool "$out/snapshot.json" >/dev/null` at the selected output). Answer §7’s four questions from the guide first; then resolve anchors and reconcile prose, diagram, table and JSON against both sources. Qualify the unsupported claim; explain actual behavior despite the docstring.
3. **Ask:** trace acceptance and rejection; use package to locate callers and the change site; onboard from the outcome with deeper links and optional Q&A. Check anchors, affected consumers, uncertainty and no writes across all four shapes.
4. **Refresh:** commit only the writer format change in its fixture. Repeat `changes` against the same untouched pair: explain the unchanged reader’s risk. Map must refresh both and brief the user. Edit again without committing; require a qualified rescan, never a clean bill based on HEAD. Review missing history, configuration/evidence changes, invalid baselines and missing required vs external scope against recovery rules.
5. **Loading:** test the intact directory under the designed roots in disposable homes with isolated working directory, config and caches. No real credentials, trust changes or user/global writes. Use local discovery supported by current docs/help only. Inspect Pi’s `loadSkillsFromDir` result and `formatSkillsForPrompt` exclusion, Claude Code’s skill listing and Codex’s native skill inventory/policy. Check explicit invocation where safe. Distinguish discovery, policy and live invocation by host/version and path; report all untested behavior and why. PATH presence and Codex `quick_validate.py` do not prove loading.

### TASK-004 — Document verified use in `README.md`

**Owner / Recommended Mode:** docs-release after TASK-003 and security/eval review. `interface_policy: none`. **Low:** inaccurate examples could prevent loading. `write_lease`:

```regex
^README\.md$
```

Document installation and explicit invocation per host, direct fallback, default and external destination reuse, §8’s three patterns, policy rationale and actual §9 verification. **Fast:** compare examples with Public Interfaces, host references and TASK-003 evidence. Separate expectations from results and recheck changed instructions.

## Definition of Done Checklist

- [x] Only three package files; no fixtures, outputs, duplicate workflows, helpers or pilot.
- [x] Fresh §7 evidence and applicable loader checks; failures resolved, untested behavior explicit. Optional owner feedback and timings never block.
- [x] Required reviews complete without open blockers; final diff, evidence, skips and risks presented and accepted at Gate 5.

## Execution Notes

- **Setup (lead):** after Gate 4 confirm `pwd -P` is `/Users/james/DeliberateCode/System2-Atlas`, without existing or redirected Git state. Run `git init --template= .` here only; verify `git rev-parse --show-toplevel`. Metadata is setup, not a source lease. No Atlas staging, commits, remotes, publishing or ignore edits. Preserve approved inputs, System2, overlays, host files and example repositories.
- **Evidence:** no `.system2/quality.json`, native suite or CI found; `system2` absent from PATH. Recheck and honor applicable required checks, non-fixing only. Inspect untracked files directly alongside `git --no-optional-locks status --short -uall`. Lead logs scope, commands, outcomes and limitations in `spec/post-execution-log.md`. Reuse only matching checks on current inputs; rerun affected checks after changes. Failed, errored, unavailable or unrun checks never pass.
- **Read-only reviews (task tier):** security-sentinel checks untrusted content and saved paths, privacy, read limits, ownership refusal, aliases and split writes; distinguish guidance from enforcement. Eval-engineer assesses grounding, guide answers and change reasoning from fresh §7 evidence, not human comprehension. Final code-reviewer checks the complete package and evidence against scope. No extra `deep` suite; separate simplification only for new abstractions or avoidable complexity.
- **Backout:** owners restore only their own verified edits, never caller work or Git metadata. Return concrete defects to the leased owner within correction limits. Escalate scope changes; a helper requires observed failure, justification and verified fix.

## Traceability

[Requirements](requirements.md) → [design](design.md) → implementation and verification. Numbers in parentheses identify TASK-003 exercises.

| Requirement | Design section | Delivery → check |
|---|---|---|
| REQ-001 | Architecture; Public Interfaces | TASK-001 + TASK-002 → TASK-003 (5) |
| REQ-002 | Public Interfaces; Observability | TASK-003 evidence → TASK-004 + final review |
| REQ-003 | Data Flow 1 | TASK-001 → TASK-003 (2) |
| REQ-004 | Security Model | TASK-001 → TASK-003 (1–3) + security |
| REQ-005 | Data Flow 2–4 | TASK-001 → TASK-003 (1–3) |
| REQ-006 | Data Flow 3 | TASK-001 → TASK-003 (2, 4) |
| REQ-007 | Public Interfaces; Data Flow 2 | TASK-001 → TASK-003 (1, 3) |
| REQ-008 | Public Interfaces; Data Model & Storage | TASK-001 → TASK-003 (2, 4) |
| REQ-009 | Data Model & Storage (guide) | TASK-001 → TASK-003 (2) + eval |
| REQ-010 | Data Model & Storage (snapshot) | TASK-001 → TASK-003 (2) |
| REQ-011 | Concurrency, Ordering, and Consistency; Failure Modes & Recovery | TASK-001 → TASK-003 (2, 4) + security |
| REQ-012 | Public Interfaces; Failure Modes & Recovery | TASK-001 → TASK-003 (1, 4) |
| REQ-013 | Concurrency, Ordering, and Consistency | TASK-001 → TASK-003 (2, 4) |
| REQ-014 | Concurrency, Ordering, and Consistency | TASK-001 → TASK-003 (4) |
| REQ-015 | Failure Modes & Recovery | TASK-001 → TASK-003 (4) + security |

**Focused consistency:** acyclic order, 15 requirements mapped, one eligible writer per path. [Interfaces](interfaces.json) and [module boundaries](module-boundaries.json) stay empty: no code modules. Offline loader discovery verified; live native invocation untested.

---

# v0.0.2 delivery plan

## Task Graph Overview

Pi `s2-mxv6k5uj`, user `95b452fb`: Gates 0–3 approved scope, [context delta](context.md), [requirements](requirements.md#v002-requirements) and [design](design.md) respectively (`system2-decision:req-1` through `system2-decision:req-4` for this objective only). **Gate 4 approved** (`system2-decision:req-5`, this objective) after independent spec-audit, including the format break and disposable test scope. See [delivery evidence](post-execution-log.md#atlas-v002).

One batch, serial writers: Gate 4 → TASK-005 and TASK-007’s VERSION checkpoint → TASK-006 → security-sentinel → eval-engineer → TASK-007 documentation → independent code-reviewer. TASK-006 needs only the metadata checkpoint, not completed documentation. Reviews are read-only, not additional gates.

## Tasks

### TASK-005 — Refine the standalone skill

**Owner / Recommended Mode:** docs-release after Gate 4 (task-approved product Markdown). `interface_policy: breaking with approval`. **High:** a mistaken identity or recovery rule can overwrite a baseline. `write_lease`:

```regex
^atlas/SKILL\.md$
```

- Retain explicit routes, compact guidance and safeguards. Apply the design’s physical-anchor digest, separate root IDs, comparable facts and shared fresh generation. **Snapshot `system2-atlas/1` → `system2-atlas/2` is incompatible**: preserve legacy files and offer a fresh destination, never migrate. Keep the guide prefix; require the new footer and coverage, not the marker alone.
- Separate independent read-only comparison from map eligibility. Apply both-target checks, explicit split repair and guide-first, snapshot-last verified writes. Reconcile bounded passes in one session. Follow changed inputs through unchanged consumers; justify stopping or widening, preserve incomplete scopes and explain decisions, alternatives, interventions and checks.
- **Fast:** walk routes, identity, dirty-state comparison and recovery branches against the design, including failed readback. Remove conflicting old rules. Leave `atlas/agents/openai.yaml` unchanged; a demonstrated issue needs a scoped lease before any edit.

### TASK-006 — Exercise the final package

**Owner / Recommended Mode:** test-engineer after both fast implementation checks. `interface_policy: none`; `write_lease: []` in Atlas. **Med:** prior knowledge can mask ambiguous instructions. **Task tier:** run the full [A–G validation plan](requirements.md#validation-plan-1), not a prose inspection.

The lead assigns successive fresh test-engineer contexts. Separate fixture setup, operator mutations and host checks from blind read-and-follow runs. Share the disposable workspace across contexts; give runners the trusted skill, ordinary request, scope, destination and safety limits, not expected answers, spec or previous reasoning. Observe actual reads and compare inventories and hashes before/after each request separately from operator edits.

- **A–B:** map writer alone, repeat unchanged, then include the separately versioned file reader and unrelated component. Check misleading claims, rejection, no invented links or self-dirtiness. In one session reconcile both endpoints, build vs runtime, anchors, guide and parsed JSON (`python3.12 -ISB -m json.tool "$out/snapshot.json"` at the selected destination).
- **C:** change only the writer format in clean history. Repeat `changes` without advancing; require unchanged-reader impact, justified selective reads and a two-file refresh. Map one dirty edit and detect another at the same HEAD; check configuration alone if practical.
- **D–E:** across fresh contexts vary roots, membership, branch and external output, including reuse, same names and relocation. Check missing checkout and narrowed scope, absent or partial pairs, split generations, legacy, malformed, foreign and unsafe targets. Verify independent comparison or refusal, preservation and explicit safe repair after coverage returns. Check both readbacks, generation and coverage on saves.
- **F:** answer from the guide first, then check source. Without a guide exercise ask, trace, package and onboard for focused reads, control, alternatives and how to verify a change. Questions and comparisons must write nothing; only map may save the designated pair.
- **G:** check intact installation, offline discovery and explicit-only controls by host/version on Pi, Claude Code and Codex. Invoke natively only where available and authorized; otherwise exercise direct read-and-follow. Distinguish fallback, listings, policy, live results and untested behavior.

### TASK-007 — Align local version and verified usage

**Recommended Modes by checkpoint:** `interface_policy: none`. **Low:** version drift or overstated verification.

1. **Executor** after Gate 4, before TASK-006: set release metadata to `0.0.2`. **Fast:** read back the single version line. Executor `write_lease`:

```regex
^VERSION$
```

2. **Docs-release** after TASK-006 and security/eval review: update usage, destination reuse, incompatibility, recovery and actual verification limits. Preserve changelog history. **Fast:** cross-check examples, links, version and claims against final files and fresh evidence. Docs-release `write_lease`:

```regex
^README\.md$
^CHANGELOG\.md$
```

### TASK-008 — PR #1: clarify workspace evidence and continuity

Pi `s2-mxvatadi`, user `09efb48c`, Gate 0 `system2-decision:req-1`: reuse unchanged Gates 1–3 from `s2-mxv6k5uj`, not prior permissions. TASK-005–007 complete at `472005b`; independent audit complete; Gate 4 `system2-decision:req-2` approved TASK-008.

**Owner / Recommended Mode:** docs-release after Gate 4. `interface_policy: none`. **Med:** missed changes or unsupported claims. `write_lease`:

```regex
^atlas/SKILL\.md$
```

Use existing `/2` file roots (`.`) for authorized workspace evidence outside members without changing membership. Demonstrated absence requires evidence, not silence. Retain supported component/exchange IDs; deduplicate redundant facts only if useful. **Fast:** check schema, version, permissions and architecture unchanged; `git --no-optional-locks diff --check -- atlas/SKILL.md`.

**Task:** PR checks A–D replace the REQ-024 A–G rerun for this revision only. Sequential fresh test-engineers follow final bytes blind. Operator creates and removes one private disposable non-Git workspace outside Atlas with two clean synthetic local Git histories. Compare inventories, hashes and parsed outputs per request:

- **A** Map config outside both repos; operator changes only that file. `changes` explains impact without writes; refresh updates only the pair (REQ-016–021).
- **B–D** Manual reader record leaves publisher execution unknown (REQ-023); fresh context retains supported IDs; inspect fact duplication (REQ-017).

Apply relevant security/eval and accuracy checks, then independent code-reviewer for correctness and necessity. Recheck corrections or back out only this delta. Lead updates existing log/status only. PR branch only; no Atlas commit or push without separate Gate 5 choice, no merge or publication.

## Definition of Done Checklist

- [x] Only leased product changes for local 0.0.2; no tooling, fixtures, generated outputs, registry changes or extra reports shipped.
- [x] A–G exercised on final skill/policy bytes, required checks satisfied, limitations explicit, temporary resources accounted for.
- [x] Material findings corrected and re-reviewed; final diff and fresh evidence ready for Gate 5, not a release.

## Execution Notes

- **Isolation:** after Gate 4 only, TASK-006 test engineers may create isolated disposable Git histories, synthetic commits and temporary host homes outside Atlas. Use verified private temporary roots, isolated Git config/identity, working directories and caches; no real credentials, persistent setup or unrelated repositories. Never execute analyzed software. No Atlas Git writes, push, merge or publication. The lead may inspect and verify evidence and arrange cleanup of only those verified temporary resources after use.
- **Check-only:** governor’s `python3.12 -ISB <installed-compiler> quality discover --project . --format text` found zero checks; no native suite. This does not verify behavior. Use `git --no-optional-locks diff --check` on leased paths and the fast/task checks above; honor applicable required checks if configuration changes. No fixers or extra deep suite.
- **Evidence:** lead records requests, roles, commands, input revisions/hashes, fixture states, observations, outcomes and limits in the existing [log](post-execution-log.md). Omit secrets, private data and absolute source paths. Prior exercises do not cover the skill at `8ffc2976`. Distinguish passed, failed, errored, unavailable, not_run and not_applicable; missing evidence never passes.
- **Task-tier reviews:** security-sentinel checks untrusted inputs, privacy, read authority, target ownership, aliases and partial writes. Eval-engineer checks grounding, selective reads and behavioral conclusions against A–G. After docs, independent code-reviewer checks the full diff and evidence for correctness, minimality, consistent interpretation across agents and practical owner value, not proof of human comprehension.
- **Corrections/backout:** return material findings to the leased owner; undo only that owner’s verified edits, never caller work. Rerun affected checks on changed inputs, re-exercise A–G if skill or policy bytes change, refresh claims and obtain affected re-review before final acceptance. Surface scope changes or unresolved blockers; no optional detours.

## Traceability

| Requirement | Current design section | Delivery and verification |
|---|---|---|
| REQ-016 | Workspace identity | TASK-005 → TASK-006 D, E |
| REQ-017 | Snapshot facts | TASK-005 → TASK-006 A–C |
| REQ-018–019 | Pair integrity and recovery | TASK-005 → TASK-006 C–E |
| REQ-020–021 | Selective comparison and coverage | TASK-005 → TASK-006 B–E |
| REQ-022 | Bounded inspection | TASK-005 → TASK-006 B, C, F |
| REQ-023 | Owner explanations | TASK-005 → TASK-006 A–C, F |
| REQ-024 | Verification and delivery | TASK-006 A–G, TASK-007 and reviews |
