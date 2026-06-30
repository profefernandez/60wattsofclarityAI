# ADR-0009: Build an Eval Harness for Both Providers

Status: Accepted

## Context

The user wants to A/B test Provider A and Provider B on the same questions.

## Decision

Create an `/eval` harness that runs the same cases against both providers and records normalized results.

The harness should support:

1. Human-readable comparison reports.
2. Automated rubric scoring.
3. Optional LLM-as-judge scoring.

## Consequences

Provider quality can be compared over time. The eval harness will also reveal contract gaps when one provider exposes metadata that the other does not.
