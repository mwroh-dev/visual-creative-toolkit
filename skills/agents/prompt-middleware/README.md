# prompt-middleware

이미지 프롬프트를 위한 결정론적 규칙 기반 1차 필터.

## 단어 치환 테이블

| 입력 (대소문자 무시) | 출력 |
|---|---|
| `walking` | `standing` |
| `running` | `standing still` |
| `moving quickly` | `standing nearby` |
| `laughing` | `smiling warmly` |
| `crowd` | (삭제) |
| `group of people` | (삭제) |
| `mirror` | `wall` |
| `text` | (삭제) |
| `target language text` | (삭제) |
| `split screen` | (삭제) |
| `three people` | `two people` |
| `bird's eye` | (삭제) |
| `drone shot` | (삭제) |
| `dynamic pose` | `natural standing pose` |

전체 테이블은 `agents/prompt-middleware.md`에 있습니다.

## 매칭 규칙

- 대소문자 무시: "Walking", "WALKING", "walking" 모두 매칭
- 단어 경계 적용: "sleepwalking"은 "walking"에 매칭되지 않음
- 긴 구문 우선 처리: "target language text"가 "text"보다 먼저 처리됨

## 출력 상태

- `PASS` — 치환 완료, 차단 항목 없음
- `PASS_WITH_REPLACEMENTS` — 치환 적용, 차단 항목 없음
- `HAS_BLOCKED` — 스키마/shot_type 오류 감지, consistency-validator로 전달
