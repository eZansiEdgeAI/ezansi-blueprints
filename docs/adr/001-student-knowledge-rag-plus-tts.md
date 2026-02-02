# ADR-001: Adding Text-to-Speech to Student Knowledge RAG Blueprint

Status: Accepted
Date: 2026-02-02

## Context

The existing `student-knowledge-rag` blueprint demonstrates a minimal, portable RAG flow:

- ingest learning content into a `vector-search` capability
- retrieve context
- generate an answer via `text-generation`

We want to enable a “query → answer → optional audio” experience for edge deployments, where audio is produced locally via an approved `text-to-speech` capability.

Constraints and goals:

- Blueprints remain **patterns**, not deployment files.
- Blueprint flows should call **platform-core only** (type-based routing), not talk to capability URLs directly.
- The stack runner/advisor should be able to print runnable steps that include saving WAV output.

## Decision

1. Add a new blueprint file that extends the RAG flow with TTS:
   - `id: student-knowledge-rag-tts`
   - requires: `vector-search`, `text-generation`, `text-to-speech`

2. Use orchestration hints to pick stable providers when multiple exist:
   - `capability_hints.text-to-speech: piper-tts`

3. Keep the flow contract aligned with platform-core type routing:
   - TTS step uses:
     - `type: text-to-speech`
     - `payload.endpoint: synthesize`
     - `payload.json.text: "{answer_text}"`

4. Treat audio as an output artifact:
   - The natural CLI usage is to save it as a `.wav` file.
   - Runners/advisors should print steps that write to a file (e.g., `speak.wav`).

## Consequences

### Positive

- A stack can offer both text and audio answers without additional capability calls.
- Capability selection remains decoupled from blueprints via stable IDs and the approved catalog.

### Trade-offs

- The blueprint relies on the runner/client to map prior step output into `{answer_text}`.
- `text-to-speech` success responses are binary (`audio/wav`), so tooling must avoid assuming JSON.

## Alternatives considered

- Keep TTS out of blueprints and let applications implement it ad-hoc: rejected; leads to fragmentation.
- Make TTS optional (`optional_types`) and branch inside the blueprint: deferred; branching isn’t standardized in the blueprint schema yet.

