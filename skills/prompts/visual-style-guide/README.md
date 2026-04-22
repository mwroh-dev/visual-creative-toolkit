# visual-style-guide

에피소드 내 모든 비주얼 설명의 단일 출처(single source of truth)가 되는 캐릭터 외형 시트 JSON을 생성합니다.

## 출력 구조 (`style_guide.json`)

```json
{
  "character_A": {
    "face": "oval face, warm olive skin, dark almond-shaped eyes...",
    "hair": "shoulder-length black hair, gentle wave...",
    "body": "slim build, 165cm...",
    "outfit_default": "...",
    "character_prompt_base": " 3D style, [assembled full description]",
    "scene_variations": { "scene_1": "...", "scene_2": "..." }
  },
  "environment": {
    "locations": { "LOC_KITCHEN": { "description": "...", "scene_prompt_ready": "..." } },
    "key_props": { "POPSICLE_STICK": { "state_progression": { "act1": "raw wood", "act3": "frozen treat complete" } } }
  }
}
```

## 규칙

- 색상은 자연어로만 표기 — hex 코드 사용 금지
- 모든 필드에 실제 인물 이름 사용 금지
- `prompt-ready` 필드는 그대로 복사 — 재조합 금지
