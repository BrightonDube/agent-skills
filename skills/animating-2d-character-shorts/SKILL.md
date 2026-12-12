---
name: animating-2d-character-shorts
description: Use when making a witty animated character Short, Reel or TikTok (solo monologue or two characters facing each other in dialogue) with lip-sync, captions and music, using only free local tools and no AI image/video generation credits.
---

# Animating 2D Character Shorts (zero-credit, local)

## Overview

Produce funny, comment-driving 9:16 Shorts (20–45 s) with a locked 2D vector cast, real lip-sync and acting, on the owner's own machine. Writing carries the video; the rig only serves the joke. Never present a first cut as final.

**Pipeline on Brighton's PC:** WSL Ubuntu-24.04 `~/Projects/2d-shorts-pipeline` (README there is the command reference). Stack: Python SVG rig → CairoSVG, `edge-tts` (free online neural voices) or Kokoro v1.0 (offline), Rhubarb Lip Sync 1.14 per line, faster-whisper word timings, FFmpeg (ducked CC BY 4.0 / royalty-free music, −14 LUFS). Do not use paid tools, new subscriptions, or built-in image/video generators that consume the owner's credits.

## Mandatory workflow (do not skip or merge steps)

1. **Brief:** one topic (world/SA social or economic issue, or what's trending), one comic angle, solo or dialogue, target length, platform. Facts that appear on screen need a primary source checked today; otherwise keep the joke observational and claim-free.
2. **Script — three passes, logged in `episodes/<slug>.script.md`:**
   - Pass 1 draft: hook line (conflict/stake in ≤2 s), escalation, punchline, comment-trigger ending (genuine either/or question, never "like and subscribe").
   - Pass 2 read aloud and sharpen: cut explanation that precedes a joke, one idea per line, concrete everyday nouns, no preaching, no lecture tone.
   - Pass 3 punchline and pacing: put the punchline word last in its line, add beat pauses (0.35–0.5 s) after laughs, check every line fits one breath. Re-read the whole script; repeat pass 2–3 until nothing improves.
3. **Cast and staging:**
   - Solo: one character, centred, carries the monologue with mood changes on key words (`beats`).
   - Dialogue (use sometimes, for contrast/banter): two characters **facing each other** — first in `order` stands left turned right, second stands right turned left (mirrored 3/4 view), eyes on the partner. Give them distinct voices (e.g. `en-US-AvaMultilingualNeural` / `en-US-AndrewMultilingualNeural`) and opposite attitudes (straight man vs. escalator). Each speaker gets their own Rhubarb track; the listener never lip-moves and always reacts (`react`: skeptic, eyeroll, laugh, deadpan, worried…). Alternate speakers; the listener's reaction is often the real punchline.
   - Locked looks only (`maya`, `dev`, `tess` or new looks added to `LOOKS`); never real people's likenesses, no accent caricature, no punching down.
4. **Assets:** write `episodes/<slug>.json` (cast, lines with mood/react/beats/pause, hook ≤6 words, highlight words, props, poll). Add props or looks in code if the joke needs them. Render stills (`--stills`) at the hook, each punchline and the poll; inspect on screen for overlap, faces covered, unreadable text, wrong eye-lines. Fix, re-render stills. **Delete unused assets and drafts** before the video render.
5. **Cut 1:** `python -m shorts.render episodes/<slug>.json --out output/<slug>-cut1.mp4`.
6. **Critical review (visual + audio):** watch at full speed and frame by frame around punchlines. Check: lip-sync matches every syllable for the right speaker; voices natural and paced (no rushed punchline); music audible but under the voice; captions on the right words and not covering faces; listener reactions land; hook readable in the first second; ending poll appears with the question; loudness ≈ −14 LUFS (`ffmpeg -af ebur128`). Write the flaw list.
7. **Cut 2 polish:** fix every flaw (`--redo-voice` if text/voice changed), re-review. Only Cut 2 or later goes to the owner. Publish only with the owner's explicit approval and the music credit in the caption.

## Comedy rules

- Topic mix: worldwide social and economic issues (cost of living, shrinkflation, tipping culture, subscriptions, AI at work, housing, fuel, interest rates) and what's trending in South Africa or globally. Satire of situations and systems, not of private people.
- Structure: hook (stake) → escalation (2–3 beats, each funnier) → button punchline → comment trigger. 20–45 s, 60–110 words.
- Wit over volume: specific observations ("tiny gray letters, like it's in witness protection") beat generic complaints. Never preachy, never dry.
- No party politics, no real-person likeness, no unverified statistics, no financial-product advice (FAIS), no defamation — no naming and shaming brands.

## Deliverable checklist

- [ ] Script file shows 3+ passes; final lines match the JSON.
- [ ] Stills reviewed; unused assets deleted.
- [ ] Cut 1 reviewed with a written flaw list; Cut 2 fixes all of them.
- [ ] 1080×1920, 30 fps, H.264 + AAC, −14 LUFS, captions clear of platform UI.
- [ ] Caption text includes the music credit (e.g. "Carefree" Kevin MacLeod (incompetech.com), CC BY 4.0) and an AI/animated disclosure where the platform requires it.
