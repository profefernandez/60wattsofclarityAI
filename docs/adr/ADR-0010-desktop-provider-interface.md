# ADR-0010: Design the Desktop App Around Provider Switching and Debug Visibility

Status: Accepted

## Context

The desktop app is both a chatbot and a learning/debugging environment.

## Decision

The desktop UI should include:

- provider toggle
- provider-specific settings
- LaunchLemonade agent/Lemonade ID field
- model selection
- retrieval parameters
- memory approval controls
- dev panel for retrieved chunks, token counts, latency, cost, and normalized raw response data

## Consequences

The UI will support normal chat usage and system learning. Provider A may show some unavailable fields, while Provider B should expose deeper retrieval and memory internals.
