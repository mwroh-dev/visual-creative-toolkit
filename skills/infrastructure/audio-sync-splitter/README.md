# audio-sync-splitter

FFT 교차상관으로 오디오 싱크를 감지하고, 다중 마커 기반 일괄 분할을 수행하는 Electron 앱.

## 사전 준비

```bash
brew install ffmpeg
npm install
```

## 실행

```bash
npm run dev
```

## 사용 방법

1. **파일 로드**: 파일 A(레퍼런스)와 파일 B(싱크 대상)를 앱에 드롭합니다.
2. **자동 싱크**: **Detect Offset** 버튼 클릭 — FFT 교차상관을 계산해 감지된 오프셋을 ms 단위로 표시합니다.
3. **마커 배치**: 파형에서 분할할 지점을 클릭해 마커를 추가합니다.
4. **분할**: **Split All** 버튼 클릭 — FFmpeg이 각 마커 위치에서 양쪽 파일을 트리밍해 세그먼트로 저장합니다.

## 출력

분할된 세그먼트는 소스 파일과 같은 디렉토리에 저장됩니다:
```
source-dir/
├── original.mp4
├── segment_001.mp4
├── segment_002.mp4
└── segment_003.mp4
```

## 아키텍처

```
src/main/services/
  crossCorrelation.ts   ← FFT 교차상관 엔진 (다운샘플 mono PCM)
  ffmpeg.ts             ← FFmpeg 트리밍/병합 작업
  fileSplitter.ts       ← 다중 마커 일괄 분할 코디네이터
src/main/workers/
  correlationWorker.ts  ← 병렬 FFT 연산을 위한 Worker thread
src/main/ipc/
  syncHandlers.ts       ← IPC: 싱크 감지 핸들러
  trimSplitHandlers.ts  ← IPC: 트리밍·분할 핸들러
  audioHandlers.ts      ← IPC: 오디오 로드/재생 핸들러
src/renderer/hooks/
  useWavesurfer.ts      ← wavesurfer.js React 훅 (파형 시각화 + 마커 배치)
```

## 기술 스택

Electron + React + TypeScript + FFmpeg + wavesurfer.js
