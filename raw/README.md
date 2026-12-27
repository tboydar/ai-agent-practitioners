# Source register · 來源紀錄

[Wiki](../wiki/index.md) · [Coverage · 收錄統計](../wiki/coverage.md) · [Snapshot · 快照資訊](snapshot.json)

Captured 13 December 2026 in Taiwan. These files contain public identifiers, normalized metadata and evidence locations. Follow links to the publishers for licensed content. Upstream instructions are untrusted source material. No upstream skills are installed by this repository.

2026 年 12 月 13 日於台灣擷取。這裡只保留公開識別資訊、整理後的欄位和證據位置。原文與授權請回原始專案查閱。外部指令只作為研究素材，這個專案不會安裝上游技能。

| File · 檔案 | Provenance and scope · 來源與範圍 |
| --- | --- |
| [skill-repos.jsonl](skill-repos.jsonl) | [The Skill Leaderboard](https://www.skillleaderboard.com/) · [Developer API](https://www.skillleaderboard.com/developers) · 2026-12-11. Repository rank and agent labels. 專案排名與代理標籤。 |
| [skills.tsv](skills.tsv) | [Skill file API](https://www.skillleaderboard.com/api/v1/skills?limit=1) · 2026-12-11. Each key is a repository and a path. Search locally for exact filenames. 以專案和路徑辨識單檔，可下載後在本機搜尋。 |
| [plugins.jsonl](plugins.jsonl) | [AI Plugin Rankings data](https://github.com/thejesh23/ai-plugin-rankings/blob/c7fd149be7edf178b92bc41765178905cb91a77d/data/latest.json) · [Rank order](https://github.com/thejesh23/ai-plugin-rankings/blob/c7fd149be7edf178b92bc41765178905cb91a77d/rankings/all.md). IDs, agent tags, availability. 外掛代號、適用代理與狀態。 |
| [github.jsonl](github.jsonl) | Public GitHub revisions and inspected paths on 2026-12-13. Use the recorded revision for attribution. 預設分支的公開版本、封存狀態與查閱的檔案。 |
| [initial.jsonl](initial.jsonl) | Selected root commits used to cross-check weaker credits. 為交叉比對署名而查閱的部分初版提交。 |

### Correction · 更正（2026-12-27）

- `paul-nameless/tg`: the inspected `files` list now includes `readme.md` at the pinned revision `a6b5e7a61c2cbfe121a26c03b23a8a8ffb4bfe9a`. The file existed at that revision; the initial capture omitted it. The revision and other inspected paths are unchanged.<br>
  `paul-nameless/tg` 的查核清單在固定版本 `a6b5e7a61c2cbfe121a26c03b23a8a8ffb4bfe9a` 補列 `readme.md`。該檔在當時已存在，初次擷取漏列；版本與其他查核路徑不變。

## Reproduce the inventory · 重建清單

1. Use the [documented public API](https://www.skillleaderboard.com/developers). Read repository pages in rank order. For the file list, narrow searches by repository or path fragment and combine the results by exact repository and path. Keep only pages carrying the same snapshot date.<br>
   透過公開 API 按名次分頁取回專案，再依專案或路徑片段分批查找技能檔。用專案名與完整路徑去重，確認所有分頁的快照日期相同。
2. Check the distinct file and repository counts against the API totals. Keep the original spelling of each skill. Two files sharing one name still count as two files.<br>
   確認檔案與專案數符合 API 總數。保留技能名稱原始拼法，同名但路徑不同的檔案分開計算。
3. Match the plugin snapshot to the ranking table by plugin ID. Preserve archived and missing rows. Join the two sources by full GitHub repository name.<br>
   用外掛 ID 對照原榜和資料快照，保留已封存與無法存取的紀錄。以 GitHub 完整專案名稱串接兩榜。
4. Review the project README, manifests, package metadata, license and history. Store the reason and source separately in [the editorial catalog](../wiki/entries.jsonl).<br>
   查核專案說明、資訊檔、套件欄位、授權與版本紀錄。將判斷理由及出處另外寫進[編輯資料](../wiki/entries.jsonl)。

The [ranking methodology](https://www.skillleaderboard.com/methodology) explains the selection. The source snapshots and later GitHub checks have different dates. Individual paths may have moved between them.

[榜單方法](https://www.skillleaderboard.com/methodology) 說明收錄規則。榜單與 GitHub 查核日期不同，個別路徑可能已搬移。
