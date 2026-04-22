# cdp-web-automation — 기능 명세 (SPEC)

## 개요

Puppeteer-core + Chrome DevTools Protocol로 웹 이미지 생성 서비스를 자동화하는 스크립트 모음이다. 브라우저 확장 없이 이미 열려 있는 Chrome 탭에 연결해 동작한다. 3단계 흐름으로 구성된다.

```
① upload-subject (캐릭터 이미지 업로드)
    ↓
② auto (프롬프트 배치 제출 + 이미지 일괄 저장)
    ↓
③ check-subject / recover (실패 시 복구)
```

---

## 공통 연결 설정

- `CDP_PORT` 환경변수 (기본: `9222`) — Chrome 원격 디버깅 포트
- `TARGET_URL` 환경변수 — 대상 탭 URL 식별자. 설정 시 `page.url().includes(TARGET_URL)` 매칭, 미설정 시 `chrome://` 아닌 첫 번째 탭 사용
- `puppeteer.connect({ browserURL: 'http://127.0.0.1:{PORT}' })`로 연결. 연결 실패 시 오류 메시지 출력 후 종료.

---

## 스크립트 명세

### `cdp-image-gen-upload-subject.js`

**목적**: 캐릭터 레퍼런스 이미지(Subject)를 웹 이미지 생성 앱에 업로드하고 분석 완료까지 대기

**실행**:
```
node cdp-image-gen-upload-subject.js --subject <이미지경로> [--port 9250]
```

**종료 코드**: 0=성공, 1=실패

**동작 흐름**:
1. 인자 파싱: `--subject` (필수, 파일 존재 확인), `--port` (기본 9250)
2. Puppeteer로 Chrome 연결 → `TARGET_URL` 기준으로 대상 탭 선택
3. 동의 팝업 처리: "Agree" 또는 "동의" 버튼이 있으면 클릭하고 1초 대기 (없으면 무시)
4. 사이드바 열기: "Add Images" 또는 "이미지 추가" 버튼 클릭. 없으면 `keyboard_arrow_right` 아이콘 버튼으로 폴백. 2초 대기.
5. 파일 업로드: `waitForFileChooser` + "Upload Image" 버튼(또는 `input[type=file]`) 클릭을 동시에 실행. `fileChooser.accept([subjectPath])`로 파일 선택.
6. 분석 시작 감지: body text에 `analyzing` 또는 `분석` 포함 여부를 400ms 간격으로 폴링, 최대 15초 대기
7. 분석 완료 대기: 위 키워드가 사라질 때까지 최대 60초 폴링
8. "Character" 또는 "캐릭터" 체크박스/라벨 클릭으로 Subject 활성화. 1초 대기.
9. 성공 시 종료 코드 0, 실패/타임아웃 시 종료 코드 1

---

### `cdp-image-gen-auto.js`

**목적**: 프롬프트 목록을 배치로 제출하고 생성된 이미지를 로컬에 저장

**실행**:
```
node cdp-image-gen-auto.js <prompts.txt>
node cdp-image-gen-auto.js "단일 프롬프트 텍스트"
cat prompts.txt | node cdp-image-gen-auto.js
```

**출력**: `{output_dir}/web-image-gen-{YYYY-MM-DD}/` 폴더에 `s{씬번호}-{이미지번호}.jpg` 형식으로 저장

**타이밍 상수**:
| 상수 | 값 | 설명 |
|-----|-----|-----|
| `GRACE_PERIOD` | 1500ms | 제출 직후 이미지 로딩 시작 전 대기 |
| `POLL_INTERVAL` | 400ms | 이미지 감지 폴링 간격 |
| `STABLE_MS` | 800ms | 이미지 URL이 이 시간 동안 변화 없으면 안정 판정 |
| `PROMPT_TIMEOUT` | 90초 | 프롬프트당 최대 대기 시간 |
| `BETWEEN_SUBMITS` | 3000ms | 같은 프롬프트 내 제출 간 대기 |
| `IMAGES_PER_SUBMIT` | 2 | 제출당 기대하는 이미지 수 |
| `SUBMITS_PER_PROMPT` | 2 | 프롬프트당 제출 횟수 |

→ 프롬프트당 총 4개 이미지 후보 생성

**동작 흐름**:
1. 입력 파싱: 파일 경로 인자 → 파일 읽기. 인자가 있지만 파일이 아니면 단일 프롬프트. 인자 없으면 stdin에서 읽기.
2. 프롬프트 파싱: `\n\s*\n`으로 블록 분리, 빈 블록 제거
3. Chrome 연결 → 대상 탭 선택
4. 출력 디렉토리 생성: `{output_dir}/web-image-gen-{날짜}/`
5. 각 프롬프트에 대해 `SUBMITS_PER_PROMPT`번 반복:
   a. 현재 blob 이미지 URL 스냅샷 (`beforeSrcs`)
   b. 프롬프트 텍스트를 `textarea[placeholder*="Describe your idea"]`에 native setter로 입력
   c. `button[type="submit"]` 또는 `button[aria-label*="Submit"]` 클릭
   d. `GRACE_PERIOD` 대기 후 새 blob 이미지 감지 폴링
   e. `naturalWidth > 10`인 새 blob 이미지가 `expectedCount`개 이상 + `STABLE_MS` 동안 URL 변화 없으면 안정 판정
   f. Canvas API로 blob → dataURL(JPEG, quality 0.92) 변환
   g. base64 디코딩 후 파일로 저장
   h. 제출 간 `BETWEEN_SUBMITS` 대기
6. 전체 결과 요약 출력 후 browser disconnect

**이미지 안정 판정 알고리즘**: 새 blob src 배열을 정렬해 문자열로 결합한 `key`가 이전 폴링과 동일하면 `stableSince` 타이머 시작. `STABLE_MS` 이상 유지되면 완료 판정.

---

### `cdp-image-gen-check-subject.js`

**목적**: 현재 페이지에서 Subject(캐릭터 이미지) 업로드 상태를 JSON으로 반환

**실행**:
```
cat cdp-image-gen-check-subject.js | agent-browser eval --stdin
```

**반환 JSON**:
```json
{
  "hasSubject": true,      // "Character" / "캐릭터" 요소 존재 여부
  "isAnalyzing": false,    // "analyzing" / "분석" 텍스트 존재 여부
  "isProjectPage": true,   // TARGET_URL 기준 프로젝트 탭 여부
  "pageUrl": "https://...",
  "blobImgCount": 4        // blob: 이미지 수 (참고용)
}
```

**동작**: IIFE로 즉시 실행. `hasSubject`는 `button`, `label`, `[role="checkbox"]`, `[role="radio"]` 중 텍스트가 정확히 `character` 또는 `캐릭터`인 요소 존재 여부.

---

### `cdp-image-gen-recover.sh`

**목적**: Subject 누락 또는 타임아웃 발생 후 상태 확인 및 자동 복구

**실행**:
```
cdp-image-gen-recover.sh --subject <이미지경로> [--port 9250]
```

**종료 코드**: 0=Subject 정상, 1=실패/복구 불가

**동작 흐름**:
1. `agent-browser connect {PORT}`로 연결 확인
2. `agent-browser snapshot /tmp/...png`로 시각적 스냅샷 저장
3. `check-subject.js`를 `agent-browser eval --stdin`으로 실행 → JSON 파싱 (python3 사용)
4. `isProjectPage`가 false이면 에러 출력 후 종료 1
5. `isAnalyzing`이 true이면 최대 60초 폴링 대기 (3초 간격)
6. `hasSubject`가 true이면 정상 — 종료 0
7. `hasSubject`가 false이면 `node upload-subject.js`로 재업로드 시도
8. 재업로드 후 `check-subject.js` 재실행으로 최종 확인
9. Character 라벨 감지 성공 → 종료 0, 실패 → 종료 1 + 스냅샷 경로 안내
