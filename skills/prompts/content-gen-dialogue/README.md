# content-gen-dialogue

target content format 에피소드를 위한 A-A-B-B 턴 패턴의 10개 상황 대화 스크립트를 생성합니다.

## 패턴 제약 조건

- 상황당 6~8개 라인 (2개 쇼트 × 10개 상황 = 총 20개 쇼트에 매핑)
- A-A-B-B 패턴: 마이크로 유닛당 A가 두 번, B가 두 번 발화
- 고객 서비스 방지 규칙: 단순 Q&A 금지 — 의견 교환, 가벼운 의견 충돌, 유머 포함 필수

## 사용 전 준비

`prompt.md`의 문법 규칙 섹션을 목표 언어의 수준별 제약 조건으로 교체하세요.

## 출력 형식

```json
{
  "situation_id": 1,
  "setting": "convenience store checkout",
  "lines": [
    { "speaker": "A", "text": "...", "translation": "..." },
    { "speaker": "A", "text": "...", "translation": "..." },
    { "speaker": "B", "text": "...", "translation": "..." },
    { "speaker": "B", "text": "...", "translation": "..." }
  ]
}
```
