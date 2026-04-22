# cdp-web-automation — 설계 규칙 (RULE)

## R1. 이미지 완료 판정은 네트워크 idle이 아닌 DOM 폴링

웹 이미지 생성 앱의 상태 전환은 비동기적이고, `networkidle` 이벤트는 실제 이미지 렌더링 전에 발생한다. 완료 판정은 반드시 DOM 기반 폴링을 사용한다:
- 이미지 URL 안정 감지: 새 blob src 배열이 `STABLE_MS`(800ms) 동안 변화 없을 때
- `naturalWidth > 10` 조건으로 로딩 중인 이미지 제외

`data-state="idle"` 속성이 있으면 이를 추가로 활용할 수 있지만, blob URL 안정 판정이 기본 방식이다.

## R2. 제출 전 반드시 beforeSrcs 스냅샷

새 이미지 감지는 "제출 이전 blob URL" vs "제출 이후 blob URL" 차집합으로 계산한다. 스냅샷 없이 제출하면 이전 이미지와 새 이미지를 구분할 수 없어 오탐이 발생한다. 반드시 `submitPrompt` 직전에 `snapshotBlobSrcs`를 호출한다.

## R3. blob 이미지는 Canvas API로 추출

blob URL은 브라우저 컨텍스트 밖에서 직접 접근이 불가하다. `page.evaluate` 내에서 `<canvas>`를 생성하고 `ctx.drawImage(img, 0, 0)`으로 그린 뒤 `canvas.toDataURL('image/jpeg', 0.92)`로 변환해야 Node.js에서 저장할 수 있다. CORS 제한이 있는 경우 canvas taint 에러가 발생하므로, 앱이 동일 출처 이미지를 사용하는지 확인한다.

## R4. Subject 업로드 감지는 "Character" 라벨 존재 여부

Subject 업로드+분석 완료의 가장 신뢰할 수 있는 신호는 `hasSubject: true`, 즉 "Character" 또는 "캐릭터" 라벨 요소의 존재다. `isAnalyzing` 상태나 blob 이미지 수는 보조 지표이며, 완료 판정 기준으로 사용하지 않는다.

## R5. 분석 완료 후 Character 체크박스를 반드시 클릭

이미지 분석이 끝나도 Character 옵션이 자동 활성화되지 않을 수 있다. `isAnalyzing`이 `false`로 바뀐 직후 1초 대기 후 Character 체크박스/라벨을 명시적으로 클릭한다. 이 클릭을 빠뜨리면 이후 생성 이미지에 캐릭터 일관성이 적용되지 않는다.

## R6. React textarea는 native setter 경유

`cdp-image-gen-auto.js`의 프롬프트 입력도 `HTMLTextAreaElement.prototype.value` native setter + `input`/`change` 이벤트 패턴을 사용한다. 직접 `textarea.value = text`로 설정하면 React 상태가 갱신되지 않아 Submit 버튼이 비활성화 상태를 유지할 수 있다.

## R7. Subject 재업로드 전 반드시 프로젝트 탭 확인

`recover.sh`는 `isProjectPage: false`이면 재업로드를 시도하지 않고 즉시 에러로 종료한다. 잘못된 탭에 Subject를 업로드하면 원하는 프로젝트가 아닌 다른 탭에 적용되거나 업로드 자체가 실패한다.

## R8. Chrome은 파이프라인 스크립트가 관리

`run-image-gen-pipeline.sh`(파이프라인 오케스트레이터)가 Chrome을 `--remote-debugging-port`로 실행하고 포트를 관리한다. 수동으로 Chrome을 실행한 뒤 CDP 연결을 시도하면 포트 충돌이 발생할 수 있다. 로컬 개발/디버깅 시에는 기존 Chrome 세션의 포트(기본 9222)를 확인한 뒤 `--port` 인자를 맞춰 사용한다.

## R9. 프롬프트 배치는 빈 줄 단위 블록

`prompts.txt`의 프롬프트 구분자는 `\n\s*\n` (빈 줄 하나 이상). 한 블록이 하나의 씬에 해당한다. 블록 내에 줄바꿈이 있어도 하나의 프롬프트로 처리된다. 블록 순서가 씬 번호(`s1`, `s2`, ...)와 대응된다.

## R10. 이미지 생성 실패 시 해당 씬만 스킵하고 계속 진행

`waitForNewImages`가 `PROMPT_TIMEOUT`(90초) 안에 이미지를 얻지 못하면 `{ ok: false }` 반환. 이때 `totalFailed`에 카운트하고 다음 프롬프트로 진행한다. 전체 배치를 중단하지 않는다. 나중에 실패한 씬만 단일 프롬프트로 재실행할 수 있다.
