# ADR-0001: Use a Shared Provider Contract

Status: Accepted

## Context

The desktop chatbot must support two interchangeable providers:

- LaunchLemonade as an external hosted agent service.
- A self-built Cloudflare-native RAG and memory backend.

The user wants to A/B test both providers on the same questions.

## Decision

Define a shared provider contract in `/shared` before implementing either provider.

Both providers must normalize their behavior into the same application-facing shapes for:

- chat requests
- chat responses
- streaming events
- errors
- usage
- capabilities
- retrieval debug information
- memory candidates
- eval results

## Consequences

The desktop app can remain provider-agnostic. Provider-specific differences are isolated inside adapters.

LaunchLemonade may not expose all details Provider B exposes. The shared contract should support explicit unavailable fields instead of fake debug data.
