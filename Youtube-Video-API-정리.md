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