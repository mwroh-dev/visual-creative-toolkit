# research-isolated

병렬 리서치 파이프라인: 3개의 격리된 에이전트가 스토리, 포맷, 채널 인텔리전스를 독립적으로 탐색한 뒤, 판정 에이전트가 상위 3개 주제 후보를 종합합니다.

## 사전 요구사항

- `{tools_dir}/`에 Python 도구 위치: `platform_search.py`, `channel_discover.py`, `transcript_fetch.py`, `vocab_db_update.py`, `merge_channel_intel.py`
- Video Platform API 키 (환경 변수 또는 도구 설정에 지정)
- Task/TeamCreate/SendMessage를 지원하는 Claude 에이전트 프레임워크

## 실행 방법

`agents/research-orchestrator.md`를 아래 인자로 실행합니다:

```
episode=ep1
category=everyday-mysteries
budget_units=1000
project_dir=/path/to/your/project
```

## 출력 예시 (`topic_selection.md`)

```
## 상위 후보 1: [topic angle] (점수: 36/40)

유레카 순간: [스토리 설명]

콘텐츠 패턴 적합도: 9/10
스토리 임팩트: 8/10
경쟁 공백: 10/10
데이터 품질: 9/10
```

## 핵심 패턴: 스토리 에이전트의 ReAct loop

스토리 리서치 에이전트는 Reasoning-Acting loop를 사용합니다: 가설 클러스터 생성 → video platform 검색 → 결과 평가 → 쿼리 정제. 중요한 점은, 1라운드 쿼리는 반드시 스토리 *구조*를 묘사해야 합니다 (예: "child forgot something outside overnight impactful [topic]"). 특정 주제명을 직접 쿼리에 넣으면 사전 지식 편향이 개입되어 증거 수집 단계가 오염됩니다.
