# Wiki log · 更新日誌

[Wiki](wiki/index.md) · [Sources · 來源](raw/README.md) · [Coverage · 收錄統計](wiki/coverage.md)

## 2026-12-13 · Initial import / 首次匯入

- Combined the December 11 [skill](wiki/rankings/skills.md) and [plugin](wiki/rankings/plugins.md) snapshots by GitHub project. Preserved individual skill paths and the original plugin IDs.<br>
  依 GitHub 專案合併 12 月 11 日的技能榜與外掛榜，保留個別技能路徑及外掛 ID。
- Compiled [people](wiki/people/README.md), [agents](wiki/agents/README.md) and separate name indexes for unresolved credits. Added 24 [first-person accounts](wiki/field-notes.md) and 63 [practice scenarios](wiki/examples.md).<br>
  建立人物與代理索引。未確認個人署名時依技能、外掛名稱分列。收錄 24 則作者自述和 63 則實作練習。
- Compared three ways to handle an export request and three ways to retain context in [workflows](wiki/topics/workflows.md). Documented [attribution decisions](wiki/topics/attribution.md).<br>
  比較匯出需求的三個工作步驟與三種保留前後文的方式，記錄署名判斷原則。

## 2026-12-13 · Skill Creator case study / 署名與評估練習

- Added a [source comparison](wiki/topics/skill-creator.md) and a receipt exercise. Kept the existing project credits and ranking snapshots unchanged.<br>
  比對文章署名、市集負責人與技能定義，加入虛構收據的對照練習。沿用原有專案署名和榜單快照。

## 2026-12-13 · Creator articles / 創作者介紹與比較

- Published [483 bilingual articles](wiki/topics/creators.md), one for each public name. Each pairs two projects with a Mermaid diagram, exercises and sources. The [context and memory comparison](wiki/people/mert-koseoglu/comparison.md) shows how a task guides the choice.<br>
  依公開署名建立 [483 篇雙語文章](wiki/topics/creators.md)，每篇比較兩項作品，附 Mermaid 圖解、對照練習及出處。可從[對話脈絡與跨工作階段記憶](wiki/people/mert-koseoglu/comparison.md)看如何依任務選擇工具。
- Added checks for article coverage and bilingual task labels. Updated the description of `Pluviobyte/rnskill` to cover video production and software handoffs.<br>
  新增人物文章完整性和雙語任務標籤檢查。補充 `Pluviobyte/rnskill` 在影片製作與軟體開發的交接用途。

## 2026-12-13 · Maintenance prompts / 維護提示詞

- Added [copyable prompts](prompts/maintain.md) for refreshing both rankings, auditing sources, editing a single profile and submitting changes for review.<br>
  新增[可直接複製的提示詞](prompts/maintain.zh-TW.md)，支援雙榜更新、唯讀查核、單一人物更新與開 PR 送審。

## 2026-12-14 · Acceptance criteria first / 驗收標準先行

- Answered [reader feedback #1](https://github.com/tboydar/ai-agent-practitioners/issues/1) with a [topic page](wiki/topics/acceptance-first.md). It compares Matt Pocock’s `grill-me`, `to-spec` and `tdd` with the Superpowers planning and verification skills at pinned revisions. It adds two Mermaid diagrams and an exercise that runs the same request with and without written criteria. Linked it from both READMEs and the wiki index.<br>
  回應[讀者回饋 #1](https://github.com/tboydar/ai-agent-practitioners/issues/1)，新增[主題頁](wiki/topics/acceptance-first.md)，依固定版本比對 Matt Pocock 的 `grill-me`、`to-spec`、`tdd` 與 Superpowers 的規劃及驗收技能。附兩張 Mermaid 圖和對照練習，比較同一需求在有無書面驗收標準時的結果，並從兩份 README 和 Wiki 索引連入。

## 2026-12-14 · Learning pages and diagrams / 入門頁與圖解

- Added [Skills and plugins 101](wiki/topics/skills-101.md). It covers the Agent Skills specification at a pinned revision, progressive loading, products whose own documentation adopts the format, and how Claude Code plugins and marketplaces package skills. Added [How this wiki works](wiki/topics/how-this-wiki-works.md), which maps Karpathy’s LLM Wiki layers and operations to this repository and explains how both source rankings are ordered.<br>
  新增[技能與外掛入門](wiki/topics/skills-101.md)，依固定版本說明 Agent Skills 規格、分層載入、在自家文件採用此格式的產品，以及 Claude Code 外掛和市集如何打包技能。新增[本站如何運作](wiki/topics/how-this-wiki-works.md)，把 Karpathy LLM Wiki 的層次與操作對應到本專案，並說明兩個來源榜單的排序方式。
- Added Mermaid diagrams with bilingual captions to [attribution](wiki/topics/attribution.md), [workflows](wiki/topics/workflows.md) and [skill-creator](wiki/topics/skill-creator.md).<br>
  為[署名原則](wiki/topics/attribution.md)、[工作流程](wiki/topics/workflows.md)和 [skill-creator 案例](wiki/topics/skill-creator.md)加上 Mermaid 圖解與雙語圖說。
- `--check` now reads the Markdown list from Git, so ignored local notes such as `todo_*.md` no longer fail the reachability check. Links to Markdown must point to a checked page.<br>
  `--check` 改從 Git 取得 Markdown 清單，`todo_*.md` 這類被忽略的本機筆記不再造成可達性檢查失敗；連到 Markdown 的連結必須指向受檢查的頁面。

## 2026-12-15 · Skill review and evaluation / 技能審查與評估

- Added [Audit and evaluate a skill](wiki/topics/skill-review.md), linking it from the wiki index. The page separates content review, least privilege, two-sided trigger tests and matched task benchmarks. It includes a Mermaid flow, a static review of a fictional package with a live external instruction, and a blank scorecard that must be filled from real runs.<br>
  新增[審查並評估技能](wiki/topics/skill-review.md)並從 Wiki 索引連入。內容分開處理內容審查、最小權限、正反觸發測試與配對任務基準，附 Mermaid 流程、含即時外部指示的虛構套件靜態審查，以及必須依真實執行填寫的空白評分表。
- Consulted Anthropic’s Agent Skills security documentation and agent evaluation guide, OWASP’s AI Agent Security Cheat Sheet, and `skill-creator` plus its evaluation schemas at the existing pinned revision `c82f95b`. No ranking snapshots or catalog credits changed. The exercises are editorial and record no benchmark results.<br>
  查閱 Anthropic 的 Agent Skills 安全文件與代理評估指南、OWASP AI Agent Security Cheat Sheet，以及沿用固定版本 `c82f95b` 的 `skill-creator` 和評估資料結構。未更動榜單快照或目錄署名；練習由編輯設計，沒有填入基準測試結果。

## 2026-12-18 · Distilled person skills / 人物蒸餾技能

- Added [Distilled person skills](wiki/topics/persona-skills.md), linking it from the wiki index. It lists Nuwa’s 14 person examples and one topic example with pinned repositories and skill names, describes the five-step pipeline and stated limits, and records the author-reported fidelity scores alongside the two validation records that say no 100-point total was computed. Related catalog projects are linked; no ranking snapshots, catalog entries or credits changed.<br>
  新增[人物蒸餾技能](wiki/topics/persona-skills.md)並從 Wiki 索引連入。內容以固定版本列出女媧的 14 個人物範例與 1 個主題範例的專案與技能名稱，說明五步流程與自述限制，並記錄作者回報的保真度分數，同時註明其中兩份驗證紀錄表示沒有計算 100 分制總分。頁內連到目錄中相關專案；未更動榜單快照、目錄條目或署名。

## 2026-12-27 · Attribution audit and schema rules / 署名查核與規格

- Corrected attribution evidence. [KAOPU-XiaoPu](wiki/people/kaopu-xiaopu/README.md) lost the broken profile link while keeping the README and LICENSE credit; [Yuxiang Lin](wiki/people/yuxiang-lin/README.md) now cites his pinned profile README and records maintenance under KnowifyLab; [fjm2u](wiki/people/fjm2u/README.md) discloses that MCP Router is archived; and the [source register](raw/README.md) records the missing `readme.md` path for `paul-nameless/tg` at the same pinned revision.<br>
  更正署名證據。[KAOPU-XiaoPu](wiki/people/kaopu-xiaopu/README.md) 移除失效的個人連結，保留 README 與 LICENSE 的署名；[Yuxiang Lin](wiki/people/yuxiang-lin/README.md) 改引固定版本的個人檔案 README，並記錄專案現由 KnowifyLab 維護；[fjm2u](wiki/people/fjm2u/README.md) 說明 MCP Router 已封存；[來源紀錄](raw/README.md) 補記 `paul-nameless/tg` 漏列的 `readme.md`，版本不變。
- Published bilingual [naming and byline rules](wiki/topics/attribution.md) covering original spelling, half-width alias parentheses, em dash titles and later short references. Updated `Gimi (米未可)` and the generated titles; audited four similar-name pairs and kept them separate because public evidence did not connect their accounts.<br>
  新增雙語[姓名與署名規則](wiki/topics/attribution.md)，涵蓋保留原署名、半形別名括號、破折號標題與後文簡稱。更新 `Gimi (米未可)` 及產生頁標題；查核四組名稱相近的人物，因公開證據無法連結帳號而維持分列。
- Documented four entry fields and added compiler checks: key whitelists for entries and portraits, source-file validation against pinned paths, archived-project disclosure, and Mermaid label escaping that accepts `" # & < >` while still rejecting backticks and backslashes. Normalized link output and line endings for consistent Windows and Linux checks.<br>
  補齊四個條目欄位的規格並新增編譯器檢查：條目與人物資料的鍵名白名單、`source_file` 必須在固定版本檔案清單、封存代表作必須說明狀態，以及 Mermaid 標籤轉義（接受 `" # & < >`，仍拒絕反引號與反斜線）。同時統一連結與換行輸出，讓 Windows 與 Linux 檢查一致。
- Added licensing: original wiki prose and editorial content under [CC BY 4.0](LICENSE), maintenance code under the [MIT License](LICENSE-CODE), and third-party material carved out in [NOTICE](NOTICE).<br>
  新增授權：原創 Wiki 文字與編輯內容採 [CC BY 4.0](LICENSE)，維護程式碼採 [MIT](LICENSE-CODE)，第三方內容的權利範圍另列於 [NOTICE](NOTICE)。
