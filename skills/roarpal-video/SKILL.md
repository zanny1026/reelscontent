---
name: roarpal-video
description: Make a Roarpal / 吼伴 short video (YouTube Shorts / Instagram Reels, 9:16, 30–40 s) end to end in the zanny1026/reelscontent repo: research one verified finding, script it with a strong hook, generate the voiceover, build it on the Remotion episode engine, preview, render, get two independent reviews, fix, and write the post copy and Chinese recording script. Use when asked to make, fix or extend a Roarpal episode, or to process the owner's Chinese narration recording.
---

# Roarpal video skill

Roarpal / 吼伴 ("your learning pal"): an orange baby dinosaur explains learning science and AI-in-school research
to **US teachers (first) and parents (second)** of elementary kids. Each video = ONE surprising, verified finding,
an honest hook, and one "Try this" for a teacher or parent. Soft sell: never promote a product inside a video.
The owner (Carlin) writes in Traditional Chinese: reply in Traditional Chinese.

Work in the repo `zanny1026/reelscontent` (clone it if it isn't there). Read `AGENTS.md` at the repo root first;
it holds the current status table and the open tasks. This skill is the how-to; `AGENTS.md` is the state.

## Hard rules
1. **Never publish, post, log in to, or operate the brand's social accounts.** The owner posts. Don't buy anything
   or sign up for paid services; don't run unreviewed third-party code or install third-party agent skills.
2. **Never invent a number.** Every on-screen or spoken number comes from the original paper/report, quoted with
   page/section in the episode's `script.md`. Unreadable original → mark it unverified and don't use it.
   Always state the age group studied. Estimates must be called estimates; self-reports called self-reports.
3. **Commits are authored by the owner and carry no AI attribution:**
   `git -c user.name="Carlin Hou" -c user.email="carlin42605@gmail.com" commit ...`
   No "Co-Authored-By" lines; no AI vendor, model or tool names in commits, docs or review files.
4. The agent that made a video never grades it: two different reviewer models, then a synthesis; at most two fix rounds.
5. House style: TTS speed **1.25**, 0.15 s between lines; hook rules in `references/hook-and-retention.md`.
6. Chinese (Taiwan) versions: 「吼伴」 always shows zhuyin ㄏㄡˇ ㄅㄢˋ (automatic in the engine); end card shows 吼伴 and Roarpal.

## Workflow (one episode)
Pick the next number and slug, e.g. `16` / `sleep-memory`, and a 2-letter voice prefix not used yet
(`ls video/src/roarpal/*-lines.json`).

1. **Research** → `episodes/roarpal-<nn>_<slug>/script.md`. Use `prompts/research-prompt.md` (fill in the topic;
   a sub-agent is fine). Output: facts table with exact quotes + page, caveats, 9-line script with a hook.
2. **Captions and spoken text** → `video/src/roarpal/<pp>-lines.json` (`[{id, caption}]`, `*word` = highlight;
   ids `<pp>-01`…`<pp>-09`) and `<pp>-texts.json` (`{id: spoken}`; numbers spelled out, "A I" for AI,
   "Roar pal" for Roarpal).
3. **Voiceover**:
   `python -I tools/make_vo.py --model-dir <kokoro dir> --voice am_puck --speed 1.25 --lines video/src/roarpal/<pp>-lines.json --texts video/src/roarpal/<pp>-texts.json --out-audio video/public/vo/<pp>-puck --out-json video/src/roarpal/<pp>-puck.json`
   (Kokoro setup: `references/setup.md`.)
4. **Episode config** → `video/src/roarpal/eps/<slug>.ts`, one scene per line. Copy a recent one
   (`eps/growth-mindset.ts`, `eps/kids-chatbots.ts`). Scene types, layout numbers and mascot poses:
   `references/engine.md`. Register it in `video/src/Root.tsx` (copy an existing `<Composition … component={EpisodeVideo} …>`).
5. **Preview**: `tools/preview.sh roarpal-<slug>-puck video/src/roarpal/<pp>-puck.json out.png`
   (last frame of every scene). Look at it: overlaps, text off-frame, animations unfinished, empty screens.
   Also look at frame 0 (it is the thumbnail). Fix, repeat.
6. **Render**: `tools/render.sh roarpal-<slug>-puck production/renders/roarpal-<nn>_<slug>_v1_puck.mp4`
   (normalises to -14 LUFS; prints the loudness).
7. **Review**: two independent reviewers with `prompts/review-prompt.md` + `prompts/review-rubric.md`
   → `episodes/<ep>/reviews/v1_a.md`, `v1_b.md`; write `v1_synthesis.md` (consensus / single-reviewer /
   not changed / unverified); fix; render v2.
8. **Docs**: `episodes/<ep>/README.md` (status, files), `voiceover.md` (table of spoken text + captions + durations),
   `post-copy.md` (YouTube title/description/pinned comment, IG caption; cite the source), optional
   `zh-recording-script.md`. Update `README.md`'s episode table and `AGENTS.md`'s status.
9. **Commit and push** to the working branch, then fast-forward `main`. Send the owner the MP4 and a short
   summary in Traditional Chinese (what the video says, what the reviews changed, what needs their action).

## Chinese version
Placeholder visuals exist for most episodes (`lang: 'zh'` compositions, placeholder Mandarin voice).
When the owner sends a recording (one take, ~2 s silence between lines, they say which lines were re-recorded):
`python -I tools/split_recording.py <file> --lines video/src/roarpal/<pp>-zh-lines.json --out-audio video/public/vo/<pp>-zh --out-json video/src/roarpal/<pp>-zh.json [--retakes 3,6]`
then render the `-zh` composition. Segment count must equal line count. Details per episode: its README.

## Extra visuals (optional)
Pre-rendered clips (e.g. a phone chat) via HyperFrames, pinned, telemetry off, no account:
`tools/hf-render.sh video/hf/<clip> video/public/clips/<clip>.mp4`, then a `clip` scene. Example: `video/hf/kc-homework-chat/`.
Mark illustrative content as such on screen ("example chat").

## Before you hand over
- Every number on screen/in narration traced to a quote in `script.md`.
- Frame 0 readable: who it's for + one giant claim.
- No scene holds one visual > ~3.5 s; no two adjacent scenes of the same type.
- Nothing important in the bottom ~20% or right ~15% (platform UI).
- Loudness ≈ -14 LUFS. Say plainly that nobody listened to the audio; ask the owner to.
