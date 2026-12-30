# Changelog

## [0.9.0] - 2026-12-29
### Changed
- The core plugin ships no LifeOS connection or options any more; the skills use your own LifeOS connector (#499). Claude Code migration: see the core CHANGELOG.

## [0.8.0] - 2026-12-24
### Changed
- Shared rules copy: modules and features turn off cleanly; a settings switch only where essential and only with the user's pick.

## [0.7.0] - 2026-12-22
### Changed
- Self tasks: a related earlier task absorbs a new request.
- Shared rules copy: request merging, appended decisions, paid-tool budget guard, recall across all sources.

## [0.6.3] - 2026-12-12
### Changed
- Shared rules copy: offline message names the fix (set `lifeos_url` and `lifeos_token`; old `entityos_url` is not carried over; Desktop needs the MCPB bundle).

## [0.6.2] - 2026-12-01
### Changed
- Shared rules copy: never alter an approved, owner-tested feature or existing code the request does not name; regression-check approved behaviours before release.

## [0.6.1] - 2026-11-30
- Shared rules copy refreshed (dev and work flow owner rules).

## [0.6.0] - 2026-11-21

Breaking: the plugin `lifeos-selfos` is renamed `lifeos-self`, and its skills are renamed to match (`lifeos-selfos` is now `lifeos-self`, `lifeos-selfos-<stage>` is now `lifeos-self-<stage>`). Uninstall `lifeos-selfos` and install `lifeos-self`. Behaviour is unchanged. The plugin still needs the core `lifeos` plugin, which now holds the one LifeOS MCP connection (entity data is part of it).

## 0.5.2: 2026-11-23

**Changed**
- lifeos-verify agent: removed the undocumented `license` frontmatter key (directory gate D020).

## [0.5.1] - 2026-11-22

### Changed
- Version bump only, released together with the other LifeOS plugins.

## [0.5.0] - 2026-11-20

### Added
- First release as its own plugin, split from `lifeos` 0.4.0. Skills: `lifeos-selfos`, `lifeos-selfos-tasks`, `lifeos-selfos-reminders`, `lifeos-selfos-routines`.
- `references/`: copies of the core shared rules this module reads (kept in sync by a maintainer script, not shipped).

### Changed
- Needs the core `lifeos` plugin for the MCP connection and shared rules; the starter skills say so and stop when its tools are missing.
- Pointers to shared rules now resolve inside this plugin.
