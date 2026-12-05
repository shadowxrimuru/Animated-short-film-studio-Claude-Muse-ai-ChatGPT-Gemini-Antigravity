# Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity

Make a vertical animated short film from a raw idea to a finished MP4:
lock duration, language, and aspect ratio → character sheets → a one-document
story bible → keyframes with structural match-cuts → a 7-part shot plan per
scene → code-drawn pictures + TTS narration → ffmpeg assembly.

- **Format:** 9:16, 1080×1920, 30 fps, h264 + AAC. Indonesian narration.
- **Style:** flat 2D stickman / educational shorts. Pictures are drawn with
  code (Python + PIL/ffmpeg) — no AI image generator required.
- **Workflow:** 8 stages (see `SKILL.md` §2). Stage 0 locks the numbers first:
  scene count = duration ÷ 10 seconds, rounded up.
- **Honest note:** the original skill this is adapted from uses Muse's
  built-in video generation (Muse Video), which is currently region-blocked
  (HTTP 403 `video_not_available`). This skill does **not** promise that
  feature — its production stage uses the studio's own pipeline instead
  (code-drawn pictures + TTS + ffmpeg). See `SKILL.md` §2 stage 5 and §7.

## Structure

```
animated-short-film-studio-v1.skill
├── SKILL.md              # Workflow + operating rules (read this first)
├── README.md             # This file
└── CATATAN-TEKNIS.md     # Technical notes: ffmpeg, TTS profile, checklists
```

## How to use (for beginners)

1. Answer 3 questions first: how long is the film? Which language? (9:16 is locked.)
2. Draw one character sheet per character (4 angles + 3 expressions).
3. Write `STORY.md` and get it approved before drawing anything.
4. Draw keyframes K1..K(N+1) — the last frame of scene N is the first frame
   of scene N+1.
5. Write one 7-part shot plan per scene, render the narration first, then
   draw the pictures to match the audio.
6. Assemble with ffmpeg (normalize first, then concat, then mix VO).

## Origin & credit

Adapted from **"Muse Animated Short Film"** by **Đặng Hữu Sơn
(sonlovinbot)** — https://github.com/sonlovinbot-team/Muse-animated-short-film
— MIT license. The 8-stage structure, story bible, character sheets,
match-cut rule, mega-prompt format, realism test, and VO discipline come
from that skill, adapted here to Indonesian, 9:16 stickman style, and a
code-drawn pipeline. No files from the original repo are included in this
package.

## More Skills from the Same Creator

- **Stickman World Unstoppable Shorts — Claude, Muse AI, ChatGPT & Gemini** (free) — vertical 9:16 animated shorts with cute 3D stickman characters, a stylized 3D cartoon world, and professional camera moves. https://github.com/shadowxrimuru/Melek-ilmu-stickman-shorts-claude
- **Oyen Stick Figure Shorts — Claude, Muse AI, ChatGPT & Gemini** (free) — vertical 9:16 stick-figure Shorts: a thin-line blue figure under a full moon, a minimalist house, and big bilingual text (Indonesian + English). https://github.com/shadowxrimuru/Oyen-stick-figure-shorts-Claude-Muse-ai-cgpt-Gemini-
- **Stickman World Unstoppable Shorts — Claude, Muse AI, ChatGPT & Gemini** ($2) — full version on Agensi.io. https://www.agensi.io/skills/stickman-world-unstoppable-shorts
- **Oyen Stick Figure Shorts — Claude, Muse AI, ChatGPT & Gemini** ($2) — full version on Agensi.io. https://www.agensi.io/skills/oyen-stick-figure-shorts-claude-muse-ai-chatgpt-gemini
- **Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity** (free) — make a vertical 9:16 animated short film from a raw idea to a finished MP4: character sheets, story bible, keyframes, shot plans, Indonesian TTS narration, ffmpeg assembly. https://github.com/shadowxrimuru/Animated-short-film-studio-Claude-Muse-ai-ChatGPT-Gemini-Antigravity
- **YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity** (free) — turn a YouTube video into meaningful chapter clips: semantic chapter map, frame-accurate cuts, batch English → Indonesian subtitles, bilingual SRT, burned subtitles. https://github.com/shadowxrimuru/YouTube-chapter-clipper-Claude-Muse-ai-ChatGPT-Gemini-Antigravity
- **Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity** ($6) — the complete skill on Agensi.io, with the technical notes (CATATAN-TEKNIS.md) not in the free version. https://www.agensi.io/skills/animated-short-film-studio-claude-muse-ai-chatgpt-gemini
- **YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity** ($6) — the complete skill on Agensi.io, with the technical notes (CATATAN-TEKNIS.md) not in the free version. https://www.agensi.io/skills/youtube-chapter-clipper-claude-muse-ai-chatgpt-gemini

## License

MIT — free to use; keep the credit to the original author (see `SKILL.md` §7)
when sharing.
