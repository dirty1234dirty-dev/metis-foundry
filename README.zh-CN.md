<p align="center">
  <img src="assets/banner.jpg" alt="Metis Foundry — Mousai Atelier 10" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-metis--foundry-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-C084FC?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/metis-foundry?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Metis Foundry · 技能锻造厂

> Mousai Atelier（缪思工坊）系列第 10 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry) 制作。


> 把会消失的提示词，锻造成会自己出现的技能。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

Metis Foundry 是一个给 Agent 用的技能工程技能。它不教你写论文、画图或做游戏；它教你把自己的工作流变成一个 **会被正确加载、能被测试、能安全更新** 的 Agent Skill。

适合：

- 有一份反复使用的提示词或 SOP，想变成跨会话可重用的技能。
- 已经写了 `SKILL.md`，但 Agent 不选它、选错它，或每次都要手动点名。
- 想把技能分享给团队或开源，需要说明、版本与验证。
- 正在维护多个技能，需要避免触发词互抢与改动回归。

不适合：

- 只需要一次性的提示词。
- 要打包 MCP Server、完整插件或桌面应用；那些有各自规范，本技能只处理 Skill 这一层。
- 要补技能内部的专业领域内容；本技能提供骨架，内容由你或领域技能补上。

## 30 秒安装

只装这一个文件夹即可，不需要其他技能：

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/metis-foundry.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R metis-foundry ~/.claude/skills/metis-foundry

# Codex
mkdir -p ~/.codex/skills
cp -R metis-foundry ~/.codex/skills/metis-foundry

# OpenCode（项目内）
mkdir -p .opencode/skills
cp -R metis-foundry .opencode/skills/metis-foundry
```

其他支持 Agent Skills 的客户端（Qoder、Cursor、Gemini CLI、Hermes 等），把文件夹放进它的 skills 目录，实际路径以官方文档为准。安装后开新会话即生效。

> 文件夹名称必须是 `metis-foundry`，与 `SKILL.md` 的 `name` 一致。

## 快速开始

直接对 Agent 说：

1. 「把我们每次做审稿回复的流程，做成一个会自动触发的 Agent Skill。」
2. 「我的 SKILL.md 装好了但都不触发，帮我诊断 description 和触发词。」
3. 「帮我为这个技能创建 5 条黄金案例和 3 条负面案例，并跑一次评测。」

技能会依序做：收敛边界 → 收集真实意图 → 写 description 契约 → 搭 SKILL.md → 做路由矩阵 → 建评测集 → 打包发布。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Metis Foundry 15 秒自动播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

Agent 启动时只看得到每个技能的 `name` 与 `description`。所以本技能把「如何写好这两栏」当成内核产物，而不是附注。

一个可用的 description 长这样：

```text
<做什么＋产出什么>。Use when the user asks to <英文意图 1>, <英文意图 2>... 触发词：<中文词 1>、<中文词 2>、<English keywords>。<明确不负责的边界>。
```

规则：

- 单行，80–1024 字符，含至少 5 个具体触发词。
- 先写能力与交付物，再写英文意图，最后列双语触发词。
- 用具体名词（审稿回复、图稿契约、合并冲突），不要只靠「设计」「分析」这类大词。
- 补一句反触发边界，让相邻技能不互抢。

要客制时，只改 description 与 `references/trigger-design.md` 的矩阵，不要改工作流。

## 工作流

| 阶段 | 产出 | 通过条件 |
|---|---|---|
| 1. 定义一个工作 | 能力卡（输入／输出／不做什么） | 5 行内讲完，至少 2 条不做 |
| 2. 收集意图 | 20–50 条正负例语料 | 每条有标签与原因 |
| 3. 写 description | 单行契约 | 含能力、英文意图、5 个触发词、边界 |
| 4. 搭 SKILL.md | 骨架与资源索引 | 每阶段有完成条件，主档 ≤ 220 行 |
| 5. 触发测试 | 路由矩阵 | ≥5 正例唯一命中、≥3 负例避开 |
| 6. 创建评测 | 黄金／边界／负面案例 | 通过条件可观察、可重跑 |
| 7. 打包维护 | README、版本、回归 | 单文件夹可安装，回归全过 |

## 目录结构

```text
metis-foundry/
├── SKILL.md                        # 自动触发入口与工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在读的这一页
├── README.zh-CN.md               # 简体中文版
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主视觉
│   ├── demo.mp4                    # 15 秒、720p 演示视频（有声）
│   └── demo.webp                    # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── skill-anatomy.md            # 文件夹、frontmatter、description 公式、行数预算
│   ├── trigger-design.md           # 意图语料、触发词、反触发、路由矩阵
│   └── eval-and-maintenance.md     # 评测格式、评分、版本、发布检查
├── templates/
│   ├── SKILL.template.md           # 技能主档填空模板
│   └── README.template.md          # 技能说明填空模板
└── examples/
    └── prompts.md                  # 本技能的触发测试语料
```

## 独立性

- 本项目不依赖任何其他技能、套件或外部 API；拷贝这一个文件夹就能完整运作。
- 所有方法、模板与检查表都在 `references/` 与 `templates/` 内，没有跨项目相对路径。
- 可以单独创建仓库、单独版号、单独发布；与系列其他项目没有运行期依赖。
- 缺少网络或生成工具时，仍可完成技能骨架、触发矩阵与评测计划。

## 客制化

- **触发范围**：改 `description` 的触发词与边界，并同步更新 `examples/prompts.md` 后重跑路由。
- **工作流阶段**：可在 `SKILL.md` 增加阶段，但每个新阶段都要有完成条件与失败处理。
- **模板**：`templates/` 可换成团队惯用的字段；保持「能力、边界、完成条件」三件事不变。
- **评测门槛**：`references/eval-and-maintenance.md` 的通过率可调，但不要取消负面案例。

不要做的事：把领域知识塞回 `SKILL.md`、用关键字堆砌硬抢触发、或让技能依赖某个固定绝对路径。

## 系列导览

十个项目彼此独立；你现在看的是第 10 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | **Metis Foundry**（本项目） | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img src="https://img.shields.io/badge/OLITHM-olithm.com-C084FC?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/metis-foundry&max=100&columns=14" alt="Metis Foundry · 技能铸造工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/metis-foundry/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。所有文本、示例与程序均为原创；项目内不含其他项目的代码，也不标注来源。可自由使用、修改与再发布；若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Metis Foundry is a standalone Agent Skill for building other Agent Skills. It covers capability scoping, single-line description contracts, bilingual trigger and counter-trigger design, routing matrices, golden/edge/negative evaluations, packaging, versioning, and regression. No dependencies: copy this folder into your agent's skills directory and ask it to turn a workflow into a skill.

---

<details>
<summary>🔎 关键词 / Keywords：技能工程 Agent Skill · 写 SKILL.md · 触发词 · 技能评测（点开展开）</summary>

**繁中**：技能工程、创建 Agent Skill、写 SKILL.md、触发词设计、自动触发调试、技能评测、路由测试、黄金案例、技能维护、Claude Code 技能、Codex 技能、skill 结构

**English**: agent skill builder · skill engineering · write SKILL.md · trigger word design · auto-trigger debugging · skill evaluation · routing matrix · golden cases · claude code skills · codex skills

</details>
