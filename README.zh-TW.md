<p align="center">
  <img src="assets/banner.jpg" alt="Metis Foundry — Mousai Atelier 10" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-metis--foundry-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-C084FC?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/metis-foundry?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Metis Foundry · 技能鍛造廠

> Mousai Atelier（繆思工坊）系列第 10 個專案 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry) 製作。


> 把會消失的提示詞，鍛造成會自己出現的技能。

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 製作與維護；Agent 要穩定跑起來，還需要一個可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry) 是 OLITHM 自營的 **統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；穩定分組可用率 99%+，上游真出錯才自動切換，模型絕不降級，按量計費、逐條可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="模型廣場" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="API 文檔" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客戶端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 這是什麼

Metis Foundry 是一個給 Agent 用的技能工程技能。它不教你寫論文、畫圖或做遊戲；它教你把自己的工作流變成一個 **會被正確載入、能被測試、能安全更新** 的 Agent Skill。

適合：

- 有一份反覆使用的提示詞或 SOP，想變成跨會話可重用的技能。
- 已經寫了 `SKILL.md`，但 Agent 不選它、選錯它，或每次都要手動點名。
- 想把技能分享給團隊或開源，需要說明、版本與驗證。
- 正在維護多個技能，需要避免觸發詞互搶與改動回歸。

不適合：

- 只需要一次性的提示詞。
- 要打包 MCP Server、完整插件或桌面應用；那些有各自規範，本技能只處理 Skill 這一層。
- 要補技能內部的專業領域內容；本技能提供骨架，內容由你或領域技能補上。

## 30 秒安裝

只裝這一個資料夾即可，不需要其他技能：

```bash
# 取得專案
git clone https://github.com/dirty1234dirty-dev/metis-foundry.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R metis-foundry ~/.claude/skills/metis-foundry

# Codex
mkdir -p ~/.codex/skills
cp -R metis-foundry ~/.codex/skills/metis-foundry

# OpenCode（專案內）
mkdir -p .opencode/skills
cp -R metis-foundry .opencode/skills/metis-foundry
```

其他支援 Agent Skills 的客戶端（Qoder、Cursor、Gemini CLI、Hermes 等），把資料夾放進它的 skills 目錄，實際路徑以官方文件為準。安裝後開新會話即生效。

> 資料夾名稱必須是 `metis-foundry`，與 `SKILL.md` 的 `name` 一致。

## 快速開始

直接對 Agent 說：

1. 「把我們每次做審稿回覆的流程，做成一個會自動觸發的 Agent Skill。」
2. 「我的 SKILL.md 裝好了但都不觸發，幫我診斷 description 和觸發詞。」
3. 「幫我為這個技能建立 5 條黃金案例和 3 條負面案例，並跑一次評測。」

技能會依序做：收斂邊界 → 收集真實意圖 → 寫 description 契約 → 搭 SKILL.md → 做路由矩陣 → 建評測集 → 打包發布。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Metis Foundry 15 秒自動播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 會自動循環播放；[點擊開啟有聲 MP4](assets/demo.mp4)（1280×720，附原創環境音）。

畫面為以生成式工具製作的原創示意，用來說明工作流與交付型態；影片由主視覺的慢速運鏡、功能字幕與進度條構成，不是實際軟體介面，也不含第三方商標圖像或素材。

## 自動觸發怎麼運作

Agent 啟動時只看得到每個技能的 `name` 與 `description`。所以本技能把「如何寫好這兩欄」當成核心產物，而不是附註。

一個可用的 description 長這樣：

```text
<做什麼＋產出什麼>。Use when the user asks to <英文意圖 1>, <英文意圖 2>... 觸發詞：<中文詞 1>、<中文詞 2>、<English keywords>。<明確不負責的邊界>。
```

規則：

- 單行，80–1024 字元，含至少 5 個具體觸發詞。
- 先寫能力與交付物，再寫英文意圖，最後列雙語觸發詞。
- 用具體名詞（審稿回覆、圖稿契約、合併衝突），不要只靠「設計」「分析」這類大詞。
- 補一句反觸發邊界，讓相鄰技能不互搶。

要客製時，只改 description 與 `references/trigger-design.md` 的矩陣，不要改工作流。

## 工作流

| 階段 | 產出 | 通過條件 |
|---|---|---|
| 1. 定義一個工作 | 能力卡（輸入／輸出／不做什麼） | 5 行內講完，至少 2 條不做 |
| 2. 收集意圖 | 20–50 條正負例語料 | 每條有標籤與原因 |
| 3. 寫 description | 單行契約 | 含能力、英文意圖、5 個觸發詞、邊界 |
| 4. 搭 SKILL.md | 骨架與資源索引 | 每階段有完成條件，主檔 ≤ 220 行 |
| 5. 觸發測試 | 路由矩陣 | ≥5 正例唯一命中、≥3 負例避開 |
| 6. 建立評測 | 黃金／邊界／負面案例 | 通過條件可觀察、可重跑 |
| 7. 打包維護 | README、版本、回歸 | 單資料夾可安裝，回歸全過 |

## 目錄結構

```text
metis-foundry/
├── SKILL.md                        # 自動觸發入口與工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在讀的這一頁
├── README.zh-CN.md               # 简体中文版
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主視覺
│   ├── demo.mp4                    # 15 秒、720p 演示影片（有聲）
│   └── demo.webp                    # 15 秒自動播放 WebP（20 fps）
├── references/
│   ├── skill-anatomy.md            # 資料夾、frontmatter、description 公式、行數預算
│   ├── trigger-design.md           # 意圖語料、觸發詞、反觸發、路由矩陣
│   └── eval-and-maintenance.md     # 評測格式、評分、版本、發布檢查
├── templates/
│   ├── SKILL.template.md           # 技能主檔填空模板
│   └── README.template.md          # 技能說明填空模板
└── examples/
    └── prompts.md                  # 本技能的觸發測試語料
```

## 獨立性

- 本專案不依賴任何其他技能、套件或外部 API；複製這一個資料夾就能完整運作。
- 所有方法、模板與檢查表都在 `references/` 與 `templates/` 內，沒有跨專案相對路徑。
- 可以單獨建立倉庫、單獨版號、單獨發布；與系列其他專案沒有執行期依賴。
- 缺少網路或生成工具時，仍可完成技能骨架、觸發矩陣與評測計劃。

## 客製化

- **觸發範圍**：改 `description` 的觸發詞與邊界，並同步更新 `examples/prompts.md` 後重跑路由。
- **工作流階段**：可在 `SKILL.md` 增加階段，但每個新階段都要有完成條件與失敗處理。
- **模板**：`templates/` 可換成團隊慣用的欄位；保持「能力、邊界、完成條件」三件事不變。
- **評測門檻**：`references/eval-and-maintenance.md` 的通過率可調，但不要取消負面案例。

不要做的事：把領域知識塞回 `SKILL.md`、用關鍵字堆砌硬搶觸發、或讓技能依賴某個固定絕對路徑。

## 系列導覽

十個專案彼此獨立；你現在看的是第 10 個。只安裝這一個也能完整運作。

| # | 專案 | 一句話 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求變成有鏡頭語言的動畫與影片提示詞 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 從遊戲企劃到 2D 可玩原型，管手感、關卡與數值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 學術檢索、精讀、寫作、潤色、審稿回覆的完整流水線 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 論文配圖從分析、定風格、出圖到可編輯 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、寫稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海報、信息圖、簡報、Logo、公眾號排版的視覺決策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、風格蒸餾、漫畫分頁與批量出圖質檢 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 變更計畫、合併衝突、架構圖、HTML 原型與 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的製作路線、檢查表與交接 |
| 10 | **Metis Foundry**（本專案） | 打造、驗證、評測、維護你自己的 Agent Skill |

## 由 OLITHM 製作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img src="https://img.shields.io/badge/OLITHM-olithm.com-C084FC?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多專案"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry) 的開源 Agent Skills 系列。若你需要 LLM API 中轉、下載工具、自動化或客製技能，歡迎從官網開始。

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/metis-foundry&max=100&columns=14" alt="Metis Foundry · 技能鑄造工坊 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個技能由社群一起打磨：回報觸發錯誤、補充範例、修正文件，都會讓它更可靠。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/metis-foundry/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

## 授權

本專案以 GNU AGPL-3.0 授權發布。所有文字、示例與程式均為原創；專案內不含其他專案的程式碼，也不標註來源。可自由使用、修改與再發布；若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

Metis Foundry is a standalone Agent Skill for building other Agent Skills. It covers capability scoping, single-line description contracts, bilingual trigger and counter-trigger design, routing matrices, golden/edge/negative evaluations, packaging, versioning, and regression. No dependencies: copy this folder into your agent's skills directory and ask it to turn a workflow into a skill.

---

<details>
<summary>🔎 關鍵詞 / Keywords：技能工程 Agent Skill · 寫 SKILL.md · 觸發詞 · 技能評測（點開展開）</summary>

**繁中**：技能工程、建立 Agent Skill、寫 SKILL.md、觸發詞設計、自動觸發除錯、技能評測、路由測試、黃金案例、技能維護、Claude Code 技能、Codex 技能、skill 結構

**English**: agent skill builder · skill engineering · write SKILL.md · trigger word design · auto-trigger debugging · skill evaluation · routing matrix · golden cases · claude code skills · codex skills

</details>
