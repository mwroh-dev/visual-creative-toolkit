# video-distribution

video platform 업로드를 위한 썸네일 컨셉, 제목 변형안, SEO 태그, 설명을 생성합니다.

## 3가지 프롬프트 파일

- `prompt-thumbnail.md` — CTR 예측이 포함된 썸네일 컨셉 3가지 변형
- `prompt-seo.md` — 키워드 리서치, 15~20개 태그, 제목 변형안
- `prompt-description.md` — 콘텐츠 아이디어, 시리즈 기획, short-form 전략

## 모바일 40자 규칙

모든 제목 변형의 앞 40자 이내에 주요 키워드가 등장해야 합니다. video platform는 모바일 검색에서 제목을 약 40자에서 잘라냅니다.

## 초기 설정

첫 사용 전에 다음 파일을 생성하세요:
- `{channel_dir}/experiment-log.md` — 과거 썸네일/제목 A/B 테스트 결과 및 CTR 기록
- `{channel_dir}/channel-context.md` — viewer demographics, 채널 톤, 콘텐츠 카테고리

## 5가지 제목 변형 유형

1. 숫자형 ("The 3-Step Method That...")
2. 부정형 ("Why Most People Fail at...")
3. 결과형 ("How She Turned X into Y")
4. 질문형 ("What Happens When You...")
5. 타겟형 ("For People Who...")
