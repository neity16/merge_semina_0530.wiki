### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /home| 홈화면|


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "홈화면 조회 성공",
    "data":
      {
        "title1" : val_title, // (변수)가변데이터
        "title2" : "지금 바로 할인쿠폰",
        "title2_img" : "https://",
        "banner1" :           // (변수)가변데이터
        [
            {
                "name" : "빅맥",
                "cost_original" : "",
                "cost_adopt" : "",
                "pst" : "",
            },
            {
                "name" : "1955버거",
                "cost_original" : "",
                "cost_adopt" : "",
                "pst" : "",
            },
            {
                "name" : "상하이",
                "cost_original" : "",
                "cost_adopt" : "",
                "pst" : "",
            }
        ],
        "text1" : val_text1, // (변수)가변데이터
        "text2" : "오늘의 메뉴는 무엇인가요?",
        "img" :
        {
            "beef" : "https://~",
            "chicken" : "https://~",
            "special" : "https://~"
        },
        "text3" : val_text2, // (변수)가변데이터
        "banner2" :          // (변수)가변데이터
        [
            {
                "text" : "허니 크림치즈 상하이버거 출시!",
                "img" : "https://~"
            },
            {
                "text" : "",
                "img" : "https://~"
            },
            {
                "text" : "",
                "img" : "https://~"
            } 
        ],
        "text4" : "더 나은 맥도날드가 되기위해 언제나 여러분의 목소리에 귀를 기울입니다",
        "text5" : "고객의 소리",
        "myvoice_img" : "https://~",
        "qna_img" : "https://~",
      }
     }
```
### < Fail >

- 서버 내부 오류

```json
{
    "status": 500,
    "success": false,
    "message": "내부 서버 오류입니다."
}
```
