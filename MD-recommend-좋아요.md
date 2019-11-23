## MD recommend 좋아요/좋아요 취소

| 메소드  | 경로            | 내용             |
| ---- | ------------- | -------------- |
| GET | /mdRecom/like/{mdIdx} | MD recommend 좋아요/좋아요취소 |


### QUERY STRING

| parameter |        설명        |   예시   |
| :----------: | :----------------: | :------: |
|  mdIdx   |   MD recommend 인덱스    |    1     |


### 응답 바디

MD recommend 좋아요/싫어요 성공

~~~
{
    "success": true,
    "message": "MD recommend 좋아요 취소 성공"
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