# 🎬 Beginner's Master Guide to YouTube (No Editing Skills)

> **Importing this file into Notion:** Settings & members → Import → Markdown → upload `notion-guide.md`.
> Headings become Notion headings, `- [ ]` items become to-dos, tables stay tables.
> Tip: turn each Stage heading into a Toggle (`>`) to collapse finished stages, and duplicate the checklists per video project.

**Live interactive guide:** https://marktantongco.github.io/user.js/
**Live Notion companion page:** https://app.notion.com/p/Beginner-s-Master-Guide-to-YouTube-No-Editing-Skills-44080195371d81ba8f93ceef92ac5d93 (under Marky Prompts Library)
**Full prompt texts:** `copy-ready-prompts.md` (in the repo's `youtube-guide/` folder) — or click **Copy** on any stage in the live guide.
**Promise:** no camera, no editing timeline, no code written by you. You approve; the AI builds. Nothing publishes until you say yes.

**The one rule (Stage 0):** don't tell the AI what you want — *show it.* Adjectives ("nicer", "modern") produce cheap generic output. Examples → numbered rules (`STYLE.md`) produced a 193,000-view video.

## How the system fits together (diagram in text)

```
GOAL → TOPIC → STYLE.md → SCRIPT → TITLE+THUMB → BUILD VIDEO → SEO → SHORTS
  → PUBLISH DECISION (confidence > 0.75 AND all CRITICAL gates ticked?)
       ├─ YES → publish, reply, measure retention, plan next video ──┐
       └─ NO  → tick missing steps / improve sliders, re-check ──────┤
        └──────────────── retention notes → next script's hook ◀─────┘
```

Stages run 0 → 8 in order for your first video. After that, the Stage 8 retention loop feeds every next script.

## Quick start

- [ ] Open the live guide (link above) — or double-click `index.html`
- [ ] Read Stage 0 and copy the free starter `STYLE.md` prompt
- [ ] Work stages 0 → 8 in order, ticking each checklist
- [ ] Drag the three Stage 8 quality sliders honestly
- [ ] Publish only at 🟢 GREEN LIGHT (confidence > 0.75 + all critical gates)
- [ ] Copy your Creator Card from the Share stage

## Stage 0 · The One Rule That Changes Everything

Goal: adopt "show, don't tell" before any tool. "Make it look nicer" ❌ → "Show 3 videos you love frame-by-frame; save shared rules as numbers in STYLE.md" ✅.
💡 Tip: the topic makes them click; good editing makes them stay. Strong topic first.

- [ ] Paste the Stage 0 starter prompt (copy-ready-prompts.md) into Claude
- [ ] ★ CRITICAL — Confirm you understand: examples + numbers, never adjectives

## Stage 1 · Pick a Topic That Clicks

Tools: Last 30 Days skill (Reddit/X/YouTube/TikTok, past 30 days) + Chief of Staff + Marketing Psychology (loss aversion + specificity for the angle).
💡 Tip: validate demand before you build — a boring topic caps your score no matter how pretty the video is.

- [ ] Run the Stage 1 "Find a winning topic" prompt
- [ ] ★ CRITICAL — Pick ONE angle with real recent debate + an uncovered twist

## Stage 2 · Build Your Style File (No Design Skills)

Tools: Anatomy + Teach. Extract from 3 loved videos, frame by frame: colors (hex), fonts/text sizes, shot lengths, motion speed/easing, transitions, sound — as numbers, into `STYLE.md`.
💡 Tip: "modern" means nothing to code; "new visual every 0.8s, accent #19D3A2" means everything.

- [ ] Run the Stage 2 prompt with your 3 video links/files
- [ ] ★ CRITICAL — Approve the written STYLE.md before any build starts

## Stage 3 · Write the Script — Voice First

Tools: `/yt-script` + `/yt-hook` (first 15 seconds) + `/yt-human` (remove AI tells). Voiceover first; word-level timestamps; attach STYLE.md + your voice notes.
💡 Tip: front-load value — start on step one, not a long "story about me" intro.

- [ ] Run the Stage 3 prompt with topic + audience + length
- [ ] ★ CRITICAL — Approve hook options for the first 15 seconds

## Stage 4 · Titles & Thumbnails (The Click)

Tools: `/yt-title` (10 titles: loss aversion, curiosity gap, specificity; mobile cutoffs flagged) + `/yt-thumb` (3 test thumbnails at 1280×720, max 4 words, high contrast).
💡 Tip: pattern-break thumbnail + curiosity-gap title — your biggest CTR lever.

- [ ] Generate 10 titles, flag mobile cutoffs
- [ ] ★ CRITICAL — Pick 1 title + winning thumbnail from the 3 tests

## Stage 5 · Make the Video — Zero Editing

Tools: Remotion + GSAP + Three.js (video-as-code), Whisper word timings, ElevenLabs-style voiceover. Rules: visual lands on its word; new visual every 0.5–1.5s; no empty screens; different transition per section; zoom only with a reason.
💡 Tip: self-check stills of every scene BEFORE final render — list empty/cut-off/too-small/wrong, fix, re-check.

- [ ] Approve the scene stills + fix list
- [ ] ★ CRITICAL — Say "go" before the final render (never auto-render)

## Stage 6 · SEO & Description (Get Found)

Tool: `/yt-seo`. Hook line + free resource (your starter STYLE.md) first, timestamped chapters, 8–12 tags, 3 hashtags, rule-checked.
💡 Tip: the freebie early in the description earns comments/saves/return visits that lift rank.

- [ ] Run the Stage 6 prompt; paste the final description into YouTube Studio

## Stage 7 · Turn One Video Into Five Shorts

Tool: `/yt-shorts` — 5 vertical (9:16) clips, captions burned in, each with its own micro-hook (re-run `/yt-hook` per clip), STYLE.md matched.
💡 Tip: Shorts are your cheapest discovery engine.

- [ ] Generate the 5 Shorts + their titles/captions

## Stage 8 · Publish, Reply, Learn, Plan — The Loop

Tools: `/yt-reply` (drafts — you approve every one), `/yt-retention` (needs Chrome connected to YouTube Studio: where viewers drop + why), `/yt-stats`, `/yt-plan`. Then drag the 3 quality sliders (topic demand / hook strength / thumbnail curiosity, 0–100) and read the verdict.
💡 Tip: run `/yt-retention` on every upload, and feed its notes into your next script's opening (Stage 3 prompt step 8). Case-study honesty: 193K was followed by 28K and 6K — the loop, not one video, builds a channel.

- [ ] ★ CRITICAL — Verdict is 🟢 GREEN LIGHT before publishing (see gate below)
- [ ] Publish (you press the button) + approve replies
- [ ] Save retention findings to `retention-notes.md` for next time
- [ ] ★ CRITICAL — Rate the 3 quality sliders honestly

## 📤 Share Your Creator Card

Copy the auto-generated card from the live guide's Share stage (score, grade, confidence %, green-light status) and post it anywhere — accountability is the feature.

- [ ] Copy + share your Creator Card

## Scoring: Credit Score (300–850) + the 0.75 gate

**Confidence** = ticked checklist weight ÷ total weight. The guide has 14 checklist items (weights 1–2, total **19 points**), of which **9 are CRITICAL gates**.

**Gate (exact):** 🟢 GREEN only if confidence **> 0.75** (strictly — 0.750 fails; you need ≥15 of 19 points) **AND** all 9 critical gates ticked. 🟡 if confidence passes but criticals are missing. 🔴 otherwise, and the verdict says how many weighted steps remain.

**Credit Score** = clamp(round(300 + 550 × confidence + ((average slider − 50) / 50) × 60), 300, 850). Sliders move it at most ±60.

| Score | Grade | | Confidence | Creator level |
| --- | --- | --- | --- | --- |
| 800–850 | A+ Excellent | | ≥ 0.90 | YouTube Pro |
| 750–799 | A Strong | | ≥ 0.75 | Rising Creator |
| 700–749 | B Good | | ≥ 0.50 | Getting There |
| 650–699 | C Fair | | ≥ 0.25 | Apprentice |
| 600–649 | D Weak | | < 0.25 | Newbie |
| 300–599 | F Not ready | | | |

Worked examples: start = 0% → 300·F 🔴 · halfway (10/19, sliders 50) = 53% → 589·F 🔴 · gate passed (15/19, sliders 75) = 79% → 764·A 🟢 · perfect (19/19, sliders 100) = 100% → 850·A+ 🟢.
Honest note: scores are coaching signals, not view guarantees.

## Reference: the 12 youtube-agent-skill commands

Source: https://github.com/marktantongco/youtube-agent-skill — install each in Claude; connect Chrome for Studio-reading commands. Nothing posts without approval.

| Command | Job | Stage |
| --- | --- | --- |
| `/yt-ideas` | Topic ideation/research | 1 |
| `/yt-script` | Full script, voice-first | 3 |
| `/yt-hook` | First-15-seconds hook variants | 3, 7 |
| `/yt-title` | 10 titles, mobile-safe flags | 4 |
| `/yt-thumb` | Thumbnail tests | 4 |
| `/yt-seo` | Description/chapters/tags | 6 |
| `/yt-shorts` | Vertical Shorts, burned-in captions | 7 |
| `/yt-reply` | Draft comment replies (approve first) | 8 |
| `/yt-retention` | Drop-off points + why (Chrome/Studio) | 8 |
| `/yt-stats` | Weekly numbers | 8 |
| `/yt-plan` | Next upload timing | 8 |
| `/yt-human` | Remove AI writing tells | 3 |

## Reference: the 5 underused Claude skills

| Skill | Role in this guide |
| --- | --- |
| Chief of Staff | Orchestrates the pipeline/briefs each step (Stage 1+) |
| Anatomy | Frame-by-frame dissection of example videos (Stage 2) |
| Teach | Turns analysis into bite-size steps (Stage 2) |
| Marketing Psychology | Loss aversion/curiosity/specificity for angles, titles, hooks (Stages 1, 4) |
| Last 30 Days | Real-time debate research across Reddit/X/YouTube/TikTok (Stage 1) |

## STYLE.md starter rules (short version)

Full prompt text: `copy-ready-prompts.md` Stage 0. The rules: voiceover first with every word timed · every visual lands on its word · new visual every 0.5–1.5s · no big empty areas, nothing ever fully still · only important words on screen · different transition per section · zoom only with a reason · real screenshots for real things · self-check stills before final render.

## Deployment (GitHub Pages) — for the repo owner

- Live URL: https://marktantongco.github.io/user.js/ — published from `youtube-guide/` by `.github/workflows/pages.yml` on every push to `master` touching the guide.
- One-time setup: repo **Settings → Pages → Source: GitHub Actions** (only a repo admin can switch Pages on).
- Redeploy: merge to `master`, or after merge run `gh workflow run pages.yml`. Verify at the live URL (hard-refresh if stale).

## Sources

- youtube-agent-skill: https://github.com/marktantongco/youtube-agent-skill
- "Show, don't tell" case study (193K views): STYLE.md method; stack Remotion · GSAP · Three.js · Whisper · ElevenLabs
- This guide's files: `index.html` (interactive) · `copy-ready-prompts.md` (all prompts) · `README.md` (full documentation with diagrams + preview picture)
