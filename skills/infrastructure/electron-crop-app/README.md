# electron-crop-app

인터랙티브 캔버스 UI로 이미지를 일괄 크롭하는 Electron 데스크톱 앱.

## 사전 준비

```bash
npm install electron
```

## 실행

```bash
npx electron main.js
```

## 사용 방법

1. **Open Folder** 버튼을 클릭해 이미지 폴더를 선택합니다.
2. 첫 번째 이미지가 8개의 리사이즈 핸들과 함께 캔버스에 표시됩니다.
3. 핸들을 드래그해 크롭 영역을 지정합니다.
4. **Apply to All** 버튼을 클릭하면 전체 이미지에 동일한 크롭이 적용되어 내보내집니다.
5. 크롭된 이미지는 소스 폴더 안의 `cropped/` 디렉토리에 저장됩니다.

## 파일 구성

| 파일 | 역할 |
|------|------|
| `main.js` | Electron 메인 프로세스 — IPC 브리지 + 파일 시스템 작업 |
| `preload.js` | 렌더러에 contextBridge API 노출 |
| `renderer.js` | 캔버스 렌더링, 8핸들 드래그 로직, 일괄 내보내기 |
| `crop-engine/cropEngine.js` | 크롭 영역 계산 및 사이즈 버킷별 설정 저장 |
| `crop-engine/alphaMap.js` | 알파 채널 추출 유틸리티 |
| `crop-engine/blendModes.js` | 크롭 영역 처리를 위한 픽셀 블렌드 계산 |
| `crop-engine/cropWorker.js` | 병렬 일괄 처리를 위한 Web Worker |

## 설정

크롭 설정은 이미지 사이즈 버킷별로 자동 저장됩니다.
특정 사이즈 버킷의 설정을 초기화하려면 소스 폴더의 `crop-settings.json`을 삭제하세요.
