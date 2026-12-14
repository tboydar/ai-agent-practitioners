# Who gets credit for skill-creator? · skill-creator 該如何署名？

[Wiki](../index.md) · [Attribution · 署名原則](attribution.md) · [Skills · 技能集](../skills/skills-anthropics/README.md) · [Plugin · 外掛](../plugins/anthropics-skills/README.md)

A reader finds the same name in an article and a marketplace manifest. Is that enough to credit this person with creating a particular skill? First identify what each source actually describes.

在一篇文章和一份市集資訊檔看到相同的姓名，能據此把某項技能歸給這位作者嗎？先看每份資料能證明哪個角色。

## Three records, three roles · 三份證據與三種角色

| Evidence · 證據 | What it supports · 可確認的範圍 |
| --- | --- |
| [Anthropic article, 16 October 2025 · 技術文章](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) | The acknowledgments credit Barry Zhang, Keith Lazuka and Mahesh Murag with writing the article. 文章末段列出三位撰文者 Barry Zhang、Keith Lazuka 和 Mahesh Murag。 |
| [Marketplace manifest · 市集資訊檔](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/.claude-plugin/marketplace.json#L3-L38) | Keith Lazuka appears as marketplace owner. The example-skills plugin lists the skill-creator directory. 市集負責人欄列出 Keith Lazuka，example-skills 外掛清單包含 skill-creator 目錄。 |
| [Skill definition · 技能定義](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md?plain=1#L1-L6) · [Format · 欄位規格](https://agentskills.io/specification) | The name and description identify the skill and when to use it. Neither field credits an individual creator. 名稱和說明指出技能的用途及使用時機，這兩個欄位都沒有指明個人作者。 |

```mermaid
flowchart LR
    A["Article, 2025-10-16<br/>技術文章"] --> A1["Article authors<br/>撰文者"]
    M["marketplace.json<br/>市集資訊檔"] --> M1["Marketplace owner<br/>市集負責人"]
    K["SKILL.md<br/>技能定義"] --> K1["Name and when to use it<br/>名稱與使用時機"]
    A1 --> D["Skill creator still open<br/>個別技能作者仍待確認"]
    M1 --> D
    K1 --> D
```

**Figure · 圖**　Three documents support three different roles. None of them names the creator of this skill. 三份文件各自證明不同角色，沒有一份指出這項技能的作者。

**Editorial decision.** Keep the Anthropic collection under its project and plugin names. These records support the article byline and the marketplace role. A personal credit for this specific skill remains open. A direct creator statement or file-level credit would warrant a fresh review.

**編輯判斷**　保留目前的技能集和外掛名稱入口。現有資料足以確認撰文者和市集負責人，個別技能的作者仍待確認。若找到創作者直接說明或該檔案的明確署名，再重新審查。

## A comparison you can repeat · 可以重做的對照練習

The [evaluation guide](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md?plain=1#L169-L187) compares a new skill with the same task run without it. For a revision, use the earlier version as the baseline. The exercise below is an editorial example. It records no measured results or personal usage claims.

依照[評估指南](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md?plain=1#L169-L187)，新技能可與未啟用技能的結果比較，改版則可用舊版當基準。以下是編輯設計的練習，尚無實測分數，也沒有推定任何人的使用習慣。

1. **Input · 輸入**　A fictional receipt lists two items at NT$120 each and a NT$30 discount. The buyer's business ID is missing. 虛構收據列出兩件單價 120 元的商品，折抵 30 元，沒有買方統一編號。
2. **Task · 任務**　Ask for the quantity, subtotal, amount due and buyer's business ID. Keep the prompt, model version and input fixed across both runs. 要求列出數量、小計、應付金額和買方統編。兩組使用相同提示、模型版本和輸入。
3. **Checks · 驗收**　Compare the outputs without revealing which used the new skill. Check for quantity 2 and subtotal NT$240, total NT$210, and an explicit missing ID. 隱去組別再逐項檢查。數量應為 2，小計 240 元，應付 210 元，買方統編應註明未提供。

```mermaid
flowchart TD
    I["Same receipt, prompt and model version<br/>相同收據、提示與模型版本"] --> R1["Run with the new skill<br/>啟用新技能"]
    I --> R2["Baseline: no skill or the earlier version<br/>基準：不啟用或使用舊版"]
    R1 --> H["Hide which run is which<br/>隱去組別"]
    R2 --> H
    H --> C1["Quantity 2, subtotal NT$240<br/>數量 2、小計 240 元"]
    H --> C2["Amount due NT$210<br/>應付 210 元"]
    H --> C3["Buyer ID marked missing<br/>統編註明未提供"]
    C1 --> T["Passes and trials per check<br/>每項的通過次數與總次數"]
    C2 --> T
    C3 --> T
```

**Figure · 圖**　Score each check on its own row. A correct total cannot hide an invented ID. 每個檢查項目分開計分，金額正確也掩蓋不了憑空填入的統編。

Record each check separately across repeated trials. A correct total can otherwise hide an invented ID.

重複測試時，逐項記錄通過次數和總次數。只核對金額，很容易漏看憑空填入的統編。
