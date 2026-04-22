# research-factual

video platform 데이터 근거를 활용해 바이럴 스토리 구조를 발굴하는 멀티 라운드 ReAct 리서치 루프.

## 입력

- `budget_units`: `500` (최소) / `1000` (테스트) / `3000` (표준) / `9000` (프로덕션)
- `{project_dir}/research-data/story-trends/latest.json` (최초 실행 시 생성)

## 출력

조회수, 채널 분포, 출처 인용이 포함된 `winning_story_types` JSON.

## 핵심 규칙

1라운드 쿼리는 반드시 **스토리 구조**를 묘사해야 하며, 특정 주제명을 직접 사용하지 않습니다. "child forgot something outside overnight impactful [topic]" — "[specific topic] [niche keyword]"가 아닌 방식으로.
