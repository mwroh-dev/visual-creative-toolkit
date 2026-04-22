# script-pipeline

3단계 대화 스크립트 제작 파이프라인: 생성기 → 규칙 기반 middleware → 시맨틱 검증기.

## 단계 흐름

```
episode_design.json + episode_characters.json
  → [1단계] script-generator     → script.json
  → [2단계] prompt-middleware     → image_prompts.json (단어 치환 적용)
                                  → middleware_report.json
  → [3단계] consistency-validator → image_prompts.json (시맨틱 수정 적용)
                                  → validation_report.json
```

## middleware 치환 테이블 (일부)

| 금지 단어/구문 | 대체어 |
|---|---|
| `walking` | `standing` |
| `running` | `standing still` |
| `laughing` | `smiling warmly` |
| `crowd` | (삭제) |
| `mirror` | `wall` |
| `text` | (삭제) |
| `split screen` | (삭제) |

전체 테이블은 `agents/prompt-middleware.md`에 있습니다.

## 검증기 심각도 수준

| 수준 | 조치 |
|---|---|
| CRITICAL | 재생성 trigger (최대 2회 시도, 초과 시 manual_review_required) |
| MINOR | 자동 수정 (무음 처리) |
| WARNING | 로그 기록만, 수정 없음 |

## `validation_report.json` 예시

```json
{
  "status": "PASS_WITH_WARNINGS",
  "critical_count": 0,
  "minor_fixed": 3,
  "warning_count": 1,
  "regeneration_attempts": 0,
  "issues": [
    {
      "shot_id": "ep001_s03_img01",
      "check": "M1",
      "severity": "MINOR",
      "action": "auto_fixed",
      "original": "LOCATION_DESC: cozy cafe",
      "fixed": "LOCATION_DESC: convenience store interior"
    }
  ]
}
```
