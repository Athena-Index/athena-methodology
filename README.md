# Athena Methodology

Public methodology for Athena credibility infrastructure.

Athena is not a platform for opinions, predictions, or persuasion.

**Athena is a system for documenting credibility.**

This repository is intentionally scoped to *methodology and governance artifacts* that increase auditability and trust.

## What's in this repo

- [pillars.md](pillars.md): the six immutable behavioral pillars
- [ontology.md](ontology.md): the core entities (Entity, Claim, Evidence, Outcome, Behavior, Signal, Pillar, Score, Confidence)
- [scoring-framework.md](scoring-framework.md): how signals roll up into pillars and scores (high-level)
- [dispute-protocol.md](dispute-protocol.md): how disputes are submitted, reviewed, and resolved
- [changelog.md](changelog.md): methodology version history (semantic versioning)

## What's intentionally NOT in this repo

To reduce gaming risk and protect production integrity, this repo does **not** include:

- Production scoring weights and tuning
- Anti-gaming / fraud detection signals (HIDDEN factors)
- Ingestion pipelines, extraction prompts, or ranking algorithms
- Private datasets (transcripts, claims DB, training data)

## Versioning

Methodology uses semantic versioning: `MAJOR.MINOR.PATCH`.

- **MAJOR**: fundamental architecture changes
- **MINOR**: factor additions/adjustments, domain expansion
- **PATCH**: bug fixes, edge-case corrections

See [changelog.md](changelog.md).

## License

Apache 2.0 License. See [LICENSE](LICENSE).
