# 🎬 The Beginner's Master Guide to YouTube — Without Editing a Single Clip

[![Deploy YouTube Guide to GitHub Pages](https://github.com/marktantongco/user.js/actions/workflows/pages.yml/badge.svg)](https://github.com/marktantongco/user.js/actions/workflows/pages.yml/actions)
&nbsp;[![](https://img.shields.io/website?label=Live%20guide&up_message=online&url=https%3A%2F%2Fmarktantongco.github.io%2Fuser.js%2F)](https://marktantongco.github.io/user.js/)

**No camera. No editing timeline. No code written by you.** Work through 9 short stages,
copy-paste ready-made prompts into Claude, approve what the AI builds, and only publish
when the guide's recommendation gate says your confidence is **strictly greater than 0.75**.

> 📖 Prefer Notion? The same guide as a Notion-ready page lives in
> [`notion-guide.md`](./notion-guide.md) (import-ready Markdown), and a companion Notion
> page is linked in [§12](#12-notion-guide). Everything in the interactive guide — all
> 9 stages, all prompts, all tips, and both scoring systems — is included.

---

## Contents

- [1. Live preview — what to expect](#1-live-preview--what-to-expect)
- [2. Overview](#2-overview)
- [3. Diagram: how the whole system fits together](#3-diagram-how-the-whole-system-fits-together)
- [4. Quick start (3 ways to open it)](#4-quick-start-3-ways-to-open-it)
- [5. The 9 stages, explained](#5-the-9-stages-explained)
- [6. Copy-ready prompts](#6-copy-ready-prompts)
- [7. Scoring deep dive: Credit Score + the 0.75 gate](#7-scoring-deep-dive-credit-score--the-075-gate)
- [8. The 12 youtube-agent-skill commands](#8-the-12-youtube-agent-skill-commands)
- [9. The 5 underused Claude skills](#9-the-5-underused-claude-skills)
- [10. The `STYLE.md` method ("show, don't tell")](#10-the-stylemd-method-show-dont-tell)
- [11. Deployment: GitHub Pages](#11-deployment-github-pages)
- [12. Notion guide](#12-notion-guide)
- [13. Files in this guide](#13-files-in-this-guide)
- [14. FAQ](#14-faq)
- [15. Troubleshooting](#15-troubleshooting)
- [16. Sources, credits & license](#16-sources-credits--license)

---

## 1. Live preview — what to expect

### ▶️ Open the interactive guide

**[https://marktantongco.github.io/user.js/](https://marktantongco.github.io/user.js/)**

The site is deployed from this folder (`youtube-guide/`) by the GitHub Actions workflow
[`.github/workflows/pages.yml`](../.github/workflows/pages.yml) — see
[§11 Deployment](#11-deployment-github-pages) for how it publishes and for the one-time
repo-owner step that switches Pages on.

### 📸 Picture: what the page looks like

<a href="assets/preview-overview.svg"><img src="assets/preview-overview.svg" alt="Preview mockup of the interactive YouTube guide: hero title, feature pills, the sticky Credit Score and Publish Recommendation dashboard starting at 300 / F and 0%, stage navigation chips 0–8, a Stage 0 card, and a copy-ready prompt block with a Copy button" width="100%"></a>

*Preview mockup (static picture) of the live page at its starting state. The real page is
interactive — the dashboard numbers move as you tick boxes and drag sliders.*

### 🔍 Guided tour of the picture (and the page)

| # | What you see | What it does |
| --- | --- | --- |
| 1 | **Hero title + pills** | States the promise and the two scoring rules up front: confidence **> 0.75** to publish, Credit Score **300–850**. |
| 2 | **Sticky dashboard** (top card) | Left: 💳 **YouTube Credit Score** (starts **300**, grade **F · Not ready**, Creator level **Newbie**). Right: 🟢 **Publish Recommendation** percentage (starts **0%**) with a dashed **0.75 gate** marker and the verdict line *"Tick the boxes as you finish each stage →"*. It stays pinned while you scroll. |
| 3 | **Navigation chips** `0 · Mindset` … `8 · Publish & loop`, `Share` | Jump links to each stage section. |
| 4 | **Stage cards** (e.g. Stage 0) | One rule/explainer per stage with tool cards, a 💡 tip callout, a checklist, and a mini-quiz. |
| 5 | **Copy-ready prompt block + Copy button** | Every stage's prompt in a dark code block; one click copies it for Claude. |
| 6 | **Checklist rows** (lower in each stage) | Tick as you finish; red **CRITICAL** rows are gates that must all be done. Progress drives both scores live. |
| 7 | **Quality sliders** (Stage 8) | Rate topic demand, hook strength, thumbnail curiosity (0–100) — they adjust the Credit Score by up to ±60. |
| 8 | **📤 Share Your Creator Card** (bottom) | Auto-generated text card with your score + confidence, ready to copy and post. |

Nothing is saved between visits (the page is deliberately stateless — no accounts, no
tracking). Your **Creator Card** at the end is the souvenir/copy-backup of your progress.

---

## 2. Overview

**Who this is for:** absolute beginners who want to publish YouTube videos (long-form
and/or Shorts) but **cannot or will not film or edit**. You bring judgment and approvals;
AI tools do the building.

**What it fuses (three sources, one workflow):**

| Source | What it contributes | Where it appears |
| --- | --- | --- |
| **youtube-agent-skill** (12 Claude skills) | The `/yt-*` command set that researches, scripts, titles, thumbnails, cuts, captions, describes, replies, and reads retention — **never posts without your approval** | Stages 1, 3, 4, 6, 7, 8 · [§8](#8-the-12-youtube-agent-skill-commands) |
| **"Show, don't tell" case study** (one AI-made video: "cheap" → **193,000 views**) | The `STYLE.md` rule-file method: voiceover-first, word-level timestamps, a new visual every ~1s, self-check stills before render | Stage 0 (the rule), Stage 2 (build the file), Stage 3 (script), Stage 5 (video-as-code) · [§10](#10-the-stylemd-method-show-dont-tell) |
| **5 underused Claude skills** | Chief of Staff, Anatomy, Teach, Marketing Psychology, Last 30 Days — the research/positioning layer most beginners skip | Stages 1, 2, 4 · [§9](#9-the-5-underused-claude-skills) |

**The honest expectation-setting from the case study:** the 193K-view video was followed
by 28K and 6K view videos. Topic carries the first click; consistency plus the
retention→next-script loop carries the channel. The scoring system in this guide rewards
exactly that loop, not a single viral hope.

**Hard rules baked into every prompt:**

- Show examples; never describe with bare adjectives ("nice", "modern") — get **numbers**.
- **Voiceover first**; every word gets a timestamp; every visual lands on its word.
- No big empty areas; nothing completely still; something new every **0.5–1.5 s**.
- A **different transition per section**; zoom only with a reason.
- **Self-check stills** of every scene before the final render — fix, then re-check.
- Nothing goes live on YouTube until **you** say yes.

---

## 3. Diagram: how the whole system fits together

```mermaid
flowchart TD
    S0["Stage 0 · Mindset<br/>Show, don't tell — the one rule"]
    S1["Stage 1 · Topic<br/>Last 30 Days + Chief of Staff<br/>Marketing Psychology angle"]
    S2["Stage 2 · Style file<br/>3 loved videos → STYLE.md (numbers)"]
    S3["Stage 3 · Script<br/>/yt-script + /yt-hook + /yt-human<br/>voiceover-first, word timestamps"]
    S4["Stage 4 · Titles &amp; Thumbnails<br/>/yt-title + /yt-thumb (test 3)"]
    S5["Stage 5 · Make the video<br/>Video-as-code: Remotion + GSAP + Three.js<br/>self-check stills before render"]
    S6["Stage 6 · SEO<br/>/yt-seo description + chapters"]
    S7["Stage 7 · Shorts<br/>/yt-shorts — 1 video → 5 Shorts"]
    S8["Stage 8 · Publish &amp; learn<br/>/yt-reply · /yt-retention · /yt-stats · /yt-plan"]
    GATE{"Publish gate<br/>confidence &gt; 0.75<br/>AND all CRITICAL gates ticked?"}
    GO["🟢 GREEN LIGHT<br/>Publish &amp; promote<br/>+ Share Creator Card"]
    FIX["🔴 / 🟡 Keep building<br/>Guide names what's missing"]
    LOOP["Retention notes feed<br/>the NEXT script's opening"]

    S0 --> S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> GATE
    GATE -->|Yes| GO
    GATE -->|No| FIX
    FIX -.->|tick more steps / sliders| S0
    S8 -.-> LOOP -.-> S3
```

**Reading the diagram:**

1. Stages run **0 → 8 in order** on your first video. The dashboard (Credit Score +
   confidence) updates with every checkbox/slider.
2. The **gate** is a decision, not a vibe: *confidence > 0.75* **and** every red CRITICAL
   item done. Pass → publish. Fail → the verdict tells you the missing weighted steps.
3. The dashed loops are the channel's engine: low sliders/checks send you back to improve,
   and **retention findings from Stage 8 rewrite the hook of your next script** (Stage 3).

**Text version (for Notion / plain-text readers):**

```
GOAL → TOPIC → STYLE.md → SCRIPT → TITLE+THUMB → BUILD VIDEO → SEO → SHORTS
  → PUBLISH DECISION (confidence > 0.75 + all critical gates?)
       ├─ YES → publish, reply, measure retention, plan next video ──┐
       └─ NO  → tick missing steps / improve sliders, re-check ──────┤
        └──────────────── retention notes → next script's hook ◀─────┘
```

---

## 4. Quick start (3 ways to open it)

| Way | Steps | Best for |
| --- | --- | --- |
| **A. Live site (recommended)** | Open **[https://marktantongco.github.io/user.js/](https://marktantongco.github.io/user.js/)** | Copy buttons work everywhere (secure HTTPS context); shareable link; phone-friendly. |
| **B. Double-click the file** | Open `youtube-guide/index.html` in any browser | Offline reading. Note: some browsers block clipboard access on `file://` — then select the prompt text manually (see [§15](#15-troubleshooting)). |
| **C. Local server** | `cd youtube-guide && python3 -m http.server 8000` → visit `http://localhost:8000` | Offline + working Copy buttons (localhost is a secure context). |

**Your first 10 minutes:** read Stage 0 → copy the free starter `STYLE.md` prompt → tick
the Stage 0–1 boxes → watch the dashboard move. That's the whole habit loop.

---

## 5. The 9 stages, explained

Each stage in the interactive guide contains: a plain-English explainer, tool cards, a
💡 tip, **copy-ready prompt(s)**, checklist item(s) (critical ones flagged), and a
mini-quiz. Summary of all nine:

| Stage | Goal | Main tools / skills | Per-stage tip (short version) |
| --- | --- | --- | --- |
| **0 · The One Rule** | Adopt "show, don't tell" before touching any tool | Free starter `STYLE.md` prompt | Topic makes them click; editing makes them stay. Strong topic first. |
| **1 · Pick a Topic That Clicks** | Find a validated, debated, underserved angle | Last 30 Days (Reddit/X/YouTube/TikTok, past 30 days) · Chief of Staff · Marketing Psychology | A boring topic caps your Credit Score no matter how pretty the video is. |
| **2 · Build Your Style File** | Turn 3 videos you love into a numbered `STYLE.md` | Anatomy + Teach skills; frame-by-frame extraction | Numbers, not adjectives: "new visual every 0.8 s, accent `#19D3A2`". |
| **3 · Write the Script — Voice First** | Script + hook with word timestamps | `/yt-script` · `/yt-hook` · `/yt-human` | Front-load value; start on step one, not your life story. |
| **4 · Titles & Thumbnails** | Win the click: curiosity-gap title + pattern-break thumbnail | `/yt-title` (10 options) · Marketing Psychology · `/yt-thumb` (test 3) | This is the Credit Score's biggest single lever (CTR). |
| **5 · Make the Video — Zero Editing** | Build the video as code; approve stills before render | Remotion · GSAP · Three.js · Whisper (word timings) · ElevenLabs-style voiceover | Self-check stills catch empty/cut-off/too-small scenes while they're cheap to fix. |
| **6 · SEO & Description** | Get found + earn comments/saves | `/yt-seo` | Put the freebie (starter `STYLE.md`) early — it earns engagement that lifts rank. |
| **7 · One Video → Five Shorts** | Repurpose each upload into 5 vertical Shorts | `/yt-shorts` (9:16, burned-in captions, per-clip micro-hook) | Shorts are your cheapest discovery engine. |
| **8 · Publish, Reply, Learn, Plan** | Close the loop; rate quality; decide with the gate | `/yt-reply` · `/yt-retention` · `/yt-stats` · `/yt-plan` · quality sliders | Run `/yt-retention` on **every** upload — highest-ROI habit in the guide. |

Plus a closing **📤 Share** stage that generates your Creator Card (score, grade,
confidence, green-light status) for accountability posts.

---

## 6. Copy-ready prompts

Every prompt in the guide also lives as plain text in
**[`copy-ready-prompts.md`](./copy-ready-prompts.md)** — paste any of them into Claude
(or attach them to the matching `/yt-*` skill) and fill the `[brackets]`.

| Prompt | Stage | Use it to |
| --- | --- | --- |
| Build your `STYLE.md` (free starter) | 0 | Learn your style from 3 example videos; get numbered rules |
| Find a winning topic | 1 | Last-30-Days research + psychology-backed angle |
| Generate `STYLE.md` from 3 videos | 2 | Full frame-by-frame extraction (colors, shot lengths, motion…) |
| Script + hook (voice-first) | 3 | `/yt-script` + `/yt-hook` + `/yt-human` in one pass |
| 10 titles + 3 thumbnails | 4 | `/yt-title` + `/yt-thumb`, mobile-cutoff flagged |
| Build the video as code | 5 | Remotion/GSAP/Three.js build with stills check |
| SEO description + chapters | 6 | `/yt-seo` complete description |
| 5 Shorts from one video | 7 | `/yt-shorts` vertical clips with captions |
| Retention → next-script loop | 8 | `/yt-retention` → `/yt-stats` → `/yt-plan` |

**Copy-button note:** the in-page **Copy** buttons use the browser clipboard API, which
requires a secure context (the live HTTPS site, or `http://localhost`). On a raw
`file://` page in some browsers, fall back to selecting the text by hand — the content is
identical in `copy-ready-prompts.md`.

---

## 7. Scoring deep dive: Credit Score + the 0.75 gate

Two separate numbers, one dashboard. Both are pure front-end JavaScript in
`index.html` (function `recalc()`), no server involved.

### 7.1 Publish confidence (the recommendation)

```
confidence  =  (sum of weights of ticked checklist items) / (total weights)
```

- The guide has **14 checklist items** weighted **1 or 2**, totalling **19 points**.
- **9 of them are CRITICAL gates** (red border/tag) — e.g. build `STYLE.md`, approve
  stills before render, pass the self-check.
- Creator level from confidence: `< 0.25` Newbie · `≥ 0.25` Apprentice ·
  `≥ 0.50` Getting There · `≥ 0.75` Rising Creator · `≥ 0.90` YouTube Pro.

### 7.2 The gate logic (exact)

| Condition | Verdict shown | Meaning |
| --- | --- | --- |
| `confidence > 0.75` **and** 0 critical gates missing | 🟢 **GREEN LIGHT — Publish & promote** | The only state that recommends publishing. |
| `confidence > 0.75` but some critical gates missing | 🟡 **Confidence OK, gates unchecked** | Finish the red items first. |
| `confidence ≤ 0.75` | 🔴 **Not yet — need > 75%** | Verdict states how many more weighted steps are needed. |

Note the strictness: **0.750 exactly does not pass** — you need *more than* three
quarters. With 19 total points that means **at least 15 weighted points**
(14/19 = 73.7% ❌ red · 15/19 = 78.9% ✅ above the line, subject to critical gates).

### 7.3 YouTube Credit Score (300–850)

```
readiness = 300 + 550 × confidence
quality   = ((average of the 3 sliders) − 50) / 50        # −1 … +1
score     = clamp( round(readiness + quality × 60), 300, 850 )
```

The three sliders (Stage 8, each 0–100, start at 50) are **topic demand**, **hook
strength**, and **thumbnail curiosity**. Sliders can move the score by at most **±60** —
they reward a genuinely strong video idea, but they can never substitute for doing the
work (readiness dominates).

| Score | Grade | Label |
| --- | --- | --- |
| 800–850 | **A+** | Excellent |
| 750–799 | **A** | Strong |
| 700–749 | **B** | Good |
| 650–699 | **C** | Fair |
| 600–649 | **D** | Weak |
| 300–599 | **F** | Not ready |

### 7.4 Worked examples (verified against the page's math)

| Scenario | Confidence | Sliders avg | Credit Score | Verdict |
| --- | --- | --- | --- | --- |
| Just opened the guide | 0/19 = 0% | 50 | **300 · F** (Newbie) | 🔴 Not yet |
| Halfway: 10 pts ticked | 10/19 = 53% | 50 | **589 · F** (Getting There) | 🔴 Not yet (~5 weighted pts to go) |
| Gate passed: 15 pts, strong idea | 15/19 = 79% | 75 | **764 · A** (Rising Creator) | 🟢 Green *only if* all 9 criticals ticked |
| Everything done, max quality | 19/19 = 100% | 100 | **850 · A+** (YouTube Pro, clamped) | 🟢 Green (if criticals done) |

Honest framing: the Credit Score and gate are **coaching signals, not view guarantees** —
that's the guide's own disclaimer, and it's printed on the page.

---

## 8. The 12 youtube-agent-skill commands

From [youtube-agent-skill](https://github.com/marktantongco/youtube-agent-skill). Install
each skill in Claude via the repo's *"install this skill"* flow; connect Chrome to unlock
the Studio-reading commands (retention/stats/plan). **Nothing posts without your approval.**

| Command | Job | Used in stage |
| --- | --- | --- |
| `/yt-ideas` | Topic ideation/research | 1 |
| `/yt-script` | Full script, voice-first | 3 |
| `/yt-hook` | First-15-seconds hook variants | 3, 7 |
| `/yt-title` | 10 title options, mobile-safe flags | 4 |
| `/yt-thumb` | Thumbnail tests from your sharpest frames | 4 |
| `/yt-seo` | Description, chapters, tags, hashtags | 6 |
| `/yt-shorts` | Vertical Shorts with burned-in captions | 7 |
| `/yt-reply` | Drafted comment replies (you approve) | 8 |
| `/yt-retention` | Where viewers drop off + why (needs Chrome/Studio) | 8 |
| `/yt-stats` | Weekly channel numbers | 8 |
| `/yt-plan` | Next upload timing/plan | 8 |
| `/yt-human` | Remove AI writing tells | 3 |

---

## 9. The 5 underused Claude skills

| Skill | What it does for a beginner creator | Used in stage |
| --- | --- | --- |
| **Chief of Staff** | Orchestrates the whole pipeline — briefs each `/yt-*` step so you don't juggle prompts | 1 (and throughout) |
| **Anatomy** | Dissects example videos piece-by-piece (the frame-by-frame analysis behind `STYLE.md`) | 2 |
| **Teach** | Turns findings into step-by-step learning moments instead of walls of text | 2 |
| **Marketing Psychology** | Loss aversion, curiosity gaps, specificity — for angles, titles, hooks | 1, 4 (and 3) |
| **Last 30 Days** | What's actually being debated *right now* on Reddit/X/YouTube/TikTok | 1 |

---

## 10. The `STYLE.md` method ("show, don't tell")

The case study behind this guide: a creator described videos with adjectives, got output
that looked "cheap", then switched to showing examples and extracting **numbered rules**.
Same tools, same voiceover — **193,000 views**.

**How it works (Stage 2):**

1. Pick **3 videos you love**. The AI studies them **frame by frame** (not a few frames).
2. For each: colors (hex), font + on-screen text size, shot lengths (seconds), motion
   speed/easing, transitions, sound design — all as **numbers**.
3. Whatever all 3 share becomes your **`STYLE.md`** rule file. Approve it before any build.
4. Reuse the file on every video. Copy the *ideas*, never footage/logos/characters.

**Starter rules (from the case study's free prompt — full text in
[`copy-ready-prompts.md`](./copy-ready-prompts.md), Stage 0):**

> - The voiceover comes first; get the time of every word. · Every visual lands on the
>   word it belongs to. · Something new every 0.5–1.5 s. · No big empty areas; nothing
>   ever completely still. · Only the important words on screen. · A different transition
>   per section that fits the content. · Zoom only with a reason. · Real screenshots/
>   recordings when talking about real things. · **Before final render: stills of every
>   scene → list empty/cut-off/too-small/wrong → fix → check again.**

Before/after in one line: *"make it nicer"* ❌ → *"accent `#19D3A2`, new visual every
0.8 s, max 12% empty space, hard-cut on section starts"* ✅.

---

## 11. Deployment: GitHub Pages

### How it publishes

```
.github/workflows/pages.yml  ──push to master (touching youtube-guide/**)──▶  Actions run
  checkout → configure-pages → upload-pages-artifact (path: youtube-guide/)
  → deploy-pages  ──▶  https://marktantongco.github.io/user.js/
```

- **Source of truth:** the `youtube-guide/` folder (`index.html` is served at the site
  root `/`; `README.md`, `copy-ready-prompts.md`, `assets/` ride along harmlessly).
- **Triggers:** pushes to `master` that touch `youtube-guide/**` or the workflow itself,
  plus manual `workflow_dispatch` (available once the workflow exists on `master`).
- **Permissions:** `contents: read`, `pages: write`, `id-token: write`; deployments are
  serialized (concurrency group `pages`, never cancelled mid-flight).
- **Link featured in this README:** **[https://marktantongco.github.io/user.js/](https://marktantongco.github.io/user.js/)**

### One-time setup (repo owner — required before the first deploy)

GitHub only lets a repo admin (or a token with Pages admin rights) turn Pages on; the
sandbox/automation token used to build this guide gets
`403 Resource not accessible by integration` if it tries — which is why this step is owner-only:

1. On GitHub, open the repo → **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Done. (The workflow's `configure-pages` step also declares `enablement: true`, so if
   Pages is ever toggled off, a run with a sufficiently-privileged token can switch it
   back on automatically.)

### Redeploy & verify

| Action | Command / steps |
| --- | --- |
| Auto-deploy | Merge to `master` (any change under `youtube-guide/` triggers) |
| Manual deploy | `gh workflow run pages.yml` (after the workflow is on `master`) |
| Watch a run | `gh run watch` / repo **Actions** tab → *Deploy YouTube Guide to GitHub Pages* |
| Verify live | Open the URL above; hard-refresh (Ctrl/Cmd+Shift+R) if you see a stale copy |

> ⚠️ Status note: until the one-time Settings step above is done **and** this branch is
> merged to `master`, the Actions run will fail at *Setup Pages* with "Pages not enabled"
> — that failure is expected and harmless; the same workflow succeeds immediately after
> setup + merge.

---

## 12. Notion guide

"Include everything as a guide to Notion" — done three ways, pick your favourite:

1. **Import-ready file:** [`notion-guide.md`](./notion-guide.md) in this folder contains
   the complete guide in Notion-friendly Markdown (overview, text diagram, all 9 stages
   as **toggle headings + to-do checklists**, both scoring systems, deployment steps).
   In Notion: **Settings & members → Import → Markdown**, upload the file.
2. **Live companion page:** a Notion page titled
   *🎬 Beginner's Master Guide to YouTube (No Editing Skills)* was created in the
   connected workspace (under **Marky Prompts Library**) with the live preview link,
   stage checklists, and scoring rules as native Notion blocks — **link:
   [Notion guide page](https://app.notion.com/p/Marky-Prompts-Library-49480195371d8344b541819c49ed5599)**
   (parent library page; open it and select the guide page inside). *(See
   `notion-guide.md` for the identical text if your workspace differs.)*
3. **Manual copy:** open a stage in the live guide, click **Copy**, paste into a Notion
   code block — repeat per stage. The stage headings map 1:1 to Notion toggles (`>`),
   checklists map to to-dos (`- [ ]`), and the 💡 tips map to callouts.

Suggested Notion setup: one database/page per video project — clone the Stage 0–8
checklist as to-dos, and paste your Creator Card snapshot at the end of each video.

---

## 13. Files in this guide

| File | What it is |
| --- | --- |
| [`index.html`](./index.html) | The interactive guide — self-contained (inline CSS/JS, no dependencies, works offline). |
| [`copy-ready-prompts.md`](./copy-ready-prompts.md) | Every prompt as plain text, ready to paste into Claude / the skills. |
| [`notion-guide.md`](./notion-guide.md) | The complete guide as a Notion-importable Markdown page (text diagram + to-dos). |
| [`README.md`](./README.md) | This comprehensive README (overview, diagram, picture, deployment, Notion). |
| [`assets/preview-overview.svg`](./assets/preview-overview.svg) | Static preview picture of the page (used above; no browser was available in the build sandbox for a pixel screenshot, so this is a faithful mockup — the live site is the real thing). |
| [`../.github/workflows/pages.yml`](../.github/workflows/pages.yml) | GitHub Pages deployment workflow (repo root). |

The repository root `README.md`/`user.js` belong to the upstream Firefox-hardening
project and are intentionally **untouched** by this guide.

---

## 14. FAQ

**Do I need to film anything or edit video?** No. Videos are built as code
(Remotion/GSAP/Three.js) from a voiceover script; you approve stills and the final cut.
Your jobs: pick topics, show examples, approve, publish.

**Do I need to write code?** No. You paste prompts and answer questions. If a build step
hands you code, you paste it back/approve — the how-to is in each stage's prompt.

**Which AI/tools exactly?** Claude with the
[youtube-agent-skill](https://github.com/marktantongco/youtube-agent-skill) skills;
Remotion + GSAP + Three.js for the build; Whisper-style word timing; an ElevenLabs-style
voice. Connect Chrome to YouTube Studio to unlock retention/stats/plan readings.

**Will the Credit Score guarantee views?** No — by design. It's a readiness + quality
coach. The 0.75 gate keeps you from publishing half-prepared videos; topics still win or
lose in the real market (the case study: 193K, then 28K, then 6K).

**Does my progress save?** No — the page is stateless (no account, no storage). Copy your
Creator Card at the end, or screenshot the dashboard, as your progress record.

**Phone-friendly?** Yes — the layout collapses to one column and the dashboard stacks.

---

## 15. Troubleshooting

| Symptom | Fix |
| --- | --- |
| **Copy button does nothing** | Clipboard needs a secure context. Use the live HTTPS link or `python3 -m http.server` + `localhost:8000`, or select the prompt text manually. |
| **Dashboard numbers don't move** | Tick a checklist *checkbox* (the click target is the whole row), or drag a Stage 8 slider — both recalc instantly. |
| **Verdict stays red at 75%** | The gate is **strictly > 0.75** (needs ≥15 of 19 weighted points), and green also requires **all 9 CRITICAL** items ticked. |
| **Live link 404s** | Pages isn't switched on yet, or the branch isn't merged: do §11's one-time Settings step, merge to `master`, wait for the Actions run to go green. |
| **Actions: "Workflow not found" on dispatch** | Manual dispatch only lists workflows that exist on the **default branch** — merge first, then `gh workflow run pages.yml`. |
| **Actions: Setup Pages 404 / 403** | 404 = Pages never enabled (Settings → Pages → GitHub Actions). 403 "Resource not accessible by integration" = the token lacks Pages admin; a repo owner must enable it (see §11). |
| **Stale page after deploying** | Hard-refresh (Ctrl/Cmd+Shift+R); also confirm the run you watched deployed the commit you expected. |
| **Scores feel "stuck" at 300** | That's the floor by design (300 is the minimum). Ticking steps raises readiness; sliders only add ±60 — do the stages first. |

---

## 16. Sources, credits & license

- **youtube-agent-skill** — https://github.com/marktantongco/youtube-agent-skill
  (the 12 `/yt-*` skills; install via the repo's "install this skill" flow).
- **"Show, don't tell" case study** — the `STYLE.md` method and free starter rules file
  (193K-view AI-made video); build stack credited there: Remotion · GSAP · Three.js ·
  Whisper · ElevenLabs.
- **5 underused Claude skills** — Chief of Staff · Anatomy · Teach · Marketing
  Psychology · Last 30 Days.
- **License:** this guide lives in the `user.js` repository and follows the repository
  [LICENSE](../LICENSE). The interactive page is a single dependency-free HTML file —
  copy it, remix it, share your Creator Card. 🎬

---

*Built as three things at once: a lesson, a checklist that talks back (Credit Score +
0.75 gate), and a copy-paste prompt kit. Open it, work Stage 0, and make the dashboard
move. 🚀*
