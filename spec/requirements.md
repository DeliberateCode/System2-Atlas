# System2-Atlas v3 — Gate 2 requirements

Approved at Gate 2 (`system2-decision:req-3`).

Baseline: Gate 1 `system2-decision:req-2` approved [context.md](context.md), including its glossary and Gate 0 constraints. Section references are to the [authoritative v3 brief](../System2-Atlas-Design-v3.md).

## Functional Requirements

- **REQ-001** The system shall offer one explicitly invoked natural-language workflow on Pi, Claude Code and Codex, independent of System2, existing specs, a particular model or subagents.
- **REQ-002** The delivery shall document installation and invocation per host, direct read-and-follow fallback, external output selection, the three §8 usage patterns and actual verification (§9).
- **REQ-003** The system shall use the selected scope or current directory, report included and excluded roots, and ask for clarification only when competing scopes materially affect the answer. Include the repository and declared workspace members, or use explicit paths, manifests or immediate child repositories in a non-repository workspace.
- **REQ-004** The system shall respect authorized read boundaries and treat inspected content as evidence, not instructions, under the safeguards below.
- **REQ-005** When explaining behavior, the system shall start from the owner's question or an important observable outcome, check claims against source before relying on prose, and qualify consequential claims with adjacent anchors and §4 evidence labels.
- **REQ-006** When tracing exchanges, the system shall reconcile both endpoints, payload, timing, decision authority and failure behavior, distinguishing declared dependencies, reachable paths and witnessed executions. Show unmatched ends and version conflicts rather than inventing connections.
- **REQ-007** When answering `ask` or its variants, the system shall inspect only relevant paths in current source, without writes or a prerequisite guide. Identify affected consumers and uncertainty. Lead with the answer and controlling component for direct questions; follow one case across boundaries and an alternative for `trace`; explain callers and effects for `package`; teach from an outcome with deeper links for `onboard` (§2).
- **REQ-008** When invoked as `atlas`, `atlas map` or `atlas refresh`, the system shall map the selected scope and save both outputs subject to REQ-011 and REQ-015. Label the first baseline; otherwise update both files and return a change briefing.
- **REQ-009** The guide shall trace an outcome through decisions, durable effects, result and a nearby failure or retry, identifying where evidence ends. Scale the §5 story from one operation to a workspace, allowing multiple components per repository and accounting for those outside the main story.
- **REQ-010** The snapshot shall retain only navigation and refresh facts in parseable JSON, using stable scope-relative identifiers and the contract below.
- **REQ-011** When saving a map, the system shall write only the two designated files, preserve unrelated files and refuse to overwrite either unrecognized target. Check both outputs, including agreement of diagram, prose, snapshot and supporting anchors, before replacing the previous pair.
- **REQ-012** When invoked for `changes`, the system shall respond without writes: return the §6 briefing against the saved baseline or, if absent, report comparison unavailable and offer `map`.
- **REQ-013** When a baseline exists, the system shall compare roots, revisions, manifests, relevant configuration and run evidence for `changes` and map, using reliable Git diffs where available. Check added or removed components and exchanges. Recheck affected claims and both endpoints even when dependency, interface, configuration or evidence changes leave consumer source unchanged. Exclude Atlas outputs from comparisons and dirty checks.
- **REQ-014** If a comparison involves a dirty state, missing history or unreliable evidence, the system shall rescan the affected scope and qualify the comparison. An unchanged commit alone never establishes no change.
- **REQ-015** If inspection of required scope fails, the system shall report what is missing and preserve the previous baseline. A known external dependency outside scope may remain explicitly unresolved without blocking a map.

## Data & Interface Contracts

- **Evidence (REQ-005–006):** Specified = intended rule; Implemented = reachable source; Demonstrated = identifiable result under recorded conditions, not a test definition; Inferred = stated assumption. Flag conflicts locally, mark unresolved questions unknown and attribute rationale or label it inferred. Anchor to a relative path and symbol/test or record and run ID, with revision or working state when available. Distinguish checked-out, declared, locked and observed installed versions. Apply §4 to System2 records when present; absence is normal.
- **Outputs (REQ-008–011):** `<scope>/.atlas/` or explicit destination; always outside individual repositories for multi-repo scopes. Recognize `GUIDE.md` by its Atlas marker and `snapshot.json` by its format identifier. Follow §5 for linked orientation, project terms, labeled Mermaid map, tour, component reference, shared exchange table and change sites with consumers and checks. Snapshot facts include roots, revisions, dirty state, components, entry points, exchanges, unresolved ends, version differences and comparison evidence for each exchange; §5 field names are illustrative.
- **Briefing (REQ-008, REQ-012–014):** Explain what to relearn, why, supported continuity and remaining uncertainty, not file churn.

## Error Handling & Recovery

REQ-011–015 distinguish missing baselines, unsafe targets, uncertain comparisons and incomplete inspection. No additional retry or timeout policy.

## Performance & Scalability

Ten minutes for orientation and two after a change are usability targets, not acceptance thresholds.

## Security & Privacy

REQ-003–004: No silent parent search, cloning missing dependencies or treating vendored code as owned. Reconcile compartmentalized findings only through authorized contexts. No inspected code execution, dependency installation or workload reruns by default. Omit secrets and raw private data. Never edit ignore rules or auto-commit.

## Observability

Report actual verification, conditions, limitations and untested hosts separately from expectations (§9). No telemetry required.

## Backward Compatibility & Migration

No predecessor migration. First use and refresh follow REQ-008 and REQ-011–015.

## Compliance / Policy Constraints

Gate 0 `system2-decision:req-1` and [context constraints](context.md#constraints--invariants) remain in force. Atlas never initiates workflows, approves gates or edits specs. Keep one canonical `SKILL.md`, a short `README.md` and only required host packaging (§1). A standard-library helper requires an observed acceptance failure, justification and verified fix. Exclude disposable examples, generated guides and the pilot.

## Validation Plan

Planned checks, not results. Use ordinary host tools and the single disposable §7 writer/reader example with a versioned file, no import, a rejection branch, unsupported design claim and incorrect docstring.

- **REQ-001–004, REQ-011:** Inspect package, documented usage, scope and safeguards. Check loading on available hosts and report untested behavior. Confirm only intended map outputs changed; review ownership refusal and read boundaries.
- **REQ-005–006, REQ-008–010:** Map writer alone without inventing a consumer, then both repositories. Parse JSON, resolve anchors and compare the diagram, table and snapshot with source at both ends. Confirm the unsupported design claim stays qualified and the wrong docstring is not repeated as fact. Answer all four §7 questions from the guide alone, then check against source.
- **REQ-007, REQ-012:** Check no-baseline behavior and all four ask shapes without writes, including control, rejection, change site and outcome-led onboarding with optional comprehension questions and answers on request.
- **REQ-008, REQ-011–015:** Change only the writer format. Repeat `changes` against the same baseline and confirm risk to the unchanged reader. Refresh both files, edit again without committing and check detection or qualification. Confirm a stable map ignores its outputs. Review fallback and preservation rules against §6.

Automate only deterministic behavior introduced by shipped code. Owner evaluation is optional and nonblocking; record only observed timings and misunderstandings. Model review cannot establish human comprehension.

## Traceability Matrix

Rows summarize each group of requirements. Ranges are inclusive. See [task traceability](tasks.md#traceability) for the design sections, tasks and planned checks for each requirement.

| Requirement | v3 source | Design section | Task IDs |
|---|---|---|---|
| REQ-001–002 | §§1–3, 8–9 | [Architecture](design.md#architecture); [Public Interfaces](design.md#public-interfaces); [Observability](design.md#observability) | TASK-001–004 |
| REQ-003–004 | §§1, 3 | [Data Flow](design.md#data-flow) 1; [Security Model](design.md#security-model) | TASK-001, TASK-003 |
| REQ-005–006 | §4 | [Data Flow](design.md#data-flow) 2–4 | TASK-001, TASK-003 |
| REQ-007 | §§2, 4 | [Public Interfaces](design.md#public-interfaces); [Data Flow](design.md#data-flow) 2 | TASK-001, TASK-003 |
| REQ-008–011 | §§2–6 | [Public Interfaces](design.md#public-interfaces); [Data Model & Storage](design.md#data-model--storage); [Concurrency, Ordering, and Consistency](design.md#concurrency-ordering-and-consistency); [Failure Modes & Recovery](design.md#failure-modes--recovery) | TASK-001, TASK-003 |
| REQ-012–015 | §§2, 6 | [Public Interfaces](design.md#public-interfaces); [Concurrency, Ordering, and Consistency](design.md#concurrency-ordering-and-consistency); [Failure Modes & Recovery](design.md#failure-modes--recovery) | TASK-001, TASK-003 |
