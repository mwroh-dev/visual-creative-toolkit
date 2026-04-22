# shot-director

A=왼쪽 / B=오른쪽 불변 규칙을 적용하여 20개 쇼트 목록(10개 상황 × 각 2개 쇼트)을 생성합니다.

## 6가지 쇼트 유형

| 유형 | img01 | img02 | 사용 시점 |
|---|---|---|---|
| `two-shot-wide` | yes | no | 새로운 배경의 첫 번째 쇼트 |
| `close-two-shot` | yes | no | 메인 대화 쇼트 |
| `over-shoulder-A` | no | yes | B 발화 시, B 얼굴 표시 |
| `over-shoulder-B` | no | yes | A 발화 시, A 얼굴 표시 |
| `soft-focus-A` | no | yes | 감정 최고조 — A 포커스 |
| `soft-focus-B` | no | yes | 감정 최고조 — B 포커스 |

## 불변 규칙

- A는 모든 쇼트에서 항상 왼쪽
- B는 모든 쇼트에서 항상 오른쪽
- 상황 8과 10: img02는 반드시 `soft-focus-A`

## setting 필드 규칙

고유 명사가 아닌 장소 카테고리 서술어를 사용합니다: 특정 상호명이나 지역명이 아닌 "convenience store checkout" 형식으로 작성.
