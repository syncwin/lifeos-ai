# LifeOS offline
Use when the LifeOS connection is missing, the LifeOS server failed to connect, or its cheapest call (`search_context("priorities")`) fails twice in a row.

1. Stop calling the LifeOS entity tools. Do not retry a third time.
2. Say once, in one short message: the LifeOS MCP URL option is unset or invalid; set both `lifeos_url` and `lifeos_token` in `/plugin` manage > lifeos options (an old `entityos_url` value is not carried over, so re-enter it as `lifeos_url`); Claude Desktop's "Finish setup" on the plugin server shows a literal `${user_config.lifeos_url}` and cannot send the token, so for the Connectors screen use the LifeOS MCPB bundle instead; optional check: open `<your server>/health`, which returns `{ok, version}` (use the owner's own server address; never guess or print one). Then ask once: "LifeOS is not reachable. Do you want a manual step-by-step pack instead? It lists what to do by hand, without your stored facts." Wait for the answer.
3. Yes: give the manual pack for the request (numbered steps the owner can do alone, each needing no owner fact from LifeOS). No: say how to fix it (set the LifeOS MCP URL and token under the core `lifeos` plugin options) and offer to continue without owner facts.
4. Continue the work without owner facts. Never invent one: priorities, brands, people, paths, policies, voice and limits are [UNKNOWN] until the owner types them in this chat. Typed answers are used for this run only and flagged as unverified.
5. Do not run steps that need an owner fact to be safe (for example moves, restores, money). List them as proposed tasks.
6. The scratchpad flags: "LifeOS offline; owner facts unverified".
