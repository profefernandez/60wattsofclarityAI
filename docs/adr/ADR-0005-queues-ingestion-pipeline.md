# ADR-0005: Use Queues for Document Ingestion

Status: Accepted

## Context

Document ingestion may require file parsing, text extraction, chunking, embedding, indexing, and metadata writes. This can be too slow or failure-prone for a synchronous upload request.

## Decision

Use Cloudflare Queues for ingestion.

Upload should store the raw file in R2, record metadata in D1, and enqueue an ingestion job. A queue consumer then performs extraction, chunking, embedding, Vectorize upserts, and status updates.

## Consequences

Uploads can return quickly while ingestion runs asynchronously. The app will need to display ingestion status and handle failed jobs or retries.
