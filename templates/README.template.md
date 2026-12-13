# <技能名稱> · <一句話標語>

> <這個技能替你完成什麼，用一句人話。>

![License](https://img.shields.io/badge/license-AGPL--3.0-3DA639)
![Format](https://img.shields.io/badge/format-Agent%20Skills-blue)
![Standalone](https://img.shields.io/badge/dependencies-none-lightgrey)

## 這是什麼

<兩到三段：解決什麼問題、適合誰、不適合誰。不要寫成功能列表。>

## 30 秒安裝

只裝這一個資料夾，不需要其他技能：

```bash
# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R <專案資料夾> ~/.claude/skills/<skill-name>

# Codex
mkdir -p ~/.codex/skills
cp -R <專案資料夾> ~/.codex/skills/<skill-name>

# OpenCode（專案內）
mkdir -p .opencode/skills
cp -R <專案資料夾> .opencode/skills/<skill-name>
```

其他支援 Agent Skills 的客戶端，把資料夾放進它的 skills 目錄，路徑以官方文件為準。

## 快速開始

1. 「<可直接照抄的 prompt 1>」
2. 「<可直接照抄的 prompt 2>」
3. 「<可直接照抄的 prompt 3>」

## 自動觸發怎麼運作

Agent 只看 `name` 與 `description` 決定是否載入。本技能的 description 包含：

- 能力與交付物：<一句話>
- 英文意圖：`Use when ...`
- 觸發詞：<列出 5–8 個>
- 反觸發邊界：<不負責什麼>

要客製觸發範圍，只改 description，同步更新 `examples/prompts.md`，再跑路由測試。

## 工作流

| 階段 | 產出 | 通過條件 |
|---|---|---|
| 1. <階段> | <產物> | <條件> |
| 2. <階段> | <產物> | <條件> |
| 3. <階段> | <產物> | <條件> |
| 4. <階段> | <產物> | <條件> |

## 目錄結構

```text
<skill-name>/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── <file-one>.md
│   └── <file-two>.md
└── examples/
    └── prompts.md
```

## 獨立性

- 不依賴其他技能、套件或外部 API；複製這一個資料夾即可運作。
- 所有方法與模板都在本專案內，沒有跨專案相對路徑。
- 可單獨建立倉庫、單獨版號、單獨發布。

## 客製化

- <可改的段落 1>
- <可改的段落 2>
- <不可破壞的契約>

## 授權

本專案以 GNU AGPL-3.0 授權發布。所有文字、示例與程式均為原創；專案內不含其他專案的程式碼，也不標註來源。可自由使用、修改與再發布；若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

<3–5 句英文：what it does, who it is for, how to install, what makes it standalone.>
