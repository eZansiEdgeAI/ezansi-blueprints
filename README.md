# eZansi Blueprints

This repository contains **stack blueprints**: portable YAML documents that describe:

- the capability *types* a stack requires (e.g. `text-generation`, `vector-search`)
- the minimal request flow to execute **through platform-core** (type-based routing)

Blueprints may also include optional *orchestration hints* for tools that help users bring up a stack (clone repos, select a device/RAM profile, start containers). These hints do not change platform-core routing, which remains type-based.

Blueprints are *not* deployment files. Capabilities are expected to already be running (e.g. via Podman), and the stack should talk to platform-core only.

## Use

- Validate readiness: use the advisor tool in `ezansi-platform-core/tools/ezansi-advisor`.
- Execute flows: run the curl steps printed by the advisor (or implement a stack runner that reads the blueprint).

## Optional orchestration hints

- `capability_hints`: mapping of required `type` -> stable capability ID (the contract `name`, e.g. `ollama-llm`).
- `target_device.profile`: profile hint for runners (e.g. `rpi5-16g`, `amd64-24g`, or `auto`).

## Blueprint compatibility checklist (for runners)

If you want a blueprint to work with automated “clone + start” tooling:

1. `requires_types` must use valid platform capability types.
2. Each required type must be provided by an approved capability (from the platform catalog), or you must add `capability_hints` to pick a specific provider.
3. `flow` steps must call platform-core only (`POST /`) and reference named endpoints that exist in the chosen capability contracts.

The reference implementation lives in platform-core docs:

- `ezansi-platform-core/docs/blueprint-runner.md`

## Layout

- `blueprints/` — blueprint YAML files
- Naming/versioning conventions: see `blueprints/README.md`

## ADRs

- Blueprint design decisions live in `docs/adr/`.

## Versioning

Blueprints are versioned per-file via `version` and should be backwards compatible where practical.
