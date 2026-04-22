# audio-subtitle-sync

Aeneas 기반 MP3-to-SRT 강제 정렬 Electron 앱. TTS 오디오와 스크립트 텍스트를 업로드하면 단어 단위로 싱크된 자막을 생성합니다.

## 사전 준비

```bash
# Python 의존성
pip install aeneas

# 시스템 의존성 (macOS)
brew install espeak ffmpeg

# Node 의존성
npm install
```

## 실행

```bash
npm run dev
# 또는 프로덕션 빌드:
npm run build && npm run preview
```

## 작업 흐름

앱은 4단계 페이즈로 진행됩니다:

1. **Phase 1 — 업로드**: MP3 파일 드롭 + 매칭되는 스크립트 텍스트 붙여넣기 (다중 파일 지원)
2. **Phase 2 — 검토**: Aeneas 강제 정렬로 초안 SRT 생성 → 오디오 플레이어 + 클립별 타이밍 수동 조정
3. **Phase 3 — 병합**: FFmpeg으로 전체 세그먼트 연결 → `merged.mp3` + `merged.srt` 생성
4. **Phase 4 — 완료**: 병합 결과 검토 → `final.srt` 내보내기

## 언어 지원

Aeneas 호출 시 `task_language`를 오디오 언어에 맞게 설정하세요:
- 소스 언어 예시: `eng`
- 대상 언어 예시: `kor`
- 스페인어: `spa`

전체 언어 코드는 [Aeneas 언어 코드 목록](https://github.com/readbeyond/aeneas/blob/master/aeneas/language.py)을 참고하세요.

## 기술 스택

Electron + React + TypeScript (electron-vite) + Tailwind CSS + Howler.js (오디오 재생) + Aeneas (Python)
