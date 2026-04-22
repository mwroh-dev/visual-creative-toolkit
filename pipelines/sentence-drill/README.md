# sentence-drill

문장 반복 훈련 영상을 위한 고속 생산 파이프라인입니다. 각 영상은 A-A-B-B 대화 패턴으로 8~12개의 일상 상황을 다룹니다: 화자 A가 문장을 말하고 약간 변형하여 반복하면, 화자 B가 응답하고 같은 방식으로 반복합니다. 이 파이프라인은 대량 생산과 일관성에 초점을 맞춰 설계되었으며, 직렬 생성 시스템을 통해 에피소드 간 수동 작업 없이 여러 편을 연속 제작할 수 있습니다.

---

## 최종 산출물

- 에피소드당 완성된 project file
- 화자 조합이 순환하는 문장 반복 훈련 오디오
- 에피소드당 8~12개 상황, 총 200~250개 문장

**일반적인 결과물**: 15~25분 영상, target level 수준, 대화 전용 (이미지 없음)

---

## 사전 준비

| 의존성 | 용도 | 필수 여부 |
|-----------|---------|-----------|
| Claude API 액세스 | `content-gen-topic`, `content-gen-dialogue` | 필수 |
| Chrome with `--remote-debugging-port` | `cdp-electron-app` | 필수 |
| video editor | TTS 생성 | 필수 |
| Node.js 18+ | CDP 스크립트 | 필수 |
| Bash (macOS / Linux) | `serial_generate.sh` | 필수 |

---

## 처음부터 끝까지 실행하는 방법

### 단일 에피소드

```bash
# 1단계: 주제 및 상황 생성
cd skills/prompts/content-gen-topic
# 도메인 제공
# 출력: situations.json

# 2단계: A-A-B-B 대화 스크립트 생성
cd skills/prompts/content-gen-dialogue
# 입력: situations.json
# 출력: dialogue_script.json

# 3단계: CDP를 통한 video editor TTS
cd skills/infrastructure/cdp-electron-app
# video editor는 빈 프로젝트가 열린 상태여야 함
node scripts/actions/set-textarea.js --script path/to/dialogue_script.json
# TTS 완료 대기 (check-tts-creation.js로 폴링)
# CDP가 5.5초 이상의 클립을 감지하여 문장 끝 마커에서 자동 분할
# 출력: tts_project

# 4단계: 최종 편집
cd skills/agents/video-producer
# 입력: tts_project (문장 반복 훈련은 이미지 불필요)
# 출력: final_project
```

### 직렬 생성 (다중 에피소드)

```bash
cd skills/agents/video-producer
bash scripts/serial_generate.sh cafe office market pharmacy gym
# 각 에피소드가 완전히 완료된 후 다음 에피소드 시작
# 모든 출력물은 episodes/<topic>/final_project에 저장
```

---

## 참고 사항

- 이 파이프라인은 의도적으로 이미지 생성 단계를 포함하지 않습니다. 문장 반복 훈련 에피소드의 비주얼 스타일은 텍스트 오버레이와 컬러 카드를 사용하며, 모두 영상 편집기 내에서 설정됩니다.
- `cdp-electron-app`의 분할 감지는 `find-split-targets.js`를 사용하여 5.5초 이상의 클립을 식별하고 문장 종결 구두점(`.`, `?`, `!` 등 언어별 설정 가능)에서 분할합니다. TTS 생성 완료 후 자동으로 실행됩니다.
- `content-gen-topic`은 선택 사항입니다: 이전 기획 세션이나 외부 소스에서 이미 `situations.json`이 있다면 바로 2단계로 건너뛰세요.
- 제작 로그는 `data/production-log.md`에 유지됩니다 — 에피소드 날짜, 상황 수, 문장 수, 생성 시간, 완료 상태를 기록합니다.
