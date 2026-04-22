# audio-sync-splitter — 기능 명세 (SPEC)

## 앱 개요

Electron + React 기반 데스크톱 앱. 두 개의 오디오/비디오 파일(File A: 기준, File B: 보조)을 로드하고 FFT 교차상관(cross-correlation)으로 시간 오프셋을 자동 계산한 뒤, 사용자가 파형 위에 분할 마커를 배치하면 양쪽 파일을 FFmpeg로 일괄 분할한다.

---

## 핵심 워크플로우

```
파일 A, B 로드 → 파형 시각화 → 오프셋 자동 계산 → 마커 배치 → 분할 실행 → 결과 파일
```

---

## IPC 핸들러 명세

> 4개 그룹으로 등록된다: `audioHandlers`, `fileHandlers`, `syncHandlers`, `trimSplitHandlers`.

### Audio 그룹

**`audio:extract-waveform(filePath, samplesPerPixel?)`**
- 반환: `number[]` (0~1 범위 피크 값 배열, wavesurfer.js 표시용)
- 동작: FFmpeg로 파일을 8kHz 모노 `f32le` PCM으로 디코딩해 stdout으로 읽는다. `samplesPerPixel` 구간마다 절댓값 최대값을 뽑아 피크 배열 반환. 기본 `samplesPerPixel = 256`.
- 실패 시: 프로세스 종료 코드 비정상이면 `stderr` 마지막 300자를 포함한 에러로 reject.

**`audio:extract-pcm-snippet(filePath, startSec, durationSec, sampleRate?)`**
- 반환: `{ buffer: ArrayBuffer; length: number; sampleRate: number }`
- 동작: `extractPCM`을 호출해 지정 구간의 PCM을 추출. 기본 `sampleRate = 16000`. 교차상관 계산에 사용하는 스니펫 추출용.

### File 그룹

**`file:open-dialog(options?)`**
- 반환: `string | null` (선택된 파일 경로, 취소 시 `null`)
- 동작: 단일 파일 선택 다이얼로그. 기본 필터: MP4, MP3, M4A, WAV, MOV, AVI, MKV, FLAC. 옵션으로 title, filters 커스터마이즈 가능.

**`file:probe(filePath)`**
- 반환: `ProbeResult` 객체
  - `duration`: 총 재생 길이(초)
  - `format`: 포맷 이름
  - `hasAudio`, `hasVideo`: boolean
  - `audioCodec`, `videoCodec`: 코덱 이름 또는 `null`
  - `sampleRate`, `channels`: 오디오 스트림 값 또는 `null`
- 동작: `ffprobe -v quiet -print_format json -show_format -show_streams`로 JSON 파싱.

**`file:save-dialog(options?)`**
- 반환: `string | null` (저장 경로, 취소 시 `null`)
- 동작: 저장 위치 선택 다이얼로그. 기본 필터: MP4, MP3, M4A, WAV.

### Sync 그룹

**`sync:find-offset(fileA, markerTimeSec, fileB, searchWindowSec?)`**
- 반환: `{ offsetSec: number; confidence: number }`
  - `offsetSec`: File B에서 File A의 `markerTimeSec` 구간과 일치하는 시각(초)
  - `confidence`: 0~1 정규화된 상관 계수
- 동작:
  1. File A에서 needle 추출 — `markerTimeSec ± 2.5초` 구간, 5초, 16kHz
  2. File B에서 haystack 추출 — `0초 ~ (markerTimeSec + searchWindow)`, 16kHz. 기본 `searchWindow = 30초`
  3. `crossCorrelate(needle, haystack)` 실행 → 피크 샘플 인덱스
  4. `offset / sampleRate`로 초 변환
  5. 완료 후 `progress:update` 이벤트를 렌더러로 push

### Trim / Split 그룹

**`file:trim(inputPath, startSec, outputPath?)`**
- 반환: `string` (출력 파일 경로)
- 동작: File B를 `startSec`부터 끝까지 무손실 복사(`-c copy`). 출력 경로 미지정 시 원본과 같은 디렉토리에 `{basename}_synced{ext}` 생성.
- 진행 상황: `progress:update { type: 'trim', percent }` 이벤트로 전송.

**`file:split(inputPath, points, totalDuration, outputDir?)`**
- 반환: `SplitResult[]`
  - 각 항목: `{ partIndex, outputPath, startSec, endSec }`
- 동작:
  1. `points`를 시간 오름차순 정렬
  2. 구간 계산: `[0 → point[0]], [point[0] → point[1]], ..., [point[N] → end]`
  3. 각 구간을 순차적으로 FFmpeg `-ss`/`-to` `-c copy`로 분할
  4. 출력 파일명: `{basename}_part{1..N+1}{ext}`
  5. 출력 디렉토리 미지정 시 입력 파일과 같은 디렉토리
- 진행 상황: `progress:update { type: 'split', partIndex, percent, totalParts }` 이벤트로 전송.

---

## 서비스 모듈 명세

### crossCorrelation 서비스

`crossCorrelate(needle: Float32Array, haystack: Float32Array)`

FFT 기반 교차상관으로 haystack 안에서 needle의 시작 위치(샘플 인덱스)를 찾는다.

**알고리즘**:
1. `fftSize = nextPowerOf2(needle.length + haystack.length - 1)`로 FFT 크기 결정
2. 두 신호를 zero-padding된 복소수 인터리브 배열(`[re, im, re, im, ...]`)로 변환
3. 각각 FFT 수행
4. `correlation = IFFT(FFT(haystack) × conj(FFT(needle)))` — 복소수 켤레 곱셈
5. correlation 실수 부분에서 최댓값 인덱스(피크) 탐색. 탐색 범위: `0 ~ haystack.length`
6. 신뢰도 = `|피크값| / sqrt(needleEnergy × haystackEnergy)`

**반환**: `{ offset: number, confidence: number }` — `offset`은 haystack 내 샘플 인덱스, `confidence`는 0~1

### ffmpeg 서비스

**`extractPCM(filePath, startSec, durationSec, sampleRate?)`**
- FFmpeg로 지정 구간을 `f32le` 모노 PCM으로 디코딩해 stdout에서 읽은 뒤 `Float32Array` 반환
- 기본 `sampleRate = 16000`

**`runFFmpeg(args, onProgress?, duration?)`**
- FFmpeg 프로세스를 spawn하고 stderr에서 `time=HH:MM:SS.cc` 패턴을 파싱해 퍼센트 진행률 계산
- 종료 코드 비정상이면 `stderr` 마지막 500자를 포함한 에러로 reject

**`ffprobe(filePath)`**
- `ffprobe -v quiet -print_format json -show_format -show_streams` 실행 → JSON 파싱 → `ProbeResult` 반환

**FFmpeg/FFprobe 경로 우선순위**:
1. `@ffmpeg-installer/ffmpeg` 패키지의 번들 경로
2. 패키지 없으면 시스템 PATH의 `ffmpeg` / `ffprobe` 사용 (개발 fallback)
- ffprobe는 `@ffmpeg-installer` 디렉토리 안의 `ffprobe` 바이너리를 찾고, 없으면 시스템 `ffprobe` fallback

### fileSplitter 서비스

**`trimFile(options)`**
- `startSec`부터 `endSec`(또는 끝)까지 `-c copy`로 무손실 추출

**`splitFile(inputPath, points, outputDir, totalDuration, onProgress?)`**
- 마커 목록을 시간 오름차순 정렬 후 `N+1`개 구간으로 분할
- 각 구간은 순차 실행 (병렬 아님)
- 마지막 구간의 `endSec`는 `null` (파일 끝까지)

---

## 진행 상황 IPC 이벤트 (push 방식)

렌더러 쪽은 `ipcRenderer.on('progress:update', handler)`로 수신.

```
{ type: 'sync',  status: 'complete', result: { offsetSec, confidence } }
{ type: 'trim',  percent: 0~100 }
{ type: 'split', partIndex: N, percent: 0~100, totalParts: M }
```

---

## UI 컴포넌트 구성

| 컴포넌트 | 역할 |
|---------|------|
| `FileLoader` | 파일 A/B 선택 및 probe 결과 표시 |
| `WaveformPanel` | wavesurfer.js 기반 파형 표시, 마커 배치/삭제 |
| `MarkerList` | 배치된 마커 목록, 시간 수정, 삭제 |
| `SyncControls` | 오프셋 계산 실행, 결과(offsetSec, confidence) 표시 |
| `ProgressBar` | trim/split 진행률 표시 |
| `StatusBar` | 전체 앱 상태 (파일 로드 여부, 계산 중 등) |

---

## 상태 관리 (Zustand Store)

`appStore`가 전역 상태를 관리:
- `fileA`, `fileB`: 로드된 파일 경로 + probe 결과
- `offset`: 자동 계산된 오프셋(초)
- `confidence`: 상관 계수
- `markers`: 배치된 마커 목록 `{ id, timeSec, label? }[]`

`useMarkers` 훅: 마커 추가/제거/정렬 조작  
`useWavesurfer` 훅: wavesurfer.js 인스턴스 생성/파괴, 마커 DOM 동기화
