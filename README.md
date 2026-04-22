# visual-creative-toolkit

이 저장소는 AI 기반 영상 제작을 하나의 거대한 에이전트 호출로 밀어붙이지 않고, 작은 결정 단위와 `deterministic` 실행 경계로 분해하기 위해 만든 엔지니어링 작업물이다. 핵심 관심사는 콘텐츠 생성 자체보다 `multi-agent orchestration`, 프롬프트 설계 체계, CDP 기반 자동화, 그리고 모듈 간 `file handoff` 계약을 어떻게 설계했는가에 있다. 공개 버전에서는 실제 운영 세부사항을 일반화했다.

[케이스 스터디](docs/engineering-case-study.md) · [대표 파이프라인](pipelines/faceless-culture-essay/README.md)

---

## 핵심 설계 결정

### 1. 멀티 에이전트는 협업보다 격리를 우선했다

`research-isolated`는 여러 리서치 에이전트를 병렬로 돌리되, 공유 컨텍스트를 주지 않는다. 같은 맥락을 공유하면 서로의 가설을 강화하며 빠르게 수렴하고, 결과적으로 탐색 다양성과 근거 품질이 동시에 떨어졌기 때문이다. 이 저장소에서는 먼저 격리된 탐색을 수행하고, 마지막에 판정 단계에서만 결과를 합친다.

### 2. 프롬프트는 역할별로 잘게 분해했다

리서치, 윤리 검토, 스크립트 구조화, 비주얼 설계, 스타일 고정은 서로 다른 실패 모드를 가진다. 그래서 긴 단일 프롬프트 대신 목적별 모듈로 나눴다. 이렇게 하면 어느 단계에서 품질이 흔들렸는지 추적할 수 있고, 특정 단계만 교체하거나 반복 실행하기도 쉬워진다.

### 3. `LLM decides WHAT, scripts execute HOW`

LLM은 구조적 판단과 창의적 결정을 JSON이나 Markdown 산출물로 남기고, 반복 가능하고 검증 가능한 처리는 스크립트가 맡는다. 예를 들어 `visual-director`는 `script_lines`가 포함된 `image_prompts.json`을 만들고, 이후 조립 단계는 이 포인터를 읽어 정확한 위치에 이미지를 배치한다. 에이전트가 매번 편집기 상태를 다시 해석하지 않도록 경계를 분명히 둔 것이다.

### 4. 모듈 간 연결은 실행 중 직접 호출이 아니라 `file handoff`로 고정했다

각 모듈은 명시적인 입력과 출력을 가진 독립 실행 단위다. 직접 서로를 호출하지 않고 파일 계약으로만 연결되므로, 특정 단계를 생략하거나 다른 구현으로 교체해도 전체 파이프라인을 다시 설계할 필요가 없다. 공개 저장소에서도 이 구조 덕분에 실제 운영 세부사항을 감춘 채 설계 의도는 그대로 전달할 수 있다.

---

## 대표 자동화 패턴

### Web app automation: `stable-state polling`

`cdp-web-automation`은 Chromium 웹앱을 CDP로 제어한다. 여기서 핵심은 단순 클릭 자동화가 아니라, 각 작업 전후에 DOM의 안정 상태를 확인하는 `stable-state polling`이다. 생성이 끝나기 전에 다음 요청을 밀어 넣으면 중복 실행, rate limit, 누락 다운로드 같은 오류가 누적되기 때문에, 상태 신호를 먼저 읽고 그다음 액션을 실행하는 방식으로 구성했다.

### Electron automation: `renderer process` inspection + injection

`cdp-electron-app`은 Electron 앱의 디버그 포트에 연결해 `renderer process` 상태를 읽고 필요한 액션만 주입한다. 픽셀 좌표 기반 자동화보다 내부 상태를 읽는 편이 재시도와 복구에 훨씬 강하기 때문이다. 이 패턴은 GUI 자동화에서도 "보이는 화면"보다 "검증 가능한 상태"를 기준으로 움직이겠다는 선택에 가깝다.

---

## 대표 파이프라인

대표 예시는 [faceless-culture-essay](pipelines/faceless-culture-essay/README.md)다. 이 파이프라인은 단순히 단계를 많이 쪼갠 것이 아니라, 각 단계가 다음 단계의 불확실성을 줄이도록 설계돼 있다. 사실 검증은 스크립트의 환각 가능성을 낮추고, 윤리 검토는 이후 시각화 단계의 제약 조건이 되며, 비주얼 설계는 최종 편집 단계에서 사용할 `deterministic` 포인터를 남긴다.

```mermaid
flowchart LR
    A[research-factual] -->|research_report.md| B[research-strategy]
    B -->|angle_brief.md| C[ethics-checker]
    C -->|ethics_guide.md| D[script-architect]
    D -->|final_script.md| E[visual-style-guide]
    E -->|style_guide.json| F[visual-director]
    F -->|image_prompts.json| G[cdp-web-automation]
    G -->|raw_images/*.png| H[electron-crop-app]
    H -->|output/*.png| I[video-producer]
```

이 분리의 목적은 세 가지다.

- 근거가 필요한 판단과 미적 판단을 분리한다.
- 사람이 검토해야 하는 지점을 명확히 제한한다.
- 재실행 시 전체를 다시 돌리지 않고 해당 단계만 반복할 수 있게 만든다.

---

## 레포 맵

### Infrastructure

| 모듈 | 역할 | 설계 포인트 |
|------|------|-------------|
| `cdp-web-automation` | Chromium 웹앱 자동화 | `stable-state polling`으로 재실행 안전성을 확보 |
| `cdp-electron-app` | Electron 앱 자동화 | `renderer process` 상태를 읽고 필요한 액션만 주입 |
| `electron-crop-app` | 이미지 후보 검토 및 일괄 크롭 | 완전 자동 선택 대신 사람의 미적 판단을 남겨 둔 검토 지점 |
| `audio-subtitle-sync` | 오디오-텍스트 정렬 | 강제 정렬 결과를 UI 검토 단계와 결합 |
| `audio-sync-splitter` | 오디오/비디오 동기화 및 분할 | DSP 계산은 자동화하고 마커 판단은 사용자에게 남김 |
| `video-clip-matcher` | 이미지-클립 결정론 매칭 | `script_lines`를 사용해 조립 시 에이전트 호출 제거 |
| `video-editor-electron` | 편집기 프로젝트 오버레이 생성 | 단어 카드 텍스트 오버레이를 편집기 프로젝트 파일에 자동 주입 |

### Agents

| 모듈 | 역할 | 설계 포인트 |
|------|------|-------------|
| `research-isolated` | 병렬 리서치 집계 | 공유 컨텍스트 없이 탐색 다양성 확보 |
| `script-pipeline` | 스크립트 검증 파이프라인 | 생성과 검증을 분리해 실패 원인 추적 |
| `visual-prompter` | 장면별 이미지 프롬프트 조립 | `prompt budget`과 일관성 제약을 동시에 관리 |
| `video-producer` | 최종 영상 조립 | 생성 결과를 편집기 액션으로 연결 |
| `prompt-middleware` | 규칙 기반 정규화 레이어 | LLM 출력 편차를 후단에서 보정 |

### Prompts

| 모듈 | 역할 | 설계 포인트 |
|------|------|-------------|
| `research-factual` | 사실 리서치 | 인용 검증을 강제해 환각 가능성을 낮춤 |
| `research-strategy` | 스토리 각도 선택 | 리서치 결과를 편집 가능한 의사결정 자료로 축약 |
| `ethics-checker` | 안전성 검토 | 후속 스크립트와 비주얼 단계의 제약 조건 제공 |
| `script-architect` | 장편 스크립트 설계 | 구조와 페이싱을 별도 책임으로 분리 |
| `visual-director` |  스타일 비주얼 설계 | `script_lines`와 shot 구성을 함께 산출 |
| `visual-director-oil` | 유화 스타일 비주얼 설계 | 스타일 차이만 바꾸고 계약 구조는 유지 |
| `visual-style-guide` | 캐릭터/환경 기준 정의 | 반복 장면에서 일관성 흔들림을 줄임 |
| `content-gen-topic` | 토픽 설계 | 후속 대화/스크립트 단계의 입력 틀 제공 |
| `content-gen-dialogue` | 대화형 스크립트 생성 | 형식 제약을 강하게 주어 대량 생성 안정화 |

### Pipelines

| 파이프라인 | 결과물 | 설계 포인트 |
|-----------|--------|-------------|
| `faceless-culture-essay` | 문화 에세이 영상 | 리서치, 윤리, 스크립트, 비주얼을 순차적으로 잠금 |
| `longform-faceless` | 장편 영상 | 긴 서사와 이미지 생성 단계를 결합 |
| `dialogue-learning` | target content format 영상 | 스크립트와 이미지 생성의 균형형 워크플로 |
| `sentence-drill` | 언어 문장 드릴 영상 | 이미지 단계를 제외한 최소 파이프라인 |

---

## 공개 범위

이 저장소는 실제 운영에 쓰인 구조를 그대로 복제한 레포가 아니라, 공개 가능한 수준으로 일반화한 레포다. 계정 의존 설정, 운영용 프리셋, 서비스별 민감 정보, 벤더 종속 세부 구현은 제외했다. 대신 어떤 입력 계약을 정의했고, 어떤 경계에서 `deterministic` 스크립트로 넘겼으며, 어떤 이유로 수동 검토 지점을 남겼는지는 드러나도록 구성했다.