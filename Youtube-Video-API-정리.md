# [Youtube Video API](https://developers.google.com/youtube/v3/docs/videos?hl=ko) 정리
Youtube 영상의 좋아요, 조회수를 알기 위해서는 snippet만 가지고는 알기가 어렵고 Videos에 있는 statistics 파라미터를 사용해야함

statistics : 이 객체는 동영상에 관한 통계가 포함되어 있음.
 - viewCount: 조회수
 - likeCount: 좋아요를 표시한 사용자 수
 - dislikeCount: 싫어요를 표시한 사용자 수 (동영상 소유하고 있는 사람이 API 요청을 인증한 경우에만 보임)
 - commentCount: 동영상 댓글 수

# 리소스 표현

"[statistics](https://developers.google.com/youtube/v3/docs/videos?hl=ko#statistics)": {   
&emsp;"[viewCount](https://developers.google.com/youtube/v3/docs/videos?hl=ko#statistics.viewCount)": string,   
&emsp;"[likeCount](https://developers.google.com/youtube/v3/docs/videos?hl=ko#statistics.likeCount)": string,   
&emsp;"[dislikeCount](https://developers.google.com/youtube/v3/docs/videos?hl=ko#statistics.dislikeCount)": string,    
&emsp;"[favoriteCount](https://developers.google.com/youtube/v3/docs/videos?hl=ko#statistics.favoriteCount)": string,    
&emsp;"[commentCount](https://developers.google.com/youtube/v3/docs/videos?hl=ko#statistics.commentCount)": string    
  },

# 사용 예시
```
https://youtube.googleapis.com/youtube/v3/videos?part=statistics&id=z8gl6HcWqCA&key=[YOUR_API_KEY]
```
아래 코드 처럼 part를 여러개 사용하여 snippet과 statistics을 같이 가져오는것도 가능함
```
https://youtube.googleapis.com/youtube/v3/videos?part=snippet,statistics&id=z8gl6HcWqCA&key=[YOUR_API_KEY]
```

# 응답 (statistics만 가져올 경우)
```
{
  "kind": "youtube#videoListResponse",
  "etag": "w6QvDu84Gevou4p4s2Uqq_eaLOw",
  "items": [
    {
      "kind": "youtube#video",
      "etag": "ZB9dFc1fS_CjNnreHY7XJvQ-R-w",
      "id": "z8gl6HcWqCA",
      "statistics": {
        "viewCount": "242177",
        "likeCount": "1842",
        "favoriteCount": "0",
        "commentCount": "183"
      }
    }
  ],
  "pageInfo": {
    "totalResults": 1,
    "resultsPerPage": 1
  }
}
```
# 응답 (snippet, statistics 둘다 가지고 오는 경우)
```
{
    "kind": "youtube#videoListResponse",
    "etag": "3u2zncq7VWwDkBciTGXcANAuulA",
    "items": [
        {
            "kind": "youtube#video",
            "etag": "ACZqf6EFlRW8-2BpT7iJQEnmnu4",
            "id": "z8gl6HcWqCA",
            "snippet": {
                "publishedAt": "2023-09-05T08:30:08Z",
                "channelId": "UC9idb-NIhZrI6wkPesc3MUg",
                "title": "[#무한도전] 🙋‍♂형돈: 와 군대에서 먹던 라면맛이야❤ 🤦‍♂재석: 그럼 군대로 돌아가. | 무한도전⏱오분순삭 MBC080209방송",
                "description": "#오분순삭 #무한도전\n\n*무한도전 다시 보기 \n\n✔ WAVVE : \nhttps://www.wavve.com/player/vod?programid=M_T72108G&page=1\n✔ iMBC : \nhttp://playvod.imbc.com/Vod/VodPlay?broadcastId=1000786100000100000\n✔ 카카오페이지\n(2006년~2015년) : https://page.kakao.com/home?seriesId=52717733\n(2015년~2018년) : https://page.kakao.com/home?seriesId=51222860\n✔ 네이버시리즈 \n(pc) : https://series.naver.com/broadcasting/detail.nhn?productNo=442717\n(moblie) : https://series.naver.com/broadcasting/detail.nhn?productNo=515199\n✔ 왓챠플레이 : https://play.watcha.net/search?q=%EB%AC%B4%ED%95%9C%EB%8F%84%EC%A0%84 \n✔ 곰TV : http://www.gomtv.com/622537",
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
                    },
                    "standard": {
                        "url": "https://i.ytimg.com/vi/z8gl6HcWqCA/sddefault.jpg",
                        "width": 640,
                        "height": 480
                    },
                    "maxres": {
                        "url": "https://i.ytimg.com/vi/z8gl6HcWqCA/maxresdefault.jpg",
                        "width": 1280,
                        "height": 720
                    }
                },
                "channelTitle": "오분순삭",
                "tags": [
                    "오분순삭",
                    "무한도전",
                    "무도레전드",
                    "유재석",
                    "정준하",
                    "박명수",
                    "정형돈",
                    "하하",
                    "노홍철",
                    "길",
                    "전진",
                    "광희",
                    "조세호",
                    "양세형",
                    "김태호",
                    "라면",
                    "먹방",
                    "군대",
                    "썰"
                ],
                "categoryId": "24",
                "liveBroadcastContent": "none",
                "localized": {
                    "title": "[#무한도전] 🙋‍♂형돈: 와 군대에서 먹던 라면맛이야❤ 🤦‍♂재석: 그럼 군대로 돌아가. | 무한도전⏱오분순삭 MBC080209방송",
                    "description": "#오분순삭 #무한도전\n\n*무한도전 다시 보기 \n\n✔ WAVVE : \nhttps://www.wavve.com/player/vod?programid=M_T72108G&page=1\n✔ iMBC : \nhttp://playvod.imbc.com/Vod/VodPlay?broadcastId=1000786100000100000\n✔ 카카오페이지\n(2006년~2015년) : https://page.kakao.com/home?seriesId=52717733\n(2015년~2018년) : https://page.kakao.com/home?seriesId=51222860\n✔ 네이버시리즈 \n(pc) : https://series.naver.com/broadcasting/detail.nhn?productNo=442717\n(moblie) : https://series.naver.com/broadcasting/detail.nhn?productNo=515199\n✔ 왓챠플레이 : https://play.watcha.net/search?q=%EB%AC%B4%ED%95%9C%EB%8F%84%EC%A0%84 \n✔ 곰TV : http://www.gomtv.com/622537"
                },
                "defaultAudioLanguage": "ko"
            },
            "statistics": {
                "viewCount": "242957",
                "likeCount": "1843",
                "favoriteCount": "0",
                "commentCount": "183"
            }
        }
    ],
    "pageInfo": {
        "totalResults": 1,
        "resultsPerPage": 1
    }
}
```