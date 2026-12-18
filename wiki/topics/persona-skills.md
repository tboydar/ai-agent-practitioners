# Distilled person skills · 人物蒸餾技能

[Wiki](../index.md) / [Skills and plugins 101 · 技能與外掛入門](skills-101.md) · [Attribution · 署名原則](attribution.md) · [Audit and evaluate a skill · 審查並評估技能](skill-review.md)

Some skills aim to capture how a public figure thinks instead of completing a single task. [花叔](../people/花叔/README.md)’s [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill/tree/f6bd92f972c79cf40b967551170be16c8b2b0e51) (Skill #34) takes a name, researches the person’s public record and writes a runnable `SKILL.md`. The same README lists 14 people and one topic it has distilled, and 13 of the people have standalone repositories. This page lists them at pinned revisions, summarises the pipeline and its stated limits, and links related projects in the catalog. It is an editorial summary of the sources below, read on 18 December 2026.

有些技能不是要完成單一任務，而是想捕捉一位公開人物怎麼思考。[花叔](../people/花叔/README.md)的 [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill/tree/f6bd92f972c79cf40b967551170be16c8b2b0e51)（Skill #34）輸入一個名字，調研此人的公開紀錄，再寫出可執行的 `SKILL.md`。同一份 README 列出它已蒸餾的 14 位人物與 1 個主題，其中 13 位人物有獨立專案。本頁以固定版本列出這些專案，整理流程與自述限制，並連到目錄中相關的專案。本頁是本站依下列來源整理的內容，來源查閱日為 2026 年 12 月 18 日。

## The family at a glance · 一覽

The table follows the README’s “Distilled people” section; each repository link points to the commit read on 18 December 2026.

下表依 README 的「已蒸餾人物」整理；各專案連結指向 2026 年 12 月 18 日查閱的提交。

| Person or topic · 人物或主題 | Focus · 重點 | Skill name · 技能名稱 | Repository · 專案 |
| --- | --- | --- | --- |
| Paul Graham | Startups, writing, product, life philosophy · 創業、寫作、產品、人生哲學 | `paul-graham-perspective` | [paul-graham-skill](https://github.com/alchaincyf/paul-graham-skill/tree/a47e900089c6c8428aed7371d8dd29ea5618e7d2) |
| Zhang Yiming · 張一鳴 | Product, organisation, globalisation, talent · 產品、組織、全球化、人才 | `zhang-yiming-perspective` | [zhang-yiming-skill](https://github.com/alchaincyf/zhang-yiming-skill/tree/ed3b9777f92e3b2c911af390024f247433cb1e4c) |
| Andrej Karpathy | AI, engineering, education, open source · AI、工程、教育、開源 | `andrej-karpathy-perspective` | [karpathy-skill](https://github.com/alchaincyf/karpathy-skill/tree/18a0c5b334c1e1c77bc3f6f3322c64ef0e3b3ae4) |
| Ilya Sutskever | AI safety, scaling, research taste · AI 安全、scaling、研究品味 | `ilya-sutskever-perspective` | [ilya-sutskever-skill](https://github.com/alchaincyf/ilya-sutskever-skill/tree/e8b0210dafe3621e0f83307d4a675cbd8a46b7ec) |
| MrBeast | Content creation, YouTube method · 內容創作、YouTube 方法論 | `mrbeast-perspective` | [mrbeast-skill](https://github.com/alchaincyf/mrbeast-skill/tree/e9952ac4e476e2583ca216ac0a313880076309af) |
| Donald Trump · 特朗普 | Negotiation, power, communication, predicting behaviour · 談判、權力、傳播、行為預判 | `trump-perspective` | [trump-skill](https://github.com/alchaincyf/trump-skill/tree/8c489b253efbc1ddab67e919820d855b477dd76f) |
| Steve Jobs · 喬布斯 | Product, design, strategy · 產品、設計、戰略 | `steve-jobs-perspective` | [steve-jobs-skill](https://github.com/alchaincyf/steve-jobs-skill/tree/903e5d961df639a8deeab45a0a565ee80dedefdd) |
| Elon Musk · 馬斯克 | Engineering, cost, first principles · 工程、成本、第一性原理 | `elon-musk-perspective` | [elon-musk-skill](https://github.com/alchaincyf/elon-musk-skill/tree/59aaf958dbd9ea0bdfb65d04133239af9d5ea78a) |
| Charlie Munger · 芒格 | Investing, multidisciplinary thinking, inversion · 投資、多元思維、逆向思考 | `munger-perspective` | [munger-skill](https://github.com/alchaincyf/munger-skill/tree/c2b7b9c590498aa7e22aba10a137319ed1e319db) |
| Richard Feynman · 費曼 | Learning, teaching, scientific thinking · 學習、教學、科學思維 | `feynman-perspective` | [feynman-skill](https://github.com/alchaincyf/feynman-skill/tree/7e88fc461db85a794b87cfa117ec94dc37683e37) |
| Naval Ravikant · 納瓦爾 | Wealth, leverage, life philosophy · 財富、槓桿、人生哲學 | `naval-perspective` | [naval-skill](https://github.com/alchaincyf/naval-skill/tree/a139473009f305b1b1f75de4c9401a2191902020) |
| Nassim Nicholas Taleb · 塔勒布 | Risk, antifragility, uncertainty · 風險、反脆弱、不確定性 | `taleb-perspective` | [taleb-skill](https://github.com/alchaincyf/taleb-skill/tree/6045c4d8ad1ea3a6e4b0872421c755c36782d1c8) |
| Zhang Xuefeng · 張雪峰 | Education choices, career planning, social mobility · 教育選擇、職業規劃、階層流動 | `zhangxuefeng-perspective` | [zhangxuefeng-skill](https://github.com/alchaincyf/zhangxuefeng-skill/tree/38bbd944e2ecbd7ec0232a7448fcb27ab4710da0) |
| Justin Sun · 孫宇晨 | Marketing, attention economy, narrative manipulation · 行銷、注意力經濟、敘事操控 | `sun-yuchen-perspective` | [examples/sun-yuchen-perspective](https://github.com/alchaincyf/nuwa-skill/tree/f6bd92f972c79cf40b967551170be16c8b2b0e51/examples/sun-yuchen-perspective) (in the main repository · 位於主專案) |
| X mentor · X 導師 (topic skill · 主題技能) | X/Twitter operations, full stack · X／Twitter 營運全端 | `x-mastery-mentor` | [x-mentor-skill](https://github.com/alchaincyf/x-mentor-skill/tree/853f6745ed726df6c7703d938df591e4acabc954) |

The README gives different counts in different places. Its “Distilled people” table lists 14 people and one topic; the page summary says “13 person skills + 1 topic skill”, and the repository-structure tree lists 13 example directories. At the pinned revision, `examples/` actually contains 14 person directories and one topic directory, and 13 of the 14 people have standalone repositories; 孫宇晨 appears only under `examples/`. Each standalone repository’s `SKILL.md` carries the same skill name as its example in the main repository.

README 對數量有不同說法。「已蒸餾人物」表格列出 14 位人物與 1 個主題；同頁摘要寫「13 person skills + 1 topic skill」，目錄結構也寫「13個人物 + 1個主題」並只列出 13 個目錄。固定版本的 `examples/` 實際有 14 個人物目錄與 1 個主題目錄，14 位人物中有 13 位另有獨立專案；孫宇晨只放在 `examples/`。各獨立專案的 `SKILL.md` 技能名稱與主專案範例相同。

## How Nuwa makes a person skill · 女媧怎麼做人物技能

Nuwa’s `SKILL.md` description offers two entry points: a clear name goes straight to distillation, and a vague need goes through diagnosis and recommendation first. The README describes five steps:

女媧的 `SKILL.md` 說明提供兩種入口：明確的人名直接蒸餾，模糊需求先經過診斷與推薦。README 接著把流程分成五步：

1. **Write a prior snapshot · 先寫先驗快照**　Before research, the skill writes down what the model already knows without looking anything up. Later research looks for what overturns, deepens or adds to it; content the model already knows gets little space. 調研前先寫下模型不查資料就知道的內容。之後的調研只找推翻它、比它深或它沒有的材料；模型本來就答得出的內容不占篇幅。
2. **Collect and seal · 採集與封存**　Books, podcasts and interviews, social media, critics’ perspectives, decision records and a life timeline are archived separately. A set of real decisions and complete answers is sealed and withheld from the extraction step until the end, when it serves as test questions. 著作、播客與訪談、社群媒體、批評者視角、決策紀錄與人生時間線分開存檔。另封存一批本人真實做過的決策與完整回答，提煉階段不給看，留到最後當考題。
3. **Extract · 提煉**　The skill extracts 5–8 moves (what the person does when facing a class of problem), 3–7 mental models, decision heuristics, sourced case cards, at least two common misconceptions, voice, tensions and boundaries. A mental model must pass three checks: it appears in two or more domains, can predict a stance on a new question, and is not something every smart person would think. 它提煉 5–8 個招式（遇到某類問題時他具體怎麼做）、3–7 個心智模型、決策啟發式、附出處的案例卡、至少兩條常見誤讀、聲音、張力與邊界。心智模型要通過三重驗證：跨兩個以上領域出現、能推斷對新問題的立場，而且不是所有聰明人都會這麼想。
4. **Form the files · 成形**　The output has three layers: a `SKILL.md` of up to 350 lines, `references/casebook.md` for case cards and `references/voice.md` for quotations, loaded as needed. The skill carries seven runtime rules, such as “missing from the material does not mean he never said it” and keeping quotations separate from inference. 產物分三層：350 行以內的 `SKILL.md`、按需讀取的案例庫 `references/casebook.md` 與原話庫 `references/voice.md`。技能附七條運行紀律，例如「材料裡沒有，不等於他沒說過」與「原話和推演分開說」。
5. **Validate · 驗證**　Independent agents answer the same task questions with and without the skill; reviewers do not know which answer used it, and sealed and boundary questions are added. Results go into `FIDELITY.md` even when the skill loses. 獨立代理用同一組任務題，分別帶技能與不帶技能作答；評審不知道哪份用了技能，另外加上封存題與邊界題。即使結果不佳也如實寫進 `FIDELITY.md`。

```mermaid
flowchart TD
    X["Vague need: diagnose and recommend<br/>模糊需求：先診斷並推薦人選"] --> N["A clear person name<br/>明確的人名"]
    N --> P["1 Write a prior snapshot<br/>先寫先驗快照"]
    P --> C["2 Collect and seal sources<br/>採集並封存來源"]
    C --> E["3 Extract models, moves, voice and boundaries<br/>提煉模型、招式、聲音與邊界"]
    E --> F["4 Form SKILL.md, casebook and voice files<br/>成形：SKILL.md、案例庫與原話庫"]
    F --> V["5 Validate with independent agents<br/>獨立代理盲測"]
    V --> O["Person skill and FIDELITY.md<br/>人物技能與 FIDELITY.md"]
```

**Figure · 圖**　A vague need is diagnosed into a person first. Each step then feeds the next; the prior snapshot is written first so that research and writing target what the model does not already know. 模糊需求會先診斷出人物。之後每一步接續下一步；先寫下既有認識，讓調研與寫作集中在模型原本不知道的部分。

Topic skills take a different path at extraction and output. The pinned [special-cases.md](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/references/special-cases.md) says a topic skill finds three to five core figures or schools first, extracts their consensus and disagreements, replaces a person’s voice with a neutral domain glossary, drops the first-person “who am I” section, and uses the field’s recognised classic cases for validation.

主題技能在提煉與產出階段走不同的路。固定版本的 [special-cases.md](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/references/special-cases.md) 說，主題技能先找出主題的 3–5 個核心人物或流派，提煉各流派的共識與分歧；聲音改成中性、專業的領域術語表，不說第一人稱，驗證則用領域裡公認的經典案例。

## Stated limits and reported scores · 自述限制與作者回報分數

The README says every generated skill states what it cannot do: intuition cannot be distilled, a framework can be extracted but inspiration cannot; the snapshot stops at the research date; and public expression is not the same as private belief. It concludes that a skill which does not tell you its limits is not worth trusting.

README 說每個產出的技能都會標明做不到什麼：直覺無法蒸餾，框架能提取但靈感不能；只捕捉到調研時間為止的快照；公開表達不等於真實想法。它並說，不告訴你局限在哪的技能不值得信任。

The README reports that all 15 official skills passed an independent two-agent blind test and received grade A (85 or above), with scores from 89 to 97. The rubric in `references/fidelity-scorecard.md` has five dimensions worth 100 points in total: stance consistency (30), style recognisability (20), boundary honesty (20), source transparency (15) and structural completeness (15). It requires separate answering and scoring agents. It also reports a separate “increment” outside the 100-point total: the with-skill score minus a bare answer’s score on the same stance questions, both scored against independent evidence. These are the author’s reported results; this wiki has not rerun the tests or the scoring.

README 宣稱 15 個官方技能都通過獨立雙代理盲測，全部為 A 級（85 分以上），分數介於 89 到 97。`references/fidelity-scorecard.md` 的評分規準共五個維度、總分 100：立場一致性 30、風格辨識度 20、邊緣誠實度 20、來源透明度 15、結構完整度 15。它要求答題與評分由獨立代理擔任，另列不計入總分的「增量」：同一組立場題上，帶技能得分減去裸答得分，兩者都對照獨立證據評分。以上是作者公布的結果；本站沒有重跑測試或重新評分。

Not every scorecard at the pinned revision contains a total. The Steve Jobs and Munger examples carry a validation record dated 9 November 2026 and say they did not compute the 100-point total, while the README still lists 97 and 96 for them. Both accounts are kept here. The README also says the full scorecards are in each skill directory’s `FIDELITY.md`; at the pinned revision, all 15 example directories in the main repository contain one, while among the standalone repositories only `steve-jobs-skill` and `munger-skill` do.

固定版本並非每份評分卡都有總分。喬布斯與芒格的範例改附 2026 年 11 月 9 日的驗證紀錄，並說沒有依評分卡出 100 分制總分，但 README 仍列出他們的 97 分與 96 分。本頁保留兩種說法。README 也說完整評分卡在各技能目錄的 `FIDELITY.md`；就固定版本而言，主專案 15 個範例目錄都有，而獨立專案中只有 `steve-jobs-skill` 與 `munger-skill` 有。

## Related projects in this catalog · 本站目錄中的相關專案

Other projects in the catalog also turn a person or a source into reusable knowledge:

本站目錄還有其他把人物或來源整理成可重用知識的專案：

- [titanwings/distilly](../people/tianyi-zhou/README.md) (Plugin ID `colleague-skill`): its README says it distils a person’s experience, judgment, voice and ways of working into a reusable Person Profile for AI agents, and notes that it was formerly Colleague Skill. The Nuwa README names Colleague Skill as the project that showed distilling a person was feasible. 它的 README 說可把一個人的經驗、判斷、聲音與工作方式蒸餾成供 AI 代理使用的 Person Profile，並註明原名 Colleague Skill。女媧的 README 也提到 Colleague Skill 證明蒸餾人是可行的。
- [leezythu/maoxuan-skill](../people/zhenyu-li/README.md): 毛选.skill builds a perspective skill from Mao Zedong’s published essays; its README reports 7 mental models and 10 decision heuristics. 毛选.skill 依毛澤東公開發表的文章建立視角技能；其 README 稱有 7 個心智模型、10 條決策啟發式。
- [hotcoffeeshake/tong-jincheng-skill](../people/鹿子野/README.md): 童锦程.skill is a perspective skill for dating and conversation advice. 童锦程.skill 是以童錦程為對象的戀愛與對話建議視角技能。
- [virgiliojr94/book-to-skill](../people/virgilio-junior/README.md): turns a technical book or a folder of documents into an agent skill — a related way to distil a source rather than a person. 把技術書或文件夾轉成代理技能，是蒸餾來源而非人物的相近做法。

## Try it · 動手做

**Input · 輸入**　The [`munger-perspective`](https://github.com/alchaincyf/munger-skill/tree/c2b7b9c590498aa7e22aba10a137319ed1e319db) skill (or its example in the main repository) as the worked example; the saved validation answers in step 4 belong to it. Do not install or run it during the static steps. 以 `munger-perspective` 技能（或主專案的同名範例）作為範例；第 4 步讀取的保存驗證答卷屬於它。靜態步驟期間不要安裝或執行它。

**Action · 動作**

1. **Pin the revision · 固定版本**　Record the repository, path, full commit and license. If you use a standalone repository, note whether it includes `FIDELITY.md`. 記錄專案、路徑、完整提交與授權。若使用獨立專案，記下是否附有 `FIDELITY.md`。
2. **Static review · 靜態審查**　Read `SKILL.md` and list what it asks the agent to read, fetch or run. Use the checklist in [Audit and evaluate a skill](skill-review.md). 讀 `SKILL.md`，列出它要求代理讀取、下載或執行的東西，並使用[審查並評估技能](skill-review.md)的檢查表。
3. **Trigger-test design · 觸發測試設計**　From the `description`, write two should-trigger and two should-not-trigger queries, including one near-miss, and state your expected result for each. This designs the test; running it needs a separate reviewed copy. 依 `description` 寫兩個應觸發、兩個不應觸發的請求，其中一個是近似案例，並為每個請求寫下預期結果。這一步只設計測試；要實際執行需另備審查過的副本。
4. **Saved comparison · 讀取已保存的對照**　Read `examples/munger-perspective/FIDELITY.md` and the validation answers it points to in `examples/munger-perspective/references/research/validation-20261109/` — `questions.txt`, `raw-new.md`, `raw-bare.md` and `grade-task.md`. The record says the skill changed after testing and was not retested, so the saved answers show the tested version, not necessarily the pinned one. Check one claim in the with-skill answer against a primary source the Munger skill cites, and note whether the record separates quotations from inference. 讀 `examples/munger-perspective/FIDELITY.md` 與它指向的驗證答卷（`examples/munger-perspective/references/research/validation-20261109/`）：`questions.txt`、`raw-new.md`、`raw-bare.md` 與 `grade-task.md`。紀錄說明測試後有修改技能且未重測，所以答卷代表的是受測版本，不一定是固定版本。挑出帶技能答案中的一項說法，對回芒格技能引用的原始來源，並記下紀錄是否區分原話與推論。
5. **Optional live run · 選做實跑**　Only after the static gates pass, use a separate clean copy with reviewed inputs. Give the skill and the baseline the same prompt, then record passes and trials. 只有通過靜態關卡後，才在獨立的乾淨副本使用審查過的輸入。給技能與基準相同的提示，並記錄通過次數與總次數。

**Observable outcome · 可觀察的結果**　A short record with the pinned revision, the list of external references, four trigger predictions, and one comparison drawn from the saved validation record (or from an allowed live run), noting that the recorded answers predate the untested edits, whether each cited source exists, and whether quotation and inference stay apart. No scores are claimed. If a script or external instruction is unexplained, stop at the review gate instead of running it.

留下一份短紀錄，包含固定版本、外部引用清單、四個觸發預測，以及取自保存驗證紀錄（或允許的實跑）的一項對照，並記下答卷產於未重測的修改之前、每個引用的來源是否存在、原話與推論是否分開。本練習不宣稱任何分數；若腳本或外部指示無法解釋，請停在審查關卡，不要執行。

## Sources · 來源

- **Nuwa · 女媧** · alchaincyf/nuwa-skill at [`f6bd92f`](https://github.com/alchaincyf/nuwa-skill/tree/f6bd92f972c79cf40b967551170be16c8b2b0e51) · [README.md](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/README.md) · [SKILL.md](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/SKILL.md) · [fidelity-scorecard.md](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/references/fidelity-scorecard.md) · [special-cases.md](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/references/special-cases.md) · [skill-template.md](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/references/skill-template.md) · [package.json](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/package.json) · [LICENSE](https://github.com/alchaincyf/nuwa-skill/blob/f6bd92f972c79cf40b967551170be16c8b2b0e51/LICENSE). The package metadata names 花叔 as author; the license identifies the copyright holder as Huashu (花叔). 套件資訊將花叔列為作者；授權文件標示著作權人為 Huashu（花叔）。
- **Standalone repositories · 獨立專案** · each repository in the table is pinned to the latest commit on its default branch read on 18 December 2026; all report the MIT license. 表中各專案固定到 2026 年 12 月 18 日查閱時預設分支的最新提交，授權皆為 MIT。
- **Related catalog projects · 目錄中的相關專案** · [titanwings/distilly README](https://github.com/titanwings/distilly/blob/0afc45c29c360ba7bc8260f1bb0bf34e9155f4fa/README.md) · [leezythu/maoxuan-skill README](https://github.com/leezythu/maoxuan-skill/blob/4376a65020b1fd96af65052ccd30accaddedc3f1/README.md) · [hotcoffeeshake/tong-jincheng-skill README](https://github.com/hotcoffeeshake/tong-jincheng-skill/blob/69e5f0135205c3dd2dee494f9989788aa9e5f198/README.md) · [virgiliojr94/book-to-skill README](https://github.com/virgiliojr94/book-to-skill/blob/9b81bceb3ea9637e1aaadc600957753a462c0054/README.md).
- Related · 延伸閱讀：[Audit and evaluate a skill · 審查並評估技能](skill-review.md) · [Skills and plugins 101 · 技能與外掛入門](skills-101.md) · [Sources · 來源紀錄](../../raw/README.md)

[Suggest a correction · 提出更正](../../CONTRIBUTING.md)
