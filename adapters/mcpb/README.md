# LifeOS desktop bundle (.mcpb)

One-click Claude Desktop install of the LifeOS MCP connection. It runs [mcp-remote](https://github.com/geelen/mcp-remote) to reach your own LifeOS MCP server over HTTP. Spec: [MCPB](https://github.com/modelcontextprotocol/mcpb). Not a plugin: it is not in `marketplace.json`.

## Install
1. Get the `.mcpb` file (built from this folder, see below).
2. Double-click it, or open Claude Desktop > Settings > Extensions and drop it in.
3. Enter your LifeOS MCP URL (ends in `/mcp`) and access token. The token is stored by Claude Desktop, never in the bundle.

Needs Node.js 18+ (ships with Claude Desktop) and network access for `npx` to fetch the pinned `mcp-remote`.

## Build
`npx @anthropic-ai/mcpb pack adapters/mcpb <output>.mcpb`. Write the output outside the repo; `*.mcpb` is git-ignored.

## Why the header is an env var
Windows clients mangle spaces inside `args`, so the manifest passes `Authorization:${AUTH_HEADER}` and sets `AUTH_HEADER` to `Bearer <token>` in `env` (mcp-remote README).
