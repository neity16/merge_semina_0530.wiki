### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /menu/:menu/:order| 메뉴 조회|

* menu : 메뉴 식별 번호 (0-전체, 1-버거, 2-세트, 3-맥모닝, 4-해피밀, 5-사이드, 6-디저트, 7-맥커피 /default=0)
* order : 정렬 순서 식별 번호(0-인기순, 1-최신순 /default=0)

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "메뉴 조회 성공",
    "data": [
        {
            "menuIdx": 1,
            "name": "빅맥",
            "class": "burger",
            "img": "https://www.mcdonalds.co.kr/upload/product/pcList/1583727841393.png",
            "calorie": "548",
            "weight": "224",
            "bornDate": "1967/01/01",
            "price": 5200,
            "popular": 10,
            "allergy": [
                {
                    "topic": "난류"
                },
                {
                    "topic": "우유"
                },
                {
                    "topic": "대두"
                },
                {
                    "topic": "밀"
                },
                {
                    "topic": "쇠고기"
                }
            ]
        },
        {
            "menuIdx": 2,
            "name": "허니크림치즈상하이버거",
            "class": "burger",
            "img": "https://www.mcdonalds.co.kr/upload/product/pcList/1587529480803.png",
            "calorie": "554",
            "weight": "242",
            "bornDate": "2020/04/14",
            "price": 5500,
            "popular": 3,
            "allergy": [
                {
                    "topic": "난류"
                },
                {
                    "topic": "우유"
                },
                {
                    "topic": "대두"
                },
                {
                    "topic": "밀"
                },
                {
                    "topic": "닭고기"
                },
                {
                    "topic": "쇠고기"
                }
            ]
        }
    ]
}
```

#### ㅤ
### < Fail >

- 내부 서버 오류

```json
{
    "status": 500,
    "success": false,
    "message": "내부 서버 오류입니다."
}
```

### ㅤ
### ㅤ