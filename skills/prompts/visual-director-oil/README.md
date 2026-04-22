# visual-director-oil

오일 페인팅 / cinematic 일러스트 스타일: Blueprint → 전체 장면 → 자체 검증 (11단계).

## Blueprint 우선 작업 흐름

1. Blueprint에서 재사용 가능한 키(의상, 장소, 소품, 피사체) 전체를 정의
2. Blueprint 키를 참조하여 모든 장면 프롬프트 작성
3. 11단계 자체 검증 수행

## [SAME] 토큰

이전 장면에서 변경되지 않은 필드 값을 상속하려면 `[SAME]`을 사용합니다:
```json
{ "scene_id": 2, "location": "[SAME]", "outfit": "[SAME]", "action": "holds mug closer, thoughtful expression" }
```

## 프롬프트 글자 수 제한

| 필드 | 최대 글자 수 |
|---|---|
| location | 150 |
| outfit | 60 |
| action | 180 |
| 전체 조합 | 580 |

## 사용 전 char_base 설정

예시: `"oil painting style, soft warm lighting, young adult female character with long dark hair"`

이 module을 사용하기 전에 `prompt.md` 섹션 1-1의 `{char_base}`를 본인의 아트 스타일과 캐릭터 유형에 맞게 설정하세요.
