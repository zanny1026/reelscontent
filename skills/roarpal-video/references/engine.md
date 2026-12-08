# Episode engine reference (`video/src/roarpal/Engine.tsx`)

An episode (`eps/<slug>.ts`) exports an `Episode`:
`{id, vo: {en: PUCK, zh?: ZH}, audio: {en: '<pp>-puck', zh?: '<pp>-zh'}, foot?: L, dings?: number[], scenes: SceneCfg[9]}`.
Text fields are `L` = `'string'` or `{en: '…', zh: '…'}`.

## Scene
`{bg, dark?, cap?, hl?, mascot?, foot?, v, v2?, at2?, mascot2?, cut?}`
- `bg`: `bg | white | blue | yellow | lyellow | lblue | lorange | orange | grey`. Use `dark: true` with `blue`.
- `cap`: captions are automatic (karaoke, top); `none` for `hook`/`steps`.
- `v2` + `at2` (0–1, default 0.5): second visual cut in mid-line (punch-in + pop). Use on lines > ~3.5 s.
- `mascot` `{pose, x, y, h, halo?, flip?}`; `mascot2` switches pose at the `v2` cut.
- `foot`: footnote (episode `foot` is used by default on data scenes). Auto-avoids mascots.
- `cut`: transition into the scene (`circle | slide | zoom`; rotates by default).

## Visual types
| type | use for | key fields |
|---|---|---|
| `hook` | scene 0 only | `tag` ("TEACHERS 🍎"), `big` (3–7 words), `sub`, `small`, or `rows: [{label, value, color}]`, `tiles` |
| `bignum` | one number takes over the screen (counts up, tick + pop) | `value`, `from?`, `decimals?`, `prefix?`, `suffix?`, `sub`, `chip?`, `color?`, `top?` |
| `bars` | compare 1–3 values | `bars: [{label, value, unit?, color, fixed?}]`, `max`, `chip?`, `note?` |
| `stack` | shares of one whole (or counts with `unit: ''`) | `segments: [{label, value, color}]`, `title?`, `note?` |
| `vs` | two sides | `left/right: {label, value?, color, emoji?}`, `note?` |
| `stat` | sample card | `chips?`, `big`, `sub`, `small?`, `icons?` |
| `icons` | "n of N" people | `n`, `hi`, `big`, `sub`, `extra?` |
| `grid` | n cells, last `hi` light up | `n`, `hi`, `cols`, `chip?`, `big?`, `sub?` |
| `cards` | 1–3 emoji cards | `items: [{emoji, big?, text}]`, `note?`, `left?` |
| `timeline` | days with marks | `days`, `rows: [{label, color, marks, cellText?}]`, `note?` |
| `myth` | a claim + a stamp | `claim` (no fake quotation marks), `stamp`, `note?` |
| `clip` | pre-rendered MP4 in a phone card | `src: 'clips/x.mp4'`, `w`, `aspect`, `top?`, `chip?` |
| `steps` | the takeaway (line 8), yellow bg + mascot with halo | `items: [{n?, text, color?}]`, `size?` |
| `end` | line 9, blue dark bg + talking mascot | `source: [lines]` |

## Standard positions (1080×1920)
- Hook mascot: `{pose: 'talk-b', x: 285, y: 1010, h: 590}`; end card: `{pose: 'talk-b', x: 290, y: 1000, h: 520}`;
  takeaway: `{pose: 'b/…', x: 300, y: 1030, h: 480, halo: true}`.
- Data scenes: mascot bottom-right `{x: 650–660, y: 1100–1150, h: 300–330}` or bottom-left `{x: -10–40, y: 1080–1120, h: 360–400}`.
  Leave out the mascot when a scene's note would sit behind it (`vs`, `stack`).
- `talk-b` = talking (lip-sync). Poses (model B): `b/aha cheer grad point read scientist search sit teacher wave wonder write`,
  `peek-b`. Old model-A files in `mascot/` (no `b/`) are legacy: don't use.

## Gotchas
- Long numbers auto-shrink; long captions (>13 words) shrink; still preview every scene.
- Short lines (< 2.5 s) can't fit a `v2`; keep one visual.
- Don't put the same scene type twice in a row.
