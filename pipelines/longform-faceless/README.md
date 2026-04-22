# longform-faceless

빈 리서치 브리프에서 시작해 카메라 없이 제작하는 장편 영상(8~15분) 완성 파이프라인입니다. 이 파이프라인은 Faceless를 기본 설계 방침으로 삼아,  스타일 AI 생성 이미지, ElevenLabs TTS 나레이션, Electron 영상 편집기로 조합한 강제 정렬 자막을 사용합니다.

---

## 최종 산출물

- 내보내기 준비가 완료된 project file
- 단어 동기화 SRT 자막 파일
- cinematic 일러스트 스타일 장면 이미지 20~40개
- 완성된 나레이션 오디오 (병합된 MP3)

**일반적인 결과물**: 8~12분 영상, 20~40개 장면,  3D cinematic 스타일

---

## 사전 준비

| 의존성 | 용도 | 필수 여부 |
|-----------|---------|-----------|
| Claude API 액세스 | 모든 LLM 기반 module | 필수 |
| Video Platform API 키 | `research-isolated` 채널 분석 | 필수 |
| Chrome with `--remote-debugging-port` | `cdp-web-automation` | 필수 |
| image generate service 계정 | `cdp-web-automation` 이미지 생성 | 필수 |
| Python 3.9+, `aeneas`, `ffmpeg` | `audio-subtitle-sync` | 필수 |
| Electron 영상 편집기 (video editor 또는 동등한 앱) | `video-producer` | 필수 |

---

## 처음부터 끝까지 실행하는 방법

### 1단계 — 리서치

```bash
# 3개 에이전트 병렬 리서치 시스템 실행
# 광범위한 주제 영역을 제공하면 judge가 최적 앵글 선택
cd skills/agents/research-isolated
claude --agent research-isolated --topic "everyday conversational phrases"
# 출력: topic_selection.md
```

### 2단계 — 스크립트 작성

```bash
# 리서치 브리프에서 전체 나레이션 스크립트 생성
cd skills/prompts/script-architect
# 입력: topic_selection.md
# 출력: final_script.md
```

### 3단계 — 비주얼 스타일 가이드 (선택 — 기존 가이드 재사용 시 생략)

```bash
# 캐릭터 + 환경 비주얼 시트 생성
cd skills/prompts/visual-style-guide
# 입력: final_script.md
# 출력: style_guide.json
```

### 4단계 — 이미지 프롬프트 생성

```bash
# 장면별  스타일 이미지 프롬프트 생성
cd skills/prompts/visual-director
# 입력: final_script.md + style_guide.json
# 출력: image_prompts.json
```

### 5단계 — 이미지 생성 (CDP)

```bash
# 디버그 포트로 Chrome 실행 후 CDP 자동화 루프 실행
cd skills/infrastructure/cdp-web-automation
bash run-image-gen-pipeline.sh
node cdp-image-gen-auto.js --prompts ../../path/to/image_prompts.json
# 출력: output/scene_001.png ... scene_N.png
```

### 6단계 — 오디오 + 자막

```bash
# ElevenLabs에서 다운로드한 MP3 파일 + 스크립트 텍스트 붙여넣기
# Aeneas가 강제 정렬 실행; 클립별 검토 및 조정
cd skills/infrastructure/audio-subtitle-sync
# Phase 1: MP3 + 스크립트 업로드
# Phase 2: 강제 정렬 초안 SRT 검토
# Phase 3: 병합 → merged.mp3 + merged.srt
# 출력: merged.srt, merged.mp3
```

### 7단계 — 영상 편집

```bash
# CDP 기반: TTS 트리거 → 완료 대기 → 이미지 삽입
cd skills/agents/video-producer
# 입력: final_script.md + output/*.png + merged.srt
# 출력: 조합된 project file
```

---

## 참고 사항

- 5단계에서 이미지 선택이 유일한 수동 단계입니다: CDP 스크립트가 장면당 여러 후보를 다운로드하므로, 6단계 전에 `electron-crop-app`으로 최적 옵션을 선택하세요.
- `audio-subtitle-sync` 2단계는 반수동 방식입니다: Electron 앱이 최종 병합 전에 타이밍 조정을 위한 파형과 함께 각 클립을 표시합니다.
- `visual-style-guide` module은 에피소드 간에 공유됩니다. 시리즈 아크당 한 번만 생성한 후, 후속 에피소드에서 `style_guide.json`을 재사용하세요.
