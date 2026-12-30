# LifeOS Work
**Status:** beta | **Since:** 0.6.0 | **Updated:** 0.9.0

## Context
`lifeos-work`: work planning, logging, reports, results, requests, content planning, writing checks and the content chain. Part of the five-plugin LifeOS marketplace; no owner fact is hardcoded, every fact comes from LifeOS MCP.

## Behaviour
- `lifeos-work`: starter and router.
- `-sprint`: weekly delivery plan. `-log`: audit trail. `-report`: day start and end reports. `-results`: did it pay off, with verdicts. `-intake`: absorbs outside requests.
- `-demand`: conversational-demand test for content planning. `-writing`: checks drafts against a numbered patterns glossary.
- Content chain: `-research` (fact table), `-brief`, `-draft`, `-review` (QA, compliance, fact-lock). Business facts come from LifeOS entity claims; unknown facts answer UNKNOWN.

## How it works
Skills plus method files in `references/` shared across stages (including `factory-workflow.md`, read by sprint and intake). Chain stages cite claim IDs. Old draft checker: `python -I dev/scripts/check_draft.py <draft> --patterns adapters/lifeos-work/references/patterns.md`.

## UI
Not yet recorded.

## Tests
- Router evals: `adapters/lifeos-work/evals/router`; stage evals: `adapters/lifeos-work/evals/01-research-this-topic`, `02-build-a-content-brief`, `03-draft-this-article`, `04-final-review`; route cases: `dev/router-cases.json`.
- Validator (per plugin folder, 0 errors and 0 warnings): `python -I -X utf8 <aiaddon>/dev/aiaddon-review/scripts/validate_extension.py adapters/lifeos-work --strict --target directory --require-meta author,company`. Manifest: `claude plugin validate adapters/lifeos-work --strict`. Shared refs: `python -I -X utf8 dev/scripts/sync_plugin_refs.py --check`. Cross-plugin routes: `python -I -X utf8 dev/scripts/check_module_routes.py` (cases in `dev/router-cases.json`). Registry: `python -I -X utf8 dev/scripts/check_module_registry.py`.

## Limits & known issues
Release stage is alpha in `plugin.json`. Needs the core `lifeos` plugin and a LifeOS connector; module skills stop when its tools are missing. Further limits: Not yet recorded.

## History
- 0.9.0 (2026-12-29): connection moved to the user's own LifeOS connector (#499).
- 0.8.0 (2026-12-24): progress by state, daily change check, default draft voice, shared rule for switches.
- 0.7.0 (2026-12-22): progress report format, request merging, sprint ratio and third-party review.
- 0.6.0 (2026-11-21): renamed from `lifeos-workos`; slugs are now `lifeos-work-<stage>`. 0.5.1 added the agent factory workflow.
