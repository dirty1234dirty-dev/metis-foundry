<div align="center">
  <img src="assets/banner.jpg" alt="Metis Foundry — Mousai Atelier 10" width="100%">
</div>

<h1 align="center">Metis Foundry · Skill Foundry</h1>

<p align="center"><b>Forge a repeated workflow into a skill your agent can find, trigger, test, and maintain.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-metis--foundry-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Metis Foundry is an Agent Skill for skill engineering. It does not teach a domain; it turns a repeated workflow into an Agent Skill that is loaded correctly, tested against real intent, and safe to update.

- A capability card: inputs, outputs, and at least two explicit non-goals in five lines or fewer.
- An intent corpus of 20–50 positive and negative examples, each labeled with a reason.
- A one-line description contract containing capability, English intent, at least five trigger terms, and boundaries.
- A `SKILL.md` skeleton with completion conditions and a resource index, kept to roughly 220 lines or fewer.
- A routing matrix, golden/edge/negative evaluations, packaging, versioning, and regression checks.

## Who it is for

**Good fit:** Anyone with a repeated prompt or SOP that should become a reusable skill; anyone whose `SKILL.md` is installed but never selected, selected wrongly, or requires manual naming; teams sharing and maintaining multiple skills.

**Not a fit:** One-off prompts, MCP servers, full plugins, desktop applications, or filling in the domain knowledge inside a skill. This skill provides the skeleton; you or a domain skill provide the content.

## What you get

- A capability card with a clear boundary.
- A description that routes correctly instead of keyword-stuffing.
- A SKILL.md that stays lean and points to references.
- A routing matrix with positive and negative evidence.
- A repeatable evaluation set and a release checklist.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/metis-foundry.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/metis-foundry?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R metis-foundry ~/.claude/skills/metis-foundry

# Codex
mkdir -p ~/.codex/skills
cp -R metis-foundry ~/.codex/skills/metis-foundry

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R metis-foundry .opencode/skills/metis-foundry
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Turn our reviewer-response workflow into an Agent Skill that triggers automatically.
- My SKILL.md is installed but never triggers. Diagnose the description and trigger words.
- Build five golden cases and three negative cases for this skill, then run an evaluation.

The skill works in order: narrow the boundary, collect real intent, write the description contract, build SKILL.md, test routing, build evaluations, then package and maintain.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Metis Foundry · Skill Foundry 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Metis Foundry skill to ...”. Then confirm that the installed folder is named `metis-foundry`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Define one job | Capability card | Five lines or fewer; at least two non-goals |
| 2. Collect intent | 20–50 positive and negative examples | Every example has a label and a reason |
| 3. Write description | One-line contract | Capability, English intent, five triggers, boundary |
| 4. Build SKILL.md | Skeleton and resource index | Every stage has a completion condition; ≤220 lines |
| 5. Test triggers | Routing matrix | ≥5 positives hit uniquely; ≥3 negatives avoid |
| 6. Build evaluations | Golden / edge / negative cases | Pass conditions are observable and rerunnable |
| 7. Package and maintain | README, version, regression | One folder installs; regression passes |

## Quality gates

- One skill does one job.
- The description is the routing surface; domain knowledge belongs in references.
- A positive example must hit this skill uniquely; a negative example must avoid it.
- No keyword stuffing and no dependency on an absolute local path.

## Common failure modes

- A skill that only triggers when its name is typed.
- A description that describes the topic but not the user's intent.
- A SKILL.md that grows into an encyclopedia and loses completion conditions.
- Evaluations made only of happy paths.

## Repository layout

```text
metis-foundry/
├── SKILL.md                        # Auto-trigger entry and workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg                  # 1600×500 series banner
│   ├── demo.png                    # 1792×1024 key visual
│   ├── demo.mp4                    # 15-second, 720p demo (with audio)
│   └── demo.webp                    # 15-second autoplay WebP (20 fps)
├── references/
│   ├── skill-anatomy.md            # Folder, frontmatter, description formula, line budget
│   ├── trigger-design.md           # Intent corpus, triggers, counter-triggers, routing matrix
│   └── eval-and-maintenance.md     # Eval format, scoring, versioning, release checks
├── templates/
│   ├── SKILL.template.md           # Skill skeleton template
│   └── README.template.md          # Skill README template
└── examples/
    └── prompts.md                  # Trigger-test corpus for this skill
```

## Independence

This repository is one self-contained folder. It has no runtime dependencies and no paid service. It can be used alone or as the starting point for a new skill; it does not require any other Mousai Atelier project.

## Customization

You can change:

- Change trigger words and boundaries in `description`, update `examples/prompts.md`, then rerun routing.
- Add stages to `SKILL.md`, but give every new stage a completion condition and failure handling.
- Replace the templates in `templates/` with your team's fields while keeping capability, boundary, and completion conditions.
- Adjust pass thresholds in `references/eval-and-maintenance.md`; do not remove negative cases.

Keep these invariants:

- Do not stuff domain knowledge back into `SKILL.md`.
- Do not keyword-stuff to force a trigger.
- Do not make the skill depend on a fixed absolute path.
- Do not drop negative evaluations to make the score look better.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [**Metis Foundry** (this project)](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/metis-foundry&max=100&columns=14" alt="Metis Foundry contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/metis-foundry/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/metis-foundry/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=metis-foundry) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/metis-foundry&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/metis-foundry&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/metis-foundry&type=Date" alt="Star history of metis-foundry" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：技能工程 Agent Skill · 寫 SKILL.md · 觸發詞 · 技能評測（點開展開）</summary>

**繁中**：技能工程、建立 Agent Skill、寫 SKILL.md、觸發詞設計、自動觸發除錯、技能評測、路由測試、黃金案例、技能維護、Claude Code 技能、Codex 技能、skill 結構

**English**: agent skill builder · skill engineering · write SKILL.md · trigger word design · auto-trigger debugging · skill evaluation · routing matrix · golden cases · claude code skills · codex skills

</details>
