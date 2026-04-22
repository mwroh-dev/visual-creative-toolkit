# cdp-web-automation

## Purpose
Automates a Chromium-based web image generator over Chrome DevTools Protocol using puppeteer-core — no browser extension required.

## Dependencies
- Node.js ≥ 18
- `puppeteer-core` npm package (`npm install puppeteer-core`)
- Google Chrome installed locally
- Environment variable: `TARGET_URL` — full URL of the web app tab to control
- Environment variable: `CDP_PORT` — Chrome remote debugging port (default: 9222)

## Inputs / Outputs
| Direction | Format | Description |
|-----------|--------|-------------|
| Input | `prompts.txt` | One prompt per blank-line-separated block |
| Input | `subject_image.png` (optional) | Character reference image to upload |
| Output | `output/image_NNN.png` | Generated images, one per prompt block |

## How it connects
- **Upstream**: `visual-prompter` module produces `prompts.txt` (assembled from scene descriptions)
- **Downstream**: `electron-crop-app` module consumes the generated images for corner crop
- **Downstream**: `video-clip-matcher` module uses the images to match against video editor clips

## 참고 문서
- `SPEC.md` — 전체 스크립트 기능 명세 (3개 스크립트 + recover 흐름)
- `RULE.md` — 설계 결정 및 엣지 케이스 처리 규칙

## Key implementation detail
Stable-state polling uses DOM class presence (`[data-state="idle"]`), not network idle events. This is required because the web app's generation state machine transitions asynchronously and `networkidle` fires too early. The re-trigger pattern (submit → poll → re-submit on partial completion) handles rate limiting: the script waits for `[data-state="idle"]` before each new generation to avoid queuing collisions.

**Batch pattern**: 2 images × 2 submits per prompt block. Each prompt block produces 4 candidate images; the caller selects the best.

**Chrome launch**: The pipeline script (`run-image-gen-pipeline.sh`) launches Chrome with `--remote-debugging-port` and manages port cleanup. Do not launch Chrome manually before running the pipeline.
