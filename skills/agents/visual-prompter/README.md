# visual-prompter

단일 패스 이미지 프롬프트 생성: blueprint → 전체 씬 → 자기 검증.

## 실행 방법

`agents/visual-director.md`를 아래 입/출력으로 실행합니다:
- 입력: `{episode_dir}/2-script/script.md` (내러티브)
- 입력: `{episode_dir}/1-research/ethics-guide.md` (제한 사항)
- 출력: `{episode_dir}/3-visual/prompts-polished.json`

에이전트 내 `char_base`를 캐릭터 설명으로 지정하세요 (예: `" 3D animation style, adult female character"`).

## blueprint 구조

```json
{
  "blueprint": {
    "char_base": " 3D animation style, adult female character",
    "outfits": {
      "OUTFIT_A": "loose cream knit sweater, wide brown pants, hair in low ponytail"
    },
    "locations": {
      "LOC_KITCHEN": "cozy apartment kitchen, white cabinets on back wall, warm 5500K light from left window"
    },
    "subjects": { "SUB_DEFAULT": "" },
    "recurring_props": { "COFFEE_MUG": "large dusty blue ceramic mug with round handle" }
  },
  "scenes": [
    {
      "scene_id": 1,
      "location": "LOC_KITCHEN",
      "outfit": "OUTFIT_A",
      "subjects": "SUB_DEFAULT",
      "action": "wide shot: standing at kitchen doorway, curious expression",
      "negative_prompt": "photorealistic, text, logo, watermark"
    },
    {
      "scene_id": 2,
      "location": "[SAME]",
      "outfit": "[SAME]",
      "subjects": "[SAME]",
      "action": "both hands wrapped around dusty blue mug, gentle smile",
      "negative_prompt": "[SAME]"
    }
  ]
}
```

## assemble_prompts.py

`[SAME]` 체인과 blueprint 키를 최종 프롬프트 문자열로 변환합니다:

```bash
python3 scripts/assemble_prompts.py {episode_dir}/3-visual/prompts-polished.json
# 출력: {episode_dir}/3-visual/prompts_assembled.json
```

## shot 접두사 시스템

| 접두사 | 사용 시점 | 효과 |
|---|---|---|
| `wide shot:` | 장소 첫 등장 | 공간 확립 |
| `close-up:` | 오브젝트 단독 프레임 (캐릭터 없음) | char_base 및 outfit 제거 |
| `focus:` | 손 + 오브젝트 디테일 | 얕은 피사계심도 추가 |
| `blur:` | 배경 흐림이 필요한 버스트 샷 | 얕은 피사계심도 추가 |
| (없음) | 감정 / 버스트 샷 | 기본 조합 |
