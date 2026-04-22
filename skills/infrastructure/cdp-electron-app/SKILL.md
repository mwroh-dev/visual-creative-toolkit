# cdp-electron-app

## Purpose
Controls a video editor over Chrome DevTools Protocol — reads React Fiber internal state for clip data and injects JS actions to automate TTS generation, voice changes, speed adjustments, and template application.

## Dependencies
- Node.js >= 18
- Target Electron app launched with `--remote-debugging-port=PORT` (or check app's existing debug port)
- `CDP_PORT` environment variable (default: 9222)
- macOS (AppleScript used for file save dialogs)

## Inputs / Outputs
| Direction | Format | Description |
|-----------|--------|-------------|
| Input | CDP WebSocket connection | Attaches to the Electron app's renderer process |
| Input | Clip index range (CLI arg or env var) | Which clips to process |
| Output | Modified project state | Changes applied directly to the running app via injected JS |
| Output | Saved project file | Via applescript/save-as-to-folder.applescript |

## How it connects
- **Upstream**: `video-producer` agent calls these scripts as sub-processes to drive TTS generation
- **Upstream**: `audio-subtitle-sync` module provides the SRT timing data that informs clip split points
- **Downstream**: After processing, the app's project file is saved and passed to `video-clip-matcher`

## 참고 문서
- `SPEC.md` — 전체 스크립트 기능 명세 (Actions 18개, Queries 9개, AppleScript)
- `RULE.md` — 설계 결정 및 엣지 케이스 처리 규칙

## Key implementation detail
**Two distinct TTS detection methods must not be mixed:**

| Case | Script to use |
|------|--------------|
| Initial TTS generation (first pass) | `queries/check-tts-creation.js` — DOM snapshot: grep `paragraph\|checkbox\|clip add` |
| Voice change TTS re-generation | `queries/check-progress-dock.js` — polls IDLE/BUSY:N/M/DONE/FAIL |

The save dialog in this Electron app is web-rendered (not macOS native), so CDP can interact with buttons directly via `document.querySelector('button')` — AppleScript UI scripting is only needed for the filename input field, not button clicks.

**React Fiber access**: `inspect-word-fiber.js` accesses internal React Fiber nodes (`__reactFiber` / `__reactInternalInstance`) to extract word-level timing data that is not exposed in the DOM.

**Clip split targets**: `find-split-targets.js` looks for clips longer than 5.5 seconds and finds sentence-end markers (configurable punctuation and newlines) as split points. The threshold is configurable at the top of the file.
