# ADR-0004: Split Raw Files, Metadata, and Vectors Across R2, D1, and Vectorize

Status: Accepted

## Context

Documents and memories have different storage requirements:

- Raw files need object storage.
- Metadata needs relational querying.
- Semantic retrieval needs vector search.

## Decision

Use:

- R2 as the source of truth for raw uploaded documents.
- D1 for document, chunk, session, message, and memory metadata.
- Vectorize for embeddings and semantic search.

## Consequences

The system avoids forcing one storage tool to serve every access pattern. It must, however, keep IDs synchronized across R2 objects, D1 rows, and Vectorize vector IDs.
