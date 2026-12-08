# Setup on a new machine

- Node 18+ (22.19+ if you use HyperFrames clips): `cd video && npm install`. Remotion downloads its own headless
  Chrome unless `REMOTION_BROWSER` points to one.
- `ffmpeg`, ImageMagick (`montage`), poppler (`pdftotext`).
- Voice (Kokoro-82M, Apache-2.0):
  ```bash
  python3 -m venv .venv && .venv/bin/pip install kokoro-onnx soundfile numpy
  mkdir -p models/kokoro && cd models/kokoro
  curl -LO https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.onnx
  curl -LO https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin
  ```
  Models are not committed (~350 MB). Use `--model-dir models/kokoro` with `tools/make_vo.py`.
  English: `--voice am_puck --speed 1.25`. Mandarin placeholder only: `--voice zm_yunxi --speed 1.15 --lang cmn`
  (mainland accent: never final).
- Fonts are in the repo (Fredoka via npm; jf open 粉圓 `video/public/fonts/huninn.ttf`, OFL).
- Licences: Remotion's licence is free for individuals and small companies; check remotion.dev/license if the
  company grows. Third-party skills used as reference only: `tools/vendor/emil-skills/` (MIT).
