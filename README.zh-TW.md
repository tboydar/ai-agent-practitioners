# AI 代理實戰人物誌

**[English](README.md)** · [Wiki 索引](wiki/index.md) · [人物](wiki/people/README.md) · [AI 代理](wiki/agents/README.md) · [實作練習](wiki/examples.md) · [技能與外掛入門](wiki/topics/skills-101.md)

想知道一個技能是誰做的、作者如何使用、自己能拿來解決什麼問題？從人名、技能或外掛開始找，也可以直接挑一個任務試做。

**483 位人物與公開筆名** · **700 個技能專案** · **341 個外掛** · **27 種代理**

## 比較兩種做法

從[全部 483 篇創作者文章](wiki/topics/creators.md)挑一篇開始。每篇從公開作品介紹創作者，並選另一位創作者的相關作品對照，附上 Mermaid 選擇圖、兩個實作練習和原始來源。

| 你碰到的問題 | 閱讀比較 |
| --- | --- |
| 團隊對「封存」的定義有共識嗎？怎麼把共識寫成可驗證的修改步驟？ | [Matt Pocock 與 Jesse Vincent](wiki/people/matt-pocock/comparison.md) |
| 你要找的是今天建置紀錄裡的某一行，還是昨天對話中的決策理由？ | [Mert Köseoğlu 與 Alex Newman](wiki/people/mert-koseoglu/comparison.md) |
| 畫面看起來很擠，是間距不一致，還是太多按鈕在搶注意力？ | [s13k 與 Edison Li](wiki/people/s13k/comparison.md) |

## 從任務開始

代理跑偏時，先檢查開工前有沒有寫下驗收標準。[對照有無驗收標準的結果](wiki/topics/acceptance-first.md)。

| 想做的事 | 先讀誰 | 值得看的做法 |
| --- | --- | --- |
| 把模糊需求寫成可驗收的測試 | [Matt Pocock](wiki/people/matt-pocock/README.md) | 用 `grill-me` 追問，再用 `to-spec` 寫規格、`tdd` 驗證 · [驗收標準先行](wiki/topics/acceptance-first.md) |
| 動手前先確認設計 | [Jesse Vincent](wiki/people/jesse-vincent/README.md) | 看 Superpowers 如何從討論走到書面計畫 |
| 確認改動在實際畫面上的效果 | [Garry Tan](wiki/people/garry-tan/README.md) | 比較 gstack 的程式碼審查與功能驗收 |
| 從一大串工具輸出找出關鍵資訊 | [Mert Köseoğlu](wiki/people/mert-koseoglu/README.md) | 透過 context-mode 和 SQLite 全文檢索找線索 |
| 研究一個月內的變化 | [Matt Van Horn](wiki/people/matt-van-horn/README.md) | 用 last30days 比對多個來源 |
| 把流程畫清楚 | [Cathryn Lavery](wiki/people/cathryn-lavery/README.md) | 將圖解需求整理成 SVG |
| 把圖文文章做成簡報 | [Jim Liu](wiki/people/jim-liu/README.md) · [歸藏](wiki/people/歸藏/README.md) | 從文章配圖到瀏覽器簡報 |

可以先看[同一個任務的不同解法](wiki/topics/workflows.md)，或直接讀[作者自述](wiki/field-notes.md)。人物和專案頁採英文與台灣繁體中文對照。

## 查找方式

| 已知資訊 | 入口 |
| --- | --- |
| 姓名或公開筆名 | [人物目錄](wiki/people/README.md)，每人一個資料夾 |
| 技能名稱 | [所有技能名稱](wiki/names/README.md) · [技能專案排名](wiki/rankings/skills.md) |
| 外掛名稱 | [外掛 ID 與排名](wiki/rankings/plugins.md) |
| 尚未確認個人創作者 | [依技能名稱找](wiki/skills/by-name/README.md) · [依技能集找](wiki/skills/README.md) · [依外掛名稱找](wiki/plugins/README.md) |
| 使用中的代理 | [Claude Code](wiki/agents/claude-code.md) · [Codex](wiki/agents/codex.md) · [Cursor](wiki/agents/cursor.md) · [Copilot](wiki/agents/copilot.md) · [Gemini CLI](wiki/agents/gemini-cli.md) · [全部代理](wiki/agents/README.md) |

本版以 **2026 年 12 月 11 日** 的 [The Skill Leaderboard](https://www.skillleaderboard.com/) 與 [AI Plugin Rankings](https://github.com/thejesh23/ai-plugin-rankings/tree/c7fd149be7edf178b92bc41765178905cb91a77d) 為基準。[收錄統計](wiki/coverage.md) 分開計算專案、技能檔、名稱與人物。排名和相容性標籤沿用原榜資料，安裝前請自行確認權限與授權條款。

技能集可能包含其他人的作品。每頁都能回查專案署名依據，「實作練習」則是編輯設計的情境。遇到同名、改作或共同作者，可參考[署名原則](wiki/topics/attribution.md)。

## 維護方式

從[維護提示詞](prompts/maintain.zh-TW.md)複製一段給 AI 代理，即可更新雙榜、查核來源、整理單一創作者或開 PR 送審。另有[英文版](prompts/maintain.md)。

本專案採用 [Andrej Karpathy 的 LLM Wiki 架構](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)，在 Git 中保存[來源紀錄](raw/README.md)、編輯摘要、互相連結的知識頁和[更新日誌](log.md)。[本站如何運作](wiki/topics/how-this-wiki-works.md)說明這套架構如何對應到本專案的檔案。[AGENTS.md](AGENTS.md) 說明維護流程，[投稿指南](CONTRIBUTING.md) 說明如何更正署名。

```sh
python3 scripts/wiki.py --check
```

## 授權

本站原創 Wiki 文字與編輯內容（含產生頁面與實作練習）採 [Creative Commons 姓名標示 4.0 國際](LICENSE) 授權。`scripts/` 的維護程式碼採 [MIT 授權](LICENSE-CODE)。第三方名稱、專案標題、引用內容、中繼資料與上游榜單仍屬原創作者或來源，依其各自條款使用；詳見 [NOTICE](NOTICE) 與[來源紀錄](raw/README.md)。本專案的授權不重新授權第三方作品。
