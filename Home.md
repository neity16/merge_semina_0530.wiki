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
    "message": "홈 조회 성공",
    "data": {
        "title1": "맥날 맥날먹고싶다구~~",
        "title2": "지금 바로 할인쿠폰",
        "banner1": [
            {
                "name": "빅맥",
                "price": 5200,
                "discount_pst": 8
            },
            {
                "name": "오레오맥플러리",
                "price": 3200,
                "discount_pst": 20
            },
            {
                "name": "허니크림치즈상하이버거",
                "price": 5500,
                "discount_pst": 10
            }
        ],
        "text1": "저는 개인적으로 1955버거를 제일 좋아합니다ㅎㅎ",
        "text2": "오늘의 메뉴는 무엇인가요?",
        "img": {
            "beef": "https://postfiles.pstatic.net/MjAyMDA1MzFfMTA3/MDAxNTkwOTE2OTA5ODI4.Qwz-HIfIvPvmKxIdD_ViJ3kKXvdWdCr6yq2TWgLnGfkg.FzN_BckRafgqOU2T9FDelrEDWrvhqRdfhsIlVPcJPMwg.PNG.wjddnr972/beef.png?type=w773",
            "chicken": "https://postfiles.pstatic.net/MjAyMDA1MzFfMTY3/MDAxNTkwOTE2OTE0NzI5.pf-mai_ersM0NWMz72r8IsS1W6OUkenww5EqPk2y1h0g.dhBiRylD1U-3fFQ6w13WDDkvlxxVs7aVjLUDnrpSeA0g.PNG.wjddnr972/chicken.png?type=w773",
            "special": "https://postfiles.pstatic.net/MjAyMDA1MzFfMjY1/MDAxNTkwOTE2OTQ1MTE2.kZCv786iVS73NPhqNRU-j7Glk3VsROaqz2-TnRtWQjgg.aObdtpNJNZJufjzeE9BjxpVi63orTEdF2M180Ytd8E4g.PNG.wjddnr972/special.png?type=w773"
        },
        "text3": "5월 맥날 소식!!",
        "banner2": [
            {
                "text": "허니 크림치즈 상하이버거 출시!",
                "img": "https://www.mcdonalds.co.kr/upload/main/banner/1587529093913.png"
            },
            {
                "text": "바나나 오레오 맥플러리 & 바나나콘 출시!",
                "img": "https://www.mcdonalds.co.kr/upload/main/banner/1590473693572.png"
            },
            {
                "text": "한라봉 칠러 출시!",
                "img": "https://www.mcdonalds.co.kr/upload/main/banner/1590474205585.png"
            }
        ],
        "text4": "더 나은 맥도날드가 되기위해 언제나 여러분의 목소리에 귀를 기울입니다",
        "text5": "고객의 소리",
        "myvoice_img": "https://postfiles.pstatic.net/MjAyMDA1MzFfMjUw/MDAxNTkwOTE2OTM5Njc3.r6M6YbHrUD8EFeOD3QsLZ-4zg6yLbCJEPzp4iQMjnI8g.8nbPYT7emEXTWdZUYtn1rx-izBOJax1DkglrjMSallEg.PNG.wjddnr972/myvoice.png?type=w773",
        "qna_img": "https://postfiles.pstatic.net/MjAyMDA1MzFfMjAw/MDAxNTkwOTE2OTQyNjYx.teEiWjpfUJdihn4XQIDUQWnRgjWJXqviesKIz5izn80g.-s1T4U6QUWNZZHQBoiN9xu7PVm93ZBWpBSvwyQMHSiQg.PNG.wjddnr972/qna.png?type=w773"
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
