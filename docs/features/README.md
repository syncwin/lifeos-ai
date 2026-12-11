# Feature docs

Owner rule: no half-baked or undocumented feature. Every feature ships complete, working and custom-tested, with a feature doc that says what it does, how and why. A change to a skill, agent or plugin updates its feature doc and its index row in the same PR.

These docs live at the repo root and are not shipped in any plugin.

## Mapping

| Section | Answers |
|---|---|
| Context | why |
| Behaviour | what |
| How it works | how |
| Tests | proof |

Anything not known is written as "Not yet recorded." Facts come from `plugin.json`, the `SKILL.md` descriptions, `CHANGELOG.md` and git history.

## Template

```
# <Title>
**Status:** planned|beta|stable|deprecated | **Since:** X.Y.Z | **Updated:** X.Y.Z
## Context
## Behaviour
## How it works
## UI
## Tests
## Limits & known issues
## History
```

## Index

| Feature | Status | Since | File |
|---|---|---|---|
| LifeOS core (router, feed, knowledge, money, verify agent, MCP) | beta | 0.6.0 | [lifeos-core.md](lifeos-core.md) |
| LifeOS Self (tasks, reminders, routines) | beta | 0.6.0 | [lifeos-self.md](lifeos-self.md) |
| LifeOS Work (planning, log, report, results, content chain) | beta | 0.6.0 | [lifeos-work.md](lifeos-work.md) |
| LifeOS Device (health, backup, files) | beta | 0.6.0 | [lifeos-device.md](lifeos-device.md) |
| LifeOS Entity (owner facts) | beta | 0.6.0 | [lifeos-entity.md](lifeos-entity.md) |
| LifeOS desktop bundle (MCPB, not a plugin) | beta | 0.1.0 | [mcpb.md](mcpb.md) |
