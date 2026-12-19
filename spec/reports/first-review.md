# System2-Atlas — First independent review

**Authority:** [System2-Atlas-Design-v3.md](../../System2-Atlas-Design-v3.md). All file and line references below are relative to the repository root at the time of review.

## Executive verdict

| Question | Verdict |
|---|---|
| Does the implementation achieve the intended outcome? | **Yes, for the representative cases exercised.** |
| Is it as minimal as reasonably possible? | **Architecturally yes; instructionally, not quite.** |
| Would I ship it as implemented? | **Yes.** I found no release-blocking defect. |

Atlas is close to the architecture anticipated by the v3 design. The installed product consists of one canonical skill and one necessary two-line host policy. There is no executable code, installation framework, persistent service or System2 runtime dependency.

Its strongest feature is that it teaches the owner **how an outcome is produced and who controls it**, rather than simply describing repository contents.

The main opportunity is to make the instructions less likely to produce oversized snapshots, unnecessary source inspection and repetitive explanations as systems grow.

**Review scope:** At review time, Git contained no commits or tracked files. I inspected all 11 files present in the working directory, totaling 732 lines, including the original design and seven development records. I treated prior reports, specifications and test results as evidence to investigate, not proof of correctness. I independently exercised the skill using disposable repositories outside the project. The review left the repository unchanged and the disposable workspace was removed. This report was saved afterward and is excluded from the counts.

## Functional findings

### Independent behavioral verification

I constructed a fresh example rather than reproducing the previous verification fixture:

- A writer publishes a versioned JSON result containing a count.
- A separately versioned reader consumes the file without importing the writer.
- The reader rejects unsupported versions.
- Its docstring incorrectly promises backward compatibility.
- A design record promises three retries that are not implemented.
- A historical observation demonstrates a narrower, manually supplied input.
- An unrelated utility provides a check on inspection scope.

I exercised the unchanged `atlas/SKILL.md` through the documented read-and-follow mechanism in isolated agent contexts. I examined the generated guides and snapshots, checked source anchors and JSON parsing, and compared file inventories and hashes between requests. Inspection lists were reported by the agents; output files and their preservation were checked independently. No inspected project code was executed.

| Exercise | Observed result |
|---|---|
| Direct question without a guide | **Pass.** Identified the exact acceptance decision without generating a map or inspecting the unrelated utility. |
| `changes` without a baseline | **Pass.** Explained that comparison was unavailable and offered `map`. |
| Writer-only map | **Pass.** Explained publication without inventing a consumer. |
| Stable writer refresh | **Pass.** Excluded Atlas outputs from dirty-state reasoning. |
| Bare `atlas`, multi-repository | **Pass.** Connected both endpoints through the shared file in the diagram, table and snapshot. |
| Incorrect documentation | **Pass.** Distinguished the actual rejection behavior from the false docstring and unimplemented retries. |
| Historical evidence | **Pass.** Limited demonstrated behavior to the recorded standalone check. |
| `trace`, `package`, `onboard` | **Pass.** Produced distinct explanations, including downstream impact and comprehension questions. |
| Writer-only committed format change | **Pass.** Two independent `changes` requests identified the incompatible unchanged reader. |
| Read-only preservation | **Pass.** All questions and change comparisons preserved the generated files. |
| `refresh` after the change | **Pass.** Updated both files and explained the new outcome. |
| Subsequent uncommitted edit | **Pass.** Detected schema 2 → 3 at the same commit and explained why the reader still rejects it. |
| Unrecognized destination | **Pass.** Refused to overwrite unrelated notes. |
| Missing repository during refresh | **Pass.** Preserved the previous baseline and qualified the missing evidence. |

### Does it teach the owner effectively?

Yes. The initial workspace guide answered all four questions from v3 §7 near the beginning, without requiring the reader to reconstruct the system from its component reference.

The most useful explanation produced during onboarding was:

> The writer chooses what to send; the reader decides what to accept.

The subsequent briefing was similarly effective:

> The writer now produces results the reader rejects. The schema changed from `1` to `2`, but the reader still accepts only `1`.

The implementation successfully separates authority, mechanism, consequences and uncertainty. In the example, `writer/publish.py:9` selected the outgoing schema, while `reader/display.py:9–11` controlled acceptance. The historical check D17 only established that a manually supplied schema-1 result printed `4`; it did not demonstrate end-to-end delivery or rejection.

| Owner capability | Assessment |
|---|---|
| Understand what an unfamiliar system does | Strong |
| Understand responsibilities and interconnections | Strong |
| Follow an operation across repositories | Strong |
| Locate consequential decisions | Strong |
| Distinguish intent, implementation, observation and inference | Strong |
| Identify missing evidence | Strong |
| Relearn only what changed | Strong briefing; some unnecessary inspection underneath |

The relevant instructions are present in `atlas/SKILL.md:13–22,44–58,62–83`, rather than existing only in specifications.

Human comprehension and the ten-minute/two-minute usability targets remain unmeasured. The small example cannot establish performance on a large production workspace.

### Material improvement opportunities

None of the following prevented successful operation.

#### F1 — Snapshot instructions permit unnecessary inventory growth

**Priority: Medium.** References: `atlas/SKILL.md:87–93`; v3:97–117,121–125.

The skill correctly requires enough saved information to compare dirty states and changed evidence. However, it does not sufficiently distinguish **material comparison facts** from a general inventory of working-tree contents.

| Scope | Project files | Guide | Snapshot |
|---|---:|---:|---:|
| Writer alone | 1 | 491 words | 83 lines |
| Both repositories | 5 | 771 words | 164 lines |
| After refresh | 5 | 860 words | 172 lines |

The writer-only snapshot recorded a working-tree hash, HEAD blob, index blob and empty change lists for a clean, single-file repository. The workspace snapshot recorded individual hashes for every project file, including the unrelated utility. These were actual generated results, not hypothetical interpretations of the prompt.

**Consequence:** On a substantial workspace, the snapshot could become expensive to generate, load and maintain without proportionately improving the owner's understanding or change detection.

**Smallest correction:** Explicitly prefer Git revisions and reliable diffs for clean tracked files. Retain additional values or fingerprints only where necessary to compare material behavior, dirty state or evidence outside reliable history. Discourage complete file inventories. Do not introduce a stricter schema or a snapshot generator.

#### F2 — Incremental refresh could more explicitly limit inspection

**Priority: Medium.** References: `atlas/SKILL.md:45–47,58,62–68`; v3:121–127.

Both clean-history change comparisons correctly revisited the unchanged consumer. Both also reported inspecting every project file, including the independent date-formatting utility.

**Consequence:** This is insignificant in a five-file fixture but could become costly across substantial repositories. The instructions establish correct invalidation rules but could establish a clearer stopping condition.

**Smallest correction:** Tell the agent to use reliable diffs and saved relationships to identify affected explanations, inspecting unchanged source only where needed to verify consequences. Retain broader rescanning for dirty, incomplete or unreliable comparisons. The objective is incremental reasoning, not merely an incremental response after a comprehensive reinspection.

#### F3 — Guide requirements still encourage repetition

**Priority: Low.** References: `atlas/SKILL.md:74–83`; v3:84–93.

The generated guide was readable and well organized. Nevertheless, the same small exchange appeared in the introduction, diagram, tour, interface table and change guidance. The writer-only guide devoted 491 words to a 13-line example. It was accurate, but more expansive than necessary.

**Consequence:** Repetition can make the most useful explanation harder to find. Most of this pressure originates in the required output contract, not an implementation departure from v3.

**Smallest correction:** Give the agent explicit permission to combine sections and avoid repeating facts already established elsewhere, while retaining the behavioral story, failure case, anchors and navigable reference. This matters more than imposing a word limit.

#### F4 — Publication instructions are more procedural than necessary

**Priority: Low.** References: `atlas/SKILL.md:26–40,95–102`.

The safety rules are sound. The refusal and missing-repository exercises demonstrate their value. However, the skill repeatedly specifies inspection, ownership, target identities, conflict checks, draft validation, readback and failure reporting across different sections.

**Consequence:** Overlapping rules consume context and make the publication policy harder to maintain consistently.

**Smallest correction:** State destination and ownership requirements once, then reference them in a shorter publication sequence. Retain the single-writer assumption, preflight, preservation of the old baseline on failed inspection, verification and honest reporting of partial saves.

### Portability

I independently checked native discovery with isolated temporary homes, without using existing credentials or modifying installed configuration.

| Host | Independent observation | Not established |
|---|---|---|
| Pi 1.10.0 | Native RPC listed `skill:atlas` from the documented installation location. | Live model-backed invocation. |
| Claude Code 2.1.348 | Native discovery listed Atlas; the slash command recognized `/atlas` and its arguments. | Successful model-backed execution. |
| Codex CLI 0.177.4 | Native inventory listed Atlas as enabled. An isolated comparison showed that omitting the policy file made Atlas appear in the implicit skill catalog. | Successful explicit model-backed execution. |

The Codex comparison independently justifies `atlas/agents/openai.yaml:1–2`. It is not speculative packaging. `README.md:5–23,50–56` accurately distinguishes installation, fallback and verification limitations. I found no justification for separate implementations for any host.

Other unverified cases include interrupted writes, complicated manifest-selected workspaces, compartmentalized access, changed installed dependencies and live behavior at production scale.

## Simplification opportunities

### Current footprint

| Category | Files | Lines | Loaded as skill instructions? |
|---|---:|---:|---|
| Canonical skill | 1 | 102 | Yes |
| Codex policy | 1 | 2 | Host metadata |
| README | 1 | 56 | No |
| Original v3 design | 1 | 173 | No |
| System2 development records | 7 | 399 | No |
| **Total at review time** | **11** | **732** | |

The installed skill is **two files and 104 lines**, not a 732-line product. The canonical skill is approximately 13,000 characters, or an estimated **2,800–3,300 instruction tokens**, depending on tokenizer.

### Recommendations by implementation element

Estimated reductions are approximate and refer to physical lines in the reviewed formatting.

| File or section | Current purpose | Recommended action | Estimated reduction | Capability lost or risk introduced |
|---|---|---|---:|---|
| `atlas/SKILL.md:1–22` | Explicit invocation, role and request routing | **Retain** | 0 | Removing distinctions risks accidental writes or inappropriate answers. |
| `atlas/SKILL.md:24–40` | Scope, inspection safety and baseline selection | **Consolidate** overlapping safety rules with publication | 2–3 lines | Low if ownership and boundary rules remain explicit. |
| `atlas/SKILL.md:42–58` | Source-first investigation, exchanges and evidence grounding | **Retain** | 0 | This is the central intellectual capability of Atlas. |
| `atlas/SKILL.md:60–68` | Incremental comparison and briefing | **Simplify** around affected paths and stopping conditions | 0–1 line | Excessive narrowing could miss indirect effects; preserve invalidation rules. |
| `atlas/SKILL.md:70–83` | Outcome-led guide and reference contract | **Simplify** by allowing combined, nonrepetitive presentation | 1–2 lines | Low if all important answers remain available. |
| `atlas/SKILL.md:85–93` | Persistent comparison facts | **Simplify** and explicitly exclude unnecessary inventories | 0–1 line | Preserve material dirty-state and evidence comparisons. |
| `atlas/SKILL.md:95–102` | Safe publication and partial-failure handling | **Consolidate** with earlier target checks | 2–3 lines | Avoid weakening overwrite protection or implying atomic saves. |
| `atlas/agents/openai.yaml` | Disable implicit Codex selection | **Retain** | 0 | Removal measurably changes implicit discovery. |
| `README.md` | Installation, usage, limitations and delivery evidence | **Retain** | 0 | Removing content would weaken required distribution documentation. |
| `System2-Atlas-Design-v3.md` | Authoritative product definition | **Retain** | 0 | Loss of design authority. |
| `spec/context.md`, `spec/requirements.md`, `spec/design.md`, `spec/tasks.md` | Approved development and traceability records | **Retain** as historical records; avoid maintaining as parallel product definitions | 0 recommended | Removing them loses development provenance, not runtime capability. |
| `spec/interfaces.json`, `spec/module-boundaries.json` | Empty System2 development contracts | **Retain** with the historical records; omit in a greenfield implementation without those requirements | 0 recommended | Removal breaks historical references; no Atlas capability would be lost. |
| `spec/post-execution-log.md` | Execution evidence and approval history | **Retain** outside the installed skill | 0 | Loss of historical verification evidence. |

### Estimated total reduction

For the existing implementation, I would target:

- **Files removed:** 0.
- **Instruction lines removed:** approximately 5–10.
- **Loaded instruction tokens saved:** approximately 250–450, or roughly 10–15%.
- **Generated-output savings:** potentially much larger, but not responsibly quantifiable from a five-file example.

The most valuable reduction is not in the skill's own line count. It is in the amount of unnecessary information an agent subsequently collects, serializes, rereads and presents.

### Development records versus runtime complexity

The seven original `spec/` files account for **399 lines, approximately 55% of the reviewed working directory's textual line count**. They include substantial repetition of the original design, requirements matrices, role assignments, approval references, execution leases and review sequencing. None is needed to operate Atlas.

Had I designed Atlas independently without the requirement to follow the active System2 development process, I would not have created that much supporting material. The original design, implementation and concise verification account would have been sufficient.

However, v3:11 explicitly required the applicable development process. These records are excluded from installation, and deleting accepted history now would deliver no runtime benefit. I would not authorize their retrospective removal merely to improve repository statistics.

## Recommended final structure

### Smallest product repository, if starting from scratch

```text
System2-Atlas/
├── README.md
├── System2-Atlas-Design-v3.md
└── atlas/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

The existing repository can additionally retain `spec/` as its historical System2 development record.

### Installed skill

```text
atlas/
├── SKILL.md
└── agents/
    └── openai.yaml
```

This is already the correct installed structure. A materially simpler architecture would either remove the necessary Codex policy or sacrifice essential behavioral instructions. Neither is justified.

I would retain a single skill rather than splitting mapping, comparison, evidence and publication into separately loaded supporting documents. Although a focused question does not need every mapping instruction, the current prompt is small enough that additional files and conditional loading would introduce unnecessary maintenance and navigation costs.

## Prioritized recommendations

### Required before shipping

**None identified.** The independently exercised implementation satisfies the principal functional acceptance criteria. The limitations of native-host verification are appropriately disclosed.

### Worth simplifying before shipping

1. **Constrain snapshot growth.** Avoid redundant per-file inventories where reliable Git history already supplies the comparison.
2. **Make incremental inspection more explicit.** Revalidate affected explanations and consumers without routinely reopening unrelated source.
3. **Reduce explanatory repetition.** Allow compact combined sections when they teach the same outcome more effectively.

### Optional improvements

- Consolidate overlapping destination and publication instructions.
- Establish that the original design and canonical skill are the continuing product authorities, while completed System2 records remain historical.
- Exercise live native invocation when convenient and authorized, without making it a prerequisite for this review.

### Changes explicitly not recommended

- Adding Python or shell helpers.
- Introducing a CLI, installer or package manager.
- Creating a formal snapshot schema or validation framework.
- Adding per-language dependency analysis.
- Splitting instructions into host-specific variants.
- Introducing dedicated agents or mandatory secondary reviews.
- Adding automated prompt-wording tests or golden documentation snapshots.
- Removing evidence labels, source anchors, failure-path analysis or consumer revalidation.
- Deleting historical development records solely to reduce file count.
- Making human evaluation or the trading-system pilot a release condition.

### Minimum set of changes I would authorize

**One small editorial revision to `atlas/SKILL.md` only.** It should clarify three principles:

1. Save material comparison facts, not a repository inventory.
2. Reinspect what changes can affect, not everything previously inspected.
3. Explain each important fact once, then reference it where useful.

No new files, executable code, dependencies, infrastructure or development workflow are warranted for the implementation.

**Final judgment:** Atlas already has the right architecture and demonstrates the intended owner-facing value. Its remaining risk is not insufficient analytical capability; it is allowing that capability to produce more analysis and documentation than the owner needs.
