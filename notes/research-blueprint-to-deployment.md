
# Research: Blueprint → Deployment (Clone + Start)

Date: 2026-01-24

This note captures the original research and constraints that informed the “Blueprint Runner” work (catalog-driven clone + start).

## Research question

Can we take a blueprint (a portable stack pattern) and automatically:

1. clone the required capability repos,
2. select the correct device/RAM profile,
3. start the capability containers,
4. and run the blueprint flow through platform-core?

## What a blueprint is (and isn’t)

Blueprints are *patterns*, not deployment files.

- A blueprint declares **required capability types** (e.g., `text-generation`, `vector-search`).
- A blueprint defines a **flow** where each step calls **platform-core** (not capabilities directly) using type-based routing.

Example: see the Student Knowledge RAG blueprint in the blueprints repo.

## How platform-core consumes this world

Platform-core is the stable entry point for clients:

- Capabilities publish a contract (`capability.json`) that includes:
  - a stable contract `name`
  - a `provides` list (types)
  - named endpoints that can be referenced by `payload.endpoint`
- Platform-core discovers capability contracts under `./capabilities/**/capability.json`.
- Clients call `POST /` with `{ "type": ..., "payload": ... }` and platform-core routes to a provider.

Important implication:

- Blueprints can stay portable if they only depend on **types** and **named endpoints**, not hard-coded ports/URLs.

## What we found in capability repos (deployment reality)

The “hard part” is not routing; it’s reliably starting the right containers for the user’s hardware.

### Capabilities already encode their own start logic

Capability repos typically ship a selector/preflight script (e.g., `scripts/choose-compose.sh`) that:

- auto-detects host arch + RAM (and sometimes Pi model)
- chooses a compose preset (or override)
- prints recommended startup commands

This means any “start-from-blueprint” solution should **delegate** to these scripts, not re-implement per-repo selection logic.

### Not all capabilities choose compose the same way

Two observed patterns:

1) “Single preset file” selection (Ollama LLM)
	- Selector supports `--device <repo-specific-profile-name>`
	- Returns a single compose file path (e.g., `config/pi5-16gb.yml`)

2) “Base + override file” selection (ChromaDB Retrieval)
	- Selector chooses a coarse profile: `pi4 | pi5 | amd64`
	- Returns an override path (e.g., `compose/pi5.yml`)
	- Startup is `podman-compose -f podman-compose.yml -f <override> up -d --build`

Implication:

- A runner needs a catalog/adapter layer to know *how* to start each capability.

### Fixed `container_name` is a real-world constraint

Some compose presets use fixed `container_name`. This prevents running multiple independent copies of the same capability stack concurrently on one host.

Implication:

- “Clone + start” needs to detect when fixed-name containers already exist and decide whether to reuse or error.

## What we evaluated (approaches)

### Option A: Put repo URLs and compose rules into blueprints

Rejected.

- Couples a pattern (blueprint) to implementation details (repo URLs, branches, compose layout).
- Bypasses any org-level approval/compatibility gate.
- Makes long-term maintenance harder (URLs and conventions will change).

### Option B: Catalog-driven orchestration (approved capabilities)

Selected.

- Keep blueprints portable and type-based.
- Put the “what repos are approved and how to start them” logic in a platform-maintained catalog.
- Allow blueprints to add optional *hints* to disambiguate when multiple providers exist.

## Device/RAM profile discovery

We found that device selection needs to be:

- **RAM-tier aware** (some stacks only make sense on higher-memory devices)
- **best-effort by default** (novices won’t know exact constraints)
- optionally strict for reproducibility

Working decision:

- Use canonical runner profiles (e.g., `rpi5-16g`, `amd64-24g`).
- Default behavior can **downgrade** to a smaller supported profile when needed.
- Provide `--strict` to fail fast instead.

## Outcome of the research (what we built)

This research resulted in:

1) Optional orchestration hints in blueprints:
	- `capability_hints`: map required type → stable capability ID (contract `name`)
	- `target_device.profile`: profile hint such as `auto`, `rpi5-16g`, `amd64-24g`

2) An external Blueprint Runner tool (in platform-core) that:
	- resolves blueprint types via an approved catalog
	- clones/updates repos into a project-local runs directory
	- selects a profile (auto + downgrade by default)
	- starts each capability by delegating to its repo-native selector script
	- can optionally start platform-core

3) An approved capability catalog (in platform-core) that maps:
	- type(s) → capability ID → repo URL + default ref
	- canonical runner profile → repo-specific selector args

References:

- Platform-core docs: `docs/blueprint-runner.md`
- Decision record: `docs/decisions/0001-blueprint-runner.md`

## Open questions / future work

- Optional types: add a runner flag to also start `optional_types` when available.
- Pinning for reproducibility: support pinned tags/SHAs per lab release (keep `main` as “latest” for dev).
- Reduce fixed-name conflicts: capability convention to avoid global `container_name`, or runner support for namespacing where possible.
- Additional start strategies: beyond `choose-compose` (e.g., systemd units, k8s, single-container).

