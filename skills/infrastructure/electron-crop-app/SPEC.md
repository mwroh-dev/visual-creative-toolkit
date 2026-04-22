# electron-crop-app — 기능 명세 (SPEC)

## 앱 개요

Electron 기반 배치 이미지 크롭 데스크톱 앱. Canvas UI로 크롭 영역을 한 번 정의하면 같은 해상도 버킷의 모든 이미지에 자동 적용하며, 워터마크/로고 제거 알고리즘(알파맵 기반 블렌딩)을 내장한다.

윈도우 크기: 1500×920 (최소 1200×700). 타이틀 바 hiddenInset. 배경색 `#0f0f13`.  
베이스 디렉토리: `IMAGE_DIR` 환경변수 또는 `~/images/` (기본값).

---

## 아키텍처

```
main.js (Electron main) ←IPC→ preload.js → window.api → renderer.js (Canvas UI)
                                                         ↓
                                              crop-engine/ (Worker 방식)
                                               ├── cropEngine.js  (감지 + 적용 조율)
                                               ├── alphaMap.js    (알파맵 계산)
                                               ├── blendModes.js  (픽셀 블렌딩)
                                               └── cropWorker.js  (Web Worker 진입점)
```

---

## IPC 핸들러 명세 (window.api)

> `contextBridge`로 `window.api` 네임스페이스에 노출됨.

### 다이얼로그

**`openFileDialog()`**
- 반환: `string | null` (JSON 파일 경로)
- 동작: 단일 파일 선택, 필터: JSON

**`selectImage()`**
- 반환: `string | null`
- 동작: 단일 이미지 파일 선택, 필터: PNG, JPG, JPEG, WEBP

**`selectWatchFolder()` / `selectFolder()`**
- 반환: `string | null`
- 동작: 폴더 선택 다이얼로그, 기본 경로: `{output_dir}`
- 두 이름이 같은 핸들러에 연결됨 (별칭 관계)

### 파일 I/O

**`loadPrompts(filePath)`**
- 반환: `{ success, data? }` — `data`는 JSON 파싱 결과
- 동작: 지정 경로 파일을 UTF-8로 읽어 JSON 파싱

**`loadProgress(progressPath)`**
- 반환: `{ success, data }` — 파일 없으면 `data: {}`
- 동작: 진행 상태 JSON 파일 읽기. 파일 없으면 빈 객체 반환.

**`saveProgress(progressPath, progressData)`**
- 반환: `{ success, error? }`
- 동작: 디렉토리를 `recursive`로 생성 후 JSON 저장

**`readImageBase64(filePath)`**
- 반환: `{ success, data? }` — `data`는 `data:image/{mime};base64,{...}` 형식
- 동작: 파일 버퍼를 base64로 인코딩. 확장자 `jpg`는 `jpeg`로 mime 정규화.

**`saveCroppedImage(base64Data, outputDir, clipId)`**
- 반환: `{ success, path? }`
- 동작: `data:image/png;base64,` 헤더를 제거하고 base64 디코딩 후 `{outputDir}/{clipId}.png`로 저장. 디렉토리 없으면 생성.

**`saveImageBuffer(arrayBuffer, outputDir, clipId)`**
- 반환: `{ success, path? }`
- 동작: `ArrayBuffer` → `Buffer.from(arrayBuffer)` → `{outputDir}/{clipId}.png`로 저장

**`copyImage(sourcePath, outputDir, clipId)`**
- 반환: `{ success, path? }`
- 동작: 원본 파일을 `{outputDir}/{clipId}{ext}`로 복사. 확장자 없으면 `.png` 기본값.

**`exportMetadata(outputPath, metadata)`**
- 반환: `{ success, path? }`
- 동작: 메타데이터 객체를 JSON으로 지정 경로에 저장

**`deleteFile(filePath)`**
- 반환: `{ success, error? }`
- 동작: 파일 존재 확인 후 삭제. 없어도 성공 반환.

**`copyToClipboard(text)`**
- 반환: `boolean`
- 동작: 텍스트를 시스템 클립보드에 복사

### 폴더 스캔 및 감시

**`scanFolder(folderPath)`**
- 반환: `{ success, data, total }` — `data`는 `{ [clipNum]: [{path, filename, candidate}][] }` 형태
- 동작: 폴더에서 `s{씬번호}-{후보번호}.{ext}` 패턴의 파일을 수집. 씬 번호별로 그룹화하고 후보 번호 오름차순 정렬.

**`startWatch(folderPath)`**
- 반환: `{ success, error? }`
- 동작: `fs.watch`로 폴더 감시 시작. 새 이미지 파일(PNG/JPG/JPEG/WEBP) 감지 시 800ms 딜레이 후 `new-image-detected` 이벤트를 렌더러로 push. 이미 있던 파일은 무시. 기존 watcher가 있으면 교체.

**`stopWatch()`**
- 반환: `{ success }`
- 동작: 활성 watcher 종료

**`onNewImage(callback)`**
- 사용: `window.api.onNewImage(({ path, filename }) => ...)`
- 동작: `ipcRenderer.on('new-image-detected', ...)` 구독. 이벤트 발생 시 `callback({ path, filename })` 호출.

### 에피소드/프로젝트 구조

**`getEpisodes()`**
- 반환: `{ success, data }` — `data`는 에피소드 배열
  - 각 항목: `{ id: 'ep1', hasPrompts: boolean, promptsPath: string }`
- 동작: `BASE_DIR/ep{N}/` 형식의 디렉토리를 스캔. `3-visual/image_prompts.json` 존재 여부 확인. 에피소드 ID를 숫자 기준 오름차순 정렬.

**`getDefaultPaths()`**
- 반환: `{ base, watchFolder, ep1: { prompts, progress, output } }`
- 동작: 하드코딩된 기본 경로 제공 (ep1 예시). 동적 경로는 `getEpisodes` 사용.

---

## Crop Engine 모듈 명세

### alphaMap.js — `calculateAlphaMap(imageData)`

ImageData에서 알파맵(Float32Array) 계산.

- 입력: `ImageData` (RGBA 배열)
- 출력: `Float32Array` (크기 = `width × height`, 값 범위 0~1)
- 알고리즘: 각 픽셀의 R, G, B 중 최댓값을 255로 나눈 값. 가장 밝은 채널을 알파 강도로 사용.

---

### cropEngine.js

**`detectCropConfig(imageWidth, imageHeight)`**

이미지 크기 기반 크롭 파라미터 반환:
- 1024×1024 초과: `{ logoSize: 96, marginRight: 64, marginBottom: 64 }`
- 그 외: `{ logoSize: 48, marginRight: 32, marginBottom: 32 }`

**`detectCropPosition(imageData, alphaMap, config)`**

Normalized Pearson 교차상관으로 이미지 내 크롭 대상 위치 자동 감지.

- 후보 위치 9개: BR(우하), BL(좌하), TR(우상), TL(좌상), BC(하중), TC(상중), ML(중좌), MR(중우), CC(중앙)
- 각 위치에서 `logoSize × logoSize` 영역의 그레이스케일 밝기를 추출해 알파맵 템플릿과 Pearson 상관 계산
- 최고 점수 위치 반환. 점수가 `DETECTION_THRESHOLD(0.08)` 미만이면 `null` 반환 (감지 실패)
- 반환: `{ x, y, width, height, label, score }` 또는 `null`

**`loadAlphaMap(imageUrl, size)`**

이미지 URL에서 알파맵 로드 (브라우저 Canvas API 사용):
- Image를 Canvas에 그린 뒤 `getImageData`로 픽셀 데이터 추출
- `calculateAlphaMap`으로 Float32Array 변환

**`getCropPosition(imageWidth, imageHeight, config)`** (레거시)
- 알파맵 없이 고정 위치(우하단) 반환. 하위 호환용.

---

### blendModes.js — `applyCrop(imageData, alphaMap, position)`

알파맵 기반 블렌딩으로 크롭 영역 픽셀 복원.

**알고리즘** (각 픽셀):
1. `alpha = alphaMap[idx]`
2. `alpha < ALPHA_THRESHOLD(0.002)` → 스킵 (투명 픽셀)
3. `alpha = min(alpha, MAX_ALPHA(0.99))` — 완전 불투명 방지
4. 원본 복원 공식: `original = (blended - alpha × LOGO_VALUE) / (1 - alpha)`
   - `LOGO_VALUE = 255` (로고가 흰색이라는 가정)
5. 결과를 0~255로 clamp 후 적용

이 알고리즘은 "흰색 로고가 알파 블렌딩으로 합성된 경우" 역산으로 원본 픽셀을 복원하는 방식이다.

---

### cropWorker.js — Web Worker 진입점

`self.onmessage` 수신:
- 입력 메시지: `{ width, height, data (ArrayBuffer), alphaMap (Float32Array), position }`
- `Uint8ClampedArray`로 변환 후 `ImageData` 생성
- `applyCrop` 실행 (인플레이스 수정)
- `self.postMessage({ width, height, data: imageData.data.buffer }, [imageData.data.buffer])`로 Transferable 반환

---

## 핵심 워크플로우

```
1. 에피소드 선택 → getEpisodes → loadPrompts(promptsPath)
2. 이미지 폴더 선택 (watchFolder) → startWatch 또는 scanFolder
3. 이미지 로드 → readImageBase64
4. 크롭 위치 감지 → detectCropPosition (또는 수동 지정)
5. Web Worker로 크롭 적용 → cropWorker.postMessage
6. 결과 저장 → saveCroppedImage 또는 saveImageBuffer
7. 진행 상태 저장 → saveProgress
```
