# Athena Methodology

[![Methodology Version](https://img.shields.io/badge/methodology-v1.23.0-blue)](changelog.md)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-green)](LICENSE)

Public methodology for [Athena Index](https://athenaindex.com) — credibility infrastructure for public figures.

Athena is not a platform for opinions, predictions, or persuasion.

**Athena is a system for documenting credibility.**

This repository is intentionally scoped to *methodology and governance artifacts* that increase auditability and trust.

## Current scope (v1.0 — cryptocurrency domain)

- **210,000+** YouTube videos processed
- **125+** public figures tracked
- **102** behavioral factors across **6** universal pillars
- **3** scoring windows (30d / 90d / all-time)
- Live API: `GET /api/v1/methodology/changelog` on [athenaindex.com](https://athenaindex.com)

## What’s in this repo

- [pillars.md](pillars.md) — the six immutable behavioral pillars
- [ontology.md](ontology.md) — core entities (Entity, Claim, Evidence, Outcome, Behavior, Signal, Pillar, Score, Confidence)
- [scoring-framework.md](scoring-framework.md) — how signals roll up into pillars and scores (high-level)
- [dispute-protocol.md](dispute-protocol.md) — how disputes are submitted, reviewed, and resolved
- [changelog.md](changelog.md) — methodology version history (semantic versioning)
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to propose methodology changes

## What’s intentionally NOT in this repo

To reduce gaming risk and protect production integrity, this repo does **not** include:

- Production scoring weights and tuning
- Anti-gaming / fraud detection signals (HIDDEN factors)
- Ingestion pipelines, extraction prompts, or ranking algorithms
- Private datasets (transcripts, claims DB, training data)

## The frozen-history contract

When the methodology changes, **historical scores are not retroactively overwritten**. Every score is tagged with the `methodology_version` that produced it, and every recomputation is appended (never updated or deleted) to an immutable history table with one of three reasons: `methodology_change`, `evidence_update`, or `backfill`.

This means anyone can inspect any influencer’s score trajectory and see exactly which version of the methodology produced each historical value.

## Versioning

Methodology uses semantic versioning: `MAJOR.MINOR.PATCH`.

- **MAJOR** — fundamental architecture changes (e.g., a new pillar, a redefinition of a pillar)
- **MINOR** — factor additions/adjustments, domain expansion, new evaluation buckets
- **PATCH** — bug fixes, edge-case corrections

See [changelog.md](changelog.md).

## License

Apache 2.0. See [LICENSE](LICENSE).
