# cdp-electron-app — 설계 규칙 (RULE)

## R1. TTS 감지 스크립트 혼용 금지

두 가지 TTS 완료 감지 방법은 각각 다른 시나리오에만 사용한다.

| 시나리오 | 사용 스크립트 |
|---------|-------------|
| 초기 TTS 생성 (신규 프로젝트 흐름) | `check-tts-creation.js` — DOM 스냅샷 방식 (`ReactModal__Content` 내 키워드 확인) |
| 보이스 변경 후 TTS 재생성 | `check-progress-dock.js` — `.progress-dock` 폴링 방식 (`IDLE/BUSY/DONE/FAIL`) |

두 스크립트의 감지 원리가 다르기 때문에 잘못 교차 사용하면 완료 신호를 놓치거나 영구 대기 상태에 빠진다.

## R2. React Fiber 접근 키 이름 우선순위

단어/클립 데이터를 React 내부 상태에서 읽을 때 DOM 요소에서 `__reactFiber` 접두사 키를 먼저 찾고, 없으면 `__reactInternalInstance` 접두사 키를 찾는다. React 17 이하는 `__reactInternalInstance$...`, React 18 이상은 `__reactFiber$...` 형식을 사용한다. 앱 업데이트 후 Fiber 탐색이 깨지면 `inspect-word-fiber.js`로 현재 키 이름을 먼저 확인한다.

```js
// 탐색 순서
const key = Object.keys(element).find(k =>
  k.startsWith('__reactFiber') || k.startsWith('__reactInternalInstance')
)
```

## R3. Fiber 탐색 깊이는 최대 5레벨

`fiber.return`으로 부모를 탐색할 때 최대 5단계로 제한한다. 무한 루프나 최상위 fiber 순환 참조를 방지하기 위함이다. 5레벨 내에서 필요한 props(`globalClipIndex`, `word`, `mp.clip` 등)를 못 찾으면 해당 요소는 스킵한다.

## R4. 체크박스 DOM 순서가 globalClipIndex와 일치한다고 가정

`button[role="checkbox"]`의 DOM 순서가 React의 `globalClipIndex`와 일치한다는 가정 하에 인덱스를 매핑한다. 앱 UI가 가상화(virtualized list)로 변경되면 이 가정이 깨진다. 변경 의심 시 `get-checkbox-states.js`와 `get-clip-data.js`를 동시에 실행해 인덱스가 일치하는지 확인한다.

## R5. 합성 마우스 이벤트 순서 고정

React가 `element.click()`에 반응하지 않는 경우가 있어, 클릭 시 `mousedown` → `mouseup` → `click` 순서로 세 이벤트를 모두 dispatch한다. 이벤트 생성 시 `clientX`/`clientY`를 요소 중앙 좌표로 설정한다. 단순 `element.click()`만 사용하는 일부 스크립트는 대상 요소가 React synthetic event를 사용하지 않을 때만 유효하다.

```js
const rect = el.getBoundingClientRect()
const cx = rect.left + rect.width / 2
const cy = rect.top + rect.height / 2
;['mousedown', 'mouseup', 'click'].forEach(type => {
  el.dispatchEvent(new MouseEvent(type, { bubbles: true, clientX: cx, clientY: cy }))
})
```

## R6. React controlled input 값 변경은 native setter 경유

React는 `input.value = '...'`를 직접 설정하면 상태 변경으로 인식하지 않는다. native setter를 프로토타입에서 직접 가져와 사용한 뒤 `input`, `change` 이벤트를 dispatch해야 React 상태가 갱신된다.

```js
const nativeInputSetter = Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, 'value').set
nativeInputSetter.call(input, value)
input.dispatchEvent(new Event('input', { bubbles: true }))
input.dispatchEvent(new Event('change', { bubbles: true }))
```

텍스트에어리어는 `HTMLTextAreaElement.prototype.value` setter를 사용한다.

## R7. 스타일드 컴포넌트 해시 클래스는 가장 먼저 깨진다

`open-voice-modal.js`의 `{app-specific-hash-1}`, `get-clip-voices.js`의 `{app-specific-hash-2}` 같은 해시 클래스는 앱 빌드가 바뀔 때마다 바뀔 수 있다. 앱 업데이트 후 이 스크립트들이 가장 먼저 동작하지 않을 가능성이 높다. 대안: `inspect-all-buttons.js`로 버튼/요소 구조를 다시 파악하고 셀렉터를 갱신한다.

## R8. AppleScript 저장 시 clipboard 오염 없는 방식 사용

`save-as-to-folder.applescript`에서 폴더 경로를 Go to Folder 시트의 text field에 입력할 때, `set value of text field to folderPath` 방식을 사용한다. 클립보드를 통한 붙여넣기를 피해 실행 중인 사용자의 클립보드 내용을 보호한다. 단, 값 검증은 필드 값이 `TARGET_FOLDER` 경로를 포함하는지 문자열 비교로 확인한다.

## R9. Save 다이얼로그는 네이티브가 아닌 웹 렌더링

대상 Electron 앱의 저장 다이얼로그는 macOS 네이티브 시트가 아니라 웹으로 렌더된 UI다. 따라서 CDP로 직접 버튼을 클릭할 수 있다. AppleScript UI scripting(`click button`)은 파일명 input 필드에만 사용하고, 나머지 버튼 클릭은 CDP 스크립트로 처리한다.

## R10. 텍스트 + 크기 휴리스틱 셀렉터의 한계 인지

대부분의 클릭 스크립트는 정확한 CSS 셀렉터 대신 텍스트 + offsetWidth/Height 범위 휴리스틱을 사용한다. 이 방식은 앱 UI 텍스트가 고정된 경우에만 동작하며, 앱 UI 레이아웃 변경 시 너비/높이 범위가 맞지 않아 오탐/미탐이 발생할 수 있다. 각 스크립트의 상수(`TARGET_TEXT`, 크기 범위)는 앱 업데이트 후 `inspect-all-buttons.js`로 재검증한다.

## R11. 스크립트 상수는 실행 전 수정하거나 환경변수로 주입

`SEARCH_TEXT`, `TARGET_INDEX`, `TARGET_NAME`, `CLIP_RANGES`, `TARGET_SPEED` 등은 스크립트 상단에 상수로 선언된다. 범용 CLI 도구라면 실행 시 `sed`로 치환하거나, 호스트가 eval 전에 스크립트 텍스트를 수정해 주입한다. `VOICE_NAME`처럼 `process.env`를 참조하는 경우는 CDP 주입 전 호스트가 문자열 치환으로 처리해야 한다.

## R12. find-split-targets의 임계값 5.5초는 조정 가능

`MAX_DURATION = 5.5`는 대부분의 TTS 클립이 자연스럽게 읽히는 최대 길이 기준에서 설정됐다. 더 긴 클립을 허용하거나 더 촘촘한 분할이 필요할 경우 이 값을 조정한다. 분할 우선 규칙(sentence boundary → grammatical function words)은 특정 언어 특성에 맞춰 설계됐으며, 다른 언어 콘텐츠에는 별도 규칙이 필요하다.
