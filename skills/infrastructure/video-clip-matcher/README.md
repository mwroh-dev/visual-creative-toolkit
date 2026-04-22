# video-clip-matcher

`script_lines` anchoring을 사용해 이미지와 SFX를 영상 편집기 클립에 결정론적으로 매핑하는 자동화 module.

## 역할

video editor 프로젝트 파일에서 클립 데이터를 읽고, LLM이 생성한 이미지 프롬프트를 `script_lines` 기준으로 클립에 매칭해 삽입합니다. SFX 삽입 및 프로젝트 파일 유효성 검사·저장도 처리합니다.

## 전제 조건

```bash
python3 --version   # 3.9 이상 필요
# pip 의존성 없음 — 표준 라이브러리만 사용
```

## 작업 흐름

```
Step 1: 영상 편집기 프로젝트에서 클립 데이터 읽기
python3 read_project.py project.proj
# 출력: video_editor_clips.json

Step 2: (LLM 단계, 이 module 외부) — visual director가 image_prompts.json 생성
# 각 항목에 필수 포함: { "script_lines": [int, ...], "image_path": "path/to/image.png" }

Step 3: 이미지를 클립에 매칭
python3 match_images.py \
  --clips video_editor_clips.json \
  --prompts image_prompts.json \
  --project project.json
# 출력: 이미지 참조가 삽입된 수정된 project.json

Step 4: (선택사항) SFX 삽입
python3 insert_sfx.py \
  --clips video_editor_clips.json \
  --plan sfx_plan.json \
  --project project.json

Step 5: 유효성 검사
python3 validate.py project.json

Step 6: 프로젝트 파일 저장
python3 write_project.py project.json project_final.proj
```

## 구현 파일

구현 스크립트는 이번 공개 릴리즈에 포함되지 않습니다.

## image_prompts.json 형식

```json
[
  {
    "scene_id": 1,
    "script_lines": [1, 2],
    "image_path": "images/scene_001.png",
    "prompt": "..."
  }
]
```

`script_lines`는 1-indexed이며, 영상 편집기 클립 메타데이터의 문장 번호와 일치해야 합니다.
