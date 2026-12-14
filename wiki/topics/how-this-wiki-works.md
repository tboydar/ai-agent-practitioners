# How this wiki works · 本站如何運作

[Wiki](../index.md) / [Sources · 來源](../../raw/README.md) · [Schema · 維護規格](../../AGENTS.md) · [Log · 日誌](../../log.md)

This repository follows Andrej Karpathy’s LLM Wiki pattern ([gist, revision ac46de1](https://gist.githubusercontent.com/karpathy/442a6bf555914893e9891c11519de94f/raw/ac46de1ad27f92b28ac95459c782c07f6b8c964a/llm-wiki.md)). The gist describes three layers and three operations. This page maps each one to files here and notes where the repository works differently.

本專案依循 Andrej Karpathy 的 LLM Wiki 架構。原文描述三個層次和三種操作，本頁逐一對應到這個專案的檔案，並註明做法不同的地方。

## Three layers · 三個層次

| Layer · 層次 | In the gist · 原文 | Here · 本站 |
| --- | --- | --- |
| Raw sources · 原始資料 | Immutable. The LLM reads them and never modifies them (line 29). 不可更動，LLM 只讀不改。 | [raw/](../../raw/README.md) keeps normalized metadata and evidence locations. It changes only as one dated batch. 保存整理後的欄位和證據位置，只能整批換成同一日期的快照。 |
| The wiki · Wiki | Markdown pages that the LLM writes and maintains (line 31). 由 LLM 撰寫並維護的 Markdown 頁面。 | An editorial catalog, `wiki/entries.jsonl` and `wiki/portraits.jsonl`, compiled into pages by `scripts/wiki.py`, plus hand-written topics. 編輯資料經 `scripts/wiki.py` 編譯成頁面，另有手寫主題頁。 |
| The schema · 規格 | A file such as CLAUDE.md or AGENTS.md that sets structure and workflows (line 33). 規定結構與流程的檔案，例如 CLAUDE.md 或 AGENTS.md。 | [AGENTS.md](../../AGENTS.md), [CONTRIBUTING.md](../../CONTRIBUTING.md) and maintenance prompts in [English](../../prompts/maintain.md) and [Traditional Chinese](../../prompts/maintain.zh-TW.md). AGENTS.md、CONTRIBUTING.md，以及中英文維護提示詞。 |

```mermaid
flowchart TD
    S1["Skill Leaderboard API<br/>技能榜 API"] --> R["raw/ dated snapshot<br/>raw/ 同日期快照"]
    S2["AI Plugin Rankings at one commit<br/>外掛榜固定版本"] --> R
    S3["READMEs, manifests and commits<br/>專案說明、資訊檔與提交紀錄"] --> R
    R --> E["wiki/entries.jsonl<br/>專案編輯資料"]
    R --> P["wiki/portraits.jsonl<br/>人物文章資料"]
    A["AGENTS.md<br/>維護規格"] --> E
    A --> P
    E --> C["scripts/wiki.py<br/>編譯器"]
    P --> C
    R --> C
    C --> G["Generated pages<br/>自動產生的頁面"]
    H["Hand-written index and topics<br/>手寫索引與主題頁"] --> K
    G --> K["wiki.py --check<br/>本機檢查"]
    K --> CI["GitHub Actions<br/>CI 檢查"]
```

**Figure · 圖**　People and agents edit the two JSONL files, the hand-written pages, the schema and the prompts, and refresh `raw/` as one dated batch. Every generated page starts with a marker, and the compiler refuses to overwrite a page without one. 人和代理會編輯兩個 JSONL 檔、手寫頁、規格與提示詞，並以同一日期整批更新 `raw/`。自動產生的頁面開頭都有標記，沒有標記的頁面，編譯器不會覆寫。

## Three operations · 三種操作

| Operation · 操作 | In the gist · 原文 | Here · 本站 |
| --- | --- | --- |
| Ingest · 匯入 | Read a source, write a summary, update the index and related pages, append to the log (line 37). 讀來源、寫摘要、更新索引與相關頁面，再記入日誌。 | Refresh `raw/` as one batch, edit the catalog, rebuild and log the change ([AGENTS.md](../../AGENTS.md)). 整批更新 `raw/`、編輯資料、重建頁面並寫入日誌。 |
| Query · 查詢 | Answer with citations. Good answers can become new pages (line 39). 附出處回答，好的答案可以存成新頁面。 | Start from people, agent and name pages and cite both the wiki page and the original evidence. Reusable answers become bilingual topic pages such as this one. 從人物、代理與名稱頁開始查，同時引用 Wiki 頁面和原始證據。值得重用的結論寫成雙語主題頁，例如本頁。 |
| Lint · 檢查 | A periodic LLM health check for contradictions, stale claims, orphan pages and missing links (line 41). 定期請 LLM 檢查矛盾、過時說法、孤立頁面和缺少的連結。 | A deterministic check covers counts, keys, bilingual fields, generated pages, links and reachability ([CONTRIBUTING.md](../../CONTRIBUTING.md)). People review meaning, credits, duplicate identities and aging sources. 程式檢查筆數、對應、雙語欄位、產生頁、連結與可達性；語意、署名、重複身分與過期來源由人工核對。 |

```mermaid
flowchart LR
    E["Edit the catalog or a topic<br/>編輯資料或主題頁"] --> B["python3 scripts/wiki.py<br/>重建頁面"]
    B --> C["--check<br/>自動檢查"]
    C --> M["Review meaning and credits<br/>人工核對語意與署名"]
    M --> L["Append to log.md<br/>寫入日誌"]
    L --> PR["Pull request runs the check again<br/>PR 在 CI 重跑檢查"]
```

**Figure · 圖**　The script catches structural errors. Translation, attribution and source age still need a person. 程式抓得到結構錯誤，譯文、署名與來源新舊仍需要人工判斷。

## Where this wiki differs · 與原始架構的差異

1. **Raw data is metadata, not documents.** Licensed text stays with its publisher ([source register](../../raw/README.md)).<br>
   **原始資料只存欄位，不存全文。** 有授權的內容請回原出處閱讀。
2. **Most pages are compiled.** People, agent, name and ranking pages, and the [creator article index](creators.md), are rebuilt from the catalog. The index and the other topic pages, including this one, are written by hand.<br>
   **大部分頁面由程式編譯。** 人物、代理、名稱與排名頁，以及[創作者文章目錄](creators.md)，都由編輯資料重建；索引和其他主題頁（包括本頁）則是手寫。
3. **The index routes questions.** [wiki/index.md](../index.md) has one row per question. Full listings live in generated pages such as [creators](creators.md) and [skill names](../names/README.md).<br>
   **索引依問題導覽。** 每列對應一個問題，完整清單放在自動產生的頁面。
4. **The log records meaningful changes.** Headings use `## date · title` instead of the gist’s `## [date] operation | title` (line 49).<br>
   **日誌只記重要變更。** 標題格式是 `## 日期 · 標題`，不是原文建議的 `## [日期] 操作 | 標題`。

## How the two rankings are ordered · 兩個榜單如何排序

- **The Skill Leaderboard** · Its [methodology page](https://www.skillleaderboard.com/methodology), read on 14 December 2026, says the default order follows GitHub stars. It searches GitHub daily, reviews uncertain cases by hand and publishes dated snapshots. This wiki uses the 11 December 2026 snapshot ([snapshot.json](../../raw/snapshot.json)).<br>
  **技能榜**　2026 年 12 月 14 日查閱的方法頁寫明：預設依 GitHub 星數排序，每天搜尋 GitHub，不確定的案例由人工審查，並發布有日期的快照。本站使用 2026 年 12 月 11 日的快照。
- **AI Plugin Rankings** · At the pinned commit, [rank.py](https://github.com/thejesh23/ai-plugin-rankings/blob/c7fd149be7edf178b92bc41765178905cb91a77d/scripts/rank.py?plain=1#L8-L28) sorts archived plugins last, then by stars. A separate trending list uses the 24-hour star gain. The comment on line 11 says “Archived first”, but the sort key places archived plugins last. When a comment and code disagree, trust the code and the published output.<br>
  **外掛榜**　固定版本的 `rank.py` 把已封存的外掛排在最後，其餘依星數排序；另一份趨勢榜看 24 小時內的星數增加量。第 11 行註解寫「Archived first」，實際的排序鍵卻把封存項目放在最後。註解和程式不一致時，以程式和實際輸出為準。

Stars measure attention. They do not establish authorship or quality ([attribution](attribution.md)).

星數反映關注度，不能證明作者身分，也不代表品質。

```sh
python3 scripts/wiki.py
python3 scripts/wiki.py --check
```

[Skills and plugins 101 · 技能與外掛入門](skills-101.md) · [Suggest a correction · 提出更正](../../CONTRIBUTING.md)
