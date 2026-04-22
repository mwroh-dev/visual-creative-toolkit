# research-market

트랜스크립트 수집과 패턴 추출을 통한 video platform 경쟁 채널 분석.

## 실행 방법

`prompt.md`를 아래 인자로 실행합니다:
- 채널명 또는 video platform 채널 URL
- 분석할 영상 수 (기본값: 5)

## 출력

`output/channel-analysis/{channel-name}-analysis.md` 파일에 다음 내용 포함:
- Hook 구조 패턴 (첫 30초)
- 단어 빈도 및 어휘 패턴
- 주제 각도 매핑
- 성공 요인 분석

## 사전 요구사항

```bash
pip install video-platform-transcript-api
```
