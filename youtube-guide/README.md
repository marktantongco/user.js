# YouTube Master Guide for Beginners (No Editing Skills)

An interactive, beginner-friendly guide to making YouTube videos **without a camera
and without video-editing skills**, built by fusing three sources:

1. **youtube-agent-skill** — 12 Claude skills (`/yt-script`, `/yt-hook`, `/yt-title`,
   `/yt-thumb`, `/yt-shorts`, `/yt-seo`, `/yt-reply`, `/yt-retention`, `/yt-ideas`,
   `/yt-stats`, `/yt-plan`, `/yt-human`) that write, cut, and read — but **never post
   until you approve**.
2. **The "show, don't tell" case study** — the rule-file method (`STYLE.md`) that took
   one AI-made video from "cheap" to **193,000 views**, voiceover-first, with
   self-check stills before render.
3. **The 5 underused Claude skills** — Chief of Staff, Anatomy, Teach, Marketing
   Psychology, and Last 30 Days.

## Files

| File | What it is |
| --- | --- |
| `index.html` | **The interactive guide.** Open in any browser. 9 stages, copy-ready prompts, tips, quizzes, a live **YouTube Credit Score (300–850)**, and a **publish recommendation that only says "go" when confidence > 0.75**. |
| `copy-ready-prompts.md` | All prompts in plain text for pasting into Claude / the skills. |
| `README.md` | This file. |

## How to use

1. **Open the guide:** double-click `index.html` (or run a local server:
   `python3 -m http.server` in this folder, then visit `http://localhost:8000`).
2. Work the stages **0 → 8** in order. Each has an explanation, copy-ready prompts
   (click **Copy**), tips, and a quiz.
3. **Tick the checkboxes** as you finish each step. The sticky dashboard updates your
   Credit Score and confidence live.
4. **Rate your video's quality** with the three sliders in Stage 8 — they feed the
   Credit Score.
5. When **confidence > 75%** and all critical gates are ticked, the verdict turns
   green: *publish & promote*. Below that, it tells you exactly what's missing.
6. **Share your Creator Card** at the bottom to stay accountable.

## The two scoring systems

- **YouTube Credit Score (300–850, letter A–F):** blends *readiness* (how many stages
  you completed) with *quality* (your three sliders: topic demand, hook strength,
  thumbnail curiosity). It's a coaching signal, not a view guarantee.
- **Publish recommendation (confidence 0–100%):** the **hard gate is 0.75**. The guide
  will not recommend publishing below 75% confidence, and it still requires every
  red "CRITICAL" gate to be checked first.

## Golden rules baked into every prompt

- Show examples, don't describe with adjectives → get a numbered `STYLE.md`.
- Voiceover first; time every word; visuals land on words.
- No empty screens; new visual every ~1s; different transition per section.
- Self-check stills before the final render.
- Topic drives the click; editing drives the stay.
- Nothing goes live until you say yes.

## Source links

- youtube-agent-skill: https://github.com/marktantongco/youtube-agent-skill
- Remotion · GSAP · Three.js · Whisper · ElevenLabs (see the case-study description)
