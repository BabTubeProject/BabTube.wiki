# [Youtube 검색 API](https://developers.google.com/youtube/v3/docs/search/list?hl=ko&apix_params=%7B%22part%22%3A%5B%22snippet%22%5D%2C%22eventType%22%3A%22none%22%2C%22q%22%3A%22무한도전%22%2C%22type%22%3A%5B%22video%22%5D%7D#usage) 정리

사용할 매개변수
- path: 필수로 필요함, **snippet**을 입력하면 영상 id, 타이틀, 설명등 여러 정보가 출력됨
- channelId: 검색할떄 특정 채널(유튜버 이름)의 영상만 보게하기 위한 필터기능, 안넣어도 상관없다
- maxResults: 검색시 나오는 데이터의 최대 갯수 지정, 설정 안할시 5개가 나옴.
- order: 비디오 정보에 대한 정렬 기능
  - data: 비디오를 만든 시간으로부터 가장 최신 데이터부터 보이도록 정렬
  - rating: 평가 점수가 좋은 순으로 출력
  - relevance: 관련성이 높은 기준으로 정렬함, 아무것도 입력안한 경우 이게 기본값임
  - title: 글자순으로 정렬됨
  - videoCount: 정확히는 모르겠으나, 재생목록에 업로드되어있는 영상이 많은 순으로 채널이 검색되는듯 함.
  - viewCount: 조회수가 많은 순으로 정렬
- q: 검색어 기능 여기에 검색할 내용을 적어주면됨, Not(-),OR(|) 연산자를 통해 포함시킬 단어, 포함시키지 않을 단어를 정할수 있음, 예를들어 "무한도전|레전드 - 낚시" 라고 작성시 무한도전 + 레전드에 낚시라는 단어는 포함되지 않은 영상들만 검색결과로 나옴
- type: 특정 유형의 내용만 포함하도록 제한할 수 있음, channel, playlist, video 기본값은 셋다 나오도록 설정되어있음
- videoEmbeddable: 웹페이지에 삽입할수 있는 영상만 보여줄지에 필터 기능(모바일도 포함인지 확인을 못함)
  - any: 퍼갈수 없는 영상도 상관없이 모든 동영상을 반환함
  - true: 퍼갈 수 있는 영상만 가져옴

# 사용 예시
https://youtube.googleapis.com/youtube/v3/search?part=snippet&maxResults=1&q=무한도전&key=[YOUR_API_KEY]

# 응답
```
{
  "kind": "youtube#searchListResponse",
  "etag": "oJgq30m718oUEygZn8Phx7WSGLA",
  "nextPageToken": "CAEQAA",
  "regionCode": "KR",
  "pageInfo": {
    "totalResults": 1000000,
    "resultsPerPage": 1
  },
  "items": [
    {
      "kind": "youtube#searchResult",
      "etag": "1znR33M55y0iBCf3b8nUPgbXFGg",
      "id": {
        "kind": "youtube#video",
        "videoId": "z8gl6HcWqCA"
      },
      "snippet": {
        "publishedAt": "2023-09-05T08:30:08Z",
        "channelId": "UC9idb-NIhZrI6wkPesc3MUg",
        "title": "[#무한도전] 🙋\u200d♂형돈: 와 군대에서 먹던 라면맛이야❤ 🤦\u200d♂재석: 그럼 군대로 돌아가. | 무한도전⏱오분순삭 MBC080209방송",
        "description": "오분순삭 #무한도전 *무한도전 다시 보기 ✓ WAVVE : https://www.wavve.com/player/vod?programid=M_T72108G&page=1 ...",
        "thumbnails": {
          "default": {
            "url": "https://i.ytimg.com/vi/z8gl6HcWqCA/default.jpg",
            "width": 120,
            "height": 90
          },
          "medium": {
            "url": "https://i.ytimg.com/vi/z8gl6HcWqCA/mqdefault.jpg",
            "width": 320,
            "height": 180
          },
          "high": {
            "url": "https://i.ytimg.com/vi/z8gl6HcWqCA/hqdefault.jpg",
            "width": 480,
            "height": 360
          }
        },
        "channelTitle": "오분순삭",
        "liveBroadcastContent": "none",
        "publishTime": "2023-09-05T08:30:08Z"
      }
    }
  ]
}
```

# 영상 불러오기
영상을 가져오고 싶은경우
https://www.youtube.com/embed/[영상 ID]