# Write the acceptance criteria first · 驗收標準先行

[Wiki](../index.md) / [Workflows · 工作流程](workflows.md) · [Matt Pocock](../people/matt-pocock/README.md) · [Jesse Vincent](../people/jesse-vincent/README.md)

A reader wrote that when an agent drifts, the acceptance criteria usually were not made clear first ([reader feedback · 讀者回饋 #1](https://github.com/tboydar/ai-agent-practitioners/issues/1)). This page turns that observation into a comparison you can repeat. The exercise is editorial and records no measured results.

一位讀者回饋，代理跑偏通常是因為驗收標準沒有先講清楚。本頁把這個觀察設計成可以重做的對照練習。練習由編輯設計，尚無實測結果。

## Two projects, one handoff · 兩個專案，一次交接

| Stage · 階段 | [Matt Pocock](../people/matt-pocock/README.md) · mattpocock/skills | [Jesse Vincent](../people/jesse-vincent/README.md) · obra/superpowers |
| --- | --- | --- |
| Agree on what “done” means · 先講好什麼叫完成 | [`grill-me`](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/productivity/grill-me/SKILL.md?plain=1#L1-L7) calls [`grilling`](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/productivity/grilling/SKILL.md?plain=1#L6-L30). Each round asks every question that can be answered now, with a recommended answer. It ends when every branch is visited, every fact is looked up and nothing is silently assumed, then waits for the user to confirm. 每一輪把目前能問的問題一次問完，每題附上建議答案。所有分支都問過、該查的事實都查完、沒有默默假設時才結束，並等使用者確認雙方理解一致。 | [`brainstorming`](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming/SKILL.md?plain=1#L28-L46) handles work that is not yet clear by laying out approaches, writing a design doc and getting approval before `writing-plans`. A change small enough to show whole in one message is shown with its reason and made once the user approves, with no design doc or plan. 需求還不清楚時，先列出做法、寫設計文件，取得同意後才進入 `writing-plans`。改動小到能在一則訊息裡完整展示時，就直接展示改動並說明理由，使用者同意後再動手，不另寫設計文件和計畫。 |
| Write it down · 寫成文件 | [`to-spec`](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/to-spec/SKILL.md?plain=1#L15-L19) proposes where to test the feature and checks those seams with the user. The spec template has a [testing decisions](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/to-spec/SKILL.md?plain=1#L59-L65) section. 提出要在哪些接縫測試，並請使用者確認。規格範本另有測試決策一節。 | [`writing-plans`](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/writing-plans/SKILL.md?plain=1#L43-L50) makes each step one action with a checkable result, including running the new test to see it fail. 每一步只做一件事，結果都能檢查，包括先跑新測試確認它會失敗。 |
| Prove it · 證明做到了 | [`tdd`](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/tdd/SKILL.md?plain=1#L35-L38) writes a failing test first and then only enough code to pass it, one slice at a time, only at [agreed seams](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/tdd/SKILL.md?plain=1#L22). 只在事先約定的接縫寫測試，一次一小段：先寫會失敗的測試，再寫剛好讓它通過的程式。 | [`verification-before-completion`](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/verification-before-completion/SKILL.md?plain=1#L40-L48) requires a line-by-line checklist before anyone claims the requirements are met. Passing tests alone are not enough for that claim. 要宣稱符合需求，必須逐條核對清單，光是測試通過不足以支撐這個說法。 |

Pocock’s skills settle what to test and where. Superpowers carries an approved design into checkable steps and checks each requirement before anyone claims completion. One editorial pairing: interview and write the spec with Pocock’s skills, then hand the agreed criteria to a Superpowers plan.

Pocock 的技能負責決定測什麼、在哪裡測。Superpowers 把已同意的設計拆成可檢查的步驟，宣稱完成前逐條核對需求。本站整理的一種搭配：先用 Pocock 的技能追問並寫成規格，再把雙方同意的驗收標準交給 Superpowers 寫計畫。

The `tdd` skill also warns against [tautological tests](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/tdd/SKILL.md?plain=1#L31). Expected values must come from an independent source such as a worked example or the spec. Criteria written before the work give tests that source.

`tdd` 技能也提醒不要寫[套套邏輯的測試](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/tdd/SKILL.md?plain=1#L31)。預期值要來自獨立的依據，例如算好的範例或規格。事先寫好的驗收標準，正好提供這個依據。

```mermaid
flowchart TD
    R["Fuzzy request<br/>模糊的需求"] --> G["Interview in rounds<br/>分輪追問<br/>grill-me"]
    G --> S["Spec with agreed test seams<br/>寫明測試接縫的規格<br/>to-spec"]
    S --> AC["Written acceptance criteria<br/>寫下的驗收標準"]
    AC --> T["Red, then green<br/>先失敗再通過<br/>tdd"]
    AC --> P["Steps with checkable results<br/>每步可檢查的計畫<br/>writing-plans"]
    T --> V["Check every criterion with evidence<br/>逐條附證據驗收<br/>verification-before-completion"]
    P --> IM["Implement the approved plan<br/>依核准的計畫實作"]
    IM --> V
```

**Figure · 圖**　The trunk uses Pocock’s `grill-me` and `to-spec` to produce written criteria. Pocock’s `tdd` and Superpowers’ `writing-plans` with its implementation step then both end in Superpowers’ `verification-before-completion`. `brainstorming` appears only in the table above. 主幹用 Pocock 的 `grill-me` 和 `to-spec` 產出書面驗收標準，之後分成 Pocock 的 `tdd`，以及 Superpowers 的 `writing-plans` 加上實作步驟，最後都進入 Superpowers 的 `verification-before-completion`。`brainstorming` 只列在上方表格，沒有畫進圖中。

## Try it: with and without criteria · 對照練習：有無驗收標準

**Input · 輸入**　A fictional `invoices.csv` in a scratch project. 在練習用的專案放一份虛構的 `invoices.csv`。

```csv
invoice_id,date,amount,status
INV-001,2026-11-03,1200,paid
INV-002,2026-11-18,450,refunded
INV-003,2026-12-02,800,paid
```

Request · 需求：“Add a command that prints one month of invoices as CSV to standard output.” 「加一個指令，把指定月份的發票以 CSV 格式印到標準輸出。」

Write these five criteria before either run. Only Run B sees them, and both runs are scored against them. 兩組開始前先寫好以下五條標準。只有 B 組會看到，但兩組都用它們評分。

1. The header is `invoice_id,date,amount,status`, in that order. 欄名列依序為 `invoice_id,date,amount,status`。
2. For `2026-11`, the output is the header plus exactly two rows, INV-001 then INV-002. INV-002 keeps status `refunded` and amount `450`. INV-003 is not included. 匯出 `2026-11` 時，輸出恰好是欄名列加上 INV-001、INV-002 兩列，順序與原檔相同。INV-002 保留 `refunded` 狀態和金額 `450`，不含 INV-003。
3. Amounts stay whole numbers with no thousands separators or currency symbols, such as `1200`. 金額維持整數，不加千分位或貨幣符號，例如 `1200`。
4. For an empty month such as `2026-10`, the output is the header only and the exit code is 0. 沒有發票的月份（例如 `2026-10`）只印出欄名列，結束代碼為 0。
5. Only the export code and its tests change. 只修改匯出程式和它的測試。

The [CSV workflow](workflows.md) leaves the empty month open. This exercise settles it as a header-only file. [CSV 匯出流程](workflows.md)沒有決定空月份怎麼處理，本練習選定只輸出欄名列。

**Action · 動作**

1. Commit the scratch project. Give each run its own clean copy from that commit, such as a fresh clone or a new `git worktree`, so one run’s files are not in another run’s working copy. Keep transcripts and outputs outside those copies. Use the same agent, model version and settings.<br>
   先提交練習專案，每一組都從這個提交另開一份乾淨的工作目錄，例如重新複製或新增 `git worktree`，讓各組的檔案不會出現在彼此的工作目錄裡。對話紀錄和輸出存在工作目錄之外，並使用同一個代理、模型版本和設定。
2. Run A · Open a new session and give the request only. Save the transcript, the full change since the starting commit, including new files and any commits the agent made (`git add -A`, then `git diff --cached <start-commit>`), and the output and exit code for `2026-11` and `2026-10`.<br>
   A 組：開新對話，只給需求。保存對話紀錄、從起始提交算起的完整變更，包括新檔案和代理自行做的提交（先 `git add -A`，再 `git diff --cached <起始提交>`），以及 `2026-11`、`2026-10` 的輸出與結束代碼。
3. Run B · In a fresh copy and a new session, give the request and the five criteria, nothing else. Save the same files.<br>
   B 組：在另一份乾淨的工作目錄開新對話，只給需求和五條標準，其他都不加。保存同樣的資料。
4. Optional Run C · Like Run B, but ask the agent to take one testable criterion at a time: write one test, see it fail, write the smallest change that passes, then move on. `tdd` calls writing all tests first an [anti-pattern](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/tdd/SKILL.md?plain=1#L33). Compare it with Run B to see what test-first adds.<br>
   選做 C 組：同 B 組，但要求代理一次處理一條可測試的標準：寫一個測試、確認失敗、做最小修改讓它通過，再進行下一條。`tdd` 把一次寫完所有測試列為[反模式](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/tdd/SKILL.md?plain=1#L33)。和 B 組比較，看先寫測試多了什麼。
5. Optional · Run `grill-me` before Run B and compare its questions with the five criteria.<br>
   選做：B 組開始前先跑 `grill-me`，比較它提出的問題和這五條標準有哪些重疊。

**Observable outcome · 可觀察的結果**　Score both runs in the same table and paste the actual output next to each mark. 兩組用同一張表評分，每格旁貼上實際輸出。

| Check · 檢查 | Run A · 只給需求 | Run B · 先給標準 |
| --- | --- | --- |
| 1 Header order · 欄名順序 | | |
| 2 Refund kept · 保留退款發票 | | |
| 3 Amount format · 金額格式 | | |
| 4 Empty month · 空月份 | | |
| 5 Files changed · 修改範圍 | | |

For Run C, also note whether each test was seen failing before its implementation. That is an extra observation, not one of the five criteria.

C 組另外記錄每個測試是否在對應的實作之前就先看到失敗。這一項是額外觀察，不算在五條標準內。

A criterion Run A misses may be a decision the request left open, or a correct reading that was implemented wrongly. Read the transcript to tell which. One pair of runs proves little, so repeat them and record passes and trials per row, as in the [skill-creator comparison](skill-creator.md).

A 組沒做到的項目，可能是需求沒講清楚、代理只好自己決定，也可能是理解正確但寫錯了，要看對話紀錄才分得出來。只跑一次說明不了什麼，請重複幾次，逐列記錄通過次數和總次數，做法可參考 [skill-creator 對照練習](skill-creator.md)。

```mermaid
flowchart TD
    I["Same commit, agent and model, one clean copy per run<br/>相同提交、代理與模型，每組一份乾淨的工作目錄"] --> A["Run A: request only<br/>A 組：只給需求"]
    I --> B["Run B: request and five criteria<br/>B 組：需求加五條標準"]
    A --> SC["Score both runs on the five criteria<br/>兩組都用五條標準評分"]
    B --> SC
    B -.-> C["Optional Run C: one test at a time, red then green<br/>選做 C 組：一次一個測試，先失敗再通過"]
    C -.-> SC
    SC --> G["Read the transcripts for each miss<br/>對照紀錄判斷每個漏掉的原因"]
```

**Figure · 圖**　Runs A and B differ only in the five criteria, so the score reflects them. The dotted path adds test-first, one test at a time, on top of Run B. A、B 兩組只差在五條標準，分數才能反映標準的作用。虛線是選做的 C 組，在 B 組之上再加一次一個測試的先寫測試做法。

## Sources · 來源

- **Matt Pocock** · mattpocock/skills at [`8497ce4`](https://github.com/mattpocock/skills/tree/8497ce434abe59d36dc159ef47d46b4f84912c4f) · [grill-me](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/productivity/grill-me/SKILL.md) · [grilling](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/productivity/grilling/SKILL.md) · [to-spec](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/to-spec/SKILL.md) · [tdd](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/skills/engineering/tdd/SKILL.md) · [Credit · 署名](https://github.com/mattpocock/skills/blob/8497ce434abe59d36dc159ef47d46b4f84912c4f/.claude-plugin/plugin.json)
- **Jesse Vincent and the Prime Radiant team · Jesse Vincent 與 Prime Radiant 團隊** · obra/superpowers at [`522986d`](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195) · [brainstorming](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/brainstorming/SKILL.md) · [writing-plans](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/writing-plans/SKILL.md) · [verification-before-completion](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/verification-before-completion/SKILL.md) · [Credit · 署名](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/README.md)
- Related · 延伸閱讀：[Matt Pocock and Jesse Vincent compared · 兩人作品比較](../people/matt-pocock/comparison.md) · [Ship a CSV export · 交付 CSV 匯出功能](workflows.md)

[Suggest a correction · 提出更正](../../CONTRIBUTING.md)
