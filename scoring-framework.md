# Scoring Framework (High Level)

This document describes the *shape* of Athena scoring without disclosing anti-gaming internals.

## Overview

Athena scoring is a rollup from observed behavior to explainable outputs:

1. **Claims** are captured and timestamped.
2. **Evidence/Outcomes** are collected and linked to claims.
3. **Behaviors** are inferred from patterns of claims, outcomes, disclosures, and corrections.
4. **Signals** are computed as measurable indicators (normalized where possible).
5. Signals roll up into **factors** (domain-specific).
6. Factors roll up into **six pillars** (domain-agnostic).
7. Pillars roll up into an overall **Score**, with an attached **Confidence**.

## Factors and visibility

A domain may have on the order of 100 factors (currently **102** in the cryptocurrency domain). Factors are categorized by visibility:

- **PUBLIC** — user-facing, explainable in a Trust Center
- **INTERNAL** — used in scoring, summarized only
- **HIDDEN** — anti-gaming / fraud detection (never disclosed)

The distribution is roughly 1/3 PUBLIC, 2/3 INTERNAL, with a small number of HIDDEN factors. The exact public/internal split is published; HIDDEN factors are not enumerated.

## Rollup sketch

Let $s_k$ be normalized signals, $f_j$ be factor values, and $P_i$ be pillar values.

A common structure is:

$$
 f_j = g_j(s_1, s_2, \ldots)
$$

$$
 P_i = \sum_{j \in \text{factors}(i)} w_{ij} \cdot f_j
$$

$$
 \text{Score} = \sum_{i=1}^{6} W_i \cdot P_i
$$

Where $w_{ij}$ and $W_i$ are methodology-versioned weights.

## Confidence

Confidence qualifies interpretation. It can incorporate:

- sample size / data volume
- signal coverage
- stability over time

Confidence is not a claim of truth; it is an estimate of score reliability.

## Non-goals

This repository does not publish:

- production weights
- hidden signals
- ranking algorithms

Those elements are intentionally withheld to reduce gaming and preserve system integrity.
