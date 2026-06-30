# 60 Watts of Clarity AI — Architecture

Status: first-pass design document.  
Scope: documentation and scaffold only. No implementation code is included in this pass.

## 1. Purpose

This project is a Windows-first desktop chatbot built with Electron, React, TypeScript, and Vite. It will support two interchangeable AI providers behind one shared contract:

- **Provider A — LaunchLemonade**: an external hosted agent service where retrieval and agent behavior are handled by LaunchLemonade.
- **Provider B — Cloudflare-native RAG + memory stack**: a self-built backend using Cloudflare Workers, R2, D1, Vectorize, KV, Workers AI, AI Gateway, and Queues.

The goal is not only to build a useful chatbot, but also to make Provider B a learning vehicle for understanding the layers of a real retrieval-augmented generation system with tiered memory.

Both providers must expose the same application-facing contract so the desktop app, dev panel, settings UI, and eval harness can ask the same question of either provider and compare the outputs.

## 2. Current Product Assumptions

These are based on the initial requirements and clarifying answers.

| Area | Decision for first pass |
| --- | --- |
| Primary user | Single user: the repository owner only |
| Target OS | Windows first |
| Desktop stack | Electron + React + TypeScript + Vite |
| Styling | Tailwind CSS |
| Client state | Zustand |
| Provider A | LaunchLemonade API |
| Provider A identifier | User-configured `lemonade_id`, presented in the UI as an agent ID where helpful |
| Provider B hosting | Cloudflare-native backend |
| Provider B generation | Start with a learning-friendly abstraction that can route to Workers AI Llama 3.1 or an external model through Cloudflare AI Gateway; final model selection remains configurable |
| Documents to ingest | PDF, Word/DOC/DOCX, plain text, HTML, code files, and images |
| Memory control | User-approved memory writes |
| Eval style | Human-readable reports, automated rubric scoring, and LLM-as-judge scoring |

## 3. High-Level System

```text
+-------------------------------+
| Windows Desktop App           |
| Electron + React + TS + Vite  |
|                               |
| - Chat UI                     |
| - Provider toggle             |
| - Model/settings panel        |
| - Dev panel                   |
| - Eval runner UI or launcher  |
+---------------+---------------+
                |
                | Shared provider contract
                v
+-------------------------------+
| Provider Interface             |
| /shared types + /providers     |
|                               |
| - sendMessage                  |
| - streamMessage                |
| - listModels/capabilities      |
| - retrieveDebugInfo            |
| - memory approval hooks        |
+-----------+-------------------+
            |
            +-------------------------------+
            |                               |
            v                               v
+-------------------------+      +------------------------------+
| Provider A              |      | Provider B                   |
| LaunchLemonade Adapter  |      | Cloudflare Adapter + Worker  |
|                         |      |                              |
| POST /v1/chat           |      | Worker API                   |
| GET /v1/lemonades       |      | R2 + D1 + Vectorize + KV     |
| GET /v1/lemonades/{id}  |      | Workers AI + AI Gateway      |
+-------------------------+      | Queues for ingestion         |
                                 +------------------------------+
```

## 4. Repository Layout

```text
/
  /desktop                Electron + React app
  /worker                 Cloudflare Worker backend for Provider B
  /shared                 Shared TypeScript types and provider contracts
  /eval                   Evaluation harness for comparing providers
  /docs
    /adr                  Architecture Decision Records
    architecture.md       This document
  .env.example            Environment variable template only
  README.md               Project overview and build order
```

This first pass creates the structure and documentation only. Future work units will add package manifests, TypeScript config, tests, app shells, Worker routes, and real implementation.

## 5. Shared Provider Contract

The central design rule is that the desktop app must not care which provider is active. Provider A and Provider B should return the same response envelope even though their internals differ.

The shared contract should eventually define these concepts in `/shared`:

- `ProviderId`: `launchlemonade` or `cloudflare-native`
- `ChatMessage`: role, content, timestamps, optional metadata
- `ChatRequest`: session ID, user message, provider settings, retrieval settings, memory settings
- `ChatResponse`: assistant message, usage, latency, debug information, and memory candidates
- `StreamEvent`: token deltas, retrieval events, memory events, errors, completion
- `ProviderCapabilities`: streaming support, retrieval debug support, model list support, memory support
- `RetrievalDebugInfo`: retrieved chunks, scores, source IDs, token estimates
- `UsageInfo`: input tokens, output tokens, total tokens, cost estimate if available
- `MemoryCandidate`: proposed profile or episodic memory write that requires user approval

Provider A may not expose all debug information. When LaunchLemonade does not provide retrieval chunks, token counts, or model internals, the adapter should return explicit `unavailable` fields rather than inventing data.

## 6. Provider A — LaunchLemonade

LaunchLemonade is treated as an external managed agent provider. The app should let the user enter and save:

- API key
- agent ID / Lemonade ID
- optional conversation ID
- optional display name

The documented LaunchLemonade chat endpoint is:

```text
POST https://api.launchlemonade.app/v1/chat
```

Headers:

```json
{
  "Authorization": "Bearer YOUR_API_KEY",
  "Content-Type": "application/json"
}
```

Request body:

```json
{
  "lemonade_id": "your-lemonade-id",
  "message": "Hello, how can you help me?",
  "conversation_id": "optional-conversation-id"
}
```

Response body:

```json
{
  "response": "Hello! I'm here to help you with...",
  "conversation_id": "conv_123abc",
  "tokens_used": 150
}
```

Other documented endpoints:

```text
GET https://api.launchlemonade.app/v1/lemonades
GET https://api.launchlemonade.app/v1/lemonades/{lemonade_id}
```

### Provider A Adapter Responsibilities

The LaunchLemonade adapter should:

1. Store the API key securely outside source control.
2. Accept a user-configured agent ID, mapped to `lemonade_id`.
3. Send messages to `/v1/chat`.
4. Preserve and reuse `conversation_id` when available.
5. Return Markdown responses unchanged.
6. Normalize `tokens_used` into the shared usage object.
7. Apply exponential backoff for 429 responses.
8. Surface 401, 404, 429, and 500 errors in the shared error shape.
9. Mark retrieval details as unavailable unless LaunchLemonade exposes them.

## 7. Provider B — Cloudflare-Native Backend

Provider B is the learning-focused backend. It should be engineered as a real system rather than a minimal mock.

Cloudflare services and responsibilities:

| Service | Responsibility |
| --- | --- |
| Workers | HTTP API, orchestration, retrieval, generation, streaming, ingestion consumer |
| R2 | Raw source document storage, source of truth for uploaded files |
| D1 | Relational metadata for documents, chunks, sessions, messages, memory approvals, user profile facts |
| Vectorize | Semantic indexes for document chunks and episodic conversation memory |
| KV | Hot working memory for current session state and last N turns with TTL |
| Workers AI | Embeddings with `@cf/baai/bge-base-en-v1.5`; optional local generation model |
| AI Gateway | Front door for LLM calls, caching, rate limiting, analytics, observability |
| Queues | Async ingestion pipeline from upload to chunking, embedding, indexing |

## 8. Provider B Data Flow

### 8.1 Ingestion

```text
Desktop App
  -> Worker upload endpoint
  -> R2 stores raw document
  -> D1 records document metadata
  -> Queue receives ingestion job
  -> Queue consumer extracts text
  -> Chunker splits text with overlap
  -> Workers AI creates embeddings
  -> Vectorize stores vectors
  -> D1 records chunk metadata
```

Initial document types:

- PDF
- Word/DOC/DOCX
- Plain text
- HTML
- Code files
- Images

Image ingestion should be treated as a separate path because it may require OCR, captioning, or multimodal extraction before chunking and embedding.

### 8.2 Retrieval

```text
User message
  -> Worker embeds query
  -> Vectorize semantic search over document memory
  -> Vectorize semantic search over episodic memory
  -> Optional reranking
  -> D1 fetches chunk/message metadata
  -> Context assembler builds prompt under token budget
```

Retrieval should return debug information to the desktop dev panel:

- top-K requested
- top-K returned
- vector scores
- source document IDs
- chunk IDs
- estimated tokens
- context inclusion/exclusion reason
- latency per step

### 8.3 Generation

```text
System instructions
  + retrieved semantic memory
  + retrieved episodic memory
  + user-approved profile memory
  + recent working memory
  + user message
  -> LLM call through AI Gateway
  -> streamed assistant response
```

Provider B should not hard-code a single final generation strategy too early. Because the owner is learning, the Worker should be designed around a generation adapter that can support:

1. Workers AI-hosted Llama 3.1 for a Cloudflare-native option.
2. External LLMs routed through Cloudflare AI Gateway for stronger models and better comparison.

### 8.4 Post-Write

```text
Assistant response completed
  -> D1 stores user message and assistant message
  -> Worker identifies memory candidates
  -> User approves or rejects memory candidates
  -> Approved profile facts stored in D1
  -> Episodic turns embedded and indexed in Vectorize
  -> KV working memory updated with TTL
```

## 9. Tiered Memory Architecture

### Tier 1 — Working Memory, KV

Purpose: short-term active context.

- Current session summary
- Last N turns
- Temporary state
- TTL-based expiry

Why KV: fast, simple, globally available, well-suited for small hot state.

### Tier 2 — Episodic Memory, D1 + Vectorize

Purpose: searchable conversation history.

- Full user/assistant turns stored in D1
- Embeddings stored in Vectorize
- Searchable by future questions

Why D1 + Vectorize: D1 preserves exact history and metadata; Vectorize provides semantic recall.

### Tier 3 — Semantic Memory, R2 + D1 + Vectorize

Purpose: ingested knowledge base.

- Raw documents in R2
- Document and chunk metadata in D1
- Chunk embeddings in Vectorize

Why split storage: raw files, relational metadata, and vector retrieval have different access patterns.

### Tier 4 — Profile Memory, D1

Purpose: persistent facts and preferences about the user.

Examples:

- writing preferences
- project goals
- preferred explanation style
- durable personal facts the user explicitly approves

Profile memory must be user-approved in the first version. The system may propose memory candidates, but it must not silently persist profile facts.

## 10. Desktop App Architecture

The desktop app should include:

- Chat shell
- Provider toggle
- LaunchLemonade settings panel
- Cloudflare Provider B settings panel
- Retrieval settings
- Model settings
- Memory approval UI
- Dev panel
- Eval harness launcher or output viewer

### Dev Panel

The dev panel is required for both providers, but some fields may be unavailable for Provider A.

It should show:

- active provider
- request ID
- latency
- model name when known
- token counts when known
- cost estimate when known
- retrieved chunks when available
- memory candidates
- errors and retries
- raw normalized provider response for learning/debugging

## 11. Worker API Surface

Provider B should eventually expose endpoints similar to these:

```text
POST /chat
POST /chat/stream
POST /documents/upload
GET  /documents
GET  /documents/:id
POST /documents/:id/reindex
GET  /sessions
GET  /sessions/:id
GET  /sessions/:id/messages
POST /memory/approve
POST /memory/reject
GET  /debug/retrieval/:requestId
```

The exact routes can change during implementation, but the purpose should remain stable.

## 12. Data Model Sketch

D1 tables should eventually cover:

- `documents`
- `document_chunks`
- `ingestion_jobs`
- `sessions`
- `messages`
- `episodic_memory_items`
- `profile_memory_items`
- `memory_candidates`
- `provider_requests`
- `eval_runs`
- `eval_cases`
- `eval_results`

This is a design sketch only. Migrations should be introduced in a later work unit.

## 13. Evaluation Harness

The eval harness should compare Provider A and Provider B on the same questions.

It should support all three requested scoring modes:

1. **Human-readable reports**: side-by-side Markdown output with notes.
2. **Automated rubric scoring**: deterministic fields such as groundedness, completeness, concision, citation/source use, and refusal correctness.
3. **LLM-as-judge scoring**: optional model-based scoring through the configured generation provider.

Eval cases should include:

- question
- expected behavior
- optional expected source documents
- rubric
- provider settings
- retrieval settings

## 14. Security and Secrets

Secrets must never be committed.

Required secret categories:

- LaunchLemonade API key
- LaunchLemonade agent ID / Lemonade ID
- Cloudflare account ID
- Cloudflare API token
- Cloudflare R2 bucket names
- Cloudflare D1 database binding/name
- Cloudflare Vectorize index binding/name
- Cloudflare KV namespace binding/name
- AI Gateway configuration
- External LLM keys if used

The first implementation should use `.env.example` only, with placeholder values.

## 15. Rationale Summary

The architecture intentionally separates:

- UI from provider implementation
- provider contract from provider-specific adapters
- raw documents from relational metadata from vector indexes
- working memory from episodic memory from semantic memory from profile memory
- ingestion from chat response latency
- generation model choice from retrieval/memory architecture

This keeps the system understandable, testable, and suitable for A/B testing.

## 16. Proposed Work-Unit Build Order

These are learning-depth work units, not shipping phases.

1. **Shared contract first** — define provider request/response types, streaming events, errors, capabilities, debug metadata, memory candidate types, and eval case/result types.
2. **Project tooling** — add TypeScript, ESLint, Prettier, Vitest, path aliases, and workspace/package structure.
3. **Desktop shell** — create the Windows-first Electron + React + Vite app shell with Tailwind and Zustand.
4. **Provider selector and settings UI** — add provider toggle, LaunchLemonade agent ID field, API key handling placeholder, retrieval settings, model settings, and memory settings.
5. **LaunchLemonade adapter** — implement Provider A against `/v1/chat`, including conversation ID handling, error normalization, retry behavior, and token usage mapping.
6. **Dev panel contract** — render normalized debug output for Provider A, including explicit unavailable fields.
7. **Cloudflare Worker skeleton** — create Provider B Worker routes, typed request/response validation, CORS, error handling, and test harness.
8. **D1 schema and migrations** — design and test tables for documents, chunks, sessions, messages, memory candidates, profile memory, provider requests, and eval runs.
9. **R2 document upload path** — store raw files and write document metadata to D1 without yet doing full ingestion.
10. **Queue-based ingestion shell** — enqueue ingestion jobs and consume them with status tracking.
11. **Text extraction adapters** — add extraction strategies for plain text, HTML, code, PDF, DOC/DOCX, and images/OCR as separate learning units.
12. **Chunking module** — implement chunk sizing, overlap, metadata preservation, and chunk inspection tests.
13. **Embedding pipeline** — use Workers AI `@cf/baai/bge-base-en-v1.5` to embed chunks.
14. **Vectorize indexing** — upsert semantic document chunks and connect vector IDs to D1 metadata.
15. **Retrieval pipeline** — embed query, retrieve top-K, fetch metadata, assemble context, and report debug info.
16. **Generation adapter** — implement a model abstraction for Workers AI Llama 3.1 and external LLMs through AI Gateway.
17. **Streaming chat** — stream responses through the Worker and desktop UI.
18. **Post-write conversation storage** — store turns in D1, update KV working memory, and prepare episodic embedding.
19. **User-approved memory workflow** — propose memory candidates, show them in the UI, and write only approved profile memories.
20. **Episodic memory retrieval** — embed approved/eligible conversation turns and retrieve them alongside document chunks.
21. **Eval harness foundation** — load cases, run both providers, save results, and render side-by-side reports.
22. **Rubric scoring** — add deterministic scoring fields and review workflow.
23. **LLM-as-judge scoring** — add optional judge model scoring through the provider/gateway abstraction.
24. **Integration tests** — test Worker routes, ingestion flow, retrieval flow, and provider contract compatibility.
25. **Polish and hardening** — improve Windows packaging, secret handling, retry logic, telemetry, error states, and documentation.

## 17. Clarifying Questions Still Open

1. For LaunchLemonade, should the UI label the ID field as **Agent ID**, **Lemonade ID**, or **Agent/Lemonade ID**?
2. For LaunchLemonade, do you expect streaming responses, or is non-streaming acceptable for Provider A until the API supports streaming?
3. For image ingestion, do you want OCR text extraction first, image captioning first, or both?
4. For Word files, do you need legacy `.doc` support immediately, or is `.docx` enough for the first implementation?
5. For Provider B generation, do you prefer to learn Workers AI first, external LLM via AI Gateway first, or build the abstraction before choosing?
6. Should secrets be stored only in environment variables at first, or should the desktop app eventually use OS-native secure storage on Windows?
7. Should memory approval happen inline during chat, in a separate review queue, or both?
8. Should eval cases be edited as Markdown/YAML files, JSON files, or through the desktop UI later?
