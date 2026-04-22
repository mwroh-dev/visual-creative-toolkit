# dialogue-learning

일상 대화를 중심으로 한 영상 제작 파이프라인입니다. 각 영상은 오일 페인팅 cinematic 스타일로 실생활 상황(카페, 직장, 시장 등)에서 이루어지는 A-B 화자 대화를 담습니다. 주제 선정, 윤리 검토, 스크립트 생성, 이미지 제작, TTS 편집을 end-to-end로 처리합니다.

---

## 최종 산출물

- 내보내기 준비가 완료된 project file
- 에피소드당 오일 페인팅 스타일 장면 이미지 8~10개
- 여러 마이크로 상황에 걸친 두 화자의 대화 스크립트
- 모든 클립이 생성되어 최종 내보내기 준비가 완료된 video editor TTS 오디오

**일반적인 결과물**: 5~10분 영상, target level 수준, cinematic 오일 페인팅 스타일

---

## 사전 준비

| 의존성 | 용도 | 필수 여부 |
|-----------|---------|-----------|
| Claude API 액세스 | 모든 LLM 기반 module | 필수 |
| Chrome with `--remote-debugging-port` | `cdp-web-automation` + `cdp-electron-app` | 필수 |
| image generation service 액세스 계정 | `cdp-web-automation` 이미지 생성 | 필수 |
| video editor | `cdp-electron-app` TTS 생성 | 필수 |
| Electron runtime | `electron-crop-app` | 필수 |
| Node.js 18+ | CDP 스크립트 | 필수 |

---

## 처음부터 끝까지 실행하는 방법

### 1단계 — 주제 선정

```bash
cd skills/prompts/content-gen-topic
# 도메인 제공: 편의점, 카페, 직장 등
# 출력: 10개 마이크로 상황과 두 화자 설정이 포함된 topic_brief.md
```

### 2단계 — 윤리 검토

```bash
cd skills/prompts/ethics-checker
# 입력: topic_brief.md
# 출력: ethics_guide.md — 금지 표현, 안전한 대안, 이미지 제한사항
```

### 3단계 — 스크립트 구조 설계 (선택)

```bash
cd skills/agents/script-pipeline
# 입력: topic_brief.md + ethics_guide.md
# 출력: structure.md — 문장 생성 전 장면별 청사진
```

### 4단계 — 스크립트 생성

```bash
cd skills/prompts/script-architect
# 입력: structure.md (3단계 생략 시 topic_brief.md)
# 출력: final_script.md — 전체 상황에 대한 완성된 A-B 대화
```

### 5단계 — 비주얼 프롬프트 생성 (오일 페인팅)

```bash
cd skills/prompts/visual-director-oil
# 입력: final_script.md + style_guide.json
# 오일 페인팅 blueprint 단계 → 장면 프롬프트 → 검증
# 출력: image_prompts.json
```

### 6단계 — 이미지 생성

```bash
cd skills/infrastructure/cdp-web-automation
bash run-image-gen-pipeline.sh
node cdp-image-gen-auto.js --prompts ../../path/to/image_prompts.json
# 출력: raw_images/scene_001.png ...
```

### 7단계 — 이미지 크롭 (선택)

```bash
cd skills/infrastructure/electron-crop-app
npm start
# 크롭 영역을 한 번 설정하면 모든 raw 이미지를 일괄 처리
# 출력: output/scene_001.png ...
```

### 8단계 — video editor TTS (CDP)

```bash
cd skills/infrastructure/cdp-electron-app
# video editor는 빈 프로젝트가 열린 상태여야 함
node scripts/actions/set-textarea.js --script path/to/final_script.md
# CDP가 TTS 완료를 폴링; check-tts-creation.js 사용
# 출력: tts_project (AppleScript 다이얼로그 핸들러로 저장)
```

### 9단계 — 최종 편집

```bash
cd skills/agents/video-producer
# 입력: tts_project + output/*.png
# CDP가 매칭된 클립 위치에 이미지 삽입
# 출력: final_project
```

---

## 참고 사항

- `electron-crop-app`의 크롭 영역은 이미지 크기 버킷별로 저장됩니다 (예: 모든 1024×1024 이미지가 동일한 상대적 크롭 공유). 세션당 한 번 설정하면 일괄 내보내기가 자동으로 실행됩니다.
- `cdp-electron-app`은 혼용해서는 안 되는 두 가지 TTS 감지 방법을 사용합니다: 초기 TTS 생성에는 DOM snapshot 확인을, 음성 변경 TTS에는 progress-dock 폴링 방식을 사용합니다. 자세한 내용은 `skills/infrastructure/cdp-electron-app/SKILL.md`를 참고하세요.
- `ethics-checker` 출력은 `script-architect`(제약 조건으로)와 `visual-director-oil`(`negative_prompts`로) 모두에 직접 반영됩니다. 문화적 관행이나 정체성과 관련된 주제에서 생략하지 마세요.
