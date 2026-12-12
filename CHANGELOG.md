# Changelog

The skill edition has its own version. It changes when the skill's instructions change, not when the engine does; the skill always runs the latest published engine from npm.

## 1.0.1 — 2026-12-12

Plugin directory housekeeping; nothing changes in the skill. The plugin now ships no images. The Roast mark was in the package three times, as an icon beside the Claude manifest and as an icon and a logo in the assets folder, and the Claude plugin directory refuses images it cannot check. All three copies are gone, along with the two icon paths in the Codex section of the root manifest. The icon is set on each directory listing instead, so the package holds only text.

## 1.0.0 — 2026-11-07

First release. One skill, `roast-my-design-system`, that runs the published scanner from npm and delivers the roast, the report and the rules file. Manifests for Claude Code and Codex, a marketplace file for each, and the Roast mark as the icon. Nothing in the plugin runs on its own.
