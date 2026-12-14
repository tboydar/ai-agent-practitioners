# Which workflow fits? · 如何挑工作流程

[Wiki](../index.md) / [Practice · 實作練習](../examples.md)

These are editorial combinations. Each row links to the project and its sources. Choose the step that matches the uncertainty you face.

以下是編輯整理的搭配方式。先找出目前還不確定的事，再選擇合適的步驟。各列都能連回專案與原始資料。

## 1 · Ship a CSV export / 交付 CSV 匯出功能

A customer wants to download invoices. The first test case is a month without invoices. Should the site disable the button or return a file with column names?

客戶想下載發票。第一個測試情境是當月沒有發票，按鈕該停用，還是要下載一份只有欄名的檔案？

| Decision · 待釐清事項 | Source · 參考專案 | Evidence to keep · 留下什麼 |
| --- | --- | --- |
| What should the user receive? 使用者會拿到什麼？ | [Matt Pocock](../people/matt-pocock/README.md) · `grill-me`, `to-spec` | A sample empty CSV and a rule for each role. 空白 CSV 範例與各角色的匯出權限。 |
| What is the smallest testable change? 最小可驗證的改動是什麼？ | [Jesse Vincent](../people/jesse-vincent/README.md) · Superpowers | One failing test for the agreed outcome, then the smallest implementation that passes. 先用失敗的測試確認規則，再做能讓測試通過的最小修改。 |
| Does the browser agree? 畫面操作的結果相同嗎？ | [Garry Tan](../people/garry-tan/README.md) · gstack | A browser run and the downloaded file. Check header order and record count. 留下瀏覽器操作紀錄與下載檔，核對欄序和筆數。 |

If the expected output is settled, start with the test. If the test passes but support still gets complaints, inspect the downloaded file with the user’s locale.

若預期輸出已確定，可以從測試開始。若測試通過但客服仍收到回報，就用使用者的地區設定開啟下載檔，確認實際呈現。

```mermaid
flowchart LR
    R["Invoice CSV request<br/>發票 CSV 匯出需求"] --> A["Agree on the file<br/>確認要交付的檔案"]
    A --> A1["Matt Pocock<br/>grill-me · to-spec"]
    A1 --> B["Write one failing test<br/>先寫一個會失敗的測試"]
    B --> B1["Jesse Vincent<br/>Superpowers"]
    B1 --> B2["Smallest change that passes<br/>讓測試通過的最小修改"]
    B2 --> C["Check in a browser<br/>在瀏覽器實際操作"]
    C --> C1["Garry Tan<br/>gstack"]
    C1 --> E["Downloaded file: header order and record count<br/>下載檔：欄序與筆數"]
    E -.-> F["Only if support still reports a problem: open the file with the user's locale<br/>只有客服仍收到回報時：用使用者的地區設定開檔"]
```

**Figure · 圖**　Each step leaves evidence for the next. Skip the first step only when the expected file is already settled. The dotted arrow is the locale check, which runs only if support still reports a problem. 每一步都留下下一步需要的證據。只有在預期檔案已經確定時，才跳過第一步直接寫測試。虛線是地區設定檢查，只有客服仍收到回報時才需要做。

## 2 · Prepare a product briefing / 準備產品簡報

1. [Matt Van Horn](../people/matt-van-horn/README.md) · Gather recent discussions with `last30days`. Separate a reported problem from reposts of the same story.<br>
   用 `last30days` 整理近期討論，把原始回報和轉貼同一件事的內容分開。
2. [Steph Ango](../people/steph-ango/README.md) · In Obsidian, keep a note for each claim with links to evidence and counterexamples.<br>
   在 Obsidian 裡為每個主張建一則筆記，連回佐證和反例。
3. [Cathryn Lavery](../people/cathryn-lavery/README.md) · Use a diagram to explain the sequence of events. Include dates and preserve uncertainty where the order is disputed.<br>
   用圖解呈現事件順序並標示日期。來源說法不一致時，在圖上保留疑點。
4. [歸藏](../people/歸藏/README.md) · Make a browser deck. Ask a reviewer to trace one slide back to the original report.<br>
   做成瀏覽器簡報，請審閱者任選一頁，試著追溯到最初的回報。

```mermaid
flowchart LR
    S1["1 · Gather recent discussions<br/>整理近期討論<br/>last30days"] --> S2["2 · One note per claim<br/>每個主張一則筆記<br/>Obsidian"]
    S2 --> S3["3 · Dated sequence diagram<br/>標示日期的事件圖<br/>diagram-design"]
    S3 --> S4["4 · Browser deck<br/>瀏覽器簡報"]
    S4 --> T["Reviewer traces one slide<br/>審閱者抽一頁回溯"]
    T -.-> S1
```

**Figure · 圖**　The dotted arrow is the review: any slide should lead back to the original report. 虛線代表審閱：任何一頁簡報都應該能追回最初的回報。

## 3 · Pick a way to keep context / 選擇如何保留前後文

| Symptom · 情境 | Read · 參考 | Acceptance check · 驗收 |
| --- | --- | --- |
| Tool output crowds the current chat. 單次工具輸出太長。 | [Mert Köseoğlu](../people/mert-koseoglu/README.md) · context-mode | Find one relevant line and point back to the full record. 能找出關鍵一行並回查完整紀錄。 |
| A new session loses yesterday’s decisions. 新對話接不上昨天的決策。 | [Alex Newman](../people/alex-newman/README.md) · claude-mem | Ask for the previous decision and verify it against a saved record. 取回前次決策，與先前紀錄比對。 |
| Several readers need a durable explanation. 多人需要能長期查證的說明。 | [This wiki’s source model · 本站來源架構](../../raw/README.md) | Add a contradictory source and check that both views remain visible. 新增持不同觀點的來源，確認兩種說法都能追溯。 |

```mermaid
flowchart TD
    Q{"Where does context get lost<br/>前後文在哪裡流失"}
    Q --> A["One tool output is too long<br/>單次工具輸出太長"]
    A --> A1["context-mode<br/>Mert Köseoğlu"]
    A1 --> A2["Find one line, keep the full record<br/>找出關鍵一行，保留完整紀錄"]
    Q --> B["A new session forgets decisions<br/>新對話接不上先前決策"]
    B --> B1["claude-mem<br/>Alex Newman"]
    B1 --> B2["Recall and verify against a saved record<br/>取回決策並與紀錄比對"]
    Q --> C["Many readers need durable evidence<br/>多人需要長期查證"]
    C --> C1["Source register and wiki<br/>來源紀錄與 Wiki"]
    C1 --> C2["Conflicting sources stay visible<br/>不同說法都能追溯"]
```

**Figure · 圖**　Pick the branch by symptom, then run its acceptance check. 先依症狀選分支，再做該分支的驗收。
