# video-producer

크롭된 이미지와 TTS 오디오를 영상 편집 프로젝트 파일로 조립하는 과정을 오케스트레이션합니다.

## 사전 요구사항

1. `video-clip-matcher` module의 Python 스크립트가 `{skills_dir}/`에 있어야 합니다
2. 사용자가 TTS 오디오를 영상 제작 앱에 임포트하고 project file을 저장해 두어야 합니다
3. `image_metadata.json`이 존재해야 합니다 (`electron-crop-app`이 이미지 생성 후 출력)

## 단계별 파이프라인

```
5B단계: match_images.py     → project.json (이미지 에셋 참조 추가)
5C단계: insert_sfx.py       → project.json (SFX 오디오 참조 추가)
5E단계: validate.py    → PASS/FAIL (10개 항목 체크리스트)
```

## 검증 체크리스트 (5E단계)

1. JSON — 압축 JSON, 최상위 필수 키 확인
2. FILES — files[] 항목 형식 검사
3. XREF — media/ 파일 ↔ files[] IN_MEMORY 1:1 매칭
4. DUPE — files[] 내 중복 mediaId 없음
5. ASSET — props.assets → files[] 참조 유효성, Ken Burns 범위 유효성
6. AUDIO — props.audios → files[] 참조 유효성
7. CLIP_REF — clip/word의 assetIds/audioIds → props 참조 유효성
8. UNUSED — 미참조 에셋 또는 오디오 없음

5E단계에서 exit code 0이 반환되지 않으면 수정된 project file을 사용자에게 전달하지 않습니다.
