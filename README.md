# 60 Watts of Clarity AI

A Windows-first desktop chatbot with two interchangeable AI providers behind one shared contract.

## Goals

1. Build a clean Electron + React + TypeScript desktop chatbot.
2. Support LaunchLemonade as an external hosted agent provider.
3. Build a Cloudflare-native Provider B to learn RAG, memory, ingestion, retrieval, and generation.
4. Compare both providers through the same interface and eval harness.

## First Deliverable Status

This branch contains the first deliverable only:

- `docs/architecture.md`
- foundational ADRs in `docs/adr/`
- empty scaffold directories with TODO markers
- proposed learning-focused build order
- clarifying questions

No implementation code is included in this first pass.

## Scaffold

```text
/desktop
/worker
/shared
/eval
/docs
  /adr
```

## Proposed Work-Unit Build Order

1. Shared contract first.
2. Project tooling.
3. Desktop shell.
4. Provider selector and settings UI.
5. LaunchLemonade adapter.
6. Dev panel contract.
7. Cloudflare Worker skeleton.
8. D1 schema and migrations.
9. R2 document upload path.
10. Queue-based ingestion shell.
11. Text extraction adapters.
12. Chunking module.
13. Embedding pipeline.
14. Vectorize indexing.
15. Retrieval pipeline.
16. Generation adapter.
17. Streaming chat.
18. Post-write conversation storage.
19. User-approved memory workflow.
20. Episodic memory retrieval.
21. Eval harness foundation.
22. Rubric scoring.
23. LLM-as-judge scoring.
24. Integration tests.
25. Polish and hardening.

See `docs/architecture.md` for the full explanation.
