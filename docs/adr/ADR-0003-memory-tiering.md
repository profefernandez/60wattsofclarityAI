# ADR-0003: Use Tiered Memory

Status: Accepted

## Context

The chatbot needs memory, but not all memory has the same purpose, lifetime, or retrieval pattern.

## Decision

Use four tiers:

1. Working memory in KV.
2. Episodic memory in D1 + Vectorize.
3. Semantic document memory in R2 + D1 + Vectorize.
4. Profile memory in D1.

Profile memory writes require user approval.

## Consequences

The system can separately manage short-term context, conversation history, ingested knowledge, and durable user preferences. This makes memory behavior easier to understand, debug, and control.
