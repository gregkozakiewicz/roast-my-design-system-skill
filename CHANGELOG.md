# Changelog

The skill edition has its own version. It changes when the skill's instructions change or when the skill moves to a newer engine; the skill runs one exact engine version from npm, named in each entry.

## 1.0.3 — 2026-12-12

The skill now runs the scanner at one exact version, 10.2.4, in place of whatever npm calls latest, so what the plugin runs is fixed and can be reviewed. Engine 10.2.4 has no dependencies and no install scripts.

## 1.0.2 — 2026-12-12

Plugin directory housekeeping. The skill's last step no longer describes how to set up anything outside this plugin: it mentions the check command and names the full plugin, and stops there. The skill now says plainly that the rules are written into agent files only when the user asks. The README gains example prompts, a plain account of what the skill runs and writes, troubleshooting, and links to the privacy policy and terms.

## 1.0.1 — 2026-12-12

Plugin directory housekeeping; nothing changes in the skill. The plugin now ships no images. The Roast mark was in the package three times, as an icon beside the Claude manifest and as an icon and a logo in the assets folder, and the Claude plugin directory refuses images it cannot check. All three copies are gone, along with the two icon paths in the Codex section of the root manifest. The icon is set on each directory listing instead, so the package holds only text.

## 1.0.0 — 2026-11-07

First release. One skill, `roast-my-design-system`, that runs the published scanner from npm and delivers the roast, the report and the rules file. Manifests for Claude Code and Codex, a marketplace file for each, and the Roast mark as the icon. Nothing in the plugin runs on its own.
