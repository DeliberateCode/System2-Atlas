> **Current: [v0.0.2 requirements](#v002-requirements) (Gate 2 draft).** The v3 record, its authorities and approvals are historical.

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

---

# v0.0.2 requirements

[Gate 1 context](context.md) (`s2-mxv6k5uj`, user `95b452fb`, `system2-decision:req-2`) governs. Retain [Atlas at `8ffc2976`](../atlas/SKILL.md) except as refined here: standalone explicit invocation, existing routes and aliases, source-first anchored evidence, compact guides and safeguards. Only map writes; questions and `changes` are read-only.

## Functional Requirements

- **REQ-016** Atlas shall specify and use one reproducible, non-sensitive source ID convention distinguishing same-named workspaces across sessions, independent of membership, order, branch, revision and destination. For multiple explicit roots use the caller’s stable workspace anchor, asking if unclear. Relocation requires a fresh baseline unless continuity is explicitly established.
- **REQ-017** When saving a snapshot, Atlas shall preserve compact facts comparable across sessions and successive dirty edits at the same HEAD, identifying unknowns.
- **REQ-018** When asked for `changes`, Atlas shall report pair status and compare against an independently safe, valid snapshot for this workspace. Qualify the comparison if the guide is missing or inconsistent. Without a usable snapshot explain why and offer safe mapping instead.
- **REQ-019** When mapping, Atlas shall follow the recovery rules below and verify both outputs share the workspace ID and a fresh save generation.
- **REQ-020** When comparing or refreshing, Atlas shall isolate changed source, membership, contracts, dependencies, settings and evidence using reliable diffs and saved facts, including staged, unstaged, relevant untracked and non-Git changes. Follow affected paths through both exchange ends, unchanged consumers and indirect or non-import dependencies until evidence rules out further impact. Where uncertain, widen within scope and report unresolved limits. Refresh affected explanations on map.
- **REQ-021** If history, access or coverage is incomplete, Atlas shall qualify findings. Equal revisions or dirty flags cannot prove stability. Distinguish verified removal from missing checkouts, lost access and narrower selection. Preserve both outputs on incomplete required inspection or narrowed selection; known external gaps may remain explicit.
- **REQ-022** Atlas shall work in bounded passes within one session, reconciling compact findings and gaps across boundaries. Host delegation is optional and requires scoped authorization.
- **REQ-023** When explaining behavior, Atlas shall show how the outcome arises, who decides, what must hold, what would change it, where to intervene, affected consumers and how to verify the effect. Fit the owner’s question without templates; distinguish inference, gaps and proposed checks from demonstrated runs.
- **REQ-024** The delivery shall exercise the final skill against A–G, obtain independent review, fix material findings and rerun affected checks. Update `README.md`, `CHANGELOG.md` and `VERSION` for local 0.0.2 with observed limits.

## Data & Interface Contracts

Stable JSON vocabulary (REQ-017–019):

- Format, workspace, generation; roots, revisions, working states; stable component IDs, responsibilities and entry anchors.
- Exchanges: endpoints or gaps, mechanism, contract, timing, authority, failures and evidence at both ends. Material configuration, dependencies and versions.
- Provenance: evidence labels, state-specific anchors and available run IDs, conditions, results and references. Past demonstrations do not prove current behavior. Unknown is neither absent nor unchanged.
- Safe values, fingerprints or references where history cannot distinguish states. No redundant Git inventories, raw code, private data or copied guide.

## Error Handling & Recovery

REQ-018–019: check targets independently where safe. Missing means confirmed absent. Recognition requires an intact, supported output for this workspace with a generation. Keep the guide’s `<!-- system2-atlas/1 -->` prefix; it alone cannot establish ownership.

- Unsafe, inaccessible, foreign, malformed, unrecognized or incompatible target: preserve both and offer a fresh destination. This vetoes repair, not independent read-only comparison.
- Otherwise: first map if both absent; refresh if generations match. If one is missing or generations differ, warn and require explicit map repair after full required inspection.
- Preflight drafts and targets; recheck both targets before each write. Write `GUIDE.md` first and `snapshot.json` last, verifying each against its draft by readback before continuing and parsing the saved JSON. On conflict, interruption or failed verification stop, report each observed state or unknown and flag possible split. No atomicity or presumed rollback.

## Performance & Scalability

Avoid reopening unrelated unchanged source. Neither dirty state nor missing history alone warrants a full rescan (REQ-020–022).

## Security & Privacy

Retain read boundaries, destination and alias checks, one writer and inert handling of untrusted inputs. IDs and saved paths grant no access. Never execute analyzed software.

## Observability

Report coverage, gaps, behavioral impact, supported continuity and actual save status. No telemetry.

## Backward Compatibility & Migration

Identify legacy or incompatible data explicitly; no reinterpretation, migration or in-place upgrade. Exclude only identified Atlas outputs from comparisons.

## Compliance / Policy Constraints

[Current limits](context.md) apply. Change Codex policy only for demonstrated need. No helpers, infrastructure, extra artifacts, prompt tests or human study. Disposable histories and temporary host homes only outside Atlas after Gate 4. No persistent setup, Atlas Git writes or release publication.

## Validation Plan

Planned, not results. Observe actual reads and before/after file state; separate operator edits from Atlas writes.

- **A** Map a disposable writer alone with rejection, misleading docs and unsupported design claims. Check against source; no invented consumer. Repeat to exclude self-dirtiness.
- **B** Add a separately versioned reader connected by file, not import, and an unrelated component. In one session reconcile diagram, table and parsed snapshot with both endpoints, rejection and authority. Separate build from runtime and prior runs from current evidence.
- **C** Change only the writer format in clean history. Repeat `changes` against the untouched baseline, verify risk to the unchanged reader, then refresh both outputs. Map a dirty edit and compare another at the same HEAD; try configuration alone if practical. Check selective reads and justified stopping before unrelated source.
- **D** In fresh contexts vary membership, explicit roots, branch and output; reuse an external destination. Check stable identity, same-basename separation, relocation and refusal to shrink coverage.
- **E** Check absent pair, either missing file, interrupted/split generations, legacy, malformed, unrelated and unsafe targets, and a missing checkout. Verify qualified comparison or refusal, preservation and explicit safe recovery once coverage is restored.
- **F** Answer owner questions from the guide first; verify against source. Test ask, trace, package and onboard without a guide for focused reads, alternatives, intervention and verification. Confirm no writes for questions or comparisons.
- **G** Check isolated installation, discovery and explicit-only controls on Pi, Claude Code and Codex. Invoke live only where available and authorized; otherwise use direct read-and-follow. Report fallback and untested behavior by host/version.

## Traceability Matrix

Proposed v0.0.2 sections and tasks only: TASK-005 skill, TASK-006 verification, TASK-007 release docs/version.

| Requirement | Context | Design section | Task IDs | Checks |
|---|---|---|---|---|
| REQ-016 | F1 | Workspace identity | TASK-005, TASK-006 | D, E |
| REQ-017 | F2 | Snapshot facts | TASK-005, TASK-006 | A–C |
| REQ-018–019 | F3 | Pair integrity and recovery | TASK-005, TASK-006 | C–E |
| REQ-020–021 | F4–F5 | Selective comparison and coverage | TASK-005, TASK-006 | B–E |
| REQ-022 | F5 | Bounded inspection | TASK-005, TASK-006 | B, C, F |
| REQ-023 | F6 | Owner explanations | TASK-005, TASK-006 | A–C, F |
| REQ-024 | F7 | Verification and delivery | TASK-006, TASK-007 | A–G, review and release cross-check |
