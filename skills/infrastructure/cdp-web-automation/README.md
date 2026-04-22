# cdp-web-automation

Chrome DevTools Protocol을 통해 Chromium 웹 앱 이미지 생성기를 자동화하는 스크립트 모음.

## 사전 준비

```bash
npm install puppeteer-core
```

Chrome이 macOS 기본 경로에 설치되어 있어야 합니다:
`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`

## 설정

1. 환경 변수 설정:
   ```bash
   export TARGET_URL="https://your-web-app-url"
   export CDP_PORT=9222
   ```

2. 프롬프트 파일 준비:
   ```
   # prompts.txt — 빈 줄로 구분된 프롬프트 블록
   A serene mountain landscape at dawn, oil painting style

   A modern city street at night, cinematic lighting
   ```

3. (선택사항) 캐릭터 레퍼런스 이미지를 `subject_image.png`로 배치

## 실행

```bash
# 전체 파이프라인: Chrome 실행 + 자동화 시작
bash run-image-gen-pipeline.sh

# 또는 이미 열려 있는 Chrome에 직접 자동화 스크립트 실행:
node cdp-image-gen-auto.js
```

## 출력

생성된 이미지는 `./output/` 폴더에 `image_001.png`, `image_002.png` 형식으로 저장됩니다.

## 파일 구성

| 파일 | 역할 |
|------|------|
| `cdp-image-gen-auto.js` | 메인 루프: 로그인 확인 → 프롬프트 입력 → 제출 → 안정 상태 polling → 다운로드 |
| `cdp-image-gen-check-subject.js` | 웹 앱에 subject/reference 이미지가 로드되었는지 확인 |
| `cdp-image-gen-upload-subject.js` | 캐릭터 레퍼런스 이미지를 웹 앱에 업로드 |
| `cdp-image-gen-recover.sh` | 복구 스크립트: 대상 탭이 크래시됐을 때 재오픈 |
| `run-image-gen-pipeline.sh` | Chrome 실행 + 포트 관리 + 파이프라인 오케스트레이션 |

## 문제 해결

**탭을 찾을 수 없는 경우**: `cdp-image-gen-recover.sh`를 실행해 대상 탭을 다시 열고 재시도하세요.

**안정 상태 타임아웃**: 웹 앱이 rate limit 중일 수 있습니다. `cdp-image-gen-auto.js`의 `POLL_TIMEOUT_MS` 값을 늘려보세요.
