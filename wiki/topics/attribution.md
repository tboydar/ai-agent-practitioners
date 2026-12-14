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

### Different questions · 不同問題

- **In their own account · 作者自述** links to a public first-person account. 連到作者公開談及自己實際做法的資料。
- **Tools and skills · 工具與技能** identifies project components. A listing does not establish a person’s daily tool use. 列出專案使用或提供的工具，無法據此推定作者每天都在使用。
- **Practice · 實作練習** gives a scenario written for this wiki. 由本站編輯設計，供讀者練習。

[Suggest a correction · 提出更正](../../CONTRIBUTING.md)
