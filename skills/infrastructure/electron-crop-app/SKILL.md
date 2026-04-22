# electron-crop-app

## Purpose
Electron desktop app for batch image cropping with a canvas-based 8-direction resize handle UI — define a crop region once, apply to a whole folder.

## Dependencies
- Node.js ≥ 18
- Electron (`npm install electron`)
- No external APIs

## Inputs / Outputs
| Direction | Format | Description |
|-----------|--------|-------------|
| Input | Folder of PNG/JPG images | Selected via the app's file picker |
| Input | Crop region (interactive) | Drag handles on the canvas to define corners |
| Output | `cropped/` subfolder | Exported images with the defined region cropped out |

## How it connects
- **Upstream**: `cdp-web-automation` module produces the raw generated images that often need corner cleanup
- **Downstream**: `video-clip-matcher` module uses the cleaned images for insertion into video editor clips

## Stack
- Desktop shell: Electron (contextIsolation ON, nodeIntegration OFF)
- IPC: contextBridge → `window.api` 네임스페이스
- 크롭 엔진: Canvas API + Web Worker (블로킹 방지)
- 이미지 처리: Pearson 교차상관 자동 감지 + 알파맵 블렌딩 역산

## 참고 문서
- `SPEC.md` — 전체 IPC 핸들러 명세 + 크롭 엔진 모듈 명세
- `RULE.md` — 설계 결정 및 엣지 케이스 처리 규칙

## Key implementation detail
Crop region settings are stored **per image-size-bucket** — images of the same dimensions (e.g. all 1024×1024 images) share the same relative crop settings automatically. This means you define the crop region once for each resolution class in your batch, and all images of that size are processed consistently without per-image configuration.

The crop engine (`crop-engine/cropEngine.js`) stores bucket settings in a JSON sidecar file. The `renderer.js` canvas UI reads this file on load to restore the last-used settings for each bucket.
