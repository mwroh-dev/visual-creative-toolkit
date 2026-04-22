# audio-subtitle-sync — 기능 명세 (SPEC)

## 앱 개요

Electron + React 기반 데스크톱 앱. TTS로 생성된 MP3 파일과 스크립트 텍스트를 받아, Aeneas 강제 정렬로 단어 단위 SRT 자막을 생성하고, 수동 검토 후 하나의 파일로 병합 내보내기까지 4단계로 진행한다.

윈도우 크기는 최소 1200×700, 기본 1400×900. 타이틀 바는 macOS hiddenInset 스타일 (드래그 영역 포함). 배경색 `#09090b` (다크). 개발 모드에서는 Vite dev server URL로 로드하고 DevTools를 자동으로 열고, 프로덕션에서는 빌드된 `dist/index.html`을 로드한다.

---

## UI 상태 머신 (4 Phase)

앱 전체는 `currentPhase` (1~4) 하나로 화면 전환을 제어한다. 헤더에는 Phase N/4 텍스트와 4개 도트 인디케이터가 표시되고, 완료된 Phase는 활성 색상으로 채워진다.

```
Phase 1 (Upload) → Phase 2 (Review) → Phase 3 (Merge) → Phase 4 (Final)
```

---

## Phase 1 — Upload

**진입 조건**: 앱 시작 시 기본값.

**사용자 액션**:
1. 프로젝트 폴더 선택 (버튼 클릭 → 폴더 선택 다이얼로그)
2. MP3 파일 추가 (버튼 클릭 → 다중 파일 선택 다이얼로그, 또는 드래그앤드롭)
3. 각 MP3에 대응하는 스크립트 텍스트 입력
4. "SRT 생성 시작" 버튼 → Phase 2로 전환

**폴더 선택 동작**: 폴더를 선택하면 즉시 하위에 6개 디렉토리를 생성한다: `original_mp3s/`, `original_scripts/`, `draft_srts/`, `reviewed_srts/`, `merged/`, `final/`. 생성 실패 시 에러 상태를 표시한다.

**파일 추가 동작**: 각 MP3 파일에 대해 파일명(basename)과 오디오 길이(ffprobe로 초 단위)를 가져와 파일 목록에 추가한다. 파일 목록은 파일명 기준 알파벳 오름차순으로 자동 정렬된다.

**스크립트 입력 유효성**: 각 MP3의 script 필드가 공백이 아닌 텍스트를 포함해야만 "SRT 생성 시작"이 활성화된다. 하나라도 비어 있으면 비활성.

**SRT 생성 시작 흐름**:
1. 모든 MP3 파일을 `original_mp3s/`로 복사
2. 스크립트 텍스트를 `original_scripts/<파일명>.txt`로 저장 (`.mp3` → `.txt` 치환)
3. `project.json` 현재 상태 저장
4. 각 MP3에 대해 Aeneas SRT 생성 순차 실행 → `draft_srts/<파일명>.srt` 출력
5. 하나라도 실패하면 에러 표시하고 중단
6. 전체 성공 시 `currentPhase = 2`, `currentReviewIndex = 0`으로 전환

---

## Phase 2 — Review

**진입 조건**: Phase 1에서 SRT 생성 완료.

**목적**: Aeneas가 생성한 draft SRT를 파일별로 순서대로 수동 검토/수정.

**동작 흐름**:
1. `currentReviewIndex` 번째 MP3의 draft SRT를 `draft_srts/`에서 로드
2. 이전에 검토한 파일이 있으면 `reviewed_srts/`에서 로드 (재검토 지원)
3. 오디오 플레이어로 해당 MP3를 재생하면서 자막 타이밍 확인/수정
4. "다음" 버튼 → 현재 자막을 `reviewed_srts/<파일명>.srt`로 저장 후 다음 파일로
5. 마지막 파일 완료 시 `currentPhase = 3`으로 전환

**자막 편집**: 각 자막 항목의 시작/종료 시간과 텍스트를 수정할 수 있다. 저장 시 인덱스를 1부터 재부여한다.

**오디오 플레이어 동작**: MP3를 IPC로 base64 문자열로 읽어온 뒤, Blob URL로 변환해 Howler.js로 재생한다. 파일 교체 시 이전 Howl 인스턴스를 unload하고 Blob URL을 revoke한다. 재생 중에는 requestAnimationFrame으로 `currentTime`을 갱신한다.

**seek 동작**: 0~duration 범위로 clamp한다. 범위 밖 값은 무시.

---

## Phase 3 — Merge

**진입 조건**: Phase 2에서 모든 파일 검토 완료.

**동작 흐름**:
1. 파일 목록을 파일명 기준 알파벳 오름차순으로 정렬
2. 정렬된 순서로 `original_mp3s/` 경로 배열을 만들고 FFmpeg concat으로 `merged/merged.mp3` 생성
3. 각 파일의 reviewed SRT를 순서대로 읽고, 각 자막의 시작/종료 시간에 이전 파일들의 총 재생 길이를 누적 더해 offset 적용
4. 모든 자막을 하나로 합쳐 인덱스 재부여 후 `merged/merged.srt`로 저장
5. 성공 시 `currentPhase = 4`로 전환

**FFmpeg concat 방식**: concat demuxer 사용. 입력 파일 목록을 임시 `concat_list.txt`에 `file 'path'` 형식으로 기록한 뒤 실행하고, 완료 후 임시 파일 삭제. 스트림 재인코딩 없이 `-c copy` 사용.

---

## Phase 4 — Final

**진입 조건**: Phase 3에서 병합 완료.

**목적**: `merged/merged.mp3` + `merged/merged.srt`를 함께 재생하며 최종 자막을 검토하고 `final/final.srt`로 저장.

**동작 흐름**:
1. `merged/merged.srt`와 `merged/merged.mp3` 로드
2. 오디오 재생하며 자막 오버레이로 확인 및 최종 수정
3. "저장" → 인덱스 재부여 후 `final/final.srt`로 출력
4. "Finder에서 열기" → macOS Finder에서 `final/` 폴더 하이라이트

---

## IPC 핸들러 명세

> 모든 핸들러는 `contextBridge`를 통해 `window.electronAPI` 네임스페이스로 렌더러에 노출된다.

### 다이얼로그

**`selectFolder()`**
- 반환: `string | null` (선택된 폴더 경로, 취소 시 `null`)
- 동작: macOS 폴더 선택 다이얼로그. `openDirectory`, `createDirectory` 속성 활성화.
- 제목: `'프로젝트 폴더 선택'`

**`selectFiles()`**
- 반환: `string[]` (선택된 MP3 경로 배열, 취소 시 빈 배열)
- 동작: 파일 선택 다이얼로그. 다중 선택 허용. 필터: `MP3 Files (*.mp3)`.
- 제목: `'MP3 파일 선택'`

### 파일 시스템

**`createProjectStructure(projectPath)`**
- 반환: `boolean` (항상 `true`, 실패 시 throw)
- 동작: `projectPath` 아래 `original_mp3s`, `original_scripts`, `draft_srts`, `reviewed_srts`, `merged`, `final` 6개 디렉토리를 `recursive: true`로 생성.

**`copyFile(src, dest)`**
- 반환: `boolean`
- 동작: `src` → `dest`로 파일 복사.

**`writeFile(filePath, content)`**
- 반환: `boolean`
- 동작: `filePath`에 `content`를 UTF-8로 쓰기. 기존 파일 덮어쓰기.

**`readFile(filePath)`**
- 반환: `string | null` (파일 없거나 읽기 실패 시 `null`)
- 동작: UTF-8로 파일 읽기. 존재하지 않는 파일은 에러 throw하지 않고 `null` 반환.

**`exists(filePath)`**
- 반환: `boolean`
- 동작: `fs.access`로 파일/디렉토리 존재 여부 확인. 에러 시 `false`.

**`getAudioDuration(filePath)`**
- 반환: `number` (초 단위 소수점, 실패 시 `0`)
- 동작: `ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1`로 파싱.

### Aeneas & FFmpeg

**`generateSRT(audioPath, scriptPath, outputPath, language?)`**
- 반환: `{ success: boolean; error?: string }`
- 동작: `python3 -m aeneas.tools.execute_task` 실행. 파라미터: `task_language={language}|is_text_type=plain|os_task_file_format=srt`. `language` 기본값: `'eng'`.
- 실패 시 `success: false, error: String(error)` 반환. throw하지 않음.

**`mergeMP3(inputFiles, outputPath)`**
- 반환: `{ success: boolean; error?: string }`
- 동작: `outputPath` 디렉토리에 `concat_list.txt` 생성 → `ffmpeg -y -f concat -safe 0 -i ... -c copy` 실행 → 임시 파일 삭제.
- 실패 시 `success: false, error: String(error)` 반환.

### 경로 & 오디오

**`pathJoin(...segments)`**
- 반환: `string` (OS 네이티브 경로 구분자로 결합된 경로)

**`pathBasename(filePath, ext?)`**
- 반환: `string` (경로의 파일명 부분)

**`readAudioFile(filePath)`**
- 반환: `string | null` (base64 인코딩된 MP3, 실패 시 `null`)
- 동작: 파일을 Buffer로 읽어 `toString('base64')` 변환.

**`showInFolder(filePath)`**
- 반환: `boolean`
- 동작: macOS Finder에서 해당 파일/폴더를 하이라이트하여 열기.

---

## 데이터 모델

### MP3File
- `id`: 고유 식별자 (nanoid 생성)
- `filename`: 파일명 (basename만)
- `filepath`: 원본 전체 경로
- `script`: 스크립트 텍스트 (사용자 입력)
- `scriptEntered`: script가 공백이 아닌 텍스트를 포함하면 `true`
- `duration`: 재생 길이(초)
- `size`: 파일 크기 (현재 0으로 초기화, 미사용)
- `status`: `'pending'` → `'draft'` → `'reviewed'` → `'merged'`

### Subtitle
- `index`: 자막 번호 (1-based)
- `startTime`: 시작 시각 (초, 소수점)
- `endTime`: 종료 시각 (초, 소수점)
- `text`: 자막 텍스트

### ProjectData (project.json)
- `projectPath`, `mp3Files`, `createdAt` (ISO 문자열), `currentPhase`, `currentReviewIndex`

---

## SRT 파싱/직렬화 규칙

**파싱**: 빈 줄 두 개 이상(`\n\n+`)으로 블록 분리. 각 블록에서 첫 줄=인덱스(숫자), 둘째 줄=타임코드(`HH:MM:SS,mmm --> HH:MM:SS,mmm`), 나머지=텍스트. 인덱스가 숫자가 아니거나 타임코드 매칭 실패 시 해당 블록 스킵.

**시간 포맷**: `HH:MM:SS,mmm` (시·분·초 2자리, 밀리초 3자리). 내부 표현은 초 단위 부동소수점.

**직렬화**: `인덱스\nHH:MM:SS,mmm --> HH:MM:SS,mmm\n텍스트` 블록을 `\n\n`으로 결합. 저장 전 반드시 `reindexSubtitles`로 인덱스 재부여.
