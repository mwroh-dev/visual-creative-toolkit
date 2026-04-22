# video-editor-electron

POS 태깅된 사전 단어 카드를 영상 편집기 프로젝트 파일에 삽입하는 Electron 앱.

## 역할

`dictionary.json`의 품사(pos) 정보를 기반으로 단어 카드 텍스트 오버레이를 타임라인 정확한 위치에 주입합니다. video editor `.proj` 프로젝트 파일을 읽고 수정해 재저장합니다.

> **참고**: 메인 Electron 앱 구현 파일(`main.js`, `preload.js`, `renderer/renderer.js`, `src/appProcessor.js`)은 이번 공개 릴리즈에 포함되지 않습니다. 아래 오디오 유틸리티 스크립트만 제공됩니다.

## 사전 준비

```bash
pip install pydub
brew install ffmpeg
```

## 오디오 유틸리티 스크립트 (독립 실행)

Electron 없이 단독으로 실행할 수 있는 Python 스크립트입니다.

### scripts/merge_audio.py

침묵 감지(silence detection) 기반으로 dual-track 오디오를 분리·병합합니다.

```bash
python3 scripts/merge_audio.py --project path/to/project/
```

### scripts/phonetic_guide.py

dual-track 마크다운에서 로마자 표기 및 `sentences.json`을 생성합니다.

```bash
python3 scripts/phonetic_guide.py --input script.md --rome-file rome.json --output sentences.json
```

## 파일 구성

| 파일 | 역할 |
|------|------|
| `scripts/merge_audio.py` | pydub 침묵 감지를 이용한 dual-track 오디오 분리·병합 |
| `scripts/phonetic_guide.py` | dual-track 마크다운 → 로마자 표기 + `sentences.json` 생성 |
