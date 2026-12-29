# LifeOS Device
**Status:** beta | **Since:** 0.6.0 | **Updated:** 0.6.0

## Context
`lifeos-device`: PC and phone health, backups, files and automation. Part of the five-plugin LifeOS marketplace; no owner fact is hardcoded, every fact comes from LifeOS MCP.

## Behaviour
- `lifeos-device`: starter and router.
- `-health`: reads PC and phone health, read-only.
- `-backup`: checks backups ran and are healthy, read-only.
- `-files`: finds and organises files; searches first, moves need a risk check.

## How it works
Skills only; device data comes through the core LifeOS MCP. Hook and script behaviour is a recipe in core references, not shipped code.

## UI
Not yet recorded.

## Tests
- Router evals: `adapters/lifeos-device/evals/router`; route cases: `dev/router-cases.json`.
- Validator (per plugin folder, 0 errors and 0 warnings): `python -I -X utf8 <aiaddon>/dev/aiaddon-review/scripts/validate_extension.py adapters/lifeos-device --strict --target directory --require-meta author,company`. Manifest: `claude plugin validate adapters/lifeos-device --strict`. Shared refs: `python -I -X utf8 dev/scripts/sync_plugin_refs.py --check`. Cross-plugin routes: `python -I -X utf8 dev/scripts/check_module_routes.py` (cases in `dev/router-cases.json`). Registry: `python -I -X utf8 dev/scripts/check_module_registry.py`.

## Limits & known issues
Release stage is alpha in `plugin.json`. Needs the core `lifeos` plugin and a LifeOS connector; module skills stop when its tools are missing. Further limits: Not yet recorded.

## History
- 0.9.0 (2026-12-29): connection moved to the user's own LifeOS connector (#499).
- 0.6.0 (2026-11-21): renamed from `lifeos-deviceos`; slugs are now `lifeos-device-<stage>`.
