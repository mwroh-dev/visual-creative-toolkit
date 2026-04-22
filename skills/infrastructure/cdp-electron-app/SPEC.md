# cdp-electron-app — 기능 명세 (SPEC)

## 개요

Chrome DevTools Protocol(CDP)을 통해 외부 Electron 앱(영상 제작 툴)의 렌더러 프로세스에 JS를 주입해 자동화한다. 별도 UI 없이 CDP 연결만으로 동작하는 스크립트 모음이며, 크게 **Actions(조작)**, **Queries(조회)**, **Debug(디버그)** 3개 카테고리로 구분된다.

---

## 실행 방식

```
agent-browser eval scripts/actions/click-complete.js
agent-browser eval --stdin < scripts/queries/get-clip-data.js
```

- 대상 앱을 `--remote-debugging-port=PORT`로 실행한 뒤 CDP로 연결
- `CDP_PORT` 환경변수로 포트 지정 (기본값 9222)
- 각 스크립트는 `Runtime.evaluate`로 렌더러 컨텍스트에서 실행되며, 마지막 표현식 값이 반환된다
- `process.env.VOICE_NAME` 등 환경 변수는 실행 전 호스트 도구가 스크립트에 치환해 주입

---

## Actions — 조작 스크립트

### 클릭 계열

**`click-complete.js`**
- 목적: "Done" 버튼 클릭
- 반환: `boolean` (클릭 성공 여부)
- 동작: 텍스트가 정확히 `Done`이고 너비 50~150px, 높이 25~50px인 첫 번째 요소에 `element.click()` 호출

**`click-confirm.js`**
- 목적: 다이얼로그 "OK" 버튼 클릭
- 반환: `boolean`
- 동작: 텍스트 `OK`, 너비 50~150, 높이 25~50; `element.click()`

**`click-next.js`**
- 목적: 마법사/모달에서 "Next" 버튼 클릭
- 반환: `boolean`
- 동작: 텍스트 `Next`, 너비 50~200, 높이 20~60

**`click-reset.js`**
- 목적: AI 보이스 모달에서 "Reset" 클릭
- 반환: `boolean`
- 동작: 텍스트 `Reset`, 너비 0~100

**`click-favorites.js`**
- 목적: AI 보이스 설정 모달에서 "Favorites" 탭 클릭
- 반환: `boolean`
- 동작: 텍스트 `Favorites`, `offsetWidth` 0 초과 100 미만

**`click-new-project-item.js`**
- 목적: 새 프로젝트 모달에서 특정 메뉴 항목 클릭 (예: "Create Video from Text")
- 반환: `'clicked: {항목명}'` 또는 에러 문자열
- 동작: `.ReactModal__Content` 존재 확인 후, 지정된 텍스트와 정확히 일치하는 `div` 클릭. 스크립트 상단 `TARGET_TEXT` 변수 수정 필요.

**`click-template-menu.js`**
- 목적: 상단 툴바 "Templates" 탭 활성화 및 템플릿 서브패널 열기
- 반환: 상태 설명 문자열 (이미 열려 있음 / 새로 열었음 / 에러)
- 동작 2단계:
  1. `button.toolbar-left-button` 중 텍스트 `Templates`인 버튼이 비활성이면 마우스 이벤트로 클릭
  2. `.template-panel`이 없으면, 서브툴바 내 `top` 70~110px, `left` < 100px 위치의 `Templates` 텍스트 요소를 마우스 이벤트로 클릭

**`click-apply-template.js`**
- 목적: "Apply" 버튼 클릭 (선택된 클립에 템플릿 적용)
- 반환: 성공 문자열 또는 에러 문자열
- 동작: 자식 없는 leaf 요소 중 텍스트 `Apply`, 너비 > 50, 높이 > 20 탐색. 부모 className에 `disabled` 포함 시 스킵. 합성 마우스 이벤트(`mousedown`/`mouseup`/`click`) 사용.

**`click-voice-edit.js`**
- 목적: 선택된 클립의 "Edit Voice" 플로팅 메뉴 클릭 → 보이스 편집 모달 열기
- 반환: 성공/에러 문자열
- 동작: `.context-floating-menu-button` 중 텍스트 `Edit Voice` 요소를 합성 마우스 이벤트로 클릭

**`click-voice-name.js`**
- 목적: 보이스 모달에서 특정 이름의 보이스 선택
- 반환: `'selected: {이름}'` 또는 에러
- 동작: 전역 스캔, 텍스트 정확 일치, 너비 20~100, 높이 10~40. 스크립트 상단 `TARGET_NAME` 변수 수정 필요.

**`click-target-voice.js`**
- 목적: 즐겨찾기 목록에서 특정 보이스 행 클릭
- 반환: `boolean`
- 동작: `click-voice-name.js`와 동일 패턴. `TARGET_VOICE_NAME`은 환경변수 또는 스크립트 내 상수로 지정.

**`open-voice-modal.js`**
- 목적: 현재 보이스 표시 영역 클릭 → 보이스 모달 열기
- 반환: `boolean`
- 동작: className에 특정 styled-components 해시 클래스명 포함 + `offsetWidth > 0` 인 `div` 클릭. 클래스명 변경 시 가장 먼저 깨지는 스크립트.

### 값 입력 계열

**`set-textarea.js`**
- 목적: React controlled 텍스트에어리어에 스크립트 텍스트 입력
- 반환: `'done: N chars'` 또는 에러
- 동작: `document.querySelectorAll('textarea')[TEXTAREA_INDEX]` 선택. native `HTMLTextAreaElement.prototype.value` setter로 값 설정 후 `input`, `change` 이벤트 dispatch. 기본 `TEXTAREA_INDEX = 1` (메인 스크립트 필드).

**`set-speed.js`**
- 목적: AI 보이스 속도 슬라이더를 −5~+5 논리값으로 설정
- 반환: 설정된 속도 정보 문자열 또는 에러
- 동작: `TARGET_SPEED + 5`를 도트 인덱스로 변환 (−5→0, 0→5, +5→10). 슬라이더 레일(`[class*="slider"]`) 위에서 해당 위치의 `clientX` 계산 후 마우스 이벤트 dispatch.

### 선택/체크박스 계열

**`check-clips-by-text.js`**
- 목적: 특정 텍스트를 포함하는 클립의 체크박스를 체크
- 반환: `{ search, matched, actions }` JSON 문자열
- 동작:
  1. `.word-wrapper` 요소의 React Fiber(`__reactInternalInstance$*`) 탐색으로 단어 텍스트와 `globalClipIndex` 추출
  2. 클립별 텍스트를 합친 `clipTexts` 맵 생성
  3. `button[role="checkbox"]`를 DOM 순서로 나열, `.clip-wrapper` 부모를 통해 클립 텍스트와 연결
  4. `SEARCH_TEXT` 포함 클립 중 미체크 항목에 합성 마우스 이벤트로 체크. 스크립트 상단 `SEARCH_TEXT` 수정 필요.

**`select-clips-by-number.js`**
- 목적: 번호 범위로 클립 선택 (컨텍스트 메뉴 "Select by Clip Number" 서브메뉴 사용)
- 반환: `'OK: selected ranges=…'` 또는 에러
- 동작: `[role="menuitem"]` 중 `Clip Number` 텍스트 포함 항목을 클릭 후, `input[placeholder]`에 `CLIP_RANGES` 값(예: `'1-2, 5-6'`) 입력. native setter + `input`/`change` 이벤트 + Enter 키이벤트로 확정.

**`select-template.js`**
- 목적: 열린 템플릿 패널에서 N번째 템플릿 카드 선택
- 반환: `'selected template X of Y'` 또는 에러
- 동작: `.template-thumbnail` 목록에서 `TARGET_INDEX`(1-based) 항목 선택. 뷰포트 밖이면 `scrollIntoView` 후 `document.elementFromPoint`로 실제 히트 요소 확인 뒤 마우스 이벤트 전달.

**`uncheck-all-clips.js`**
- 목적: 체크된 모든 클립 체크박스 해제
- 반환: `'unchecked N clips (total: M)'`
- 동작: `aria-checked === 'true'`인 `button[role="checkbox"]` 전체에 합성 마우스 이벤트.

---

## Queries — 조회 스크립트

### 상태 감지

**`check-tts-creation.js`**
- 목적: TTS/영상 생성 모달 진행 상태 감지
- 반환: `'GENERATING'` | `'COMPLETE'` | `'UNKNOWN'`
- 동작: `.ReactModal__Content`에 in-progress 상태 텍스트 → `GENERATING`. `<p>`, `input[type="checkbox"]`, 또는 body에 completion 텍스트 존재 → `COMPLETE`. **주의**: 이 스크립트는 초기 TTS 생성(신규 프로젝트 흐름) 감지용. 보이스 변경 TTS 재생성에는 사용하지 않는다.

**`check-progress-dock.js`**
- 목적: `.progress-dock` UI에서 비동기 작업 진행 상태 조회
- 반환: `'IDLE'` | `'BUSY:N/M'` | `'DONE:N/M'` | `'FAIL:N/M/F'`
- 동작: `.progress-dock`이 없거나 `height === 0`이면 `IDLE`. textContent에서 숫자를 정규식으로 추출. completion 텍스트 포함 시 `DONE`, 그 외는 `BUSY`. **주의**: 이 스크립트는 보이스 변경 TTS 재생성 감지용. 초기 TTS 생성에는 사용하지 않는다.

### 데이터 추출

**`get-clip-data.js`**
- 목적: 전체 클립의 React props 기반 메타데이터 추출
- 반환: JSON 배열 — 각 항목: `clipIndex`, `clipId`, `sceneId`, `startPosition`, `wordCount`, `assetIds`, `captionMode`, `backgroundId`
- 동작: `.word-wrapper` 요소에서 React Fiber 탐색으로 `mp.clip`, `mp.globalClip` 프롭 추출. 클립당 첫 번째 단어만 사용해 중복 제거.

**`get-clip-voices.js`**
- 목적: 각 클립에 적용된 보이스 이름 추출
- 반환: `['clip0: 이름', 'clip1: 이름', ...]` JSON 배열
- 동작: styled-components 해시 클래스명(`{app-specific-hash}`)을 포함하는 자식 없는 요소 중 `offsetWidth > 0`인 것을 DOM 순서로 수집. 클래스명 변경 시 깨짐.

**`get-word-timing.js`**
- 목적: 모든 클립의 단어 단위 타이밍 전체 추출
- 반환: JSON 배열 — 각 항목: `clipIndex`, `wordIndexInClip`, `wordId`, `text`(또는 `[pause]`), `type`, `timelineStart`, `duration`, `originalDuration`, `originalStartTime`, `playbackRate`
- 동작: React Fiber 탐색. `type` 값: 0=일반 단어, 1=일시정지, 2=클립 끝 마커
- **주의**: `__reactFiber` 또는 `__reactInternalInstance` prefix를 사용. React 버전에 따라 키 이름이 다름.

**`get-speed-value.js`**
- 목적: 현재 속도 설정값 UI에서 읽기
- 반환: 일치한 요소들의 텍스트+크기 정보 (여러 줄 가능)
- 동작: 텍스트에 speed label 포함, 길이 15 미만, 너비 30~120, 높이 15~35 요소 수집

**`get-checkbox-states.js`**
- 목적: 모든 클립 체크박스의 체크 상태 조회
- 반환: `[{ clipIndex: N, checked: boolean }]` JSON 배열
- 동작: `button[role="checkbox"]` DOM 순서 기준 인덱스

**`get-modal-content.js`**
- 목적: 열린 모달의 텍스트 내용 디버그 출력
- 반환: `'no modal open'` 또는 `'TAG | 텍스트 (≤60자) | WxH'` 행들
- 동작: `.ReactModal__Content` 내 leaf 요소(자식 없음, 비어 있지 않음, 크기 > 0)

**`find-split-targets.js`**
- 목적: 지정 길이(기본 5.5초)를 초과하는 클립에서 분할 지점 단어 탐색
- 반환: JSON 배열 — 각 항목: `clipIndex`, `clipTotalDuration`, `splitAfterWord`, `wordId`, `domId`, `allWords`(전체 텍스트)
- 동작: React Fiber로 단어 duration 누계. `type === 0`(일반 단어)만 분할 후보. 분할 우선 규칙: ① 문장 끝 마침표 ② grammatical function words (접속사/후치사류). `MAX_DURATION` 상수 수정 가능.

---

## AppleScript — save-as-to-folder.applescript

**목적**: macOS "Save As" 시트 자동화 — 파일명 설정, 폴더 이동, 저장, 교체 확인까지 처리

**플레이스홀더** (실행 전 `sed`로 치환):
- `__FOLDER__`: 저장할 폴더 절대 경로
- `__FILENAME__`: 저장할 파일명
- `__APP_NAME__`: 앱 프로세스 이름

**동작 순서**:
1. `open -a` + frontmost 폴링으로 대상 앱 포커스 확보 (최대 60초)
2. 메인 윈도우에서 Save 시트 확인 (없으면 `save_dialog_not_open` 에러)
3. "Save As:" 필드에 `__FILENAME__` 입력
4. `Cmd+Shift+G`로 "Go to Folder" 시트 열기
5. 폴더 경로 입력 후 Enter — 값 검증(붙여넣기가 아닌 `set value` 사용)
6. Enter로 폴더 이동 확인, 내부 시트 닫힘 확인
7. 외부 Save 시트의 "Save" 버튼 클릭
8. "Replace" 중첩 시트가 나타나면 자동 클릭
9. Save 시트가 닫혔는지 최종 확인

**반환**: `'OK: saved {파일명}'` 또는 단계별 에러 문자열

---

## Debug 스크립트 (inspect-*)

| 파일 | 목적 |
|------|------|
| `inspect-all-buttons.js` | 페이지 내 모든 버튼 요소와 텍스트/크기 목록 출력 |
| `inspect-slider.js` | 슬라이더 관련 요소 구조 출력 |
| `inspect-speed-label.js` | 속도 레이블 요소 탐색 및 구조 출력 |
| `inspect-word-fiber.js` | 단어 React Fiber 내부 구조 덤프 (fiber 키 이름 확인용) |

디버그 스크립트는 운영 흐름에 사용하지 않는다. 셀렉터 깨짐 또는 앱 업데이트 후 구조 변화 파악용.
