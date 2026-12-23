# LifeOS core
**Status:** beta | **Since:** 0.6.0 | **Updated:** 0.8.0

## Context
The core `lifeos` plugin (`adapters/claude/`) is the entry point: the `/lifeos` router, the one LifeOS MCP connection, shared rules and guard recipes, a verify agent, and the feed, knowledge and money skills. Part of the five-plugin LifeOS marketplace; no owner fact is hardcoded, every fact comes from LifeOS MCP.

## Behaviour
- `lifeos`: router; detects the module, checks it is enabled, sends work to the right skill.
- `lifeos-feed`: daily or on-demand feed of ranked, actionable cards from approved sources, with thumbs up, tune and "not for me" feedback.
- `lifeos-knowledge`: captures, tags and searches saved items (parked, off by default).
- `lifeos-money`: records and reports money items; never moves money (parked, off by default).
- `lifeos-verify` agent: independent read-only check of a finished deliverable; never edits.

## How it works
One MCP server `lifeos` (`.mcp.json`) configured by the `userConfig` options `lifeos_url` and `lifeos_token`; entity tools are part of it. Shared rules and guard recipes live once in `skills/lifeos/references/` and are copied into modules by `dev/scripts/sync_plugin_refs.py` using `dev/plugin-refs.json`. The router's `Routing table` names core skills; module skills sit in `Module routes`. Module switches turn knowledge and money on or off. The shared `Dev and work flow` rule (0.6.2) also forbids changing approved features or unnamed code and requires a regression check before release.

## UI
Not yet recorded.

## Tests
- Router evals: `adapters/claude/evals/router/cases.json`; skill evals: `adapters/claude/evals/evals.json`; cross-plugin route cases: `dev/router-cases.json`; live model cases: root `evals/`.
- Router check: `route_check.py adapters/claude`. Guard tests: `python dev/tests/test_log_guard.py`.
- Live evals: `claude plugin eval adapters/claude --trust-plugin --ablation none --allow-tools Read Glob Grep Skill -j 4 --no-publish`.
- Validator (per plugin folder, 0 errors and 0 warnings): `python -I -X utf8 <aiaddon>/dev/aiaddon-review/scripts/validate_extension.py adapters/claude --strict --target directory --require-meta author,company`. Manifest: `claude plugin validate adapters/claude --strict`. Shared refs: `python -I -X utf8 dev/scripts/sync_plugin_refs.py --check`. Cross-plugin routes: `python -I -X utf8 dev/scripts/check_module_routes.py` (cases in `dev/router-cases.json`). Registry: `python -I -X utf8 dev/scripts/check_module_registry.py`.

## Limits & known issues
Release stage is alpha in `plugin.json`. The MCP URL option must be set; with it unset the server fails with INVALID_CONFIG; since the 0.6.2 line the router says so once (unset or invalid URL, set it in `/plugin` manage > lifeos options, optional `<your server>/health` check returning `{ok, version}`) and continues without MCP per `entityos-offline.md`. From 0.6.3 it also says to set both `lifeos_url` and `lifeos_token`, that an old `entityos_url` value is not carried over (the plugin docs describe no option-migration mechanism, so none is built), and that Claude Desktop's "Finish setup" turns the server into a connector with the literal `${user_config.lifeos_url}` and no headers, so the Connectors screen needs the MCPB bundle (`docs/features/mcpb.md`; OAuth is a later app item). Sources: Claude Code plugin manifest reference, `userConfig` and MCP server validation (code.claude.com/docs/en/plugins-reference); the client reports the failure as INVALID_CONFIG "URL is unset or invalid". No router eval case: `cases.json` checks skill routing only, so this is checked by reading the reference. Not yet live-tested. Further limits: Not yet recorded.

## History
- 0.8.0 (2026-12-24): shared rule for switches.
- 0.7.0 (2026-12-22): progress report route; shared rules for merging related requests, appended plan decisions, paid tool limits and recall from all sources.
- 0.6.0 (2026-11-21): five plugins; feed, knowledge and money moved into the core; one MCP server. See `CHANGELOG.md` for 0.5.x and earlier.
