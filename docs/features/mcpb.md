# LifeOS desktop bundle (MCPB)
**Status:** beta | **Since:** 0.1.0 | **Updated:** 0.1.0

## Context
Claude Desktop users need the LifeOS MCP connection without editing JSON or running commands. An `.mcpb` bundle installs by double-click and prompts for the URL and token. It is not a plugin and is not listed in `marketplace.json`.

## Behaviour
Install the bundle, enter the LifeOS MCP URL (ends in `/mcp`) and the access token; the LifeOS tools then appear in Claude Desktop. No URL or token is in any file.

## How it works
`adapters/mcpb/manifest.json` (manifest_version 0.3, server type `node`) runs `npx -y mcp-remote@0.18.1 <url> --header Authorization:${AUTH_HEADER}`, with `AUTH_HEADER` set to `Bearer <token>` in `env` because Windows clients mangle spaces in args. `user_config`: `lifeos_url` (required) and `lifeos_token` (required, `sensitive: true`, stored by Claude Desktop). No bundled server code. Sources: modelcontextprotocol/mcpb MANIFEST.md, geelen/mcp-remote README.

Build: `mcpb pack adapters/mcpb <output>.mcpb`, output outside the repo (`*.mcpb` is git-ignored).

## UI
Claude Desktop settings form with two fields (URL, token).

## Tests
- `mcpb validate adapters/mcpb/manifest.json`: schema passes.
- `mcpb pack`: 2.4 kB bundle builds without an entry_point file.
- Secret grep over `adapters/mcpb`: clean.
- Not yet recorded: install and connect test in Claude Desktop (needs a live server).

## Limits & known issues
Needs Node 18+ and network access for `npx` to fetch the pinned `mcp-remote`. Token travels in an env var of the child process.

## History
0.1.0: first bundle.
