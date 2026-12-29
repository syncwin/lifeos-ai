# LifeOS Self
**Status:** beta | **Since:** 0.6.0 | **Updated:** 0.9.0

## Context
`lifeos-self`: personal tasks, reminders and routines. Part of the five-plugin LifeOS marketplace; no owner fact is hardcoded, every fact comes from LifeOS MCP.

## Behaviour
- `lifeos-self`: starter, routes to the stages.
- `lifeos-self-tasks`: capture and review one task list, no side lists.
- `lifeos-self-reminders`: time and event reminders, snooze, cancel; dates from the owner's schedule preferences.
- `lifeos-self-routines`: defines and runs personal routines.

## How it works
Skills only; reads and writes through the core LifeOS MCP. Router table rows are copies of the core rows for this module; `sync_plugin_refs.py --check` fails on drift.

## UI
Not yet recorded.

## Tests
- Router evals: `adapters/lifeos-self/evals/router`; route cases: `dev/router-cases.json`.
- Validator (per plugin folder, 0 errors and 0 warnings): `python -I -X utf8 <aiaddon>/dev/aiaddon-review/scripts/validate_extension.py adapters/lifeos-self --strict --target directory --require-meta author,company`. Manifest: `claude plugin validate adapters/lifeos-self --strict`. Shared refs: `python -I -X utf8 dev/scripts/sync_plugin_refs.py --check`. Cross-plugin routes: `python -I -X utf8 dev/scripts/check_module_routes.py` (cases in `dev/router-cases.json`). Registry: `python -I -X utf8 dev/scripts/check_module_registry.py`.

## Limits & known issues
Release stage is alpha in `plugin.json`. Needs the core `lifeos` plugin and a LifeOS connector; module skills stop when its tools are missing. Further limits: Not yet recorded.

## History
- 0.9.0 (2026-12-29): connection moved to the user's own LifeOS connector (#499).
- 0.8.0 (2026-12-24): shared rule for switches.
- 0.7.0 (2026-12-22): related earlier tasks are merged.
- 0.6.0 (2026-11-21): renamed from `lifeos-selfos`; slugs are now `lifeos-self-<stage>`.
