# Changelog

All notable changes to System2-Atlas will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
