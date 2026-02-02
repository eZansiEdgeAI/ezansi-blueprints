# Blueprint Naming Convention

This is a lightweight convention to keep blueprints predictable and easy to reference.

## File Name

- Format: `blueprints/<domain>-<goal>.yml`
- Use **kebab-case**, lowercase.
- Avoid implementation or vendor names (those belong in capability repos), prefer user/experience intent.

Examples:
- `student-knowledge-rag.yml`
- `voice-assistant.yml`
- `document-qa.yml`

## Required YAML Keys

Each blueprint **must** include:

- `id`: stable identifier in kebab-case (prefer `domain-goal`)
- `version`: semantic version (`MAJOR.MINOR.PATCH`)
- `name`: human-friendly name
- `requires_types`: list of required capability `provides` types
- `flow`: ordered list of steps with `platform_request`

## `id` vs Filename

- Filename can change (rarely), `id` should be treated as the stable reference.
- Prefer keeping `id` and filename aligned.

## Versioning (SemVer)

- Increment `PATCH` for wording/prompt tweaks or non-breaking changes.
- Increment `MINOR` when adding optional steps/fields that don’t break existing runners.
- Increment `MAJOR` when changing the schema/shape or step contracts in a way that breaks existing runners.

## Compatibility Rules

- Flows should only target **platform-core** (`POST /`), never direct capability URLs.
- Use named contract endpoints via `payload.endpoint` (e.g. `generate`, `query`) rather than hardcoding paths.
- Keep defaults conservative (small models, small `top_k`) unless a blueprint explicitly targets higher-end devices.

## ADRs

For rationale behind blueprint design changes (types, placeholders, flow conventions), see `docs/adr/`.
