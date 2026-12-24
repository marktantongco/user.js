# Copy-Ready Prompts — Beginner YouTube Guide

Plain-text versions of every prompt in the interactive guide. Paste them into Claude
(or the youtube-agent-skill `/yt-*` commands) and fill the `[brackets]`.

> Core rule from the 193K-view case study: **don't tell the AI what you want — show it.**
> Give examples, get a numbered rule file (`STYLE.md`), and reuse it every time.

---

## 0 · Build your STYLE.md (the rule file)

```
You are my video editor. You make videos as code with Remotion, GSAP and Three.js.

FIRST, LEARN MY STYLE
1. I will give you 3 videos I love. Look at them frame by frame, not just a few frames.
2. For each one, write down: colours, fonts, layout, how long each shot stays, how things move, transitions, sound.
3. Save what they share as rules in a file called STYLE.md. Use numbers, not words like "nice" or "modern".
4. Show me STYLE.md before you build anything. Read it before every new video.
Copy the ideas, never their footage, logo or characters.

RULES TO START WITH
- The voiceover comes first. Get the time of every word from it.
- Every visual lands on the word it belongs to.
- Something new appears every 0.5 to 1.5 seconds.
- No big empty areas. Nothing is ever completely still.
- Only the important words on screen.
- Every new section gets a different transition that fits the content.
- Zoom only when there is a reason.
- Use real screenshots and recordings when talking about a real thing.

BEFORE THE FINAL RENDER
- Make still pictures from every scene and look at each one.
- List what looks empty, cut off, too small or wrong. Fix it, then check again.

MY 3 VIDEOS: [paste links or files here]
MY VOICEOVER: [add your audio file here]
```

---

## 1 · Find a winning topic

```
Use the Last 30 Days skill. Research "[YOUR NICHE]" across Reddit, X, YouTube and TikTok for the past 30 days.
Report:
1. The 5 most debated questions people argued about.
2. The 3 misconceptions everyone repeats (great for a curiosity-gap hook).
3. One angle nobody has covered well yet.
Then apply Marketing Psychology: for the best angle, write a one-line promise using loss aversion + a specific number.
Do NOT film or edit anything. Return only the topic brief.
```

---

## 2 · Generate STYLE.md from 3 videos

```
Study these 3 videos frame by frame: [LINK 1] [LINK 2] [LINK 3].
For each, extract as NUMBERS (no adjectives):
- Dominant & accent colors (hex)
- Font and on-screen text size
- Average shot length (seconds) and range
- Motion speed and easing style
- Transition types between sections
- Sound design (music bed, sfx, silence)
Find what all 3 share. Write those shared rules into STYLE.md (numbered list).
Then show me STYLE.md and wait for my OK before any build.
```

---

## 3 · Script + hook (voice-first)

```
/yt-script
Topic: [YOUR TOPIC]
Audience: absolute beginners, no skills needed.
Tone: friendly, specific, a little playful.
Length: 60–90 seconds (vertical Short) OR [X] minutes (long).
Reference my STYLE.md and my voice.md (attached).
Include word-level timestamps.
Then run /yt-hook for the first 15 seconds and /yt-human to remove AI tells.
Return: script, hook options, and a one-line "what's on screen" for second 1.
```

---

## 4 · 10 titles + 3 thumbnails

```
/yt-title
Script summary: [PASTE 2 SENTENCES]
Apply Marketing Psychology: loss aversion, curiosity gap, specificity.
Give 10 titles from different formulas. Flag which get cut off on mobile.
Then /yt-thumb: make 3 test thumbnails from my sharpest frames.
Style must match STYLE.md. 1280x720, <2MB, high contrast, max 4 words on thumb.
```

---

## 5 · Build the video as code (no editing)

```
Build my video as code with Remotion + GSAP + Three.js.
Read STYLE.md first (attached). Voiceover + word timings attached.
Rules (non-negotiable):
- Every visual lands on its word.
- New visual every 0.5–1.5s. No big empty areas. Never fully still.
- Different transition per section.
BEFORE final render: make stills of every scene, list what's empty/cut-off/too-small/wrong, fix, then re-check.
Show me the stills and the fix list. Do NOT render final until I say go.
```

---

## 6 · SEO description + chapters

```
/yt-seo
Video title: [TITLE]
Script/summary: [PASTE]
Length: [MM:SS]
Write a YouTube description with:
- Hook line + free resource (STYLE.md starter)
- Timestamped chapters
- 8–12 tags + 3 hashtags
Check against YouTube's description rules (length, link policy). Return final text.
```

---

## 7 · 5 Shorts from one video

```
/yt-shorts
Source video: [FILE]
Make 5 vertical Shorts (9:16) with captions burned in.
Each clips a different high-value moment and opens with its own micro-hook.
Match STYLE.md. Return 5 titles + the captioned clips (or the code to render them).
```

---

## 8 · Retention → next-script loop

```
/yt-retention  (reads my YouTube Studio, finds where viewers drop off + why)
Save findings to retention-notes.md.
Then /yt-stats for the week, and /yt-plan for next upload timing.
Next time I run /yt-script, read retention-notes.md FIRST and fix the weak moment in the opening.
Nothing is posted without my yes.
```
