# roast-my-design-system, the skill edition

Your AI can write the UI. This makes sure it writes your UI.

This is the skill-only edition of [roast-my-design-system](https://github.com/gregkozakiewicz/roast-my-design-system), built for the plugin directories of Claude and OpenAI. It holds one skill and nothing that runs by itself. When you ask for a roast, the skill runs the published scanner, reads the result, and tells you what the numbers mean.

## What you get

- **A score from 0 to 100** for how safely an AI agent can build new UI on your repo without going off-system, measured against 119 public repos and 10 reputable design systems.
- **The receipts.** Every distinct colour and its near-identical twins, the greys, the off-scale spacing values, the duplicated and never-imported components, the inline styles, the `!important`s, the arbitrary Tailwind values. Each count names where it lives.
- **A shareable report.** One self-contained HTML file, light and dark, with the agent's reading of the scan embedded and labelled as such.
- **The agent rules file.** On request, a paste-ready section for the rules file your AI agent reads, generated from the scan, so the mess stops regrowing.

The scan is deterministic and read-only. It needs Node 18 or newer. Nothing leaves your machine.

## Get it

Add it from the plugin directory of Claude or of OpenAI. Other ways to add it are on [the website](https://www.roastds.com).

The first thing to say is "roast my design system".

## Things to ask

- "Roast my design system."
- "Score this repo's design system and tell me the first three fixes."
- "Roast my design system, but leave out the `legacy` folder."
- "Write the agent rules file from that scan."

## What it runs and writes

The skill runs one thing: the published `roast-my-design-system` scanner, at one exact version (10.2.4). That version has no dependencies and no setup step, so nothing else is fetched or run. The scan reads your repo and does not change your code. It writes one HTML report at the repo root. If you ask for the rules file, it writes that too, and only if you ask for the rules to be applied, it adds a marked block to the agent rules files you already have. Nothing is sent anywhere; the only network use is fetching the scanner package the first time.

## Troubleshooting

- **"Node is missing" or an old Node version.** The scanner needs Node 18 or newer. Get Node 18 or newer, then ask again.
- **The first run is slow or fails offline.** The first run fetches the scanner package, so it needs a network connection once.
- **The score says there is nothing to measure.** The styling probably lives in another repo or package. Run the roast there.
- **Folders you don't want counted.** Ask to leave them out and name the folders.

## Which edition do I want?

| | Skill edition (this repo) | Full plugin |
|---|---|---|
| The roast, the report, the rules file | Yes | Yes |
| A review of every UI change as the agent makes it | No | Yes |
| Answers your agent can ask for while it writes UI, such as which component is canonical | No | Yes |
| Ships code | No, it runs the published scanner | Yes, the engine itself |
| Where it lives | Plugin directories | [GitHub](https://github.com/gregkozakiewicz/roast-my-design-system) and the [package registry](https://www.npmjs.com/package/roast-my-design-system) |

Both run the same engine, so the score is the same. The full plugin is the one to choose when you want the guard as well as the roast.

## Links

- [The website](https://www.roastds.com)
- [The engine, the benchmark and the full plugin](https://github.com/gregkozakiewicz/roast-my-design-system)
- [Privacy policy](https://www.roastds.com/privacy) and [terms of use](https://www.roastds.com/terms)
- [Questions and bugs](https://github.com/gregkozakiewicz/roast-my-design-system/issues)

MIT licence. Made by [Greg Kozakiewicz](https://gregkozakiewicz.com).
