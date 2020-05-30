### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /menu/:menu/:order| 메뉴 조회|

* menu : 메뉴 식별 번호 (0-전체, 1-버거, 2-맥모닝, 3-해피밀, 4-사이드 /default=0)
* order : 정렬 순서 식별 번호(0-인기순, 1-최신순 /default=0)

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "메뉴 조회 성공",
    "data":                     //JSON배열로 조회한 메뉴들
    [
        {
            "class" : "burger", //burger, set, macmorning, side
            "name" : "~",
            "img" : "https://~",
            "calorie" : "~", 
            "weight" : "~",
            "allergy" : [], //난류, 우유, 대두, 밀, 닭고기, 쇠고기
            "bornDate" : "" //출시일
        },
        {
            //위와동일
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