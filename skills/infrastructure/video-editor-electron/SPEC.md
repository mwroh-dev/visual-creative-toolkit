# video-editor-electron — 기능 명세 (SPEC)

## 앱 개요

두 개의 독립적인 구성 요소로 이루어진다:

1. **Electron 앱** (메인) — 사전 단어 목록(JSON/Markdown)을 읽어 품사 태그를 약어로 변환하고, 비디오 에디터 프로젝트 파일(.proj)에 스타일드 워드카드 텍스트 오버레이를 삽입한다.
2. **Python 유틸 스크립트** (독립 실행) — dual-track 오디오 병합(`merge_audio.py`)과 발음 표기 변환 + sentences.json 생성(`phonetic_guide.py`).

---

## 품사 태그 매핑 (Electron 앱 핵심)

| POS 태그 | 표시 약어 |
|--------------|---------|
| Noun | N. (Noun) |
| Verb | V. (Verb) |
| Adjective | Adj. (Adjective) |
| Adverb | Adv. (Adverb) |
| Particle/Postposition | Part. (Particle) |

워드카드는 `{ word, pos, definition }` 구조의 항목마다 위 약어 레이블을 포함한 텍스트 오버레이로 생성된다.

---

## merge_audio.py

**목적**: 소스(audio_a.mp3) + 대상(audio_b.mp3) 이중 오디오를 침묵 구간으로 분할하고 교대 패턴으로 병합

**실행**:
```
python merge_audio.py --project input/myproject
```

**입력**:
- `{project_dir}/audio_a.mp3` — 소스 오디오
- `{project_dir}/audio_b.mp3` — 대상 오디오
- `{project_dir}/output/audio_a_voice.md` (선택) — 예상 문장 수 파악용

**출력**:
- `{project_dir}/output/merged.mp3` — 교대 병합 결과
- `{project_dir}/output/segments/audio_a/audio_a_001_N.Ns.mp3` ... — 소스 세그먼트 개별 파일
- `{project_dir}/output/segments/audio_b/audio_b_001_N.Ns.mp3` ... — 대상 세그먼트 개별 파일
- 로그 파일

**처리 흐름**:
1. `audio_a.mp3`, `audio_b.mp3` 로드 (pydub `AudioSegment.from_mp3`)
2. `audio_a_voice.md` 비어있지 않은 줄 수를 예상 문장 수로 파악 (선택)
3. 침묵 감지로 분할: `detect_nonsilent(min_silence_len, silence_thresh)` — config에서 설정
4. 각 비침묵 구간 끝에 1초 패딩 추가 (끝부분 잘림 방지)
5. 세그먼트 개별 MP3로 내보내기 (파일명: `{lang}_{번호}_{길이}s.mp3`)
6. 유효성 검사: A 세그먼트 수 == B 세그먼트 수 == 예상 문장 수
   - 불일치 시 경고 출력 후 계속 진행 (중단하지 않음)
7. A₁ → 갭 → B₁ → 갭 → A₂ → 갭 → B₂ → ... → 마지막 후 1초 패딩 → `merged.mp3`
8. 병합된 오디오를 MP3로 내보내기

**병합 패턴**:
```
[A_1][갭][B_1][갭][A_2][갭][B_2]...[A_N][갭][B_N][1초 패딩]
```

**config 파라미터** (`config.py`에서 설정):
- `SILENCE_THRESH`: 침묵 감지 dB 임계값
- `MIN_SILENCE_LEN`: 최소 침묵 길이(ms)
- `GAP_DURATION`: 세그먼트 간 삽입 침묵(ms)
- `EXPORT_BITRATE`: MP3 내보내기 비트레이트
- `MIN_SEGMENT_DURATION`, `MAX_SEGMENT_DURATION`: 이상 길이 경고 기준

---

## phonetic_guide.py

**목적**: dual-track 마크다운 + 발음 표기 데이터를 `sentences.json`으로 변환 (로마자 표기 또는 기타 발음 체계)

**실행**:
```
# 로마자 배열을 인자로 직접 전달
python3 scripts/phonetic_guide.py \
  --input input/test.md \
  --rome '["[romanized-sentence-1]", "[romanized-sentence-2]", ...]' \
  --output output/sentences.json

# 로마자 배열을 파일로 전달 (--rome와 상호 배타적)
python3 scripts/phonetic_guide.py \
  --input input/test.md \
  --rome-file /tmp/rome.json \
  --output output/sentences.json
```

**입력 마크다운 형식**: 소스-대상 짝수 행 교대 패턴
```
[Source sentence 1]
[Target sentence 1]
[Source sentence 2]
[Target sentence 2]
```
빈 줄 제외 후 짝수 줄 수가 아니면 에러 종료.

**로마자 데이터 형식**: JSON 배열, 각 항목은 문장 단위 로마자 문자열 (슬래시로 어절 구분 가능)
```json
["[romanized-sentence-1]", ...]
```
문장 수와 로마자 배열 길이가 다르면 에러 종료.

**출력 sentences.json 구조**:
```json
[
  {
    "index": "001/010",
    "source": "[Source sentence]",
    "target": "[Target sentence]",
    "rome": "[romanized-text]"
  },
  ...
]
```
`index` 형식: `{번호:03d}/{총수:03d}`. UTF-8로 저장 (`ensure_ascii=False`).
