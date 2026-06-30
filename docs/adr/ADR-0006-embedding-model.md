# ADR-0006: Use Workers AI BGE Base Embeddings Initially

Status: Accepted

## Context

Provider B needs embeddings for document retrieval and episodic memory retrieval.

## Decision

Use Workers AI `@cf/baai/bge-base-en-v1.5` as the initial embedding model.

## Consequences

This keeps embeddings inside the Cloudflare-native stack and simplifies early learning. The embedding abstraction should still allow future replacement or comparison with other embedding models.
