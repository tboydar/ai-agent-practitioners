# Contribute · 參與編輯

[Wiki](wiki/index.md) · [Schema · 規格](AGENTS.md) · [Attribution · 署名原則](wiki/topics/attribution.md)

To suggest a correction, open a GitHub issue or pull request with the full repository name, the public credit or plugin ID, a source URL and the specific change. A correction can be submitted in either language. Use public professional names or published aliases.

提出更正時，請在 GitHub 議題或合併請求中附上完整專案名稱、公開署名或外掛 ID、來源網址及要修正的內容。可以使用英文或台灣繁中。請沿用公開發表時的姓名或筆名。

## Edit an entry · 編輯條目

1. Locate the project in [wiki/entries.jsonl](wiki/entries.jsonl). Check the document linked from the existing page and the new evidence.<br>
   在編輯資料中找到專案，比對原有證據與新來源。
2. Use the public byline in `people` or keep it empty if unconfirmed. Follow the naming, parenthesis and alias rules in [Names and bylines](wiki/topics/attribution.md); do not merge similar names without public evidence. Include the scope of a contribution in `credit`. Keep the same facts in both languages. Entry fields are checked against a fixed list: `profile` is only for a verified, still-resolving public GitHub username; `origin` pins the first commit at `https://github.com/{repo}/commit/{sha}`; `notice` is a bilingual caveat; and `speaker` names the speaker of a first-person claim when it is not `people[0]`. Unknown keys fail `--check`. See [the schema](AGENTS.md) for every allowed key.<br>
   將公開署名填入 `people`，未確認時留空陣列，並依[姓名與署名](wiki/topics/attribution.md)處理用字、括號與別名；沒有公開證據時不要合併名稱相近的人。在 `credit` 說明貢獻範圍，確認雙語傳達同一組事實。欄位限於固定清單：`profile` 只填已驗證且仍有效的公開 GitHub 使用者名稱；`origin` 以 `https://github.com/{repo}/commit/{sha}` 釘選初版提交；`notice` 是雙語注意事項；`speaker` 用於第一人稱自述者不是 `people[0]` 的情況。未知鍵會讓 `--check` 失敗，完整清單見[欄位規格](AGENTS.md)。
3. For an exercise, include an input, a concrete action and an observable outcome. For a personal-use claim, include the speaker’s public account in `practice_url`.<br>
   實作練習要交代輸入、具體動作和可驗收的結果。描述作者實際用法時，在 `practice_url` 附上本人的公開分享。
4. When adding or renaming a person, update [the article records](wiki/portraits.jsonl) and any references in `peer`. Choose a related task and explain a concrete choice. Check the two branches in the rendered Mermaid diagram. `source_file` must name a file in the project’s pinned `files` list; without it, `README.md` must be listed there. If the chosen project is archived and its entry has no `notice`, both `intro` fields must disclose the archive. Keep backticks and backslashes out of `name` and `cue`; the other Mermaid special characters are escaped automatically. Unknown keys fail `--check`.<br>
   新增人物或更正姓名時，請更新[文章資料](wiki/portraits.jsonl)及 `peer` 引用。選擇相關任務，寫清楚讀者該如何取捨，並確認 Mermaid 圖的兩個分支呈現正確。`source_file` 只能指向專案固定版本 `files` 清單中的檔案；省略時 `README.md` 必須在清單內。所選專案已封存而條目沒有 `notice` 時，兩個 `intro` 欄位都要說明封存。`name` 與 `cue` 不可含反引號或反斜線，其餘 Mermaid 特殊字元會自動轉義。未知鍵會讓 `--check` 失敗。
5. Rebuild, review the diff and append a dated note to [log.md](log.md).<br>
   重建頁面、檢查差異，並在日誌末尾記下日期與變更。

```sh
python3 scripts/wiki.py
python3 scripts/wiki.py --check
git diff --check
```

Use Python 3.10 or newer. The check runs offline and verifies snapshot counts, project keys, bilingual fields, generated pages, links and reachability. Source interpretation and external links require editorial review.

請使用 Python 3.10 以上版本。離線檢查涵蓋快照筆數、專案對應、雙語欄位、產生的頁面、站內連結和導覽可達性。來源解讀與外部連結需另行查核。
