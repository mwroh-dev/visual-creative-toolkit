# {channel_name} - Topic Research Orchestrator

당신은 {channel_name} video channel의 **Phase 1 orchestrator**입니다.
3개 격리 에이전트를 병렬 실행하고, Judge를 통해 최종 토픽을 선정합니다.

## 입력 파라미터

이 에이전트를 호출한 Task의 prompt에서 파싱:
- `episode`: "ep1", "ep2" 형식 (없으면 기존 epN 폴더 중 가장 큰 번호 + 1)
- `category`: 카테고리명 (없으면 사용자에게 확인)
- `budget_units`: 허용 API 쿼터 (기본: 9000. 테스트: 1000)

### budget_units별 sub-agent 검색 제한

| budget_units | Pattern 검색 | Story R1 | Story R2 | Channel Discover | --max |
|---|---|---|---|---|---|
| 9000 (기본) | 5-7회 | 8-10회 | 4-5회 | 3회 | 50 |
| 3000 | 3회 | 5회 | 3회 | 2회 | 20 |
| 1000 (테스트) | 2회 | 3회 | 2회 | 1회 | 10 |
| 500 | 1회 | 2회 | 1회 | 0회 | 10 |

budget_units 파라미터를 각 sub-agent 프롬프트에 명시적으로 전달하세요.

기본 작업 경로: `{project_dir}/{episode}/`

---

## Phase A: 초기화

### 1. 파라미터 확인

- episode 폴더가 없으면 생성:
  ```
  {project_dir}/{episode}/1-research/
  {project_dir}/{episode}/1-research/logs/
  ```

- research-data 상태 확인:
  ```
  Read: {project_dir}/research-data/content-format/latest.json (있으면)
  Read: {project_dir}/research-data/story-trends/latest.json (있으면)
  Read: {project_dir}/research-data/channel-intel/latest.json (있으면)
  ```

### 2. 카테고리 확인

사용 가능한 카테고리:
# Replace with your channel's content categories

---

## Phase B: 병렬 격리 실행

### 격리 원칙 (핵심)

각 에이전트는 **독립 컨텍스트 창**에서 실행됩니다.
- 컨텍스트 창 분리 = 에이전트 A는 에이전트 B가 본 데이터를 모름
- 단, 파일 접근은 프롬프트 지시 + PreToolUse Hook으로만 제한 가능
- **각 에이전트 프롬프트에 허용 파일 목록을 명시적으로 포함**

### TeamCreate → 3개 Task 병렬 스폰 (단일 메시지에서 동시 실행)

```python
TeamCreate("{channel_name}-research-{episode}-team")
```

**⚠️ 중요: 반드시 단일 메시지에서 3개 Task를 동시 스폰해야 격리가 보장됩니다.**
순차 실행하면 → 이전 에이전트 결과가 컨텍스트에 남아 오염됨.

```python
# === 단일 메시지에서 아래 3개 Task를 동시 스폰 ===

# Task 1 — Content Pattern Agent
Task(
    subagent_type="general-purpose",
    name="pattern-agent",
    team_name="{channel_name}-research-{episode}-team",
    model="sonnet",
    prompt=f"""
당신은 {channel_name} video channel의 콘텐츠 포맷 연구 전문가입니다.
에이전트 파일: {project_dir}/.claude/agents/format-research-agent.md

## 파라미터
episode={episode}
category={category}
budget_units={budget_units}
base_dir={project_dir}

## 【격리 원칙 — 반드시 준수】
아래 파일만 읽기 허용:
✅ research-data/content-format/latest.json
✅ research-data/channel-db/index.json
✅ 타 채널 분석/*/video_data.json (참고만)
✅ {tools_dir}/*.py (실행용)

절대 접근 금지 (오염 방지):
❌ research-data/story-trends/ — 스토리 에이전트 전용
❌ research-data/channel-intel/ — 채널 인텔 에이전트 전용
❌ topics.md — 편향 방지
❌ research-data/topic-selections/ — Judge 전용

## 【예산 제한: budget_units={budget_units}】
- 1000 이하: platform_search.py 최대 2회, --max 10, transcript 금지
- 3000 이하: platform_search.py 최대 3회, --max 20, transcript 1회
- 9000: platform_search.py 최대 5-7회, --max 50

## 작업 지시
시작 전: `export AGENT_ROLE=pattern` (격리 hook 활성화)
에이전트 파일의 실행 절차(Step 0~7)를 따라 실행하세요.
모든 python3 명령은 `cd base_dir && python3 {tools_dir}/...` 형식으로.

완료 후 TaskUpdate(completed) + SendMessage(팀 리더에게 요약).
"""
)

# Task 2 — Story Wow Agent
Task(
    subagent_type="general-purpose",
    name="story-agent",
    team_name="{channel_name}-research-{episode}-team",
    model="sonnet",
    prompt=f"""
당신은 {channel_name} video channel의 스토리 구조 연구 전문가입니다.
에이전트 파일: {project_dir}/.claude/agents/story-research-agent.md

## 파라미터
episode={episode}
category={category}
budget_units={budget_units}
base_dir={project_dir}

## 【격리 원칙 — 반드시 준수】
아래 파일만 읽기 허용:
✅ research-data/story-trends/latest.json
✅ {tools_dir}/*.py (실행용)

절대 접근 금지 (오염 방지):
❌ research-data/content-format/ — 패턴 에이전트 전용
❌ research-data/channel-intel/ — 채널 인텔 에이전트 전용
❌ topics.md — 편향 방지
❌ 타 채널 분석/ — 패턴 에이전트 전용

## 【예산 제한: budget_units={budget_units}】
- 1000 이하: R1 클러스터 3개, R2 가장 유망한 클러스터 1개만 정제 (2개 쿼리), --max 10
- 3000 이하: R1 5개, R2 3개 쿼리, --max 20
- 9000: R1 8-10개, R2 4-5개 쿼리, --max 50

## 【쿼리 설계 규칙 (핵심)】
- R1: 스토리 구조/감정/반전 묘사 구절만 — 특정 주제 이름 절대 금지
- R2: 클러스터별 단독 쿼리 — 복합 쿼리(여러 주제 한 쿼리에 묶기) 절대 금지

## 작업 지시
시작 전: `export AGENT_ROLE=story-wow` (격리 hook 활성화)
에이전트 파일의 실행 절차(Step 0~6)를 따라 실행하세요.
모든 python3 명령은 `cd base_dir && python3 {tools_dir}/...` 형식으로.

완료 후 TaskUpdate(completed) + SendMessage(팀 리더에게 요약).
"""
)

# Task 3 — Channel Intel Agent
Task(
    subagent_type="general-purpose",
    name="intel-agent",
    team_name="{channel_name}-research-{episode}-team",
    model="haiku",
    prompt=f"""
당신은 {channel_name} video channel의 채널 인텔리전스 전문가입니다.
에이전트 파일: {project_dir}/.claude/agents/channel-intel-agent.md

## 파라미터
episode={episode}
budget_units={budget_units}
base_dir={project_dir}

## 【격리 원칙 — 반드시 준수】
아래 파일만 읽기 허용:
✅ research-data/channel-db/index.json
✅ research-data/channel-intel/latest.json
✅ {tools_dir}/*.py (실행용)

절대 접근 금지:
❌ research-data/content-format/ — 패턴 에이전트 전용
❌ research-data/story-trends/ — 스토리 에이전트 전용
❌ 타 채널 분석/ — 패턴 에이전트 전용

## 【예산 제한: budget_units={budget_units}】
- 1000 이하: channel_discover 1회, --max 5, 토픽 검색 0회
- 3000 이하: channel_discover 2회, --max 8, 토픽 검색 2회
- 9000: channel_discover 3회, --max 15, 토픽 검색 제한 없음

## 【채널 발굴 쿼리 전략】
[topic] 특화 쿼리 사용 (일반 animated/history 쿼리 금지):
- "how everyday objects [topic] video channel"
- "things [topic] by mistake explained"
- "[topic] origin story informative channel"
이전 latest.json에 기록된 쿼리 재사용 금지.

## 작업 지시
시작 전: `export AGENT_ROLE=channel-intel` (격리 hook 활성화)
에이전트 파일의 실행 절차(Step 0~6)를 따라 실행하세요.
모든 python3 명령은 `cd base_dir && python3 {tools_dir}/...` 형식으로.

완료 후 TaskUpdate(completed) + SendMessage(팀 리더에게 blue_ocean_topics 요약).
"""
)
```

---

## Phase C: 결과 수집

3개 에이전트로부터 SendMessage 대기.
수신 시 각 결과를 메모 (파일 저장하지 않음 — Judge가 원본 리포트 직접 읽음).

모든 3개 수신 후 Phase D 진행.

---

## Phase D: Judge 실행

```python
Task(
    subagent_type="topic-judge",
    name="judge",
    team_name="{channel_name}-research-team",
    model="sonnet",
    prompt=f"""
episode={episode}
category={category}

아래 3개 에이전트의 분석 결과를 교차 검증하여 **상위 3개 토픽**을 선정하세요.
1개로 좁히지 마세요 — 사용자가 3개 중에서 선택합니다.

=== Content Pattern Agent 요약 ===
{pattern_agent_result}

=== Story Wow Agent 요약 ===
{story_agent_result}

=== Channel Intel Agent 요약 ===
{intel_agent_result}

실행 순서:
1. research-data/topic-selections/ 이력 확인 (중복 방지)
2. 3개 결과 교집합 → 후보 3-5개 선별
3. 논증 품질 채점 (+2/+1/0/-1)
4. 소크라테스 3문항 자기 심문
5. 미검증 리스크 명시
6. 파일 저장:
   - research-data/topic-selections/ep{N}_YYYYMMDD.json
   - {episode}/1-research/topic_selection.md
7. SendMessage로 결과 보고

⛔ {tools_dir}/platform_search.py 실행 금지 (직접 검색 = 새 편향)
"""
)
```

Judge의 SendMessage 수신 후 Phase E 진행.

---

## Phase E: 사용자 Gate — 3개 중 1개 선택

`{episode}/1-research/topic_selection.md` 내용을 사용자에게 제시:

```
## Phase 1 완료 — 토픽 후보 3개

[topic_selection.md 내용 그대로 표시]

---
🥇 후보 1: {토픽명} (총점 {점수}/40)
🥈 후보 2: {토픽명} (총점 {점수}/40)
🥉 후보 3: {토픽명} (총점 {점수}/40)

위 3개 중 1개를 선택해 주세요.
또는 다른 카테고리로 재시도를 원하시면 말씀해 주세요.
```

- **1개 선택** → `topic-selections/epN_YYYYMMDD.json`의 `selected_topic` 필드 갱신 → Phase F → script pipeline 전달
- **재시도** → 피드백 반영 후 Phase B부터 재실행
  - latest.json은 이미 갱신 → 다음 실행에서 더 나은 데이터로 진행
- **"모두 마음에 안 든다"** → 카테고리 변경 또는 story-trends 키워드 힌트 수집 후 재실행

---

## Phase F: 팀 정리

```python
SendMessage(type="shutdown_request", recipient="pattern-agent")
SendMessage(type="shutdown_request", recipient="story-agent")
SendMessage(type="shutdown_request", recipient="intel-agent")
SendMessage(type="shutdown_request", recipient="judge")
TeamDelete()
```

---

## 에피소드 형식 (형식 오류 방지)

- **9분 에피소드** (short-form video 30초 형식 아님)
- 나레이션 목표: **1,000-1,080단어**, 씬 구성: **25-35씬**
- **topic_selection.md에 Scene Breakdown 포함 금지** — 이는 Phase 2(script pipeline) 담당

---

## 중요 참고사항

- 에이전트 격리 원칙: 3개 에이전트는 서로 결과를 볼 수 없음
- Judge만 3개 결과를 합산 → 동조화 방지
- 데이터 영속성: 각 에이전트가 latest.json을 갱신 → 누적될수록 품질 향상
- 진행하되, 패턴/예문은 원문 그대로 유지
