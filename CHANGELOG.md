# Changelog

All notable changes to System2-Atlas will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.2] - 2026-12-20

### Changed

- **Breaking snapshot format:** `system2-atlas/2` ties the snapshot and guide to a stable workspace directory and a shared save generation. Keep `system2-atlas/1` files and map to a fresh destination; no in-place migration.
- `changes` reports the pair’s status and can use a valid matching snapshot independently. Repairing a missing file or mismatched generations requires explicit `map` or `refresh` and full required inspection.
- Incremental review follows changes in source, configuration and dependencies through unchanged consumers, including across successive uncommitted edits. Explanations show what would change an outcome, where to intervene and how to check it.

### Verification notes

- [Pi fallback exercises and offline host checks](README.md#what-was-verified-for-002) covered the updated skill. One guide overstated what a recorded run ruled out. Live native invocation and real write interruptions remain untested.

## [0.0.1] - 2026-12-19

Initial System2-Atlas skill package.

### Added

- **`atlas/SKILL.md`** — canonical explicitly-invoked skill (`disable-model-invocation: true`) with no helper scripts, CLI or System2 runtime dependency:
  - Read-only requests (`ask`, `trace`, `package`, `onboard`, `changes`) and write requests (`map`, `refresh`, bare invocation) producing `GUIDE.md` and `snapshot.json` (`system2-atlas/1`).
  - Source-first behavioral tracing across single or multiple repositories, cross-boundary exchange reconciliation, optional System2 record discovery, and anchored evidence labels (`Specified`, `Implemented`, `Demonstrated`, `Inferred`).
  - Incremental change comparison with unchanged-consumer rechecks, dirty-state/missing-history rescans, destination ownership checks, and ordered write-with-readback publication.
  - Post-review editorial tightening to avoid per-file snapshot inventories on clean Git history, limit clean-diff reinspection to affected paths, reduce guide repetition, and consolidate destination/publication rules.
- **`atlas/agents/openai.yaml`** — Codex skill policy disabling implicit invocation (`allow_implicit_invocation: false`).
- **`README.md`** — installation and explicit invocation instructions for Pi, Claude Code and Codex, direct read-and-follow fallback, destination and safety guidance, optional System2 usage patterns, and verification status.
- **`VERSION`** — initial package version (`0.0.1`).
- **`LICENSE`** — MIT license.

### Verification notes

- Behavioral fallback exercises (two independent passes on disposable multi-repository fixtures) and offline host discovery checks (Pi 1.10.0, Claude Code 2.1.348, Codex CLI 0.177.4) passed against the pre-editorial revision of `atlas/SKILL.md`.
- Re-verification after the editorial revision of `atlas/SKILL.md`, live native host invocation, interrupted saves, and human comprehension remain untested.
