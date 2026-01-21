# eZansi Blueprints

This repository contains **stack blueprints**: portable YAML documents that describe:

- the capability *types* a stack requires (e.g. `text-generation`, `vector-search`)
- the minimal request flow to execute **through platform-core** (type-based routing)

Blueprints are *not* deployment files. Capabilities are expected to already be running (e.g. via Podman), and the stack should talk to platform-core only.

## Use

- Validate readiness: use the advisor tool in `ezansi-platform-core/tools/ezansi-advisor`.
- Execute flows: run the curl steps printed by the advisor (or implement a stack runner that reads the blueprint).

## Layout

- `blueprints/` — blueprint YAML files
- Naming/versioning conventions: see `blueprints/README.md`

## Versioning

Blueprints are versioned per-file via `version` and should be backwards compatible where practical.
