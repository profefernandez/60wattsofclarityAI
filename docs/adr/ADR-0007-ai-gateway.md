# ADR-0007: Put AI Gateway in Front of LLM Calls

Status: Accepted

## Context

The project needs observability and control over generation calls, especially when comparing providers and experimenting with models.

## Decision

Use Cloudflare AI Gateway in front of Provider B generation calls where possible.

Provider B should support a generation abstraction that can route to Workers AI-hosted models or external LLMs through AI Gateway.

## Consequences

AI Gateway can provide analytics, caching, rate limiting, and a consistent control point for model calls. The final generation model can remain configurable while the surrounding RAG and memory architecture stays stable.
