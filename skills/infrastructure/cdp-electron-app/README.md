# cdp-electron-app

CDP로 영상 편집 Electron 앱의 렌더러 프로세스를 제어하는 자동화 스크립트 모음.

## 사전 준비

- macOS (저장 다이얼로그 처리에 AppleScript 필요)
- 대상 Electron 앱이 `--remote-debugging-port=9222` 옵션으로 실행 중일 것
  (앱의 실제 디버그 포트에 맞춰 `CDP_PORT`를 설정)
- Node.js >= 18

## 설정

```bash
export CDP_PORT=9222        # Electron 앱의 디버그 포트와 일치시킬 것
export VOICE_NAME="voice-display-name-in-ui"  # click-target-voice.js에서 사용
```

## 스크립트 분류

### actions/ — 앱에서 명령 실행

| 스크립트 | 동작 |
|----------|------|
| `set-textarea.js` | React synthetic event dispatch를 통해 contenteditable 요소에 텍스트 주입 |
| `click-voice-edit.js` | 음성 변경 UI 패널 열기 |
| `click-target-voice.js` | 음성 목록에서 특정 항목 클릭 (VOICE_NAME으로 설정) |
| `open-voice-modal.js` | 음성 선택 모달 열기 |
| `select-clips-by-number.js` | 인덱스 범위로 클립 선택 (start, end를 CLI 인자로 전달) |
| `set-speed.js` | 선택된 클립의 재생 속도 설정 |
| `click-complete.js` / `click-confirm.js` / `click-next.js` | 다이얼로그 확인 버튼 클릭 |
| `uncheck-all-clips.js` | 모든 클립 체크박스 해제 |
| `click-favorites.js` | 즐겨찾기 탭으로 이동 |
| `click-new-project-item.js` | 새 프로젝트 항목 생성 |
| `click-reset.js` | 현재 다이얼로그/상태 초기화 |
| `check-clips-by-text.js` | 텍스트 패턴과 일치하는 클립 선택 |
| `click-apply-template.js` / `select-template.js` / `click-template-menu.js` | 템플릿 관련 작업 |

### queries/ — 앱 상태 읽기

| 스크립트 | 동작 |
|----------|------|
| `check-tts-creation.js` | TTS 초기 생성 완료 감지 (DOM: 문단/체크박스 존재 여부) |
| `check-progress-dock.js` | 음성 변경 TTS 진행 상태 polling (IDLE/BUSY:N/M/DONE/FAIL 반환) |
| `find-split-targets.js` | 5.5초 초과 클립에서 문장 종결 기준 분할 지점 목록 반환 |
| `get-word-timing.js` | 단어 단위 타임라인 데이터 추출 (start ms, duration ms, playbackRate) |
| `get-clip-data.js` | 현재 프로젝트의 전체 클립 데이터 배열 |
| `get-clip-voices.js` | 클립별 음성 배정 정보 |
| `get-checkbox-states.js` | 현재 체크된 클립 목록 |
| `get-modal-content.js` | 현재 표시 중인 모달의 텍스트 내용 |
| `get-speed-value.js` | 현재 속도 설정값 |

### debug/ — 앱 내부 구조 분석

| 스크립트 | 동작 |
|----------|------|
| `inspect-all-buttons.js` | 모든 버튼 요소를 텍스트·속성과 함께 덤프 |
| `inspect-slider.js` | 슬라이더 요소 속성 분석 |
| `inspect-speed-label.js` | 속도 레이블 요소 읽기 |
| `inspect-word-fiber.js` | 단어 단위 데이터 접근을 위한 React Fiber 내부 탐색 |

## 스크립트 실행

```bash
# 예시: 전체 클립 데이터 가져오기
node scripts/queries/get-clip-data.js

# 예시: 1~10번 클립 선택
node scripts/actions/select-clips-by-number.js 1 10

# 예시: TTS 진행 상태 확인 (음성 변경 모드)
node scripts/queries/check-progress-dock.js
# 출력: IDLE | BUSY:42/248 | DONE | FAIL
```

## 중요: TTS 감지 방식 구분

두 가지 감지 방법을 혼용하지 마세요:
- **초기 TTS 생성** → `check-tts-creation.js` 사용
- **음성 변경 TTS** → `check-progress-dock.js` 사용

이 둘은 서로 다른 UI 상태를 감지하므로, 혼용하면 false positive/negative가 발생합니다.
