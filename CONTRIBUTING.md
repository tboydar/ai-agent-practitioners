# Contribute · 參與編輯

[Wiki](wiki/index.md) · [Schema · 規格](AGENTS.md) · [Attribution · 署名原則](wiki/topics/attribution.md)

To suggest a correction, open a GitHub issue or pull request with the full repository name, the public credit or plugin ID, a source URL and the specific change. A correction can be submitted in either language. Use public professional names or published aliases.

提出更正時，請在 GitHub 議題或合併請求中附上完整專案名稱、公開署名或外掛 ID、來源網址及要修正的內容。可以使用英文或台灣繁中。請沿用公開發表時的姓名或筆名。

## Edit an entry · 編輯條目

1. Locate the project in [wiki/entries.jsonl](wiki/entries.jsonl). Check the document linked from the existing page and the new evidence.<br>
   在編輯資料中找到專案，比對原有證據與新來源。
2. Use the public byline in `people` or keep it empty if unconfirmed. Include the scope of a contribution in `credit`. Keep the same facts in both languages.<br>
   將公開署名填入 `people`，未確認時留空陣列。在 `credit` 說明貢獻範圍，確認雙語傳達同一組事實。
3. For an exercise, include an input, a concrete action and an observable outcome. For a personal-use claim, include the speaker’s public account in `practice_url`.<br>
   實作練習要交代輸入、具體動作和可驗收的結果。描述作者實際用法時，在 `practice_url` 附上本人的公開分享。
4. When adding or renaming a person, update [the article records](wiki/portraits.jsonl) and any references in `peer`. Choose a related task and explain a concrete choice. Check the two branches in the rendered Mermaid diagram.<br>
   新增人物或更正姓名時，請更新[文章資料](wiki/portraits.jsonl)及 `peer` 引用。選擇相關任務，寫清楚讀者該如何取捨，並確認 Mermaid 圖的兩個分支呈現正確。
5. Rebuild, review the diff and append a dated note to [log.md](log.md).<br>
   重建頁面、檢查差異，並在日誌末尾記下日期與變更。

```sh
python3 scripts/wiki.py
python3 scripts/wiki.py --check
git diff --check
```

Use Python 3.10 or newer. The check runs offline and verifies snapshot counts, project keys, bilingual fields, generated pages, links and reachability. Source interpretation and external links require editorial review.

請使用 Python 3.10 以上版本。離線檢查涵蓋快照筆數、專案對應、雙語欄位、產生的頁面、站內連結和導覽可達性。來源解讀與外部連結需另行查核。
