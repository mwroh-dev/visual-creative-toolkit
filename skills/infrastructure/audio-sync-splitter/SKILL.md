# audio-sync-splitter

## Purpose
Electron desktop app that loads two audio/video files, computes FFT cross-correlation to auto-detect their time offset, allows multi-marker placement on the waveform, and batch-splits both files at those markers via FFmpeg.

## Dependencies
- Node.js ≥ 18
- FFmpeg + ffprobe: `brew install ffmpeg` (또는 번들 `@ffmpeg-installer/ffmpeg` 사용)
- npm dependencies: Electron, React, TypeScript, wavesurfer.js, fft.js, Zustand, electron-vite

## Stack
- Frontend: React + TypeScript (Vite 빌드)
- Desktop shell: Electron (electron-vite 구성)
- 오디오 분석: FFmpeg spawn 기반 PCM 추출 + fft.js FFT 교차상관
- 파형 시각화: wavesurfer.js
- 상태 관리: Zustand (`appStore`)
- 무거운 계산: Worker Thread (`correlationWorker`)

## 참고 문서
- `SPEC.md` — 전체 기능 명세 (IPC 핸들러 4그룹, 서비스 모듈, 진행 이벤트)
- `RULE.md` — 설계 결정 및 엣지 케이스 처리 규칙

## Inputs / Outputs
| Direction | Format | Description |
|-----------|--------|-------------|
| Input | File A (MP4/MP3/WAV) | Reference audio or video file |
| Input | File B (MP4/MP3/WAV) | Secondary file to sync with File A |
| Output | `offset_ms` | Auto-detected time offset between the two files |
| Output | Split segments | FFmpeg-trimmed files at each marker position, named `segment_001`, `segment_002`, etc. |

## How it connects
- **Upstream**: Raw recorded audio/video pairs that need sync alignment before editing
- **Downstream**: `audio-subtitle-sync` module can use the synced and split segments as input audio files
- **Downstream**: `cdp-electron-app` module can consume split segments as individual clips

## Key implementation detail
The cross-correlation engine (`src/main/services/crossCorrelation.ts`) uses **worker threads** for parallel FFT computation. The correlation is computed on downsampled PCM data (mono, 8kHz) to reduce memory usage while maintaining sub-100ms offset accuracy. `correlationWorker.ts` receives buffer chunks via `postMessage` and returns the peak correlation index.

**Multi-marker workflow**: After auto-sync, the user clicks on the wavesurfer.js waveform to place split markers at scene transitions. The `fileSplitter.ts` service maps marker timestamps to FFmpeg `-ss`/`-to` trim arguments and runs all cuts in parallel.

**Offset application**: When File B has a detected offset, all markers placed on File A's timeline are automatically shifted by `offset_ms` when generating the File B split commands.
