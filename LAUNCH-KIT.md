# StarVeil Comic Skills — Multi-Channel Launch & Demo Kit

Ready-to-post copy & verified visual hooks for **StarVeil Comic Skills** (`https://github.com/gdfsdjj145/starveil-comic-skill`), **Interactive Zero-Login Labs** (`https://starveilai.com/labs`), and **抖音 `@Kajian AI` / X / 小红书 / Reddit / V2EX**.

---

## 📎 Verified Proof Assets (Live & Ready to Attach)

| Asset | What It Proves | Live URL / Path |
|---|---|---|
| **Surgical Box-Edit Before/After** | 1 speech bubble swapped at `[0.69, 0.62, 0.30, 0.18]` — cat face, yarn & panel gutters 100% unchanged | `https://starveilai.com/labs#bubble-qa` (`yarn-cat-p3.webp` → `yarn-cat-p3-edited.webp`) |
| **ZH → EN Art-Preserving Translation** | Full Chinese comic page localized to English at 10 cr with zero line-art loss | `https://starveilai.com/labs#translate` (`yarn-cat-p3.webp` → `yarn-cat-p3-en.webp`) |
| **Git PR → 4-Panel Dev Comic Flow** | Concrete diff → 4-panel beat sheet → rendered release strip | `https://starveilai.com/labs#dev-comic` |
| **Animated Studio Demo GIF** | Agent-to-Studio live loop | `./assets/starveil-studio-demo.gif` |

---

## 1. X / Twitter Launch Thread (English — Developer & Claude Code Audience)

**Tweet 1 (Hook + Attach `yarn-cat-p3` Before/After wipe screenshot or 4-panel git-changelog comic):**
> I noticed nobody wants to edit `mcp.json` just to make a comic strip.
>
> So I turned our comic production playbook into **6 open-source MIT Agent Skills** for Claude Code, Codex & Cursor — **5 of them work 100% offline with zero login**:
>
> `npx skills add gdfsdjj145/starveil-comic-skill`
>
> What's inside 🧵👇

**Tweet 2 (The 5 Offline Craft Skills — Pure Value First):**
> Even if you never sign up for StarVeil, your agent immediately gets:
>
> 1. `dev-changelog-comic` — turns `git log` / GitHub PRs into a 4-panel Build-in-Public strip (with a code-to-visual metaphor dictionary so it stops drawing "person staring at laptop")
> 2. `comic-script-to-panels` — 3-Layer Consistency Split + `<=14 words` mobile balloon budget + `.fountain` import
> 3. `manga-bubble-qa-repair` — 7-point visual QA + 3-Zone `0..1` bounding-box repair (`+2.5%` halo buffer)
> 4. `manga-art-preserving-translate` — EN/ZH/JA/KO/ES space expansion ratios & glossary lock
> 5. `game-cutscene-comic` — Godot/Unity/Ink dialogue trees → Steam boss intro & devlog comics

**Tweet 3 (Interactive Zero-Login Labs + Optional Render):**
> You can scrub real Before/After sliders (no login!) at:
> https://starveilai.com/labs
>
> And when you DO want your agent to render the actual PNGs (0-cr photo OC lock, multi-page continuity, 1-box typo repair):
> - Zero MCP config, zero IDE restart
> - First command auto-opens 1-click browser login
> - 1st page + 1st box-edit are free
>
> Repo (MIT): https://github.com/gdfsdjj145/starveil-comic-skill

---

## 2. 小红书 / 抖音 `@Kajian AI` 短视频脚本（中文，35–45 秒）

**标题备选：**
- 《别再手写更新日志了！我给 Claude Code 装了个开源 Skill，一句话把今天的代码提交画成 4 格漫画》
- 《AI 画漫画最烦的错别字怎么修？我把 0..1 拉框修字规范做成免费开源 Skill 了》

**分镜口播脚本：**
- **0–5s（强钩子画面）**：录屏展示在 Claude Code 终端输入：`把最近 5 条 git commit 画成 4 格吐槽漫画`，3 秒出分镜，自动拉起浏览器点一下登录，直接弹出达芬奇式漫画画布！
- **5–15s（拆解痛点）**：以前用 AI 画漫画有 3 个坑：气泡塞 40 个字糊成一团、4 格全是大头照、改一个错别字就得整页重抽。
- **15–30s（开源干货展示）**：我把我们踩坑总结出来的 **6 套漫画工艺规则** 全做成 MIT 开源 Agent Skill 放 GitHub 了——**其中 5 套不注册、不登录、纯离线就能用**：
  - `dev-changelog-comic`（把代码提交/Bug 复盘转成 4 格条漫）
  - `comic-script-to-panels`（中文字数≤22字的气泡预算 + 景别切换）
  - `manga-bubble-qa-repair`（+2.5% 安全边距拉框局部改字，滑块演示 `yarn-cat-p3` 改前改后！）
  - `game-cutscene-comic`（做独立游戏的兄弟直接把 Boss 对白转成 Steam 过场漫画）
- **30–40s（零门槛行动引导）**：
  - 命令行一行装走：`npx skills add gdfsdjj145/starveil-comic-skill`
  - 或者先去 `starveilai.com/labs` 免登录拖滑块看实拍效果，评论区扣「漫画 Skill」发仓库链接。

---

## 3. Reddit (`r/ClaudeAI`, `r/vibecoding`, `r/indiegamedev`) 实操帖

**Title:**
> I open-sourced 6 MIT Agent Skills for turning git PRs, game dialogue trees, and stories into comics (5 work 100% offline, no MCP config needed)

**Body:**
> After building a comic studio for agents, I realized most people don't want to hand-edit `mcp.json` or sign up for a SaaS just to get better comic scripts, panel pacing, or localization prompts.
>
> So I extracted our actual production craft rules into **6 standalone MIT skills** installable via `npx skills add gdfsdjj145/starveil-comic-skill`:
>
> - **`dev-changelog-comic` (offline)** — reads `git log` / PR diffs and builds a 4-panel Build-in-Public strip using physical visual metaphors instead of "developer staring at laptop".
> - **`comic-script-to-panels` (offline)** — enforces `<=14 EN words` per bubble, 3-Layer Consistency Split (Permanent Identity vs Current Look vs Narrative State), camera shot variation, and verbatim `.fountain` import.
> - **`manga-bubble-qa-repair` (offline)** — 7-point visual QA rubric + 3-zone normalized `0..1` bounding-box repair with `+2.5%` halo padding so old bubble ink doesn't ghost.
> - **`manga-art-preserving-translate` (offline)** — language expansion budgets (CJK→EN +35–60%), glossary locks, and SFX vs speech separation.
> - **`game-cutscene-comic` (offline)** — converts Godot/Unity/Ink/Yarn dialogue trees & character turnaround sheets into Steam cutscene strips.
> - **`starveil-comic-studio` (optional cloud render)** — zero-dep CLI with auto 1-click browser login (1st page + 1st edit free) if you want your agent to actually render/box-edit/translate the PNGs.
>
> Zero-login interactive Before/After proofs: https://starveilai.com/labs  
> GitHub (MIT): https://github.com/gdfsdjj145/starveil-comic-skill
>
> Would love feedback on what other visual storytelling workflows coding agents keep struggling with!

---

## 4. V2EX (`/go/create` 或 `/go/programmer`) / 掘金 分享帖

**标题：**
> [开源] 给 Claude Code / Cursor / Codex 做了套 6 合 1 漫画 Agent Skill（5 套纯离线免登录：把 git commit / 游戏剧情画成 4 格漫画、拉框修气泡）

**正文要点：**
1. 为什么放弃重 MCP 转向 **Skill-First**：免改 `mcp.json`、免重启、不占常驻 Token；并且把核心工艺拆成 **5 个纯 Markdown 离线 Skill**，就算不用任何云端渲染也能直接改善剧本分镜、气泡字数、错字框选和 6 语漫画翻译。
2. 一行安装：`npx skills add gdfsdjj145/starveil-comic-skill`（或让 Agent 直接读 `https://starveilai.com/install.md`）。
3. 免登录交互对比页（直接拖滑块看局部改字与中译英无损对比）：`https://starveilai.com/labs`。
4. 开源仓库（MIT）：`https://github.com/gdfsdjj145/starveil-comic-skill` — 欢迎提 PR 补充你常用的条漫/技术科普风格模板。
