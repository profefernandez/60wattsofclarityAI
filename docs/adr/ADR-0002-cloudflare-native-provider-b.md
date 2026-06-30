# ADR-0002: Build Provider B on Cloudflare-Native Services

Status: Accepted

## Context

Provider B is a learning vehicle for understanding a real RAG and memory system. It should not be a minimal mock.

## Decision

Use the following Cloudflare services:

- Workers for API and orchestration.
- R2 for raw document storage.
- D1 for relational metadata.
- Vectorize for semantic indexes.
- KV for hot working memory.
- Workers AI for embeddings and optional local generation.
- AI Gateway for model call observability, caching, rate limiting, and analytics.
- Queues for async ingestion.

## Consequences

This creates a realistic full-stack architecture with multiple storage and compute layers. It also increases complexity, so the implementation should proceed in small learning-focused work units.
