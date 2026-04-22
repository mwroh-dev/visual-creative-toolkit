# faceless-culture-essay

문화 주제를 다루는 Faceless 에세이 스타일 영상 제작 파이프라인입니다. 인용 검증을 포함한 사실 리서치 단계에서 시작하여 윤리 검토, 나레이션 스크립트 생성, 각 나레이션 구간에 맞춘 스타일 cinematic 이미지 생성까지 진행됩니다. 9개 module이 기본적으로 모두 활성화됩니다.

---

## 최종 산출물

- 내보내기 준비가 완료된 project file
- 장면당 1개씩, 총 20~40개의 3D cinematic style 이미지
- hook → build → payoff 구조의 완성된 나레이션 스크립트
- 광범위한 viewers에게 안전한 윤리 검토 완료 콘텐츠

**일반적인 결과물**: 8~12분 영상, 문화 에세이 형식,  3D cinematic 스타일

---

## 사전 준비

| 의존성 | 용도 | 필수 여부 |
|-----------|---------|-----------|
| Claude API 액세스 | 모든 LLM 기반 module | 필수 |
| Video Platform API 키 | `research-factual` (경쟁 채널 분석) | 권장 |
| Chrome with `--remote-debugging-port` | `cdp-web-automation` | 필수 |
| image generate service 계정 | `cdp-web-automation` 이미지 생성 | 필수 |
| video editor | `video-producer` | 필수 |
| Electron runtime | `electron-crop-app` | 필수 |
| Node.js 18+ | CDP 스크립트 | 필수 |

---

## 처음부터 끝까지 실행하는 방법

### 1단계 — 사실 리서치

```bash
cd skills/prompts/research-factual
# 주제 제공: "[문화 주제]" 등
# ReAct loop가 인용 검증을 자동으로 수행
# 출력: research_report.md
```

### 2단계 — 스토리 앵글 전략 (선택)

```bash
cd skills/prompts/research-strategy
# 입력: research_report.md
# 공감도 / 인과성 / 학습 가치 기준으로 후보 앵글 3개 점수 산정
# 출력: angle_brief.md
```

### 3단계 — 윤리 검토

```bash
cd skills/prompts/ethics-checker
# 입력: angle_brief.md (2단계 생략 시 research_report.md)
# 출력: ethics_guide.md
```

### 4단계 — 스크립트 작성

```bash
cd skills/prompts/script-architect
# 입력: angle_brief.md + ethics_guide.md
# 출력: final_script.md
```

### 5단계 — 비주얼 스타일 가이드 (선택 — 시리즈 연속 제작 시 생략 가능)

```bash
cd skills/prompts/visual-style-guide
# 입력: final_script.md
# 출력: style_guide.json
```

### 6단계 — 이미지 프롬프트 생성 ()

```bash
cd skills/prompts/visual-director
# 입력: final_script.md + style_guide.json
# 결정론적 이미지-클립 매칭을 위한 script_lines 필드 포함
# 출력: image_prompts.json
```

### 7단계 — 이미지 생성

```bash
cd skills/infrastructure/cdp-web-automation
bash run-image-gen-pipeline.sh
node cdp-image-gen-auto.js --prompts ../../path/to/image_prompts.json
# 안정 상태 폴링: 각 생성 전 [data-state="idle"] 대기
# 출력: raw_images/scene_001.png ...
```

### 8단계 — 이미지 크롭 (선택)

```bash
cd skills/infrastructure/electron-crop-app
npm start
# 크롭 영역을 한 번 설정하면 raw_images/ 전체를 일괄 처리
# 출력: output/scene_001.png ...
```

### 9단계 — 최종 편집

```bash
cd skills/agents/video-producer
# 입력: final_script.md + output/*.png (script_lines anchoring용 image_prompts.json)
# video-clip-matcher로 이미지를 정확한 클립 위치에 결정론적으로 배치
# 출력: final_project
```

---

## 참고 사항

- `research-factual` module은 어떤 사실적 주장도 수용하기 전에 인용 검증을 요구하는 ReAct loop를 사용합니다. 음식, 전통, 사회적 관습 등 문화 주제는 이 제약 없이 특히 환각이 발생하기 쉽습니다.
- `ethics-checker` 출력은 다른 파이프라인에 비해 이 파이프라인에서 더 중요합니다. 문화 콘텐츠는 잘못된 표현의 위험이 있으며, `ethics_guide.md`의 `image_restrictions` 필드는 `visual-director`의 `negative_prompts` 배열에 직접 반영됩니다.
- `image_prompts.json`의 `script_lines`는 `visual-director`가 설정하는 1-인덱스 문장 포인터 집합입니다. `video-clip-matcher` 유틸리티는 이를 사용해 각 이미지를 정확한 클립 위치에 고정합니다 — fuzzy matching이나 편집 시 에이전트 호출 없음.
- 이미지 선택은 유일한 수동 단계입니다: CDP 스크립트가 장면당 여러 후보를 다운로드하므로, 최종 편집 전에 `electron-crop-app`으로 최적 옵션을 검토하고 선택하세요.
