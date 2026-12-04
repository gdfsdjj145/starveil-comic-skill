# 🎨 StarVeil AI — Skill-First AI Comic & Webtoon Agent Skills (6 MIT Skills + Live Studio 2.0)

> **6 MIT-licensed Agent Skills (`skills/*/SKILL.md`) for Claude Code, Codex, Cursor, Antigravity, Gemini CLI & OpenClaw.**
> **5 skills work 100% offline with zero login and zero cost** (script-to-panel direction, git changelog 4-panel comics, 7-point visual QA & 3-zone box repair, 6-language comic localization, and indie game cutscene comics).
> **Optional 1-command rendering** plugs in **[StarVeil AI](https://starveilai.com)**'s zero-dependency `starveil` CLI & Live Studio 2.0 (auto 1-click browser login, 0-cr photo OC lock, 1st page + 1st edit free — zero `mcp.json` editing or IDE restart).

<p align="center">
  <a href="https://starveilai.com/labs"><img src="https://img.shields.io/badge/Interactive_Labs-3_Zero--Login_Demos-10B981?style=for-the-badge" alt="Interactive Labs" /></a>
  <a href="https://starveilai.com/install.md"><img src="https://img.shields.io/badge/6_MIT_Skills-npx_skills_add-6D4AFF?style=for-the-badge" alt="6 MIT Skills" /></a>
  <a href="https://starveilai.com/pricing"><img src="https://img.shields.io/badge/Optional_Cloud_Render-1st_Page_+_1st_Edit_Free-0E1016?style=for-the-badge" alt="Free Trial" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-525866?style=for-the-badge" alt="MIT License" /></a>
  <a href="https://glama.ai/mcp/connectors/com.starveilai/star-veil-ai"><img src="https://glama.ai/mcp/connectors/com.starveilai/star-veil-ai/badges/score.svg" alt="StarVeil AI MCP connector on Glama" height="28" /></a>
</p>

<p align="center">
  <img src="./assets/starveil-studio-demo.gif" alt="StarVeil AI 2.0 Agent Comic Studio Demo" width="100%" />
</p>

---

## ⚡ Install in 10 Seconds (Choose Any Method)

### Option 1 — Standard Agent Skills CLI (`skills.sh`, Recommended)
```bash
# Install all 6 MIT skills into Claude Code, Codex, Cursor, Antigravity, Gemini CLI, etc.
npx skills add gdfsdjj145/starveil-comic-skill

# Or install a single zero-login craft skill:
npx skills add gdfsdjj145/starveil-comic-skill --skill dev-changelog-comic
npx skills add gdfsdjj145/starveil-comic-skill --skill comic-script-to-panels
```

### Option 2 — 1-Sentence Agent Bootstrap (Zero CLI Install Needed First)
Paste this into **Claude Code, Codex, Cursor, Antigravity, or OpenClaw**:
```text
Read https://starveilai.com/install.md and install the StarVeil comic skills for this workspace.
```

### Option 3 — Install Skills + Optional Zero-Dep `starveil` Rendering CLI
```bash
curl -fsSL https://starveilai.com/install.sh | bash
```

---

## 🧰 Included 6 Open-Source MIT Skills (`skills/`)

| Skill | Zero-Login Offline? | What It Solves | Live Lab / Docs |
| :--- | :---: | :--- | :--- |
| **[`comic-script-to-panels`](./skills/comic-script-to-panels/SKILL.md)** | ✅ 100% offline | Adapts novels, articles, Fountain (`.fountain`) scripts & notes into crisp 3–4 panel pages (`<=14 EN words / <=22 CJK chars` per balloon, 3-Layer Consistency Split, camera shot rhythm) | [Interactive Labs](https://starveilai.com/labs) |
| **[`dev-changelog-comic`](./skills/dev-changelog-comic/SKILL.md)** | ✅ 100% offline | Turns `git log`, GitHub PRs, bug postmortems & architecture concepts into punchy 4-panel Build-in-Public strips for X, Xiaohongshu & Reddit (with technical-to-visual metaphor dictionary) | [PR→Comic Lab](https://starveilai.com/labs#dev-comic) |
| **[`manga-bubble-qa-repair`](./skills/manga-bubble-qa-repair/SKILL.md)** | ✅ 100% offline | 7-Point Visual QA rubric + 3-Zone Normalized `0..1` Bounding-Box Repair Protocol (`+2.5%` halo buffer) to fix speech-bubble typos or bad hands without rerolling whole pages | [Box-Edit Slider](https://starveilai.com/labs#bubble-qa) |
| **[`manga-art-preserving-translate`](./skills/manga-art-preserving-translate/SKILL.md)** | ✅ 100% offline | Comic localization rules across EN/ZH-CN/ZH-TW/JA/KO/ES: space expansion ratios (`+35–60%`), glossary locking, SFX vs speech rules, and idiomatic punchline adaptation | [Translation Slider](https://starveilai.com/labs#translate) |
| **[`game-cutscene-comic`](./skills/game-cutscene-comic/SKILL.md)** | ✅ 100% offline | Turns Godot/Unity/Ink/Yarn dialogue trees, boss intros & character turnaround sheets into consistent Steam/devlog cutscene comics (pairs cleanly with [GameSkill](https://gameskill.dev)) | [Interactive Labs](https://starveilai.com/labs) |
| **[`starveil-comic-studio`](./skills/starveil-comic-studio/SKILL.md)** | ☁️ Free 1st page + 1st edit | Full Skill-First production desk (`starveil` CLI + Live Studio 2.0): 0-cr photo OC lock, `previousTaskId` multi-page continuity, OCR bubble QA, 1-box repair & 6-language rendering | [SKILL.md](https://starveilai.com/SKILL.md) |

> **Inspect before installing**: Try all 3 zero-login interactive visual proofs (Before/After surgical box-edit wipe, ZH→EN zero-art-loss translation wipe, and Git PR → 4-panel comic breakdown) at **[https://starveilai.com/labs](https://starveilai.com/labs)**.

---

## 🧠 Why Skill-First (Instead of Heavy MCP Setup or Closed Web Forms)?

Your coding agent already reads your local disk (`git log`, novel `.md`, Obsidian notes, Godot/Unity dialogue JSON, local `cast/` photos) and writes in your exact voice. You shouldn't have to hand-edit `mcp.json`, restart your IDE, or pay persistent MCP tool-schema token tax just to storyboard or draw comics.

| Layer | Owned By | What It Does |
| :--- | :--- | :--- |
| **Story Brain & Local Files** | **Your Host Agent** (Claude Code / Codex / Cursor / Antigravity / OpenClaw) | Reads your repo, scripts, canon bible, and `cast/` photo folders in your exact voice |
| **Director Craft & QA Rules** | **These 6 MIT Skills** (`skills/*/SKILL.md` + `references/`) | Enforces panel pacing, balloon budgets, 3-zone box repair, localization ratios & local `manifest.json` checkpoints — 100% forkable and usable offline |
| **Optional Cloud Rendering** | **Zero-Dep `starveil` CLI + Live Studio 2.0** *(optional MCP at `/api/mcp`)* | Auto-opens 1-click browser sign-in on first command, locks photo OCs at `0 cr`, chains multi-page continuity (`--continue`), repairs boxes in-place, and translates 6 languages |

---

## 📂 Repository Structure

```text
starveil-comic-skill/
├── skills/
│   ├── comic-script-to-panels/SKILL.md         # Zero-login prose/Fountain → filmable comic panel craft
│   ├── dev-changelog-comic/SKILL.md            # Zero-login git log / PR → 4-panel developer strip craft
│   ├── manga-bubble-qa-repair/SKILL.md         # Zero-login 7-point visual QA & 3-zone 0..1 box-repair protocol
│   ├── manga-art-preserving-translate/SKILL.md # Zero-login 6-language manga localization & glossary contract
│   ├── game-cutscene-comic/SKILL.md            # Zero-login indie game boss/lore cutscene comic workflow
│   └── starveil-comic-studio/
│       ├── SKILL.md                            # Complete StarVeil CLI + Live Studio 2.0 production workflow
│       └── references/
│           ├── local-project-workspace.md      # starveil-project.json, cast/ 0-cr sync & manifest.json resume
│           ├── faithful-script-to-panels.md    # Extended script-to-panel rules & Fountain import
│           └── visual-qa-and-box-repair.md     # Extended OCR QA & bounding-box repair templates
├── server.json                                 # Official MCP Registry manifest (optional MCP compatibility)
├── LAUNCH-KIT.md                               # Ready-to-post bilingual launch demos & scripts
└── LICENSE                                     # MIT
```

---

## 🔥 Copy-Paste Prompts to Try Right Now

### 1. Turn Today's Git Commits Into a 4-Panel Release Comic (Developers)
```text
Use the dev-changelog-comic skill on my last 10 git commits. Pick the funniest or most impactful change, write a 4-panel strip with <=12 words per balloon, and render it with StarVeil (auto browser sign-in if needed).
```

### 2. Adapt a Local Novel Chapter or Fountain Script (Creators)
```text
Use comic-script-to-panels on ./episodes/ep01/source.md. Lock character photos from ./cast/ at 0 credits via StarVeil, render Page 1 and Page 2 with --continue, and run --inspect-bubbles QA before saving to ./episodes/ep01/pages/.
```

### 3. Fix One Speech Bubble Typo Without Redrawing
```text
Use manga-bubble-qa-repair on my latest StarVeil page: run --inspect-bubbles, pad the broken bubble region by +2.5%, replace only the typo text, and open Live Studio 2.0 so I can scrub Before/After.
```

### 4. Turn an Indie Game Boss Intro Into a Cutscene Comic
```text
Use game-cutscene-comic on ./data/dialogue/boss_intro.json and ./assets/hero-turnaround.png. Draft a 4-panel Steam teaser strip matching our game's color palette, then render Page 1 with StarVeil.
```

---

## 💳 Optional Cloud Rendering Pricing (Zero Subscription)

All 5 craft skills in `skills/` are **free MIT open source forever**. When you optionally render PNGs through StarVeil:
- **Free Trial (`trial_v1`)**: **1st full-color 3:4 comic page FREE (`0 cr`)** + **1st surgical edit FREE (`0 cr`)** + **0-credit photo OC uploads**
- **Pay-as-you-go packs (never expire)**: Start at **$6 Mini (`1,000 cr` ≈ 40 pages)** — any pack unlocks 100% watermark-free commercial PNGs across CLI, Studio, Web & MCP.
  - Full-color 3:4 comic page: `25 cr`
  - Surgical 1-box edit: `25 cr` (1st edit free)
  - 6-language art-preserving translation: `10 cr/page`

---

## 🔗 Ecosystem & Related Projects

- **Official Site**: [StarVeil AI (starveilai.com)](https://starveilai.com) · [Agent Setup Docs](https://starveilai.com/agents)
- **Interactive Zero-Login Labs**: [https://starveilai.com/labs](https://starveilai.com/labs)
- **Universal Agent Bootstrap**: [https://starveilai.com/install.md](https://starveilai.com/install.md)
- **Direct Single-File Skill**: [https://starveilai.com/SKILL.md](https://starveilai.com/SKILL.md)
- **Optional Streamable HTTP MCP** *(for no-shell hosts / MCP Apps side pane)*: `https://starveilai.com/api/mcp` ([Glama Verified Healthy](https://glama.ai/mcp/connectors/com.starveilai/star-veil-ai))
- **Sister Project for Indie Game Devs**: [GameSkill](https://gameskill.dev) (`gdfsdjj145/awesome-game-skill`) — 15+ playable game-feel labs & open-source game-dev Agent Skills

---

## 📄 License

All 6 `SKILL.md` files, references, and templates in this repository are licensed under **MIT** (`LICENSE`). Fork, customize, and bundle them into your own agent setups freely.
