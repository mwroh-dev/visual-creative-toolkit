# visual-director

카메라 움직임과 `script_lines` anchoring이 적용된  3D CGI 스타일 이미지 프롬프트를 생성합니다.

## 사전 준비

- `visual-style-guide` module에서 생성된 `style_guide.json`
- `character-visual-rules.md` (이 module에 포함됨)

## 출력 형식

```json
{
  "clip_id": "ep001_s01_img01",
  "script_lines": [1, 2],
  "shot_type": "wide_establishing",
  "camera_move": "pan_right",
  "is_insert_cut": false,
  "prompt": " 3D animated movie still, CGI render... [style_guide 기반으로 조합]",
  "negative_prompt": "photorealistic, text, logo..."
}
```

## 중요: script_lines 인덱싱

에피소드 전체에 걸쳐 나레이션 문장 번호를 누적 방식으로 사용합니다. 하위 섹션이나 장면에서 번호를 다시 시작하지 않습니다.

## 카메라 움직임 규칙

- Resolution/Outro 섹션: 최소 35%는 `static` 클립
- 에피소드의 마지막 클립: 항상 `zoom_out`
- `blackbar_text` 클립: 항상 `static`
