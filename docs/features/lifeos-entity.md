# LifeOS Entity
**Status:** beta | **Since:** 0.6.0 | **Updated:** 0.9.0

## Context
`lifeos-entity`: facts about the owner, brands, people and sources. Part of the five-plugin LifeOS marketplace; no owner fact is hardcoded, every fact comes from LifeOS MCP.

## Behaviour
One skill, `lifeos-entity`: answers and maintains facts through LifeOS entity data (what do I know about X, remember that, is this fact still true).

## How it works
Skill only; uses the LifeOS entity tools (`lifeos_entity_*`) of the core MCP. There is no separate EntityOS server since 0.6.0.

## UI
Not yet recorded.

## Tests
- No router evals (one skill); route cases: `dev/router-cases.json`; live model cases: root `evals/`.
- Validator (per plugin folder, 0 errors and 0 warnings): `python -I -X utf8 <aiaddon>/dev/aiaddon-review/scripts/validate_extension.py adapters/lifeos-entity --strict --target directory --require-meta author,company`. Manifest: `claude plugin validate adapters/lifeos-entity --strict`. Shared refs: `python -I -X utf8 dev/scripts/sync_plugin_refs.py --check`. Cross-plugin routes: `python -I -X utf8 dev/scripts/check_module_routes.py` (cases in `dev/router-cases.json`). Registry: `python -I -X utf8 dev/scripts/check_module_registry.py`.

## Limits & known issues
Release stage is alpha in `plugin.json`. Needs the core `lifeos` plugin and a LifeOS connector; module skills stop when its tools are missing. Further limits: Not yet recorded.

## History
- 0.9.0 (2026-12-29): connection moved to the user's own LifeOS connector (#499).
- 0.8.0 (2026-12-24): shared rule for switches.
- 0.7.0 (2026-12-22): add a unit later and a worked example.
- 0.6.0 (2026-11-21): renamed from `lifeos-entityos`; the separate `entityos` MCP server was removed.
