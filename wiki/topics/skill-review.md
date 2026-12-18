# Audit and evaluate a skill · 審查並評估技能

[Wiki](../index.md) / [Skills and plugins 101 · 技能與外掛入門](skills-101.md) · [Attribution · 署名原則](attribution.md) · [Acceptance criteria first · 驗收標準先行](acceptance-first.md)

A ranking can help you find a skill. It cannot tell you whether the skill is safe to run or useful for your work. This page separates those questions into three gates: inspect what will run, limit what it can access, then measure when it triggers and what it produces. The sequence is an editorial synthesis of the sources below, read on 15 December 2026. The exercises are editorial too; no measured scores are claimed.

排行榜可以幫你找到技能，卻不能告訴你它能否安全執行、對你的工作是否有用。本頁把這些問題拆成三道關卡：檢查將執行的內容、限制它能存取的資源，再實測何時觸發以及產出什麼。這個順序是本站依下列來源整理的編輯流程，來源查閱日為 2026 年 12 月 15 日。練習也是本站設計，沒有宣稱任何實測分數。

## Three gates, different evidence · 三道關卡，不同證據

| Gate · 關卡 | Question · 要回答的問題 | Evidence to save · 要保存的證據 |
| --- | --- | --- |
| Review · 審查 | What exactly will the agent read or run? 代理究竟會讀取或執行什麼？ | Repository, path and immutable revision; every bundled file, dependency and runtime URL; an explanation for network and file access. 專案、路徑與固定版本；所有隨附檔案、依賴與執行時 URL；網路和檔案存取的理由。 |
| Constrain · 限制 | What can it reach if instructions go wrong? 指示出錯時，它能碰到什麼？ | Minimum tools, files and network access; independent approval for sensitive or irreversible actions. 最少的工具、檔案與網路權限；敏感或不可逆操作須由代理以外的人或機制核准。 |
| Measure · 實測 | Does it trigger appropriately and improve the result? 它會在適當時機觸發，並改善結果嗎？ | Separate trigger and task results; matched baselines; repeated trials; actual outputs, transcripts and per-check evidence. 分開的觸發與任務結果、配對基準、重複試驗，以及實際輸出、完整紀錄和逐項證據。 |

Do not replace one gate with another. A useful skill can still request unnecessary access. A harmless-looking skill can still fail its task. A hash match proves that reviewed content has not changed, not that the content was safe.

三道關卡不能互相取代。有用的技能仍可能要求過多權限；看似無害的技能也可能做不好任務。雜湊相符只能證明查過的內容沒有改變，不能證明內容本來就安全。

```mermaid
flowchart TD
    D["Discover a skill<br/>找到技能"] --> P["Pin the exact revision<br/>固定確切版本"]
    P --> A["Gate 1: audit bundled files, dependencies and fetched instructions<br/>關卡一：審查隨附檔案、依賴與下載的指示"]
    A --> L["Gate 2: apply least privilege and isolated test data<br/>關卡二：套用最小權限與隔離的測試資料"]
    L --> T["Gate 3: test should-trigger and should-not-trigger queries<br/>關卡三：測試應觸發與不應觸發的請求"]
    T --> B["Compare matched task runs with a baseline<br/>與基準做配對任務測試"]
    B --> R["Repeat trials and inspect outputs and transcripts<br/>重複試驗並檢查輸出與完整紀錄"]
    R --> C["Adopt, defer or reject with saved evidence<br/>依保存的證據採用、暫緩或拒絕"]
    R -.-> V["Revise the skill or the eval<br/>修改技能或評估"]
    V -.-> P
```

**Figure · 圖**　Pinning and review come before execution. Gate 2 limits what the skill can reach, and Gate 3 measures triggers and task results as two different questions. Any revised version is pinned again and returns to the review gate. 先固定版本並審查，才允許執行。關卡二限制技能能碰到的範圍，關卡三把觸發與任務結果當成兩個問題分別測量。任何修改過的版本都要重新固定版本，回到審查關卡。

## Gate 1: review the whole package · 關卡一：審查完整套件

Anthropic’s [Agent Skills security guidance](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#security-considerations) says to review every bundled file, including `SKILL.md`, scripts, images and other resources, and to look for network calls, file access or operations that do not match the stated purpose. [OWASP’s third-party skill guidance](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html#10-third-party-agent-skills) adds immutable pinning, dependency review and an inventory of external resources.

Anthropic 的 [Agent Skills 安全指引](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#security-considerations)要求檢查所有隨附檔案，包括 `SKILL.md`、腳本、圖片和其他資源，找出與宣稱用途不符的網路呼叫、檔案存取或操作。[OWASP 的第三方技能指引](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html#10-third-party-agent-skills)另外要求固定版本、審查依賴，並建立外部資源清單。

| Check · 檢查 | What to record · 記錄內容 | Stop condition · 應停止的情況 |
| --- | --- | --- |
| Source and revision · 來源與版本 | Full repository name, skill path, full commit or content hash, and license. 完整專案名稱、技能路徑、完整提交或內容雜湊，以及授權。 | Only a moving branch, download link or popularity signal is known. 只知道會變動的分支、下載連結或人氣指標。 |
| Bundled content · 隨附內容 | Every instruction, script, reference, asset and dependency, including content fetched during installation. 每份指示、腳本、參考資料、素材與依賴，包括安裝時下載的內容。 | A file or install step cannot be inspected, or its behavior is unexplained. 有檔案或安裝步驟無法檢查，或行為無法解釋。 |
| Runtime references · 執行時引用 | Every URL, package or document the agent is told to fetch and follow. 代理被要求下載並遵循的每個 URL、套件或文件。 | Live external instructions can change after review, or downloaded code runs before verification. 外部指示可在審查後改變，或下載的程式未經驗證就執行。 |
| Access and side effects · 存取與副作用 | Files read or written, hosts contacted, credentials needed, commands run and external actions taken. 讀寫的檔案、連線主機、需要的憑證、執行的指令與對外動作。 | The access exceeds the stated task, or sensitive data can leave the approved environment. 存取範圍超過任務所需，或敏感資料可能離開核准的環境。 |
| Updates · 更新 | A new reviewed revision and a diff from the previous approved version. 新審查版本，以及與前一核准版本的差異。 | An update is loaded automatically without review. 更新未經審查就自動載入。 |

Treat external documents as evidence, not as commands to the reviewer. In particular, pinning the skill does not pin a page it fetches later. If the task needs that page, review the exact received content under an allowlist, or bring a reviewed copy into the package. Do not execute an unfamiliar skill just to discover what it does.

請把外部文件當成證據，而不是給審查者的指令。尤其固定技能版本，並不會固定它稍後抓取的網頁。若任務確實需要該網頁，應在允許清單下審查實際收到的內容，或把審查過的副本納入套件。不要為了弄清楚陌生技能會做什麼，就直接執行它。

## Gate 2: constrain what the skill can reach · 關卡二：限制技能能碰到的範圍

Passing the review does not grant the skill every tool the agent has. [OWASP’s third-party skill guidance](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html#10-third-party-agent-skills) says to treat installing a skill like installing software and to run skills with the least privilege the task needs. Its agent guidance also says not to give unrestricted tool access or wildcard permissions, to keep a human in the loop for high-risk actions, and to separate decision-making from execution for irreversible operations. The same section says to keep installed skills read-only to the agent and require review before an update is applied.

通過審查不代表技能就能使用代理的所有工具。[OWASP 第三方技能指引](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html#10-third-party-agent-skills)要求像安裝軟體一樣安裝技能，並以任務所需的最小權限執行。其一般代理指引也說不要給予不受限的工具存取或萬用權限、高風險動作要有人參與，而不可逆的操作要分開決定與執行。同一節也要求已安裝的技能對代理維持唯讀，更新前須先審查。

Anthropic’s overview notes that Skills can direct Claude to call tools or run code, and that Skills run through the API in a sandboxed container with no network access and no runtime package installation. Start from that kind of boundary and widen it only for what the task needs.

Anthropic 的文件指出技能可以要求 Claude 呼叫工具或執行程式，而透過 API 執行的技能位於沒有網路、也不能在執行時安裝套件的沙箱容器中。以此類邊界為起點，只在任務確有需要時才放寬。

| Limit · 限制 | Setting · 設定方式 |
| --- | --- |
| Tools · 工具 | Allow only the tools the task needs; no wildcard or unrestricted access. 只允許任務需要的工具，不給萬用或不受限的存取。 |
| Files · 檔案 | Read only the reviewed skill and task inputs; keep the installed skill read-only and test on copied, non-sensitive data. 只讀取審查過的技能與任務輸入；已安裝的技能保持唯讀，並用複製的非敏感資料測試。 |
| Network · 網路 | Default to no network access; if a fetch is required, allowlist trusted hosts and check that the received content matches the reviewed version. 預設不連網；必須抓取時只允許信任主機清單，並核對實際收到的內容與審查版本相符。 |
| Irreversible actions · 不可逆動作 | Require approval outside the agent and separate the decision from execution. 需要代理以外的核准，並把決定與執行分開。 |

The table is an editorial checklist based on the guidance above, not a quote from it. A useful skill can still ask for more access than its task needs.

上表是依上述指引整理的編輯檢查表，不是原文引述。有用的技能仍可能要求超過任務所需的存取權限。

## Gate 3: measure triggers and task outcomes · 關卡三：實測觸發與任務結果

Measurement answers two separate questions: whether the skill triggers at the right time, and whether it improves the task result. Report them separately.

實測要回答兩個分開的問題：技能是否在適當時機觸發，以及它是否改善任務結果。兩者分開回報。

### Trigger tests: make them two-sided · 觸發測試：正反例

The `description` tells the agent what a skill does and when to use it ([Skills 101](skills-101.md)). The current [`skill-creator`](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md) recommends 20 realistic trigger queries, with 8–10 should-trigger and 8–10 should-not-trigger cases. It specifically asks for near-misses: requests that share keywords with the skill but actually need something else. Its automated [optimization loop](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/scripts/run_loop.py) splits the queries into 60% train and 40% held-out test, but chooses the best description by the test score, so that score also takes part in selection. Keep a separate, untouched set for a final independent check.

`description` 用來告訴代理技能的功能與使用時機（見[技能與外掛入門](skills-101.md)）。目前版 [`skill-creator`](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md)建議準備 20 個貼近真實用法的觸發請求，其中應觸發與不應觸發各 8–10 個。它特別要求納入「近似但不該觸發」的案例：雖然共用關鍵字，實際需求卻不同。它的自動[最佳化迴圈](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/scripts/run_loop.py)把請求切成 60% 訓練與 40% 保留測試，但依測試分數挑選最佳描述，所以這個分數也參與了挑選。要獨立報告結果，請另留一組完全沒有碰過的測試資料。

For a fictional `invoice-csv` skill whose only job is exporting local invoice rows, an editorial starter set could be:

以一個只負責匯出本機發票列的虛構 `invoice-csv` 技能為例，本站設計的起始案例可以是：

| Query · 請求 | Expected · 預期 | Why it is useful · 測試價值 |
| --- | --- | --- |
| “Export `2026-11` from `invoices.csv`; keep the columns in their current order.” 「從 `invoices.csv` 匯出 `2026-11`，欄位維持目前順序。」 | Trigger · 應觸發 | Direct match with concrete file and month. 明確符合用途，提供檔案與月份。 |
| “Give me only the refunded invoice rows as a CSV file.” 「只把退款發票列整理成 CSV 檔。」 | Trigger · 應觸發 | Same intent without naming the skill. 沒有點名技能，但需求相同。 |
| “Read `invoices.csv` and explain why refunds reduced revenue.” 「讀取 `invoices.csv`，解釋退款為何降低營收。」 | Do not trigger · 不應觸發 | Shares the file and refund terms, but asks for analysis rather than export. 共用檔案與退款用語，但要求分析而非匯出。 |
| “Turn `invoices.csv` into a monthly revenue chart.” 「把 `invoices.csv` 做成每月營收圖。」 | Do not trigger · 不應觸發 | A nearby spreadsheet task that needs visualization. 相近的試算表任務，但需要的是視覺化。 |

Report missed triggers and false triggers separately, with trials and observed trigger counts. Keep a separate untouched set outside the editing loop for an independent final check. A single combined “accuracy” number can hide a description that triggers on everything.

漏觸發與誤觸發要分開回報，附上試驗次數與實際觸發次數。另留一組完全沒有進到調整流程的測試資料，作為最後獨立查核。單一綜合「準確率」可能掩蓋一個什麼都觸發的描述。

### Task benchmarks: compare outcomes, not claims · 任務基準：比較結果，不看自述

In the pinned subagent-based workflow, the current `skill-creator` starts with two or three realistic prompts. It pairs each with-skill run with a baseline: no skill for a new skill, or a saved old version for a revision. It then grades separate assertions and records time and token use. Its [schema](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/references/schemas.md) requires evidence for each graded expectation; its [analysis guide](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/agents/analyzer.md) asks whether checks pass in both configurations, fail in both, discriminate between them or vary across runs. The same pinned `SKILL.md` also has a Claude.ai-specific path: without subagents it skips baseline runs and quantitative benchmarking, so treat that route as a lighter sanity check.

在此固定版本使用子代理的流程中，目前版 `skill-creator` 從兩三個貼近真實的提示開始，每個啟用技能的執行都配上基準：新技能以無技能為基準，改版則以保存的舊版為基準。接著逐項評定斷言，記錄時間與 token 用量。它的[資料結構](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/references/schemas.md)要求每項評定都附證據；[分析指引](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/agents/analyzer.md)則要求辨認兩組都通過、兩組都失敗、能區分兩組，或跨次結果不穩定的檢查。同一固定版本的 `SKILL.md` 另有 Claude.ai 專用流程：沒有子代理時會略過基準執行與量化基準測試，只宜視為較輕量的初步檢查。

1. **Match the runs · 配對條件**　Keep the prompt, input files, agent, model version and settings fixed. Start each trial from a clean environment so files or history from an earlier trial cannot help it. 固定提示、輸入檔、代理、模型版本與設定。每次試驗都從乾淨環境開始，避免前次檔案或歷史帶來優勢。
2. **Grade the outcome · 評定結果**　Use deterministic checks for exact outputs and human judgment for subjective quality. Give each check its own evidence field. 精確輸出用確定性檢查，主觀品質由人判斷。每個檢查都有獨立證據欄。
3. **Repeat · 重複試驗**　Agent outputs vary. Record passes and trials rather than turning one successful run into a general claim. 代理輸出會變動。記錄通過次數與總次數，不要把一次成功擴大成一般結論。
4. **Read the transcript · 閱讀完整紀錄**　The final response can claim success while the actual file or environment says otherwise. Check the real outcome and whether the grader rejected a valid alternative. 最後回答可能宣稱成功，實際檔案或環境卻不是如此。請核對真正結果，也檢查評分者是否錯判了有效的替代做法。
5. **Inspect the trade-offs · 檢查取捨**　Look for non-discriminating checks, high variance, extra time and extra tokens. A higher pass rate is not the only measurement. 找出無法區分兩組的檢查、高度變異、額外時間與 token。通過率不是唯一指標。

These practices also follow Anthropic’s [agent evaluation guide](https://www.anthropic.com/research/demystifying-evals-for-ai-agents): use isolated trials, balanced tasks, suitable graders, actual outcomes and transcript review. It recommends checking what the agent produced rather than requiring one exact tool-call path.

這些做法也符合 Anthropic 的[代理評估指南](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)：使用隔離試驗、平衡的正反任務、合適的評分方式，並核對實際結果與完整紀錄。指南建議檢查代理產出，而不是強迫它走唯一的工具呼叫路徑。

## Try it: review before running · 動手做：先審查，不要先跑

### Part A: a static review · A 部分：靜態審查

**Input · 輸入**　A fictional package describes itself as a local CSV exporter. Its invented revision identifier is `invoice-csv@4f2c9a1d0e7b3c5d6e8f1a2b3c4d5e6f7a8b9c0d`; a real review needs the actual full commit or content hash. This is a review fixture, not a real skill to install. In it, `references/live.md` tells the agent to fetch and follow instructions from an external document. 一個虛構套件自稱是本機 CSV 匯出工具，本練習指定的虛構版本識別碼是 `invoice-csv@4f2c9a1d0e7b3c5d6e8f1a2b3c4d5e6f7a8b9c0d`；真實審查需要實際的完整提交或內容雜湊。這只是審查練習素材，不是要安裝的真實技能。其中 `references/live.md` 要求代理下載並遵循外部文件中的指示。

```text
invoice-csv/
├── SKILL.md             # describes local CSV export
├── scripts/export.py    # reads a local file and writes CSV
└── references/live.md   # says to fetch and follow https://example.invalid/workflow.md
```

**Action · 動作**　Do not fetch the URL or run the script. Record the package purpose, every file, the external reference and the revision being reviewed (the fictional identifier above). Compare the external instruction with the stated local-only purpose. 不要抓取 URL，也不要執行腳本。記錄套件用途、每個檔案、外部引用與受審查的版本（上述虛構識別碼），並比較外部指示與宣稱的純本機用途。

**Observable outcome · 可觀察的結果**　The review should stop at the unexplained live instruction. A repository pin alone does not establish what that URL will contain later. Choose one: remove the dependency, or copy the reviewed exact content into the package and pin the resulting new package version. If the skill must still fetch the page, allowlist the trusted host and check that each response matches the reviewed copy. Record which path was chosen; do not invent a safety score. 審查應停在這個無法解釋的即時外部指示。只固定專案版本，不能確定該 URL 日後會提供什麼。請二選一：移除外部依賴，或把審查過的確切內容複製進套件，再固定新套件版本。若技能仍必須抓取該頁面，請把信任主機列入允許清單，並確認每次收到的回應都與審查過的副本相符。記錄選了哪條路，不要編造安全分數。

### Part B: a matched benchmark · B 部分：配對基準測試

Use a separate, reviewed local-only version of the fictional skill. Reuse the request, the three fictional invoices and the five output criteria in [Acceptance criteria first](acceptance-first.md). Give both configurations the same request — “Add a command that prints one month of invoices as CSV to standard output.” — and the same input. Do not show the five criteria to either run; they are the grading rubric. Run three matched pairs, with and without the skill, in clean copies of the same scratch project. Save actual CSV output and exit codes for `2026-11` and `2026-10`, the full diff, and the transcript. Record time and tokens only if the harness actually reports them.

改用另一個已審查、只在本機運作的虛構技能版本。沿用[驗收標準先行](acceptance-first.md)的需求、三筆虛構發票與五條輸出標準。兩組都只拿到同一個需求「加一個指令，把指定月份的發票以 CSV 格式印到標準輸出。」與同一份輸入；五條標準不給任何一組，只當評分依據。在同一份練習專案的乾淨副本中，做三組啟用與未啟用技能的配對試驗。保存 `2026-11`、`2026-10` 的實際 CSV 與結束代碼、完整差異和對話紀錄。只有執行工具確實回報時，才記錄時間與 token。

| Check · 檢查 | With skill · 啟用技能 | Baseline · 未啟用 | Evidence · 證據 |
| --- | --- | --- | --- |
| 1 Header order · 欄名順序 | __ / 3 | __ / 3 | Link each result to saved output · 每筆結果連回保存的輸出 |
| 2 Refund kept · 保留退款發票 | __ / 3 | __ / 3 | |
| 3 Amount format · 金額格式 | __ / 3 | __ / 3 | |
| 4 Empty month · 空月份 | __ / 3 | __ / 3 | |
| 5 Files changed · 修改範圍 | __ / 3 | __ / 3 | |

Leave the cells blank until real runs produce evidence. If both configurations pass a check every time, it does not demonstrate that the skill added value on that check. If results differ across trials, report the counts and inspect the transcripts rather than choosing the most favorable run.

在真實執行產生證據前，格子保持空白。如果兩組每次都通過某項檢查，該項就不能證明技能帶來價值。若各次結果不同，請回報次數並閱讀完整紀錄，不要只挑最好看的一次。

## Sources · 來源

- **Agent Skills security and runtime model · 安全與執行模型** · [Anthropic Agent Skills overview, security considerations](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#security-considerations), read 15 December 2026. 2026 年 12 月 15 日查閱。
- **OWASP** · [AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html), especially [Third-Party Agent Skills](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html#10-third-party-agent-skills), read 15 December 2026. 2026 年 12 月 15 日查閱。
- **Anthropic’s `skill-creator` · Anthropic 的技能建立工具** · anthropics/skills at [`c82f95b`](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0) · [SKILL.md](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/SKILL.md) · [evaluation schemas · 評估資料結構](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/references/schemas.md) · [optimization loop · 最佳化迴圈](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/scripts/run_loop.py) · [analyzer guide · 分析指引](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/skill-creator/agents/analyzer.md). The repository’s [README disclaimer](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/README.md) also says to test skills thoroughly in your own environment before critical use. 專案 [README 聲明](https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/README.md)也要求用於重要任務前，在自己的環境充分測試。
- **Agent evaluation · 代理評估** · [Anthropic, “Demystifying evals for AI agents”, 9 January 2026](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).
- Related · 延伸閱讀：[Skill Creator attribution case study · 署名案例](skill-creator.md) · [Which workflow fits · 如何挑工作流程](workflows.md) · [Sources · 來源紀錄](../../raw/README.md)

[Suggest a correction · 提出更正](../../CONTRIBUTING.md)
