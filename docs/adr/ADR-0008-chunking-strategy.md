# ADR-0008: Start with Explicit, Inspectable Chunking

Status: Accepted

## Context

Chunking affects retrieval quality and is important for learning how RAG systems behave.

## Decision

Use an explicit chunking module with configurable chunk size, overlap, source metadata, and tests.

Initial chunking should preserve:

- document ID
- source path/name
- content type
- chunk index
- character offsets where possible
- section headings where possible

## Consequences

The first implementation may be less sophisticated than production parsers, but it will be inspectable and tunable. The dev panel should eventually expose chunk selection and token budget decisions.
