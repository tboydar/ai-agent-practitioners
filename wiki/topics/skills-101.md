# Skills and plugins, from the ground up · 技能與外掛入門

[Wiki](../index.md) / [Agents · 代理](../agents/README.md) · [Skill names · 技能名稱](../names/README.md) · [Plugin ranking · 外掛排名](../rankings/plugins.md)

This wiki covers two kinds of projects: skills and plugins. This page explains what each one is, how an agent loads a skill and how plugins package skills with other parts. Facts come from the specification and official documentation as read on 14 December 2026. Product documentation changes often, so follow the links for the current version.

本站收錄兩類專案：技能和外掛。這一頁說明兩者分別是什麼、代理如何載入技能，以及外掛如何把技能和其他元件包在一起。內容依據 2026 年 12 月 14 日查閱的規格與官方文件。產品文件經常更新，請以連結中的最新版本為準。

## What is a skill? · 技能是什麼

A skill is a folder that contains at least a `SKILL.md` file ([specification, lines 6–21](https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/docs/specification.mdx?plain=1#L6-L21)). The file opens with YAML frontmatter, followed by instructions written in Markdown.

技能是一個資料夾，至少要有一份 `SKILL.md`。檔案開頭是 YAML 前置資料，後面是用 Markdown 寫的指示。

```mermaid
flowchart LR
    D["my-skill/<br/>技能資料夾"] --> S["SKILL.md<br/>required · 必要"]
    S --> F["Frontmatter: name, description<br/>前置資料：name、description"]
    S --> B["Body: instructions<br/>本文：操作指示"]
    D --> SC["scripts/<br/>code the agent can run · 可執行的程式"]
    D --> R["references/<br/>docs read when needed · 需要時才讀的文件"]
    D --> A["assets/<br/>templates, images, data · 範本、圖片、資料"]
```

**Figure · 圖**　Only `SKILL.md` is required. The three folders are recommended conventions, and a skill may hold other files as well ([lines 187–214](https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/docs/specification.mdx?plain=1#L187-L214)). 只有 `SKILL.md` 是必要的。三個資料夾是建議的慣例，技能也可以放其他檔案。

| Field · 欄位 | Required · 必填 | Rule · 規則 |
| --- | --- | --- |
| `name` | Yes · 是 | 1–64 characters: lowercase letters, numbers and hyphens. No hyphen at the start or end, no two hyphens in a row, and it must match the folder name. 1–64 字元，只能用小寫字母、數字和連字號；開頭與結尾不能是連字號，不能連續兩個連字號，而且必須和資料夾名稱相同。 |
| `description` | Yes · 是 | 1–1,024 characters, not empty. Says what the skill does and when to use it. 1–1,024 字元，不可空白，說明技能做什麼、什麼時候使用。 |
| `license` | No · 否 | A license name or a bundled license file. 授權名稱或隨附的授權檔。 |
| `compatibility` | No · 否 | Up to 500 characters about environment requirements. 最多 500 字元，說明執行環境需求。 |
| `metadata` | No · 否 | A map from string keys to string values. 字串對字串的鍵值對應。 |
| `allowed-tools` | No · 否 | Space-separated, pre-approved tools the skill may use. Experimental. 以空格分隔、預先核准技能可使用的工具，屬實驗性欄位。 |

Source · 出處：[specification, lines 25–32](https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/docs/specification.mdx?plain=1#L25-L32) · [name and description rules, lines 58–97](https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/docs/specification.mdx?plain=1#L58-L97). The [skill-creator case study](skill-creator.md) reads `name` and `description` in a real file. [skill-creator 案例](skill-creator.md)示範如何解讀實際檔案中的這兩個欄位。

## How an agent loads a skill · 代理如何載入技能

The specification describes three tiers ([lines 218–224](https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/docs/specification.mdx?plain=1#L218-L224)). Every skill's name and description load at startup. The full body loads only when the skill is activated. Files in `scripts/`, `references/` and `assets/` load only when the instructions need them. The specification recommends keeping `SKILL.md` under 500 lines.

規格把載入分成三層。啟動時只載入每個技能的名稱與說明；技能被啟用時，才讀入完整本文；`scripts/`、`references/`、`assets/` 裡的檔案，等指示用到時才讀取。規格建議 `SKILL.md` 少於 500 行。

```mermaid
flowchart TD
    A["Session starts<br/>工作階段開始"] --> T1["Tier 1: each skill's name and description, about 100 tokens per skill<br/>第一層：每個技能的名稱與說明，每個約 100 tokens"]
    T1 --> Q{"Task matches a description<br/>任務符合某個技能的說明"}
    Q --> N["No match: no body is loaded<br/>不符合：不載入任何本文"]
    Q --> T2["Tier 2: the full SKILL.md body, under 5,000 tokens recommended<br/>第二層：完整 SKILL.md 本文，建議少於 5,000 tokens"]
    T2 --> T3["Tier 3: only the files the instructions call for<br/>第三層：只讀取指示用到的檔案"]
```

**Figure · 圖**　This is the specification’s model. Descriptions loaded at startup let the agent decide when to use a skill. Bodies and resource files cost context only when used. Products add their own rules. In Claude Code, for example, a skill with `disable-model-invocation: true` keeps its description out of context until you invoke it, a subagent can preload a whole skill, and some descriptions are dropped when many skills exceed the listing budget ([skills](https://code.claude.com/docs/en/skills)). 這是規格描述的模型：啟動時載入的說明，讓代理判斷何時使用技能；本文和資源檔只在用到時才占用上下文。各產品另有規則。以 Claude Code 為例，設定 `disable-model-invocation: true` 的技能在被叫用前不會把說明放進上下文，子代理可以預先載入整個技能，技能太多、超過清單預算時，部分說明會被省略。

## Which agents document the format · 哪些代理在文件中支援這個格式

The format is published as an open specification at [agentskills.io](https://agentskills.io/specification). The table lists products whose own documentation, as read on 14 December 2026, says they follow it. It is not a complete list, and a product missing here may still read skills. The [agent directory](../agents/README.md) uses a different source: the rankings’ compatibility labels.

這個格式以開放規格發布在 agentskills.io。下表列出 2026 年 12 月 14 日查閱時，在自家文件中明確表示遵循這份標準的產品。這不是完整清單，沒有列出的產品也可能支援技能。[代理目錄](../agents/README.md)採用的是另一種來源：榜單的相容性標籤。

| Product · 產品 | Official documentation · 官方文件 |
| --- | --- |
| Claude Code | [Extend Claude with skills](https://code.claude.com/docs/en/skills) |
| ChatGPT and Codex | [Build skills](https://learn.chatgpt.com/docs/build-skills) |
| GitHub Copilot | [Agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |
| VS Code | [Agent skills](https://code.visualstudio.com/docs/agent-customization/agent-skills) |
| Gemini CLI | [Agent Skills](https://geminicli.com/docs/cli/skills/) |
| Kiro | [Skills](https://kiro.dev/docs/skills/) |
| OpenHands | [Skills](https://docs.openhands.dev/overview/skills) |

## Skills, plugins and the other parts · 技能、外掛與其他元件

Claude Code’s documentation defines these terms. Other agents use similar words with different meanings, so check each agent’s own documentation.

以下名詞依 Claude Code 文件的定義。其他代理可能用相近的詞指不同的東西，請查閱各自的文件。

| Term · 名詞 | Meaning · 說明 |
| --- | --- |
| [Skill · 技能](https://code.claude.com/docs/en/skills) | A `SKILL.md` of instructions. Claude uses it when relevant, or you invoke it with `/skill-name`. 寫有指示的 `SKILL.md`。Claude 會在相關時自動使用，也可以輸入 `/技能名稱` 直接叫用。 |
| [Custom command · 自訂指令](https://code.claude.com/docs/en/skills) | Merged into skills. Existing `.claude/commands/` files keep working. 已併入技能，既有的 `.claude/commands/` 檔案仍可使用。 |
| [Subagent · 子代理](https://code.claude.com/docs/en/sub-agents) | A specialized assistant with its own context window, system prompt and tool access. It returns a summary to the main conversation. 有獨立上下文視窗、系統提示與工具權限的專用助手，完成後把摘要交回主對話。 |
| [Hook · 掛鉤](https://code.claude.com/docs/en/hooks) | A shell command, HTTP endpoint, MCP tool call, LLM prompt or subagent that runs automatically at set points in a session. 在工作階段特定時點自動執行的 shell 指令、HTTP 端點、MCP 工具呼叫、LLM 提示或子代理。 |
| [MCP server · MCP 伺服器](https://code.claude.com/docs/en/mcp) | Connects Claude Code to external tools, databases and APIs through the open Model Context Protocol. 透過開放的 Model Context Protocol，讓 Claude Code 連接外部工具、資料庫和 API。 |
| [Plugin · 外掛](https://code.claude.com/docs/en/plugins/overview) | A directory of skills, agents, hooks, MCP servers or other components that Claude Code installs and loads as one unit. 把技能、代理、掛鉤、MCP 伺服器等元件放在同一個資料夾，一次安裝、一起載入。 |
| [Marketplace · 市集](https://code.claude.com/docs/en/plugins/overview) | A catalog that lists plugins and where to fetch each one. 列出外掛及其下載位置的目錄。 |

```mermaid
flowchart LR
    A["Add a marketplace<br/>加入市集"] --> M["marketplace.json<br/>市集目錄"]
    M --> E["Entry: name and source<br/>條目：名稱與來源"]
    E --> I["Install plugin at marketplace<br/>安裝指定市集的外掛"]
    I --> P["Plugin<br/>外掛"]
    P --> S["skills/<br/>技能"]
    P --> G["agents/<br/>子代理"]
    P --> H["hooks/<br/>掛鉤"]
    P --> X[".mcp.json<br/>MCP 伺服器"]
```

**Figure · 圖**　In a session, `/plugin marketplace add <source>` registers a catalog and `/plugin install <plugin>@<marketplace>` installs one entry ([install guide](https://code.claude.com/docs/en/plugins/install)). A marketplace needs `name`, `owner` and `plugins`. Each entry needs `name` and `source` ([marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)). 在工作階段中，用 `/plugin marketplace add <來源>` 加入目錄，再用 `/plugin install <外掛>@<市集>` 安裝其中一項。市集檔必須有 `name`、`owner`、`plugins`，每個條目必須有 `name` 和 `source`。

**A real example · 實例**　The [anthropics/skills marketplace file](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/.claude-plugin/marketplace.json) is named `anthropic-agent-skills`. It lists five plugin entries. Each points to the repository root and names the skill folders it loads: four in `document-skills`, twelve in `example-skills` and one each in `claude-api`, `academy-guide` and `discernment-nudge`. In this wiki the same project appears as a [skill collection](../skills/skills-anthropics/README.md) and as a [plugin](../plugins/anthropics-skills/README.md).

[anthropics/skills 的市集檔](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/.claude-plugin/marketplace.json)名稱是 `anthropic-agent-skills`，列出五個外掛條目。每個條目都指向專案根目錄，並列出要載入的技能資料夾：`document-skills` 有四個，`example-skills` 有十二個，`claude-api`、`academy-guide`、`discernment-nudge` 各一個。本站同時把這個專案列為[技能集](../skills/skills-anthropics/README.md)和[外掛](../plugins/anthropics-skills/README.md)。

**“Plugin” in the rankings · 榜單上的「外掛」**　AI Plugin Rankings scopes itself to “plugins / extensions proper” for Claude Code, Cursor, GitHub Copilot and Codex CLI ([design, line 22](https://github.com/thejesh23/ai-plugin-rankings/blob/c7fd149be7edf178b92bc41765178905cb91a77d/docs/superpowers/specs/2026-05-28-ai-plugin-rankings-design.md?plain=1#L22)) and lists skill packs as out of scope ([line 30](https://github.com/thejesh23/ai-plugin-rankings/blob/c7fd149be7edf178b92bc41765178905cb91a77d/docs/superpowers/specs/2026-05-28-ai-plugin-rankings-design.md?plain=1#L30)). Even so, its 11 December 2026 list ranks the anthropics/skills collection sixth ([plugin ranking](../rankings/plugins.md)). The label spans several agents’ formats, so a plugin rank does not tell you how a project is packaged. Open the repository to check. 外掛榜的設計把範圍定在 Claude Code、Cursor、GitHub Copilot 和 Codex CLI 的外掛與擴充功能，並把技能包列為不收錄。但 2026 年 12 月 11 日的榜單仍把 anthropics/skills 技能集排在第 6 名。這個標籤橫跨多種代理的格式，外掛排名看不出專案的封裝方式，請回到專案本身確認。

## Learn with this wiki · 用本站學習

```mermaid
flowchart TD
    L1["1 · Skills and plugins<br/>技能與外掛入門"] --> L2["2 · A creator comparison<br/>一篇創作者比較"]
    L2 --> L3["3 · A workflow<br/>一套工作流程"]
    L3 --> L4["4 · An exercise<br/>一個練習"]
    L4 --> L5["5 · Credits and sources<br/>查核署名與來源"]
    L5 --> L6["6 · A correction<br/>提出更正"]
```

**Figure · 圖**　A suggested reading order. Each step links below. 建議的閱讀順序，各步驟的連結如下。

1. This page · 本頁
2. [Creator comparisons · 創作者比較](creators.md)
3. [Which workflow fits? · 如何挑工作流程](workflows.md)
4. [Practice · 實作練習](../examples.md)
5. [How credits work · 如何判定署名](attribution.md) · [How this wiki works · 本站如何運作](how-this-wiki-works.md)
6. [Contribute · 參與編輯](../../CONTRIBUTING.md)

## Sources · 來源

- Agent Skills specification at [`83021e2`](https://github.com/agentskills/agentskills/tree/83021e2be457a9b6679148719c1f6074f0ad975e) · [specification.mdx](https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/docs/specification.mdx) · [agentskills.io](https://agentskills.io/specification)
- Claude Code documentation, read 14 December 2026 · [skills](https://code.claude.com/docs/en/skills) · [plugins](https://code.claude.com/docs/en/plugins/overview) · [install](https://code.claude.com/docs/en/plugins/install) · [marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference) · [subagents](https://code.claude.com/docs/en/sub-agents) · [hooks](https://code.claude.com/docs/en/hooks) · [MCP](https://code.claude.com/docs/en/mcp)
- [Anthropic, “Equipping agents for the real world with Agent Skills”, 16 October 2025](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)
- [anthropics/skills marketplace.json at c82f95b](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/.claude-plugin/marketplace.json) · [AI Plugin Rankings design at c7fd149](https://github.com/thejesh23/ai-plugin-rankings/blob/c7fd149be7edf178b92bc41765178905cb91a77d/docs/superpowers/specs/2026-05-28-ai-plugin-rankings-design.md)
