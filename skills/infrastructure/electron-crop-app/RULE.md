# electron-crop-app — 설계 규칙 (RULE)

## R1. 크롭 설정은 이미지 해상도 버킷 단위로 저장

같은 크기의 이미지(예: 전부 1024×1024)는 동일한 상대적 크롭 설정을 공유한다. 이미지 1장에 크롭 영역을 정의하면 같은 해상도 버킷 전체에 자동 적용된다. 설정은 JSON 사이드카 파일에 `{width}x{height}` 키로 저장한다. 해상도가 다른 이미지가 혼재하면 각 해상도마다 한 번씩 크롭 영역을 정의해야 한다.

## R2. 크롭은 Web Worker에서 실행

`applyCrop`은 이미지 전체 픽셀을 순회하는 작업이라 메인 스레드에서 실행 시 UI가 블로킹된다. `cropWorker.js`를 Web Worker로 생성하고 `ImageData.data.buffer`를 Transferable로 전달해 복사 없이 이동시킨다. 작업 완료 후 결과 buffer도 Transferable로 반환받는다.

```js
worker.postMessage({ width, height, data: imageData.data.buffer, alphaMap, position },
  [imageData.data.buffer]) // Transferable — 소유권 이전
```

## R3. 알파맵 블렌딩은 "흰색 로고" 가정 하에 역산

`LOGO_VALUE = 255`는 제거할 워터마크/로고가 흰색이라는 가정을 의미한다. 배경 복원 공식 `original = (blended - α × 255) / (1 - α)`은 흰색(255)과 배경이 α 비율로 선형 블렌딩됐을 때만 정확하다. 로고가 다른 색상이거나 비선형 합성이면 이 방식은 적합하지 않다.

## R4. ALPHA_THRESHOLD 0.002로 투명 픽셀 스킵

알파맵 값이 0.002 미만인 픽셀은 로고 영향이 거의 없는 영역이므로 블렌딩 계산을 건너뛴다. MAX_ALPHA 0.99로 상한을 두는 이유: α = 1.0이 되면 `(1 - α) = 0`으로 나눗셈 오류가 발생하기 때문이다.

## R5. Pearson 상관 감지 임계값 0.08

`DETECTION_THRESHOLD = 0.08` 미만의 상관 점수는 로고가 없다고 판단한다. 이 값이 너무 낮으면 오탐(로고 없는 위치에서 감지), 너무 높으면 미탐(희미한 로고 무시)이 발생한다. 이미지 생성 서비스가 바뀌거나 로고 투명도가 달라지면 이 임계값을 조정한다.

## R6. 후보 위치 탐색 순서 — BR이 기본값

`getCandidatePositions`에서 BR(우하단)을 첫 번째 후보로 탐색한다. Pearson 상관으로 모든 9개 위치를 비교하고 최고 점수 위치를 선택하므로, 실제로는 어떤 위치든 감지 가능하다. 그러나 감지 실패(`null` 반환) 시 폴백으로 레거시 `getCropPosition`을 사용하면 항상 BR 위치를 반환하므로, 서비스가 BR에 로고를 두는 경우에만 폴백이 의미 있다.

## R7. 폴더 감시 이벤트는 800ms 딜레이 후 처리

`fs.watch`의 `change` 이벤트는 파일이 완전히 쓰여지기 전에 발생할 수 있다. 800ms 딜레이 후 파일 존재 여부를 재확인하고, 존재하면 `new-image-detected` 이벤트를 전송한다. 딜레이가 짧으면 불완전한 파일을 처리할 위험이 있고, 길면 반응 속도가 느려진다.

## R8. 이미 존재하던 파일은 watch 이벤트에서 무시

`startWatch` 호출 시점의 파일 목록을 `existingFiles Set`에 저장한다. 이후 감지되는 파일이 Set에 있으면 스킵한다. 앱 시작 전부터 있던 파일을 "새 파일"로 오처리하는 것을 방지한다. Set에는 파일명만 저장하므로 동일 이름의 파일이 삭제됐다가 다시 추가되면 다시 감지하지 않는다.

## R9. selectWatchFolder와 selectFolder는 동일 핸들러

`preload.js`에서 `selectFolder`와 `selectWatchFolder`가 모두 `select-watch-folder` IPC 채널을 호출한다. 두 이름 모두 폴더 선택 다이얼로그를 열며 동일하게 동작한다. 별도 채널로 분리하지 않고 단순 별칭으로 유지한다.

## R10. 에피소드 구조는 ep{숫자} 명명 규칙 준수

`getEpisodes`는 `BASE_DIR` 아래에서 `/^ep\d+$/` 패턴에 일치하는 디렉토리만 에피소드로 인식한다. 각 에피소드는 `3-visual/image_prompts.json`을 가져야 프롬프트 기반 워크플로우가 동작한다. 폴더명이 규칙에 맞지 않으면 `getEpisodes`에서 보이지 않는다.

## R11. 이미지 저장 방식 선택 기준

| 상황 | 사용 API |
|------|---------|
| Canvas 크롭 결과 (base64 dataURL) | `saveCroppedImage` |
| Worker에서 받은 ArrayBuffer 결과 | `saveImageBuffer` |
| 원본 파일 그대로 복사 | `copyImage` |

`saveCroppedImage`는 `data:image/png;base64,` 헤더 제거 로직이 내장돼 있으므로, raw base64 문자열을 넘기면 오류가 발생한다.
