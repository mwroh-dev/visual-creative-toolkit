# script-architect

4개 에이전트로 구성된 스크립트 제작 파이프라인: 스토리 분석 → 언어 추출 → 최적화 → 길이 조정.

## 에이전트 파이프라인

```
[2A] story-analyzer (sonnet) ──┐
[2B] pattern-extractor (haiku) ┘ → [2C] script-optimizer (opus) → [2D] script-adjuster (sonnet)
```

## 출력물

- `final_script_v1.md` — opus 출력본 (수정 금지)
- `final_script.md` — sonnet 조정 최종본
- `blackbar_cues.json` — 텍스트 오버레이 타임스탬프

## 단어 수 목표

에피소드 길이에 맞게 `{target_word_count}`를 설정하세요. 예시: 분당 약 120 단어 기준 9분 에피소드는 1000-1080 단어.
