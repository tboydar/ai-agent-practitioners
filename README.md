# AI Agent Practitioners

**[繁體中文（台灣）](README.zh-TW.md)** · [Wiki](wiki/index.md) · [People](wiki/people/README.md) · [Agents](wiki/agents/README.md) · [Practice](wiki/examples.md) · [Skills 101](wiki/topics/skills-101.md)

Who built the skill? What did they use it for? Follow a creator across tools, look up a plugin by name, or try a worked example with your own agent.

**483 people and public aliases** · **700 skill projects** · **341 plugins** · **27 agents**

## Compare two approaches

Browse [all 483 creator articles](wiki/topics/creators.md). Each introduces a creator through a published project, compares it with a related work and includes a Mermaid decision diagram, two exercises and sources.

| Question | Read the comparison |
| --- | --- |
| Does the team agree on what “archive” means? What would make the change testable? | [Matt Pocock and Jesse Vincent](wiki/people/matt-pocock/comparison.md) |
| Are you looking for a line in today’s build log or a decision from yesterday’s conversation? | [Mert Köseoğlu and Alex Newman](wiki/people/mert-koseoglu/comparison.md) |
| Does a screen feel crowded because the spacing varies or because too many buttons compete for attention? | [s13k and Edison Li](wiki/people/s13k/comparison.md) |

## Start with a task

When an agent drifts, check first whether anyone wrote down the acceptance criteria before it started. [Compare a run with and without them](wiki/topics/acceptance-first.md).

| What you want to do | Start here | Look for |
| --- | --- | --- |
| Turn a fuzzy feature request into a test | [Matt Pocock](wiki/people/matt-pocock/README.md) | `grill-me` → `to-spec` → `tdd` · [Acceptance criteria first](wiki/topics/acceptance-first.md) |
| Agree on a design before editing | [Jesse Vincent](wiki/people/jesse-vincent/README.md) | Superpowers, from brainstorming to a written plan |
| Inspect a change in a running app | [Garry Tan](wiki/people/garry-tan/README.md) | gstack’s review and QA roles |
| Investigate a long tool response | [Mert Köseoğlu](wiki/people/mert-koseoglu/README.md) | context-mode and SQLite full-text search |
| Research what changed this month | [Matt Van Horn](wiki/people/matt-van-horn/README.md) | last30days and source comparison |
| Explain a process visually | [Cathryn Lavery](wiki/people/cathryn-lavery/README.md) | From a diagram brief to SVG |
| Present an illustrated article | [Jim Liu](wiki/people/jim-liu/README.md) · [歸藏](wiki/people/歸藏/README.md) | Article art and browser-based slides |

Read a [side-by-side walkthrough](wiki/topics/workflows.md) or [look up a creator’s own account](wiki/field-notes.md). Each page pairs English with Traditional Chinese for Taiwan.

## Browse the collection

| Start from | Where to look |
| --- | --- |
| A person | [Creator directory](wiki/people/README.md), one folder per credited person or public alias |
| A skill | [All skill names](wiki/names/README.md) · [Ranked repositories](wiki/rankings/skills.md) |
| A plugin | [Plugin IDs and rank](wiki/rankings/plugins.md) |
| No confirmed individual creator | [Skills by name](wiki/skills/by-name/README.md) · [Skill collections](wiki/skills/README.md) · [Plugins by name](wiki/plugins/README.md) |
| An agent | [Claude Code](wiki/agents/claude-code.md) · [Codex](wiki/agents/codex.md) · [Cursor](wiki/agents/cursor.md) · [Copilot](wiki/agents/copilot.md) · [Gemini CLI](wiki/agents/gemini-cli.md) · [All agents](wiki/agents/README.md) |

The **11 December 2026** snapshot combines [The Skill Leaderboard](https://www.skillleaderboard.com/) and [AI Plugin Rankings](https://github.com/thejesh23/ai-plugin-rankings/tree/c7fd149be7edf178b92bc41765178905cb91a77d). The [coverage report](wiki/coverage.md) separates projects, files, names and credits. Rankings and compatibility labels come from those sources. Check permissions and licensing before installing anything.

A person can be credited for a collection that includes contributions by others. Each entry points to its evidence. The **Practice** sections are original exercises. The [attribution guide](wiki/topics/attribution.md) explains name collisions, adaptations and shared credits.

## Maintain the wiki

Copy a [maintenance prompt](prompts/maintain.md) to refresh both rankings, audit sources, update one creator or submit a pull request. [繁體中文提示詞](prompts/maintain.zh-TW.md)

This repository follows [Andrej Karpathy’s LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). It keeps [source records](raw/README.md), edited summaries, linked pages and a [change log](log.md) in Git. [How this wiki works](wiki/topics/how-this-wiki-works.md) maps the pattern to the files here. Open [AGENTS.md](AGENTS.md) for the schema or [CONTRIBUTING.md](CONTRIBUTING.md) to correct a credit.

```sh
python3 scripts/wiki.py --check
```

## License

Original wiki prose and editorial content, including generated pages and the practice exercises, are licensed under [Creative Commons Attribution 4.0 International](LICENSE). The maintenance code in `scripts/` is licensed under the [MIT License](LICENSE-CODE). Third-party names, project titles, quoted material, metadata and upstream rankings remain with their authors and sources under their own terms; see [NOTICE](NOTICE) and the [source register](raw/README.md). This repository’s licenses do not relicense third-party work.
