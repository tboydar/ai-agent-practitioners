# How credits work · 如何判定署名

[Wiki](../index.md) / [Source records · 來源紀錄](../../raw/README.md)

The unit of attribution is the ranked project or collection. Individual files may have different authors. A personal folder can represent a public pseudonym, a co-creator or a named compiler. Follow the cited file to see the role. Stars and compatibility labels say nothing about authorship.

署名以榜單上的專案或技能集為單位，個別檔案可能另有作者。人物資料夾也收錄公開筆名、共同創作者與具名彙編者。請依引用的文件判讀實際角色。星數和相容性標籤都無法證明誰是作者。

| Case · 情況 | How to read the entry · 判讀方式 |
| --- | --- |
| [Jiayuan Zhang](../people/jiayuan-zhang/README.md) | The project name refers to Andrej Karpathy’s observations. The initial guidelines are credited to Zhang. 專案名稱提到 Karpathy，因為他的觀察提供靈感，初版指引由 Zhang 提交。 |
| [Matt Pocock](../people/matt-pocock/README.md) | One project has both a skill rank and a plugin ID. The profile retains both. 同一個專案同時上兩榜，在同一人物頁保留兩個入口。 |
| [Shreya Shankar](../people/shreya-shankar/README.md) · [Hamel Husain](../people/hamel-husain/README.md) | Jointly credited work appears under each person. 共同署名的作品可從各自的人物頁找到。 |
| [Anthropic skills](../skills/skills-anthropics/README.md) · [anthropics-skills](../plugins/anthropics-skills/README.md) | The collection has a publisher and many contributors. Both name indexes link to the project. 技能集有發布組織與多位貢獻者，技能與外掛各有名稱入口。 |

### Evidence · 證據

Prefer a creator statement, explicit byline or manifest author. For weaker signals such as a personal copyright notice, look for corroboration in early history. A repository owner, marketplace operator, first committer or inspiration alone is insufficient. An unresolved project can move to a person’s page when stronger evidence arrives.

優先閱讀作者自述、明確署名或外掛資訊檔中的作者欄。若只有個人版權聲明，可向前查閱提交紀錄交叉比對。單憑專案持有人、市集管理者、首次提交者或靈感來源，都不足以判定創作歸屬。找到更完整的資料後，可以把按名稱收錄的專案移到人物頁。

```mermaid
flowchart TD
    S["Ranked project or collection<br/>榜上的專案或技能集"] --> D{"Which evidence exists<br/>手上有哪種證據"}
    D --> Y["Creator statement, byline or manifest author<br/>作者自述、明確署名或資訊檔作者欄"]
    Y --> YP["Names a person or public alias<br/>指名個人或公開筆名"]
    YP --> P["Person page<br/>列入人物頁"]
    Y --> YO["Names an organization, or the scope is unclear<br/>署名為組織或範圍不明"]
    YO --> N
    D --> W["Personal copyright notice only<br/>只有個人版權聲明"]
    W --> C["Check early commits<br/>查閱早期提交紀錄"]
    C --> C1["Corroborated<br/>找到佐證"]
    C1 --> P
    C --> C2["Not corroborated<br/>沒有佐證"]
    C2 --> N["Skill or plugin name index<br/>依技能或外掛名稱收錄"]
    D --> X["Owner, marketplace operator, first committer, inspiration or stars only<br/>只有持有人、市集管理者、首次提交者、靈感來源或星數"]
    X --> N
    N --> L["Stronger evidence later<br/>日後找到更完整的資料"]
    L --> P
```

**Figure · 圖**　Each arrow follows the rules above. A byline that names an organization keeps the project under its name. A name index is a holding place, not a verdict. 圖中每條路徑都對應上方的判讀規則。署名是組織時，專案依名稱收錄。依名稱收錄只是暫存位置，不代表已判定沒有作者。

### Names and bylines · 姓名與署名

- **Keep the published byline · 保留公開發表的署名。** Record the creator’s name or public alias as published, including its script, capitalization, word order and internal separators. Do not convert Simplified Chinese to Traditional Chinese or translate an alias. For example, `向阳乔木` keeps its Simplified spelling even when the Traditional Chinese prose later uses `喬木` or the English prose uses `Qiaomu`; `Peng · 智珠在睿` keeps its middle dot because it is part of the byline.<br>
  依公開發表的寫法記錄姓名或筆名，保留用字、簡繁、大小寫、詞序與名稱內部的符號。例如 `向阳乔木` 保留簡體署名，後文可依語言使用簡稱 `喬木` 或 `Qiaomu`；`Peng · 智珠在睿` 的中間點屬於署名本身，不任意替換。
- **Parentheses · 括號。** When an English or romanized name is followed by a Chinese alias in parentheses, use half-width parentheses with one space before the opening bracket: `Gimi (米未可)`, `Jane (小耳)`, `逸尘 (Yichen)`, `橘子 (Orange)`. Keep an alias in its original position inside a full name, as in `Oscar (Yutao) Wu`. Social handles stay in the cited evidence rather than becoming part of the name field. Jane’s pinned LICENSE, for instance, writes `Jane (@xiaoerzhan / 小耳)`, while the wiki uses the shorter name-and-alias form.<br>
  英文或拼音名後接中文別名時，統一用半形括號，並在左括號前留一個半形空格，例如 `Gimi (米未可)`、`Jane (小耳)`、`逸尘 (Yichen)`、`橘子 (Orange)`；別名位於全名中間時留在原位，如 `Oscar (Yutao) Wu`。社群帳號留在引用的證據中，不寫進姓名欄。例如 Jane 的固定版本 LICENSE 寫作 `Jane (@xiaoerzhan / 小耳)`，Wiki 只採英文名加中文別名的短式。
- **Titles · 標題。** Generated headings separate a byline from a task description with an em dash (` — `), not a middle dot. The middle dot still separates the English and Traditional Chinese task pairs. This keeps a name like `Peng · 智珠在睿` readable in `Peng · 智珠在睿 — Edit an evidence deck · 編修有佐證的簡報`.<br>
  產生器標題以破折號（` — `）分隔署名與任務，不用中間點，讓 `Peng · 智珠在睿` 這類自帶中間點的署名不會和雙語分隔符混淆；英文與繁中任務之間仍以 ` · ` 分隔。例如 `Peng · 智珠在睿 — Edit an evidence deck · 編修有佐證的簡報`。
- **Short references · 內文簡稱。** Use the full byline on first mention in a page. Later sentences may use the short name in the language of that sentence. The stored `name` and both `intro` fields still use the full byline, and the compiler checks them.<br>
  同一頁首次提及時使用完整署名，後文可依句子語言使用簡稱。資料中的 `name` 與兩個 `intro` 欄位仍使用完整署名，編譯器會核對。

### Similar names · 名稱相近時

A shared given name, romanization or field is not enough to merge two records. Treat people as the same only when public evidence connects the accounts, for example the same public account, the same linked website or handle, a cross-reference from one profile to the other, or matching public contact details in the pinned history. Different GitHub accounts, different commit-author identities and different published copyright holders support keeping records separate. If identity remains uncertain, keep the records separate and say what evidence would resolve it instead of guessing.<br>
單名、拼音相同或研究領域相近都不足以合併兩筆紀錄。只有公開證據能連起兩個帳號時才視為同一人，例如同一公開帳號、彼此連結的個人網站或帳號、一方個人檔案連到另一方，或固定版本歷史中的公開聯絡方式一致。不同 GitHub 帳號、不同提交作者身分或不同版權署名，都支持先分列。身分仍有疑問時維持分列，並說明需要什麼證據才能確認，不憑猜測合併。

We reviewed four pairs raised by the 14 December 2026 audit. None had public evidence sufficient to merge them, so all remain separate. The links below point to pinned files where available; commit author identities are visible in each repository’s public history.<br>
我們查核了 2026 年 12 月 14 日稽核提出的四組名單，都沒有足以合併的公開證據，因此全部維持分列。下表盡量連到固定版本的檔案；提交作者身分可在各專案的公開歷史中核對。

| Names · 名稱 | Public evidence · 公開證據 | Conclusion · 結論 |
| --- | --- | --- |
| `Jesse` and `Jesse Vincent` | The [plugin manifest](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/.claude-plugin/plugin.json) and [marketplace manifest](https://github.com/Jesseovo/last30days-skill-cn/blob/f560345767af3ff89733d2c2b15714eac6a8f436/.claude-plugin/marketplace.json) credit `Jesse` at [github.com/Jesseovo](https://github.com/Jesseovo). The [Superpowers manifest](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/.claude-plugin/plugin.json) credits `Jesse Vincent`, and the [README](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/README.md) credits him at Prime Radiant. The repositories use different accounts, contact details and commit-author identities. | Different people. Keep separate. 帳號、聯絡方式與所屬團隊都不同，維持分列。 |
| `Heinrich` and `Heinrich Krupp` | The [arscontexta plugin manifest](https://github.com/agenticnotetaking/arscontexta/blob/2acfd5cc4473c4d06c46be63df748e77e00e2746/.claude-plugin/plugin.json) credits `Heinrich` at `https://arscontexta.org`. The [mcp-memory-service pyproject.toml](https://github.com/doobidoo/mcp-memory-service/blob/4e48c94ac2beebfb21c1bd2c6d97000676f7e846/pyproject.toml) credits `Heinrich Krupp`, and the [doobidoo account](https://github.com/doobidoo) displays Henry Krupp. The projects, accounts and contact details differ, with no public cross-reference. | No evidence sufficient to merge. Keep separate pending confirmation from either maintainer. 查無公開交叉連結，專案與聯絡方式不同；在本人確認前維持分列。 |
| `Norman` and `旬常` | The [norman-skill README](https://github.com/N-tongxue/norman-skill/blob/274c7bc2d5523a7ad584ba1d826e9e94fe4534cf/README.md) introduces its author as `N同学 (Norman)`, a PhD student at Tsinghua University, under the [N-tongxue account](https://github.com/N-tongxue). The [research-writing-skill LICENSE](https://github.com/Norman-bury/research-writing-skill/blob/6f7959554b4614d879d79cb4ece9ed04a7c8a88c/LICENSE) credits `旬常`, its [plugin manifest](https://github.com/Norman-bury/research-writing-skill/blob/6f7959554b4614d879d79cb4ece9ed04a7c8a88c/.claude-plugin/plugin.json) credits `Norman-bury`, and its commits come from the [Norman-bury account](https://github.com/Norman-bury) with different addresses. | Both work on research workflows, but the accounts, published names and commit identities differ. Keep separate. 兩人都做科研流程工具，但帳號、公開署名與提交身分不同，維持分列。 |
| `Feng` and `FengZhenfei` | The [anti-defensive-writing README](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill/blob/e65bd9d8bf8ed8b9af809e5aff8237d76370876d/README.md) bylines `Adkid-Zephyr`; the [Adkid-Zephyr account](https://github.com/Adkid-Zephyr) displays `Feng`, and both names appear in that repository’s commit history. The [carrel LICENSE](https://github.com/FengZhenfei/carrel/blob/eb2a12cdf656a4e5dec9fed4c735036f2755ea14/LICENSE) credits `FengZhenfei`, and the [FengZhenfei account](https://github.com/FengZhenfei) and its commits use a separate identity. | Different accounts and commit identities. A shared romanized given name is not enough to merge. Keep separate. 帳號與提交身分不同，僅拼音名相同不足以合併，維持分列。 |

### Different questions · 不同問題

- **In their own account · 作者自述** links to a public first-person account. 連到作者公開談及自己實際做法的資料。
- **Tools and skills · 工具與技能** identifies project components. A listing does not establish a person’s daily tool use. 列出專案使用或提供的工具，無法據此推定作者每天都在使用。
- **Practice · 實作練習** gives a scenario written for this wiki. 由本站編輯設計，供讀者練習。

[Suggest a correction · 提出更正](../../CONTRIBUTING.md)
