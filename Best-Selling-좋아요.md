## Best Selling 좋아요/좋아요 취소

| 메소드  | 경로            | 내용             |
| ---- | ------------- | -------------- |
| GET | /bestSelling/like/{bestIdx} | Best Selling 좋아요/좋아요취소 |


### QUERY STRING

| parameter |        설명        |   예시   |
| :----------: | :----------------: | :------: |
|  bestIdx   |   best selling 인덱스    |    1     |


### 응답 바디

Best Selling 좋아요/싫어요 성공

~~~
{
    "success": true,
    "message": "Best Selling 좋아요 성공"
}

~~~

서버 내부 에러

```
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```