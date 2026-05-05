# Methodology Changelog

Mirrors the canonical changelog served live at
`GET /api/v1/methodology/changelog` on [athenaindex.com](https://athenaindex.com).

## Frozen-history contract

When the methodology changes, **historical scores are not retroactively
overwritten**. Every score is tagged with the `methodology_version` that
produced it, and every recomputation is appended (never updated or
deleted) to an immutable history table with one of three reasons:

| `change_reason`      | Meaning                                                 |
|----------------------|---------------------------------------------------------|
| `methodology_change` | The scoring rules changed (new `methodology_version`).  |
| `evidence_update`    | New predictions/evaluations arrived; rules unchanged.   |
| `backfill`           | Initial seed at migration time.                         |

---

## Versions (newest first)

### v1.23.0 — 2026-05-04

**Unfalsifiable hype / FOMO / vague-sentiment claims are now bucketed as
`speculation` instead of being silently dropped into `not_evaluable`.**

- Added new `OutcomeEnum` value `speculation` for predictions that fail
  the falsifiability gate due to hype language (“to the moon”,
  “someday”, “next bull”, “don’t miss this”) with no concrete price
  target.
- `speculation` is excluded from the Outcome Alignment denominator (no
  hit/miss/partial counting). Penalty still applies through the existing
  Specificity-Quality and Hype factors.
- Stats API and influencer overview now expose `speculation_count` as a
  distinct visible bucket alongside hits / misses / partial.
- Backfilled ~12K historical evaluations from `not_evaluable` to
  `speculation`.

_Why:_ Vague hype claims were indistinguishable from genuinely unscored
predictions. Users couldn’t see how much of an influencer’s output was
rhetoric vs. real calls.

_Expected impact:_ Near-zero change to overall Athena Index. Visible
shift in per-influencer evaluation breakdowns for hype-heavy channels.

_Breaking change:_ No.

### v1.22.0 — 2026-05-04

**Tightened intra-video prediction deduplication and removed false-
positive blame-deflection keywords.**

- Dedup key no longer leaks free-form timeframe text — duplicate
  predictions inside the same video are merged correctly.
- Removed neutral words (`overall`, `in general`) from the blame-
  deflection vocabulary so accountability isn’t unfairly penalized.
- Cleared 20,086 historical duplicate predictions and 15,291 dependent
  evaluations (quarantined, recoverable).

_Why:_ Duplicate predictions were inflating sample size and biasing every
pillar that averages per-prediction signals.

_Expected impact:_ ±2 to ±5 for influencers with high duplication rate;
near-zero otherwise.

### v1.21.0 — 2026-04-22

**Added speaker diarization, gated non-tradeable price targets, and
expanded asset coverage.**

- Speaker diarization attributes claims to the host vs guests in
  interview-format videos.
- Predictions whose target asset has no active spot market are no longer
  scored against price (returned as `non-tradeable`).
- Added asset coverage for ZEC, DASH, TAO, MKR.

_Why:_ Interview hosts were being credited (or penalized) for guest
predictions; non-tradeable targets were producing meaningless
evaluations.

_Expected impact:_ ±1 to ±3 for interview-format channels.

### v1.20.0 — 2026-04-08

**Excluded interview-format content from the Consistency pillar.**

- Consistency pillar now ignores videos classified as interviews to
  avoid penalizing hosts for guest position changes.

_Why:_ Hosts of interview podcasts were being labeled inconsistent for
hosting guests with opposing views.

_Expected impact:_ +1 to +4 for interview-heavy channels.

### v1.2.0 – v1.19.0 — 2025-01 through 2026-03

Iterative improvements to extraction, evaluation, and pillar rollups
during the v1.0 cryptocurrency-domain build-out. Highlights:

- Multi-window scoring (30d / 90d / all-time)
- Bayesian shrinkage on small samples
- Recency-weighted outcome aggregation
- Domain Factor Registry expansion to ~100 factors with explicit
  PUBLIC / INTERNAL / HIDDEN visibility tags
- Confidence intervals attached to scores

### v1.1.0 — 2024-12-26

- Domain Factor Registry (visibility system)
- Expanded factor inventory and audit

### v1.0.0 — 2024-12-12

- Initial 6-pillar methodology baseline

---

_Notes:_
- This changelog records *methodology-level* changes.
- Implementation changes (infrastructure, pipelines, prompt engineering)
  belong in operational changelogs, not here.
