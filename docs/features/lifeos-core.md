# LifeOS core
**Status:** beta | **Since:** 0.6.0 | **Updated:** 0.9.0

## Context
The core `lifeos` plugin (`adapters/claude/`) is the entry point: the `/lifeos` router, shared rules and guard recipes, a verify agent, and the feed, knowledge and money skills. Part of the five-plugin LifeOS marketplace; no owner fact is hardcoded, every fact comes from LifeOS MCP.

## Behaviour
- `lifeos`: router; detects the module, checks it is enabled, sends work to the right skill.
- `lifeos-feed`: daily or on-demand feed of ranked, actionable cards from approved sources, with thumbs up, tune and "not for me" feedback.
- `lifeos-knowledge`: captures, tags and searches saved items (parked, off by default).
- `lifeos-money`: records and reports money items; never moves money (parked, off by default).
- `lifeos-verify` agent: independent read-only check of a finished deliverable; never edits.

## How it works
No `.mcp.json` and no `userConfig`: the skills use the tools of the LifeOS connector the user added (claude.ai connector or `claude mcp add`), and name tools without a server prefix; entity tools are part of that server. Why (#499): Claude's platform support table says chat ignores a plugin server whose URL holds `${user_config.*}`, and Cowork ignores one whose referenced option has no default and never prompts (https://claude.com/docs/plugins/platform-support). Shared rules and guard recipes live once in `skills/lifeos/references/` and are copied into modules by `dev/scripts/sync_plugin_refs.py` using `dev/plugin-refs.json`. The router's `Routing table` names core skills; module skills sit in `Module routes`. Module switches turn knowledge and money on or off. The shared `Dev and work flow` rule (0.6.2) also forbids changing approved features or unnamed code and requires a regression check before release.

## UI
Not yet recorded.

## Tests
- Router evals: `adapters/claude/evals/router/cases.json`; skill evals: `adapters/claude/evals/evals.json`; cross-plugin route cases: `dev/router-cases.json`; live model cases: root `evals/`.
- Router check: `route_check.py adapters/claude`. Guard tests: `python dev/tests/test_log_guard.py`.
- Live evals: `claude plugin eval adapters/claude --trust-plugin --ablation none --allow-tools Read Glob Grep Skill -j 4 --no-publish`.
- Validator (per plugin folder, 0 errors and 0 warnings): `python -I -X utf8 <aiaddon>/dev/aiaddon-review/scripts/validate_extension.py adapters/claude --strict --target directory --require-meta author,company`. Manifest: `claude plugin validate adapters/claude --strict`. Shared refs: `python -I -X utf8 dev/scripts/sync_plugin_refs.py --check`. Cross-plugin routes: `python -I -X utf8 dev/scripts/check_module_routes.py` (cases in `dev/router-cases.json`). Registry: `python -I -X utf8 dev/scripts/check_module_registry.py`.

## Limits & known issues
Release stage is alpha in `plugin.json`. A LifeOS connector must be added by the user; without it the router says once how to connect (`entityos-offline.md`) and continues without MCP. Not live-tested after 0.9.0: that "Finish setup" no longer shows, in the Claude app and in Claude Code.

## History
- 0.9.0 (2026-12-29): the plugin MCP entry and its two options are removed (#499).
- 0.8.0 (2026-12-24): shared rule for switches.
- 0.7.0 (2026-12-22): progress report route; shared rules for merging related requests, appended plan decisions, paid tool limits and recall from all sources.
- 0.6.0 (2026-11-21): five plugins; feed, knowledge and money moved into the core; one MCP server. See `CHANGELOG.md` for 0.5.x and earlier.
