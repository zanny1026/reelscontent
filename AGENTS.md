# AGENTS.md: handoff for any AI agent working on this repo

Read this first. The step-by-step skill for making an episode is `skills/roarpal-video/SKILL.md`. Then `README.md` (folder map) and `project-state.md` (decision log).
Owner: Carlin Hou. The owner writes in Traditional Chinese (Taiwan); reply in Traditional Chinese.

## What this is
Roarpal / 吼伴 ("your learning pal"): 30–40 s vertical videos (YouTube Shorts, Instagram Reels) where an orange baby dinosaur explains
learning science and AI-in-school research for **US teachers (first) and parents (second)**. Soft sell for the owner's future product
(LinkEdu Game, an AI classroom game platform for elementary school): **no product promotion inside videos**.
Early goal: maximum reach. A Chinese (Taiwan) version of each video goes to a separate IG account with the owner's own voice.

## Hard rules (owner's instructions)
1. **Never publish, post, or operate brand accounts.** The owner posts everything. Don't buy anything, change account security, bypass platform limits, or run unreviewed third-party code.
2. **Never invent a number.** Every fact comes from the original paper/report, quoted with page/section in the episode's `script.md`. If you can't read the original, mark it unverified and don't use it. State the age group studied.
3. **Commits are authored by the owner, with no AI attribution.** Use `git -c user.name="Carlin Hou" -c user.email="carlin42605@gmail.com" commit ...`. No "Co-Authored-By" lines and no AI vendor, model or tool names in commit messages, docs or review files (reviewers are "Reviewer A / B").
4. Work on the current working branch (see `git branch -r`; a new branch is fine). After a finished batch, fast-forward `main` to it. Never force-push unless the owner asks.
5. Independent review: the agent that made a video doesn't grade it. Use two different reviewer models with `prompts/review-prompt.md`, write a synthesis (consensus / single-reviewer / disagreements), fix at most two rounds.
6. Fast pacing is the house style: TTS speed **1.25**, 0.15 s between lines.
7. Chinese versions: write「吼伴」with zhuyin ㄏㄡˇ ㄅㄢˋ (done automatically by the engine/compositions) and show both 吼伴 and Roarpal on the end card.

## Current status (2026-12-01)
| # | Episode folder | State |
|---|---|---|
| 1 | `episodes/roarpal-01_testing-effect` | final v8 (EN, Puck + Heart variant); ZH visuals done, **placeholder voice** |
| 2 | `episodes/roarpal-02_ai-six-weeks` | final v3 (EN); ZH visuals done, placeholder voice |
| 3 | `episodes/roarpal-03_teens-ai-gap` | final v2 (EN); ZH visuals done, placeholder voice |
| 4 | `episodes/roarpal-04_ai-fractions-test` | protocol written; **waiting for the owner's Mac session to run the ChatGPT test** and push `raw/` |
| 5, 6, 7, 8, 10, 11 | `episodes/roarpal-0{5,6,7,8}_*`, `roarpal-1{0,1}_*` | v2 after two reviews (EN); ZH visuals, placeholder audio and recording scripts ready, waiting for owner recordings |

All finished videos: `production/renders/*` (latest version number = current). Post copy per episode: `episodes/*/post-copy.md`.
Nothing has been published yet (as far as this repo knows). Linear project "吼伴 Roarpal 短影音" (team zanny) tracks work: ZAN-21…32.

## Next tasks, in priority order
1. **When the owner sends a Chinese recording** (one take per video, ~2 s silence between lines, they'll say which lines were re-recorded):
   `python -I tools/split_recording.py <file> --lines video/src/roarpal/<prefix>-zh-lines.json --out-audio video/public/vo/<zh-dir> --out-json video/src/roarpal/<prefix>-zh.json [--retakes 3,6]`
   then `tools/render.sh <zh-composition-id> production/renders/<name>_zh_v1.mp4`. Prefix / dir / id per episode:
   #1 `te-zh` → `vo/zh` → `roarpal-testing-effect-zh`; #2 `ai-zh` → `vo/ai-zh` → `roarpal-ai-six-weeks-zh`; #3 `tg-zh` → `vo/tg-zh` → `roarpal-teens-ai-gap-zh`.
   Listen-free checks: segment count must equal line count; loudness ~-14 LUFS.
2. **#4 ChatGPT test**: when `episodes/roarpal-04_ai-fractions-test/raw/` appears (HTML game, screenshots, NOTES.md), grade it with the table in that README (compute every answer yourself; check Common Core 3.NF.A.3d limits), then script + build with the engine. Title is decided after grading; report honestly.
3. **Chinese recordings for #5, #6, #7, #8, #10 and #11**: each episode README links its nine-line recording script and placeholder preview and provides the exact split and final render commands. The six voice prefixes are `sp`, `ln`, `il`, `pt`, `kc` and `lg`, respectively. The Mandarin placeholder uses `zm_yunxi`, speed 1.15, language `cmn`. Render these compositions with the `-zh` suffix.
4. **Next topics**: `strategy/video-calendar.md` (#9 overlaps #2; #12 needs a product demo). Research new ones the same way (original source, quotes, age group).
5. Weekly metrics (ZAN-30) once the owner starts posting.

## How to make an episode (engine)
1. Research → `episodes/<nn_slug>/script.md` (facts table with quotes, caveats, 9-line script). Template: `episodes/_template/README.md`.
2. Captions + spoken text: `video/src/roarpal/<prefix>-lines.json` (`*word` = highlight) and `<prefix>-texts.json` (numbers spelled out, "A I" for AI).
3. Voiceover: `python -I tools/make_vo.py --model-dir <dir> --voice am_puck --speed 1.25 --lines ... --texts ... --out-audio video/public/vo/<prefix>-puck --out-json video/src/roarpal/<prefix>-puck.json`
4. Config: `video/src/roarpal/eps/<slug>.ts`, one scene per line. Scene types (see `Visual` in `Engine.tsx`): `headline`, `stat`, `bars`, `icons`, `cards`, `steps`, `timeline`, `myth`, `end`. Mascot poses: files in `video/public/mascot/` (model B: `b/*`, `peek-b`, `talk-b` = talking with lip-sync). Copy an existing config.
5. Register in `video/src/Root.tsx`, check with `tools/preview.sh <id> <vo-json> out.png` (last frame of every scene), render with `tools/render.sh <id> production/renders/<file>.mp4`.
6. Two reviews → synthesis in `episodes/<ep>/reviews/` → fix → v2. Then `post-copy.md`, README status, Linear.
Episodes #1–#3 are older hand-built compositions (`TestingEffect.tsx`, `AiSixWeeks.tsx`, `TeensAiGap.tsx`); new work uses the engine.

## Setup on a new machine
- Node 18+: `cd video && npm install`. Remotion downloads its own headless Chrome if `REMOTION_BROWSER` isn't set.
- `ffmpeg`, ImageMagick (`montage`), `pdftotext` (poppler) for research PDFs.
- TTS (Kokoro-82M, Apache-2.0): `python -m venv .venv && .venv/bin/pip install kokoro-onnx soundfile numpy`, then download
  `https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.onnx` and `.../voices-v1.0.bin` into a model dir (not committed; ~350 MB).
  Same text + settings gives the same audio, so committed `video/public/vo/*` can be regenerated.

## Gotchas
- Mandarin Kokoro voices have a mainland accent: placeholders only, never final.
- Facts the researchers couldn't open (paywalls) are marked unverified in each `script.md`; don't promote them to the video.
- Keep key content out of the bottom ~20% and right ~15% of the frame (platform UI).
- Fonts: Fredoka (Latin) + jf open 粉圓 Huninn (CJK, OFL) in `video/public/fonts/`.
