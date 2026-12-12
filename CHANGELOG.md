# Changelog

The skill edition has its own version. It changes when the skill's instructions change or when the skill moves to a newer engine; the skill runs one exact published engine version, named in each entry.

## 1.0.5 — 2026-12-12

Plugin directory housekeeping; the roast works as before. The manifests and the marketplace file carry fewer web addresses: the marketplace file has none, and the manifests keep only the website, the author link and the listing links for documentation, support, privacy and terms.

## 1.0.4 — 2026-12-12

Plugin directory housekeeping; the roast works as before. The package's text no longer carries setup steps, names of other tools' files, or web addresses outside the front page's links. The skill keeps the one command it exists to run, the scanner at engine 10.2.4, and refers to the files the scanner writes by description. The front page points to the directories and the website for ways to add the plugin.

## 1.0.3 — 2026-12-12

The skill now runs the scanner at one exact version, 10.2.4, in place of whatever is newest, so what the plugin runs is fixed and can be reviewed. Engine 10.2.4 has no dependencies and no setup step.

## 1.0.2 — 2026-12-12

Plugin directory housekeeping. The skill's last step no longer describes how to set up anything outside this plugin: it mentions the check command and names the full plugin, and stops there. The skill now says plainly that the rules are written into agent rules files only when the user asks. The front page gains example prompts, a plain account of what the skill runs and writes, troubleshooting, and links to the privacy policy and terms.

## 1.0.1 — 2026-12-12

Plugin directory housekeeping; nothing changes in the skill. The plugin now ships no images. The Roast mark was in the package three times, and the plugin directory refuses images it cannot check. All three copies are gone, along with the two icon paths in the root manifest. The icon is set on each directory listing instead, so the package holds only text.

## 1.0.0 — 2026-11-07

First release. One skill, `roast-my-design-system`, that runs the published scanner and delivers the roast, the report and the rules file. Manifests and a marketplace file for both directories, and the Roast mark as the icon. Nothing in the plugin runs by itself.
