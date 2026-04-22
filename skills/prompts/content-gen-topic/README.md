# content-gen-topic

두 캐릭터 대화 콘텐츠를 위한 10개 마이크로 상황으로 구성된 에피소드 설계 청사진을 만듭니다.

## 출력: episode_design.json

```json
{
  "episode_id": "ep001",
  "topic": "grocery shopping together",
  "relationship_context": "close friends",
  "setting": "supermarket + checkout + parking lot",
  "micro_situations": [
    { "id": 1, "title": "Choosing snacks", "setting": "snack aisle", "both_present": true },
    ...
  ]
}
```

## 관계 컨텍스트 옵션

`close friends` / `coworkers` / `classmates` / `roommates` / `siblings` / `couple`

각 옵션은 격식 수준, 갈등 유형, 적절한 어휘에 영향을 줍니다.
